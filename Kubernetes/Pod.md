# Pod

<br>

## 1. 생명주기

- Pod는 한번 만들어지면 계속 유지되는게 아니라 생성 -> 실행 -> 종료되는 일회성이다
- [Pod 생명주기](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

### 1.1 개념

#### Phase (Pod의 단계)

- Pending: 스케줄 대기 또는 이미지 내려받는 중
- Running: 컨테이너가 1개 이상 실행중이거나 시작 또는 재시작인 상태
- Succeeded: 모든 컨테이너가 정상적으로 종료되었고 재시작되지 않음
- Failed: 모든 컨테이너가 종료되었고 하나 이상의 컨테이너가 오류로 종료된 상태
- Unknown: 일반적으로 노드와의 통신 오류로 인해 발생된 상태

#### 컨테이너 상태

- 쿠버네티스는 Pod 내의 컨테이너 상태도 추적한다고 함
- [컨테이너 라이프 사이클 훅](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)을 사용하면 컨테이너 라이프사이클의 특정 시점에 이벤트를 실행하도록 트리거를 설정할 수 있음
- Waiting
  - 아직 실행 전이거나 실행 준비 중. 이미지를 받거나 재시작을 기다리는 상태
- Running
  - 문제 없이 실행중인 상태
- Terminated
  - 실행이 끝난 상태 

#### restartPolicy

- Pod의 컨테이너가 끝났을 때(Terminated) kubelet이 다시 띄울지 정하는 정책
- Always(기본값)
  - 컨테이너가 종료된 후 자동으로 다시 시작
- OnFailure
  - 컨테이너가 오류로 종료된 경우에만 재시작
- Never
  - 종료된 컨테이너를 재시작하지 않음
 
<br>

## 2. Probe (상태 검사 규칙)

- 컨테이너가 살아잇어도 컨테이너 내부에 있는 애플리케이션에 문제가 발생하여 멈춰있을 수도 있음(데드락, DB 연결 끊김 등)
- kubelet은 기본적으로 프로세스가 죽었는지만 알기 때문에 `probe`를 사용하여 추가적으로 파악함

#### 💡 Probe가 있는 이유

- kubelet은 컨테이너의 메인 프로세스(PID 1)가 끝났는지만 알 수 있음, 프로세스가 끝나면 죽었다고 판단하고 **restartPolicy** 정책대로 재시작함
- 예를들어 서버가 데드락에 걸려 요청에 아무 응답도 못하는 상황이라면 프로세스는 그대로 떠 있으니 kubelet 입장에서는 Running 상태로 나옴 하지만 사실 정상적인 상태는 아님
- kubelet이 probe 규칙대로 요청해서 응답하는지 직접 확인해보고 응답이 없으면 재시작(liveness) 하거나 트래픽에서 뺌(readiness)

### 2.1 개념

- **Probe**는 `kubelet`이 컨테이너에 주기적으로 수행하는 상태 검사 규칙임
- 상태 검사 규칙은 Probe에 작성하고 주기적으로 확인하는 것은 `kubelet`이 수행함
- livenessProbe
  - 살아 있나? -> 실패 -> kubelet이 컨테이너 재실행
- readinessProbe
  - 요청 받을 준비 됐나? -> 실패 -> kubelet이 Ready=False로 보고 -> Service 엔드포인트에서 제외(재시작 안함)
- startupProbe
  - 시작 끝났나? -> 성공전까지 liveness/readiness 중지 -> 실패 -> 재시작

<br>

### 2.2 알면 좋은 것

- liveness에 외부 의존성(DB 등)을 넣지 말아야한다. DB 장애 시 모든 Pod가 재시작되어 연쇄 장애가 발생할 수 있고 이러한 의존성은 `readiness`로 빼는게 좋음
- 시작이 느린 앱은 initialDelaySeconds를 늘리기 보다는 startupProbe을 사용하는 것을 권장함

<br>

## 3. Init Container

- 애플리케이션 컨테이너가 뜨기 전 미리 해두는 컨테이너
- 예를들어 DB나 다른 서비스가 준비될때까지 기다리기, 설정 파일 받아오기, 권한 설정
- 이런걸 애플리케이션 이미지에 넣으면 이미지가 무거워지고 역할이 섞임. 그렇기 때문에 Init Container를 사용함

### 3.1 개념

- Pod안에서 앱 컨테이너보다 먼저 실행되고, 끝까지 완료되어야할 컨테이너
- Pod spec의 `containers` 옆에 `initContainers`에 작성하는데, 여러 개면 적힌 순서대로 실행되고, 앞에꺼가 성공해야 다음꺼가 실행됨
- 모든 `Init Container`가 성공해야 앱 컨테이너가 정상적으로 시작됨

<br>

### 3.2 특징

- 실패하면 kubelet이 성공할때까지 재시작함(단, Pod의 `restartPolicy: Never`라면 Pod 전체가 Failed됨)
- 앱 컨테이너와 다른 이미지 사용 가능
- 앱 컨테이너와 볼륨을 공유할 수 있어서 준비하고 필요한 파일같은걸 넘겨줄 수 있음 

<br>

### 3.3 알면 좋은 것

- Pod가 다시 시작되면 Init Container도 다시 실행될 수 있음, 그렇기 때문에 N번 돌더라도 문제없게 멱등성 있도록 구성해야함

<br> 

### 3.4 실습

<br>

## 4. Multi Container Pod와 Sidecar Container

- `Multi Container Pod`는 컨테이너가 2개 이상 들어 있는 Pod이고 이 컨테이너들은 항상 같은 노드에 배치되고 함께 관리됨
- `Sidecar Container`는 메인 애플리케이션 컨테이너 옆에서 계속 돌면서 메인 애플리케이션을 보조하는 컨테이너 (ex: 로그 수집)

### 4.1 특징

#### 네트워크 공유

- 같은 Pod의 컨테이너들은 IP를 같이씀, 서로 `localhost:포트`로 통신하는데, 이때 포트가 겹치면 안됨

#### 볼륨 공유

- 같은 불륨을 마운트하면 파일을 주고 받을 수 있음

<br>

### 4.2 알면 좋은 것

#### Native sidecar

- K8s 1.33부터 나옴
- `initContainers`에 작성하고 `estartPolicy: Always`를 붙이면 사이드카가됨
- 애플리케이션 컨테이너보다 먼저 실행되고 Pod가 끝날 때는 애플리케이션 컨테이너보다 나중에 종료됨
- init container 달리 probe도 사용 가능
- init container에 작성하면 순서대로 동작되지만 앞의 컨테이너가 실행만 되면 다음으로 넘어감
  - 예시
    - initContainers에 다음처럼 작성되어 있다고 가정 [A(일반), B(sidecar), C(일반)]
      - A 실행 -> 완료
      - B 시작 -> 시작되면 바로 다음으로 넘어감 (B는 계속 실행중)
      - C 실행 -> 완료

<br>

## 5. Static Pod

- 보통 Pod는 kubectl -> apiserver -> 스케줄러 -> kubelet 순서대로 만들지만 `Static Pod`는 **kubelet**이 apiserver 없이 만드는 Pod임

### 5.1 개념

- **kubelet**은 `/etc/kubernetes/manifests` 경로에 **yaml** 파일을 만들면 Static Pod를 생성함
- 즉, `/etc/kubernetes/manifests`에 yaml 파일이 존재하면 **kubelet**이 읽고 **kubelet**이 직접 Pod를 생성함

<br>

### 5.2 Static Pod의 필요성

- Pod를 만들려면 apiserver가 우선 필요함, 근데 apiserver도 pod인데 이 pod는 대체 누가 만드는 것일까?
- 이때 **Static Pod**가 필요해짐 **kubelet**은 apiserver 없이 `/etc/kubernetes/manifests` 이 경로에 있는 yaml 파일을 일고 pod를 만드는데, 쿠버네티스가 아래 4개의 yaml 파일을 보고 `control plane Pod`를 띄움

```shell
> docker ps --format '{{.Names}}'
multi-worker2
multi-worker
multi-control-plane
kind-control-plane

> docker exec multi-control-plane ls -l /etc/kubernetes/manifests
total 16
-rw------- 1 root root 2606 Dec  4 12:19 etcd.yaml
-rw------- 1 root root 3968 Dec  4 12:19 kube-apiserver.yaml
-rw------- 1 root root 3265 Dec  4 12:19 kube-controller-manager.yaml
-rw------- 1 root root 1726 Dec  4 12:19 kube-scheduler.yaml
```

<br>

### 5.3 특징

- Static Pod는 `/etc/kubernetes/manifests`에 작성된 노드에서만 띄어짐
- kubectl delete 명령어를 통해서 해당 Pod를 지워도 다시 만들어짐 제대로 지우기 위해서는 yaml 파일 자체를 삭제해야함







