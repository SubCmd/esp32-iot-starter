## 예제 1. 습도 유효성 검사와 분기
``` c
#include <stdio.h>

int main(void) {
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
    return 0;
}
```


## 예제 2. 문자 배열과 문자열
``` c
#include <stdio.h>

int main() {
    char message[5] = "WAIT";
    int length = 0;
    while (length < 5 && message[length] != '\0') {
        length++;
    }
    printf("%s (%d)\n", message, length);
    message[0] = 'L';
    printf("%s\n", message);

    return 0;
}
```


## 예제 3. 포인터와 출력 매개변수
``` c
#include <stdio.h>

int normalize(int raw, int *out) {
    if (out == NULL || raw < 0 || raw > 1000) {
        return 0;
    }
    *out = raw / 10;
    return 1;
}

int main() {
    int humidity = 0;
    int *p = &humidity;
    int ok = normalize(487, p);
    if (ok == 1) {
        printf("Humidity=%d\n", humidity);
    }
    printf("Pointer value=%d\n", *p);
    return 0;
}
```


## 예제 4. 배열을 함수에 전달하고 길이 관리
``` c
#include <stdio.h>

int maximum(int data[], int length, int *out) {
    if (data == NULL || out == NULL || length <= 0 || length > 100) {
        return 0;
    }
    int max = data[0];
    for (int i = 1; i < length; i++) {
        if (data[i] > max) {
            max = data[i];
        }
    }
    *out = max;
    return 1;
}

int main() {
    int readings[4] = {49, 42, 61, 55};
    int n = (int)(sizeof readings / sizeof readings[0]);
    int result = 0;
    if (maximum(readings, n, &result) == 1) {
        printf("Max=%d\n", result);
    }
    return 0;
}
```

---

## 실전문제

### 초급
1. M03-A01. int a[4]={10,20,30,40};의 a[0], a[3]은?
a[0] : 10
a[3] : 40

2. M03-A02. int a[3]={5};의 세 값은?
5, 0, 0

3. M03-A03. char s[4]="BUS";에서 문자열 길이와 용량은?
문자열 길이 : 3
용량 : 4

4. M03-A04. int x=5;int *p=&x;*p=8;에서 x는?
x : 8

5. M03-A05. 길이 4인 배열 a를 for로 출력하라.
int a[4] = {1, 2, 3, 4};

for (int i = 0; i < 4; i++) {
    printf("%d\n", a[i]);
}

---

### 중급
1. M03-B01. {4,8,12,16} 배열의 합과 평균을 구하라.
int a[4] = {4,8,12,16};
int sum = 0;

for (int i = 0; i < 4; i++) {
    sum += a[i];
}

printf("합 : %d\n", sum);
printf("평균 : %.1f\n", (double) sum / 4);

2. M03-B02. 문자 배열 char s[6]="HELLO";의 첫 문자를 Y로 바꾸어 출력하라.
char s[6]="HELLO";

s[0] = 'Y';
printf("%s\n", s);

3. M03-B03. 두 유효한 int 주소로 값을 교환하는 int swap(int *a,int *b)를 작성하라. NULL이면 0을 반환하라.

int swap(int *a, int *b) {
    if(a==NULL || b==NULL) {
        return 0;
    }
    int temp = *a;
    *a = *b;
    *b = temp;
    return 1;
}

int main() {
    
    int x = 1;
    int y = 2;
    swap(&x, &y);
    printf("%d %d", x, y);
    
    return 0;
}

4. M03-B04. 실제 배열 int a[7]의 요소 수를 sizeof로 구하라.


5. M03-B05. int a[3]={7,9,11}; int *p=a;일 때 *(p+1)과 p[2]를 계산하라.

---

### 심화
1. M03-C01. 배열 입력과 길이, 합계 출력 주소를 받아 성공 1/실패 0을 반환하는 함수를 작성하라. 입력은 각 원소 -100~100, 길이 1~100으로 제한하고 유효한 공간을 호출자가 보장한다.

2. M03-C02. {52,-1,100,101,48}의 정상 습도만 평균을 구하라.

3. M03-C03. 최대 8칸의 문자 배열에서 종료 문자를 찾고 길이를 반환하되, 없으면 -1을 반환하는 함수를 작성하라(호출자가 최소 n칸 보장).

### 미니 프로젝트

## 기술면접
