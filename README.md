<div align="center">

<img src="assets/AppIcon.png" width="120" alt="에버가든 앱 아이콘">

# 에버가든 랜딩 페이지

**다녀온 곳마다 정원이 자라요** 🌱

지역을 인증하면 그곳의 식물이 내 정원에 피어나요.<br>
여행을 계획하고, 기록하고, 미래의 나에게 타임캡슐을 묻어 보세요.

[🌐 사이트 보기](https://evergarden-labs.github.io/evergarden-web/) ·
[🤖 안드로이드 테스터 참여](https://play.google.com/apps/testing/com.ysj.evergarden) ·
[💬 테스터 그룹](https://groups.google.com/g/evergarden-testers)

<br>

<img src="assets/plant_sprout_1.png" width="40" alt="">&nbsp;&nbsp;
<img src="assets/plant_marigold_3.png" width="40" alt="">&nbsp;&nbsp;
<img src="assets/plant_dongbaek_3.png" width="40" alt="">&nbsp;&nbsp;
<img src="assets/plant_lupine_3.png" width="40" alt="">&nbsp;&nbsp;
<img src="assets/plant_redtulip_3.png" width="40" alt="">

</div>

---

## 📱 미리보기

<table>
  <tr>
    <td align="center"><img src="assets/shots/garden.png" width="190" alt="꽃이 가득 핀 정원"></td>
    <td align="center"><img src="assets/shots/planner.png" width="190" alt="지도 위 여행 계획"></td>
    <td align="center"><img src="assets/shots/arrange.png" width="190" alt="AI 순서 정리"></td>
    <td align="center"><img src="assets/shots/capsule.png" width="190" alt="타임캡슐"></td>
  </tr>
  <tr>
    <td align="center"><b>여행이 자라는 정원</b></td>
    <td align="center"><b>지도 위 여행 계획</b></td>
    <td align="center"><b>AI 순서 정리</b></td>
    <td align="center"><b>타임캡슐</b></td>
  </tr>
</table>

## 🧩 페이지 구성

| 구역 | 내용 |
|---|---|
| 첫 화면 | 한 줄 소개 · 테스터 참여 버튼 · 정원 그림 |
| 기능 소개 | 정원 · 여행 계획(AI 순서 정리) · 타임캡슐 + 아카이브 · 커뮤니티 · 간편 로그인 |
| 테스터 모집 | 그룹 가입 → 테스터 되기 → 설치하기 |
| 아래쪽 | 개인정보처리방침 · 문의하기 |

## 🎨 디자인

앱과 한 세트처럼 보이도록 앱의 색 · 글꼴 · 그림을 그대로 썼어요.

- **색** — 크림 배경 `#FBF4E8` · 갈색 테두리 `#5A3E2B` · 초록 `#2F6E55` · 분홍 `#F4A9A3`
- **글꼴** — 제목 [Jua](https://fonts.google.com/specimen/Jua) · 손글씨 [Gaegu](https://fonts.google.com/specimen/Gaegu) · 본문 [Noto Sans KR](https://fonts.google.com/noto/specimen/Noto+Sans+KR)
- **그림** — 앱의 픽셀 아이콘 · 식물 · 요정 (`image-rendering: pixelated`로 또렷하게)
- 휴대폰 · 컴퓨터 화면 모두 맞춰 보여요

## 📂 폴더 구조

```
evergarden-web/
├── index.html        # 페이지 전체 (HTML + CSS 한 파일)
└── assets/
    ├── AppIcon.png    # 앱 아이콘 · 파비콘
    ├── pixel_icon_*   # 기능별 픽셀 아이콘
    ├── plant_*        # 정원 식물
    └── shots/         # 앱 화면 캡처
```

빌드 도구 없이 파일만으로 돌아가는 정적 페이지예요.

## 🛠 로컬에서 보기

```bash
python3 -m http.server 4173
```

브라우저에서 <http://localhost:4173> 을 열면 돼요.

## 🚀 배포

GitHub Pages로 배포해요. `main`에 push하면 1~2분 뒤 자동으로 반영돼요.

> 처음 한 번만: 저장소 **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**

---

<div align="center">
<img src="assets/mascot_fairy.png" width="56" alt=""><br>
<sub>© 2026 Evergarden Labs</sub>
</div>
