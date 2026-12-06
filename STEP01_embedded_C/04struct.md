## 예제 1. 구조체로 센서 데이터 표현
``` c
#include <stdio.h>

struct Reading {
    int temperature_x10;
    int humidity;
    int valid;
};


int main(void) {
    struct Reading r = {235, 48, 1};
    struct Reading copy = r;
    copy.humidity = 51;
    printf("Original=%d Copy=%d\n", r.humidity, copy.humidity);
    printf("Temp=%.1f Valid=%d\n", (double)r.temperature_x10 / 10, r.valid);
    return 0;    
}

// Original=48 Copy=51
// Temp=23.5 Valid=1
```

## 예제 2. enum과 상태 유지 제어

``` c
#include <stdio.h>

typedef enum {
    OFF = 0,
    ON = 1
} State;

State next_state(State previous, int h) {
    if (h < 0 || h > 100) {
        return OFF;
    }
    if (h <= 47) {
        return ON;
    }
    if (h >= 53) {
        return OFF;
    }
    return previous;
}


int main(void) {
    int samples[6] = {50, 46, 49, 52, 53, -1};
    State state = OFF;
    for (int i = 0; i < 6; i++) {
        state = next_state(state, samples[i]);
        printf("%d %d\n", samples[i], (int)state);
    }
    return 0;
}

```

## 예제 3. 구조체 포인터와 배열

``` c
#include <stdio.h>

typedef struct {
    int id;
    int value;
} Sensor;

int update(Sensor *s, int value) {
    if (s == NULL || value < 0 || value > 100) {
        return 0;
    }
    s->value = value;
    return 1;
}


int main(void) {
    Sensor sensors[2] = {{1, 42}, {2, 57}};
    int ok = update(&sensors[0], 45);
    printf("Update=%d\n", ok);
    for (int i = 0; i < 2; i++) {
        printf("ID=%d Value=%d\n", sensors[i].id, sensors[i].value);
    }
    return 0;

}

// Update=1
// ID=1 Value=45
// ID=2 Value=57
```

## 예제 4. 태그와 공용체

``` c
#include <stdio.h>

typedef enum {
    HUMIDITY = 0,
    TEMPERATURE = 1
} Kind;

typedef union {
    int humidity;
    double temperature;
} Value;

typedef struct {
    Kind kind;
    Value value;
} Measurement;

int main(void) {
    Measurement m;
    m.kind = TEMPERATURE;
    m.value.temperature = 23.5;
    if (m.kind == TEMPERATURE) {
        printf("Temp=%.1f\n", m.value.temperature);
    } else if (m.kind == HUMIDITY) {
        printf("RH=%d\n", m.value.humidity);
    }
}

// Temp=23.5

```

---

## 실전문제

### 초급
1. M04-A01. 온도와 습도를 갖는 struct Climate를 정의하고 {23,48}로 초기화하라.

struct Climate {
    int temperature;
    int humidity;
}

struct Climate c = {23, 48};

2. M04-A02. typedef enum {OFF=0,ON=1} State;에서 ON의 정수값은?

ON : 1

3. M04-A03. Sensor s={1,48}; Sensor t=s; t.value=60;에서 s.value는?

s.value : 48

4. M04-A04. 구조체 포인터 p가 유효할 때 value를 55로 바꾸는 문장은?

p->value = 55;
(*p).value = 55;

5. M04-A05. 온도와 습도를 동시에 저장할 때 struct와 union 중 무엇을 선택하는가?

struct : 여러 속성이 독립적으로 보존돼야 해서

### 중급
1. M04-B01. Sensor 배열 두 원소 {1,40}, {2,60}의 value를 모두 출력하라.

#include <stdio.h>

typedef struct {
    int id;
    int value;
} Sensor;

int main(void) {
    Sensor a[2] = {
        {1, 40},
        {2, 60}
    };

    for (int i = 0; i < 2; i++ ){
        printf("%d \n", a[i].value);
    }
    
    return 0;
}

2. M04-B02. State가 OFF에서 시작하고 습도 47,50,52,53이면 상태를 순서대로 구하라.

ON, ON, ON, OFF

3. M04-B03. 다음 습도 53,52,48,46에 대해 초기 ON이면 상태는?

OFF, OFF, OFF, ON

4. M04-B04. typedef struct {int route;int sec;} Bus;로 노선 12, 125초를 표현하고 분·초를 출력하라.

#include <stdio.h>

typedef struct {
    int route;
    int sec;
} Bus;

int main(void) {
    Bus b = {12, 125};

    printf("%d %d min %d sec\n", b.route, b.sec / 60, b.sec % 60);
    
    
    return 0;
}

### 심화

1. M04-C01. 켜기 경계 45, 끄기 경계 55로 next_state를 변경하고 44,50,56,50,45,-1을 초기 OFF에서 검증하라.

#include <stdio.h>

typedef enum {
    OFF = 0,
    ON =1
} State;

State next_state(State previous, int h) {
    if (h < 0 || h > 100) {
        return OFF;
    }
    if (h <= 45) {
        return ON;
    }
    if (h >= 55) {
        return OFF;
    }
    return previous;
}

int main(void) {
    int samples[6] = {44, 50, 56, 50, 45, -1};
    State state = OFF;
    for (int i = 0; i < 6; i++) {
        state = next_state(state, samples[i]);
        printf("h : %d, state : %d\n", samples[i], (int)state);
    }
    
    return 0;
}

2. M04-C02. Sensor의 id가 1~10, value가 0~100이면 1을 반환하는 int valid_sensor(Sensor s)를 만들라.

int valid_sensor(Sensor s) {
    return s.id >= 1 && s.id <= 10 && s.value >= 0 && s.value <= 100;
    }

3. M04-C03. struct {char tag;int value;}의 크기가 항상 5인지 설명하라.

아니다. 구조체 패딩을 제공해주기 때문
-> 패딩 규칙 이해해야함!


### 실무 미션

1. M04-T01. Bus 배열 {{12,125},{23,60},{70,0}}를 순회하며 노선과 남은 분·초를 출력하라.

#include <stdio.h>

typedef struct {
    int route;
    int sec;
} Bus;

int main(void) {

    Bus buses[3] = {
        {12, 125},
        {23, 60},
        {70, 0}
    };

    for (int i = 0; i < 3; i++) {
            printf("%d %d min %d sec\n", buses[i].route, buses[i].sec / 60, buses[i].sec % 60);
        }    
    
    return 0;
}

2. M04-T02. Sensor update를 호출하기 전후 기존값을 출력하고 -1 입력으로 갱신 실패 시 보존되는지 확인하라.


### 미니 프로젝트

1. M04-P01. 가상 습도 콘솔 v3: typedef struct {int h;State state;} Log;로 6개 기록을 만들고 입력 50,46,50,53,-1,46의 상태를 저장한 뒤 전체 기록을 출력하라.

typedef enum {
    OFF = 0,
    ON = 1
} State;

typedef struct {
    int h;
    State state;
} Log;

State next_state(State previous, int h) {
    if (h < 0 || h > 100) {
        return OFF;
    }
    if (h <= 47) {
        return ON;
    }
    if (h >= 53) {
        return OFF;
    }
    return previous;
}

int main(void) {

    int a[6] = {50, 46, 50, 53, -1, 46};
    Log logs[6];
    State s = OFF;

    for (int i = 0; i < 6; i++) {
        s = next_state(s, a[i]);
    logs[i].h = a[i];
    logs[i].state = s;
    }

    for (int i = 0; i < 6; i++) {
        printf("%d %d\n", logs[i].h, logs[i].state);
    }

    
    return 0;
}