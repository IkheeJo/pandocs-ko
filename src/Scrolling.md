# 뷰포트 위치 (스크롤) {#viewport-position-scrolling}

이 레지스터들은 모드 3 중에도 접근할 수 있지만, 변경한 내용이 즉시 반영되지 않을 수 있습니다(아래 설명 참조).

## FF42–FF43 — `SCY`, `SCX`: 배경 뷰포트 Y 위치, X 위치 {#ff42ff43--scy-scx-background-viewport-y-position-x-position}

이 두 레지스터는 256×256픽셀 BG 맵 안에서 화면에 보이는 160×144픽셀 영역의 왼쪽 위 좌표를 지정합니다.
0–255 범위의 값을 사용할 수 있습니다.

PPU는 뷰포트의 오른쪽 아래 좌표를 다음 공식으로 계산합니다: `bottom := (SCY + 143) % 256`, `right := (SCX + 159) % 256`.
나머지 연산에서 알 수 있듯이, 값이 255보다 커지면 타일맵의 왼쪽 위 방향으로 “되감겨” 돌아갑니다.

<figure><figcaption>

홈브루 게임 *Mindy's Hike*의 예:

</figcaption>

![VRAM 뷰 다이어그램](imgs/scrolling_diagram.png)

</figure>

## 프레임 도중의 동작 {#mid-frame-behavior}

스크롤 레지스터는 [타일을 가져올](<pixel_fifo.md#get-tile>) 때마다 다시 읽힙니다. 단, `SCX`의 하위 3비트는 예외로, 스캔라인이 시작될 때 한 번만 읽힙니다(픽셀을 처음에 밀어내는 데 사용).

CGB-D 이전의 모든 모델은 Y 좌표를 비트플레인마다 한 번씩 읽습니다(그래서 아주 정밀한 타이밍으로 `SCY`에 쓰면 두 비트플레인을 “어긋나게” 할 수 있습니다). 반면 CGB-D 이후 모델은 어떤 경우에도 두 비트플레인에 같은 Y 좌표를 사용합니다.
