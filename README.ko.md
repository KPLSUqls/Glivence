<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/wordmark-light.svg">
    <img src="assets/wordmark-light.svg" alt="Glivence" width="340">
  </picture>
  <h3>Glide with Ease.</h3>
  <p>AI 앱을 위한 나만의 Windows 데스크톱 작업 공간</p>
  <p><b>Windows x64</b> · <b>v1.0.0</b> · English &amp; 한국어</p>
  <p><a href="README.md">English</a> | 한국어</p>
  <p><a href="https://github.com/KPLSUqls/Glivence/releases"><b>다운로드 및 출시 노트</b></a></p>
</div>

![ChatGPT와 Antigravity를 나란히 배치한 Glivence 작업 공간](assets/screenshots/workspace.webp)

## 여러 앱을 하나의 작업 공간에서

Glivence(글라이번스)는 평소 사용하던 데스크톱 앱을 하나의 작업 공간으로 모아주는 프로그램입니다. 여러 AI 어시스턴트를 전환하고, 코딩 에이전트를 동시에 활용하며, 일반 데스크톱 앱까지 기존 인터페이스 그대로 사용할 수 있습니다.

별도의 브라우저나 AI 서비스를 제공하는 대신 기존 앱 창의 위치, 크기, 표시 상태를 관리합니다. 사용하던 앱은 그대로, 작업 공간만 더 편리하게 구성해 보세요.

## 주요 기능

### 자유로운 작업 공간

- 사이드바에서 등록된 앱을 빠르게 전환하세요.
- 최대 4개 앱을 분할 배치하고, 원하는 슬롯으로 앱을 드래그하세요.
- 필요할 때 창 관리를 일시정지하고 다시 재개하거나 작업 공간을 재정렬하세요.

![슬롯 번호와 빈 슬롯이 표시된 3분할 화면](assets/screenshots/split-layout.webp)

### 나만의 스타일

밝은 테마와 어두운 테마, 9가지 강조 색상 중 원하는 조합을 선택하세요. 설치된 앱을 탐색하고 사용자 지정 앱을 등록하며 사이드바 순서를 변경할 수 있습니다. 앱별 이름, 아이콘, 실행 설정도 개인화할 수 있습니다.

| 테마 및 색상 | 앱 관리 |
| :---: | :---: |
| <img src="assets/screenshots/appearance.webp" alt="테마 및 강조 색상 설정" width="360"> | <img src="assets/screenshots/app-management.webp" alt="등록 앱 및 연결 상태 관리" width="360"> |

<div align="center">
  <img src="assets/screenshots/app-customization.webp" alt="앱별 이름, 아이콘, 실행 설정" width="440">
  <p><i>앱별 커스터마이징</i></p>
</div>

### 그 밖의 편의 기능

- 빠른 앱 등록 및 수동 창 선택
- 시스템 트레이 지원 및 닫기 버튼으로 숨기기 옵션
- 설정 내보내기, 가져오기 및 초기화
- 실험적 Windows 작업표시줄 통합
- 한국어 및 영어 인터페이스
- 설치형·포터블 업데이트 확인

## 다운로드 및 시작하기

공식 배포 파일과 SHA-256 체크섬은 [GitHub Releases](https://github.com/KPLSUqls/Glivence/releases)에서 확인할 수 있습니다.

| 배포 형태 | 파일 | 사용 방법 |
| --- | --- | --- |
| 설치형 | `Glivence-Setup.exe` | 설치 프로그램을 실행하고 안내에 따라 설치합니다. |
| 포터블 | `Glivence-Portable.zip` | 쓰기 가능한 폴더에 압축을 모두 해제한 뒤 `Glivence.exe`를 실행합니다. `portable.flag`를 실행 파일 옆에 유지하세요. |

1. Glivence를 실행하고 사이드바의 **+** 버튼으로 앱을 등록하세요.
2. 앱을 선택해 전환하고, 분할 버튼과 드래그 앤 드롭으로 작업 공간을 구성하세요.
3. **환경설정**에서 원하는 테마와 앱 설정을 적용하세요.

포터블 설정은 실행 파일 옆의 `Data` 폴더에 저장됩니다. 외부 창의 안전한 복구를 위한 기록은 Windows 로컬 앱 데이터 경로에도 저장될 수 있습니다.

## 실행 환경 및 호환성

- Windows 11 x64(검증 환경)
- .NET 데스크톱 런타임이 포함되어 별도 설치가 필요하지 않습니다.
- 연결하려는 앱은 PC에 설치되어 있거나 실행할 수 있어야 합니다. AI 서비스나 구독은 포함되지 않습니다.
- 화면 크기와 각 앱의 최소 창 크기에 따라 사용할 수 있는 분할 배치가 달라집니다. 앱별 호환성에는 차이가 있으며 작업표시줄 통합은 실험적 기능입니다.

최초 출시 버전은 디지털 서명되지 않아 Windows SmartScreen 경고가 나타날 수 있습니다. 공식 Releases에서 파일을 내려받고 `SHA256SUMS.txt`와 파일의 SHA-256 값을 비교해 주세요.

## 업데이트

Glivence는 24시간마다 새 버전을 자동 확인하거나 **환경설정 → 정보**에서 수동으로 확인할 수 있습니다. 업데이트 다운로드 및 적용은 사용자 승인을 거쳐 진행됩니다. 새 버전은 이 저장소의 공식 GitHub Releases를 통해 배포합니다.

## 피드백 및 고지

버그 제보와 개선 제안은 [GitHub Issues](https://github.com/KPLSUqls/Glivence/issues)를 이용해 주세요. Glivence 버전, Windows 버전, 문제가 발생한 앱과 재현 절차를 함께 알려주시면 도움이 됩니다. 스크린샷과 로그의 개인정보는 제거해 주세요.

서드파티 오픈소스 라이선스 고지는 프로그램에 포함되어 있으며 **환경설정 → 정보**에서 확인할 수 있습니다.

Glivence는 독립적인 프로그램으로, 소개된 외부 앱 및 서비스와 제휴 관계가 없으며 공식 지원이나 보증을 받는 제품이 아닙니다. 각 서비스의 이름과 로고는 해당 권리자에게 귀속됩니다.

## 라이선스

Glivence는 개인, 교육 및 상업적 목적으로 무료로 사용할 수 있는 소스 코드 비공개 프로그램입니다. 관련 법률과 서드파티 라이선스가 허용하는 경우를 제외하고 무단 수정, 재판매 및 재배포는 허용되지 않습니다. 자세한 내용은 [소프트웨어 이용허락 조건](LICENSE)을 확인해 주세요.
