## 📌 주요 기능
#### ✔ 로그인
- 로그인 시 JWT방식으로 DB에 저장된 PW를 가져와 사용자가 입력한 PW와 비교하여 값이 일치하면 로그인 허용
- 로그인 유효기간은 1시간으로 설정
- 로그인 성공 시 Interceptor를 통해 유효성 검사
#### ⌨CODE
<details>
<summary>JwtUtil.java</summary>


```java
@Component
public class JwtUtil {
	
	private static final String SALT = "SSAFIT";
	private static final int Time = 1000*60*60; // 유효시간 1시간
	
	
	//1. 토큰 생성 메서드
	// JwtTest에서 만든 토큰을 자동으로 만들어주는 메서드를 만들기
	//데이터가 하나만 인자로 들어온다라고 가정하고 / 테스트에 방해가 되는 유효기간 제거
	public String createToken(String key, String value) throws UnsupportedEncodingException {
		return Jwts.builder()
				.setHeaderParam("alg", "HS256") // 알고리즘은 HS256라고 하고
				.setHeaderParam("typ", "JWT") //헤더완료, 타입은 JWT라고 하겠다.
				.claim(key, value) // 파라미터 값이 들어감, payload(내용) : key는 value라고 저장하겠다.
				.setExpiration(new Date(System.currentTimeMillis()+Time)) //페이로드 완료, 유효시간 설정(현재시간 + 3초)
				.signWith(SignatureAlgorithm.HS256, SALT.getBytes("UTF-8")) //서명완료, 암호화 알고리즘과 시크릿 키를 넣어줌
				.compact(); // String 형태로 바꿔줘서 String token으로 저장 가능
	}
	
	//2. 토큰 유효성 검사 메서드
	public void valid(String token) throws Exception {
		Jwts.parser().setSigningKey(SALT.getBytes("UTF-8")).parseClaimsJws(token);
	}
}
```


</details>
<details>
<summary>WebConfig.java</summary>


```java
@Configuration
@EnableWebMvc
public class WebConfig implements WebMvcConfigurer {
	
	@Autowired
	private JwtInterceptor jwtInterceptor;
	
	// 필드를 통해 의존성을 주입 받기 
	@Override
	public void addInterceptors(InterceptorRegistry registry) {
		registry.addInterceptor(jwtInterceptor)
		.addPathPatterns("/**") // 모든 애들이 통과되게끔
		// 경로중에 /api/login가 있다면 동작 시키지 않겠다
		.excludePathPatterns("/api/login", "/swagger-resources/**", "/swagger-ui/**", "/v2/api-docs");
	}

}
```


</details>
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
<details>
<summary>UserServiceImpl.java</summary>


```java
@Service
public class UserServiceImpl implements UserService {

	@Autowired
	private UserDao userDao;
	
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
	
	<select id="getUserOne" parameterType="String" resultType="User">
		SELECT * 
		FROM User
		WHERE userId = #{userId};
	</select>
	
</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 로그인 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/99a35be7-c2d4-4cdb-b0ef-c79ff58ff4f1" width="700" height="370">


- 로그인 전 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/64a2c831-a6c3-4791-bde5-757398c733df" width="700" height="370">

- 로그인 후 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/2dd424db-84eb-4f6f-90ac-9678378a6dc1" width="700" height="370">


</details>


---


#### ✔ 회원가입 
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


#### 🖥 Visual
<details>
<summary>Img</summary>


- 회원가입 화면  
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/e69f138f-ac2a-41ae-88e7-f4297a315b64" width="700" height="370">


- 회원가입 실패 화면  
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/6b68dcfb-60dc-4ba9-ae49-b7f02d1de765" width="700" height="370">


</details>