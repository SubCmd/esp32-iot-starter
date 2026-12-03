## 예제 1. 습도 유효성 검사와 분기
``` c
#include <stdio.h>

int main() {
    int samples[5] = {42, 48, -1, 55, 60};
    int sum = 0;
    int count = 0;
    for (int i = 0; i < 5; i++) {
        int h = samples[i];
        if (h < 0 || h > 100) {
            continue;
        }
        sum += h;
        count++;
    }
    if (count > 0) {
        printf("Average=%.2f\n", (double)sum / count);
    } else {
        printf("NO VALID DATA\n");
    }
}
```

## 예제 2. 
``` c

```

## 예제 3. 
``` c

```