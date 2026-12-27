# 검증 실험 물품 구매목록

[`06-equipment-list.md`](06-equipment-list.md)의 필요 물품을 기준으로 제품과 가격을 정한 목록이다. 총액을 50만 원 안에 맞추려고 셀을 E208에서 E105로 바꾸고, 물을 데우는 장치 대신 스티로폼 상자와 물병으로 온도를 맞춘다. 가격은 2026년 12월 21일부터 27일까지 조사한 값이며 국내 제품은 부가세를 포함한다. 달러 가격은 12월 18일 환율 1,338.6원으로 바꿨다. 수량과 단가를 고칠 수 있는 파일은 [`pem-cell-purchase-list.xlsx`](pem-cell-purchase-list.xlsx)이다.

## 금액

| 항목 | 금액 (원) |
|---|---|
| 물품 합계 | 378,965 |
| 셀의 관세와 수입 부가세 | 0 |
| 국내 배송비, 추정 | 3,850 |
| 합계, 해외 배송비 별도 | 382,815 |

셀 값 154달러가 미국발 면세 한도 200달러 아래이므로 관세와 부가세는 0원으로 본다. 해외 배송비는 견적을 받기 전이며, 117,185원까지는 50만 원 안에 들어온다. 셀은 배송과 통관 기간을 미리 알 수 없으므로 가장 먼저 주문한다.

## 구매할 물품

번호는 [`06-equipment-list.md`](06-equipment-list.md)의 번호이다.

| 번호 | 품목 | 사양 | 수량 | 단가 (원) | 금액 (원) | 구매처 |
|---|---|---|---|---|---|---|
| 1 | 소형 PEM 전해 셀 | H-TEC E105, 네 셀 직렬, 셀마다 전극 2.9 cm², 8 V에서 최대 1.8 A, 45도 미만의 물 사용, 수소와 산소 출구 분리 | 1 개 | 206,144 | 206,144 | [Fuel Cell Store, 154달러](https://www.fuelcellstore.com/fuel-cell-education-products/educational-single-cells/electrolysis-single-cell/quattro-electrolyzer-htec-e105) |
| 2 | 프로그래머블 직류 전원 모듈 | M5Stack M137, 0.5~30 V, 0~5 A, 정전류 | 1 개 | 47,960 | 47,960 | [디바이스마트 M137](https://www.devicemart.co.kr/goods/view?no=15775694) |
| 2 | 전원 모듈용 어댑터 | 12 V, 3 A, 5.5/2.1 mm | 1 개 | 8,030 | 8,030 | [디바이스마트 HT-AD147](https://www.devicemart.co.kr/goods/view?no=15630183) |
| 2, 5 | 제어와 기록 보드 | ESP32 DevKitC V4, 전원 모듈 제어와 전압, 전류, 온도 기록을 한 보드로 함 | 1 개 | 8,690 | 8,690 | [디바이스마트 CMODULE-43](https://www.devicemart.co.kr/goods/view?no=15314103) |
| 5 | 점퍼 케이블 | 암수 40핀, 20 cm, 보드와 전원 모듈과 센서 연결 | 1 묶음 | 935 | 935 | [디바이스마트 KEYES CH254 20 cm](https://www.devicemart.co.kr/goods/view?no=1321195) |
| 3 | 차단용 MOSFET | 로직 레벨, 셀 음극과 전원 음극 사이 | 1 개 | 1,430 | 1,430 | [디바이스마트 IRLZ44NPBF](https://www.devicemart.co.kr/goods/view?no=15947109) |
| 4 | 션트저항 | 0.1 Ω, 10 W, 4단자, 실제 저항은 교정으로 정함 | 1 개 | 19,580 | 19,580 | [디바이스마트 RMF-R100-0.5-P](https://www.devicemart.co.kr/goods/view?no=20614) |
| 5 | 전압 입력 모듈 | ADS1115, 16비트, 저항으로 나눈 셀 전압과 션트 전압의 차동 2채널 | 1 개 | 4,730 | 4,730 | [디바이스마트 VLT-AD004](https://www.devicemart.co.kr/goods/view?no=15960637) |
| 5 | 전압을 나누는 저항 | 10 kΩ, 1/4 W, 1 %, 세 개를 이어 8 V인 셀 전압을 3분의 1로 줄여 잼 | 10 개 | 44 | 440 | [디바이스마트 103F](https://www.devicemart.co.kr/goods/view?no=2034) |
| 9 | 방수 온도센서, 셀용 | DS18B20, 풀업 저항 내장, 셀 표면이나 급수 온도 | 1 개 | 5,280 | 5,280 | [디바이스마트 EM Tech DS18B20](https://www.devicemart.co.kr/goods/view?no=15584272) |
| 9 | 방수 온도센서, 급수와 물통용 | DS18B20, 셀에 들어가는 물과 수소를 모으는 물통의 수온, 같은 신호선에 이어 씀 | 2 개 | 1,430 | 2,860 | [디바이스마트 VLT-THS008](https://www.devicemart.co.kr/goods/view?no=15960022) |
| 7 | 송풍 팬 | 5 V, 40 mm, 온도 조절 상자 안의 공기를 섞음 | 1 개 | 5,940 | 5,940 | [디바이스마트 CNT-OFM137](https://www.devicemart.co.kr/goods/view?no=15836514) |
| 10 | 기압계 | BMP280 모듈 | 1 개 | 2,860 | 2,860 | [디바이스마트 VLT-THM028](https://www.devicemart.co.kr/goods/view?no=15960539) |
| 20 | 수소관 | 우레탄 호스, 내경 4 mm, 외경 6 mm, 셀 수소 출구에서 눈금 실린더까지 | 3 m | 770 | 2,310 | [디바이스마트 JISAN 6x4 투명](https://www.devicemart.co.kr/goods/view?no=11869967) |
| 7 | 급수용 실리콘 튜브 | 내경 4 mm, 외경 6 mm, 물병에서 셀까지 | 2 m | 1,430 | 2,860 | [디바이스마트 SZH-GNP158](https://www.devicemart.co.kr/goods/view?no=1329772) |
| 11 | 탈이온수 | 저항률 1 MΩ cm 이상 | 1 통, 20 L | 24,750 | 24,750 | [캐시바이 대정화금 Water CP 20L](https://cacheby.com/@cacheby/products/921155ec-e732-40cc-ae05-ee0068b70ce5) |
| 18 | 소형 전도도 측정기 | Coms HD416, 펜형 TDS와 EC 측정, 세션 전 탈이온수 오염 점검용 | 1 개 | 14,080 | 14,080 | [디바이스마트 Coms HD416](https://www.devicemart.co.kr/goods/view?no=1385797) |
| 19 | 4선식 배선 | 바나나 악어 케이블 4쌍 | 1 세트 | 7,040 | 7,040 | [디바이스마트 Voltly](https://www.devicemart.co.kr/goods/view?no=15960156) |
| 19 | 2 mm 바나나 변환 어댑터 | 셀 단자용, 6 A, 빨강과 검정 하나씩, 셀 단자 크기를 판매처에 확인한 뒤 주문 | 1 세트 | 10,626 | 10,626 | [디바이스마트 해외 부품 검색 973600101, 검정은 973600100](https://www.devicemart.co.kr/goods/search?search_text=973600101) |
| 25 | 수소 누출 감지기 | MQ-8 센서 모듈 | 1 개 | 2,420 | 2,420 | [디바이스마트 Voltly VLT-GS007](https://www.devicemart.co.kr/goods/view?no=15960441) |

## 사지 않는 것

| 번호 | 품목 | 준비 방법 |
|---|---|---|
| 6, 12, 13, 16 | 오실로스코프, 자, 멀티미터, 정밀 저울 | 팀이 가진 것을 쓴다. |
| 14, 15 | 기준 전압원, 기준 저항과 전류계 | 팀 멀티미터로 전압 기록과 션트를 교정한다. |
| 7 | 온도 조절 상자 | 스티로폼 상자와 2 L 물병 네 개를 쓴다. |
| 8 | 물통, 급수용 병, 수소를 많이 모을 병 | 집에 있는 깊은 통과 깨끗한 병, 1 L 이상인 페트병을 쓴다. |
| 8, 24 | 눈금 실린더와 보호안경 | 학교 실험실의 것을 쓴다. 100 mL 눈금 실린더와 인원수만큼의 보호안경이 있는지 먼저 확인한다. |
| 8 | 스탠드와 클램프 | 학교 실험실의 것을 쓴다. 쓸 수 있는지 먼저 확인한다. |
| 17 | 얼음물 | 냉동실 얼음으로 만든다. |
| 21 | 방수 처리 재료 | 셀을 물에 담그지 않으므로 쓰지 않는다. |
| 22 | 실험 대장과 라벨 | [`05-logbook-and-device-care.md`](05-logbook-and-device-care.md)의 표와 집에 있는 라벨을 쓴다. |
| 23 | 환기되는 실험 공간 | 학교 실험실을 쓴다. |
| 선택 | 포텐시오스탯 | 사지 않는다. 옴 저항은 E5로 구한다. |

## 셀을 E105로 정한 까닭

| 셀 | 구성 | 설명서의 온도 | 셀 값 (원) | 이 목록에 넣은 합계 (원) |
|---|---|---|---|---|
| [E103](https://www.fuelcellstore.com/fuel-cell-education-products/educational-single-cells/electrolysis-single-cell/electrolyzer-cell-5-e103) | 한 셀, 2.9 cm² | 실온 | 117,797 | 294,028 |
| [E105](https://www.fuelcellstore.com/fuel-cell-education-products/educational-single-cells/electrolysis-single-cell/quattro-electrolyzer-htec-e105) | 네 셀 직렬, 셀마다 2.9 cm² | 45도 미만의 물 | 206,144 | 382,815 |
| [E208](https://www.fuelcellstore.com/fuel-cell-education-products/educational-single-cells/electrolysis-single-cell/1-cell-rebuildable-pem-electrolyzer-kit-htec-e208) | 한 셀, 16 cm² | 60도 이하의 물 | 관세 포함 349,856 | 526,087 |

합계는 모두 해외 배송비를 뺀 값이다. E103은 실온에서만 쓰도록 정해져 있어 온도에 따른 전압을 넓게 볼 수 없고, E208은 50만 원을 넘는다. E105는 45도 미만의 물을 쓸 수 있어 15, 25, 35, 42도에서 잴 수 있으며, 35도 자료로 모델을 평가하는 팀의 판정 기준도 그대로 쓸 수 있다.

## 팀 문서와 달라지는 것

- 측정 온도가 25, 35, 45, 55도에서 15, 25, 35, 42도로 바뀐다. [`02-protocol.md`](02-protocol.md)와 [`03-validation-criteria.md`](03-validation-criteria.md)는 고치지 않았으므로 팀이 함께 정해야 한다.
- 팀 목록의 셀은 단일 셀이다. E105는 네 셀을 직렬로 묶은 제품이므로 전압은 네 셀의 평균으로 구한다.
- K형 열전대 대신 방수 온도센서를 쓴다.

예산을 60만 원 안팎으로 늘릴 수 있으면 단일 셀이고 60도까지 쓸 수 있는 E208이 팀 문서에 더 가깝다.

## 주문 전에 확인할 것

- E105 설명서 8쪽은 45도 미만의 물을 써도 된다고 하지만, 안전 항목에는 실온에서만 쓰라고 적혀 있다. 42도의 물을 써도 되는지 판매처에 묻는다.
- E105의 막 종류와 두께, 전원 단자와 관 연결부의 크기를 판매처에 묻는다. 단자가 2 mm가 아니면 변환 어댑터를 바꾼다.
- 설명서는 전용 기체 저장통만 연결하라고 정하고 있다. 눈금 실린더와 병으로 수소를 받는 것은 설명서와 다른 사용이므로 지도교사에게 먼저 확인받는다. 전용 물통 [Storage 30](https://www.fuelcellstore.com/storage-30-a103)은 21달러이다.
- ESP32 보드로 전원 모듈을 제어하는 것은 제조사가 안내하는 조합이 아니다. 되지 않으면 M5Stack Basic V2.7을 72,820원에 더 산다.
- 전도도 측정기는 물이 오염되지 않았는지 보는 데만 쓴다. 저항률은 탈이온수 제품의 사양으로 확인한다.
