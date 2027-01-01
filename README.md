# filex 한국어 언어팩 · Korean language pack

[설치 파일 다운로드](https://raw.githubusercontent.com/monster1991/filex-lang-ko/main/filex-app.json) · [번역 원본](translations/ko.json) · [용어집](GLOSSARY.md) · [English](#english)

[filex](https://github.com/BRF-Tech/filex)의 관리자 페이지, 파일 탐색기, 공유 페이지, 모바일 앱, 데스크톱 앱 및 서버 메시지를 한국어로 사용할 수 있는 커뮤니티 언어팩입니다. 설치에 필요한 파일은 **filex-app.json** 하나입니다.

| 항목 | 내용 |
|---|---|
| 언어팩 | lang-ko · 1.3.1 |
| 기준 카탈로그 | filex 0.76.3 |
| 한국어 적용 대상 | 9,914개 중 9,914개 등록 (100%) |
| 영어로 표시되는 미번역 항목 | 0개 |
| 요청 권한 | 없음 |

## 설치 및 업데이트

[공식 앱스토어](https://apps.filex.sh/apps/lang-ko)에서 심사가 완료된 버전을 설치할 수 있습니다. 직접 설치하려면 아래 단계를 따르세요.

1. 위의 설치 파일 링크를 마우스 오른쪽 버튼으로 클릭해 **다른 이름으로 링크 저장**을 선택합니다. 파일 이름은 `filex-app.json`으로 유지합니다.
2. 플랫폼 관리자로 관리자 페이지의 **Apps and plugins → Apps**를 엽니다.
3. 처음 설치할 때는 **Install → Files**에서 JSON 파일을 선택합니다. 이미 사용 중이면 기존 파일을 백업하고 한국어 언어팩 행의 **Upgrade**를 선택합니다.
4. 이름이 `lang-ko`이고 요청 권한이 없는지 확인한 뒤 설치합니다.
5. 언어 메뉴에서 **한국어**를 선택합니다.

1.3.1에서는 filex 0.76.3의 폴더 키 교체 경고, 이전 버전 및 휴지통 항목의 복원 거부 사유, 최근 파일 표시 설정, 2단계 인증 코드 재사용 안내와 저장 실패 메시지를 번역했습니다.

1.3.0에서는 filex 0.76.1의 시점 복원(Rewind), 저장소 사용 현황, 보호 기간, 자동화 규칙, 공동 편집 및 마운트 알림을 번역했습니다. 카탈로그에서 추가된 851개 키와 원문이 바뀐 81개 키를 검토하고 삭제된 29개 키를 제외했습니다.

1.2.0에서는 filex 0.75.1 카탈로그에 맞춰 한국어 문구 1,121개를 추가하고 원문이 바뀐 16개를 검토했습니다. 데스크톱과 모바일 앱, 문서 잠금, 이메일 주소 확인, 2단계 인증 초기화, AI 검색 및 Nextcloud 가져오기 안내를 포함합니다.

1.1.1에서는 감사 로그의 2단계 인증 등록 시작과 완료를 구분하고 생성 및 비활성화 문구를 수정했습니다.

1.1.0에서 테넌트별 앱 설정, 감사 로그, 설치 메시지, 버전 복원 안내 등 52개 문구를 추가했습니다. 권한과 키 관리 용어를 통일하고 비밀번호 재설정 완료 메시지를 바로잡았습니다.

1.0.1에서 filex 앱스토어 등록을 위한 메타데이터, 아이콘 및 한국어 적용 화면을 추가했습니다. 번역 내용은 1.0.0과 동일합니다.

1.0.0에서 네트워크 드라이브 연결 안내, 종단 간 암호화, 문서 저장 충돌 알림 등 남아 있던 577개 문구를 번역했습니다. 보관함(Vault) 용어도 통일했습니다.

100%는 filex 0.76.3의 한국어 적용 대상 키에 모두 값이 있다는 뜻입니다. 프로토콜명, 제품명, 명령어, 주소 예시와 서식 등은 원문을 유지했습니다. AI의 도움을 받아 번역했으며 실제 화면과 문맥에 대한 검수는 진행 중입니다.

## 번역 제안

[Issues](https://github.com/monster1991/filex-lang-ko/issues)에 사용 중인 filex 및 언어팩 버전, 화면 위치, 현재 문구와 제안하는 문구를 남겨 주세요. 화면을 첨부할 때는 계정, 서버 주소, 파일명 등 민감한 정보를 가려 주세요.

## English

This community-maintained Korean pack is based on [filex-lang-template](https://github.com/BRF-Tech/filex-lang-template). It covers the file explorer, admin interface, public pages, desktop and mobile apps, and server messages. The installable manifest contains translations only and requests no permissions.

Download [filex-app.json](https://raw.githubusercontent.com/monster1991/filex-lang-ko/main/filex-app.json). In **Admin → Apps and plugins → Apps**, install it from **Files** or upgrade the existing `lang-ko` entry. Select **한국어** in the language picker.

### Review status

Version 1.3.1 covers all 9,914 applicable strings for filex 0.76.3. It includes key replacement warnings, restore checks, recent files preferences, two-factor authentication and failed writes. In-app review is pending.

Version 1.3.0 covers all 9,896 applicable strings for filex 0.76.1, including Rewind, Storage space, protection periods, rules, collaborative editing and drive notifications. In-app review is pending.

Version 1.2.0 covers all 9,089 applicable strings for filex 0.75.1. It adds 1,121 Korean messages and reviews 16 revised source strings. The pack includes the mobile and desktop catalogues. Rendering on devices still needs testing.

Version 1.0.1 adds filex App Store listing metadata, an icon, and screenshots. Translation content remains unchanged from version 1.0.0.

Version 1.1.1 clarifies two-factor enrollment, creation and deactivation events in the audit log. Version 1.1.0 covers **7,969 of 7,969 applicable keys** in the filex 0.74.1 catalogue. It adds 52 messages for tenant app settings, audit logs, installation and version restoration. It also clarifies revocation actions and password reset feedback. Coverage counts populated keys. Protocol names, product names, command syntax, sample addresses and formatting patterns may match the original. The translation is AI-assisted and full human and in-app review is pending. Feedback is welcome, especially on tenant administration, file access and recovery messages.

### Contributing

Edit [translations/ko.json](translations/ko.json) and rebuild the manifest. Use the [glossary](GLOSSARY.md) for terminology. Preserve placeholders and code spans. Empty values in this release are plural forms that Korean does not use. The validator excludes those unused forms from its coverage count.

With Node.js 20 or newer, run the following from the repository root.

```sh
npm install --no-audit --no-fund
node scripts/pack.mjs build
npm run validate
node scripts/validate.mjs filex-app.json --complete
```

The scripts also work without npm dependencies using the built-in syntax checker. Installing dependencies enables the Vue message compiler. To compare with a newer filex release, run `node scripts/pack.mjs sync --from vX.Y.Z` and review the changed strings before rebuilding.

### License

[MIT](LICENSE). Thanks to BRF Teknoloji and the filex contributors for the language pack template and validators.
