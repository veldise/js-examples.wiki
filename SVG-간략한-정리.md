http://www.w3schools.com/svg/default.asp

*사용하기 위해서 브라우저가 지원을 해주어야 하지만, 웹표준으로 거의다 지원해준다.
*3d에는 어울리지 않는다.
*svg파일은 xml파일이다.
*그리는 객체가 많아지면 느려진다.


<svg width=" " height =" " > </svg> <- 옆의 넓이, 높이로 그림이 잘리진 않으나, 밑에 나오는 글씨가
이 크기에 의해 위로 올라 들어온다.(테스트 완료)
<rect width="300" height="100" style="fill:yellow;stroke-width:3;stroke:rgb(0,0,0)"/>
결과

사각형
  <rect width="300" height="100" style="fill:rgb(0,0,255);stroke-width:3;stroke:rgb(0,0,0)" />

원
<circle cx = "170" cy="150" r="140" stroke="black" fill="green" stroke-width="30"/>
아래와 같이 해도 된다.
<circle cx = "170" cy="150" r="140" style="stroke:red;fill:green;stroke-width:2"/>

다른 것들도 비슷하게 쓴다.
필터를 사용하는 방법
1. 사용할 필터를 정의한다.
  <defs>
    <filter id="f1" x="0" y="0" width="200%" height="200%">
      <feOffset result="offOut" in="SourceGraphic" dx="20" dy="20" />
      <feGaussianBlur result="blurOut" in="offOut" stdDeviation="10" />
      <feBlend in="SourceGraphic" in2="blurOut" mode="normal" />
    </filter>
  </defs>

2.  <ellipse cx="200" cy="80" rx="100" ry="50" style="fill:yellow;stroke:green;stroke-width:5"  filter="url(#f1)"/>
처럼 해당 필터효과가 필요한 도형(? DOM? tag?)에 속성으로 filter를 넣어주는데 아이디를 url로 감싸서 넣어줘야 한다. filter="#f1"으로 해봤는데 적용되지 않는다.
파일을 넣는 방법도 여러가지가 있으나,
•<img src="your.svg"/>
•<object data="your.svg"/>
•<iframe src="your.svg"/>
•<embed src="your.svg"/>
  div(style="background-image:url(images/Testa.svg)")

iframe은 IE에서 자동으로 크기가 작아진 프레임이 나오고(설정을 안해줘서 그런 것같다.)
div은 바탕으로 깔리는 것이기 때문에 프레임은 없지만, 크기가 최소로 되고 바탕으로서 반복되는 것을 볼 수 있다.
Raphael js 사용법

     var paper = new Raphael( document .getElementById ( 'canvas_container' ), 500 , 500 );
    var circle = paper .circle ( 100, 100, 80);
그냥 svg에 들어가듯이 path 데이터를 넣어주면 된다.
  var tetronimo = paper .path ( "M 250 250 l 0 -50 l -50 0 l 0 -50 l -50 0 l 0 50 l -50 0 l 0 50 z");

스타일 속성 바꾸는 방법
tetronimo . attr({ fill : '#9cf' , stroke : '#ddd' , 'stroke-width' : 10 });
스타일 속성에 로테이션을 주었는데, 제대로 동작을 하지 않았다.
레퍼런스를 찾아보니까 attr에 rotation은 없었다. 아마도 버전이 바뀌면서
튜토리얼과 달라진 것같다.

해결방법
   tetronimo . attr(
        {
            gradient : '90-#255c7a-#53a0c1' ,
            stroke : "#3b1212" ,
            'stroke-width' : 30 ,
            'transform' : "r15" ,
            'stroke-linejoin' : 'round'

        });
처럼 transform을 받는 것으로 바뀌였다.

에니메이션에 첫번째는 attr를 받는데 여기서도 마찬가지고 transform이다.
  tetronimo . animate({ 'transform': "r-55t10 50" ,}, 2000 , 'bounce' );

패쓰로 이루어져 있는 그림은 그 패쓰를 교체하는 에니메이션을 작성할 수 있다.
    tetronimo . animate({
        path : "M 250 250 l 0 -50 l -50 0 l 0 -50 l -100 0 l 0 50 l 50 0 l 0 50 z"
    }, 5000 , 'elastic' );
그런데 패쓰 다시 그려야하기 때문인지 몰라도 닫혀있던 외각선이 다시 열린다음 에니메이션
후에 다시 닫히는 것을 볼 수 있다.(해결법은?)
elastic, bounce
elastic는 탄성이 있는 느낌, bounce는 통통 거리는 느낌이다.

text . attr({ opacity : 0 , 'font-size' : 30 }). toBack ();

다른 API와 마찬가지로 이벤트 핸들러 걸 수 있다.
circ.node.onmouseover = function() {
    this.style.cursor = 'pointer';
}

만약 원 같은 도형이 fill이 안되어 있다면, 정말 원(원을 구성하는 라인)을 선택해야 해당 이벤트가 발생한다.
그러나 fill이 되어있다면 fill된 부분까지 원으로 생각되어 내부를 지나가거나 선택해도 원의 해당 이벤트가 발생한다.
자바스크립트에서 함수를 함수안에 선언할 때 스코프 문제가 어떻게 되는지 명확히 할 필요가 있다. 다른 언어에서
허용을 하지 않는 부분으로 괜찮을까?
많은 경우 path로 이뤄지기 때문에 영문자가 무엇을 의미하는 제대로 알고 있어야 한다.
대문자는 절대위치, 소문자는 상대위치이다.

•M = moveto
•L = lineto
•H = horizontal lineto
•V = vertical lineto
•C = curveto
•S = smooth curveto
•Q = quadratic Bézier curve
•T = smooth quadratic Bézier curveto
•A = elliptical Arc
•Z = closepath

Note: All of the commands above can also be expressed with lower letters. Capital letters means absolutely positioned, lower cases means relatively positioned.

