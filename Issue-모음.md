- JS는 웬만하면 body 끝태그 바로 위에 작성해주는 것이 좋다. `<th:block layout:fragment="script"></th:block>`
  - 마찬가지로, html 끝태그 위에 작성해줌으로써 관리한다.

![image](https://github.com/yuuzinn/BoardPR/assets/119172260/6534afdc-6d2a-4e6e-9221-5ccda4c8a61f)


- Thymeleaf Security에서 지원해주는 sec 문법은 그냥 작성하는 것이 아닌, 앞에 th: 를 붙여주는 게 더 깔끔한 코드가 된다.(sec:...)
  - `th:sec:authorize="isAuthenticated"` 권한자를 선택하는데, String 작성란에는 메서드를 작성하는 게 아니다.
  - if문에서 작성했던 `#authorization`에서 로그인한 유저를 알아내기 위해 `.getAuthentication().getName()`을 사용하면, 사용자의 이름을 알아낼 수 있다. 그 밖에 다른 메서드들이 존재하니 Principal 인터페이스를 찾아보면 좋다.

![image](https://github.com/yuuzinn/BoardPR/assets/119172260/1c230733-e81e-4620-a69f-3fc7990be2e2)
