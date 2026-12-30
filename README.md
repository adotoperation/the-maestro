# THE MAESTRO — 오케스트라 지휘 리듬

16비트 픽셀아트 감성의 오케스트라 지휘 리듬 웹 게임입니다.

## 실행 방법 (로컬 서버 권장)

오디오·캔버스 이미지 에셋을 원활하게 로드하기 위해 간단한 정적 웹 서버로 실행해 주세요.

```bash
python -m http.server 8765
```

실행 후 브라우저에서 `http://localhost:8765/index.html` 에 접속합니다.

## 주요 파일 구성

- `index.html` — 타이틀 화면, 11곡 LP 선택 화면(별점 난이도·4×2 훈장 배너), 연주 스테이지 및 판정/리듬 엔진
- `훈장.webp` — 8단계 지휘자 등급 메달 스프라이트 시트 (`hframes=4, vframes=2`, `1344×756`)
- `assets/charts.js` — 수록 악보 차트 데이터 (`mahler`, `beethoven9`)
- `assets/*.mp3` — 오디오 트랙 (`mahler.mp3`, `beethoven9.mp3`)
- `assets/composer_*.webp` — 작곡가 16비트 픽셀아트 초상화
