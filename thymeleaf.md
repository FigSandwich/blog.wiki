`

<div class="jumbotron" th:each="blogVo : ${msg}">
		<h1 class="display-4" th:text="${blogVo.name}"></h1>
		<p class="lead" th:text="${blogVo.message}"></p>
		<hr class="my-4">
		<p th:text="${blogVo.phone}"></p>
		<p class="lead">
			<a class="btn btn-primary btn-lg" href="#" role="button">수정 </a> 
			<a class="btn btn-primary btn-lg" th:href="'/delete/'+${blogVo.mno}" role="button">삭제</a>
		</p>


`