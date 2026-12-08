# (주)명품고속관광 홈페이지 시안

단일 페이지 반응형 시안입니다. 빌드 도구 없이 `index.html` 하나와 `assets/` 폴더로 동작합니다.

## 구성

- `index.html` — 전체 페이지 (HTML + CSS + JS 포함)
- `assets/` — 실제 운행 사진, 차량 내·외관 사진, 로고(`logo-stamp.png` 헤더용 자주 도장 · `logo-stamp-white.png` 푸터용 흰 도장), 지도, 웹폰트(Pretendard)

### 섹션 순서

1. HERO — 크루즈·인바운드·단체 행사 (전체 버스 행사를 아우르는 카피)
2. ABOUT — 회사소개
3. CRUISE — 크루즈터미널 행사 (대규모 동시 배차·터미널 출입 행정)
4. **INBOUND — 인바운드 행사 안내**
   - 아자마라 크루즈·한복 환영단 현장 와이드 사진
   - 픽업·샌딩 거점 4곳 (김해국제공항 / 부산역 / 부산국제여객터미널 / 크루즈터미널)
   - 주요 투어 코스 (부산 · 경주 · 영남권)
   - 여행사·인솔자 전담 지원 (다국어 가이드 공조, 호차 표지판·터미널 출입 행정, 정시 도열, 일정 변경 대응)
   - MICE·기업 인센티브 (대규모 동시 배차, VIP·우등 의전)
5. SAFETY — 안전 운행·전담 승무원 (행사 전 브리핑 사진)
6. FLEET — 보유차량·서비스 (차량 카드 6종: 45인승·31인승 우등·카운티 25인승·쏠라티 16인승·벤츠 스프린터 16인승(VIP)·크루즈 셔틀)
   - 카드(또는 `자세히 보기`)를 누르면 차종 상세 모달이 열립니다. 내·외관 사진(썸네일 전환), MODEL·SEAT·INSIDE·USE 제원, `이 차량으로 견적 문의` 버튼 포함.
   - 모달은 ESC·바깥 클릭·닫기 버튼으로 닫히고, 모바일에서는 화면 아래에서 올라와 내부 스크롤됩니다.
7. GALLERY — 현장 스케치
8. QUOTE — 견적 문의 (이용 구분: 일반 전세 / 크루즈 행사 / 인바운드 투어 / 기업·MICE)
9. LOCATION — 오시는 길

## 미리 보기

로컬 파일로 열어도 화면은 나오지만, 웹폰트(Pretendard)는 브라우저 보안 정책 때문에
`file://`로 열면 적용되지 않고 시스템 한글 폰트로 대체됩니다. 폰트까지 그대로 보려면
간단한 웹서버로 열어 주세요.

```
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/index.html
```

## 수정할 때

- 색·타이포는 `index.html` 상단 `:root` 변수에서 한 번에 바꿀 수 있습니다.
  (`--navy-900`, `--gold-500`, `--gold-600` 등)
- 회사 정보(주소·전화·팩스·메일)는 CONTACT 영역, 견적 폼 하단 카드, 푸터 세 곳에 있습니다.
  개인 휴대폰 번호와 담당자 성함은 넣지 않았습니다.
- 푸터 하단(`.footer-legal`)에 법인명·대표자·사업자등록번호·설립일·주사무소·차고지를 표기합니다.
  대표자 생년월일, 법인등록번호, 세금계산서용 메일은 넣지 않았습니다.
- 설립일은 사업자등록증의 개업연월일(2013. 06. 17)을 기준으로 `2013년 설립`으로 표기합니다.
  여객자동차운송사업등록증의 등록일(2002. 05. 10)은 화면에 쓰지 않습니다.
- 회사소개 하단 사실 바(`.about-facts`)의 설립 연도·등록·차고지 문구는 사업자등록증과 여객자동차운송사업등록증을 기준으로 합니다.
- 사전등록·출입 공문 같은 내부 실무 용어는 화면에 쓰지 않고, `터미널 출입 행정` 같은 대외용 표현으로 바꿔 둡니다.
- 헤더 로고는 `assets/logo-stamp.png`(자주 도장), 푸터 로고는 `assets/logo-stamp-white.png`(흰 도장 + '명품' 글자는 배경이 비치는 투명)를 씁니다.
- 헤더·푸터의 한글 상호와 영문 상호는 자간(`letter-spacing`)으로 가로 폭을 맞춰 두었습니다.
  글자 크기나 폰트를 바꾸면 두 줄의 폭이 다시 어긋나므로 `.brand-name`/`.brand-en`,
  `.footer-brand strong`/`em`의 자간을 함께 조정해 주세요.
- 견적 폼은 서버 없이 동작합니다. 제출하면 FormSubmit(`https://formsubmit.co/ajax/mptour10@hanmail.net`)으로
  내용을 JSON POST로 바로 보내므로 문의자가 메일 앱을 열 필요가 없습니다. 필드는 name·email·phone·vehicle·
  date(출발일)·end_date(도착일)·people·route·message 이고, `email`은 메일의 Reply-To(회신 주소)로 쓰입니다.
  도착일은 선택 입력이며 비우면 당일 일정으로 봅니다. 전송 성공/실패는 `#resultOk`·`#resultFail` 모달로 안내합니다.
  * FormSubmit은 첫 제출 때 mptour10@hanmail.net 으로 활성화 확인 메일을 보내고, 그 링크를 눌러야 이후 접수분이 메일함에 도착합니다.
- 사진을 바꿀 때는 `assets/`에 같은 이름으로 넣으면 됩니다.
  (`hero-desktop.jpg` 2000×1125, `hero-mobile.jpg` 1100×1467, `mice-dawn.jpg`(크루즈 섹션 4:3), `fleet.jpg`, `g1.jpg`·`g3.jpg` 3:2,
  `inbound.jpg`, `inbound-band.jpg`, `cruise-dawn.jpg`(MICE 섹션), `safety.jpg`, `briefing.jpg` 3:4,
  `vehicle-large.jpg`, `vehicle-shuttle.jpg`, `vehicle-interior45.jpg`, `vehicle-interior.jpg`(31인승),
  `vehicle-side.jpg`, `vehicle-front.jpg`, `vehicle-large-side.jpg`, `vehicle-large-front.jpg`,
  `vehicle-county-side.jpg`, `vehicle-county-front.jpg`, `vehicle-county-in1.jpg`, `vehicle-county-in2.jpg`,
  `vehicle-solati.jpg`, `vehicle-solati-interior.jpg`,
  `vehicle-sprinter.jpg`, `vehicle-sprinter-front.jpg`, `vehicle-sprinter-in1.jpg`, `vehicle-sprinter-in2.jpg`)
  차량 앞면 사진(`vehicle-front.jpg`·`vehicle-large-front.jpg`)은 4:5 세로 비율로 잘라 두었고,
  카드(`.vehicle-media`)와 상세 모달(`.vm-main`)·썸네일은 모두 `object-fit:contain`에 어두운 남색 배경을 써서
  4:5·16:9·4:3 어떤 비율의 사진도 위아래·앞뒤가 잘리지 않고 차량 전체가 보입니다.
  차종 상세 모달의 큰 사진도 `object-fit:contain`이라 원본 비율 그대로 보이고, 카드 사진은 모달 썸네일에도 그대로 쓰입니다(중복 임베드 없음).
- 현장 스케치(`.gallery-grid`)는 가로 3열 동일 크기 카드입니다. 첫 칸 브리핑 사진은 세로 원본이라
  `.shot--briefing`(object-position: center 78%)으로 아래쪽 기사님들이 잘 보이게 잘라 보여 줍니다.

## 사진 출처

모든 사진은 재형님이 보내 주신 실제 운행 현장 사진(2026-12-02, 부산항 크루즈터미널 도열·브리핑,
31인승 우등·45인승 실내외, 카운티 25인승·쏠라티 16인승·벤츠 스프린터 16인승(VIP) 실내외)입니다.
차량 사진에서 타사 상호(신라투어·뉴대림고속관광)·차량 번호판은 지우고 사용했고,
리무진 옆모습 사진은 바닥의 물기·오염을 정리했습니다.
카운티 사진은 뒤에 있던 아파트를 지우고 하늘·나무·주차장 배경으로 바꿨습니다(차량 본체는 원본 그대로).
카운티 정면 사진은 원본 운행 사진에서 타사 상호(신라투어)·'전세' 문구·번호판만 지우고 앞유리·배경은 그대로 두었습니다.
카운티 옆모습은 회사 실제 도색(名品 고속관광·T.051)921-1010) 차량 사진에서 열린 뒤문의 번호판만 지웠고,
카운티 실내 2장(앞→뒤·뒤→앞)을 상세 모달에 함께 넣었습니다.
벤츠 스프린터는 새로 받은 사진(2026-12-03)으로 정면(전세·번호판 제거)·옆모습(뉴대림고속관광 상호 제거)·실내 2장을 넣었고,
사진 원본 비율 그대로라 카드와 모달에서 범퍼까지 잘리지 않습니다.
로고는 8번 시안(v3: 중간 자주 도장 + 흰 글자)을 쓰고, 파비콘도 같은 로고로 다시 만들었습니다.
푸터에는 같은 도장의 흰색 버전(`logo-stamp-white.png`, '명품' 글자는 배경이 비침)을 씁니다.
지도는 OpenStreetMap 타일로 만든 정적 이미지이며, 화면 하단에 저작자 표기를 넣었습니다.
