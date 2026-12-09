# 마스터 비서실 🐻

밍지님의 하루를 한 화면에 정리해 두는 작은 비서실이에요.
휴대폰에 맞춰 만든 웹앱이라, 홈 화면에 추가하면 앱처럼 열려요.

## 파일 구성

```
secretary-office/
├─ index.html            화면과 동작 (이 파일 하나로 다 돌아가요)
├─ data.json             매일 고치는 하루 데이터 (아래 설명)
├─ manifest.json         앱 이름·아이콘·색 (홈 화면 추가에 쓰여요)
├─ assets/
│  └─ office-hero.png    홈 화면 위쪽의 사무실 그림
└─ icons/
   ├─ icon-512.png            앱 아이콘 512×512
   ├─ icon-192.png            앱 아이콘 192×192
   ├─ icon-maskable-192.png   안드로이드 적응형 아이콘
   ├─ icon-maskable-512.png   안드로이드 적응형 아이콘
   ├─ apple-touch-icon.png    아이폰 홈 화면 아이콘 180×180
   ├─ favicon-32.png          브라우저 탭 아이콘 32×32
   └─ favicon.ico             파비콘 (16·32·48)
```

## 매일 고치는 곳: data.json

`date` 를 오늘 날짜로 바꾸고, 인사말·일정·할 일·메모를 적으면 화면에 그대로 나와요.

```json
{
  "date": "2026-12-09",
  "greeting": "좋은 아침이에요, 밍지님!",
  "bubble": "오늘은 일정 2개, 할 일 3개예요.",
  "schedules": [
    { "id": "s-0930", "time": "09:30", "title": "팀 미팅", "location": "3층 회의실", "tag": "업무", "done": false }
  ],
  "tasks": [
    { "id": "t-report", "title": "보고서 마무리", "tag": "업무", "priority": "high", "done": false }
  ],
  "notes": [
    { "id": "n-today", "title": "오늘의 메모", "body": "적고 싶은 내용", "color": "lavender" }
  ],
  "focusMinutes": 25
}
```

- `time` 은 `"HH:MM"` 24시간 형식. 시간순으로 자동 정렬돼요.
- `tag` 는 `업무` · `개인` · `건강` · `생활` 에 색이 입혀지고, 다른 말을 써도 그대로 보여요.
- `priority` 는 `high` · `normal` · `low`.
- `notes[].color` 는 `lavender` · `mint` · `peach` · `butter`.
- `id` 는 겹치지 않게만 지어 주세요. 체크 표시를 이 id에 맞춰 기억해요.

## 하루 체크는 기기에 저장돼요

할 일·일정 체크, 그리고 화면에서 바로 추가한 할 일/메모는 그 휴대폰에만 저장돼요
(`data.json` 은 건드리지 않아요). 날짜가 바뀌면 새로 시작하고, 14일치만 남겨요.

체크한 내용까지 `data.json` 으로 옮기고 싶으면
**캐릭터 화면 → 비서실 도구 → data.json 복사 / 내려받기** 를 쓰면 돼요.

## 열어 보는 방법

1. **그냥 열기** — `index.html` 을 더블클릭하면 화면은 다 보여요.
   이때는 브라우저 보안 규칙 때문에 `data.json` 을 못 읽어서, 화면에 들어 있는 예시 데이터로 보여요.
2. **서버에 올리기 (권장)** — 폴더째 GitHub Pages, Netlify, Vercel 같은 곳에 올리면
   `data.json` 이 매일 자동으로 반영되고, 주소도 고정돼 홈 화면에 추가하기 좋아요.
   집에서 잠깐 볼 때는 폴더에서 `python3 -m http.server 8000` 을 실행하고
   `http://localhost:8000` 을 열어도 돼요.

## 홈 화면에 추가

- **Galaxy·안드로이드 (Chrome)**: 사이트를 연 뒤 오른쪽 위 ⋮ → **앱 설치** 또는 **홈 화면에 추가**
- **iPhone (Safari)**: 아래 공유 버튼 → **홈 화면에 추가**
