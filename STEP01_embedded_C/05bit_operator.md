## 예제 1. 가상 장치 상태 비트마스크
``` c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    uint32_t flags = 0u;
    uint32_t on = (uint32_t)1u << 0;
    uint32_t error = (uint32_t)1u << 1;
    uint32_t alert = (uint32_t)1u << 2;
    flags |= on;
    flags |= alert;
    printf("Set=0x%lX\n", (unsigned long)flags);
    flags &= (uint32_t)~on;
    flags ^= error;
    printf("Final=0x%lX\n", (unsigned long)flags);
    if ((flags & error) != 0u) {
        printf("ERROR\n");
    }
    return 0;
}
```

## 예제 2. const를 이용한 읽기 전용 입력
``` c
#include <stdio.h>

int average(const int data[], int n, double *out) {
    if (data == NULL || out == NULL || n < 1 || n > 100) {
        return 0;
    }
    int sum = 0;
    for (int i = 0; i < n; i++) {
        if (data[i] < 0 || data[i] > 100) {
            return 0;
        }
        sum += data[i];
    }
    *out  = (doube) sum / n;
    return 1;
}

int main() {
    const int samples[3] = {42, 48, 60};
    double avg = 0.0;
    if (average(samples, 3, &avg) == 1) {
        printf("Average=%.2f\n", avg);
    }
    
    return 0;
}
```

## 예제 3. static의 수명과 volatile의 의미
``` c
#include <stdio.h>

static int calls = 0;
static int counter(void) {
    static int count = 0;
    count++;
    calls++;
    return count;
}

int main() {
    volatile int simulated_status = 0;
    int first = counter();
    int second = counter();
    simulated_status = 1;
    int snapshot = simulated_status;
    printf("%d %d calls=%d status=%d\n", first, second, calls, snapshot);
    
    return 0;
}
```

## 예제 4. 상태 필드 추출과 범위 확인
``` c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    
    uint32_t word = 0x35u;
    uint32_t low = word & 0x0Fu;
    uint32_t high = (word >> 4) & 0x0Fu;
    uint32_t position = 3u;
    if (position < 32u) {
        word |= (uint32_t)1u << position;
    }
    
    printf("low=%lu high=%lu word=0x%lX\n", (unsigned long)low, (unsigned long)high, (unsigned long)word);
    return 0;
}
```

---

## 실전문제

### 초급
1. M05-A01. 2진수 0000 1010을 십진수 및 16진수로 바꿔라.
10진수 : 10
16진수 : 0x0A

2. M05-A02. 5 & 3, 5 | 3, 5 ^ 3을 계산하라.
5 : 0101
3 : 0011

5 & 3 : 0001 : 1
5 | 3 : 0111 : 7
5 ^ 3 : 0110 : 6

3. M05-A03. (uint32_t)1u << 5의 십진값은?
0000 0001
0010 0000 = 2^5

32

4. M05-A04. flags=0x7에서 mask=0x2를 해제하라.

flags &= (uint32_t)~mask;

5. M05-A05. const int *p는 p를 통한 대상 수정이 가능한가?

불가능 p는 주솟값을 수정함.


### 중급