
## 처리 순서 조정
비슷한 내용을 처리할 때 구문의 순서를 맞춰주면 가독성이 조금 더 향상됩니다.
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
if (status === 'fail' || status === 'running') {
    $scope.logdata = convertStringLog(jobData);
    $scope.graphDisabled = true;
    $scope.viewMode = 'text';
}
else if (status === 'success') {
    $scope.graphDisabled = false;
    $scope.viewMode = 'graph';

    $scope.logtree = depth_logtree(jobData.data, ['J', 'T', 'F']);
    $scope.ltreeGroup = groupByTree(depth_logtree(jobData.data, ['J', 'T', 'F']));
    $scope.logdata = convertStringLog(jobData);   
}
else {
    $scope.graphDisabled = true;
    $scope.viewMode = 'text';
    $scope.logdata = '데이터 형식이 올바르지 않습니다.';
}
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
if (status === 'fail' || status === 'running') {
    $scope.viewMode = 'text';  // viewMode, disabled 등의 상태 변환 관련 사항을 먼저 처리
    $scope.graphDisabled = true;

    $scope.logdata = convertStringLog(jobData); // 이후 데이터 처리
}
else if (status === 'success') {
    $scope.viewMode = 'graph';
    $scope.graphDisabled = false;

    $scope.logdata = convertStringLog(jobData);
    $scope.logtree = depth_logtree(jobData.data, ['J', 'T', 'F']);
    $scope.ltreeGroup = groupByTree(depth_logtree(jobData.data, ['J', 'T', 'F']));
}
else {
    $scope.viewMode = 'text';
    $scope.graphDisabled = true;

    $scope.logdata = '데이터 형식이 올바르지 않습니다.';
}
</pre>
        </td>
    </tr>
</table>


## 여러 변수 선언 정리
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
var options = this.options;
var slider = this.slider;
var elm = this.elm;

var tick = elm.find('.tick');
var tickCount = options.tick.count;
var sliderWidth = slider.width();
var sliderHeight = slider.height();
var sliderPosition = slider.position();
var sliderMargin = {};
sliderMargin.left = parseInt(slider.css('margin-left'));
sliderMargin.top = parseInt(slider.css('margin-top'));
var tickHeight = 10;
var tickWidth = 2;
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
var options = this.options,
    slider = this.slider,
    elm = this.elm;

var tick = elm.find('.tick'),
    tickCount = options.tick.count,
    tickHeight = 10,
    tickWidth = 2;

var sliderWidth = slider.width(),
    sliderHeight = slider.height(),
    sliderPosition = slider.position(),
    sliderMargin = {
        left: parseInt(slider.css('margin-left')),
        top: parseInt(slider.css('margin-top'))
    };
</pre>
        </td>
    </tr>
</table>


## join 개선
### case 1
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
var s = ["z-index: 20000001;position:absolute;top:",
        this.conf.top || '50%',
        ";left:",
        this.conf.left || '50%'].join('');
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
var s = [
   'z-index:20000001',
   'position:absolute',
   'top:' + (this.conf.top || '50%'),
   'left:' + (this.conf.left || '50%')
].join(';');
</pre>
        </td>
    </tr>
</table>

### case 2
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
return ["rgba(",
        parseInt(result[1], 16),
        ",",
        parseInt(result[2], 16),
        ",",
        parseInt(result[3], 16),
        ",0.5)"].join('');
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
return 'rgba(' + [
    parseInt(result[1], 16), // R
    parseInt(result[2], 16), // G
    parseInt(result[3], 16), // B
    '0.5' // opacity
].join(',') + ')';
</pre>
        </td>
    </tr>
</table>


## if문 3개 -> 1개
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
var checkPassword = function() {
    var isValidation = false;
    if ($scope.isChangePass) {
        if (!$scope.newPass || $scope.newPass === '') {
            return isValidation;
        }
    
        if (!$scope.checkPass || $scope.checkPass === '') {
            return isValidation;
        }
    
        if ($scope.newPass !== $scope.checkPass) {
            return isValidation;
        }
    }
    return true;
}
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
var checkPassword = function() {
    if ($scope.isChangePass) {
        var newPass = $scope.newPass,
            checkPass = $scope.checkPass;

        if (newPass === checkPass) {
            return !!(newPass);
        }
    }
    return false;
};
</pre>
        </td>
    </tr>
</table>


## 할당/반환하는 값이 Boolean일 경우
### case 1
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
value[i][selectedKey] = false;
if (value[i][valueKey] === data) {
    value[i][selectedKey] = true;
}
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
value[i][selectedKey] = (value[i][valueKey] === data);
</pre>
        </td>
    </tr>
</table>

### case 2
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
if (this.target.hasClass('spinnerTarget')) {
    return true;
}
else {
    return false;
}
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
return this.target.hasClass('spinnerTarget');
</pre>
        </td>
    </tr>
</table>


## callback 관련
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
function readTest (callback) {
    fs.readFile('test.txt', function (err, data) {
        if (err) {
            return callback(err);
        }
        callback(null, data);
    });
}
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
function readTest (callback) {
    fs.readFile('test.txt', callback);
}
</pre>
        </td>
    </tr>
</table>


## underscore 활용
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
groupInfo.accessList = [];
_.each(accessInfo, function(value) {
    groupInfo.accessList.push({ 'mode': value.mode, 'apiInfo': value.apiInfo });
});
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
groupInfo.accessList = _.map(accessInfo, function (value) {
    return _.pick(value, 'mode', 'apiInfo');
});
</pre>
        </td>
    </tr>
</table>


## Math 활용
<table>
    <tr>
        <th>변경 전</th>
        <td>
<pre>
var small = (width > height) ? height : width;
</pre>
        </td>
    </tr>
    <tr>
        <th>변경 후</th>
        <td>
<pre>
var small = Math.min(width, height);
</pre>
        </td>
    </tr>
</table>
