# 퍼즐 아틀리에 — 매일 퍼즐 그림

퍼즐 아틀리에 앱이 인터넷에 연결되면 여기서 그날의 그림을 받아 가요.

- `daily.json`: 날짜별 목록 (`date`, `title`, `image`, `thumb`). 앱은 오늘 날짜까지의 그림만 보여 줘요.
- `images/<날짜>.jpg`: 1600×1000 퍼즐 그림
- `thumbs/<날짜>.jpg`: 480×300 미리보기

그림은 모두 직접 만든 그림이에요(퍼즐 아틀리에 저장소의 `tools/make-character-images.mjs --daily`로 생성).
새 날짜를 더하려면 생성기를 이 폴더에 다시 실행하면 돼요(이미 있는 날짜는 그대로 두고 합쳐요).

```
node make-character-images.mjs <이 폴더> --daily 2027-01-20 30
```

이 저장소는 GitHub Pages로 공개돼요: https://carus-lee.github.io/puzzle-atelier-daily/daily.json
