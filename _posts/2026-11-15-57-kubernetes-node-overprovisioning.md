---
layout: post
title: "Kubernetes - 노드 오버프로비저닝으로 시작 시간 줄이기"
author: "jhkim593"
tags: Kubernetes
---

현재 Karpenter를 적용해, 노드 스케일링이 필요한 상황에서 1분 안팎으로 새로운 노드를 프로비저닝하고 Pending 파드를 빠르게 스케줄링하고 있습니다.  
다만 빠른 응답이 필요한 작업에서는 **노드 생성을 기다리는 1분 안팎의 시간**도 줄이고자 했습니다.

이번 게시글에서는 노드를 미리 준비해 두는 **노드 오버프로비저닝(Overprovisioning)** 방식과 그 동작 원리에 대해 다뤄보겠습니다.

<br>

## 문제 상황

노드에 남은 자리가 없을 때, 파드가 실행되기까지의 흐름은 다음과 같습니다.

1. kube-scheduler가 파드를 배치할 노드를 찾지 못해, 파드가 **Pending** 상태가 됩니다.
2. Karpenter가 Pending 파드를 감지하고, 파드의 리소스 요청에 맞는 **노드를 생성**합니다.
3. 노드가 Ready 상태가 되면, 파드가 배치되고 작업이 시작됩니다.

이 중 2번 노드 생성에 1분 안팎의 시간이 걸렸습니다.

<br>

## 노드 오버프로비저닝이란

노드 오버프로비저닝은 **실제 파드가 들어오기 전에 노드 자리를 미리 확보**해 두는 방식입니다.  
쿠버네티스에서는 파드가 즉시 스케줄링되어 Running 될 수 있도록 **유휴 워커 노드를 미리 준비**해 두는 방식으로 구현합니다.

워커 노드를 미리 띄워 두기 때문에 비용은 조금 더 들지만, 갑자기 노드가 필요한 상황에서도 대기 없이 파드를 바로 실행할 수 있습니다.

노드가 준비되어 있는지에 따라 파드 시작 시간에 차이는 있지만, 노드와 함께 실제 파드가 사용할 **이미지까지 미리 받아 두면** 파드 시작 대기 시간을 더 줄일 수 있습니다.
또한 기존 애플리케이션을 수정하지 않고 **쿠버네티스 리소스 설정만으로** 적용이 가능해, 현재 상황에 적절한 방식이라고 판단했습니다.

<br>

## 적용

실제 파드와 같은 크기의 리소스를 요청하지만 아무 일도 하지 않는 **placeholder 파드**를 띄워, 노드 자리를 미리 확보해 두었습니다.
placeholder 파드는 **우선순위를 낮게** 설정해서, 실제 파드가 들어오면 **밀려나고 그 자리에 실제 파드가 배치**되도록 했습니다.  

<img src="/assets/images/57/1.png" width="800"/>

전체 흐름은 다음과 같습니다.

- placeholder 파드가 Pending 상태가 되면 Karpenter가 노드를 **미리 생성**합니다.
- 실제 파드가 Pending 상태가 되면 우선순위가 낮은 placeholder 파드를 **밀어내고** 그 자리에 바로 뜹니다.
- 밀려난 placeholder 파드는 다시 Pending 상태가 되고, Karpenter가 **다음 노드를 또 준비**합니다.

새로운 파드는 미리 준비된 노드에 바로 배치되기 때문에, 노드 생성을 기다리지 않고 바로 실행됩니다.

<br>
### 1. PriorityClass 생성

placeholder 파드가 실제 파드에게 밀려날 수 있도록 우선순위를 낮게 설정합니다.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: overprovisioning
value: -10
preemptionPolicy: Never
globalDefault: false
```

- PriorityClass를 지정하지 않은 파드의 우선순위는 **0**이므로, placeholder를 **-10**으로 두면 일반 파드가 placeholder를 밀어낼 수 있습니다.
- `preemptionPolicy: Never`로 설정해 placeholder 파드는 다른 파드를 밀어낼 수 없도록 했습니다.

<br>

### 2. placeholder Deployment 생성

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: overprovisioning-placeholder
spec:
  replicas: 1
  selector:
    matchLabels: { app: overprovisioning-placeholder }
  strategy:
    type: Recreate
  template:
    metadata:
      labels: { app: overprovisioning-placeholder }
    spec:
      priorityClassName: overprovisioning
      terminationGracePeriodSeconds: 0
      affinity:                         # 실제 파드와 같은 노드 조건
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - { key: node-type, operator: In, values: [app] }
      initContainers:                   # 이미지만 받고 바로 종료
      - name: prepull
        image: my-registry/my-app:1.0.0
        command: ["true"]
      containers:                       # 실제 파드와 같은 크기로 자리 확보
      - name: pause
        image: registry.k8s.io/pause:3.10
        resources:
          requests: { cpu: "1", memory: 8Gi }
```

- **replicas**: 미리 띄워 둘 placeholder 파드 수입니다. 동시에 바로 실행하고 싶은 파드 수만큼 설정하며, 0으로 설정하면 오버프로비저닝을 사용하지 않는 것과 같습니다.
- **affinity**: 실제 파드와 **같은 노드 조건**을 줘야 Karpenter가 실제 파드가 들어갈 수 있는 노드를 만듭니다.
- **containers**: 노드에 실행 중인 파드가 없으면 Karpenter가 빈 노드로 판단해 종료하기 때문에, 아무 일도 하지 않는 pause 컨테이너를 계속 띄워 노드를 유지합니다. **requests는 실제 파드와 똑같이** 맞춰야, 밀어냈을 때 실제 파드가 그 자리에 들어갈 수 있습니다.
- **terminationGracePeriodSeconds: 0**: 밀려날 때 기다리지 않고 바로 종료되도록 합니다.

여기까지가 **노드를 미리 확보**하기 위한 설정입니다. 다만 노드를 확보해도 실제 파드가 시작될 때 **이미지를 받는 시간**은 여전히 남습니다. 이 시간도 약 30초 정도로 적지 않았기에, placeholder에서 이미지까지 미리 받아 두도록 했습니다.

이미지를 미리 받기 위한 설정은 다음과 같습니다.

- **initContainers**: 실제 파드가 사용할 이미지를 받아 노드에 캐싱해 두고 바로 종료됩니다. 이때 실제 파드의 `imagePullPolicy`가 `IfNotPresent`여야 미리 받아 둔 이미지를 그대로 사용하게 됩니다.
- **strategy: Recreate**: 이미지가 업데이트되면 placeholder도 새 이미지를 받아야 합니다. 기본값인 RollingUpdate는 기존 placeholder가 자리를 차지한 채 새 파드를 띄우므로 **노드가 추가로 생성**되게 됩니다. Recreate는 기존 파드를 먼저 종료하고 그 자리에 새 파드를 띄우므로, 노드 추가 없이 이미지만 새로 받습니다.

<br>

## 테스트

placeholder 파드를 띄운 상태에서 실제 파드를 생성해, placeholder를 밀어내고 그 자리에 배치되는지 테스트해 보겠습니다.

먼저 placeholder 파드가 `ip-192-168-235-116` 노드에 배치되어, 해당 노드가 **오버프로비저닝된 것**을 확인할 수 있습니다.

```
$ kubectl get pods -o wide
NAME                                            READY   STATUS     RESTARTS   AGE   IP                NODE
overprovisioning-placeholder-6969699869-c9kfx   1/1     Running    0          63s   192.168.227.168   ip-192-168-235-116.ap-northeast-2.compute.internal
```

이 상태에서 실제 파드를 생성해 보겠습니다.

```
$ kubectl get pods -o wide
NAME                                            READY   STATUS    RESTARTS   AGE     IP                NODE
my-app                                          1/1     Running   0          2m18s   192.168.198.86    ip-192-168-235-116.ap-northeast-2.compute.internal
overprovisioning-placeholder-6969699869-b5vpp   1/1     Running   0          2m18s   192.168.231.207   ip-192-168-233-111.ap-northeast-2.compute.internal
```

- `my-app`은 placeholder를 밀어내고 **`ip-192-168-235-116` 노드에 바로 배치**되는 것을 확인할 수 있습니다.
- 밀려난 placeholder 파드는 다시 Pending 상태가 되고, Karpenter가 새로 생성한 **`ip-192-168-233-111` 노드**에 배치되어 노드를 다시 오버프로비저닝하는 것을 확인할 수 있습니다.

<br>

## 결과

오버프로비저닝으로 **노드 생성(약 40초)**과 **이미지 pull(약 30초)**을 미리 끝내 두어, 파드 시작 시간을 기존 **약 1분 40초에서 약 30초로** 최대 1분 10초 가량 줄일 수 있었습니다.
