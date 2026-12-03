## 예제 1. 습도 유효성 검사와 분기
``` c
#include <stdio.h>

int main(void) {

    int h = 43;

    if (h < 0 || h > 100) {
        printf("INVALID\n");
    } else if (h < 50) {
        printf("ON\n");
    } else {
        printf("OFF\n");
    }
    
    return 0;
}
```

---

## 예제 2. 반복 측정과 평균

``` c
#include <stdio.h>

int main(void) {

    int sum = 0;
    for (int i = 0; i < 5; i++) {
        int h = 40 + i * 2;
        sum += h;
        printf("Sample %d: %d\n", i + 1, h);
    }
    double avg = (double) sum / 5;
    printf("Average=%.1f\n", avg);
    return 0;
}
```

---

## 예제 3. 제어 결정을 함수로 분리

``` c
#include <stdio.h>

int decide(int h, int target) {
    if(h < 0 || h > 100 || target < 0 || target > 100) {
        return -1;
    }
    if (h < target) {
        return 1;
    }
    
    return 0;
}


int main(void) {

    int h = 45;
    int state = decide(h, 50);
    printf("State=%d\n", state);
    printf("Error=%d\n", decide(101, 50));
    
    return 0;
}
```

---

## 예제 4. while·break·continue·switch

``` c
#include <stdio.h>

int main(void) {

    int step = 0;
    while (step < 5) {
        step++;
        if (step == 2) {
            continue;
        }
        if (step == 4) {
            break;
        }
        switch (step) {
            case 1: printf("START\n");
                break;
            default: printf("RUN\n");
                break;
        }
    }
    printf("End=%d\n", step);
    
    return 0;
}
```

---

## 실전문제

### 초급
1. M02-A01. h=50일 때 h < 50, h <= 50, h == 50의 결과는?
0, 1, 1

2. M02-A02. 0~4를 for로 출력하라.
for(int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

3. M02-A03. 1~5의 합을 구하라.
int sum = 0
for (int i = 0; i <= 5; i++) {
    sum += i;
}
printf("%d", sum);

4. M02-A04. 정수 x에 2를 곱해 반환하는 함수를 작성하라(입력 0~100).
int twice (int x) {
    return x * 2;
}


## 중급
M02-B01. 습도 0~100이면 1, 아니면 0을 반환하는 valid(int h)를 작성하라.
int valid (int h) {
    return h >= 0 && h <= 100;
}

M02-B02. while로 3,2,1을 출력하고 종료하라.

int n = 3;
while (n > 0) {
    printf("%d\n", n);
    n--;
}

M02-B03. count=0에서도 안전한 평균 출력 분기를 작성하라(sum=150).

int sum = 150;
int count = 0;
if (count > 0) {
    printf("%.2f\n", (double) sum / count);
} else {
    printf("INVALD\n");
}

M02-B04. 40, 45, 50, 55를 for로 생성하고 50 미만일 때만 ON을 출력하라.
    for (int i = 40; i <= 55; i += 5) {
        if (i < 50) {
        printf("%d - ON\n", i);            
        }
    }

M02-B05. 정수 mode가 0이면 OFF, 1이면 ON, 나머지 ERROR를 switch로 출력하라.
switch (mode) {
    case 0: printf("OFF\n");
        break;
    case 1: printf("ON\n");
        break;
    default: printf("ERROR\n");
        break;
}

## 심화
M02-C01. 습도와 목표값 모두 0~100으로 제한하고 오류 -1, 미만 1, 이상 0을 반환하는 함수와 경계 테스트 5개를 작성하라.
int decide(int h, int t) {
    if (h < 0 || h > 100 || t < 0 || t > 100) {
        return -1;
    } else if (h < t) {
        return 1;
    } else {
        return 0;
    }
}

int main(void) {

    printf("%d\n", decide(-1, 50));
    printf("%d\n", decide(0, 50));
    printf("%d\n", decide(49, 50));
    printf("%d\n", decide(50, 50));
    printf("%d\n", decide(100, 50));

    return 0;
}

M02-C02. for로 1~10 중 3의 배수를 continue로 건너뛰고 나머지 합을 구하라.
    int sum = 0;
    for (int i = 1; i <= 10; i++) {
        if (i % 3 == 0) {
            continue;
        }
        sum += i;
    }
    printf("%d\n", sum);

M02-C03. 측정 횟수 5회, 측정값 -10 + i*30(i=0~4)에서 정상값만 평균을 구하라. 유효값이 0개인 경우도 처리하라.

int sum = 0;
int count = 0;
for (int i = 0; i < 5; i++) {
    int h = -10 + i * 30;
    if (h < 0 || h > 100) {
        continue;
    }
    sum += h;
    count++;
    if (count > 0) {
        printf("%.2f\n", (double) sum / count);
    } else {
        printf("INVALID\n");
    }
}


## 실무 미션

1. M02-T01. 버스 도착 함수 arrival(int sec)는 음수 -1, 0이면 0(도착), 양수는 1(대기)을 반환한다. -1,0,60을 검증하라.
int arrival(int sec) {
    if (sec < 0) {
        return -1;   
    } else if (sec == 0) {
        return 0;
    } else {
        return 1;
    }
}

2. M02-T02. 습도 0~100, 목표 50에 대해 0부터 100까지 25 간격으로 decide를 호출하여 결과를 출력하라.
for (int i = 0; i <= 100; i += 25) {
    printf("%d %d\n", h, decide(h, 50));
}

## 미니 프로젝트

1. M02-P01. 가상 습도 콘솔 v1: 6번 반복하며 30+i*15를 생성하고 decide 결과와 정상값 평균을 출력하라. 범위 밖 값은 평균에서 제외하라.
