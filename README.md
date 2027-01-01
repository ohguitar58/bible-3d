# bible-3d

성경과 관련된 3D 모델과 웹 뷰어 모음입니다. 첫 번째는 진설병 상(출 25:23-30)입니다.

3D models and web viewers for Bible study. The first is the Table of Showbread (Ex 25:23-30).

## 3D 보기 / Interactive viewer

마우스나 손가락으로 돌리고 확대해서 볼 수 있습니다 / Orbit, zoom and pan in the browser:
https://ohguitar58.github.io/bible-3d/showbread/

뷰어 모델(`showbread-table.glb`)은 웹용으로 단순화했고, 휘장·모래 바닥·렌더 조명은 뺐습니다.
The viewer model is simplified for the web (no curtain, ground or render lighting).

## Files / 파일

| File | 설명 / Description |
|---|---|
| `showbread-table.blend` | 진설병 상 Blender 모델 / Table of Showbread model (Blender 5.3) |
| `showbread-orbit.mp4` | 12초 회전 미리보기 / 12 s orbit preview (1080p, 24 fps) |

## Dimensions / 치수

- 본문(출 25:23): 길이 2규빗, 너비 1규빗, 높이 1.5규빗 / Text: 2 × 1 × 1.5 cubits
- 모델: 상판 약 1.05 × 0.52 m, 상판 윗면 높이 약 0.77 m (1규빗 ≈ 0.5 m 근사)
- Model: top about 1.05 × 0.52 m, top surface about 0.77 m high (approximating 1 cubit ≈ 0.5 m)
- 떡 12개, 6개씩 두 줄 (레 24:5-6) / Twelve loaves in two stacks of six (Lev 24:5-6)

## 뷰어 QA 체크리스트 / Viewer QA checklist

모든 3D 웹 뷰어는 전달하기 전에 확인합니다. / Check every 3D web viewer before delivering it.

- [ ] **바닥에서 올려다보기 / Ground-level view**: 휴대폰에서 3D 화면을 손가락으로 위아래로 끌면 시점이 기울고, 땅 높이까지 내려가 건물을 올려다볼 수 있어야 합니다. 아데미 신전처럼 땅 밑에서도 볼 수 있게 한 뷰어는 그때 땅과 바닥이 투명해져야 합니다. / Dragging up and down on the 3D view tilts it, down to ground level looking up at the building. Where a viewer lets the camera go under the ground (Artemis), ground and floors turn clear there.
- [ ] **휴대폰 페이지 스크롤 / Page scrolling on a phone**: 3D 화면 아래의 글에서 손가락을 위아래로 밀면 페이지가 스크롤되어야 합니다. / Swiping on the text below the 3D view scrolls the page.
- [ ] **휴대폰 폭, 한국어와 영어 / Phone width, Korean and English**: 390 px에서 두 언어 모두 확인합니다. / Check both languages at 390 px.
  - 구현 / How: `model-viewer`는 `touch-action="none"`, 글은 3D 화면 밖에 두고, `html`/`body`에 `overflow:hidden`을 휴대폰에서 쓰지 않습니다. / Keep `touch-action="none"` on `model-viewer`, put the text outside it, and do not set `overflow:hidden` on `html`/`body` on phones.
