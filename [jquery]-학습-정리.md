* 2014년 7월 11일에 학습 리뷰한 내용으로 정리된 jquery 학습 문서 입니다.


### Jquery란
1. 엘리먼트를 선택하는 강력한 방법과
2. 선택된 엘리먼트들을 효율적으로 제어할 수 있는 다양한 수단을 제공하는
3. 자바스크립트 라이브러리

### wrapper
 * jQuery(엘리먼트 오브젝트 | css 스타일 선택자)
   * JQuery -> $로 사용이 가능합니다.
   * JQuery와 $에 해당하는 부분이 wrapper이다.
   * jquery메소드는 jquery wrapper만 접근이 가능하다.

### selector
 * 엘리먼트를 식별, 추출한다.
 * 다양한 접근 방법이 있습니다. 자세한 내용은 api를 참조 하세요
   * http://api.jquery.com/category/selectors/
 * 기본 접근법
   * class 선택자 
     * $('#jquery')
   * id 선택자 
     * $('.jquery')
   * 엘리먼트 선택자
     * $('input')
   * 다중 선택자
     * $('#jquery,#MYSQL')
 * filter
  * $('list li:eq(2)')
 * 속성
  * $('[attr='find']')
 * form
  * $('[type='text']')


### event
 * 이벤트가 발생 했을때 의도한 처리를 하기 위해 이벤트 핸들러에 처리 함수를 대응한다.
 * bind 이벤트 발생 / unbind 이벤트 제거 /  tirigger 강제 실행
 * 다양한 event함수들이 있습니다.
   * http://api.jquery.com/category/events/
   * jQuery 1.7에서 .bind(), .live(), .delegate()가 .on()으로 통합되었고 1.9에서부터는 .live()가 없어졌습니다.
 

### manipulation
 * 조작
 * 선택된 요소를 제거 또는 새로운 요소를 동적으로 추가하는 등의 작업을 통해서 화면을 변경, 조작할 수 있다. 
 * 몇가지의 메소드 
   * .append() - 선택한 엘리먼트의 뒤에 자식요소로 추가한다.
   * .preapent() - 선택한 엘리먼트의 앞에 자식 요소로 추가된다.
   * .after() - 형제 요소로 엘리먼트 뒤에 추가된다.
   * .before() - 형제 요소로 해당 엘리먼트 앞에 추가된다.
   * .wrap() - 해당 엘리먼트를 감싼다.
   * .val() - 선택한 엘리먼트의 값을 가져올 수 있다. 
 * api
  * http://api.jquery.com/category/manipulation/

### traversing
 * 탐색
 * 개체들의 집합에서 다시금 특정 개체를 찾거나, 필터 하거나, 추가하는 등의 작업
 * 접근하고자 하는 엘리먼트의 위치로 접근을 할 수가 있다. 
 * 몇가지의 메소드
   * children() - 자식 엘리먼트를 선택한다
   * parent() - 부모 엘리먼트를 선택한다.
   * closet(selector) - 가장 가까운 selector 조상 엘리먼트를 탐색한다.
   * eq(index) - 현제 엘리먼트 셋에서 index에 해당하는 엘리먼트를 선택한다.
   * first() - 현재 엘리먼트셋 중 첫번째 엘리먼트를 선택한다.
   * last() - 현재 엘리먼트셋 중 첫번째 엘리먼트를 선택한다.
   * prev() - 각각의 엘리먼트에 대한 이전 형제 엘리먼트를 선택한다.
   * next() - 각각의 엘리먼트에 대한 다음 형제 엘리먼트를 선택한다.
 * api
   * http://api.jquery.com/category/traversing/

### jquery ppt(slider share)
 * http://www.slideshare.net/1Marc/jquery-essentials

### jquery 학습 사이트
 * https://opentutorials.org/course/53/45 (예제 사이트 참고)
 * http://taeyo.net/columns/List.aspx?SEQ=29&IDX=3
 * http://try.jquery.com/levels/1/sections/1