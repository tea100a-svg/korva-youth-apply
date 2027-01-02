# 대한민국재향군인회 서산시 청년단 — 신입 회원 가입 신청서

서산시 재향군인회 청년단 신입 회원 가입 신청을 받는 모바일 친화 웹 페이지입니다.  
카카오톡 등으로 링크를 받아 바로 열어 작성·제출할 수 있도록 큰 글씨와 넉넉한 터치 영역으로 만들었습니다.

- **배포 주소**: https://tea100a-svg.github.io/korva-youth-apply/
- **구성**: 단일 파일 `index.html` (외부 라이브러리 없음)

## 입력 항목

| # | 항목 | 필드명 | 필수 |
|---|------|--------|------|
| 1 | 성명 | `name` | 필수 |
| 2 | 성명 (영문) (영문 대문자 자동 변환, `HONG GILDONG`) | `name_en` | 필수 |
| 3 | 생년월일 (`1985-03-15` 또는 주민번호 앞 6자리 `850315`) | `birth_date` | 필수 |
| 4 | 연락처 (자동 하이픈) | `phone` | 필수 |
| 5 | 군종 (육군·해군·공군·해병대·의경/전경·기타 직접입력) | `military_branch` | 필수 |
| 6 | 계급 (빠른 선택 칩 + 직접입력) | `rank` | 필수 |
| 7 | 군번 | `service_number` | 선택 |
| 8 | 주소 (읍·면·동 포함) | `address` | 필수 |
| 9 | 직업 또는 직장 | `job` | 필수 |
| 10 | 본인 사진 (선택, 1000px JPEG로 줄여 Storage 업로드) | `photo_url` | 선택 |
| 11 | 추천인 / 메모 | `note` | 선택 |

## 저장 방식

- Supabase 프로젝트(`재봉 프로젝트`)의 `public.youth_applications` 테이블에 REST API(`POST /rest/v1/youth_applications`, `Prefer: return=minimal`)로 저장합니다.
- 정적 페이지에는 **Publishable key**만 사용하며, 비밀키(`sb_secret_...`)는 사용하지 않습니다.
- 익명 사용자는 `INSERT`만 가능하고 `SELECT`는 비공개입니다. 제출된 신청서는 PIN 인증 RPC `get_youth_applications(pin)`로만 조회할 수 있습니다.
- 입력 정보는 청년단 가입 등록 목적으로만 사용하며 사무국장에게만 전달됩니다.

## 임원용 신청 현황 페이지 (`admin.html`)

- **주소**: https://tea100a-svg.github.io/korva-youth-apply/admin.html (신청서 하단 푸터의 `임원용 신청 내역 확인 →` 링크로도 접속)
- 처음 열면 `사무국장 · 임원 PIN` 입력 화면이 나오고, PIN이 맞으면 Supabase RPC `get_youth_applications(pin)`로 신청 목록을 불러옵니다. PIN은 페이지에 저장되어 있지 않습니다.
- 단장님 보고용 요약 바(총 건수·상태별 건수), 보고용 표(순번·사진·성명(영문 성명이 있으면 성명 아래 작게 표시)·생년월일·연락처·군종/계급·군번·주소·직업/직장·추천인/메모·접수일시(KST)·상태), 사진 확대 모달, 상태 변경·삭제, 카톡 보고문 복사, `보고서 보기`(A4 인쇄·캡처용 화면)와 `@media print`(A4 가로)를 제공합니다.
- 상태 변경·삭제는 PIN 검증이 포함된 RPC `update_youth_application_status(p_id, p_status, pin)` · `delete_youth_application(p_id, pin)`을 사용합니다. 상태 값은 `접수대기` · `확인중` · `승인완료` · `반려`입니다.
- 삭제하면 신청 행과 함께 첨부 사진도 Supabase Storage(`youth-photos`)에서 지웁니다. `delete_youth_application` RPC가 해당 사진 1개에 대해 2분짜리 삭제 허용권(`youth_photo_delete_grants`)을 발급하고, Storage 정책(`youth_photos_delete_granted`)이 허용권을 확인할 때만 사진 삭제 API가 동작합니다(PIN 없이 아무 사진이나 지울 수 없음).
- 모바일(960px 미만)에서는 카드 목록으로, 보고서 보기·인쇄에서는 표로 표시됩니다.

## 수정 방법

1. `index.html`을 수정합니다.
2. 변경 사항을 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 자동 반영됩니다.
