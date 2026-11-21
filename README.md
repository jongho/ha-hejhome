# Hejhome (헤이홈) — Home Assistant 커스텀 통합

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/docs/faq/custom_repositories/)

> **비공식 통합입니다.** 헤이홈(Hejhome) 및 고퀄(GOQUAL)과 관계가 없으며, 공식 지원을 받지 않습니다.
> Unofficial — not affiliated with or endorsed by Hejhome / GOQUAL.

## ⚠️ 새 버전으로 옮겨 주세요

이 통합은 헤이홈 for Web(square.hej.so)의 비공식 API를 씁니다. 헤이홈은 **2026년 12월 22일(화) 오후 2시**에 헤이홈 for Web 서비스를 끝낸다고 [공지](https://m.hej.life/board/free/read.html?no=131487&board_no=1)했습니다. 그 뒤로는 이 통합이 **더는 동작하지 않을 수 있습니다.**

헤이홈은 Home Assistant 같은 외부 프로그램과 연동할 때 헤이홈 파트너스 포털(partners.goqual.com)의 Open API를 쓰라고 안내합니다. 이 Open API로 새로 만든 통합을 쓰세요.

- 새 통합: **[jongho/ha-hejhome-openapi](https://github.com/jongho/ha-hejhome-openapi)**
- 옮기는 순서:
  1. 파트너스 포털에서 API 키를 발급하고 헤이홈 계정을 연결합니다.
  2. 새 통합을 설치하고 추가합니다.
  3. 기존 통합을 지웁니다.
- 엔티티 id가 기존과 같게 만들어지는 기기도 있지만, 옮긴 뒤 자동화와 대시보드를 한 번 확인하세요.
- 스마트 버튼은 Open API 기기 목록에 나오지 않아 새 통합으로 옮길 수 없습니다(2026년 11월 기준).

---

헤이홈 웹 대시보드(square.hej.so)의 비공식 API로 헤이홈 기기를 Home Assistant에 연결합니다.
통신 방식은 ISC 라이선스의 Homebridge 플러그인 [`@chazepps/homebridge-hejhome`](https://github.com/chazepps/homebridge-hejhome)을 참고해 Python으로 옮겼습니다.

- 상태 받기: 헤이홈 MQTT(WebSocket) 브로커가 바뀐 상태를 바로 보내 줍니다(`cloud_push`). 5분마다 REST로 한 번 더 맞춥니다.
- 제어: 헤이홈 클라우드 REST
- 헤이홈 앱과 허브는 그대로 씁니다. 기기를 다시 등록할 필요가 없습니다.

## 지원 기기

| 헤이홈 deviceType | HA 엔티티 |
|---|---|
| `SensorMo`, `SensorRadar` | 움직임 binary_sensor, 배터리 |
| `SensorTh`, `SensorTh2`, `SensorRefTh*` | 온도·습도 sensor, 배터리 |
| `LightRgbw*`, `LightRgb*`, `LedStrip*` (이름에 Rgb가 들어간 새 조명 모델 포함) | light (HS 색상, 흰색 모드) |
| `LightWw*` | light (밝기, 색온도 3000~6500K) |
| `SmartButton`, 여러 구 버튼(`*Button4` 등) | 버튼별 event (single / double / long / unknown), 배터리 |
| `SensorDo` | 문 열림 binary_sensor |
| `SensorWater2/3`, `SensorSmoke3/4` | 누수·연기 binary_sensor |
| `Switch*`, `ZigbeeSwitch*`, 릴레이, 플러그, 멀티탭 | switch (구마다 하나) |

## 설치

### HACS (권장)

1. HACS → 오른쪽 위 ⋮ → **Custom repositories**를 엽니다.
2. Repository에 `https://github.com/jongho/ha-hejhome`을 넣고, Type을 **Integration**으로 골라 추가합니다.
3. 목록에서 **Hejhome (헤이홈)**을 찾아 내려받습니다.
4. HA를 재시작합니다.

### 직접 설치

1. 이 저장소의 `custom_components/hejhome` 폴더를 HA 설정 폴더의 `custom_components/` 아래에 복사합니다.
2. HA를 재시작합니다.

### 통합 추가

1. 설정 → 기기 및 서비스 → 통합 추가에서 **Hejhome**을 고릅니다.
2. 헤이홈 앱에 등록한 **이메일**을 넣습니다. 메일로 온 6자리 인증번호와 비밀번호를 넣습니다.
3. 집(family)이 여러 곳이면 하나를 고릅니다. 집마다 통합을 따로 추가할 수 있습니다.

헤이홈의 방(room) 이름은 기기의 추천 영역(suggested area)으로 들어갑니다.

## 스마트 버튼

원본 Homebridge 플러그인도 스마트 버튼이 보내는 값을 확인하지 못했습니다. 그래서 Tuya 기기에서 흔히 쓰는 값(`single_click`, `double_click`, `long_press`, `click`, `press` 등)을 짐작해 연결했습니다.
연결하지 못한 값은 `unknown` 이벤트로 들어오고, 원래 값은 `code`·`value` 속성에 남습니다.

처음 설정할 때는 **개발자 도구 → 이벤트**에서 `hejhome_button`을 구독한 뒤 버튼을 눌러 보세요.
버튼이 보낸 값(`status`)이 그대로 보입니다. 이 값으로 자동화를 만들거나 `event.py`의 `classify()`를 고치면 됩니다.

버튼이 여러 개인 모델(예: 4구 버튼)은 deviceType 끝의 숫자(`SmartButton4` 등)로 버튼 수를 알아내고, 버튼마다 event 엔티티(`버튼 1` ~ `버튼 4`)를 만듭니다.
몇 번 버튼인지는 `switch1_value`, `switch_mode2`, `key_3` 같은 Tuya 코드에서 읽습니다. 번호가 없는 입력은 `버튼 1`로 들어가고, 이벤트의 `button` 속성에 번호가 남습니다.

## 지원하지 않는 기기

지원 목록에 없는 기기는 HA 로그에 `deviceType`과 함께 경고를 남깁니다. 그 기기가 보내는 상태는 `hejhome_report` 이벤트로 들어옵니다(**개발자 도구 → 이벤트**에서 구독).

**설정 → 기기 및 서비스 → Hejhome → ⋮ → 진단 다운로드**를 누르면 파일을 하나 받습니다. 모든 기기의 `deviceType`, 상태 값, 최근 실시간 상태 10개가 들어 있고, 이메일·비밀번호·토큰은 가려집니다. 이 파일을 이슈에 붙여 주시면 지원을 추가할 수 있습니다.

## 상태 갱신 방식

- 실시간(MQTT)으로 받은 상태를 먼저 씁니다. 5분마다 REST로 가져온 값이 더 오래된 값이면, 90분 안에 받은 온도·습도는 덮어쓰지 않습니다.
- 배터리 센서가 잠들어 REST가 온도를 `null`로 주거나 `online: false`로 보여도 마지막 값을 그대로 둡니다.
- REST 조회가 잠깐 실패해도 두 번까지는 마지막 상태를 그대로 두고, 세 번 연달아 실패하면 엔티티를 사용할 수 없음으로 바꿉니다.

## 로그인 세션이 끝났을 때

토큰이 만료되면 저장해 둔 비밀번호로 알아서 다시 로그인합니다. 이때 헤이홈 서버가 이메일 인증을 다시 요구하면 HA에 **재인증** 알림이 뜹니다. 확인을 누르면 새 인증번호가 메일로 옵니다.

## 주의

- 공식 API가 아닙니다. 헤이홈이 웹 대시보드를 바꾸거나 닫으면 동작이 멈출 수 있습니다(위의 서비스 종료 안내 참고).
- 이메일·비밀번호와 세션 토큰은 HA의 구성 항목(`.storage/core.config_entries`)에 저장됩니다.
- 디버그 로그를 보려면 `configuration.yaml`에 다음을 넣습니다.
  ```yaml
  logger:
    logs:
      custom_components.hejhome: debug
  ```

## 테스트

```bash
pip install pytest-homeassistant-custom-component
pytest
```

## 라이선스

[MIT](LICENSE). 헤이홈 통신 처리 부분은 [`@chazepps/homebridge-hejhome`](https://github.com/chazepps/homebridge-hejhome)(ISC)에서 가져왔습니다. 원본 라이선스 전문은 [NOTICE](NOTICE)에 있습니다.
