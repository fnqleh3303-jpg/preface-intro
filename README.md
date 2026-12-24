<!-- GitLab은 직접 쓴 p·h1 태그의 align을 무시한다. 가운데 정렬은 align=center인 div 안에 마크다운으로 쓴다. -->
<div align="center">

<img src="logo.webp" width="360" alt="preface 로고" />

# Preface

**상상 말고, 내 3D 얼굴을 원하는 대로.**

휴대폰 영상 47초로 내 3D 얼굴을 만들고,<br />
원하는 부위를 원하는 만큼 바꿔 보는 성형 시뮬레이션 서비스입니다.

[서비스 바로가기](https://k15b204.p.ssafy.io) &nbsp;·&nbsp; [소개 영상](https://www.youtube.com/watch?v=zGFnitcoZGc) &nbsp;·&nbsp; [발표 자료](https://preface-presentation.vercel.app)

<sub>SSAFY 자율 프로젝트 · B204</sub>

<br />

<img src="intro.png" width="800" alt="상상 말고, 내 3D 얼굴을 원하는 대로. preface" />

</div>

## 프로젝트 소개 📝

**Preface**는 휴대폰 카메라로 얼굴 영상을 찍어 내 얼굴 3D 모델을 만들고, 그 모델로 성형 결과를 미리 체험해 볼 수 있는 서비스입니다.

2025년 전 세계 성형 수술은 **1,790만 건**입니다. 하지만 2D 기반 시뮬레이션을 써 보고 실제 결정·상담에 참고한 사람은 7.3%에 불과했고, "성형외과에 직접 가서 상담받는 게 부담스러웠어요"라는 응답도 있었습니다. 상담을 받아 본 사람 중 71.4%는 원하는 모양을 말로 설명했고, 의사와 '같은 그림'을 그린다고 느낀 사람은 42.9%였습니다.

Preface는 말과 남의 얼굴 대신 내 3D 얼굴로 이야기하게 합니다. 원하는 부위를 원하는 만큼 바꿔 보고, AI 상담실장이 변화 부위를 제안하며, 내 표정을 그대로 따라 하는 3D 얼굴로 결과를 확인합니다.

### 주요 기능

<!-- 기능 화면의 얼굴은 실제 사람 대신 AI 휴먼 얼굴로 바꾼 이미지다. -->
<table>
  <tbody>
    <tr>
      <td width="440" align="center" valign="middle">
        <img src="feature-capture.gif" width="400" alt="3D 얼굴 만들기 촬영 화면" />
      </td>
      <td width="440" align="center" valign="middle">
        <img src="feature-simulation.gif" width="400" alt="성형 시뮬레이션 화면" />
      </td>
    </tr>
    <tr>
      <td width="440" align="center" valign="top">
        <b>3D 얼굴 만들기</b><br />
        <sub>휴대폰 하나로 내 3D 얼굴</sub>
      </td>
      <td width="440" align="center" valign="top">
        <b>성형 시뮬레이션</b><br />
        <sub>원하는 부위를 원하는 만큼</sub>
      </td>
    </tr>
    <tr>
      <td width="440" align="center" valign="middle">
        <img src="feature-ai-consult.gif" width="400" alt="AI 상담실장 화면" />
      </td>
      <td width="440" align="center" valign="middle">
        <img src="feature-expression.gif" width="400" alt="표정 트래킹 화면" />
      </td>
    </tr>
    <tr>
      <td width="440" align="center" valign="top">
        <b>AI 상담실장</b><br />
        <sub>AI가 변화 부위 제안</sub>
      </td>
      <td width="440" align="center" valign="top">
        <b>표정 트래킹</b><br />
        <sub>내 표정을 그대로</sub>
      </td>
    </tr>
  </tbody>
</table>

## 핵심 기술 ⚙️

휴대폰 영상 47초, 어떻게 3D 얼굴이 될까요?

```mermaid
flowchart LR
    REC["녹화"] --> PICK["사진 고르기"]
    PICK --> SFM["카메라 · 깊이"]
    SFM --> FIT["머리 맞추기"]
    FIT --> PART["부위 맞추기"]
    PART --> TEX["색 입히기"]
    TEX --> CHECK["결과 확인"]
```

| 단계 | 하는 일 | 쓰는 기술 | 결과 |
| :--- | :--- | :--- | :--- |
| **녹화** | 휴대폰으로 얼굴 한 바퀴 찍기 | 휴대폰 브라우저 · 음성 안내 · 자이로 | 46.9초, 1,406프레임 |
| **사진 고르기** | 녹화 중 각도마다 가장 선명한 사진 | 자이로·얼굴 각도 2.5° 칸 · 선명도 점수 | 91장 (1,406프레임 중, 흐림·눈 감음 제외) |
| **카메라 · 깊이** | 카메라 위치와 얼굴 깊이 계산 | COLMAP SfM · SIFT 특징점 · 사람 분할 마스크 | 3,962점 (사진 87장이 함께 찾은 얼굴 점) |
| **머리 맞추기** | 기본 머리를 내 얼굴 모양으로 | Google GNM 통계 머리 · SfM 점 · 얼굴 윤곽 맞춤 | 17,821점 (모두 같은 구조라 편집 가능) |
| **부위 맞추기** | 눈꺼풀 · 코 · 턱선은 사진으로 따로 | 눈꺼풀 접힘선 · 코 옆선·콧구멍 맞춤 · 얼굴·목 경계 | 3부위 (기본 머리가 못 만드는 부위) |
| **색 입히기** | 사진 색을 3D 피부에 입히기 | GPU 텍스처 굽기 · 사람별 헤어라인 · 민머리 피부 | 2048² UV 피부 지도 |
| **결과 확인** | 실제 사진과 겹쳐 닮았는지 확인 | 찍은 카메라 그대로 3D를 그림 · 실제 사진과 겹쳐 비교 | 18장 (만들 때 안 쓴 사진으로 채점) |

## 트러블슈팅 🔧

처음부터 이렇게 잘 나왔을까요? 그렇지 않았습니다.

부딪힌 문제들: 측면 깊이 부정확 · 3D 생성 실패 · 긴 모델링 시간 · 평균 얼굴로 채워진 부위 · 어색한 피부 · 쌍꺼풀이 사라짐 · 코가 틀어짐 · 거북목처럼 쏠린 목 · 뭉툭한 턱선 · 두피에 남은 머리카락 색 · 헤어라인 경계 · 4K 영상 초점값 · 흐린 프레임 · 눈 감은 프레임 · 기종마다 다른 카메라 · 자이로 축 방향 · 텍스처 이음매 · 동시 접속 대기 · 표정 트래킹 깨짐 · 카톡 압축 화질 · 콧구멍 모양 · 정면에 몰린 사진

그중 핵심 세 가지입니다.

### 문제 1. 측면 깊이 부정확

- **원인**: MediaPipe 랜드마크는 고개를 돌릴수록 점이 어긋납니다. AI가 사진마다 468개 기준점을 새로 짐작해 찍기 때문입니다.
- **해결**: 사진끼리 짝지은 점을 씁니다.
  - **SIFT**: 눈꼬리 · 점 · 주름처럼 모양이 또렷한 곳을 찾아 사진끼리 짝짓습니다.
  - **SfM**: 그 짝으로 카메라 위치와 3D 점을 계산합니다. SfM 점은 여러 사진에서 짝지어진 같은 곳이라, 고개를 돌려도 같은 자리에 있습니다.
- **결과**: 깊이는 SfM 점으로, MediaPipe 점은 부위 이름표로만 씁니다.

| 전 | 후 |
| :---: | :---: |
| 코가 사진보다 튀어나옴 | 사진 옆선에 맞음 |

### 문제 2. 잦은 3D 생성 실패

1차 배포 · 55건 중 19건 실패 (34.5%)

- **원인**: 사람마다 촬영 방식이 다릅니다. 같은 시간 간격으로 사진을 고르면 정면에 몰리고 옆은 비어 있습니다.
- **해결**: 녹화하면서 각도도 함께 기록합니다. 시간이 아니라 각도로 사진을 고르기 위한 방법입니다.

| 방식 | 사진 분포 | 결과 |
| :--- | :--- | :---: |
| 시간 간격 | 정면에 몰리고 옆은 비어 있음 | 실패 |
| 새 각도 칸 | 옆모습까지 고르게 | 성공 |

- **결과**: 3D 생성 실패율 **34.5% → 9.3%**

### 문제 3. 긴 모델링 시간

PoC · 3D 1건 만드는 데 13분 37초

| 원인 | 해결 |
| :--- | :--- |
| 피부 지도 약 400만 칸마다 사진 수십 장의 색을 섞는 같은 계산을 반복 | GPU로: 칸마다 같은 계산을 한꺼번에 |
| 사진 수십 장마다 따로 하는 계산을 한 장씩 차례로 돌려 나머지 코어는 놀고 있었음 (코어 8개 중 1개만 사용) | 코어 8개 모두 사용 |
| PoC에서 확인하려고 만든 계산(후보 형상 평가 · 눈 색 측정 · 확인용 회색 그림)이 서비스에도 그대로 남아 매번 돌고 있었음 | 필요한 계산(사진 맞춤 · 부위 맞춤 · 텍스처)만 남김 |

- **결과**: 영상을 올리고 3D 얼굴이 완성될 때까지 **13분 37초 → 3분 24초**

### 유저 테스트

캠퍼스 내 부스 운영을 통해 유저 테스트를 실시했습니다.

| 문항 (1·2차 유저 테스트) | 1차 | 2차 |
| :--- | :---: | :---: |
| 내 얼굴과 얼마나 닮았나요? (10점 만점) | 6.36 | **8.11** |
| 피부가 어색한가요? (어색하다고 답한 사람) | 63.6% | **15.8%** |

## 팀원 👨‍💻👩‍💻

프로젝트에 참여한 팀원과 담당 역할입니다.

| 팀장 · FE · QA | INFRA · QA | BE · 발표 | AI · 3D | AI · 3D | AI · 3D | AI · 챗봇 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 양은하 | 나주원 | 오민근 | 고우정 | 김채원 | 김민서 | 박민규 |

## 프로젝트 기술 스택 💡

### 프론트엔드

![Next.js](https://img.shields.io/badge/Next.js_16.4-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19.3-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

- **Next.js · React · TypeScript**로 화면을 구성하고, **Tailwind CSS 4 · Zustand 5**로 스타일과 상태를 관리합니다.
- **three.js · React Three Fiber**로 3D 얼굴을 그리고, **MediaPipe**로 촬영 중 얼굴 각도와 표정을 읽습니다.
- **Node.js 24 · pnpm 11**, **Vitest · Playwright**를 사용합니다.

### 백엔드

![Java](https://img.shields.io/badge/Java_25-ED8B00?style=for-the-badge)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle_9.8-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)

- **Java 25 · Spring Boot 4.1** 기반으로 카카오·구글 로그인, 3D 작업 접수, AI 상담 중계를 처리합니다.
- **Spring Data JPA · Flyway**로 데이터 접근과 마이그레이션을 관리하고, **JUnit · Testcontainers**로 검증합니다.
- **Job Manager**가 멈춘 작업을 작업 대기열로 되돌립니다.

### AI · 3D

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch_2.14-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

- **COLMAP(pycolmap) SfM · SIFT**로 카메라 위치와 얼굴 깊이를 계산하고, **Google GNM** 통계 머리를 내 얼굴 모양으로 맞춥니다.
- **PyTorch · CUDA 12.6**으로 GPU에서 텍스처를 굽고, **OpenCV · MediaPipe**로 영상에서 각도별 사진을 고릅니다.
- **FastAPI**로 AI 상담 API를 제공하고, **uv · ruff**로 의존성과 코드 검사를 관리합니다.

### 데이터베이스·스토리지

![MySQL](https://img.shields.io/badge/MySQL_8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7.4-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge)

- **MySQL 8.0**: 회원과 작업 상태를 저장합니다.
- **Redis 7.4**: 3D 작업 대기열(Redis 리스트)을 관리합니다.
- **Amazon S3**: 녹화 영상과 3D 결과 파일을 보관합니다.
- **SeaweedFS**: 로컬 개발에서 쓰는 S3 호환 저장소입니다.

### 인프라·협업

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

- **SSAFY EC2 · Docker · Caddy**: 운영·개발 서버에서 앱을 컨테이너로 실행하고 HTTPS를 처리합니다.
- **RunPod · H200 GPU 서버**: GPU 워커를 실행합니다.
- **GitLab CI**: MR 검사, 이미지 빌드와 배포를 맡습니다.
- **Prometheus · Grafana**: 서버와 작업을 모니터링하고 Mattermost로 알림을 보냅니다.

버전은 원본 저장소의 빌드·의존성 설정을 기준으로 정리했습니다. 소스 코드와 내부 개발 문서는 비공개로 관리합니다.

## 프로젝트 아키텍처 🏛

### 서비스 아키텍처

![Preface 시스템 아키텍처](architecture-ko.png)

사용자 요청은 Caddy를 거쳐 Spring API로 가고, API가 3D 작업을 Redis 리스트에 넣습니다. GPU 워커는 API에 작업을 요청해 받아 3D를 만들고 결과를 Amazon S3에 저장합니다. 운영 서버는 EC2입니다.

### 전체 아키텍처

![Preface 전체 아키텍처](architecture.png)

서비스 구성에 더해 빌드·배포(GitLab CI · CI Runner · Registry), 개발 서버, 모니터링·알림(Prometheus · Grafana · Mattermost), DB 백업, IaC(Terraform)까지 담은 전체 구성입니다.

### 저장소 구성

| 경로 | 주요 역할 |
| :--- | :--- |
| apps/web | 촬영, 3D 편집·비교, AI 상담, 표정 트래킹 화면 |
| services/backend | Spring API(로그인 · 작업 접수 · AI 상담 중계), Job Manager(멈춘 작업 복구) |
| services/gpu-worker | 3D 얼굴 생성 파이프라인, Frame Extractor, Edit Validator, AI 상담 API |
| contracts | 영역 간 API·메시지 계약 (edit · frame-extraction · reconstruction) |
| infra | AWS(S3 · IAM), EC2(Caddy · 앱 compose · 모니터링), 로컬 개발 compose, CI Runner, 병합 봇 |
| scripts | 사람·AI·CI 공용 스크립트 (이름 검사, 브랜치·MR 생성, 배포, 릴리스) |
| .gitlab | CI 파이프라인(`.gitlab-ci.yml`, `.gitlab/ci/`), MR 템플릿 |
| docs | 기획·명세·설계·규칙·안내 문서 |
| exec | 포팅 매뉴얼 (SSAFY 제출) |

이 저장소는 프로젝트 소개용입니다. 소스 코드와 개발 이력은 별도 비공개 저장소에서 관리합니다.
