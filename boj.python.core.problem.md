# `boj.python.core.problem`

`problem.py`에서는 문제에 데이터를 다루기 위한 인터페이스를 제공합니다.


## interface `Document`

### IDL Definition
```
interface Document {
    HTMLElement desc;
    HTMLElement input;
    HTMLElement output;
    HTMLElement hint;
}
```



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



## interface `Problem`

`Problem` 객체는 [백준 온라인 저지](https://www.acmicpc.net)의 문제 정보를 저장하기 위해 사용됩니다. 간단히 문제 번호를 입력하여 [acmicpc.net](https://www.acmicpc.net)으로부터 문제 정보를 얻을 수 있습니다.

### IDL Definition

```
interface Problem {
    readonly attribute int number;
    readonly attribute str title;
    readonly attribute Document document;
    attribute Rule rule;

    None save(str path);
    None load(str path);
}
```

### Properties

#### `number`

> 문제마다 부여된 고유한 번호입니다.

#### `document`

> 백준 문제 페이지에서 얻을 수 있는 문제 설명이 기록된 `Document` 객체입니다.

#### `rule`

> 이 문제의 채점에 필요한 정보를 담고있는 `Rule` 객체 입니다.

### Methods

#### `save()`

> 문제 정보를 주어진 경로에 저장합니다.
>
> 저장되는 형태는 다음과 같습니다.
>
> ```
> path/
> ├─ info.json
> │  ├─ number
> │  └─ title
> │
> ├─ rule.json
> │  ├─ judge_method
> │  ├─ time_limit
> │  └─ memory_limit
> │
> ├─ document/
> │  ├─ desc.html
> │  ├─ input.html
> │  ├─ output.html
> │  └─ hint.html
> │
> └─ data/
>    ├─ sample-1.in
>    ├─ sample-1.out
>    ├─ sample-2.in
>    └─ sample-2.out
> ```

##### Args:

> *   path: 문제 정보를 저장할 경로입니다.


