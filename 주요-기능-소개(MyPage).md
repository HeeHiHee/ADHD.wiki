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


#### ✔ 배송지 관리 
- 카카오 주소 API 서비스를 활용해 사용자 배송 주소를 입력 받음
- 사용자가 배송지를 여러 개 등록, 수정, 삭제 가능
- 기본 배송지 여부를 통해 해당 사용자의 기본 배송지 관리

#### ⌨CODE
<details>
<summary>DeliveryController.java</summary>


```java
@RestController
@RequestMapping("/api/delivery")
@Api(tags = "상품 배송 컨트롤러")
public class DeliveryController extends HttpServlet {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private DeliveryService dService;
	
	// 유저 아이디에 해당하는 배송지 리스트 추출
	@ApiOperation("유저 아이디에 해당하는 배송지 리스트 추출")
	@GetMapping("/deliveryList/{id}")
	public ResponseEntity<List<DeliveryAddress>> deliveryList1(@PathVariable String id){
		List<DeliveryAddress> deliveryList = dService.getDeliveryAddress(id);
		return new ResponseEntity<List<DeliveryAddress>>(deliveryList,HttpStatus.OK);		
	}
	
	// 배송지 아이디에 해당하는 배송지 하나만 추출
	@ApiOperation("배송 아이디에 해당하는 배송지 하나만 추출")
	@GetMapping("/deliveryOne/{id}")
	public ResponseEntity<DeliveryAddress> productList2(@PathVariable int id){
		DeliveryAddress delivery = dService.getDeliveryAddressOne(id);
		return new ResponseEntity<DeliveryAddress>(delivery, HttpStatus.OK);		
	}	
	
	// 배송지 등록
	@ApiOperation("배송지 등록")
	@PostMapping("/deliveryList")
	public ResponseEntity<DeliveryAddress> doDeliveryWrite(@RequestBody DeliveryAddress deliveryAddress){
		dService.writeDeliveryAddress(deliveryAddress);
		return new ResponseEntity<DeliveryAddress>(deliveryAddress, HttpStatus.OK);
	}
	
	// 배송지 수정
	@ApiOperation("배송 아이디에 해당하는 배송지 수정")
	@PostMapping("/deliveryList/update")
	public ResponseEntity<Void> DeliveryUpdate(@RequestBody DeliveryAddress deliveryAddress){
		dService.updateDeliveryAddress(deliveryAddress);
		return new ResponseEntity<Void>(HttpStatus.OK);
	}
	
	// 배송지 아이디에 해당하는 배송지 삭제
	@ApiOperation("배송지 아이디에 해당하는 배송지 삭제")
	@DeleteMapping("/deliveryList/{id}")
	public ResponseEntity<Void> DeliveryRemove(@PathVariable int id){
		dService.removeDelivery(id);
		return new ResponseEntity<Void>(HttpStatus.OK);
	}
	
	
	
	

}

```


</details>
<details>
<summary>DeliveryServiceImpl.java</summary>


```java
@Service
public class DeliveryServiceImpl implements DeliveryService {
	
	// 의존성 주입
	@Autowired
	private DeliveryDao dao;
	
	// 배송 리스트 조회
	@Override
	public List<DeliveryAddress> getDeliveryAddress(String id) {
		return dao.getDeliveryAddress(id);
	}
	
	// 배송지 하나만 조회
	@Override
	public DeliveryAddress getDeliveryAddressOne(int id) {
		return dao.getDeliveryAddressOne(id);
	}
	
	// 배송지 등록
	@Override
	public void writeDeliveryAddress(DeliveryAddress deliveryAddress) {
		dao.writeDeliveryAddress(deliveryAddress);		
	}

	// 배송지 수정
	@Override
	public void updateDeliveryAddress(DeliveryAddress deliveryAddress) {
		dao.updateDeliveryAddress(deliveryAddress);		
	}
	
	// 배송지 삭제
	@Override
	public void removeDelivery(int id) {
		dao.removeDelivery(id);		
	} 	

}
```


</details>
<details>
<summary>deliveryMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.DeliveryDao">

	<!-- 유저 아이디에 해당하는 배송 리스트 조회 -->
	<select id="getDeliveryAddress" parameterType="String">
		SELECT *
		FROM DeliveryAddress
		WHERE userId = #{userId}
	</select>
	
	<!-- 배송 아이디에 해당하는 배송지 하나만 조회 -->
	<select id="getDeliveryAddressOne" parameterType="int">
		SELECT *
		FROM DeliveryAddress
		WHERE deliveryAddressId = #{deliveryAddressId}
	</select>
	
	<!-- 배송지 등록 -->
	<insert id="writeDeliveryAddress" parameterType="DeliveryAddress">
		INSERT INTO DeliveryAddress
		VALUES
		(0, #{userId}, #{deliveryName}, #{receiverName}, #{receiverPhone}, #{additionalPhone}, #{deliveryAddress1}, #{deliveryAddress2}, #{deliveryMemo}, #{defaultAddress})
	</insert>
	
	<!-- 배송지 수정 -->
	<update id="updateDeliveryAddress" parameterType="DeliveryAddress">
		UPDATE DeliveryAddress
		SET receiverName = #{receiverName}, receiverPhone = #{receiverPhone}, additionalPhone = #{additionalPhone}, deliveryAddress1 = #{deliveryAddress1}, deliveryAddress2 = #{deliveryAddress2}, deliveryMemo = #{deliveryMemo}, defaultAddress = #{defaultAddress}
		WHERE deliveryAddressId = #{deliveryAddressId}
	</update>
	
	<!-- 배송지 삭제 -->
	<delete id="removeDelivery" parameterType="int">
		DELETE FROM DeliveryAddress
		WHERE deliveryAddressId = #{deliveryAddressId}
	</delete>

	
</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 배송지 관리 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/5b1892a2-3ba6-4bdc-97c7-0aac472653ea" width="700" height="370">


- 배송지 등록 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/ebe659e5-4b57-460d-a905-523d0c9623bd" width="700" height="370">

- 배송지 등록 완료 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/4f0ce106-1f70-4894-baac-0548f052915b" width="700" height="370">


</details>

-----------------------------------------------