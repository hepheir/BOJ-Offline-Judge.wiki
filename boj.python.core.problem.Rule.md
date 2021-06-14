## interface `Rule`

문제 풀이 규칙에 관련된 인터페이스입니다.

### IDL Definition

```
interface Rule {
    // Definition Group JudgeMethod
    DEFAULT = 1;
    SPECIAL_JUDGE = 2;

    attribute int judge_method;
    attribute float time_limit;
    attribute float memory_limit;
}
```

### Definition Group `JudgeMethod`

채점 방식을 나타내기 위해 정의된 값 입니다.

*   `DEFAULT`

    > 백준의 기본 채점방식을 사용합니다.
    > 이 경우 준비된 입력에 대해 올바른 출력을 하는지만 검사합니다.

*   `SPECIAL_JUDGE`

    > 스페셜 저지 채점 방식을 사용합니다.
    > 이 경우 준비된 별도의 채점기를 사용합니다. (아직은 미지원)

### Properties

#### `judge_method`

> 이 문제를 채점하는데 사용할 방법입니다.
> 기본값은 `DEFAULT` 입니다.

#### `time_limit`

> 이 문제에 주어진 시간 제한입니다. 단위는 '초'입니다.

#### `memory_limit`

> 이 문제에 주어진 메모리 제한입니다. 단위는 'MB'를 사용합니다.

