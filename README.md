# 삼국지 · 도원결의 (정적 웹 빌드)

브라우저와 휴대폰에서 바로 하는 삼국지 실시간 오픈월드 게임입니다.

## 구성
- `index.html`: 게임 전체(엔진, UI, 기본 스프라이트와 초상화 내장)
- `art/hq/*.webp`: 고화질 아틀라스 7개(캐릭터, 장수, 지형, 텍스처, NPC, 초상화). 모두 **상대 경로**로 불러옵니다.
- `.nojekyll`: GitHub Pages가 파일을 그대로 올리게 합니다.

서버 코드, 외부 CDN, 빌드 도구가 필요 없습니다. 아무 정적 호스팅에 폴더째 올리면 되고,
`https://<user>.github.io/samguk-game/` 같은 하위 경로에서도 동작합니다.
세이브는 브라우저 localStorage에 저장됩니다(사이트 주소마다 따로).

## 로컬 실행
```
cd site && python3 -m http.server 8000
# http://localhost:8000/ 접속
```
(`file://`로 바로 열면 브라우저 보안 정책 때문에 고화질 아틀라스가 안 뜰 수 있으니 서버로 여세요.)

## 다시 만들기 (개발용)
```
sh patches/build_engine.sh && python3 build.py && python3 make_site.py
```
