## Infra 구성도
```mermaid
graph TD

    %% -----------------------
    %% 스타일 정의
    %% -----------------------
    classDef client fill:#dbf2ff,stroke:#333,stroke-width:1px,color:black;
    classDef lb fill:#ffcc80,stroke:#e67e22,stroke-width:2px,color:black;
    classDef gateway fill:#9575cd,stroke:#512da8,stroke-width:2px,color:white;
    classDef blueSvc fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px,color:black;
    classDef greenSvc fill:#d5e8d4,stroke:#82b366,stroke-width:2px,color:black;
    classDef redis fill:#f8cecc,stroke:#b85450,stroke-width:2px,color:black;
    classDef mq fill:#d5e8d4,stroke:#82b366,stroke-width:2px,stroke-dasharray: 5 5,color:black;
    classDef db fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px,color:black;

    %% -----------------------
    %% 1. 외부 진입 (External)
    %% -----------------------
    Client["Client<br/>User Web/App"]:::client
    ALB[AWS ALB<br>L7 Load Balancer]:::lb

    %% -----------------------
    %% 2. 쿠버네티스 클러스터 (K8s Cluster)
    %% -----------------------
    subgraph K8s [Kubernetes Cluster EKS/GKE]
        direction TB
        
        SCG[Spring Cloud Gateway<br>Auth & Routing]:::gateway

        %% 마이크로서비스들
        Auth[Auth Service]:::blueSvc
        Concert[Concert Service]:::blueSvc
        Queue[Queue Service]:::greenSvc
        Reserve[Reservation Service]:::greenSvc
        
        %% 내부 저장소 및 워커
        Redis[Redis Cluster<br>Caching & Queue]:::redis
        Worker[Worker<br>Consumer]:::greenSvc
    end

    %% -----------------------
    %% 3. 클러스터 외부 인프라 (Out of Cluster)
    %% -----------------------
    MQ[Message Queue<br>Kafka/RabbitMQ]:::mq
    DB[RDBMS<br>MySQL/MariaDB]:::db

    %% -----------------------
    %% 4. 연결선 정의 (Flow)
    %% -----------------------
    
    %% 진입 흐름 (HTTPS -> HTTP 전환)
    Client -->|HTTPS Traffic| ALB
    ALB -->|HTTP Traffic| SCG

    %% 게이트웨이 라우팅 & 로직
    SCG --> Auth
    SCG --> Concert
    SCG --> Queue
    SCG --> Reserve

    %% 캐싱 및 대기열 데이터 흐름
    Concert --> Redis
    Queue --> Redis

    %% 비동기 주문 처리 흐름
    Reserve -.->|Async Message<br>Order| MQ
    MQ --> Worker

    %% 최종 저장
    Worker --> DB
```

## Description
1. 유저의 API요청
2. 암호화된 HTTPS 데이터로 ALB에 전달
3. ALB에서 HTTPS(SSL인증서) 처리, 서버 분산(트래픽 관리) → 클러스터 외부
4. 복호화된 HTTP 데이터를 SCG에 전달 → 클러스터 내부
5. SCG가 알맞은 api로 Routing & Load Balancer & JWT 인증/인가 검사 기능 수행
6. 콘서트 정보와 대기열은 Redis의 캐싱과 큐 기능 사용하여 관리
7. 예매 순서가 된 유저는 MQ(Message Queue) 기능을 사용하여 비동기 처리
8. 예매가 완료되면 DB에 저장
