# module `boj.python.core.problem`

`problem.py`에서는 문제에 데이터를 다루기 위한 인터페이스를 제공합니다.


## interface `Document`

### IDL Definition
```
interface Document {
	str title;
	HTMLElement desc;
	HTMLElement input;
	HTMLElement output;
	HTMLElement hint;
}
```


## interface `Problem`

`Problem` 객체는 [백준 온라인 저지](https://www.acmicpc.net)의 문제 정보를 저장하기 위해 사용됩니다. 간단히 문제 번호를 입력하여 [acmicpc.net](https://www.acmicpc.net)으로부터 문제 정보를 얻을 수 있습니다.

### IDL Definition

```
interface Problem {
	readonly attribute int number;
	readonly attribute Document document;
	attribute Rule rule;

	None save(str path);
	None load(str path);
}
```

### Properties

### Methods

#### ``
##### Args:
##### Returns:
##### Raises:

