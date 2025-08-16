# SCO-pro

PRD: 장기 학업·성적·포트폴리오 관리 서비스
문서 메타
문서 상태: v1.0 (초안)

문서 목적: 학생(초등–대학), 학부모, 과외 선생을 위한 학업 기록·분석·수업 관리 제품의 요구사항 정의

최신 업데이트: 2025-08-16 (Asia/Seoul)

1) 제품 개요
학생이 초등학교부터 대학교까지 장기간의 학습 여정을 한곳에 기록하고, 학부모는 데이터 기반 성과 추세를 확인하며, 과외 선생은 수업·출석·과제·상담을 효율적으로 관리하는 웹/모바일 서비스.

2) 문제정의 (Pain Points)
학생: 흩어진 기록(성적·활동·습관) 때문에 회고·성장관리 어려움.

학부모: 장기 추세와 비교 지표 부족으로 객관적 판단/상담이 어려움.

과외 선생: 출결·과제·상담·수업일지 등 행정 업무가 파편화되어 시간 소모.

3) 목표 & KPI
학생 리텐션 증가: 12주차 주간 재방문율 +15%p, 일일 체크리스트 완수율 45% 이상.

학부모 참여 강화: 월간 리포트 열람률 60%+, 상담 요청→실행 전환율 30%+.

선생 행정 시간 절감: 수업당 로그·출결·과제 등록 평균 3분 이내(기준선 대비 40% 절감).

4) 타깃 사용자
학생(초등–대학)

학부모(보호자)

과외 선생(1:1·소그룹)

5) 플랫폼
데스크톱 웹(Responsive Web)

모바일(반응형 우선, 필요 시 하이브리드 앱 확장)

6) 제약조건
학생 개인정보·학적·성적 데이터 보호 법규 준수(PIPA/국내법 및 GDPR 준수 원칙).

학교/학제 전환에도 데이터 연속성 보장(초→중→고→대).

7) 기술 스택(제안)
프런트엔드: React(웹) → React Native 또는 Capacitor로 하이브리드 확장 가능

백엔드: Node.js (NestJS) 또는 Django(대안)

데이터베이스: PostgreSQL(정형 성적/출결/스케줄) + S3 호환 스토리지(포트폴리오 파일)

호스팅/인프라: AWS (ECS/Fargate or EKS, RDS, S3, CloudFront, Cognito/IdP 연계) 또는 Firebase(초기 대안)

메시징/알림: SNS/SES(이메일) + FCM/APNs(푸시)

데이터 처리: Airflow(배치), DBT(모델링) 대안

8) 경쟁·레퍼런스
포트폴리오 UX: Notion

교사 상호작용: ClassDojo, Google Classroom

일상 트래킹 UI: MyFitnessPal
(레퍼런스는 영감용이며 기능·개인정보 취급은 본 문서 요구사항 우선)

9) 핵심 가치 제안 (Value Proposition)
장기성: 학제 전환에도 누적 기록과 비교가 가능.

가시성: 성적·습관의 추세를 한눈에, 설명 가능한 인사이트 제공.

효율성: 선생의 출결·과제·상담·일지를 한 화면에서 끝내는 워크플로우.

10) 사용자 여정(하이레벨)
학생: 매일 체크리스트 수행 → 과제 현황 확인 → 성취 배지 획득 → 장기 그래프 확인·회고

학부모: 월간 리포트 열람 → 하락 과목 알림 수신 → 상담 요청 → 계획 수립

선생: 수업 생성 → 출결 체크 → 과제 등록(다음 수업 전) → 수업일지 작성 → 학부모 상담 기록

11) 기능 요구사항
11.1 MVP(필수)
A. 성적 추세 그래프
목적: 기간별 상승/하락 시각화로 동기 부여 및 개입 시점 파악

사용자 스토리

학생: “과목별 성적이 이번 학기 어떻게 변했는지 보고 싶다.”

학부모: “과목·기간·평균 대비 우리 아이 위치를 알고 싶다.”

상세 요구

과목/학기/학교급 필터, 평균·백분위·등급 등 지표 선택

전년 동기 대비, 학급/학교 평균(옵션, 데이터 제공 시) 비교

변동 알림(임계치 설정)

수락 기준(AC)

성적 입력 즉시 5초 내 그래프 반영

라인/바 차트 전환, 최소 3개 과목 동시 표시

모바일에서도 360px 폭에서 스크롤·툴팁 정상

이벤트(분석)

grade_view, grade_compare, insight_alert_open

B. 일일 루틴 체크리스트(학생)
요구

사용자 정의 항목(예: 영어단어, 수학문제), 반복 주기, 리마인드

완료/미완료·연속 스트릭, 주간 달성률

AC

항목 추가/편집/삭제가 2탭 이내

오늘 달성률·스트릭 배지 표시

이벤트

routine_add, routine_complete, streak_achieved

C. 학년·학교별 성적 입력/저장
요구

학교명/학년/학기/과목/평가유형/점수/등급/백분위/비고

CSV 업로드(템플릿 제공), 수기 입력 병행

AC

유효성 검증(점수 범위, 중복 방지), 롤백 가능

누적 변환(등급↔점수) 규칙은 환경설정으로 관리

이벤트

grade_import, grade_create, grade_update

D. 포트폴리오(대내외 활동)
요구

활동명/기간/역할/성과(수치)/첨부(이미지·PDF·링크)/태그

타임라인/보드 뷰, 빠른 정렬·검색

AC

10MB 이미지, 20MB PDF 업로드 가능(초기)

공유용 링크(비공개/만료옵션) 생성

이벤트

portfolio_add, portfolio_share

E. 출석 체크(선생)
요구

수업 세션별 출결(출석/지각/결석/사유), 소그룹 지원

QR/코드 체크(향후), 수동 입력 기본

AC

출결 기록 15초 내 완료(그룹 5인 기준)

주차별 출결 리포트 CSV

이벤트

attendance_marked, attendance_export

F. 과제 등록(다음 수업 전)
요구

과제명/기한/설명/첨부/평가기준, 개별·그룹 할당

학생 체크·코멘트, 선생 피드백 루프

AC

마감 24/3/1시간 전 알림(사용자 설정)

완료율·지연율 요약

이벤트

task_assign, task_submit, task_overdue

G. 상담 요청(학부모↔선생)
요구

상담 주제/선호 시간/채널(전화/온라인), 일정 제안·확정

스레드형 메시지, 합의된 액션 아이템 기록

AC

제안→확정까지 최대 3번의 왕복에서 완료 가능

상담 메모는 권한 사용자만 열람

이벤트

consult_request, consult_confirm

H. 수업 후 일지(선생)
요구

목표 대비 달성도, 오늘 다룸, 과제 피드백, 다음 계획

템플릿/자동 완성(과제·출결 참조)

AC

수업 종료 후 5분 내 작성 완료 UX

학부모 열람 알림, 열람률 트래킹

이벤트

lessonlog_create, lessonlog_view_parent

11.2 향후(우선순위 B)
마감 알림 시스템(푸시/이메일)

Zoom/Discord 연동(수업 링크·출석 연계 가능)

AI 성과 패턴 제안(하락 요인·학습 루틴 추천)

내보내기 가능한 학생 리포트(PDF/공유 링크)

12) 정보 구조 & 데이터 모델
12.1 핵심 엔터티
User(공통) — Role: Student/Parent/Tutor

StudentProfile — School, GradeLevel, Enrollment

GradeEntry — {subject, term, score, grade, percentile}

RoutineItem — {title, schedule, streak}

Activity(Portfolio) — {title, role, metrics, files, tags}

Class(LessonGroup) — Tutor ↔ Students

Session(Lesson) — datetime, materials, link

Attendance — {status, reason}

Task — {assignee(s), due, attachments, status}

Consultation — {topic, proposals, confirmed_at, notes}

LessonLog — {summary, feedback, next_plan}

Notification — {type, channel, schedule}

Report — {period, metrics, export_link}

12.2 ER 개요(간단)
User(1) — (N)StudentProfile

Tutor(User) (1) — (N)Class — (N)StudentProfile (N:M through Enrollment)

Class(1) — (N)Session — (N)Attendance(학생별)

StudentProfile(1) — (N)GradeEntry / (N)RoutineItem / (N)Activity / (N)Task(assignee)

Session(1) — (N)LessonLog

Parent(User) (1) — (N)StudentProfile(보호자 링크)

12.3 데이터 수명주기
보존기간: 성적·출결·로그는 기본 5년(학교급 전환 시 지속); 사용자는 삭제 요청 시 복구 불가 파기(법규 우선).

백업: RPO 24h, RTO 4h 목표(초기).

13) 시스템 아키텍처(제안)
13.1 구성
Web App (React, SSR 가능)

API Gateway + App Server(NestJS)

RDS(PostgreSQL), Object Storage(S3)

Auth: Cognito/외부 IdP(OIDC) + RBAC

Queue/스케줄러: SQS + EventBridge/CloudWatch

Analytics: (초기) RDS/Redshift Serverless or BigQuery(대안)

CDN: CloudFront

13.2 예시 API(요약)
POST /grades/import, GET /grades?studentId=&term=

POST /routines, PATCH /routines/:id/complete

POST /classes/:id/sessions/:sid/attendance

POST /tasks, GET /tasks?assignee=

POST /consultations, POST /consultations/:id/confirm

POST /sessions/:id/logs

13.3 권한(RBAC)
학생: 본인 데이터 열람/입력(성적·루틴·과제 제출), 일지 읽기(허용 범위)

학부모: 자녀 데이터 열람, 상담 요청, 리포트 열람

선생: 담당 반/학생 데이터 쓰기(출결·과제·일지), 상담 응대

관리자: 사용자 관리, 정책·템플릿 관리, 로그 감사

14) 보안·컴플라이언스
14.1 기본
전송·저장 암호화(TLS1.2+, KMS 관리키, 필드 레벨 암호·토큰화)

비밀번호 해시(Argon2id/BCrypt), MFA 옵션

최소권한 원칙, 데이터 접근 감사로그(불변 스토리지)

미성년자 데이터 처리 동의/철회, 제3자 제공 고지

14.2 법규
국내 개인정보보호법(PIPA) 중심 준수, 해외 사용자 발생 시 GDPR 원칙 병행

데이터 국지화(리전 선택), DPA/서브프로세서 공개

데이터 주체 권리: 열람·정정·삭제·이동권 처리 SLA 14일 이내

14.3 위협 모델(요약)
위험: 계정 탈취, 과제 링크 통한 파일 유출, 과도한 권한 공유

대응: 세션 바인딩, 첨부 파일 SAS 서명·만료, 세분화된 스코프 토큰, 행위기반 이상탐지

15) 비기능 요구사항
성능: p95 API 응답 500ms 이하(읽기), 800ms 이하(쓰기)

가용성: 월 99.9%

확장성: 동시 접속 5,000명(초기), 수평 확장

접근성: WCAG 2.1 AA 목표(색약 모드, 키보드 내비게이션)

로컬라이제이션: ko 기본, en 확장

16) 인사이트 & 분석 설계
핵심 이벤트: 로그인, 성적 열람, 그래프 필터, 루틴 완료, 과제 제출, 상담 확정, 일지 열람

지표 파이프라인: 이벤트 → 스트리밍/배치 적재 → 주간 KPI 대시보드

인과 분석: 루틴 달성률 ↔ 성적 상승 상관 탐색(설명가능 지표)

17) 릴리즈 플랜(제안)
Phase 0 (4주)
사용자/권한/학생-보호자 링크, 성적 입력·그래프(MVP), 체크리스트, 기본 과제, 출결, 일지

이메일 인증, 기본 알림(이메일)

Phase 1 (6주)
상담 워크플로우, 포트폴리오 타임라인, CSV 임포트, 리포트 v1(PDF), 푸시 알림

Phase 2 (6–8주)
Zoom/Discord 연동, 비교지표 확장, AI 패턴 제안(설명/근거 제시), 관리자 콘솔, 감사로그

18) 품질보증 & 수락 테스트(샘플)
샘플 시나리오(성적 그래프)
Given 학생이 3개 과목 성적을 업로드

When 학기 필터를 변경

Then 그래프가 5초 내 갱신되고 과목별 추세선·백분위가 올바르게 표시

샘플 시나리오(상담 확정)
Given 학부모가 상담요청을 제출

When 선생이 3개 후보 중 1개를 확정

Then 학부모·선생 모두 확정 알림 수신, 캘린더(.ics) 다운로드 제공

19) 운영·관리
관리자: 사용자 초대/비활성화, 과목/학기 템플릿, 등급 변환 규칙 관리

백업/DR: RDS 일일 스냅샷, S3 버전닝·수명주기, DR 리전 복제(주 1회)

로깅/모니터링: OpenTelemetry + CloudWatch 또는 Datadog, 알림 온콜 규정

20) 리스크 & 대응
학교 데이터 포맷 다양성 → 표준 템플릿·매핑 도구 제공

미성년자 동의/철회 관리 복잡성 → 보호자 링크 필수, 동의 대시보드

선생별 워크플로우 편차 → 템플릿/프리셋 제공, 커스터마이즈 범위 제한

AI 추천의 설명가능성 이슈 → 규칙+통계 기반부터 시작, 근거·신뢰구간 표기

21) 비용(러프 가드레일)
인프라(초기): 월 300~700 USD (사용량 따라 가변)

파일 스토리지: 사용자당 월 100MB 무료, 초과 과금 정책 고려

알림: 이메일 10k/월, 푸시 무료 한도 내 시작

22) 성공 정의(Definition of Done)
학생: 8주 후 주간 재방문율 45%+, 체크리스트 스트릭 평균 5일+

학부모: 월간 리포트 열람 60%+, 상담 전환 30%+

선생: 수업당 행정 처리 3분 이내, 일지 작성률 80%+

23) 추적해야 할 열림 이슈(Open Questions)
학교/학년 표준 코드셋 수용 범위와 자동 매핑 수준

성적 비교의 기준(학급/학교/지역) 데이터 소스 정책

포트폴리오 외부 공유 권한의 세분화(열람 비밀번호, 만료, 워터마크)

24) UX 원칙(요약)
3탭 이내 주요 액션 완료

그래프는 “설명과 함께” (변화 원인·비고 노출)

모바일 우선, 저시력/색약 모드 옵션

25) 부록: 용어
학기(Term), 과목(Subject), 백분위(Percentile), 출결(Attendance), 상담(Consultation), 일지(Lesson Log)

26) 참고(영감)
Notion: 포트폴리오 입력 UX

정보 구조(IA) 문서: 장기 학업·성적·포트폴리오 관리 서비스
0. 전제 요약
플랫폼: 데스크톱(웹) + 모바일(반응형/하이브리드)

주요 역할: 학생(Student), 학부모(Parent), 과외 선생(Tutor)

핵심 기능: 성과 추세 시각화, 일일 루틴 체크리스트, 학교·학년별 성적 입력/저장, 포트폴리오 기록, 출석체크, 과제 등록, 상담 요청, 수업 후 일지

인증/권한: JWT 기반 인증, 역할 기반 접근제어(RBAC)

반응형 우선순위: 모바일 퍼스트, 데스크톱은 기능 확장/멀티패널 제공

SEO 우선순위: 중간(로그인 기반 경험 중심, 공개 페이지 최소화)

1) 사이트 맵 (Site Map)
1.1 글로벌(역할 공통)
/ (랜딩·로그인)
/auth (로그인/회원가입/비밀번호 재설정)
/app (인증 필요)
  /profile (내 프로필·설정)
  /notifications (알림함)
  /support (도움말·문의)
  /legal (약관·개인정보·보호자 동의)
1.2 학생(Student)
/app/s
  /dashboard (성과 대시보드: 추세 그래프·인사이트)
  /routines (일일 체크리스트)
  /grades (성적 목록·입력·임포트)
    /import (CSV 템플릿·매핑)
/portfolio (활동·수상·프로젝트)
/tasks (과제 현황·제출)
/classes (내 수업·세션 일정)
/lesson-logs (수업 후 피드백 열람)
1.3 학부모(Parent)
/app/p
  /switch-student (다자녀 전환)
/dashboard (자녀 요약·경고 신호)
/grades (과목/기간 비교·리포트)
/consultations (상담 요청/일정 확정)
/lesson-logs (수업 일지 열람)
/reports (PDF/공유 리포트)
/notifications (자녀 관련 알림)
1.4 과외 선생(Tutor)
/app/t
  /classes (반/그룹 관리)
    /:classId
      /sessions (수업 세션 일정)
      /attendance (출결 기록)
      /tasks (과제 등록·관리)
      /lesson-logs (수업 후 일지 작성)
  /students (담당 학생 카드)
  /consultations (상담 요청 수신·확정)
  /analytics (수업/과제/출결 요약)
1.5 공개(로그인 불필요, 제한적)
/public/report/:shareId (만료/암호 옵션의 읽기 전용 리포트)
/public/portfolio/:shareId (선택 공유 포트폴리오)
2) 사용자 플로우 (User Flow)
2.1 학생: 루틴 완료 → 성과 확인
로그인 → /app/s/routines → 오늘 항목 체크 → 스트릭/달성률 확인
→ /app/s/dashboard → 주간/월간 추세(루틴 vs 성적 상관) 확인
2.2 학부모: 성적 하락 감지 → 상담 요청
로그인 → /app/p/dashboard → 하락 알림 카드 → 상세 지표 확인
→ /app/p/consultations에서 '상담 요청' 작성 → 선생 시간 제안 수락
→ 캘린더(ICS) 저장 → 상담 후 액션 아이템 확인
2.3 선생: 수업 출결 → 과제 등록 → 일지 작성
로그인 → /app/t/classes/:classId/sessions → 오늘 세션 시작
→ /attendance에서 QR/수동 체크 → /tasks에 과제 등록(마감·평가기준)
→ 세션 종료 후 /lesson-logs 템플릿 자동 채움 → 제출 → 학부모 알림
2.4 성적 관리: CSV 임포트 → 그래프 반영
/app/s(or p)/grades → import → 템플릿 다운로드 → CSV 업로드(매핑)
→ 검증(범위/중복) → 저장 → /dashboard에서 즉시 그래프 갱신
3) 내비게이션 구조 (Navigation Structure)
3.1 데스크톱(Topbar + Sidebar)
범주	Topbar	Sidebar(역할별 1차 항목)
공통	로고/앱명, 전역 검색, 알림, 프로필/설정, 역할 전환(학부모의 자녀 스위처)	대시보드, 성적, 루틴(학생), 포트폴리오(학생), 수업/클래스, 과제, 출결, 상담, 일지, 리포트, 분석
데스크톱은 좌측 사이드바 고정, 우측 보조 패널(세부·활동 로그·코멘트) 지원.

3.2 모바일(Topbar + Bottom Nav)
역할	Topbar	Bottom Nav(최대 5탭)	보조
학생	로고, 알림, 프로필	홈(대시보드) · 루틴 · 성적 · 과제 · 포트폴리오	FAB: 항목 추가(루틴/포트폴리오)
학부모	로고, 자녀 스위처, 알림	홈 · 성적 · 상담 · 일지 · 리포트	FAB: 상담 요청
선생	로고, 알림	홈(클래스) · 출결 · 과제 · 일지 · 상담	FAB: 출결 시작/일지 작성
모바일은 드로어로 세부 메뉴 접근, 긴 폼은 스텝퍼로 분할.

4) 페이지 계층 (Page Hierarchy)
4.1 학생 예시
대시보드
  └ 위젯: 성적 추세, 루틴 스트릭, 과제 마감, 알림
루틴
  ├ 목록(오늘/주간)
  └ 상세(반복·리마인드·히스토리)
성적
  ├ 목록(과목·기간 필터)
  ├ 입력(수기)
  └ 임포트(CSV 템플릿/매핑/검증)
포트폴리오
  ├ 카드(활동/수상/프로젝트)
  └ 상세(메타데이터/파일/태그/공유)
과제
  ├ 받은 과제(상태별)
  └ 제출(파일/코멘트)
수업/일지(읽기)
4.2 학부모 예시
대시보드(자녀 선택)
  ├ 경고 신호(하락/결석/미제출)
  └ 월간 리포트 카드
성적(비교)
상담
  ├ 요청 작성
  └ 일정 확정(스레드)
일지(열람)
리포트(PDF/공유)
4.3 선생 예시
클래스
  ├ 세션(일정)
  ├ 출결
  ├ 과제(등록/관리)
  └ 일지(작성/배포)
학생(담당 카드)
상담(요청 수신/확정)
분석(집계)
5) 콘텐츠 조직 (Content Organization)
5.1 콘텐츠 타입·핵심 필드
타입	주요 필드	관계
User	id, role(Student/Parent/Tutor), 연락처	Parent—Student 링크
StudentProfile	학교, 학년, 반, 식별자	User(학생) 1:1
GradeEntry	과목, 학기, 점수/등급/백분위, 비고	StudentProfile 1:N
RoutineItem	제목, 반복주기, 알림, 히스토리	StudentProfile 1:N
Activity(Portfolio)	활동명, 기간, 역할, 성과(수치), 첨부, 태그	StudentProfile 1:N
Class	반명, 학생들	Tutor 1:N, Student N:M
Session	일시, 자료 링크	Class 1:N
Attendance	상태, 사유	Session×Student
Task	제목, 기한, 설명, 첨부, 상태	Tutor→Student(개별/그룹)
Consultation	주제, 제안 시간, 확정, 노트	Parent↔Tutor
LessonLog	요약, 목표 대비, 피드백, 다음 계획	Session 1:N(학생별 요약 포함)
Report	기간, 메트릭, 공유옵션	StudentProfile 1:N
5.2 분류·태깅
포트폴리오: 활동유형(대회/동아리/봉사/프로젝트), 역할, 기술스택, 성과(정량)

성적: 과목, 학기, 학교급

과제: 상태(대기/진행/제출/지연), 우선순위

6) 인터랙션 패턴 (Interaction Patterns)
List → Detail → Action: 목록 정렬/필터 → 상세 → 편집/공유/내보내기

인라인 편집: 루틴 체크, 출결 토글, 점수 빠른 수정

폼 스텝퍼: CSV 임포트(업로드→매핑→검증→확정), 상담 요청(주제→시간→채널)

상태 피드백: 스낵바/토스트, 섹션 스켈레톤 로딩

차트 조작: 범례 토글, 기간 드래그 줌, 비교 축 추가

알림: 마감 전 다단계(24/3/1h), 열람 상태 추적

공유: 포트폴리오/리포트 공유 링크(만료·암호·워터마크)

접근제어 UI: 보호자 동의 배너, 민감 데이터 마스킹(역할/권한에 따른 필드 숨김)

7) URL 구조 (URL Structure)
7.1 페이지 라우트(웹)
페이지	URL 패턴	비고
로그인	/auth/login	JWT 발급
앱 홈	/app	역할별 리다이렉트
학생 대시보드	/app/s/dashboard	
학생 루틴	/app/s/routines	?date=YYYY-MM-DD
학생 성적	/app/s/grades	?term=YYYY-1
성적 임포트	/app/s/grades/import	매핑 스텝
포트폴리오	/app/s/portfolio	?tag=…
학부모 대시보드	/app/p/dashboard	?studentId=…
상담	/app/p/consultations	스레드형
선생 클래스	/app/t/classes	
세션·출결	/app/t/classes/:classId/attendance?sessionId=…	
과제 관리	/app/t/classes/:classId/tasks	
일지 작성	/app/t/classes/:classId/lesson-logs/new?sessionId=…	
공개 리포트	/public/report/:shareId	토큰/만료
7.2 모바일 딥링크(예)
app://routines/today, app://tasks/due?hours=24, app://consultations/new

8) 내비게이션 상세 (역할·디바이스 구분)
8.1 학생
디바이스	1차 항목	2차/패널
데스크톱(사이드바)	대시보드, 루틴, 성적, 포트폴리오, 과제, 수업, 일지	우측 패널: 알림·최근 활동
모바일(바텀 탭)	홈, 루틴, 성적, 과제, 포트폴리오	드로어: 수업, 일지, 설정
8.2 학부모
디바이스	1차 항목	2차/패널
데스크톱	대시보드, 성적, 상담, 일지, 리포트	자녀 스위처(Topbar), 비교 패널
모바일	홈, 성적, 상담, 일지, 리포트	FAB: 상담 요청
8.3 선생
디바이스	1차 항목	2차/패널
데스크톱	클래스, 출결, 과제, 일지, 상담, 분석	세션 패널·학생 사이드 카드
모바일	홈(클래스), 출결, 과제, 일지, 상담	FAB: 출결 시작/일지 생성
9) 컴포넌트 계층 (Component Hierarchy)
9.1 공통 레이아웃
<AppShell>
  <Topbar>
    <Logo/> <GlobalSearch/> <NotificationsBell/> <RoleSwitcher/> <ProfileMenu/>
  </Topbar>
  <Sidebar/> (Desktop) or <BottomNav/> (Mobile)
  <ContentArea>
    <Breadcrumbs/> <PageHeader actions/> <MainSection/> <RightPanel/>
  </ContentArea>
</AppShell>
9.2 성과 대시보드(학생/학부모)
<Dashboard>
  <KPIHeader/>
  <PerformanceChart filters/>
  <InsightsList/>
  <TasksDueSoon/>
  <RoutineStreak/>
  <AlertsCard/>
</Dashboard>
9.3 루틴(학생)
<RoutinesPage>
  <DateSwitcher/> <ProgressRing/> <RoutineList>
    <RoutineItem checkbox/notes/> …
  </RoutineList>
  <FAB>AddRoutine</FAB>
</RoutinesPage>
9.4 성적 입력/임포트
<GradesPage>
  <TermSelector/> <SubjectFilter/> <GradesTable inline-edit/>
  <ImportWizard>
    <UploadStep/> <MappingStep/> <ValidationStep/> <ConfirmStep/>
  </ImportWizard>
</GradesPage>
9.5 포트폴리오
<PortfolioPage>
  <ViewToggle(Board/Timeline)> <TagFilter/> <ActivityCard/>*
  <ShareDialog/> <UploadModal/>
</PortfolioPage>
9.6 선생: 출결·과제·일지
<ClassPage>
  <SessionList/>
  <AttendanceBoard student-rows toggles/>
  <TaskManager create/bulk/>
  <LessonLogEditor templates/auto-fill/>
</ClassPage>
10) 내부/외부 링크 전략 (Linking Strategy)
10.1 내부 링크(Information Scent 강화)
대시보드 위젯 클릭 → 해당 상세 페이지의 필터가 유지된 상태로 진입

성적 상세 → 관련 과목의 과제/루틴 교차 링크

일지 → 해당 세션의 출결/과제 결과로 점프

포트폴리오 → 연관 태그 클릭 시 검색 결과로 이동

브레드크럼: 클래스 > 2반 > 5월 2주차 세션 > 출결

10.2 외부 링크
수업 세션: Zoom/Discord 딥링크(앱 감지, 미설치 시 스토어로)

상담 확정: 캘린더(.ics) 다운로드 링크

리포트/포트폴리오: /public/* 공유 링크(만료·암호·워터마크·뷰어 전용)

10.3 SEO 적용
공개 리포트·포트폴리오에 한해 메타태그/OG 최소 적용

앱 내부 페이지는 noindex 원칙, 공유 링크는 프리렌더 지원

11) 역할 기반 접근(IA 관점)
학생: 본인 데이터 생성/열람/제출, 일지 읽기(제한)

학부모: 자녀 데이터 열람, 상담 생성, 리포트 접근

선생: 담당 반/학생 데이터 쓰기(출결/과제/일지), 상담 확정

네비게이션은 역할별 메뉴 차등 노출, 링크 유효성은 서버 RBAC로 재검증

12) 반응형·레이아웃 원칙
모바일: 세로 스크롤 1컬럼, 상단 주요 CTA 고정, 장문 폼은 스텝 분할

데스크톱: 좌측 내비 + 중앙 콘텐츠 + 우측 보조 패널, 표/차트는 고정 헤더

그래프/표는 360px~ 가독 확보(툴팁·핀치줌/범례 토글)

13) 페이지별 핵심 콘텐츠 블록
페이지	블록
대시보드	KPI/차트/알림/과제/루틴/경고
루틴	오늘 목록/주간 달성/스트릭/템플릿
성적	필터/테이블/임포트/유효성 경고/변동 알림
포트폴리오	카드/태그/첨부/공유
출결	세션 선택/학생 토글/사유 입력/요약
과제	생성/배포/제출 현황/피드백
상담	요청 작성/스레드/시간 확정
일지	템플릿/자동완성/배포/열람 추적
리포트	기간 선택/요약/내보내기/공유 옵션
14) 검색·필터·정렬(탐색성)
전역 검색: 학생/과목/클래스/활동 키워드

성적: 기간/과목/지표(점수/등급/백분위)/변동폭 정렬

포트폴리오: 태그/기간/성과 정렬

과제: 상태/기한/반/학생 필터

로그: 기간/세션/학생 필터

15) 상태·알림 모델
상태배지: 과제(대기/진행/제출/지연), 출결(출석/지각/결석)

알림 채널: 인앱·푸시·이메일, 열람 상태와 재알림 정책 포함

16) 접근성·국제화(요약)
키보드 내비게이션, 스크린리더 레이블, 색약 대비

ko 기본, en 확장(날짜/학기 표기 로컬라이제이션)

17) IA 품질 체크리스트
3클릭 내 핵심 작업 도달(모바일 2탭 이내 핵심 CTA 노출)

크로스링크로 맥락 유지(필터·기간 carry-over)

역할 혼동 방지: 메뉴명·아이콘 일관, 금지된 경로는 가드

중요한 목록(성적/과제)은 기본 정렬 규칙 명시


ClassDojo / Google Classroom: 교사–가정 상호작용 모델

MyFitnessPal: 일상 체크·스트릭 동기화 패턴

Use-case 문서: 장기 학업·성적·포트폴리오 관리 서비스
0. 문서 범위 및 가정
대상 플랫폼: 데스크톱(웹), 모바일(반응형/하이브리드)

인증/권한: JWT 기반 인증, 역할 기반 접근제어(RBAC)

우선순위: 모바일 퍼스트, 데스크톱은 멀티패널·대시보드 확장

본 문서는 핵심 6개 플로우 중심으로 유스케이스를 상세화함

1. Actor 정의
Actor	주요 목표	핵심 권한
학생(Student)	성적·루틴·포트폴리오 관리, 과제 확인/제출	자신의 데이터 생성·열람·수정, 일지 열람(허용 범위), 과제 제출
학부모(Parent)	자녀 성적 분석, 상담 요청, 일지 열람	자녀 데이터 열람, 상담 요청/일정 확정
과외 선생님(Tutor)	출석 체크, 과제 등록, 수업 후 일지 작성, 상담 일정 조율	담당 반/학생 데이터 쓰기(출결/과제/일지), 상담 수락·조율
2. 전역 사전조건·사후조건
사전조건

[시스템] JWT 인증 완료 및 역할 부여

[시스템] Student–Parent 링크가 사전에 승인됨

[시스템] Tutor–Class–Student 맵핑 존재

사후조건

[시스템] 모든 쓰기 작업은 감사 로그·수정 이력에 기록

[시스템] 관련 알림 큐에 이벤트 등록(필요 시 푸시/이메일 발송)

3. 비즈니스 규칙 및 제약조건
RBAC 필수 준수(역할별 가시 필드/행위 제한)

모든 성적 데이터는 수정 이력(버전) 저장 및 롤백 가능

포트폴리오 데이터 보존 최소 10년(사용자 삭제 요청 시 법규 우선)

과제 마감일 ≥ 등록 시점 + 24시간, 자동 알림 T-24h/3h/1h

상담 일정은 양측(학부모·선생) 확정 상태에서만 시스템 캘린더에 등록

4. 보안·개인정보 고려
전송/저장 암호화(TLS, KMS), 민감 필드 마스킹

최소권한·필드 레벨 권한, 액세스·변경 감사 로그(불변 스토리지)

미성년자 데이터는 보호자 동의 상태에서만 외부 공유 가능

세션 고정 방지, 토큰 만료·갱신, 비정상 행위 탐지(로그인/대량 입력)

5. 데이터 요구사항 및 데이터 흐름
5.1 데이터 모델 스냅샷
엔터티	핵심 필드(예시)	관계
User	id, role, contact	Parent—Student 링크, Tutor—Class 매핑
StudentProfile	school, gradeLevel	User(학생) 1:1
GradeEntry	subject, term, score, percentile, version	StudentProfile 1:N
RoutineItem	title, schedule, completedAt[], streak	StudentProfile 1:N
Task	title, due, assignees, status, attachments	Tutor→Student
Session	datetime, classId	Class 1:N
Attendance	sessionId, studentId, status, reason	Session×Student
Consultation	topic, proposals[], confirmed	Parent↔Tutor
LessonLog	sessionId, summary, feedback	Session 1:N
5.2 공통 데이터 흐름(쓰기)
[사용자] 입력 → 2) [시스템] 유효성 검증 → 3) [시스템] 저장(트랜잭션)
→ 4) [시스템] 감사 로그/버전 생성 → 5) [시스템] 이벤트 발행(알림/지표 갱신)

6. Use Case 시나리오
UC-1. 학생: 성적 입력/저장 → 추이 그래프 생성
목적: 학년·학교별 성적을 누적 기록하고 시각화

사전조건: [시스템] 인증·권한 확인, 학생 프로필 존재

기본 흐름(메인 플로우)
[사용자] 성적 입력 페이지에서 학교급·학기·과목·점수/등급을 입력한다.

[시스템] 필수 필드·범위(0–100 등)·중복(동일 과목/학기) 검증을 수행한다.

[시스템] GradeEntry를 버전으로 저장하고 변경 이력을 기록한다.

[시스템] 성과 지표(평균, 백분위 변환 규칙 적용)를 계산한다.

[시스템] 대시보드 캐시/인덱스를 갱신한다.

[시스템] 추이 그래프 위젯에 신규 포인트를 반영한다(≤5초).

[사용자] 대시보드에서 기간·과목 필터로 변화를 확인한다.

사후조건: [시스템] 최신 버전이 활성화, 그래프·지표 동기화 완료

대체 흐름·엣지 케이스
조건(Condition)	조치(Action)
필수 데이터 누락	[시스템] 누락 필드 하이라이트, 인라인 오류 표시, 저장 차단
중복 레코드 감지	[시스템] 중복 경고, 병합 또는 새 버전으로 저장 옵션 제공
등급↔점수 변환 필요	[시스템] 환경설정 규칙으로 변환, 근거 툴팁 제공
네트워크 불안정	[시스템] 로컬 드래프트 저장, 재시도 큐에 등록, 복구 시 동기화
예외 처리 절차: 입력 검증 실패 시 HTTP 422 + 필드별 에러; 저장 실패 시 롤백·재시도

UI 고려: 스텝퍼(학기→과목→점수), 자동저장, 접근성 레이블

데이터 흐름: 입력 → 검증 → 저장(GradeEntry+Version) → 집계 → 캐시 → 차트 리프레시

보안/프라이버시: 본인 데이터에만 쓰기 허용, 버전 열람 권한 제한

Verification: 그래프에 신규 데이터 반영 시간 ≤5초, 저장 후 버전 로그에 기록 생성 확인

UC-2. 학생: 일과 체크리스트 완료 → 완료율 계산
목적: 일일 습관 추적 및 동기부여(스트릭)

사전조건: [시스템] 루틴 항목이 사전에 등록됨

기본 흐름
[사용자] 오늘의 루틴 목록에서 각 항목을 체크한다.

[시스템] 체크 타임스탬프를 기록하고 중복 클릭을 방지한다.

[시스템] 일일 완료율과 연속 달성(스트릭)을 재계산한다.

[시스템] 대시보드 위젯과 배지를 갱신한다.

[시스템] 임계치 달성 시 축하 알림 이벤트를 발행한다.

사후조건: [시스템] RoutineItem 히스토리 갱신, 통계 지표 반영

대체 흐름·엣지 케이스
조건	조치
완료율 계산 오류(타임존/중복체크)	[시스템] 서버 시간 기준 재계산, 중복체크 디디플리케이트 처리
오프라인 상태	[시스템] 로컬 큐에 임시 저장 → 온라인 복귀 시 서버와 병합(충돌 시 최근 타임스탬프 우선)
예외 처리: 계산 모듈 오류 시 안전 기본값(0%) 적용·이벤트 캡처

UI 고려: 진행 링, 오늘/주간 탭, 오프라인 배지

데이터 흐름: 체크 → 이벤트 기록 → 통계 재계산 → 대시보드 반영

보안/프라이버시: 타 사용자 루틴 접근 불가

Verification: 동일 항목 다중 탭 시 완료율 1회만 반영, 스트릭 계산이 서버/클라이언트 일치

UC-3. 선생: 출석 체크 → 학부모·학생 열람
목적: 세션별 출결 기록 및 즉시 공유

사전조건: [시스템] 세션 생성·학생 명단 동기화

기본 흐름
[사용자(선생)] 오늘 세션을 시작하고 출석 화면을 연다.

[시스템] 학생 리스트를 로드하고 상태 토글(출석/지각/결석)을 제공한다.

[사용자] 각 학생의 출결 상태를 설정/저장한다.

[시스템] Attendance 레코드를 일괄 커밋하고 요약을 생성한다.

[시스템] 학부모·학생에게 출결 결과 열람 가능 상태로 표시한다.

[사용자(학부모/학생)] 출결 페이지에서 결과를 확인한다.

사후조건: [시스템] 세션 출결 완료 플래그, 요약 통계 갱신

대체 흐름·엣지 케이스
조건	조치
네트워크 불안정으로 저장 실패	[시스템] 오프라인 모드로 상태 캐시 → 연결 복구 시 차등 동기화, 중복 방지 키 사용
잘못된 학생 명단	[시스템] 읽기 전용 경고 배지, 명단 수정은 클래스 관리 화면으로 이동
예외 처리: 부분 저장 실패 시 성공 항목 커밋, 실패 항목 재시도 큐 등록

UI 고려: 대량 토글(전체 출석), 스캔/QR 옵션(확장), 지각 사유 인라인

데이터 흐름: 상태 토글 → 배치 저장 → 요약 생성 → 열람 권한 세팅

보안/프라이버시: 선생 담당 반 이외 데이터는 비가시

Verification: 저장 직후 학부모·학생 뷰에서 동일 결과가 조회됨, 배치 저장 p95 ≤800ms

UC-4. 선생: 다음 수업 전 과제 등록 → 학생 진행
목적: 과제 배포·진행·알림으로 학습 지속성 강화

사전조건: [시스템] 담당 클래스/학생 매핑

기본 흐름
[사용자(선생)] 과제 생성 화면에서 제목·기한·설명·첨부를 입력한다.

[시스템] 마감일이 현재시각+24h 이상인지 검증한다.

[사용자] 대상자(개별/그룹)를 지정하고 생성한다.

[시스템] Task를 저장하고 T-24h/3h/1h 알림 예약을 건다.

[사용자(학생)] 받은 과제 목록에서 상세·진행 상태를 확인한다.

[사용자(학생)] 제출 또는 진행 상황/코멘트를 업데이트한다.

[시스템] 진행률/지연률을 집계하고 대시보드/알림을 갱신한다.

사후조건: [시스템] 과제 엔티티 생성, 알림 스케줄 등록, 진행 집계 활성화

대체 흐름·엣지 케이스
조건	조치
과제 마감일 초과(등록/수정 시)	[시스템] 저장 차단, 가장 빠른 허용 시각 자동 제안
첨부 파일 스캔 실패	[시스템] 업로드 보류, 재시도 안내 및 바이러스 스캔 완료 후 첨부
예외 처리: 알림 발송 실패 시 재시도 백오프, 최종 실패 로그/대체 채널(이메일)

UI 고려: 대량 배포, 마감 칩 표시, 상태 필터(대기/진행/제출/지연)

데이터 흐름: 생성 → 검증 → 저장 → 알림 예약 → 제출 이벤트 수신 → 집계

보안/프라이버시: 대상자 범위 외 열람 불가, 첨부는 서명 URL

Verification: 마감 전 알림이 설정된 시간에 발송됨, 진행률 카드와 목록 집계 일치

UC-5. 학부모: 상담 일자 요청 → 선생 수락/조율
목적: 학부모–선생 간 상담 일정을 효율 확정

사전조건: [시스템] Parent—Student—Tutor 관계가 유효

기본 흐름
[사용자(학부모)] 상담 요청 화면에서 주제·선호시간(복수)·채널(전화/온라인)을 입력한다.

[시스템] 선생의 기존 일정과 기본 휴무 규칙을 조회해 중복을 표시한다.

[시스템] 상담 요청을 생성하고 선생에게 알림한다.

[사용자(선생)] 제안 중 하나를 수락하거나 대안을 제시한다.

[시스템] 양측 확정 시 상담 일정을 등록하고 ICS 링크를 생성한다.

[사용자(양측)] 일정 확인 및 메모·액션 아이템을 기록한다.

사후조건: [시스템] 확정된 상담만 캘린더에 등록, 스레드 잠금

대체 흐름·엣지 케이스
조건	조치
일정 중복 감지	[시스템] 충돌 배지·대안 시간 추천, 중복 선택 차단
응답 지연(24h+)	[시스템] 리마인더 발송, N회 미응답 시 자동 취소 옵션
예외 처리: 확정 직후 취소 요청 시 상태를 ‘취소됨’으로 전환, 재요청 링크 제공

UI 고려: 타임 피커, 가용시간 슬롯, 스레드·이모지 승인

데이터 흐름: 요청 생성 → 충돌 검사 → 수락/조율 → 확정 → 캘린더/알림

보안/프라이버시: 상담 스레드의 노트는 해당 자만 열람 가능

Verification: 중복 방지 로직으로 충돌 슬롯 선택 불가, 확정 시 양측에 동일 ICS 제공

UC-6. 선생: 수업 후 일지 작성 → 학부모·학생 열람
목적: 수업 내용·피드백·다음 계획을 표준화 기록

사전조건: [시스템] 세션 종료 상태, 과제/출결 데이터 존재

기본 흐름
[사용자(선생)] 일지 템플릿을 열고 목표 대비 달성·오늘 다룸·피드백·다음 계획을 입력한다.

[시스템] 해당 세션의 출결·과제 데이터를 자동 제안(오토필)한다.

[사용자] 확인·수정 후 저장한다.

[시스템] LessonLog를 저장하고 학부모·학생 열람 가능 상태로 전파한다.

[시스템] 열람률·피드백 수신 이벤트를 로깅한다.

사후조건: [시스템] 일지 공개, 열람 추적 지표 갱신

대체 흐름·엣지 케이스
조건	조치
템플릿 필수 섹션 누락	[시스템] 저장 차단, 누락 섹션 포커스 이동
민감 코멘트 포함	[시스템] 학부모/학생 가시성 토글 요청, 민감 태그 시 기본 비공개
예외 처리: 저장 실패 시 임시 저장본 복구 제안

UI 고려: 섹션별 카운터(권장 글자 수), 자동 요약, 공개 범위 스위치

데이터 흐름: 템플릿 로드 → 오토필 → 저장 → 권한 부여 → 알림/지표

보안/프라이버시: 민감 항목 필드 레벨 권한(비공개/부분 공개)

Verification: 저장 후 즉시 학부모·학생 뷰에서 열람 가능, 열람 이벤트 로깅 확인

7. 공통 예외 처리 절차(집계)
Condition(상태)	Action(조치)
입력 유효성 실패(422)	필드별 에러 반환·포커스, 서버 규칙 설명 툴팁
서버 오류(5xx)	사용자 메시지 + 재시도 버튼, 오류 ID 로깅
네트워크 단절	오프라인 배지, 로컬 임시 저장, 복구 시 동기화
권한 오류(403)	접근 차단, 역할 전환/요청 안내
충돌(409, 중복/버전)	최신 버전 가져오기·병합 옵션
파일 스캔 미통과	업로드 격리, 사용자 알림 및 재업로드 유도
알림 실패	백오프 재시도·대체 채널(메일)·운영자 알림
8. 사용자 인터페이스 고려사항
모바일 퍼스트: 바텀 탭(최대 5) + 드로어 보조, 긴 폼은 스텝퍼

데스크톱: 좌측 내비 + 중앙 콘텐츠 + 우측 보조 패널(로그/코멘트)

접근성: 키보드 탐색, ARIA 레이블, 색약 대비

상태 피드백: 스낵바/토스트, 로딩 스켈레톤, 저장 후 체크아이콘

차트 조작: 기간 슬라이더, 범례 토글, 툴팁에 ‘계산 근거’ 노출

9. 데이터 플로우(유스케이스별 요약)
UC	주요 이벤트	쓰기 테이블	파생 데이터/캐시	알림/로그
UC-1 성적	grade_create, grade_update	GradeEntry, Version	PerformanceIndex, ChartCache	InsightAlert, AuditLog
UC-2 루틴	routine_complete	RoutineItem, History	StreakStats, DashboardCache	Achievement, AuditLog
UC-3 출결	attendance_mark	Attendance	SessionSummary	ParentNotify, AuditLog
UC-4 과제	task_assign, task_submit	Task, Submission	ProgressStats	DueReminder, AuditLog
UC-5 상담	consult_request, consult_confirm	Consultation	CalendarEntry	ConfirmNotify, AuditLog
UC-6 일지	lessonlog_create, lessonlog_view	LessonLog	ReadRateStats	ViewNotify, AuditLog
10. 검증(Verification) 체크리스트
성능: p95 읽기 ≤500ms, 쓰기 ≤800ms

일관성: 저장 직후 관련 뷰/차트가 5초 내 갱신

알림: T-24h/3h/1h 정확 발송 및 열람 추적

권한: 각 UC에서 비권한 액세스 시 403 보장

이력: 성적 수정의 버전 생성 및 롤백 가능

11. 보안·개인정보 상세
JWT 서명키 순환, 토큰 만료·리프레시, CSRF 방어(쿠키 전략 사용 시)

필드 레벨 권한: 일지의 민감 코멘트, 학생 신상, 평가 코멘트

감사 로그: 누가 언제 무엇을 바꿨는지(사용자/엔드포인트/레코드/이전값)

공유 링크: 토큰화 URL, 만료/암호/워터마크, 범위 제한(섹션 토글)

종합 ERD 문서: 장기 학업·성과·포트폴리오 플랫폼 (PostgreSQL)
1) Mermaid ERD 다이어그램
erDiagram
    USER_ACCOUNT ||--o| STUDENT_PROFILE : "1:0..1"
    USER_ACCOUNT ||--o| PARENT_PROFILE  : "1:0..1"
    USER_ACCOUNT ||--o| TUTOR_PROFILE   : "1:0..1"
    USER_ACCOUNT ||--o{ NOTIFICATION    : "1:N"
    USER_ACCOUNT ||--o{ AUDIT_LOG       : "actor 1:N"

    PARENT_PROFILE ||--o{ PARENT_STUDENT_LINK : "1:N"
    STUDENT_PROFILE ||--o{ PARENT_STUDENT_LINK : "1:N"

    TUTOR_PROFILE  ||--o{ TUTOR_STUDENT_LINK  : "1:N"
    STUDENT_PROFILE ||--o{ TUTOR_STUDENT_LINK : "1:N"

    SCHOOL ||--o{ STUDENT_PROFILE : "1:N (현재 소속)"
    SCHOOL ||--o{ GRADE_RECORD    : "1:N"

    GRADE_LEVEL ||--o{ STUDENT_PROFILE : "1:N (현재 학년)"
    SUBJECT     ||--o{ GRADE_RECORD    : "1:N"

    STUDENT_PROFILE ||--o{ GRADE_RECORD : "1:N"
    GRADE_RECORD    ||--o{ GRADE_RECORD_VERSION : "1:N (감사/버전)"

    STUDENT_PROFILE ||--o{ DAILY_ROUTINE       : "1:N"
    DAILY_ROUTINE   ||--o{ DAILY_ROUTINE_CHECK : "1:N (인스턴스)"

    STUDENT_PROFILE ||--o{ PORTFOLIO_ITEM      : "1:N"
    PORTFOLIO_ITEM  ||--o{ PORTFOLIO_ATTACHMENT: "1:N"

    TUTOR_PROFILE ||--o{ LESSON : "1:N"
    LESSON        ||--o{ ATTENDANCE : "1:N"
    STUDENT_PROFILE ||--o{ ATTENDANCE : "1:N (출석 대상)"

    TUTOR_PROFILE ||--o{ ASSIGNMENT : "1:N"
    ASSIGNMENT    ||--o{ ASSIGNMENT_ASSIGNEE : "1:N"
    STUDENT_PROFILE ||--o{ ASSIGNMENT_ASSIGNEE : "1:N"

    PARENT_PROFILE ||--o{ CONSULTATION_REQUEST : "1:N"
    TUTOR_PROFILE  ||--o{ CONSULTATION_REQUEST : "1:N"
    STUDENT_PROFILE ||--o{ CONSULTATION_REQUEST : "0..1:N (선택)"

    LESSON ||--o{ LESSON_LOG : "1:N"
    LESSON ||--o{ INTEGRATION_LINK : "1:N (Zoom/Discord)"
Note: 상태값은 PostgreSQL ENUM 또는 룩업 테이블로 정의(예: attendance_status, assignment_status, consultation_status, role_type, lesson_mode).

2) 엔터티 정의 및 관계 매핑
핵심 관계 요약
사용자–프로필: USER_ACCOUNT 1:0..1 각각 학생/학부모/선생 프로필

학부모–학생: PARENT_STUDENT_LINK로 M:N

선생–학생: TUTOR_STUDENT_LINK로 M:N

성적: GRADE_RECORD(현재값) + GRADE_RECORD_VERSION(불변 버전)

루틴: DAILY_ROUTINE 템플릿, DAILY_ROUTINE_CHECK 일별 체크

수업/출결/일지: LESSON 1:N ATTENDANCE, LESSON_LOG

과제/할당: ASSIGNMENT 1:N ASSIGNMENT_ASSIGNEE

상담: CONSULTATION_REQUEST (학부모↔선생, 학생 선택 연결)

통합 링크: INTEGRATION_LINK (수업 ↔ Zoom/Discord)

알림/감사: NOTIFICATION, AUDIT_LOG(불변)

Note: 성능을 위해 일부 보고용 집계는 마테뷰/요약 테이블로 비정규화.

3) 속성 명세 (PostgreSQL 컬럼 스키마)
3.1 USER_ACCOUNT
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
email_cipher	bytea	✅		PII(이메일) 암호문(pgcrypto)
email_search_digest	bytea	✅		이메일 정규화 후 SHA-256
phone_cipher	bytea			PII(전화) 암호문
name_cipher	bytea			PII(이름) 암호문
roles	role_type[]	✅		예: {student,parent}
status	text	✅	'active'	active/locked/deleted
created_at	timestamptz	✅	now()	
updated_at	timestamptz	✅	now()	
deleted_at	timestamptz			소프트 삭제
Note: 로그인은 email_search_digest로 조회, 표시는 복호화 후 마스킹.

3.2 STUDENT_PROFILE
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
user_id	uuid	✅		FK→USER_ACCOUNT
current_school_id	uuid			FK→SCHOOL
current_grade_level_id	uuid			FK→GRADE_LEVEL
birth_year	int			선택
meta	jsonb	✅	'{}'	부가정보
created_at	timestamptz	✅	now()	
updated_at	timestamptz	✅	now()	
deleted_at	timestamptz			
3.3 PARENT_PROFILE / TUTOR_PROFILE
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
user_id	uuid	✅		FK→USER_ACCOUNT
meta	jsonb	✅	'{}'	부가정보(기관/과목 전문 등)
created_at	timestamptz	✅	now()	
updated_at	timestamptz	✅	now()	
deleted_at	timestamptz			
3.4 PARENT_STUDENT_LINK / TUTOR_STUDENT_LINK
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
parent_id / tutor_id	uuid	✅		FK→PARENT_PROFILE / TUTOR_PROFILE
student_id	uuid	✅		FK→STUDENT_PROFILE
relation	text			보호자 관계(부/모 등) or 과목영역
created_at	timestamptz	✅	now()	
3.5 SCHOOL, GRADE_LEVEL, SUBJECT
테이블	주요 컬럼(타입)	설명
SCHOOL	id(uuid) PK, name(text), type(text), region(text)	학교 메타
GRADE_LEVEL	id(uuid) PK, code(text), name(text), order_no(int)	학년 표준
SUBJECT	id(uuid) PK, code(text), name(text)	과목 표준
3.6 GRADE_RECORD
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
student_id	uuid	✅		FK→STUDENT_PROFILE
subject_id	uuid	✅		FK→SUBJECT
school_id	uuid	✅		FK→SCHOOL
academic_year	int	✅		예: 2025
term	smallint	✅		1/2 (또는 분기)
score	numeric(5,2)			0..100 권장
grade_letter	varchar(4)			A+…/등급
percentile	numeric(5,2)			0..100
note	text			비고
source	text			입력 출처
created_at	timestamptz	✅	now()	
updated_at	timestamptz	✅	now()	
deleted_at	timestamptz			
3.7 GRADE_RECORD_VERSION (불변 스냅샷)
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
grade_record_id	uuid	✅		FK→GRADE_RECORD
version_no	int	✅		1부터 증가
snapshot	jsonb	✅		당시 전체값(점수/등급/백분위 등)
changed_by	uuid	✅		FK→USER_ACCOUNT
changed_at	timestamptz	✅	now()	
Note: 최신값은 GRADE_RECORD, 히스토리는 GRADE_RECORD_VERSION에 적재.

3.8 DAILY_ROUTINE / DAILY_ROUTINE_CHECK
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
student_id	uuid	✅		FK→STUDENT_PROFILE
title	text	✅		
schedule	jsonb	✅	'{}'	반복 규칙(요일/시간)
remind	jsonb			알림 설정
active	boolean	✅	true	
created_at/updated_at	timestamptz	✅	now()	
DAILY_ROUTINE_CHECK(루틴 인스턴스)

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
routine_id	uuid	✅		FK→DAILY_ROUTINE
check_date	date	✅		
completed	boolean	✅	false	
completed_at	timestamptz			
note	text			
3.9 PORTFOLIO_ITEM / PORTFOLIO_ATTACHMENT
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
student_id	uuid	✅		FK→STUDENT_PROFILE
title	text	✅		
role	text			
start_date/end_date	date			
tags	jsonb	✅	'[]'	GIN 검색
description	text			
visibility	text	✅	'private'	private/shared/public
share_token	uuid			공개 링크 토큰
deleted_at	timestamptz			최소 10년 보존 정책
PORTFOLIO_ATTACHMENT(아티팩트)

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
item_id	uuid	✅		FK→PORTFOLIO_ITEM
file_url	text	✅		서명 URL
mime_type	text			
size_bytes	bigint			
3.10 LESSON / ATTENDANCE / LESSON_LOG / INTEGRATION_LINK
LESSON

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
tutor_id	uuid	✅		FK→TUTOR_PROFILE
scheduled_at	timestamptz	✅		
duration_min	int			
mode	lesson_mode	✅	'online'	online/offline/hybrid
location	text			
note	text			
ATTENDANCE

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
lesson_id	uuid	✅		FK→LESSON
student_id	uuid	✅		FK→STUDENT_PROFILE
status	attendance_status	✅	'present'	present/late/absent/excused
reason	text			
marked_at	timestamptz	✅	now()	
LESSON_LOG

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
lesson_id	uuid	✅		FK→LESSON
summary	text	✅		
feedback	text			
next_plan	text			
visibility	text	✅	'parent_student'	공개 범위
INTEGRATION_LINK

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
lesson_id	uuid	✅		FK→LESSON
provider	text	✅		zoom/discord
external_id	text			외부 미팅 ID
join_url	text	✅		
start_url	text			호스트 URL
3.11 ASSIGNMENT / ASSIGNMENT_ASSIGNEE
ASSIGNMENT

컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
tutor_id	uuid	✅		FK→TUTOR_PROFILE
title	text	✅		
description	text			
due_at	timestamptz	✅		등록+24h 이상
created_at	timestamptz	✅	now()	
ASSIGNMENT_ASSIGNEE

컬럼명	타입	NOT NULL	기본값	설명
assignment_id	uuid	✅		PK(FK)→ASSIGNMENT
student_id	uuid	✅		PK(FK)→STUDENT_PROFILE
status	assignment_status	✅	'pending'	pending/in_progress/submitted/graded/overdue
submitted_at	timestamptz			
due_override	timestamptz			개별 마감(선택)
3.12 CONSULTATION_REQUEST
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
parent_id	uuid	✅		FK→PARENT_PROFILE
tutor_id	uuid	✅		FK→TUTOR_PROFILE
student_id	uuid			FK→STUDENT_PROFILE(선택)
topic	text	✅		
channel	text	✅	'online'	phone/online/offline
proposed_slots	tstzrange[]			제안 시간대 다중
confirmed_slot	timestamptz			확정 시간
status	consultation_status	✅	'requested'	requested/proposed/confirmed/cancelled
created_at	timestamptz	✅	now()	
updated_at	timestamptz	✅	now()	
Note: 확정은 양측 승인 이벤트 후에만 confirmed.

3.13 NOTIFICATION
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
user_id	uuid	✅		FK→USER_ACCOUNT
channel	text	✅		email/push/sms
template	text	✅		
payload	jsonb	✅	'{}'	데이터
scheduled_at	timestamptz			
sent_at	timestamptz			
status	text	✅	'queued'	queued/sent/failed
3.14 AUDIT_LOG
컬럼명	타입	NOT NULL	기본값	설명
id	uuid	✅	gen_random_uuid()	PK
actor_user_id	uuid	✅		FK→USER_ACCOUNT
entity_table	text	✅		예: grade_record
entity_id	uuid	✅		
action	text	✅		insert/update/delete
old_data	jsonb			
new_data	jsonb			
created_at	timestamptz	✅	now()	
ip	inet			
user_agent	text			
4) PK/FK 구조 요약과 카디널리티
모든 테이블 PK: uuid

FK 필수 인덱스: *_id 컬럼들(B-Tree)

카디널리티:

학부모–학생, 선생–학생은 LINK 테이블로 M:N

학생–성적 1:N, 성적–버전 1:N

학생–루틴 1:N, 루틴–체크 1:N

선생–수업 1:N, 수업–출결 1:N(학생별)

과제–할당 1:N(학생별)

상담: 학부모/선생 각각 1:N, 학생 선택 연결 0..1:N

5) 인덱스 전략
기본
단일 B-Tree: 모든 FK 컬럼, created_at, scheduled_at, due_at

유니크: USER_ACCOUNT(email_search_digest) (고정 솔트를 포함한 해시)

복합/부분
GRADE_RECORD (student_id, academic_year, term, subject_id)
→ 최신 성적/추세 조회 최적화

DAILY_ROUTINE_CHECK (routine_id, check_date)
→ 완료율 계산

ATTENDANCE (lesson_id, student_id)
→ 수업별 출결 조회

ASSIGNMENT_ASSIGNEE (student_id, status, coalesce(due_override, a.due_at))
→ 다가오는 과제(부분 인덱스 where status IN ('pending','in_progress'))

CONSULTATION_REQUEST (tutor_id, status, created_at)
→ 미응답/확정 대기 정렬

GIN/GiST
PORTFOLIO_ITEM.tags GIN(JSONB)

CONSULTATION_REQUEST.proposed_slots GiST(range)

BRIN/파티셔닝
대용량 시계열: AUDIT_LOG.created_at, GRADE_RECORD_VERSION.changed_at, DAILY_ROUTINE_CHECK.check_date에 BRIN

파티션: 월/분기 range 파티션(특히 AUDIT_LOG, DAILY_ROUTINE_CHECK, GRADE_RECORD_VERSION)

6) 제약 및 비즈니스 규칙
Note: RBAC/RLS로 역할 범위 제한(학생=본인, 학부모=연결 학생, 선생=담당 학생)

Note: GRADE_RECORD 수정 시 반드시 GRADE_RECORD_VERSION이 1 증가하며 스냅샷 적재

Note: PORTFOLIO_ITEM은 deleted_at 기반 소프트 삭제, 보존 최소 10년

Note: CONSULTATION_REQUEST.status='confirmed'는 양측 승인 이벤트 완료 시에만 허용(체크 제약 또는 트리거)

Note: ASSIGNMENT.due_at는 현재시각+24h 이상(체크 제약)

Note: ATTENDANCE는 존재하는 LESSON과 해당 선생–학생 관계에 한해 허용(애플리케이션/트리거 검증)

7) 데이터 타입·검증 규칙
점수: numeric(5,2) 0..100, 체크 제약 score BETWEEN 0 AND 100

백분위: numeric(5,2) 0..100

학년도: int 1900..2100 범위 체크

term: smallint (1/2) 또는 ENUM

PII: bytea(pgcrypto), 조회 시 복호화, 검색은 별도 해시 컬럼 사용

날짜·시간: timestamptz 표준화(UTC 저장, 로컬 변환은 앱 계층)

8) 정규화 수준 분석
3NF 유지: 사용자/프로필/링크/마스터(SCHOOL, SUBJECT, GRADE_LEVEL) 분리

비정규화(읽기 전용): 아래 마테뷰/요약 테이블 제안

grade_trend_mv(student_id, subject_id, academic_year, term, score, percentile, updated_at)

upcoming_assignments_mv(student_id, assignment_id, due_at, status)

9) 성능 최적화 고려 및 대표 쿼리
9.1 성적 추세 그래프(개인 단일 과목)
-- 마테뷰가 있을 경우
SELECT academic_year, term, score, percentile
FROM grade_trend_mv
WHERE student_id = $1 AND subject_id = $2
ORDER BY academic_year, term;

-- 원천 테이블 직접 집계(인덱스 필요)
SELECT academic_year, term,
       MAX(score) AS score, MAX(percentile) AS percentile
FROM grade_record
WHERE student_id = $1 AND subject_id = $2 AND deleted_at IS NULL
GROUP BY academic_year, term
ORDER BY academic_year, term;
9.2 다가오는 과제(학생용)
SELECT a.id, a.title,
       COALESCE(aa.due_override, a.due_at) AS due_at,
       aa.status
FROM assignment_assignee aa
JOIN assignment a ON a.id = aa.assignment_id
WHERE aa.student_id = $1
  AND aa.status IN ('pending','in_progress')
  AND COALESCE(aa.due_override, a.due_at) > now()
ORDER BY COALESCE(aa.due_override, a.due_at) ASC
LIMIT 50;
9.3 출결 요약(수업별)
SELECT lesson_id,
       COUNT(*) FILTER (WHERE status='present') AS present_cnt,
       COUNT(*) FILTER (WHERE status='late')    AS late_cnt,
       COUNT(*) FILTER (WHERE status='absent')  AS absent_cnt
FROM attendance
WHERE lesson_id = $1
GROUP BY lesson_id;
성능 팁

읽기 P95 ≤ 200ms 목표: 인덱스 커버 쿼리, 필요시 SELECT ... FOR SHARE SKIP LOCKED로 경합 완화

버스트 구간(성적 입력/수업 시간): 배치 쓰기, 큐 기반 비동기 알림, 커넥션 풀 사이징

10) RLS/테넌트 범위 정책 노트
세션 변수
앱에서 로그인 시 SET app.current_user_id = '<uuid>'

필요 시 SET app.current_role = 'student|parent|tutor'

예시 정책(학생 본인 데이터)
-- 학생 본인 성적 접근
CREATE POLICY student_grades_self
ON grade_record
FOR SELECT USING (
  EXISTS (
    SELECT 1 FROM student_profile sp
    WHERE sp.id = grade_record.student_id
      AND sp.user_id::text = current_setting('app.current_user_id', true)
  )
);
예시 정책(학부모 → 연결 학생)
CREATE POLICY parent_grades_linked
ON grade_record
FOR SELECT USING (
  EXISTS (
    SELECT 1
    FROM parent_profile pp
    JOIN parent_student_link l ON l.parent_id = pp.id
    WHERE l.student_id = grade_record.student_id
      AND pp.user_id::text = current_setting('app.current_user_id', true)
  )
);
예시 정책(선생 → 담당 학생)
CREATE POLICY tutor_grades_assigned
ON grade_record
FOR SELECT USING (
  EXISTS (
    SELECT 1
    FROM tutor_profile tp
    JOIN tutor_student_link tl ON tl.tutor_id = tp.id
    WHERE tl.student_id = grade_record.student_id
      AND tp.user_id::text = current_setting('app.current_user_id', true)
  )
);
Note: RLS 활성화 시 모든 테이블에 ALTER TABLE ... ENABLE ROW LEVEL SECURITY; 적용. 최소권한 DB 롤(읽기/쓰기 분리), 자격 증명 순환.

11) 감사/버전 관리 접근
모든 UPDATE/DELETE에 대해 AUDIT_LOG 레코드 삽입(트리거)

GRADE_RECORD는 업데이트 시 GRADE_RECORD_VERSION에 스냅샷 추가(증분 버전)

롤백: 특정 버전의 snapshot을 읽어 GRADE_RECORD에 재적용(새 버전+감사 기록)

12) 마이그레이션·버전 전략
원칙
스키마 버전 테이블: schema_migrations (version text pk, applied_at timestamptz)

전략: Expand → Backfill → Contract (무중단)

Expand: 새 컬럼/새 테이블 추가(널 허용)

Backfill: 배치로 데이터 채움, 코드 두 버전 호환

Contract: 구 컬럼/인덱스 제거

변경 예
assignment에 우선순위 추가: 컬럼 추가(널 허용) → 앱 릴리스 → 값 채움 → NOT NULL+기본값 설정

롤백
DDL는 가급적 전방 호환, 위험 변경은 feature flag

마테뷰 변경은 새 이름으로 생성→스왑→구 버전 드랍

13) 파티셔닝·아카이빙
파티션(월/분기): AUDIT_LOG, GRADE_RECORD_VERSION, DAILY_ROUTINE_CHECK

아카이브: 3년 초과 히스토리는 아카이브 스키마로 이동(읽기 전용 뷰 노출)

14) 보안·프라이버시
저장 시 암호화: PII는 pgcrypto(PGP)로 bytea 저장, 키 순환

전송 암호화: TLS 1.2+

필드 레벨 권한: 일지 민감 코멘트·연락처 등은 역할별 가시성

FK 엄격성: ON DELETE RESTRICT/SET NULL 정책 명시(핵심 엔티티 보호)

소프트 삭제: deleted_at IS NULL 부분 인덱스 활용

15) 제약·검증 예시(체크/트리거)
조건(Condition)	조치(Action)
assignment.due_at < now() + interval '24 hours'	체크 제약 위반(422), 저장 차단
consultation.status='confirmed' AND confirmed_slot IS NULL	트리거로 거부
grade_record.score NOT BETWEEN 0 AND 100	체크 제약 거부
출결 생성 시 선생–학생 관계 없음	트리거 거부(+AUDIT_LOG)
16) 요약 관계(카디널리티 재표기)
USER_ACCOUNT 1:0..1 STUDENT/ PARENT/ TUTOR_PROFILE

PARENT_PROFILE M:N STUDENT_PROFILE

TUTOR_PROFILE M:N STUDENT_PROFILE

STUDENT_PROFILE 1:N GRADE_RECORD, DAILY_ROUTINE, PORTFOLIO_ITEM, ATTENDANCE, ASSIGNMENT_ASSIGNEE

GRADE_RECORD 1:N GRADE_RECORD_VERSION

TUTOR_PROFILE 1:N LESSON, ASSIGNMENT

LESSON 1:N ATTENDANCE, LESSON_LOG, INTEGRATION_LINK

PARENT_PROFILE/TUTOR_PROFILE 1:N CONSULTATION_REQUEST

디자인 가이드: 장기 학업·성과·포트폴리오 서비스 (UI/UX · Design System · Front-end)
1) Design System Overview
스타일: Classic, Monochrome

무드 키워드: Timeless · Minimal · Academic · Trustworthy

아이콘 원칙: 유틸리티 아이콘만 사용(arrow, chevron). 장식 아이콘 금지.

색 사용 규칙: primary, foreground, foreground-muted만 사용. 배경은 흰색(#FFFFFF) 고정. 상태색(성공/위험) 등은 톤/선/아이콘으로만 구분.

모션: 모든 트랜지션 제거(hover/reveal 등 애니메이션 금지). 상태 변화는 즉시 반영.

타입스케일: 학술 자료 가독성을 우선. 1.25 모듈러 스케일(예: 12/14/16/20/24/30/38px).

그리드: 모바일 1열, 태블릿 6열, 데스크탑 12열. 내부 여백 8px 배수.

참고 레퍼런스: Notion(포트폴리오 입력 UX), ClassDojo/Google Classroom(교사 상호작용/과제 패턴).

2) TailwindCSS Color Palette
단색 계열(Primary) + 텍스트(전경)만 정의. Secondary/Accent/Neutral은 Alias로 동일 팔레트에 매핑하여 규칙을 위배하지 않음.

2.1 토큰 맵
Token	Tailwind 변수	HEX	용도
Primary 500	--color-primary-500	#1E40AF	핵심 액션/강조
Primary 600	--color-primary-600	#1B3A9B	프레스/Active
Primary 700	--color-primary-700	#173286	헤더/굵은 강조
Foreground	--color-fg	#0B1220	본문 텍스트
Foreground Muted	--color-fg-muted	#475569	보조 텍스트
Background	--color-bg	#FFFFFF	페이지 배경(고정)
Alias(동일 팔레트 매핑)

secondary → primary-700

accent → primary-500

neutral → foreground (텍스트/라인만)

2.2 Tailwind 설정 예시
// tailwind.config.js
export default {
  theme: {
    extend: {
      colors: {
        primary: {
          500: '#1E40AF',
          600: '#1B3A9B',
          700: '#173286',
        },
        fg: {
          DEFAULT: '#0B1220',
          muted: '#475569',
        },
        bg: '#FFFFFF',
      },
      // 트랜지션 전부 사용 금지: 프로젝트 규칙으로 클래스 사용 금지
    },
    screens: {
      mobile: '320px',
      tablet: '768px',
      desktop: '1024px',
      wide: '1440px',
    },
  },
};
3) Breakpoints
mobile: ≥320px — 1열, 텍스트 우선

tablet: ≥768px — 6열, 보조 패널 옵션

desktop: ≥1024px — 12열, 사이드바+콘텐츠+보조

wide: ≥1440px — 12열 고정, 내부 여백 확대

예:

<div class="p-4 tablet:p-6 desktop:p-8">...</div>
4) Interaction Patterns
즉시 상태 반영: 클릭/체크/토글 시 시각 변화 즉시 반영, 애니메이션 없음.

피드백 단순화: 스낵바 대신 인라인 상태(텍스트·아이콘·보더) 표시.

키보드 접근성: :focus-visible 테두리 2px(primary-500), 최소 대비 3:1.

아이콘 사용: chevron-right, chevron-down, arrow-up/down/left/right만.

비공개 정보: 아이콘+텍스트 라벨 병기(아이콘 단독 사용 금지).

5) WCAG 2.2 Contrast 체크리스트
본문 텍스트 대비 ≥4.5:1 (fg on bg: 충족).

큰 텍스트(≥18pt/14pt bold) ≥3:1.

UI 컴포넌트/그래픽 객체 ≥3:1.

포커스 표시(2.4.11) 윤곽선 ≥3:1, 최소 면적 기준 준수.

포커스 가림 방지(2.4.12): 고정 헤더가 포커스 요소를 가리지 않도록 scroll-margin-top.

반복 입력 방지(3.3.7), 인증(3.3.8): 자동완성·패스키 지원.

:focus-visible { outline: 2px solid #1E40AF; outline-offset: 2px; }
6) 컴포넌트 사양 (상태별 표)
6.1 버튼(Button)
상태	배경	텍스트	보더	예시 클래스
Default	primary-500	#FFFFFF	transparent	bg-primary-500 text-white
Hover	primary-700	#FFFFFF	transparent	hover:bg-primary-700
Active	primary-600	#FFFFFF	transparent	active:bg-primary-600
Disabled	#E5E7EB(회색)	fg-muted	transparent	disabled:bg-gray-200 disabled:text-fg-muted
<button class="px-4 py-2 bg-primary-500 text-white hover:bg-primary-700 active:bg-primary-600 disabled:bg-gray-200 disabled:text-fg-muted">저장</button>
6.2 입력(Input)
상태	배경	텍스트	보더	예시 클래스
Default	#FFFFFF	fg	#CBD5E1	border border-slate-300
Hover	#FFFFFF	fg	#94A3B8	hover:border-slate-400
Active/Focus	#FFFFFF	fg	primary-500(2px)	focus:outline-none focus:border-primary-500
Disabled	#F8FAFC	fg-muted	#E2E8F0	disabled:bg-slate-50 disabled:text-fg-muted
6.3 탭(Tabs)
상태	텍스트	인디케이터	예시
Default	fg-muted	없음	text-fg-muted
Active	fg	2px bar(primary-500)	border-b-2 border-primary-500
Disabled	fg-muted	없음	opacity-50 pointer-events-none
6.4 테이블(Row)
상태	배경	텍스트	보더
Default	bg	fg	#E5E7EB
Hover	#F8FAFC	fg	#E5E7EB
Active	#EEF2FF(연한 인디고)	fg	#C7D2FE
7) 레이아웃 컴포넌트
Topbar: 로고, 페이지 타이틀, 전역 검색, 알림(숫자 배지), 사용자 메뉴.

Sidebar(Desktop): 1차 내비게이션(대시보드/성적/루틴/포트폴리오/과제/출결/상담/일지).

BottomNav(Mobile): 최대 5개 탭(역할별 구성).

Content: 카드/표/폼, 최대 너비 desktop:max-w-[1200px].

Empty State: 흑백 일러스트 대신 텍스트 가이드. 예시 이미지:

https://picsum.photos/id/1011/800/400

https://picsum.photos/id/1025/800/400

라우트 스켈레톤(React)
<Route path="/app" element={<AppShell/>}>
  <Route path="dashboard" element={<Dashboard/>}/>
  <Route path="grades" element={<Grades/>}/>
  <Route path="routines" element={<Routines/>}/>
  <Route path="portfolio" element={<Portfolio/>}/>
  <Route path="tasks" element={<Tasks/>}/>
  <Route path="attendance" element={<Attendance/>}/>
  <Route path="consultations" element={<Consultations/>}/>
  <Route path="lesson-logs" element={<LessonLogs/>}/>
</Route>
8) 페이지 구현 (목적 · 핵심 컴포넌트 · 레이아웃)
8.1 대시보드(학생/학부모 공용)
목적: 성과 추세, 루틴 스트릭, 마감 임박 과제 한눈에.

컴포넌트: PerformanceChart, RoutineStreak, DueTasks, Alerts.

레이아웃: 모바일 1열 → 데스크톱 12열(6-6/4-4-4).

<section class="grid grid-cols-1 desktop:grid-cols-12 gap-4">
  <div class="desktop:col-span-6 bg-white border p-4">차트</div>
  <div class="desktop:col-span-6 bg-white border p-4">루틴</div>
  <div class="desktop:col-span-4 bg-white border p-4">과제</div>
  <div class="desktop:col-span-4 bg-white border p-4">알림</div>
  <div class="desktop:col-span-4 bg-white border p-4">메모</div>
</section>
8.2 성적(입력/목록/그래프)
목적: 학년·학교별 성적 기록 및 추세 확인.

컴포넌트: GradeForm, ImportCSV, GradeTable, TrendChart.

레이아웃: 좌측 필터(데스크톱) + 우측 표/그래프.

8.3 루틴(체크리스트)
목적: 일과 관리 및 완료율 계산.

컴포넌트: RoutineList, ProgressRing, RoutineEditor.

레이아웃: 모바일 카드 스택, 데스크톱 2열(리스트/상세).

8.4 포트폴리오
목적: 활동·성과 기록 및 공유(링크).

컴포넌트: PortfolioCard, TagFilter, AttachmentList, ShareDialog.

레이아웃: 보드(카드 3열) / 타임라인 전환.

8.5 출결(선생)
목적: 세션별 출석 상태 기록.

컴포넌트: SessionPicker, AttendanceGrid, Summary.

레이아웃: 데스크톱 12열 그리드(5열 리스트/7열 그리드).

8.6 과제
목적: 등록·할당·진행/제출 관리.

컴포넌트: AssignmentForm, AssigneeTable, DueChips.

레이아웃: 목록(좌)/상세(우) 분할.

이미지 예시: https://picsum.photos/id/1005/800/400

8.7 상담(학부모↔선생)
목적: 시간 제안/확정 스레드.

컴포넌트: SlotPicker, Thread, ICSButton.

레이아웃: 스레드형 카드.

8.8 수업 후 일지
목적: 수업 요약·피드백·다음 계획 기록/열람.

컴포넌트: LogEditor, AutoFill, VisibilityToggle.

9) 컴포넌트 예시 코드
카드(Card)
<article class="bg-white border border-slate-200 p-4 rounded-none">
  <header class="mb-2 text-fg font-medium">카드 제목</header>
  <p class="text-fg-muted">카드 설명 텍스트</p>
</article>
차트 컨테이너
<div class="bg-white border p-4">
  <h3 class="text-fg mb-2">성적 추세</h3>
  <img src="https://picsum.photos/id/1040/960/320" alt="placeholder chart"/>
</div>
리스트 + 체브론
<button class="w-full flex items-center justify-between px-4 py-3 border-b">
  <span class="text-fg">국어 2학기 성적</span>
  <span aria-hidden="true">›</span>
</button>
10) 타이포그래피 & 간격
본문: text-[16px] leading-7

보조: text-[14px] text-fg-muted

헤더: text-[20~30px] font-semibold

간격: 8px 단위(gap-2, gap-4, p-4, p-6)

11) 포커스·에러·상태
포커스: 2px primary-500 윤곽선, 오프셋 2px.

에러: 빨강 사용 금지. foreground로 텍스트, 보더 두께+아이콘으로 전달.

예: border-2 border-fg + aria-live="polite"

진행 표시: 스켈레톤 대신 로딩 텍스트(…) 사용.

12) 접근성 패턴
모든 아이콘은 aria-hidden="true", 텍스트 라벨 필수.

폼 묶음에 legend/label for 엄격 적용.

테이블은 캡션/스코프 헤더 사용.

13) 예시: 페이지 헤더(모바일→데스크톱)
<header class="flex items-center justify-between p-4">
  <h1 class="text-[20px] text-fg">대시보드</h1>
  <nav class="hidden desktop:flex gap-4">
    <a class="text-fg-muted hover:text-fg" href="#">성적</a>
    <a class="text-fg-muted hover:text-fg" href="#">루틴</a>
  </nav>
</header>
14) 상태 규격(요약 표)
링크(Link)
상태	텍스트	밑줄	예시
Default	primary-500	underline	text-primary-500 underline
Hover	primary-700	underline	hover:text-primary-700
Active	primary-600	underline	active:text-primary-600
Disabled	fg-muted	none	pointer-events-none text-fg-muted
체크박스
상태	보더	내부	라벨
Default	slate-400	none	fg
Hover	slate-500	none	fg
Checked	primary-500	primary-500	fg
Disabled	slate-300	none	fg-muted
15) 이미지 플레이스홀더(샘플)
https://picsum.photos/id/1012/1200/400

https://picsum.photos/id/1050/1200/400

16) 반응형 동작 요약
모바일: 카드 스택, 스크롤 우선, 상단 고정 CTA 배치 금지(시야 가림 방지).

태블릿: 두 열 카드, 보조 정보 패널 등장.

데스크톱: 12열, 사이드바 고정, 오른쪽 보조 패널(로그/주석).

17) 테스트 시나리오(디자인 품질)
대비 검사(텍스트/아이콘/포커스) 통과.

인터랙션 즉시 반응(transition class 없음).

키보드 탭 순서가 시각적 순서와 일치.

스크린리더: 영역/헤딩 레벨/라벨 일관.

18) 샘플 섹션 빌딩 블록
<section class="max-w-screen-desktop mx-auto p-4 tablet:p-6 desktop:p-8">
  <h2 class="text-[24px] text-fg mb-4">과제</h2>
  <div class="grid grid-cols-1 tablet:grid-cols-2 desktop:grid-cols-3 gap-4">
    <article class="bg-white border p-4">
      <header class="flex items-center justify-between mb-3">
        <span class="text-fg">수학 문제집 3장</span>
        <span aria-hidden="true">›</span>
      </header>
      <p class="text-fg-muted">마감: 2025-08-20</p>
    </article>
    <!-- 반복 -->
  </div>
</section>
19) 성능/구현 가이드
CSS 최소화: 원색 적게, 유틸리티 클래스만 사용.

폰트 로드: 시스템 폰트 스택(가변 폰트/웹폰트 미사용 권장).

그림자 금지, 실루엣은 보더/여백으로 구분.

아이콘 세트: chevron/arrow만 번들(트리 셰이킹).

20) QA 체크리스트
트랜지션/애니메이션 클래스 사용 여부 점검(없어야 함).

색 토큰 규칙 위반 없음(Primary/Foreground만).

포커스/키보드 사용성, 대비 기준 만족.

모바일 320px에서 레이아웃 깨짐 없음.

