## 예제 1. 첫 프로그램과 측정값 출력
``` c
#include <stdio.h>

int main(void) {
    int humidity = 47;
    int target = 50;
    int gap = target - humidity;

    printf("Humidity: %d%%\n", humidity);
    printf("Target: %d\n", gap);

    return 0;
}
```

---

## 예제 2. 정수 나눗셈과 단위 환산
``` c
#include <stdio.h>

int main(void) {
    int total = 143;
    int count = 3;
    int average_int = total / count;

    double average_real = (double)total / count;
    int seconds = 125;
    int minutes = seconds / 60;
    int remainder = seconds % 60;

    printf("%d %.2f\n", average_int, average_real);
    printf("%d min %d sec\n", minutes, remainder);

    return 0;
}
```

---

## 예제 3. 고정소수점 맛보기
``` c
#include <stdio.h>
#include <limits.h>

int main(void) {

    int humidity_x10 = 487;
    unsigned int samples = 3u;
    float temperature = 23.5f;
    char mode = 'A';

    printf("RH=%d%%\n", humidity_x10 % 10);
    printf("count=%u, Temp=%.1f, Mode=%c\n", samples, temperature, mode);
    printf("INT_MAX=%d\n", INT_MAX);

    return 0;
}

// 습도계 : `humidity_x10`, `target_x10`처럼 단위를 통일해 센서 환산 오류 줄이기
// 스마트팜 : 센서별 측정 단위를 정하고 출력에서 확인
```

---
## 실전문제

### 초급
1. M01-A01. A: int humidity = 52;를 선언하고 52%를 출력하는 한 줄을 작성하라.

int humidity = 52;
printf("Humidity: %d%%\n", humidity);

2. M01-A02. B: 17 / 5, 17 % 5, -17 / 5를 각각 계산하라.
17 / 5 : 3
17 % 5 : 2
-17 / 5 : -3

3. M01-A03. C: int x = 4; x += 3; x = x * 2;에서 x의 최종값은?
int x = 4; x += 3; x = x * 2;
14

4. M01-A04. D: float t = 21.5f;를 소수점 한 자리로 출력하는 문장을 쓰라.
float t = 21.5f;
printf("%.1f\n", t);

5. M01-A05. E: 2 + 3 * 4와 (2 + 3) * 4의 값을 비교하라.
2 + 3 * 4 : 14
(2 + 3) * 4 : 20


### 중급
1. M01-B01. A: 185초를 분과 초로 출력하라.
int seconds = 185;
int minutes = seconds / 60;
int remainder = seconds % 60;
printf("%d min %d sec\n", minutes, remainder);

2. M01-B02. B: 합계 155, 측정 횟수 3의 평균을 소수 둘째 자리까지 출력하라.
int total = 155;
int average = total / 3;
printf("Average: %.2f\n", average);

3. M01-B03. C: 63.4%를 정수 634로 저장한 뒤 63.4% 형식으로 출력하라.
int num = 

4. M01-B04. D: 목표 60%, 현재 43%의 차이를 계산하고 출력하라.


5. M01-B05. E: double v = 7 / 2;와 double w = (double)7 / 2;를 %.1f로 출력하면?
double v = 7 / 2; - 3
double w = (double)7 / 2; - 3.5

### 심화
1. M01-C01. A: 정수 습도 세 값 485, 492, 501(0.1% 단위)의 평균을 소수 둘째 자리 % 단위로 출력하라.
int humidity1 = 485;
int humidity2 = 492;
int humidity3 = 501;
double average = (double)(humidity1 + humidity2 + humidity3) / 3;
printf("Average: %.2f%%\n", average);

2. M01-C02. B: 2,500ms와 3,750ms를 합산하여 초와 나머지 ms로 출력하라.
int second_1 = 2500;
int second_2 = 3750;
int total_seconds = second_1 + second_2;
int minutes = total_seconds / 60;
int remainder = total_seconds % 60;
printf("%d min %d secs\n", minutes, remainder);

3. M01-C03. C: INT_MAX + 1을 signed int로 계산하는 것과 UINT_MAX + 1u를 비교하라(실행하지 말 것).
부호 있는 정수와 부호 없는 정수

## 실무 미션

1. M01-T01. 습도 38%, 목표 55%, 온도 24.5도, 목표-현재 차이를 4줄로 출력하라.

int humidity = 38;
int target = 55;
float temperature = 24.5;
int gap = target - humidity;

printf("%d%%\n", gap);

2. M01-T02. 버스 2대의 예정 시간을 125초, 378초로 저장하고 각각 분·초를 출력하라.

int bus1_sec = 125;
int bus2_sec = 378;

int bus1_minutes = bus1_sec / 60;
int bus2_minutes = bus2_sec / 60;

int bus1_remainder = bus1_sec % 60;
int bus2_remainder = bus2_sec % 60;

printf("bus1 : %d min %d sec\n", bus1_minutes, bus1_remainder);
printf("bus2 : %d min %d sec\n", bus2_minutes, bus2_remainder);


## 미니 프로젝트
1. M01-P01. 가상 습도 콘솔 v0: 측정값 42, 49, 56의 평균(소수 둘째 자리), 목표 50과 마지막 측정값의 차이를 출력하라. 세 값을 변경했을 때도 정상 계산되는지 확인하라.
int a = 42;
int b = 49;
int c = 56;
int target = 50;

double average = (double) (a+b+c) / 3;

printf("평균 : %.2f%%\n", average);
printf("차이 : %d\n", target - c);