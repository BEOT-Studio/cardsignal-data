# cardsignal-data

CardSignal 서비스가 사용하는 카드 정보 공개 데이터셋.

## 포함 데이터

| 파일 | 항목 수 | 설명 |
|---|---|---|
| `pokemon/ko-names.json` | 257 | 포켓몬 종 영문→한글 이름 매핑 |
| `pokemon/ko-sets.json` | 20 | 포켓몬 카드 세트 영문→한글 매핑 |

## 사용 예시

```js
const names = await fetch(
  "https://raw.githubusercontent.com/BEOT-Studio/cardsignal-data/main/pokemon/ko-names.json"
).then(r => r.json());

console.log(names["Charizard"]); // "리자몽"
```

## Disclaimer

비공식 팬 데이터셋입니다. 정식 라이선스 없음. 공식 출처와 무관.

- 포켓몬 / Pokémon 이름은 Nintendo · Game Freak · The Pokémon Company의 상표
- 한글 번역명은 포켓몬코리아의 정식 번역에 기반
- 학술 / 연구 / 비상업 참고 목적으로 사용해 주세요
- 권리자 요청 시 즉시 삭제 / 비공개 처리됩니다

This dataset is community fan-made and has no official affiliation with Nintendo,
Game Freak, The Pokémon Company, or any other rights holder.
