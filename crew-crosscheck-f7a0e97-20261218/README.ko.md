# Corral Crew 블라인드 교차검증: 공개 증거

기준: [Corral develop f7a0e973](https://github.com/fromiron/corral/commit/f7a0e97361d2b02a898797f1061cc4abe1ecaed4), 2026-12-18 JST. 격리한 실제 Studio/Chromium과 로컬 합성 모델·ACP로 재현했다. 실제 사용자, 자격증명, 외부 호출, 운영 데이터는 사용하지 않았다. 캡처는 합성 환경 화면이며, 실행 결과는 요청과 실행 상태를 관찰해 아래에 요약했다. 이전 판정과 증거를 보지 않은 다른 리뷰어가 동일 현상을 독립 확인했다. 캡처만으로 요청의 실제 실행 모드·버전을 확정하지 않았고 실행 기록과 대조했다.

## A1 · [P1][Crew] 선택 저장이 끝나기 전에 보내면 이전 Crew로 실행됨

- **재현:** 입력창에서 Crew를 선택·변경·해제한 다음 저장 응답이 돌아오기 전에 기존 보내기 버튼으로 전송한다. 합성 테스트에서 설정 저장 응답만 300ms 또는 1,500ms 지연시켰다.
- **실행 관찰·대조:** 6/6: 없음→A는 없음, A→B는 A, A→없음은 A로 접수됐다. 두 지연 길이에서 같았다. 저장이 완료된 뒤 보내는 같은 요청은 새 선택을 따랐다. 기본 로컬 응답 속도의 표준 클릭 대조에서도 새 Crew가 접수됐다.
- **수용 기준:** 선택이 확정되기 전 클릭과 Enter가 이전 Crew로 실행하지 않아야 한다. 보류 또는 명확한 비활성 안내, 저장 실패 시 초안·첨부 보존과 재시도, 저장 완료 후 의도한 설정으로 정확히 한 번 접수를 검증한다. #476은 권한 저장을 다룬 별도 이슈다.
- **원인 후보:** [Crew 선택 저장](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/crewSelection.ts#L44-L62) · [컴포저의 선택 처리](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/Composer.tsx#L329-L340)

[A1-send-after-select.png](./A1-send-after-select.png)

## A2 · [P1][Crew] 검토 화면의 ‘Send for changes’가 새 요청에서 Flow를 Roles로 바꿈

- **재현:** 저장 Crew의 실행 방식을 Flow로 고른다. 활성 Run이 없는 상태에서 Changes → Review로 가서 합성 파일의 변경에 코멘트를 달고 ‘Send for changes’로 새 요청을 시작한다. 같은 조건에서 메인 컴포저로 보내는 경로를 대조한다.
- **실행 관찰·대조:** 메인 전송은 같은 Crew ID와 Flow를 전달해 저장 그래프를 실행했다. 검토 화면은 Crew ID만 유지하고 Flow를 누락해 Conversation/Roles로 실행했다. 명시적 Roles에서는 두 경로가 일치했다. 활성 실행에 피드백을 합류시키는 동작은 대상이 아니다.
- **수용 기준:** 새 Run을 시작하는 양쪽 동선이 같은 Crew·실행 모드 설정을 전달하고 결과 Trace가 일치해야 한다. Roles를 명시한 대조군과 활성 Run 합류 동작은 바뀌지 않아야 한다.
- **원인 후보:** [검토의 새 요청 구성](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/pages/changes/CommentsPanel.tsx#L193-L205) · [컴포저 전송 구성](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/composer/send.ts#L215-L224)

[A2-before-review-send-flow.png](./A2-before-review-send-flow.png)

## A3 · [P1][Crew 템플릿] 연결된 모델이 있어도 Single agent 기본 템플릿을 실행할 수 없음

- **재현:** 기본 이름이 아닌 모델 프로필 하나가 이미 연결되어 일반 대화가 가능한 합성 환경을 만든다. Library의 기본 Single agent 템플릿을 저장한 뒤 Roles와 Flow에서 각각 시작해 본다.
- **실행 관찰·대조:** 템플릿에 없는 model-a가 지정되어 두 모드 모두 보내기를 막고 ‘Connect a model’만 제안했다. 블라인드 대조에서 역할에 기존 연결 모델을 배정하면 전송이 활성화되고 합성 실행이 완료됐다. 초기 감사 대조에서는 활성화·모델 호출까지만 확인했다.
- **수용 기준:** 신규 템플릿에서 유효한 기본 연결을 활용하거나 역할에 연결을 지정하도록 안내한다. 준비된 프로필 하나·모델 없음·이미 의도적으로 고정된 기존 Crew를 구분하고 기존 모델 연결을 자동 덮어쓰지 않는다. #370의 전역 프로필 관리와 별개로 템플릿 시작 동선을 다룬다.
- **원인 후보:** [초기 역할 기본값](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/packages/react/src/editor/model.ts#L195-L207) · [Single agent 템플릿](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/demo/templates.ts#L24-L34)

[A3-stock-blocked.png](./A3-stock-blocked.png)

## A4 · [P1][Crew·ACP] 외부 ACP 역할의 미사용 Pi 프로필 때문에 전송 차단됨

- **재현:** 로컬 모형 ACP가 응답하는 상태에서 저장 Crew의 해당 역할에 더는 쓰지 않는 Pi 프로필명이 남아 있도록 구성한다. 일반 Pi 대화용 연결은 정상으로 둔다. 같은 Crew의 Roles와 Flow 준비 상태를 각각 본다.
- **실행 관찰·대조:** Studio는 두 모드에서 그 Pi 프로필을 연결하라고 표시하며 전송을 막았다. 동일 설정으로 정상 로컬 실행 경로를 이용한 독립 대조에서 Roles와 Flow가 모두 성공 상태에 도달했다. 실제 공급자 인증이나 접근권한 우회를 검증한 것은 아니다.
- **수용 기준:** 역할별로 실제 사용 드라이버의 연결만 검사한다. 정상 ACP 단독/혼합 Crew가 불필요하게 막히지 않고, 실제 ACP 또는 실행에 쓰는 Pi 연결이 없으면 해당 역할·연결을 명시해 정상적으로 차단한다.
- **원인 후보:** [Studio 역할 목록](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/useModels.ts#L93-L116) · [Composer 준비 상태](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/composer/availability.ts#L82-L100) · [서버 모델 준비](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/packages/core/src/model-profiles.ts#L18-L24)

[A4-flow-stale-unused-pi.png](./A4-flow-stale-unused-pi.png)

## C1 · [P2][Crew 대기열] Start now가 대기 요청 대신 현재 컴포저의 Crew로 준비 상태를 판단함

- **재현:** 정상 Crew A·Flow 요청을 대기시킨 뒤, 새 입력용 Crew만 모델이 미연결인 B로 변경한다. 동일 대기 항목의 수동 시작과 정상 자동 소비를 비교한다.
- **실행 관찰·대조:** A로 저장된 동일 항목은 B가 선택된 상태에서 수동 시작이 비활성이지만 자동 소비로는 A를 사용해 성공했다. 반대 조건(저장된 항목 B/현재 A)에서는 버튼이 활성인데 서버는 정상 거절했다. 대기 등록 직후 자동으로 반드시 실행돼야 한다는 주장은 아니다.
- **수용 기준:** 수동 버튼과 실제 시작은 해당 대기 항목에 저장된 설정으로 판단한다. A/B 양방향, 선행 실행 종료 후 자동 소비, 중복 클릭 방지, 현재 초안 보존을 검사한다. #143의 종료된 스티어링 초안 가드와 원인이 다른 후속 사례다.
- **원인 후보:** [현재 컴포저 준비 상태](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/composer/availability.ts#L95-L106) · [대기 카드에 적용](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/Composer.tsx#L1677-L1686) · [저장 요청 시작](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/composer/queue.ts#L46-L94)

[C1-blocked.png](./C1-blocked.png) · [C1-ready-before.png](./C1-ready-before.png)

## C2 · [P2][Crew 통계] 채팅 Flow 완료가 저장 Crew 버전별 Run stats에서 누락됨

- **재현:** 같은 저장 Crew r1과 로컬 합성 모델로 채팅 Flow를 완료하고 편집기의 해당 버전 Run stats를 확인한다. 이어 같은 r1 직접 실행을 완료해 비교한다. 두 실행 모두 제품의 실실행 경로를 사용했고 외부 호출은 하지 않았다.
- **실행 관찰·대조:** 채팅 Flow 완료 뒤 전체 이력엔 실행이 있지만 r1 집계는 0이었다. r1 직접 실행 완료 후 1이 되었고 직접 실행만 포함됐다. 새 블라인드 실험의 독립 Crew 두 개에서 동일. mock 대조는 집계되지 않았다.
- **수용 기준:** 채팅 Flow와 직접 Run을 각각 한 번 완료하면 실제 사용된 같은 revision에 2회가 나타나야 한다. mock·진행 중·다른 revision·Roles를 합산하지 않고, 나중에 Crew를 편집해도 과거 실행 출처가 달라지지 않는다.
- **원인 후보:** [채팅 Flow 정의 구성](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/packages/core/src/auto-team.ts#L850-L881) · [실행 출처 기록](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/packages/core/src/coordinator.ts#L3491-L3499) · [버전별 통계 필터](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/packages/core/src/run-stats.ts#L124-L132)

[C2-only-chat.png](./C2-only-chat.png) · [C2-paired.png](./C2-paired.png)

## C3 · [P2][Crew Roles] Roles가 사용하지 않는 저장 Advisor의 미연결 모델 때문에 전송 차단됨

- **재현:** 정상 writer와 모델 프로필이 없는 저장 Advisor를 가진 합성 Crew를 고른다. 동일 초안에서 Roles와 Flow의 보내기 상태를 서로 비교한다.
- **실행 관찰·대조:** 두 모드에서 ‘Optional Advisor’ 미연결로 전송이 막혔다. 독립 대조에서 같은 Roles 요청은 Assistant+writer로 완료됐고 Advisor는 해당 실행 구성에 없었다. Flow에서는 Advisor 연결이 필요한 것이 정상이며, 연결을 고친 Flow에서 writer와 Advisor가 모두 실행됐다.
- **수용 기준:** Roles 준비 검사는 Roles가 실제로 사용하는 역할만 대상으로 삼는다. Flow에서 쓰는 Advisor 연결 요구는 유지한다. 동일 Crew·초안에서 Roles 정상/Flow 차단과 모델 수정 뒤 Flow 정상 실행을 검증한다.
- **원인 후보:** [Roles 목록에서 Advisor 제외](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/packages/core/src/auto-team.ts#L532-L550) · [모드 구분 없는 역할 목록](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/useModels.ts#L93-L117) · [준비 상태 검사](https://github.com/fromiron/corral/blob/f7a0e97361d2b02a898797f1061cc4abe1ecaed4/apps/studio/src/workbench/session/composer/availability.ts#L82-L94)

[C3-roles.png](./C3-roles.png) · [C3-flow.png](./C3-flow.png)
