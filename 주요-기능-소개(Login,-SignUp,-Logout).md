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

	// 유저아이디에 해당하는 유저 조회
	@ApiOperation("유저아이디에 해당하는 유저 조회")
	@GetMapping("/{id}")
	public ResponseEntity<User> selectList(@PathVariable String id) {
		User user = userService.getUserOne(id);

		return new ResponseEntity<User>(user, HttpStatus.OK);
	}

	// 유저 정보 수정하기
	@ApiOperation("유저 정보 수정하기")
	@PutMapping("/mypage/userInfo")
	public ResponseEntity<Map<String, Object>> doUpdate(@RequestBody User user) {

		Map<String, Object> result = new HashMap<String, Object>();
		HttpStatus status = null;
		
		User dbUser1 = userService.getUserOne(user.getUserId());
		User dbUser2 = userService.getUserNick(user.getUserNickname());
		
		// 수정하는 사람의 아이디로 db에 있는 닉네임을 가져와서 같은지 확인
		if (user.getUserNickname().equals(dbUser1.getUserNickname())) {
			// 닉네임이 같다면 성공
			userService.updateUser(user);
			result.put("message", SUCCESS);
			status = HttpStatus.ACCEPTED;
		} else {
			// 다르면 db에 해당 닉네임이 있는지 확인
			if (dbUser2 == null) {
				userService.updateUser(user);
				result.put("message", SUCCESS);
				status = HttpStatus.ACCEPTED;
			}
			// 닉네임이 겹칠때
			else {
				result.put("message", 1);
				status = HttpStatus.INTERNAL_SERVER_ERROR;
			}
		}
		return new ResponseEntity<Map<String, Object>>(result, status);
	}

	// 유저 탈퇴
	@ApiOperation("유저 탈퇴")
	@PutMapping("/usercancel/{id}")
	public ResponseEntity<Void> UserCancel(@PathVariable String id) {
		userService.UserCancel(id);
		return new ResponseEntity<Void>(HttpStatus.OK);
	}

	// 유저 정지
	@ApiOperation("유저 정지")
	@PutMapping("/userban/{id}")
	public ResponseEntity<Void> UserBan(@PathVariable String id) {
		userService.UserBan(id);
		return new ResponseEntity<Void>(HttpStatus.OK);
	}

}
```


</details>
<details>
<summary>UserServiceImpl.java</summary>


```java
@Service
public class UserServiceImpl implements UserService {

	@Autowired
	private UserDao userDao;
	
	// 회원가입
	@Override
	public void signup(User user) {
		userDao.signup(user);
	}

	// 로그인
	@Override
	public User login(String id) {
		return userDao.getUserOne(id);
	}
}
```


</details>
<details>
<summary>userMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.UserDao">

	<insert id="signup" parameterType="User">
		INSERT INTO User
		VALUES
		(#{userId}, #{userPw}, #{userName}, #{userPhone}, #{userEmail}, #{userNickname}, false, 'Y')
	</insert>
	
	<select id="getUserOne" parameterType="String" resultType="User">
		SELECT * 
		FROM User
		WHERE userId = #{userId};
	</select>
	
	<!-- 유저 닉네임 조회 -->
	<select id="getUserNick" parameterType="String" resultType="User">
		SELECT * 
		FROM User
		WHERE userNickname = #{userNickname};
	</select>
</mapper>
```


</details>


---


#### ✔회원가입 
- 회원가입 시 사용자가 입력한 ID와 닉네임이 현재 DB에 있는지 확인 후 중복되지 않으면 회원가입 성공
- 주소 API를 사용해 사용자의 배송지 등록 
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
}
```


</details>
<details>
<summary>UserServiceImpl.java</summary>


```java
@Service
public class UserServiceImpl implements UserService {

	@Autowired
	private UserDao userDao;
	
	// 회원가입
	@Override
	public void signup(User user) {
		userDao.signup(user);
	}

	// 유저 한 명 조회
	@Override
	public User getUserOne(String id) {
		return userDao.getUserOne(id);
	}
	
	// 닉네임에 맞는 유저 조회
	@Override
	public User getUserNick(String nick) {
		return userDao.getUserNick(nick);
	}
}
```


</details>
<details>
<summary>userMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.UserDao">

	<insert id="signup" parameterType="User">
		INSERT INTO User
		VALUES
		(#{userId}, #{userPw}, #{userName}, #{userPhone}, #{userEmail}, #{userNickname}, false, 'Y')
	</insert>
	
	<select id="getUserOne" parameterType="String" resultType="User">
		SELECT * 
		FROM User
		WHERE userId = #{userId};
	</select>
	
	<!-- 유저 닉네임 조회 -->
	<select id="getUserNick" parameterType="String" resultType="User">
		SELECT * 
		FROM User
		WHERE userNickname = #{userNickname};
	</select>
</mapper>
```


</details>