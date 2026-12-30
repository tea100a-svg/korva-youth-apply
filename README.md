# 대한민국재향군인회 서산시 청년단 — 신입 회원 가입 신청서

서산시 재향군인회 청년단 신입 회원 가입 신청을 받는 모바일 친화 웹 페이지입니다.  
카카오톡 등으로 링크를 받아 바로 열어 작성·제출할 수 있도록 큰 글씨와 넉넉한 터치 영역으로 만들었습니다.

- **배포 주소**: https://tea100a-svg.github.io/korva-youth-apply/
- **구성**: 단일 파일 `index.html` (외부 라이브러리 없음)

## 입력 항목

| # | 항목 | 필드명 | 필수 |
|---|------|--------|------|
| 1 | 성명 | `name` | 필수 |
| 2 | 생년월일 (`1985-03-15` 또는 주민번호 앞 6자리 `850315`) | `birth_date` | 필수 |
| 3 | 연락처 (자동 하이픈) | `phone` | 필수 |
| 4 | 군종 (육군·해군·공군·해병대·의경/전경·기타 직접입력) | `military_branch` | 필수 |
| 5 | 계급 (빠른 선택 칩 + 직접입력) | `rank` | 필수 |
| 6 | 군번 | `service_number` | 선택 |
| 7 | 주소 (읍·면·동 포함) | `address` | 필수 |
| 8 | 직업 또는 직장 | `job` | 필수 |
| 9 | 추천인 / 메모 | `note` | 선택 |

## 저장 방식

- Supabase 프로젝트(`재봉 프로젝트`)의 `public.youth_applications` 테이블에 REST API(`POST /rest/v1/youth_applications`, `Prefer: return=minimal`)로 저장합니다.
- 정적 페이지에는 **Publishable key**만 사용하며, 비밀키(`sb_secret_...`)는 사용하지 않습니다.
- 익명 사용자는 `INSERT`만 가능하고 `SELECT`는 비공개입니다. 제출된 신청서는 PIN 인증 RPC `get_youth_applications(pin)`로만 조회할 수 있습니다.
- 입력 정보는 청년단 가입 등록 목적으로만 사용하며 사무국장에게만 전달됩니다.

## 수정 방법

1. `index.html`을 수정합니다.
2. 변경 사항을 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 자동 반영됩니다.
