# alchemy

C++ 콘솔 과제(quiz4). `PotionRecipe`(물약 이름·핵심 재료)와 `AlchemyWorkshop`(레시피 목록)으로 레시피를 추가하고, 이름·재료로 검색해 본다.

## 실행

- Visual Studio 2022에서 `quiz4.sln`을 열고 `Ctrl+F5`.
- 또는 명령줄: `g++ -std=c++17 quiz4/quiz4.cpp -o alchemy && ./alchemy`

## 참고

- 출력 문자열 일부가 CP949(EUC-KR)로 저장돼 있다. UTF-8 터미널에서는 한글이 깨져 보인다.
- 이름 검색에 실패하면 `NONE` 레시피를 돌려준다.
