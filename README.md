<div align="center">

![설스터디 학습 플래너와 멘토 피드백](https://raw.githubusercontent.com/Team-Wego/SeolStudy-BE/develop/docs/seolstudy-hero.svg)

# 설스터디 · Frontend

**멘티에게는 오늘의 할 일을, 멘토에게는 피드백을 기다리는 과제를 먼저 보여 줍니다.**

제4회 Blaybus MVP 개발 해커톤 · 수능 국어·영어·수학 학습 코칭

![Vue](https://img.shields.io/badge/Vue_3-18765C?style=flat-square&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_7-5741AB?style=flat-square&logo=vite&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-244477?style=flat-square)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS_4-03698A?style=flat-square&logo=tailwindcss&logoColor=white)

[서비스와 백엔드](https://github.com/Team-Wego/SeolStudy-BE#readme) · [화면 구성](#화면-구성) · [서비스 화면](#서비스-화면) · [팀과 기여](#팀과-기여) · [로컬 실행](#로컬-실행)

</div>

## 서비스 화면

<p align="center">
  <a href="https://raw.githubusercontent.com/taehuni/taehuni/cea00671a48849a3e795a2b2222005e4bbcbe6b0/assets/seolstudy/mentor.png"><img src="https://raw.githubusercontent.com/taehuni/taehuni/cea00671a48849a3e795a2b2222005e4bbcbe6b0/assets/seolstudy/mentor.png" width="74%" alt="멘토 대시보드의 학생별 과제 진척도와 피드백 대기 목록"></a>
  <a href="https://raw.githubusercontent.com/taehuni/taehuni/cea00671a48849a3e795a2b2222005e4bbcbe6b0/assets/seolstudy/mentee.png"><img src="https://raw.githubusercontent.com/taehuni/taehuni/cea00671a48849a3e795a2b2222005e4bbcbe6b0/assets/seolstudy/mentee.png" width="22%" alt="멘티 플래너의 필수 과제와 공부 시간표"></a>
</p>

멘티가 플래너에서 완료한 **수열의 합 연습문제**가 멘토 대시보드의 **피드백 작성 필요** 목록에 표시됩니다.

<sub>왼쪽은 멘토 대시보드, 오른쪽은 멘티 플래너입니다. Vue 컴포넌트를 예시 데이터로 실행한 뒤 HTML과 CSS를 별도로 렌더링한 이미지입니다. 실제 브라우저와 일부 차이가 있을 수 있습니다.</sub>

## 화면 구성

[로그인](src/views/auth/LoginView.vue) 후 서버가 반환한 역할에 따라 첫 화면이 달라집니다. 멘티는 홈에서 공부를 시작하고, 멘토는 대시보드에서 피드백이 필요한 학생을 찾습니다.

| 멘티 · 오늘의 공부 | 멘토 · 학생별 코칭 |
| --- | --- |
| [홈](src/apps/mentee/views/home/HomeView.vue)에서 과제와 자율 학습을 구분하고 공부 시간을 기록합니다. | [대시보드](src/apps/mentor/views/DashboardView.vue)에서 담당 멘티와 미작성 피드백을 확인합니다. |
| [과제 상세](src/apps/mentee/views/home/TaskDetailView.vue)에서 학습지 사진을 올려 공부를 인증합니다. | [일일 멘토링](src/apps/mentor/components/mentee-detail/DailyMentoringTab.vue)에서 과제와 플래너에 피드백을 남깁니다. |
| [피드백](src/apps/mentee/views/feedback/FeedbackView.vue)에서 일간·주간·월간·플래너 기록을 골라 읽습니다. | [월간 스케줄](src/apps/mentor/components/mentee-detail/MonthlyScheduleTab.vue)에서 주간·월간 피드백을 작성합니다. |

### 멘티가 공부를 인증하면 멘토는 어디서 확인할까?

1. 멘티가 **공부 인증하기**를 누르고 사진을 선택합니다. 이미지 업로드, 과제 제출, 완료 상태 변경이 차례로 성공하면 화면에 **공부 인증 완료!**가 표시됩니다.
2. 멘토가 대시보드를 열면 **피드백 작성 필요** 목록에 제출 후 피드백을 받지 못한 과제가 표시됩니다. **피드백 남기기**를 누르면 해당 학생의 상세 화면이 열립니다.
3. 멘토는 피드백 문장에서 중요한 부분을 드래그해 형광펜을 적용합니다. 멘티는 [피드백 상세](src/apps/mentee/views/feedback/FeedbackDetailView.vue)에서 해당 문구가 강조된 글을 읽습니다.

## 화면과 API

| 동작 | 화면 코드 | 요청 코드 |
| --- | --- | --- |
| 역할별 홈 이동 | [로그인](src/views/auth/LoginView.vue) | [회원 로그인](src/api/auth/authApi.js) |
| 이름·학년·목표 대학과 프로필 이미지 변경 | [프로필 편집](src/apps/mentee/views/mypage/ProfileEditView.vue) | [회원 조회·수정](src/api/member/memberApi.js) |
| 과제 사진 업로드와 제출 | [과제 상세](src/apps/mentee/views/home/TaskDetailView.vue) | [과제 API](src/api/task/taskApi.js) |
| 학생 전환과 메모 저장 | [학생 프로필](src/apps/mentor/components/mentee-detail/MenteeProfile.vue) | [멘토링 API](src/api/mentoring/mentoringApi.js) |
| 피드백 작성과 조회 | [일일 멘토링](src/apps/mentor/components/mentee-detail/DailyMentoringTab.vue) | [피드백 API](src/api/feedback/feedbackApi.js) |

**학생 메모**는 입력란에서 포커스가 빠질 때 마지막 저장값과 비교합니다. 변경이 있을 때만 저장을 요청합니다. [서버의 메모 처리](https://github.com/Team-Wego/SeolStudy-BE/blob/develop/src/main/java/com/wego/seolstudybe/member/service/MemberService.java)

**현재 한계** · 사진 업로드와 제출, 완료 처리가 별도 요청이어서 중간에 실패하면 일부 변경만 남을 수 있습니다. 형광펜은 선택한 문구를 기준으로 표시하므로 같은 문구가 반복되면 모두 강조됩니다.

## 팀과 기여

프론트엔드에 병합된 대표 PR을 기여자별로 정리했습니다. PM과 서버 구현은 [백엔드 팀 기여 내역](https://github.com/Team-Wego/SeolStudy-BE#팀과-기여)에서 확인할 수 있습니다.

| 기여자 | 주요 변경 |
| --- | --- |
| [@ghi512](https://github.com/ghi512) | [주간·월간 캘린더](https://github.com/Team-Wego/SeolStudy-FE/pull/11) · [공부 시간 입력](https://github.com/Team-Wego/SeolStudy-FE/pull/16) · [학생 상세](https://github.com/Team-Wego/SeolStudy-FE/pull/29) |
| [@HoodRyan](https://github.com/HoodRyan) | [채팅과 알림](https://github.com/Team-Wego/SeolStudy-FE/pull/12) · [담당 멘티 목록](https://github.com/Team-Wego/SeolStudy-FE/pull/21) · [피드백 형광펜](https://github.com/Team-Wego/SeolStudy-FE/pull/38) |
| [@pilltong22](https://github.com/pilltong22) | [플래너 화면](https://github.com/Team-Wego/SeolStudy-FE/pull/19) · [과제 제출 수정](https://github.com/Team-Wego/SeolStudy-FE/pull/50) |
| [@rosieisor](https://github.com/rosieisor) | [마이페이지](https://github.com/Team-Wego/SeolStudy-FE/pull/17) · [멘토 대시보드](https://github.com/Team-Wego/SeolStudy-FE/pull/32) · [피드백 작성 화면 이동](https://github.com/Team-Wego/SeolStudy-FE/pull/49) |

## 로컬 실행

[package.json](package.json)의 Node.js 버전 조건은 `^20.19.0 || >=22.12.0`입니다. 저장소 루트에서 아래 명령을 실행합니다.

~~~bash
npm ci
npm run dev
~~~

[Vite 설정](vite.config.js)으로 실행한 개발 서버의 주소는 터미널에서 확인합니다. API를 로컬 서버로 연결하려면 프로젝트 루트의 `.env.local`에 아래 값을 설정하고 개발 서버를 다시 시작합니다.

~~~dotenv
VITE_API_BASE_URL=http://localhost:8080
~~~

로그인 이후의 흐름을 확인하려면 [백엔드 실행 환경](https://github.com/Team-Wego/SeolStudy-BE#실행-방법)과 멘토·멘티 계정 데이터가 필요합니다. [Axios 설정](src/api/index.js)은 쿠키를 포함해 요청하며 [채팅](src/composables/useChat.js)은 SockJS와 STOMP를 사용합니다.

빌드는 `npm run build`, 빌드 결과 미리보기는 `npm run preview`로 실행합니다.

[라이선스](LICENSE)
