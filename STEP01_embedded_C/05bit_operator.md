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

## 예제 2. 구조체로 센서 데이터 표현
``` c
```

## 예제 3. 구조체로 센서 데이터 표현
``` c
```

## 예제 4. 구조체로 센서 데이터 표현
``` c
```