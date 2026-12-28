# 컨트리뷰터 뱃지 디자인 스펙

오픈소스에 기여했을 때 리드미에 넣는 카드형 SVG 뱃지의 규칙이다. 카드의 틀은 그대로 두고 **로고, 색, 배경 모티프, 프로젝트 이름**만 바꾸면, 여러 프로젝트의 뱃지를 나란히 놓아도 한 세트로 보인다.

- `template.svg`: 값을 채워 쓰는 틀
- [`../assets/orca-contributor.svg`](../assets/orca-contributor.svg): 완성된 예시

## 고정하는 것

| 요소 | 값 |
| --- | --- |
| 높이 | 72 |
| 모서리 | 반지름 14 |
| 테두리 | 두께 1.5, 강조색 두 개의 가로 그라데이션 |
| 배경 | 왼쪽 위에서 오른쪽 아래로 가는 어두운 그라데이션 |
| 로고 영역 | x 18, y 14, 너비 62, 높이 40. 비율을 유지한 채 가운데에 놓는다 |
| 로고 색 | 흰색 `#fff` 단색 |
| 윗줄 | `OPEN SOURCE`, 10px, 굵기 600, 자간 1.6, 위치 (96, 27) |
| 아랫줄 | `{프로젝트} Contributor`, 18px, 굵기 700, 흰색, 위치 (96, 47) |
| 글꼴 | 시스템 글꼴. 외부 글꼴은 불러오지 않는다 |

## 프로젝트마다 바꾸는 것

### 너비

아랫줄의 글자 수(공백 포함)로 계산하고 10 단위로 올림한다.

```
W = 96 + 9.1 × 글자 수 + 38
```

`Orca Contributor`는 16자이므로 W는 280이다. 영문 기준의 어림값이니 렌더링해서 오른쪽 여백이 24 이상인지 확인한다. W가 360을 넘으면 윗줄을 `CONTRIBUTOR`로, 아랫줄을 프로젝트 이름만으로 바꾸고 다시 계산한다.

### 색

| 자리 | 고르는 법 | Orca |
| --- | --- | --- |
| `BG_START` | 검정에 가까운 남색. 되도록 그대로 쓴다 | `#0b1220` |
| `BG_END` | 브랜드 색을 아주 어둡게 한 색 | `#0c4a6e` |
| `ACCENT_1` | 브랜드 색을 밝게 한 색 | `#38bdf8` |
| `ACCENT_2` | `ACCENT_1`과 색상이 가까운 이웃 색 | `#2dd4bf` |
| `LABEL` | `ACCENT_1`보다 한 단계 밝은 색 | `#7dd3fc` |

흰색과 `LABEL`은 `BG_END` 위에서 명암비가 4.5:1 이상이어야 한다.

### 로고

1. 공식 저장소의 SVG 로고를 쓴다. 비슷하게 새로 그리지 않는다.
2. 프로젝트에 상표나 로고 사용 지침이 있으면 먼저 확인한다. 단색 변형을 금지하면 원래 색을 쓴다.
3. `<path>`만 남기고 색을 `#fff`로 바꾼다. 편집기 메타데이터는 지운다.
4. `LOGO_VIEWBOX`는 그림에 딱 맞게 잡는다. 여백이 크면 로고가 작아 보인다.

### 배경 모티프

프로젝트의 이름이나 하는 일에서 **하나만** 고른다. 글자를 방해하지 않도록 불투명도는 0.3 이하로 둔다.

| 모티프 | 어울리는 프로젝트 |
| --- | --- |
| 파도 | 바다와 관련된 이름, 스트리밍, 데이터 흐름 |
| 격자 | CAD, 설계, 그래픽, 레이아웃 |
| 별 | AI, 우주와 관련된 이름, 탐색 |

**파도**: 한 주기가 140이고, 한 주기만큼 움직여 이음매 없이 반복된다. 경로 길이는 `W + 140` 이상이어야 한다. `70 0`이 하나 늘 때마다 70씩 길어지며, 아래 경로는 420이라 W 280까지 쓸 수 있다.

```xml
<!-- MOTIF -->
<path class="w2" d="M0 58q35-10 70 0t70 0 70 0 70 0 70 0 70 0V80H0z" fill="ACCENT_1" opacity=".18"/>
<path class="w1" d="M0 63q35-8 70 0t70 0 70 0 70 0 70 0 70 0V80H0z" fill="ACCENT_2" opacity=".25"/>
```
```css
/* MOTIF_CSS */
.w1{animation:drift 7s linear infinite}
.w2{animation:drift 11s linear infinite reverse}
@keyframes drift{to{transform:translateX(-140px)}}
```

**격자**: 한 칸이 12이고, 한 칸만큼 대각선으로 움직인다.

```xml
<!-- MOTIF_DEFS -->
<pattern id="grid" width="12" height="12" patternUnits="userSpaceOnUse"><path d="M12 0H0V12" fill="none" stroke="ACCENT_1" stroke-width=".6"/></pattern>
<!-- MOTIF -->
<rect class="grid" x="-12" y="-12" width="W + 24" height="96" fill="url(#grid)" opacity=".25"/>
```
```css
/* MOTIF_CSS */
.grid{animation:pan 6s linear infinite}
@keyframes pan{to{transform:translate(12px,12px)}}
```

**별**: 반짝이는 시점을 서로 어긋나게 한다. 별은 글자를 피해 8~12개쯤 놓는다.

```xml
<!-- MOTIF -->
<g fill="LABEL"><circle class="s" cx="90" cy="12" r="1"/><circle class="s d" cx="180" cy="10" r="1.2"/><circle class="s" cx="230" cy="62" r="1"/></g>
```
```css
/* MOTIF_CSS */
.s{opacity:.3;animation:twinkle 3s ease-in-out infinite}
.d{animation-delay:-1.5s}
@keyframes twinkle{50%{opacity:.05}}
```

새 모티프를 만들 때도 단순한 도형 한두 종류만 쓰고, 한 번 도는 데 3초 이상 걸리게 한다.

## 기술 조건

GitHub 리드미에서는 SVG가 `<img>`로 표시되므로 다음을 지킨다.

- 외부 이미지, 외부 글꼴, 스크립트를 쓰지 않는다. 필요한 것은 모두 파일 안에 넣는다.
- 애니메이션은 SVG 안의 CSS로 만든다.
- `prefers-reduced-motion`에서는 애니메이션을 끈다. `template.svg`에 들어 있다.
- 애니메이션이 멈춰도 완성된 그림으로 보여야 한다.
- `<title>`과 `aria-label`에 `{프로젝트} Contributor`를 적는다.
- 파일 크기는 10KB 이하를 목표로 한다.

## 만드는 순서

1. `template.svg`를 `{프로젝트}-contributor.svg`로 복사한다.
2. `{{ }}` 자리를 모두 채운다. `W_MINUS_1_5`는 W에서 1.5를 뺀 값이다. 쓰지 않는 자리는 지운다.
3. `xmllint --noout 파일.svg`로 문법을 확인하고, `grep '{{' 파일.svg`로 남은 자리가 없는지 본다.
4. 브라우저로 열어 아래 목록을 확인한다.
5. 리드미가 있는 저장소의 `assets/`에 올리고 코드를 넣는다.

```html
<a href="https://github.com/{소유자}/{저장소}/pulls?q=is%3Apr+is%3Amerged+author%3A{내_아이디}">
  <img src="./assets/{프로젝트}-contributor.svg" width="{W}" alt="{프로젝트} Contributor" />
</a>
```

링크는 내가 머지한 PR 목록으로 건다. 뱃지는 PR이 실제로 머지된 뒤에 단다.

## 확인 목록

- [ ] 로고를 알아볼 수 있고 글자와 겹치지 않는다.
- [ ] 오른쪽 여백이 24 이상이다.
- [ ] 모티프가 글자를 가리지 않고, 반복될 때 튀지 않는다.
- [ ] GitHub 라이트 모드와 다크 모드에서 모두 잘 보인다.
- [ ] Orca 뱃지와 나란히 놓았을 때 한 세트로 보인다.
