## 개요
* issue, pull request 등에서 코드 검토를 하면서 나온 사항들을 정리하는 문서


## underscore 활용
```_.each```는 두가지 활용 방법이 있습니다.  
1. ```_.each(arr, function (item, index) { ... })```  
2. ```_.each(obj, function (value, key) { ... })```  


## 기타
문제 여지가 있는 코드에는 TODO 주석을 달아주는 것이 좋습니다.  
ex)  
```js
// TODO: 용도를 생각할때 queue라는 이름이 맞는가?
this._queue = [];
```

## 함수 작성
경우에 따라서 결과를 return 하는 구문은 하나로 통일하는게 좋습니다.  
<table>
	<tr>
		<th>변경 전</th>
		<td>
<pre>
function calcRst (data) {
	if (...) {
		return rst;
	}
	else if (...) {
		return rst;
	}

	return null;
}
</pre>
		</td>
	</tr>
	<tr>
		<th>변경 후</th>
		<td>
<pre>
function calcRst (data) {
	var rst = null;
	if (...) {
		rst = ...;
	}
	else if (...) {
		rst = ...;
	}

	return rst;
}
</pre>
		</td>
	</tr>
</table>


## 디버깅
linux 명령어 중 grep 명령어 활용  
```$> grep -r <문자열> <찾을 폴더 경로>```  
