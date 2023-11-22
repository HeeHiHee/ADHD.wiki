## 📌 주요 기능
#### ✔ 회원 정보 
- 회원정보 수정 시 회원ID와 이름은 변경불가
- 닉네임 변경 시 중복 확인
- 회원 탈퇴 시 DB에서 지워지지않고, UserStatus 칼럼이 C로 변경되어 탈퇴회원임을 표시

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

	// UserService 라고 하는 친구를 주입
	@Autowired
	private UserService userService;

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

        // 유저 정보 수정
	@Override
	public void updateUser(User user) {
		userDao.updateUser(user);		
	}
	
	// 유저 탈퇴
	@Override
	public void UserCancel(String id) {
		userDao.UserCancel(id);
		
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
	
	<!-- 유저 이름, 상태는 변경불가 -->
	<update id="updateUser" parameterType="User">
		UPDATE User
		SET userPw = #{userPw}, userPhone = #{userPhone}, userEmail = #{userEmail}, userNickname = #{userNickname}, manager = false, userStatus='Y'
		WHERE userId = #{userId};
	</update>
	
	<!-- 유저 탈퇴 -->
	<update id="UserCancel" parameterType="String">
		UPDATE User
		SET userStatus='C'
		WHERE userId = #{userId};
	</update>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- MyPage 최초 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/0cd425dc-0f3a-48bd-8656-b554afc27a47" width="700" height="370">


- 회원 정보 수정 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/a0ba0bb0-51eb-4640-a00b-f47e1b98040d" width="700" height="370">


- 회원 정보 수정 실패 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/e17b875e-1215-4335-aa90-ef126ad1d484" width="700" height="370">


- 회원 정보 수정 완료 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/305a4178-5d0c-4bc4-ac28-de6cdb1863f8" width="700" height="370">


</details>

-----------------------------------------------