# 사양 {#specifications}

<style>
td {
    text-align: center;
}
td:first-child {
    text-align: left;
}
td > p {
	  margin: 0;
}
</style>

<table><thead>
<tr>
    <th></th><th>게임보이 (DMG)</th><th>게임보이 포켓 (MGB)</th><th>슈퍼 게임보이 (SGB)</th><th>게임보이 컬러 (CGB)</th>
</tr>
</thead><tbody>
<tr>
	<td>CPU</td><td colspan="4">8080과 비슷한 8비트 샤프 CPU (SM83 코어로 추정)</td>
</tr>
<tr>
	<td>마스터 클럭</td><td colspan="2">

4.194304&nbsp;MHz[^dmg_clk]

</td><td>

리비전에 따라 다름[^sgb_clk]

</td><td>최대 8.388608&nbsp;MHz</td>
</tr>
<tr>
  <td>시스템 클럭</td><td colspan="4">마스터 클럭 주파수의 1/4</td>
</tr>
<tr>
  <td>작업 RAM (Work RAM)</td><td colspan="3">8&nbsp;KiB</td><td>

32&nbsp;KiB[^compat] (4&nbsp;+&nbsp;7&nbsp;×&nbsp;4&nbsp;KiB)

</td>
</tr>
<tr>
  <td>비디오 RAM</td><td colspan="3">8&nbsp;KiB</td><td>

16&nbsp;KiB[^compat] (2&nbsp;×&nbsp;8&nbsp;KiB)

</td>
</tr>
<tr>
  <td>화면</td><td>LCD 4.7&nbsp;×&nbsp;4.3&nbsp;cm</td><td>LCD 4.8&nbsp;×&nbsp;4.4&nbsp;cm</td><td>CRT TV</td><td>TFT 4.4&nbsp;×&nbsp;4&nbsp;cm</td>
</tr>
<tr>
  <td>해상도</td><td colspan="2">160&nbsp;×&nbsp;144</td><td>안쪽 160&nbsp;×&nbsp;144, 테두리 256&nbsp;×&nbsp;224</td><td>160&nbsp;×&nbsp;144</td>
</tr>
<tr>
  <td>OBJ (“스프라이트”)</td><td colspan="4">8&nbsp;×&nbsp;8 또는 8&nbsp;×&nbsp;16, 화면당 최대 40개, 라인당 최대 10개</td>
</tr>
<tr>
  <td>팔레트</td><td colspan="2">BG: 1&nbsp;×&nbsp;4, OBJ: 2&nbsp;×&nbsp;3</td><td>BG/OBJ: 1&nbsp;+&nbsp;4&nbsp;×&nbsp;3, 테두리: 4&nbsp;×&nbsp;15</td><td>

BG: 8&nbsp;×&nbsp;4, OBJ: 8&nbsp;×&nbsp;3[^compat]

</td>
</tr>
<tr>
  <td>색상</td><td>녹색 4단계</td><td>회색 4단계</td><td colspan="2">32768색 (15비트 RGB)</td>
</tr>
<tr>
  <td>수평 동기</td><td colspan="2">9.198&nbsp;KHz</td><td>

복잡함[^sgb_vid]

</td><td>9.198&nbsp;KHz</td>
</tr>
<tr>
  <td>수직 동기</td><td colspan="2">59.73&nbsp;Hz</td><td>

복잡함[^sgb_vid]

</td><td>59.73&nbsp;Hz</td>
</tr>
<tr>
  <td>사운드</td><td colspan="2">4채널, 스테레오 출력</td><td>GB 4채널 + SNES 오디오</td><td>4채널, 스테레오 출력</td>
</tr>
<tr>
  <td>전원</td><td>DC 6V, 0.7&nbsp;W</td><td>DC 3V, 0.7&nbsp;W</td><td>SNES에서 공급</td><td>DC 3V, 0.6&nbsp;W</td>
</tr>
</tbody></table>

[^dmg_clk]: 실제 DMG 기기는 약 50-70 PPM 정도 느리게 동작하는 경향이 있습니다.
            다른 모델의 정확도는 알려져 있지 않습니다.
            자세한 내용은 [이 페이지](https://github.com/jkotlinski/gbchrono)를 참조하세요.

[^sgb_clk]: SGB1 카트리지는 GB CPU 클럭을 SNES의 클럭에서 만들어 내므로 [클럭 속도가 조금 더 빠르며](<SGB_Functions.md#sgb-clock-speed>), NTSC와 PAL 시스템 사이에 약간의 차이가 있습니다.
            반면 SGB2는 카트리지 내부의 클럭을 사용하므로 휴대용 본체와 속도가 같습니다.

[^compat]: 호환 모드에서는 DMG와 같은 값이 사용됩니다.

[^sgb_vid]: SGB는 두 대의 게임기를 구동합니다. 하나는 SGB 카트리지 안의 게임보이이고, 다른 하나는 SNES 본체입니다.
            GB의 LCD 출력을 SNES가 캡처해서 표시하는데, 두 기기의 프레임 레이트가 정확히 맞지 않아 프레임이 중복되거나 누락됩니다.
            GB 쪽의 수직 동기는 CPU 클럭[^sgb_clk]에 따라 달라지며, 그 비율은 휴대용 본체와 같습니다.
