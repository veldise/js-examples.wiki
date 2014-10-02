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


## 할당하는 값이 Boolean일 경우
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
