# 윈도우의 동작 {#window-behavior}

## FF4A–FF4B — `WY`, `WX`: 윈도우 Y 위치, X 위치 더하기 7 {#ff4aff4b--wy-wx-window-y-position-x-position-plus-7}

이 두 레지스터는 [윈도우][the Window]의 왼쪽 위 픽셀이 놓일 화면상의 좌표를 지정합니다.

윈도우는 (활성화되어 있다면) `WX`가 \[0; 166\], `WY`가 \[0; 143\] 범위에 있을 때 보입니다.
`WX`=7, `WY`=0이면 윈도우가 화면 왼쪽 위에 놓여 배경을 완전히 덮습니다.

## 프레임 도중 윈도우의 동작 {#window-mid-frame-behavior}

윈도우는 기본적으로 방금 설명한 대로 동작하지만, 프레임 도중에 `WX`, `WY` 등에 쓰면 더 복잡한 동작을 보입니다.
윈도우의 여러 측면이 프레임 도중의 조작에 저마다 다르게 반응합니다. **한 줄 요약**은 다음과 같습니다.

- 글리치를 최소화하려면 `WX`, `WY`, `LCDC`에는 VBlank 중에만 쓰세요(가능하면 [VBlank 인터럽트 핸들러][VBlank interrupt handler]에서). 프레임 도중에 꼭 써야 한다면 HBlank 중에 쓰는 것이 좋습니다.
- 화면 일부에서 윈도우를 숨기려면(예: 상태 표시줄을 화면 아래가 아니라 *위*에 두는 경우), `LCDC`에 쓰는 대신 `WX`를 큰 값으로 설정해 숨기세요.

### 윈도우 렌더링 조건 {#window-rendering-criteria}

PPU는 프레임 내내 “**Y 조건**”을 추적합니다.

- VBlank마다 *Y 조건*이 해제됩니다(거짓이 됨).
- 각 스캔라인이 시작될 때 `WY`의 값이 [`LY`]와 같으면 *Y 조건*이 참이 됩니다(그리고 이후의 스캔라인에서도 참으로 유지됩니다).

:::tip 참고

GBC에서는 `LCDC`의 [윈도우 활성화 비트][Window enable bit]를 해제하면 *Y 조건*이 리셋됩니다. 현재 프레임에서 윈도우를 다시 표시하려면 `WY`를 `LY` 이상으로 설정해야 합니다.

:::

또한 PPU는 각 스캔라인이 시작될 때 0으로 초기화되는 카운터를 유지합니다.
이 카운터는 픽셀을 렌더링할 때마다 증가하지만, 첫 픽셀이 실제로 렌더링되기 전에도 7번 증가합니다(처음의 “미세 스크롤” 조정에서 버려지는 픽셀에 해당).

이 카운터가 `WX`와 같아졌을 때 *Y 조건*이 참이고 `LCDC`의 [윈도우 활성화 비트][Window enable bit]가 설정되어 있으면, 배경 렌더링이 리셋되고 윈도우 타일맵의 활성 행부터 새로 시작됩니다.
그다음 활성 윈도우 행의 좌표가 증가합니다.

- 이 과정은 한 스캔라인에서 두 번 이상 일어날 수 있으며, 그러면 윈도우의 “타일맵 Y 좌표”가 그 스캔라인에서 두 번 이상 증가합니다.
  (TODO 테스트 ROM에서 이를 보여 줍니다.)

  다만 그러려면 먼저 `LCDC`의 활성화 비트를 잠깐 해제해 윈도우를 “비활성화”해야 합니다.
- 이 과정이 일어나지 않으면 윈도우의 “타일맵 Y 좌표”는 증가하지 않습니다. 따라서 어떤 스캔라인에서 (어떤 방법으로든) 윈도우가 숨겨지면, 다음에 다시 표시될 때 렌더링되는 픽셀 행은 애초에 숨긴 적이 없는 것처럼 이어지며, 그 결과 세로로 줄무늬처럼 늘어난 모습이 됩니다.

  ![시각적 예시](https://github.com/mattcurrie/mealybug-tearoom-tests/raw/master/expected/DMG-blob/m2_win_en_toggle.png?raw=true)
- `WX`가 0이면 처음의 “미세 스크롤” 조정 전에 윈도우로 전환되므로, 윈도우가 왼쪽으로 <math><mi>SCX</mi> <mo>%</mo> <mn>8</mn></math>픽셀만큼 밀립니다.
- 흑백 기종에서 `WX` = 166(보통은 화면 오른쪽 가장자리에 윈도우 픽셀 하나만 보여야 함)이면 버그가 나타납니다. 윈도우가 화면 전체에 걸쳐 표시되지만 세로로 한 스캔라인만큼 어긋납니다.
- 흑백 기종에서 `LCDC`로 윈도우를 비활성화했더라도 다른 조건들이 충족되고, *또한* 윈도우가 정확히 BG 타일 경계에서 렌더링을 시작했을 상황이라면, 원래 렌더링이 시작되었을 위치에 ID가 0인 픽셀 하나(즉 [BG 팔레트][the BG palette]의 첫 번째 항목으로 그려지는 픽셀)가 삽입됩니다. 이 때문에 스캔라인의 나머지 부분이 밀립니다.[^star_trek]

[^star_trek]: 이 현상은 *Star Trek 25th anniversary* 게임에 영향을 주는 것이 발견되면서 알려졌습니다. 자세한 정보와 테스트 ROM은 [이 스레드](https://github.com/LIJI32/SameBoy/issues/278#issuecomment-1189712129)에 있습니다.

[the Window]: <Graphics.md#window>
[VBlank interrupt handler]: <Interrupt_Sources.md#int-40--vblank-interrupt>
[Window enable bit]: <LCDC.md#lcdc5--window-enable>
[`LY`]: <STAT.md#ff44--ly-lcd-y-coordinate-read-only>
[the BG palette]: <Palettes.md#ff47--bgp-non-cgb-mode-only-bg-palette-data>
