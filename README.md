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

본 시스템은 이후 **[서버·DB·Wi-Fi 기반 보안 금고 관리 서비스](https://github.com/jihoon-studio/Project-SSS.git)**로 확장되었습니다.

---

## 1. 문제 인식 및 설계 방향

기존의 단순 전자 금고 구현은  
입력 오류나 상태 전이 문제 발생 시 시스템 안정성이 쉽게 무너지는 한계가 있었습니다.

본 프로젝트에서는 이러한 문제를 해결하기 위해  
**입력 → 상태 → 출력 흐름을 명확히 분리한 FSM 기반 구조**를 핵심 설계 원칙으로 삼았습니다.

특히,
- 아날로그 입력의 불안정성
- 기계식 버튼의 채터링
- 관리자 모드 전환 시 상태 혼선

과 같은 **실제 임베디드 환경에서 자주 발생하는 문제를 구조적으로 해결하는 것**을 목표로 설계했습니다.

---

## 2. 핵심 설계 포인트

- **FSM 기반 상태 관리**
  - 입력 단계와 관리자 인증 단계를 명확히 분리
  - 상태 전이 오류 방지 및 유지보수성 확보

- **아날로그 입력 안정화**
  - ADC 값을 고정 구간으로 매핑하여 숫자 튐 현상 제거

- **입력 신뢰성 확보**
  - EXTI + 소프트웨어 디바운싱으로 버튼 중복 입력 방지

- **출력 제어의 단순화**
  - PWM 기반 서보 제어로 잠금/해제 상태 명확화
  - LCD 출력은 상태 변화 시에만 갱신

---

## 3. 기술 스택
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

## 4. 상태 흐름 중심 시스템 구성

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

## 5. 설계 의도를 반영한 핵심 구현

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

## 6. 트러블슈팅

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

## 7. 담당 역할

- FSM 기반 전체 시스템 구조 공동 설계 및 구현
- EXTI 인터럽트 + 디바운싱(200ms) 버튼 입력 로직 구현
- 서보모터(PWM) 기반 잠금 / 해제 제어 로직 구현
- LCD(I2C) 출력 UI 설계 및 상태 표시 로직 구현
- TACT 스위치 입력 흐름과 FSM 상태 전이 연동

---

## 8. 설계 관점에서 얻은 교훈

- 기능 구현보다 **상태 흐름 설계가 시스템 안정성에 더 중요함**을 체감
- 아날로그 입력과 기계식 버튼은 반드시 소프트웨어적으로 보정해야 함
- FSM 구조가 정리되면 기능 추가·변경이 훨씬 수월해짐
- 임베디드 시스템에서 UI(LCD)는 출력보다 **갱신 타이밍**이 더 중요함

---
