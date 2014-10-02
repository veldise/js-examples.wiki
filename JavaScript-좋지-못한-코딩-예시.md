## arg
```js
var myMethod = function (arg) {
	// body...
};
```

arguments 변수명을 arg 등의 모호한 이름으로 작성하면  
가독성이 떨어지게 됩니다.  

## ==
이중 등호 연산자(==)는 사용하지 말아야 합니다.  
```undefined === null // false``` 이지만  
==는 강제 타입 변환이 포함된 동작이므로 성능에도 영향을 줍니다.  
(참고: http://bonsaiden.github.io/JavaScript-Garden/ko/#types.equality)  

## 삼항연산자
삼항 연산자를 사용할 때에는 명시적으로 소괄호를 넣어주는 것이 안전합니다.  
```var idName = (el.id) ? ('#' + el.id) : '';```  

## 변수 선언
한 글자 변수의 선언은 지양해야 합니다.  
ex) ```var s = 'hello';```  
이는 가독성을 해칠뿐만 아니라 code editor로 수정할 때에도 불편함을 줍니다.  


## 'use strict';
```'use strict';```는 함수 스코프 안에서 사용해야 의미가 있습니다.  
Node.js(CommonJS)에서는 파일 하나하나를 함수로 감싸므로 그냥 파일 맨 위에 기술해도 되지만,  
그렇지 않은 경우에는 주의해야 합니다.  
  
ex) 잘못된 사용  
```js
'use strict';

define([
	'angular'
], function () {
	// ...
});
```
ex) 올바른 사용  
```js
define([
	'angular'
], function () {
	'use strict';

	// ...
});
```

