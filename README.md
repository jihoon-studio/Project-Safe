# 🔐 STM32 기반 아날로그 다이얼 금고 시스템  
본 프로젝트는 STM32 마이크로컨트롤러를 기반으로  
**아날로그 다이얼 입력 방식을 디지털로 구현한 보안 금고 시스템**입니다.

비밀번호 입력부터 **관리자 모드 전환, 비밀번호 변경**에 이르는 전 과정은  
FSM 기반 상태 제어 로직으로 설계되어 안정성과 유지보수성을 확보한 구조입니다.

- 가변저항을 다이얼처럼 사용하여 비밀번호를 입력  
- 서보모터를 통해 금고를 잠금/해제  
- LCD를 통해 사용자에게 실시간 상태를 제공

<br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/31120543-d8fe-4d8e-a32e-1738037dbe6e" />
<br>
<img width="13278" height="2104" alt="image" src="https://github.com/user-attachments/assets/0ec7e06c-c9fc-4c12-8341-ebf96085f392" />
<br>

본 시스템은 이후 **[서버·DB·Wi-Fi 기반 보안 금고 관리 서비스](https://github.com/jihoon-studio/Project-SSS.git)**로 확장되었습니다.

---

## 💡 1. 프로젝트 개요
STM32 Nucleo-F411RE 기반으로, 가변저항을 아날로그 다이얼로 활용하여 비밀번호를 입력하고, PWM 서보 모터로 물리적 잠금/해제를 수행하는 전자 금고 시스템입니다.  
비밀번호 입력부터 관리자 모드 전환, 비밀번호 변경에 이르는 전 과정은 **FSM 기반 상태 제어 로직**으로 설계하여 안정성, 보안성, 유지보수성을 모두 강화한 구조를 구현했습니다.

### 📍 핵심 목표
- 아날로그 입력(ADC) 기반 금고 비밀번호 입력 시스템 구현
- PWM 서보 모터를 이용한 잠금/해제 메커니즘 제어
- 관리자 모드 도입으로 보안 기능 확장
- FSM 기반 상태 전환 구조로 시스템 안정성 확보

---

## 🚀 2. 주요 기능

* ADC를 통해 가변저항 값(0 ~ 4095)을 받아 0 ~ 9 숫자로 변환
* PWM 서보모터 제어
  - 잠금(Lock): PWM 1500us
  - 해제(Unlock): PWM 2500us
* TACT Switch + EXTI 인터럽트 처리
* 소프트웨어 200ms 디바운싱 적용으로 버튼 노이즈 제거
* FSM 기반 4단계 관리자 인증 구조
  - IDLE
  - SUPERVISOR_INPUT
  - CURRENT_INPUT
  - NEW_PASSWORD_INPUT

---

## 🛠 3. 개발 환경 및 기술 스택
![STM32](https://img.shields.io/badge/MCU-STM32F411RE-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![C](https://img.shields.io/badge/Language-C-00599C?style=flat&logo=c&logoColor=white)
![HAL](https://img.shields.io/badge/STM32-HAL%20Library-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![ADC](https://img.shields.io/badge/Input-ADC%20(Potentiometer)-A2C93A?style=flat)
![PWM](https://img.shields.io/badge/Output-PWM%20Servo%20Motor-FFB400?style=flat)
![LCD](https://img.shields.io/badge/I2C-16x2%20LCD-1E90FF?style=flat)
![TACT](https://img.shields.io/badge/Interaction-TACT%20Switch%20x2-555555?style=flat)
![EXTI](https://img.shields.io/badge/Interrupt-EXTI-8A2BE2?style=flat)
![FSM](https://img.shields.io/badge/Architecture-FSM-4CAF50?style=flat)

---

## 🧩 4. 시스템 구조

- **ADC**
  - 가변저항 값을 디지털 값으로 변환
  - 숫자 선택 입력 처리
- **PWM (TIM1)**
  - 서보모터 각도 제어 (잠금 / 해제)
- **GPIO EXTI**
  - 버튼 입력을 인터럽트로 처리
- **I2C**
  - LCD 제어
- **FSM (Finite State Machine)**
  - 입력 단계 및 보안 흐름 관리  

---

## 📘 5. 핵심 구현

### 1) FSM 기반 4단계 비밀번호 변경 인증 로직  
비밀번호 변경 과정의 **보안성과 안정성**을 확보하기 위해 상태를 명확히 분리하여 구현

| State (security_mode) | 설명 | TACT 2 입력 시 로직 |
|-----------------------|------|----------------------|
| **IDLE** | 기본 잠금/대기 상태 | SUPERVISOR_INPUT으로 전환 |
| **SUPERVISOR_INPUT** | 관리자 비밀번호 입력 단계 | 관리자 비밀번호 검증 → 성공 시 CURRENT_INPUT 전환 |
| **CURRENT_INPUT** | 현재 금고 비밀번호 확인 단계 | 비밀번호 검증 → 성공 시 NEW_PASSWORD_INPUT 전환 |
| **NEW_PASSWORD_INPUT** | 새 비밀번호 입력 및 저장 | password[]에 저장(set_password()) 후 IDLE 상태로 복귀 |

### 2) TACT 스위치 디바운싱 처리 (소프트웨어적 안정화)  
기계식 스위치의 **채터링(Chattering)** 문제를 소프트웨어 디바운싱으로 해결해 입력 신뢰성 강화
<br>
인터럽트 발생 시, 200ms 이내의 중복 입력은 모두 무시

**구현 위치:** `HAL_GPIO_EXTI_Callback()`  

```c
if (now - last_press_time_tact1 > 200) {   // 200ms 디바운스
    handle_tact1();
    last_press_time_tact1 = now;
}
```

### 3) 아날로그 다이얼 입력 → 숫자 변환 (ADC 안정화)

가변 저항의 아날로그 값(0\~4095)을 **ADC 인터럽트**로 읽고,  
이를 10개의 균등한 구간으로 나누어 <strong>0\~9 정수(adc_val)</strong>로 매핑  
노이즈로 인한 값 불안정성을 제거해 **안정적인 비밀번호 입력** 가능

**구현 위치:** `HAL_ADC_ConvCpltCallback()`

```c
if (val < 200)      adc_val = 0;
else if (val < 500) adc_val = 1;
// ...
else if (val < 4000) adc_val = 8;
else                 adc_val = 9;
```

### 4) PWM 기반 잠금/해제 제어

Timer 기반 PWM 신호로 서보 모터의 각도 정밀 제어  
비밀번호 검증 결과에 따라 서보 모터가 **잠금(Lock)** 또는 **해제(Unlock)** 위치로 이동

- **잠금(Lock)** : 1500us  
- **해제(Unlock)** : 2500us  

```c
__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, 1500);  // Lock
__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, 2500);  // Unlock
```
---

## 🐞 6. 트러블슈팅

### 1) **ADC 입력 노이즈로 숫자 튐**
- 문제: 값 변동으로 숫자가 불안정
- 원인: 가변저항(아날로그) 특성 + ADC 샘플링 시 순간 전압 변동/잡음으로 임계구간을 넘나듦  
- 해결: 10구간 고정 매핑 + 인터럽트 기반 안정화  
- 결과: 다이얼 움직임이 부드럽고 정확하게 표시됨  

### 2) **TACT 버튼 중복 입력 (채터링)**
- 문제: 버튼 1회 입력 → 다중 인터럽트 발생
- 원인: 기계식 스위치 접점 바운스(채터링)로 짧은 시간 내 상승/하강 에지가 반복 발생  
- 해결: 인터럽트 콜백에 200ms 디바운싱 적용  
- 결과: 입력 이벤트 정확히 1회만 처리됨  

### 3) **관리자 모드 비밀번호 변경 과정에서 상태 전이 오류**
- 문제: insert_num 초기화 누락 / FSM 흐름 불명확
- 원인: 상태 전이 시 입력 버퍼(insert_num)와 인덱스가 초기화되지 않아 이전 입력이 다음 상태 로직에 섞여 처리됨  
- 해결: 4단계 FSM 재정의 + 모든 분기에서 reset_nums() 호출  
- 결과: 안정적인 비밀번호 변경 성공

### 4) LCD 출력 값 누락/화면 갱신 오류
- 문제: 값은 정상인데 LCD에는 업데이트가 안 되거나 일부만 출력
- 원인: 주기적으로 clear()/커서 위치를 제어하지 않아 잔상/덮어쓰기 발생, 출력 길이 초과로 라인 깨짐
- 해결: 화면 갱신 루틴 통일(초기화→커서→길이 제한→출력), 상태 변화 시에만 갱신하도록 로직 정리
- 결과: 상태 변화에 따라 UI가 안정적으로 갱신됨

---

## 🙋‍♂️ 7. 담당 역할

- FSM 기반 전체 시스템 구조 공동 설계 및 구현
- EXTI 인터럽트 + 디바운싱(200ms) 버튼 입력 로직 구현
- 서보모터(PWM) 기반 잠금 / 해제 제어 로직 구현
- LCD(I2C) 출력 UI 설계 및 상태 표시 로직 구현
- TACT 스위치 입력 흐름과 FSM 상태 전이 연동

---

## 📄 8. 프로젝트 결과 및 배운 점
- FSM 구조 설계를 통한 확장 가능 시스템 구축
- ADC·EXTI·I2C 통합 제어 경험 강화
- 하드웨어 노이즈·채터링 등 실제 임베디드 문제 해결 능력
- HW/SW 통합 디버깅 능력 향상  

---
