## 개요
* issue, pull request 등에서 코드 검토를 하면서 나온 사항들을 정리하는 문서

## 조건절
JavaScript의 조건문에서 다음은 모두 false로 처리됩니다.
* ```false```
* ```null```
* ```undefined```
* ```0```
* ```''```(empty string)


## underscore 활용
```_.each```는 두가지 활용 방법이 있습니다.  
1. ```_.each(arr, function (item, index) { ... })```  
2. ```_.each(obj, function (value, key) { ... })```  

## 함수 작성
### arguments
함수에 지정하는 인자(arguments)는
* 변수 타입이 value인 경우 값의 복사가,
* 변수 타입이 object인 경우 값의 주소를 전달합니다.
  
타입이 value인 경우: String, Number, ...  
타입이 object인 경우: Object, Function, Date, ...  
  
**따라서 object인 경우에는 함수 내에서 property를 수정하지 않는게 좋습니다.**  


### return 구문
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


## AngluarJS
### $scope
#### $watch
$scope.$watch는 해당 변수의 값을 loop에서 계속 주시하면서  
값이 변경되었을 경우 지정한 listener 함수를 호출하는 메서드입니다.  

#### $on
Node.js의 ```EventEmitter```의 경우에는 ```on```과 함께 ```once```라는 메서드를 지원하여  
지정한 리스너 함수가 한 번만 실행되도록 해줍니다.  
다만 이것은 AngularJS에는 없으므로 ([$rootScope.Scope](https://docs.angularjs.org/api/ng/type/$rootScope.Scope) 참고)  
이벤트 발생시 바로 listener를 제거해주면 됩니다.  

```$on```으로 등록한 listener를 제거하는 방법은 다음과 같습니다.  
```
var removeListener = scope.$on('some-event', function(event) { ... });
...
removeListener();
```
(참고: https://groups.google.com/forum/#!topic/angular/QUQWO3vd-Cw)  
  
다만 ```$scope.$on('destory')``` 의 경우에는 scope가 파괴될 때 발생하는 이벤트이므로  
두 번 호출될 거라 생각되지 않습니다.  


## 기타
문제 여지가 있는 코드에는 TODO 주석을 달아주는 것이 좋습니다.  
ex)  
```js
// TODO: 용도를 생각할때 queue라는 이름이 맞는가?
this._queue = [];
```
