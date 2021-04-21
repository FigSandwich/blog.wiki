`th:each="blogVo : ${msg}"`


`th:text="${blogVo.name}"`


`<a th:href="'/msg/'+${blogVo.mno}"th:text="${blogVo.name}">`