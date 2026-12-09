# bestiary-atelier-img-2

신수 공방(bestiary-atelier)의 **둘째** 그림 저장소다(2026-12-09 열림 — 사용자 「신수공방 이미지 저장소 2번으로 바꿔줘」). **새 그림(webp)은 여기 `img/` 에 올린다.**
첫 저장소 [bestiary-atelier-img](https://github.com/polos0117/bestiary-atelier-img)(0 번)는 닫혔다 — 이미 있는 이름의 교체만. **기록(`records/`)은 첫 저장소 그대로다.**

## 왜 하나 더 두나

GitHub Pages 사이트 한 개는 1 GB 까지다(첫 저장소 그림이 약 830 MB). 앞 저장소의 그림은 지우지도 옮기지도 않는다 — 옛 주소가 그대로 산다.

어느 그림이 어느 저장소에 있는지는 등록기가 `bestiary-atelier` 의 `data/img.json` 에 `"where": {"<파일>": 1}` 로 적고,
화면(`lib/img.js` · `lib/dex.js` 의 `BASES`)이 그 번호로 주소를 고른다: `https://polos0117.github.io/bestiary-atelier-img-2/img/<파일>`.

## 자리

```
img/<신수>_<세계>_<화풍>_f.webp           세계 그림(1024×1536 · webp 품질 90) — 파일 이름 규칙은 코드 저장소 IMAGE_RULES.md
img/<신수>_<세계>_<화풍>_f_casualN.webp   일상컷 N(90 = 캐릭터만의 컷)
```

- 같은 이름은 덮지 않는다 — 두 저장소 어디에든 같은 이름이 있으면 올리는 도구가 멈춘다.
- 올리는 손은 코드 저장소의 `tools/prompt-pack.cjs stage · stage-casual` · `tools/api-draw.cjs stage` — 그림은 여기, 기록은 첫 저장소.
- 그림 한 벌 = 이 저장소 한 커밋 + 첫 저장소(기록) 한 커밋. 등록은 코드 저장소 워크플로가 한다.
