## 📌 주요 기능
#### ✔로그인
- 로그인 시 JWT방식으로 DB에 저장된 PW를 가져와 사용자가 입력한 PW와 비교하여 값이 일치하면 로그인 허용
- 로그인 유효기간은 1시간으로 설정
- 로그인 성공 시 Interceptor를 통해 유효성 검사
#### ⌨CODE
<details>
<summary>UserController.java</summary>
```java

    @RestController
    @Api(tags = "유저 컨트롤러")
    @RequestMapping("/api/user")
    public class UserController {
	    // 응답을 편하게 하기 위해 상수로 지정
	    private static final String SUCCESS = "success";
	    private static final String FAIL = "fail";

	    @Autowired
	    private JwtUtil jwtUtil;

	    // UserService 라고 하는 친구를 주입
	    @Autowired
	    private UserService userService;

	    // 유저 등록하기(회원가입)
	    @ApiOperation("유저 등록하기(회원가입)")
	    @PostMapping("/signup")
	    public ResponseEntity<Map<String, Object>> signup(@RequestBody User user) throws UnsupportedEncodingException {
		    Map<String, Object> result = new HashMap<String, Object>();
		    HttpStatus status = null;

		    User dbUser1 = userService.getUserOne(user.getUserId());
		    User dbUser2 = userService.getUserNick(user.getUserNickname());

		    // null 값이면 id가 중복되는 게 없으므로 회원가입 성공
		    if (dbUser1 == null && dbUser2 == null) {
			    userService.signup(user);
			    result.put("message", SUCCESS);
			    status = HttpStatus.ACCEPTED;
		    } else {
			    // 아이디가 겹칠 때
			    if (dbUser1 != null) {
				    result.put("message", 1);
				    status = HttpStatus.INTERNAL_SERVER_ERROR;
			    }
			    // 닉네임이 겹칠때
			    else {
				    result.put("message", 2);
				    status = HttpStatus.INTERNAL_SERVER_ERROR;
			    }
		    }

		    return new ResponseEntity<Map<String, Object>>(result, status);
	    }

	    // 로그인
	    @ApiOperation("로그인")
	    @PostMapping("/login")
	    public ResponseEntity<Map<String, Object>> login(String id, String pw) {
		    Map<String, Object> result = new HashMap<String, Object>();

		    // User Service -> DAO -> DB //실제 유저인지 아닌지 확인 등등등....

		    HttpStatus status = null;

		    // User의 id가 Null이 아니거나 뭔가 작성이 되어있다면 로그인 성공 이라고 가정
		    try {
			    // 입력받은 유저의 아이디를 이용해 db에서 유저를 가져옴
			    User dbUser = userService.login(id);

			    // db에 저장된 유저의 비밀번호랑 입력받은 유저의 비밀번호를 비교
			    if (dbUser != null && pw.equals(dbUser.getUserPw())) {
				    // 비밀번호가 일치하면 로그인 성공
				    result.put("access_token", jwtUtil.createToken("id", id));
				    result.put("message", SUCCESS);
				    status = HttpStatus.ACCEPTED;
			    }
			    // 로그인 실패!
			    else {
				    result.put("message", FAIL);
				    status = HttpStatus.INTERNAL_SERVER_ERROR;
			    }
		    } catch (UnsupportedEncodingException e) {
			    result.put("message", FAIL);
			    status = HttpStatus.INTERNAL_SERVER_ERROR;
		    }

		    return new ResponseEntity<Map<String, Object>>(result, status);
	    }
    }

```
</details>