#포인터 예시

### 1. **기본 포인터 사용 예제**
```c
#include <stdio.h>

int main() {
    int num = 10;
    int *ptr = &num;  // num의 주소를 ptr에 저장
    
    printf("num의 값: %d\n", num);
    printf("ptr이 가리키는 값: %d\n", *ptr);  // ptr이 가리키는 값 출력
    
    return 0;
}
```

### 2. **포인터를 이용한 값 변경 예제**
```c
#include <stdio.h>

void modify(int *ptr) {
    *ptr = 20;  // ptr이 가리키는 값 변경
}

int main() {
    int num = 10;
    modify(&num);  // num의 주소를 전달
    printf("num의 값: %d\n", num);  // 20으로 변경된 값 출력
    return 0;
}
```

### 3. **배열과 포인터 예제**
```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int *ptr = arr;  // 배열의 첫 번째 요소의 주소를 포인터에 저장
    
    for (int i = 0; i < 5; i++) {
        printf("arr[%d] = %d\n", i, *(ptr + i));  // ptr을 이용해 배열 요소에 접근
    }
    
    return 0;
}
```

### 4. **다중 포인터 예제**
```c
#include <stdio.h>

int main() {
    int num = 10;
    int *ptr1 = &num;
    int **ptr2 = &ptr1;  // ptr2는 ptr1을 가리키는 포인터
    
    printf("num의 값: %d\n", num);
    printf("ptr1이 가리키는 값: %d\n", *ptr1);
    printf("ptr2가 가리키는 값: %d\n", **ptr2);  // 두 번 역참조하여 num의 값 출력
    
    return 0;
}
```

### 5. **동적 메모리 할당 예제**
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr = (int *)malloc(sizeof(int));  // 동적으로 메모리 할당
    
    if (ptr == NULL) {
        printf("메모리 할당 실패\n");
        return 1;
    }
    
    *ptr = 10;  // 할당된 메모리에 값 저장
    printf("동적 메모리에 저장된 값: %d\n", *ptr);
    
    free(ptr);  // 동적 메모리 해제
    
    return 0;
}
```

### 6. **포인터 배열 예제**
```c
#include <stdio.h>

int main() {
    int num1 = 10, num2 = 20, num3 = 30;
    int *arr[] = {&num1, &num2, &num3};  // 포인터 배열
    
    for (int i = 0; i < 3; i++) {
        printf("arr[%d]이 가리키는 값: %d\n", i, *arr[i]);
    }
    
    return 0;
}
```

### 7. **포인터와 문자열 예제**
```c
#include <stdio.h>

int main() {
    char str[] = "Hello, World!";
    char *ptr = str;  // 문자열의 첫 번째 문자를 가리키는 포인터
    
    while (*ptr != '\0') {  // 문자열 끝에 도달할 때까지
        printf("%c", *ptr);
        ptr++;
    }
    
    printf("\n");
    
    return 0;
}
```

### 8. **포인터를 이용한 함수 반환 예제**
```c
#include <stdio.h>

int* getArray() {
    static int arr[] = {1, 2, 3, 4, 5};
    return arr;  // 배열의 첫 번째 요소 주소 반환
}

int main() {
    int *arr = getArray();
    
    for (int i = 0; i < 5; i++) {
        printf("arr[%d] = %d\n", i, *(arr + i));
    }
    
    return 0;
}
```

### 9. **구조체와 포인터 예제**
```c
#include <stdio.h>

struct Person {
    char name[20];
    int age;
};

int main() {
    struct Person p = {"John", 25};
    struct Person *ptr = &p;  // 구조체 포인터
    
    printf("이름: %s\n", ptr->name);
    printf("나이: %d\n", ptr->age);
    
    return 0;
}
```

### 10. **포인터를 이용한 이중 포인터로 함수 매개변수 수정 예제**
```c
#include <stdio.h>

void modifyValue(int **ptr) {
    **ptr = 50;  // 이중 포인터를 통해 값 수정
}

int main() {
    int num = 10;
    int *ptr = &num;
    int **ptr2 = &ptr;
    
    modifyValue(ptr2);
    printf("수정된 num의 값: %d\n", num);  // 50으로 수정된 값 출력
    
    return 0;
}
```