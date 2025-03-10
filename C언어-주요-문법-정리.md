C 언어의 주요 문법을 간단히 정리해드릴게요:

### 1. **기본 구조 (Basic Structure)**
C 프로그램은 항상 `main` 함수로부터 시작됩니다. 프로그램 실행 시 `main` 함수가 호출됩니다.

```c
#include <stdio.h>

int main() {
    // 코드 작성
    return 0;
}
```

### 2. **주석 (Comments)**
- 한 줄 주석: `//` 뒤에 작성한 내용은 주석으로 처리됩니다.
- 여러 줄 주석: `/*`와 `*/` 사이에 작성된 내용은 주석으로 처리됩니다.

```c
// 이것은 한 줄 주석입니다.

/* 이것은
   여러 줄 주석입니다. */
```

### 3. **변수 선언 (Variable Declaration)**
C에서 변수를 사용하려면 먼저 선언해야 합니다. 변수는 데이터 타입을 명시하여 선언합니다.

```c
int a = 5;    // 정수형 변수 a 선언
float b = 3.14; // 실수형 변수 b 선언
char c = 'A';  // 문자형 변수 c 선언
```

### 4. **데이터 타입 (Data Types)**
C 언어에서 자주 사용하는 기본 데이터 타입은 다음과 같습니다.
- `int`: 정수형
- `float`: 단정도 실수형
- `double`: 배정도 실수형
- `char`: 문자형

### 5. **입출력 (Input/Output)**
C에서는 `printf`와 `scanf` 함수를 사용하여 입출력을 처리합니다.

```c
// 출력
printf("Hello, World!\n");  // 문자열 출력

// 입력
int number;
scanf("%d", &number); // 정수 입력 받기
```

### 6. **조건문 (Conditional Statements)**
- `if` 문: 조건에 따라 코드 블록을 실행합니다.
- `else` 문: `if` 조건이 거짓일 때 실행됩니다.
- `switch` 문: 여러 조건을 검사하여 실행할 코드를 선택합니다.

```c
// if 문 예시
if (a > b) {
    printf("a는 b보다 큽니다.\n");
} else {
    printf("a는 b보다 작거나 같습니다.\n");
}

// switch 문 예시
switch (a) {
    case 1:
        printf("a는 1입니다.\n");
        break;
    case 2:
        printf("a는 2입니다.\n");
        break;
    default:
        printf("a는 1도 2도 아닙니다.\n");
}
```

### 7. **반복문 (Loops)**
C에서 반복문은 `for`, `while`, `do-while`을 사용합니다.

```c
// for문 예시
for (int i = 0; i < 5; i++) {
    printf("%d ", i);
}

// while문 예시
int i = 0;
while (i < 5) {
    printf("%d ", i);
    i++;
}

// do-while문 예시
int i = 0;
do {
    printf("%d ", i);
    i++;
} while (i < 5);
```

### 8. **배열 (Arrays)**
배열은 동일한 데이터 타입의 값을 여러 개 저장할 수 있는 변수입니다.

```c
int arr[5];  // 크기가 5인 정수형 배열
arr[0] = 10; // 첫 번째 요소에 값 할당
printf("%d\n", arr[0]); // 배열의 첫 번째 요소 출력
```

### 9. **포인터 (Pointers)**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int a = 10;
int *p = &a;  // p는 a의 주소를 가리킴
printf("%d\n", *p);  // p가 가리키는 값 출력 (a의 값)
```

### 10. **함수 (Functions)**
C에서는 함수를 정의하고 호출하여 코드의 재사용성을 높일 수 있습니다.

```c
// 함수 선언
int add(int x, int y) {
    return x + y;
}

int main() {
    int result = add(3, 4);  // 함수 호출
    printf("결과: %d\n", result);
    return 0;
}
```

### 11. **구조체 (Structures)**
구조체는 여러 데이터 타입을 하나의 단위로 묶을 수 있습니다.

```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"John", 25};
    printf("이름: %s, 나이: %d\n", p1.name, p1.age);
    return 0;
}
```

### 12. **파일 입출력 (File I/O)**
C에서는 파일을 열고, 읽고, 쓸 수 있습니다.

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w");  // 파일 열기 (쓰기 모드)
    if (file) {
        fprintf(file, "Hello, File!\n");  // 파일에 쓰기
        fclose(file);  // 파일 닫기
    }
    return 0;
}
```

### 13. **메모리 관리 (Memory Management)**
C에서는 동적 메모리 할당을 위해 `malloc`, `calloc`, `realloc` 등을 사용하고, 할당된 메모리는 `free`로 해제합니다.

```c
int *p = (int *)malloc(sizeof(int) * 5);  // 5개의 정수 크기만큼 메모리 할당
if (p != NULL) {
    p[0] = 10;  // 메모리 사용
    free(p);     // 메모리 해제
}
```

이 외에도 C 언어에는 다양한 기능과 문법이 있지만, 위에서 다룬 주요한 내용들이 기본적인 C 프로그램을 작성하는 데에 필요한 핵심 요소들입니다. 추가적으로 궁금한 내용이 있으면 더 설명드릴 수 있습니다!