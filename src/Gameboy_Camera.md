# 게임보이 카메라 {#game-boy-camera}

:::tip 출처

이 절은 원래 Antonio Niño Díaz가 게임보이 카메라를 리버스 엔지니어링하면서 정리한 것입니다. 원본은 [여기](https://github.com/AntonioND/gbcam-rev-engineer)에 있습니다.

:::

## 카메라 카트리지 {#camera-cartridge}

게임보이 카메라 카트리지에는 IC가 4개 있습니다. 일반적인 ROM과 RAM IC, 큰 컨트롤러 IC(MBC와 비슷함), 그리고 센서(M64282FP “망막(retina)” 칩)입니다.

메인 기판에는 센서를 제외한 모든 IC가 있습니다.

| 부품 번호 | 품번/각인                    | 설명          |
| ---------- | ------------------------------------ | -------------------- |
| U1         | MAC-GBD Nintendo 9807 SA             | I/O, 메모리 제어. |
| U2         | GBD-PCAX-0 F M538011-E - 08 8145507  | 1MB ROM              |
| U3         | 52CV1000SF85LL SHARP JAPAN 9805 5 0A | 128KB RAM            |

GB 카트리지 핀에 연결된 것은 (ROM IC의 일부 주소 핀을 제외하면) U1뿐입니다. U2와 U3(ROM과 RAM)은 U1에 연결되어 있습니다. M64282FP “망막” 칩은 별도의 PCB에 있으며 U1에 연결되어 있습니다.
M64282FP가 촬영 과정의 설정을 대부분 처리합니다. U1은 게임보이 CPU의 명령을 M64282FP에 필요한 올바른 신호로 변환합니다. 자세한 타이밍은 아래에 설명되어 있습니다.
M64282FP의 데이터시트를 갖고 있으면 좋지만 설명이 매우 부실하므로, 이 문서에서는 (전압 한계나 신호 타이밍 같은 것을 제외하고) 모든 것을 설명하려고 합니다. 비슷한 센서(M64283FP와 M64285FP)의 데이터시트도 GB 카메라의 센서를 이해하는 데 큰 도움이 될 수 있습니다.

## 게임보이 카메라 MBC {#game-boy-camera-mbc}

게임보이 카메라 컨트롤러는 MBC3과 거의 똑같이 동작합니다.

### 0000-3FFF - ROM 뱅크 00 (읽기 전용) {#0000-3fff---rom-bank-00-read-only}

ROM의 처음 16 KB.

### 4000-7FFF - ROM 뱅크 01-3F (읽기 전용) {#4000-7fff---rom-bank-01-3f-read-only}

이 영역에는 어떤 ROM 뱅크든(0 포함) 들어갈 수 있습니다. 처음 매핑되는 뱅크는 01입니다.

<!-- #### A000-BFFF - RAM Bank 00-0F (Read/Write) -->

### A000-BFFF - CAM 레지스터 (읽기/쓰기) {#a000-bfff---cam-registers-readwrite}

현재 RAM 뱅크 번호에 따라 이 메모리 공간은 카트리지 RAM이나 CAM 레지스터에 접근하는 데 사용됩니다. RAM은 촬영 장치가 동작하지 않을 때만 읽을 수 있으며, 그렇지 않으면 $00을 반환합니다.

### 0000-1FFF - RAM 활성화 (쓰기 전용) {#0000-1fff---ram-enable-write-only}

$0A를 쓰면 RAM 쓰기가 활성화되고, $00을 쓰면 비활성화됩니다. RAM이나 레지스터 읽기는 항상 활성화되어 있습니다. 레지스터 쓰기도 항상 활성화되어 있습니다. 리셋 시에는 비활성화됩니다.

### 2000-3FFF - ROM 뱅크 번호 (쓰기 전용) {#2000-3fff---rom-bank-number-write-only}

$00-$3F 범위의 값을 쓰면 4000-7FFF 영역에 해당하는 ROM 뱅크가 선택됩니다.

### 4000-5FFF - RAM 뱅크 번호/CAM 레지스터 선택 (쓰기 전용) {#4000-5fff---ram-bank-numbercam-registers-select-write-only}

$00-$0F 범위의 값을 쓰면 해당하는 외부 RAM 뱅크가 메모리 A000-BFFF에 매핑됩니다. 비트 4가 ‘1’인 값을 쓰면 CAM 레지스터가 선택됩니다. 보통 뱅크 $10을 사용해 레지스터를 선택합니다. 모든 레지스터는 $80바이트마다 미러링됩니다. 리셋 시에는 RAM 뱅크 0이 선택됩니다.

:::tip 참고

대부분의 게임과 달리 GB 카메라의 RAM은 PHI 핀 = ‘1’일 때만 쓸 수 있습니다. 이 핀은 RAM 칩의 활성화 신호입니다. 대부분의 카트리지 리더/라이터는 PHI 핀을 다루지 못하므로 저장해 둔 백업을 복원할 수 없습니다. ROM 뱅크를 바꾸는 데에는 필요하지 않습니다.

:::

## I/O 레지스터 {#io-registers}

게임보이 카메라의 I/O 레지스터는 비트 4가 ‘1’인 모든 뱅크에 매핑됩니다. GB 카메라 ROM은 보통 뱅크 16($10)으로 전환해 레지스터를 사용합니다.

레지스터는 3개 그룹으로 나뉩니다.

- 첫 번째 그룹은 트리거 레지스터 A000입니다. 이 레지스터는 촬영 과정을 시작하고 현재 상태(동작 중/촬영 완료)를 반환합니다.
- 두 번째 그룹은 레지스터 A001-A005로, M64282FP 센서의 매개변수 대부분을 설정하는 데 사용합니다.
- 세 번째 그룹은 4×4 행렬을 이루는 레지스터 48개입니다. 행렬의 각 원소는 3바이트로 구성됩니다. 컨트롤러는 이 행렬을 대비와 디더링에 사용합니다.

레지스터 A000을 제외한 모든 레지스터는 쓰기 전용입니다. 나머지는 읽으면 $00을 반환합니다. 리셋 시 모든 레지스터의 초깃값은 $00입니다.

### 레지스터 A000 {#register-a000}

이 레지스터의 하위 3비트는 읽고 쓸 수 있습니다. 나머지 비트는 ‘0’을 반환합니다. 비트 0이 ‘1’인 값을 쓰면 촬영 과정이 시작됩니다. 비트 0이 ‘0’인 쓰기는 일반적인 쓰기이며 촬영을 시작하지 않습니다. 비트 1과 2의 값은 1차원 필터링 모드에서 사용되는 M64282FP의 레지스터 4, 5, 6에 쓰는 값에 영향을 줍니다(효과는 다음 장들에서 설명).
이 레지스터의 비트 0은 촬영 과정이 끝났는지 확인하는 데에도 사용됩니다. 하드웨어가 동작 중이면 ‘1’을, 촬영 과정이 끝났으면 ‘0’을 반환합니다.
촬영 과정이 진행 중이면 모든 RAM 뱅크는 읽을 때 $00을 반환하지만(쓰기는 무시됨), 전송이 언제 끝나는지 알 수 있도록 레지스터 A000은 여전히 읽을 수 있습니다.
비트 0에 ‘0’을 써서 촬영 과정을 멈출 수 있습니다. 다시 ‘1’을 쓰면 그 사이에 레지스터가 바뀌었더라도 이전 촬영 매개변수로 이전 촬영 과정을 계속합니다. 과정이 멈추면 RAM을 다시 읽을 수 있습니다.

### 레지스터 A001 {#register-a001}

이 레지스터는 M64282FP의 레지스터 1에 매핑됩니다. 출력 게인과 윤곽 처리 모드를 제어합니다.

### 레지스터 A002, A003 {#register-a002-a003}

이 레지스터들은 M64282FP의 레지스터 2와 3에 매핑됩니다. 노출 시간을 제어합니다. 레지스터 2가 MSB, 레지스터 3이 LSB입니다.

```
u16 exposure_steps = [A003] | ([A002]<<8);
```

### 레지스터 A004 {#register-a004}

이 레지스터는 M64282FP의 레지스터 7에 매핑됩니다. 출력 전압 기준과 윤곽 강조 비율을 설정하며, 이미지를 반전시킬 수 있습니다.

### 레지스터 A005 {#register-a005}

이 레지스터는 M64282FP의 레지스터 0에 매핑됩니다. 출력 기준 전압을 설정하고 영점 보정을 활성화합니다.

### 레지스터 A006-A035 {#register-a006-a035}

이 레지스터들은 원소당 3바이트인 4×4 행렬을 이룹니다. 디더링과 대비를 처리하며, 행 순서로 정렬되어 있습니다.

<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky"></th>
    <th class="tg-0pky" colspan="4">X</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky" rowspan="4">Y</td>
    <td class="tg-0pky">00</td>
    <td class="tg-0pky">10</td>
    <td class="tg-0lax">20</td>
    <td class="tg-0lax">30</td>
  </tr>
  <tr>
    <td class="tg-0pky">01</td>
    <td class="tg-0pky">11</td>
    <td class="tg-0lax">21</td>
    <td class="tg-0lax">31</td>
  </tr>
  <tr>
    <td class="tg-0pky">02</td>
    <td class="tg-0pky">12</td>
    <td class="tg-0lax">23</td>
    <td class="tg-0lax">33</td>
  </tr>
  <tr>
    <td class="tg-0lax">03</td>
    <td class="tg-0lax">13</td>
    <td class="tg-0lax">23</td>
    <td class="tg-0lax">33</td>
  </tr>
</tbody>
</table>

 <figure>
  <img src="imgs/gbcamera/fig1.png" alt="수평 윤곽 처리 모드.">
  <figcaption>수평 윤곽 처리 모드</figcaption>
</figure>

 <figure>
  <img src="imgs/gbcamera/fig2.png" alt="수직 윤곽 처리 모드.">
  <figcaption>수직 윤곽 처리 모드.</figcaption>
</figure>

 <figure>
  <img src="imgs/gbcamera/fig3.png" alt="2차원 윤곽 처리 모드.">
  <figcaption>2차원 윤곽 처리 모드.</figcaption>
</figure>

 <figure>
  <img src="imgs/gbcamera/fig4.png" alt="1차원 필터링 하드웨어.">
  <figcaption>1차원 필터링 하드웨어.</figcaption>
</figure>

 <figure>
  <img src="imgs/gbcamera/fig5.png" alt="양화 이미지.">
  <figcaption>양화 이미지.</figcaption>
</figure>

 <figure>
  <img src="imgs/gbcamera/fig6.png" alt="음화 이미지.">
  <figcaption>음화 이미지.</figcaption>
</figure>

 <figure>
  <img src="imgs/gbcamera/fig7.png" alt="윤곽 추출.">
  <figcaption>윤곽 추출.</figcaption>
</figure>

## 게임보이 카메라 타이밍 {#game-boy-camera-timings}

게임보이 카메라 카트리지의 A000 레지스터에 비트 0이 “1”인 값을 쓰면 촬영 과정이 시작됩니다.
게임보이 카메라 카트리지는 PHI 카트리지 신호(시스템 클럭)를 사용하는 몇 안 되는 카트리지 중 하나입니다.
이 신호는 1.048576 MHz 클럭입니다(CGB 2배속 모드에서는 2.097152 MHz).
M6438FP 칩에도 클럭 입력이 필요하며, 그 주파수는 PHI 신호의 절반입니다.
그 이유는 센서 칩이 신호를 어떤 때는 클럭의 상승 에지에서, 어떤 때는 하강 에지에서 처리하기 때문입니다.

:::tip 참고

CGB 2배속 모드에서는 PHI 신호가 두 배 빠르게 동작하므로, 노출 시간에 사용하는 값도 두 배로 해야 합니다.

:::

이미지를 촬영하고 처리하는 데 걸리는 시간은 노출 시간과 M64282FP 칩 레지스터 1의 N 비트 값에 따라 달라집니다.
게임보이 M-사이클(1 MiHz) 단위로는 다음과 같습니다.

```
N_bit    = ([A001] & BIT(7)) ? 0 : 512
exposure = ([A002]<<8) | [A003]
CYCLES   = 32446 + N_bit + 16 * exposure
```

이 값을 2로 나누면 센서 클럭이 됩니다.

### 촬영 과정의 타이밍 {#capture-process-timings}

다음 값들은 센서 클럭 단위입니다.
2를 곱하면 게임보이 M-사이클이 됩니다.

```
    - 리셋 펄스.
    - 센서 레지스터 설정.            (11 × 8 CLK)
    - 대기                                  (1 CLK)
    - 시작 펄스                             (1 CLK)
    - 노출 시간           (exposure_steps × 8 CLK)
    - 대기                                  (2 CLK)
    - 읽기 시작
    - 읽기 기간           (N=1 ? 16128 : 16384 CLK)
    - 읽기 끝
    - 대기                                  (3 CLK)
    - 센서를 멈추는 리셋 펄스

    (88 + 1 + 1 + 2 + 16128 + 3 = 16223)

    CLKs = 16223 + ( N_bit ? 0 : 256 ) + 8 * exposure
```

위의 값은 앞의 결과를 2로 나눈 것입니다.
읽기 과정에서는 센서에서 픽셀을 읽을 때마다 그 픽셀이 써집니다.
(예를 들어 GB를 꺼서) 읽기 과정이 멈추면, RAM에는 멈춘 시점까지의 현재 사진 내용이 들어 있습니다.
그 이후 부분에는 그 전에 촬영한 이미지의 데이터가 남아 있습니다.
센서가 전송하는 크기는 128×128픽셀이지만 위쪽과 아래쪽 행은 손상되어 있습니다.
게임보이 카메라 컨트롤러는 센서 이미지의 가운데 행들을 사용합니다.
즉 처음 8행과 마지막 8행을 무시합니다.

읽기 기간의 클럭 신호는 노출 시간에 사용한 것과 같아야 합니다. 그런데 읽기 기간의 클럭이 너무 느리면 센서가 각 픽셀의 전하 값을 계속 증가시키므로, 노출 시간을 더 길게 해서 찍은 것처럼 보입니다.
하지만 밝기가 항상 증가하는 것 같지는 않습니다.
어떤 한계가 있는 것으로 보입니다.

## 게임보이 카메라 센서 (M64282FP) {#the-game-boy-camera-sensor-m64282fp}

M64282FP는 촬영한 이미지를 어느 정도 처리합니다.
먼저 윤곽 제어를, 다음으로 게인 제어를, 마지막으로 레벨 제어를 수행합니다.
그 결과로 나오는 아날로그 값이 V<sub>out</sub> 핀에서 읽을 수 있는 값입니다.
이 센서는 적외선도 감지하므로, 더 좋은 센서로 촬영한 것과 비교하면 이미지가 조금 이상할 수 있습니다.

## M64282FP의 레지스터 {#the-m64282fp-registers}

### 레지스터 1 {#register-1}

게임보이 카메라의 레지스터 A001에 해당합니다.

촬영할 때 빛의 양에 따라 값이 바뀝니다.

| 기호 | 비트 | 동작                                         |
| ------ | ---- | ------------------------------------------------- |
| N      | 7    | 수직 윤곽 강조 모드를 단독으로 설정.   |
| VH     | 5-6  | 수직/수평 윤곽 강조 모드 선택. |
| G      | 0-4  | 아날로그 출력 게인.                               |

| G3  | G2  | G1  | G0  | 게인 |
| --- | --- | --- | --- | ---- |
| 0   | 0   | 0   | 1   | 14.0 |
| 0   | 0   | 0   | 1   | 15.5 |
| 0   | 0   | 1   | 0   | 17.0 |
| 0   | 0   | 1   | 1   | 18.5 |
| 0   | 1   | 0   | 0   | 20.0 |
| 0   | 1   | 0   | 1   | 21.5 |
| 0   | 1   | 1   | 0   | 23.0 |
| 0   | 1   | 1   | 1   | 24.5 |
| 1   | 0   | 0   | 0   | 26.0 |
| 1   | 0   | 0   | 1   | 29.0 |
| 1   | 0   | 1   | 0   | 32.0 |
| 1   | 0   | 1   | 1   | 35.0 |
| 1   | 1   | 0   | 0   | 38.0 |
| 1   | 1   | 0   | 1   | 41.0 |
| 1   | 1   | 1   | 0   | 45.5 |
| 1   | 1   | 1   | 1   | 51.5 |

G4 = “1”이면 총 게인은 위 표의 값에 6 dB를 더한 것입니다.
게임보이 카메라는 14 dB, 20 dB, 26 dB, 32 dB에 각각 $00, $04, $08, $0A를 사용하며, 이는 게인 5.01, 10.00, 19.95, 39.81에 해당합니다.
게임보이 카메라는 단계마다 게인을 두 배로 늘리는 방식을 선호하는 것으로 보입니다.

## 레지스터 2와 3 {#registers-2-and-3}

레지스터 2와 3에는 노출 시간(16비트 부호 없는 값)이 들어 있습니다.
M64282FP 데이터시트에 따르면 각 단계는 16 µs입니다.
GB에서는 단계마다 PHI 클럭 16개가 필요합니다.
다만 N = “1”이면 `exposure_steps`는 $0030 이상이어야 합니다.

```
    u16 exposure_steps ((Reg2)<<8) | [Reg3]
    단계 시간 = 1 / 1048576 Hz * 16 = 0,954 µs * 16 = 15,259 µs
```

데이터시트에서 말하는 16 µs보다 조금 짧지만 충분히 가깝습니다.

다음은 다양한 조명 조건에서 괜찮은 사진을 얻기 위한 값의 예입니다.

| 값 | 조건                                         |
| ----- | -------------------------------------------------- |
| $0030 | 직사광선을 받는 물체.                     |
| $0300 | 직사광선을 받지 않는 물체.                 |
| $0800 | 낮에 빛이 잘 드는 방.               |
| $2C00 | 밤에 불을 끈 방.                       |
| $5000 | 밤에 독서등만 켠 방. |
| $F000 | 밤에 뒤쪽에 TV만 켜 둔 방. |

## 에뮬레이터용 예제 코드 {#sample-code-for-emulators}

다음 코드는 그레이스케일 이미지를 게임보이 카메라 형식으로 변환하는 데 사용합니다. `GB_CameraTakePicture()`는 A000 레지스터의 비트 0이 ‘1’로 설정될 때 호출해야 합니다. 에뮬레이터는 비트 0이 0이 될 때까지 CAM_CLOCKS_LEFT만큼 기다려야 합니다. 웹캠이 자동으로 처리하므로 게임보이 카메라를 에뮬레이션하는 데 게인과 레벨 제어는 필요하지 않습니다. 오히려 그것까지 에뮬레이션하려고 하면 이미지가 망가질 가능성이 높습니다. 이 코드는 [GiiBiiAdvance](https://github.com/AntonioND/giibiiadvance)에서 가져온 것이라 그다지 깔끔하지 않지만, 실제로 쓰이는 모든 윤곽 처리 설정을 다루는 것으로 보입니다.

실제 게임보이 카메라 센서는 적외선의 영향을 받으므로 어차피 완벽하게 에뮬레이션할 수는 없습니다. RGB 이미지를 그레이스케일로 변환하는 좋은 방법은 다음과 같습니다.

```c

//--------------------------------------------------------------------

// 실제 센서 이미지는 대략 128x126이다.
#define GBCAM_SENSOR_EXTRA_LINES (8)
#define GBCAM_SENSOR_W (128)
#define GBCAM_SENSOR_H (112+GBCAM_SENSOR_EXTRA_LINES)

#define GBCAM_W (128)
#define GBCAM_H (112)

#define BIT(n) (1<<(n))

// 웹캠 이미지
static int gb_camera_webcam_output[GBCAM_SENSOR_W][GBCAM_SENSOR_H];
// 센서 칩이 처리한 이미지
static int gb_cam_retina_output_buf[GBCAM_SENSOR_W][GBCAM_SENSOR_H];

//--------------------------------------------------------------------

static inline int clamp(int min, int value, int max)
{
    if(value < min) return min;
    if(value > max) return max;
    return value;
}

static inline int min(int a, int b) { return (a < b) ? a : b; }

static inline int max(int a, int b) { return (a > b) ? a : b; }

//--------------------------------------------------------------------

static inline u32 gb_cam_matrix_process(u32 value, u32 x, u32 y)
{
    x = x & 3;
    y = y & 3;

    int base = 6 + (y*4 + x) * 3;

    u32 r0 = CAM_REG[base+0];
    u32 r1 = CAM_REG[base+1];
    u32 r2 = CAM_REG[base+2];

    if(value < r0) return 0x00;
    else if(value < r1) return 0x40;
    else if(value < r2) return 0x80;
    return 0xC0;
}

static void GB_CameraTakePicture(void)
{
    int i, j;

    //------------------------------------------------

    // 웹캠 이미지 가져오기
    // ----------------

    GB_CameraWebcamCapture();

    //------------------------------------------------

    // 설정 가져오기
    // -----------------

    // 레지스터 0
    u32 P_bits = 0;
    u32 M_bits = 0;

    switch( (CAM_REG[0]>>1)&3 )
    {
        case 0: P_bits = 0x00; M_bits = 0x01; break;
        case 1: P_bits = 0x01; M_bits = 0x00; break;
        case 2: case 3: P_bits = 0x01; M_bits = 0x02; break;
        default: break;
    }

    // 레지스터 1
    u32 N_bit = (CAM_REG[1] & BIT(7)) >> 7;
    u32 VH_bits = (CAM_REG[1] & (BIT(6)|BIT(5))) >> 5;

    // 레지스터 2와 3
    u32 EXPOSURE_bits = CAM_REG[3] | (CAM_REG[2]<<8);

    // 레지스터 4
    const float edge_ratio_lut[8] = { 0.50, 0.75, 1.00, 1.25, 2.00, 3.00, 4.00, 5.00 };

    float EDGE_alpha = edge_ratio_lut[(CAM_REG[4] & 0x70)>>4];

    u32 E3_bit = (CAM_REG[4] & BIT(7)) >> 7;
    u32 I_bit = (CAM_REG[4] & BIT(3)) >> 3;

    //------------------------------------------------

    // 타이밍 계산
    // -----------------

    CAM_CLOCKS_LEFT = 4 * ( 32446 + ( N_bit ? 0 : 512 ) + 16 * EXPOSURE_bits );

    //------------------------------------------------

    // 센서 처리
    // ---------------

    // 색 보정과 노출 시간을 적용하면서 웹캠 버퍼를 센서 버퍼로 복사
    for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
    {
        int value = gb_camera_webcam_output[i][j];
        value = ( (value * EXPOSURE_bits ) / 0x0300 ); // 0x0300은 다른 값일 수도 있음
        value = 128 + (((value-128) * 1)/8); // "3.1"/5.0 V에 "맞춤"
        gb_cam_retina_output_buf[i][j] = gb_clamp_int(0,value,255);
    }

    if(I_bit) // 이미지 반전
    {
        for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
        {
            gb_cam_retina_output_buf[i][j] = 255-gb_cam_retina_output_buf[i][j];
        }
    }

    // 부호 있는 값으로 변환
    for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
    {
        gb_cam_retina_output_buf[i][j] = gb_cam_retina_output_buf[i][j]-128;
    }

    int temp_buf[GBCAM_SENSOR_W][GBCAM_SENSOR_H];

    u32 filtering_mode = (N_bit<<3) | (VH_bits<<1) | E3_bit;
    switch(filtering_mode)
    {
        case 0x0: // 1차원 필터링
        {
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                temp_buf[i][j] = gb_cam_retina_output_buf[i][j];
            }
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                int ms = temp_buf[i][gb_min_int(j+1,GBCAM_SENSOR_H-1)];
                int px = temp_buf[i][j];

                int value = 0;
                if(P_bits&BIT(0)) value += px;
                if(P_bits&BIT(1)) value += ms;
                if(M_bits&BIT(0)) value -= px;
                if(M_bits&BIT(1)) value -= ms;
                gb_cam_retina_output_buf[i][j] = gb_clamp_int(-128,value,127);
            }
            break;
        }
        case 0x2: // 1차원 필터링 + 수평 강조 : P + {2P-(MW+ME)} * alpha
        {
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                int mw = gb_cam_retina_output_buf[gb_max_int(0,i-1)][j];
                int me = gb_cam_retina_output_buf[gb_min_int(i+1,GBCAM_SENSOR_W-1)][j];
                int px = gb_cam_retina_output_buf[i][j];

                temp_buf[i][j] = gb_clamp_int(0,px+((2*px-mw-me)*EDGE_alpha),255);
            }
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                int ms = temp_buf[i][gb_min_int(j+1,GBCAM_SENSOR_H-1)];
                int px = temp_buf[i][j];

                int value = 0;
                if(P_bits&BIT(0)) value += px;
                if(P_bits&BIT(1)) value += ms;
                if(M_bits&BIT(0)) value -= px;
                if(M_bits&BIT(1)) value -= ms;
                gb_cam_retina_output_buf[i][j] = gb_clamp_int(-128,value,127);
            }
            break;
        }
        case 0xE: // 2차원 강조 : P + {4P-(MN+MS+ME+MW)} * alpha
        {
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                int ms = gb_cam_retina_output_buf[i][gb_min_int(j+1,GBCAM_SENSOR_H-1)];
                int mn = gb_cam_retina_output_buf[i][gb_max_int(0,j-1)];
                int mw = gb_cam_retina_output_buf[gb_max_int(0,i-1)][j];
                int me = gb_cam_retina_output_buf[gb_min_int(i+1,GBCAM_SENSOR_W-1)][j];
                int px  = gb_cam_retina_output_buf[i][j];

                temp_buf[i][j] = gb_clamp_int(-128,px+((4*px-mw-me-mn-ms)*EDGE_alpha),127);
            }
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                gb_cam_retina_output_buf[i][j] = temp_buf[i][j];
            }
            break;
        }
        case 0x1:
        {
            // 내 GB 카메라 카트리지에서는 항상 같은 색이다. 센서의 데이터시트에는
            // 이 설정이 문서화되어 있지 않다. 버그일까?
            for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
            {
                gb_cam_retina_output_buf[i][j] = 0;
            }
            break;
        }
        default:
        {
            // 필터링 무시
            printf("Unsupported GB Cam mode: 0x%X\n"
                   "%02X %02X %02X %02X %02X %02X",
                   filtering_mode,
                   CAM_REG[0],CAM_REG[1],CAM_REG[2],
                   CAM_REG[3],CAM_REG[4],CAM_REG[5]);
            break;
        }
    }

  // 부호 없는 값으로 변환
    for(i = 0; i < GBCAM_SENSOR_W; i++) for(j = 0; j < GBCAM_SENSOR_H; j++)
    {
        gb_cam_retina_output_buf[i][j] = gb_cam_retina_output_buf[i][j]+128;
    }

    //------------------------------------------------

    // 컨트롤러 처리
    // -------------------

    int fourcolorsbuffer[GBCAM_W][GBCAM_H]; // 컨트롤러 행렬 처리 후의 버퍼

    // 컨트롤러 행렬을 사용해 게임보이 색상으로 변환
    for(i = 0; i < GBCAM_W; i++) for(j = 0; j < GBCAM_H; j++)
        fourcolorsbuffer[i][j] =
            gb_cam_matrix_process(
                gb_cam_retina_output_buf[i][j+(GBCAM_SENSOR_EXTRA_LINES/2)],i,j);

    // 타일로 변환
    u8 finalbuffer[14][16][16]; // 최종 버퍼
    memset(finalbuffer,0,sizeof(finalbuffer));
    for(i = 0; i < GBCAM_W; i++) for(j = 0; j < GBCAM_H; j++)
    {
        u8 outcolor = 3 - (fourcolorsbuffer[i][j] >> 6);

        u8 * tile_base = finalbuffer[j>>3][i>>3];
        tile_base = &tile_base[(j&7)*2];

        if(outcolor & 1) tile_base[0] |= 1<<(7-(7&i));
        if(outcolor & 2) tile_base[1] |= 1<<(7-(7&i));
    }

    // 카트리지 RAM으로 복사...
    memcpy(&(SRAM[0][0x0100]),finalbuffer,sizeof(finalbuffer));
}

//--------------------------------------------------------------------
```
