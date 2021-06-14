# interface `Crawler`

```
interface Crawler {
	str get(String url);
}
```

## Methods

### `get()`

> `url`로 부터 HTML문서를 불러옵니다.
> 
> REST api의 'GET' 메소드를 사용하며, 받아온 HTML은 문자열의 형태로 반환됩니다.

#### Args:

> *   url: HTML문서를 불러올 url 주소입니다.

#### Returns:

> HTML문서를 반환합니다.

