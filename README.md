# GamingHub 아키텍처 리뷰

---

## 1. 서비스 개요

- **규모**: 평균 3,000 RPS, 피크 5,000 RPS
- **국가**: 전 세계 서비스, 11개국 집중
- **배포**: EKS (us-east-1 + eu-west-1) Active-Active
- **라우팅**: Route53 Latency-based routing
- **캐시 키**: ~500K keys (TV모델 × 국가 × FW버전 × 언어)

---
### 캐시 무효화 & 인시던트 대응을 위한 아키텍처 설계
- TTL 약 1시간 (55분 + 5분 이내 무작위)
- Data API와 Open API 양측 캐시에 유지
- 키 풀이 매우 넓어서 무효화 폭풍 예측 어려움
- 배치작업이 짧은 시간 내 GHS DB에 데이터 기록 → Data API가 Redis에 기록 → 무효화 폭풍 원인

### Action Items (완료)
1. Cache Invalidation Storm 완화 방안 및 ElastiCache parameter 검토
2. ALB Ingress Controller Mode / EKS Scaling Option 및 파라미터 검토
3. Route53 Geolocation + Health Check 제안 리포트
4. 아키텍처 리뷰 토픽 분리 및 후속 세션 스케줄링
5. OpenSearch 마이그레이션 지원 별도 세션

---

## 2. 질문지 발송 

**캐시 무효화 관련:**
1. 캐시 무효화 시 삭제(DEL)인지 TTL 만료인지?
2. Batch가 DB Writer에 쓴 후 무효화 트리거 방식 (Aurora, DynamoDB 각각)
3. 무효화 시기, 국가별 시차 여부
4. 반드시 즉시 invalidation 해야 하는지? staleness 허용 기준?
5. Batch 대량 기록 시 볼륨 및 Time

**캐시 구조 관련:**
6. 데이터 타입 String 맞는지?
7. L1/L2 무효화 동시 여부
8. Cache miss 시 동시 요청 제어 (single-flight/lock)?
9. Pipeline/Transaction 사용 여부?
10. 만료된 키 대량 re-write 구조?

**EKS 관련:**
11. Self-managed Node 사용 이유
12. Ingress Controller Instance Mode 사용 이유
13. CoreDNS Add-on / Autoscaling 여부

**기타:**
14. ELK ElasticSearch가 EC2/EKS 어디서 운영?

**공유 요청:**
- 총 키 카디널리티 수
- timestamp 변경 전/후 키 구조 예시
- DB connection pool 설정값
- Storm 시 병목 메트릭

## 3. 1차 가이드 

파일: `gaminghub-guide-email.html`

### 1. Cache Invalidation Storm 시 DB 보호 전략
- **DB 사이징**: Storm 시 Aurora Reader가 cache miss 전체 부하를 감당할 수 있는 사이징
- **백프레셔 관리**: 국가별/테이블별 구간 분리, staleness 5분 활용, micro-batch/Queue

### 2. Route53 라우팅 개선
- Geolocation + Failover Health Check 계층화
- 별첨: R53-Geolocation-Healthcheck-DR-Guide.html

### 3. 애플리케이션 레벨 검토 패턴 (참고)
- Single-flight / Lock
- Cache 직접 업데이트 (Overwrite)
- 국가별/테이블별 Manifest 분리
- Cache Pre-warming

---

## 4. 2차 가이드 — Follow-up 답변 (SA → 고객)

파일: `gaminghub-followup-guide.html`

### Q1 답변: Auto Failover
- In-place 가능 (`modify-replication-group --automatic-failover-enabled`)
- 활성화 자체 수 초, 실제 failover 60~120초 (DNS 포함)
- 트래픽 적은 시간에 권장

### Q2 답변: Cluster Mode 제약 검토
- **Multiple DB: ✅ Valkey 9.0 (ElastiCache 2026.05~)에서 해결** (`cluster-databases` 설정)
- CROSSSLOT: ❌ 여전. Hash tag 또는 Pipeline GET 분리
- Read/Write 분리: ✅ 문제 없음
- 권장 경로: 1단계 Auto Failover → 2단계 Valkey 9.0 업그레이드 → 3단계 Cluster Mode 전환

### Q3 답변: TV 클라이언트
- Failover 60~120초 → 10초 단일 retry 실패 가능. Retry 횟수 확인 필요
- Connection Acquire Timeout 55초 → 3~5초 권장 (fast-fail)
- ElastiCache Durability (2026.06~) 참고

### Q4 답변: ALB Instance → IP Mode
- 새 ALB (IP Mode) + R53 Weighted Routing 점진 전환 (0→10→50→100)
- CloudWatch 메트릭 15개월 보존 (히스토리 유실 걱정 불필요)
- Ingress Group은 반드시 새 그룹명으로
- 전환 순서: ALB 전환 먼저 → R53 정책 변경은 그 다음 (동시 변경 비권장)

### 전체 권장 실행 순서
1. Auto Failover + Multi-AZ 활성화 (eu-west-1) — 낮음
2. Connection Acquire Timeout 단축 (55초 → 3~5초) — 낮음
3. API exponential backoff (진행 중) — 중
4. ALB Instance → IP Mode 전환 — 중
5. R53 Geolocation + Health Check — 중 (ALB 전환 후)
6. Valkey 9.0 + Cluster Mode Enabled — 중 (업그레이드 후)

---

## 5. 관련 파일 목록

| 파일 | 내용 |
|------|------|
| `gaminghub-guide-email.html` | 1차 가이드 (DB 보호 + R53 + 앱 패턴) |
| `gaminghub-followup-guide.html` | 2차 가이드 (Follow-up 질문 4개 답변) |
| `R53-Geolocation-Healthcheck-DR-Guide.html` | R53 구성 가이드 (별첨) |

