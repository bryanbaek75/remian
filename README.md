# REMIAN

REMIAN(Service Generation Context Management Engine)은 **Codex, Claude Code** 같은 Agentic Coding 환경에서 서비스/솔루션을 만들 때 필요한 컨텍스트를 체계적으로 수집·정리·적용·업데이트하기 위한 엔진입니다.

단순 문서 저장소가 아니라, 에이전트가 실제 구현에 바로 사용할 수 있는 형태로 컨텍스트를 관리합니다.

---

## Why REMIAN

서비스를 빠르게 생성할 때 가장 큰 실패 요인은 다음과 같습니다.

- 팀/조직의 개발 표준을 반영하지 못함
- UI/UX 스타일 일관성 붕괴
- 도메인 규칙/정책 누락
- 데이터 모델 및 규제 요건 해석 오류
- 인증/보안 요구사항 적용 누락

REMIAN은 위 문제를 줄이기 위해 컨텍스트를 자산화하고, 에이전트가 재사용 가능한 단위로 제공합니다.

---

## Core Context Assets

REMIAN이 관리하는 대표 컨텍스트는 다음과 같습니다.

- Development Standards (코딩 컨벤션, 아키텍처 가이드, 테스트 정책)
- UI Style Guide (디자인 토큰, 컴포넌트 규칙, 접근성 가이드)
- Domain Rule Set (업무 규칙, 상태 전이 규칙, 검증 규칙)
- Policy (조직 정책, 배포 정책, 데이터 보존 정책)
- Data Model (엔티티, 스키마, 관계, 이벤트 모델)
- Regulation & Compliance (산업 규제, 감사 기준)
- Security & Authentication (인증/인가, 비밀관리, 보안 통제)

---

## Key Capabilities

1. **Context Ingestion**
   - 문서/정책/규칙을 표준화된 포맷으로 수집
2. **Context Structuring**
   - 서비스 생성에 필요한 관점으로 분류(도메인/기술/정책/규제)
3. **Context Retrieval for Agents**
   - 에이전트가 작업 맥락에 맞는 컨텍스트를 정확히 로드
4. **Context-aware Service Generation**
   - 컨텍스트 기반으로 초기 서비스 골격/컴포넌트/워크플로 생성
5. **Context Lifecycle Update**
   - 변경 이력 추적 및 버전 관리

---

## Operating Model: Tool + Skill

REMIAN은 **Tool**과 **Skill** 두 형태로 사용할 수 있습니다.

- **Tool**: 자동화 파이프라인 또는 실행 가능한 명령 기반 인터페이스
- **Skill**: 에이전트가 반복적으로 적용할 수 있는 작업 규칙/워크플로 패키지

또한 컨텍스트 업데이트 역시 Tool/Skill을 통해 수행하여,
운영 중인 서비스와 컨텍스트 자산을 지속적으로 동기화합니다.

---

## Use Cases

### 1) Greenfield Service Bootstrap

- 입력: 도메인 개요 + 조직 개발 표준 + 보안 정책
- 결과: 표준화된 폴더 구조, 기본 인증 구조, 공통 컴포넌트, 초기 데이터 모델을 갖춘 서비스 스캐폴드 생성

### 2) Regulated Domain Service (Fin/Health/Public)

- 입력: 규제 문서 + 감사 항목 + 내부 정책
- 결과: 규제 체크리스트 반영, 감사 가능한 로깅/추적 체계, 정책 기반 접근 제어가 적용된 서비스 생성

### 3) UI/Design System Consistent Product Line

- 입력: 디자인 시스템 토큰 + UI 컴포넌트 가이드
- 결과: 팀/제품 간 시각적 일관성을 유지하는 화면/컴포넌트 자동 생성

### 4) Multi-team Standardization

- 입력: 팀별 상이한 개발 가이드
- 결과: 공통 표준 컨텍스트로 통합 후, 서비스 생성 시 일관된 코드 품질/구조 확보

### 5) Continuous Context Update

- 입력: 정책/규칙/보안 요구 변경사항
- 결과: Tool/Skill 기반 업데이트를 통해 기존 서비스에 영향 분석 및 점진 반영

---

## Expected Outcomes

- 서비스 생성 속도 향상
- 품질 및 일관성 개선
- 규제/보안 리스크 감소
- 지식의 개인 의존도 축소
- 컨텍스트 중심의 지속 가능한 서비스 운영

---

## Vision

REMIAN의 목표는 “에이전트가 단지 코드를 생성하는 것을 넘어,
**조직의 표준·규칙·정책·규제를 내재화한 서비스**를 안정적으로 생성”하도록 만드는 것입니다.

