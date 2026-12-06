# StockRush

[![CI](https://github.com/cyson21/stockrush/actions/workflows/ci.yml/badge.svg)](https://github.com/cyson21/stockrush/actions/workflows/ci.yml)

주문·재고·결제를 별도 서비스로 나눈 Spring Boot 쇼핑몰 백엔드입니다. 동시에 여러 주문이 들어와도 보유 재고보다 많이 팔지 않도록 했습니다. 주문을 취소한 뒤 결제가 승인돼도 주문은 다시 확정되지 않습니다.

[로컬 데모 실행](#실행) · [서비스별 테스트 구성](docs/test-strategy.md) · [설계 선택과 이유](#설계-선택과-이유)

## 풀려던 문제

주문 저장, 재고 예약, 결제 승인, 이벤트 발행을 서로 다른 서비스에서 처리하므로 하나의 로컬 DB 트랜잭션으로 묶을 수 없습니다. 그래서 중간에 하나만 실패해도 재고는 빠졌는데 주문은 대기 중인 식으로 데이터가 어긋납니다. 요청이 중복되거나 중간에 실패해도 보유 수량보다 많이 판매되지 않고, 결제 결과에 맞게 주문을 확정하거나 취소하며, 발행하지 못한 이벤트는 다시 보낼 수 있어야 했습니다.

## 구조

외부 요청은 Gateway에서 인증과 권한을 확인한 뒤 주문, 재고, 결제 서비스로 전달합니다. 각 서비스는 상태 변경과 함께 후속 이벤트를 저장하고, Kafka를 통해 출고·프로모션·조회용 데이터 처리에 필요한 이벤트를 전달합니다. 서비스마다 PostgreSQL 스키마를 두고 Flyway로 관리합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/stockrush-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/stockrush-architecture.svg">
  <img alt="StockRush 구조도: 실선은 클라이언트에서 Gateway를 거쳐 주문·재고·결제 서비스로 가는 HTTP 요청을, 점선은 각 서비스가 DB에 저장한 이벤트가 Kafka를 거쳐 출고·프로모션·조회 모델로 전달되는 흐름을 나타냅니다." src="docs/assets/stockrush-architecture-dark.svg">
</picture>

**실선**은 사용자가 보낸 요청, **점선**은 각 서비스가 저장한 처리 결과가 Kafka를 통해 다른 서비스로 전달되는 흐름입니다.

- 외부 요청은 모두 Gateway로 들어옵니다. 내부 서비스에는 인증된 사용자와 역할, 요청을 추적할 ID를 넘깁니다.

## 설계 선택과 이유

- **서비스별로 책임을 나눴습니다.** 재고 수량은 재고 서비스가, 결제 승인 결과는 결제 서비스가 관리합니다. 공통 설정을 한곳에서 관리하는 편의성보다 각 서비스를 따로 실행하고 데이터 관리 책임을 분명히 하는 게 중요해, Spring Boot 프로젝트와 DB 스키마를 서비스별로 나눴습니다. [서비스별로 프로젝트를 나눈 이유](docs/adr/0003-independent-services.md)
- **서비스는 처리 결과를 Kafka로 전달합니다.** 재고와 결제가 서로 다른 시점에 끝나거나 중간에 실패할 수 있어, 주문 서비스가 재고·결제 서비스를 차례로 직접 호출하는 대신 각 서비스의 처리 결과를 이벤트로 받도록 했습니다. 주문 서비스는 그 결과에 따라 주문을 확정하거나 취소합니다(Saga). 이미 취소되거나 확정된 주문은 상태 변경 대상에서 제외하므로, 결제 승인이 뒤늦게 와도 취소가 되돌아가지 않습니다. [Kafka로 서비스 간 이벤트를 전달하기로 한 이유](docs/adr/0001-kafka-based-msa.md)
- **이벤트를 먼저 저장하고 나중에 보냅니다.** 주문 상태는 저장됐는데 후속 이벤트가 사라지는 일을 막기 위해, 같은 트랜잭션에서 상태와 이벤트를 함께 저장합니다(Outbox). 발행 작업은 저장이 끝난 이벤트를 Kafka로 보내고, 수신 서비스는 이미 처리한 이벤트 ID를 건너뜁니다. [Outbox 저장·발행과 중복 처리 방지](docs/architecture/outbox.md)

## 실패 상황별 결과

| 상황 | 결과 |
|---|---|
| 같은 멱등 키로 주문을 다시 요청 | 주문은 한 건만 생성됩니다 |
| 재고보다 많은 수량의 주문이 동시에 들어옴 | 완료된 주문의 수량은 초기 재고를 넘지 않고, 남은 예약도 해제됩니다 |
| 결제가 실패하거나 지연된 결제를 취소함 | 주문을 취소하고 예약했던 재고를 복구합니다 |
| 로컬 Kafka 브로커 일시 중단 | 발행하지 못한 이벤트는 DB에 남습니다. 브로커가 돌아오면 자동 재시도가 남은 이벤트를 다시 보내고, 재시도 한도를 넘겨 실패로 남은 이벤트는 관리자가 재처리합니다. |
| 고객이 관리자 API나 남의 주문에 접근 | Gateway와 서비스 양쪽에서 거절됩니다 |

Kafka로 이벤트를 보내지 못하면 다음 시도 시각을 기록합니다. 재시도 한도를 다 쓰면 자동으로 다시 보내지 않고 실패 상태(`FAILED`)에 남깁니다. 관리자는 발행 대기(`PENDING`)와 실패 이벤트를 조회할 수 있고, 다시 보내려면 실패 이벤트를 발행 대기 상태로 돌려놓습니다.

## 검증과 한계

### 확인한 방법

결제와 출고는 테스트용으로 재현했습니다. 로컬 Docker Compose에서 Kafka 브로커 한 개를 멈췄다가 다시 올린 실행에서는 주문이 확정됐고, 그때 쌓인 발행 대기 이벤트가 모두 처리됐습니다. [로컬 Kafka 중단·복구 기록](docs/runbooks/local-e2e.md#kafka-outage-recovery)

| 검증 | 확인한 내용 |
|---|---|
| 서비스 통합 테스트 | 주문과 Outbox 저장, 재고 예약과 해제, 결제 결과에 따른 주문 상태 변경을 PostgreSQL에서 확인 |
| 로컬 통합 시나리오 | 정상·실패·지연 결제와 같은 멱등 키의 재요청 이후 주문 상태, 재고 수량, 서비스별 발행 대기 이벤트를 함께 확인 |
| 같은 상품(SKU)의 동시 주문 | 완료·취소 건수, 판매 가능 재고(`availableQuantity`), 예약 재고(`reservedQuantity`), 발행 대기 Outbox 수의 변화(`pendingOutboxDelta`)를 확인 |
| Kafka 중단 복구 | 로컬 Kafka 브로커 한 개를 중단한 동안 발행 대기 이벤트가 남고, 재개 후 해당 실행에서 추가된 대기 이벤트가 모두 처리되는지 확인 |
| 외부 API 접근 경로 | 고객·관리자 API가 Gateway로만 들어오도록 구성됐는지 정적 검사 |

### 대표 코드와 테스트

- **취소 뒤에 도착한 결제 승인** — 취소된 주문에 결제 승인 이벤트를 보내도 상태가 바뀌지 않는지 확인합니다. [주문 상태 변경 코드](services/order-service/src/main/java/com/stockrush/order/application/OrderSagaEventHandler.java) · [취소된 주문에 결제 승인이 도착하는 테스트](services/order-service/src/test/java/com/stockrush/order/application/OrderSagaEventHandlerIntegrationTest.java)
- **이벤트를 보내지 못했을 때** — 테스트용 발행기에 오류를 내서 다음 시도 시각이 기록되는지, 재시도 한도에 도달하면 실패 상태가 남는지 확인합니다. [Outbox 발행 코드](services/order-service/src/main/java/com/stockrush/order/infra/outbox/OutboxRelayService.java) · [이벤트 발행 실패 및 재시도 테스트](services/order-service/src/test/java/com/stockrush/order/infra/outbox/OutboxRelayServiceIntegrationTest.java)
- 코드: [주문과 이벤트를 함께 저장하는 코드](services/order-service/src/main/java/com/stockrush/order/application/PersistentCreateOrderService.java) - 주문과 Outbox를 한 트랜잭션에 저장합니다.
- 테스트: [주문 중복 저장 방지 테스트](services/order-service/src/test/java/com/stockrush/order/infra/persistence/PersistentCreateOrderServiceIntegrationTest.java) - 중복 키가 들어왔을 때 PostgreSQL에 무엇이 남는지 확인합니다.

### 해 보지 않은 것

- 결제와 출고는 내부 시뮬레이션입니다. 실제 PG나 물류 시스템과는 연동하지 않았습니다.
- 로컬에서 정해진 시나리오만 돌려 봤습니다. 대규모 트래픽, 처리량, 지연 시간은 재지 않았습니다.
- Kafka는 로컬 브로커 한 개를 일시 중단했다가 재개하는 경우만 확인했습니다. 여러 브로커의 장애나 장시간 중단은 검증하지 않았습니다.
- 관리자 재처리 이력은 DB에 기록하지만, 조직 차원의 승인·감사 절차는 구현하지 않았습니다.
- kind를 이용한 Kubernetes 구성은 로컬에서 재현하기 위한 것입니다. 운영 Kubernetes에서 실행한 것은 아닙니다.

## 실행

Docker Engine, Docker Compose v2, `curl`, Python 3가 필요합니다. 아래 명령은 저장소의 최상위 폴더에서 Bash로 실행합니다.

```bash
(
  set -e
  trap './scripts/demo-down.sh' EXIT
  ./scripts/demo-up.sh
  ./scripts/demo-smoke.sh
)
```

Kafka 중단 복구는 따로 실행합니다.

```bash
(
  set -e
  trap './scripts/demo-down.sh' EXIT
  ./scripts/demo-up.sh
  ./scripts/demo-smoke.sh --kafka-outage
)
```

동시 주문과 서비스별 테스트 방법은 [로컬 통합 테스트 실행 방법](docs/runbooks/local-e2e.md), 테스트 구성은 [테스트 구성 안내](docs/test-strategy.md)에 있습니다.

[웹 포트폴리오에서 프로젝트 상세 보기](https://cyson21.github.io/projects/stockrush/)
