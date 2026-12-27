# ZeniManager

ZeniManager는 취업 상담사가 내담자의 구직 활동과 상담 일정을 관리하는 앱입니다. 웹과 데스크톱에서 상담 이력을 확인하고 연령대나 학력이 비슷한 내담자의 취업 성공사례를 찾아볼 수 있습니다.

[팀 원본 저장소](https://github.com/SuranS2/ZeniManager) / [포트폴리오에서 개인 기여 보기](https://github.com/gmkoo-d3v/portfolio#zenimanager) / [팀 프로젝트 당시 문서](README.team.md)

## 로컬 실행

아래 예시는 Node.js 22.12 이상과 pnpm 10.4.1을 기준으로 합니다. 저장소 루트에서 의존성을 설치하고 웹 개발 서버를 실행합니다.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

웹은 기본적으로 [http://localhost:5173](http://localhost:5173)에서 열립니다. 데스크톱 앱을 개발할 때는 `pnpm electron:dev`를 실행합니다. 이 명령이 5181번 포트에서 개발 서버를 시작하고 Electron 창을 엽니다.

<details>
<summary>상담사 업무 대시보드 보기</summary>

![담당 내담자 수, 취업 완료 인원, 후속 상담 대상과 구직준비도 점수를 보여 주는 대시보드](docs/ppt/counselor-dashboard.png)

</details>

## Supabase 연결

로그인과 데이터 조회에는 앱이 사용하는 테이블이 준비된 Supabase 프로젝트와 테스트 계정이 필요합니다. 로그인 화면에서 **Supabase 연결 설정**을 열고 **Supabase URL**과 **Supabase Anon Key**를 입력한 뒤 저장합니다.

> **기존 DB에 `supabase_setup.sql`을 실행하지 마세요.** 이 초기 스크립트에는 테이블 삭제 구문이 있습니다. 스크립트가 만드는 `clients`, `sessions`와 현재 대시보드가 조회하는 `client`, `counsel_history`, `user`의 구조도 다릅니다. 이 파일 하나로 현재 앱의 DB를 구성할 수 없습니다.

유사 사례 검색에는 pgvector와 OpenAI 임베딩을 사용합니다. [사례 테이블](supabase/sql/employment_success_case.sql)과 [검색 함수](supabase/sql/employment_success_case_search.sql), 사례를 [동기화](supabase/functions/sync-employment-success-case/index.ts)하고 [검색](supabase/functions/search-employment-success-case/index.ts)하는 두 Edge Function이 필요합니다.

## 기능별 코드

| 기능 | 동작 | 관련 코드 |
| --- | --- | --- |
| 상담사 대시보드 | 담당 내담자의 진행 단계와 구직준비도 점수를 집계하고 일정과 메모를 관리합니다. | [화면](client/src/pages/counselor/Dashboard.tsx) / [데이터 조회](client/src/lib/api.dashboard.ts) |
| 내담자 상세 | 상담 이력과 분석 결과를 확인하고 유사 취업사례의 적합도와 일치 조건을 봅니다. | [상세 화면](client/src/pages/counselor/ClientDetail.tsx) / [사례 카드](client/src/pages/counselor/EmploymentSuccessCaseCard.tsx) |
| 관리자 대시보드 | 사업 현황과 상담사별 실적을 확인합니다. | [관리자 화면](client/src/pages/admin/AdminDashboard.tsx) |
| 데스크톱 실행 | Electron 창을 열고 React 화면과 연결합니다. | [메인 프로세스](electron/main.cjs) / [빌드 가이드](ELECTRON_BUILD.md) |

## 테스트와 타입 검사

```bash
pnpm test
pnpm check
```

Vitest 테스트 37개가 통과했습니다. TypeScript 5.9.3으로 검사했을 때는 내담자 데이터의 필드명과 타입 불일치 등을 포함해 23건의 오류가 남아 있습니다.

## 이 포크의 범위

팀 프로젝트에서 맡은 부분은 상담사 대시보드, 유사 취업사례 검색, Electron 로그인 후 세션 복구입니다. 세션 복구 문제의 증상과 수정 내역은 [이슈 36](https://github.com/SuranS2/ZeniManager/issues/36)과 [PR 38](https://github.com/SuranS2/ZeniManager/pull/38)에서 확인할 수 있습니다.
