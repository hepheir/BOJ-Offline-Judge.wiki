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



### interface `HTMLElement`

```
interface HTMLElement {
	attribute str inner_HTML;
	str to_markdown();
}
```


#### Properties

##### `inner_HTML`

해당 HTML 요소 안의 내용입니다.

#### Methods

##### `to_markdown()`

해당 요소의 내용을 마크다운으로 변환하여 반환합니다.

###### Returns:

마크다운 문법으로 변환된 문서를 반환합니다.

