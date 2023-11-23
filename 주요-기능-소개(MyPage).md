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


#### ✔ 리뷰 & 문의사항 
- 리뷰와 문의사항은 테이블 구조가 비슷해서 type 컬럼으로 구분하여 하나의 테이블로 관리
- type이 R이면 리뷰, Q이면 문의
- 내가 작성한 리뷰와 문의사항 확인, 수정, 삭제 가능
- 리뷰/문의가 삭제되면 해당 글의 관리자 댓글도 함께 삭제 처리

#### ⌨CODE
<details>
<summary>ReviewController.java</summary>


```java
@RestController
@RequestMapping("/api/review")
@Api(tags = "리뷰 컨트롤러")
public class ReviewController extends HttpServlet{
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private ReviewService rService;
	
	@Autowired
	private ManagerService mService;
	
	// 리뷰 번호에 해당하는 리뷰 삭제
	@ApiOperation("리뷰/문의 번호에 해당하는 리뷰/문의 삭제")
	@PutMapping("/{id}")
	public ResponseEntity<Void> reviewRemove(@PathVariable int id){
		rService.removeReview(id);
		mService.removeManagerComment(id);
		return new ResponseEntity<Void>(HttpStatus.OK);
	}

	// 리뷰 수정
	@ApiOperation("리뷰/문의 수정")
	@PutMapping("/update")
	public ResponseEntity<Void> reviewUpdate(@RequestBody Review review){		
		rService.updateReview(review);		
		return new ResponseEntity<Void>(HttpStatus.OK);	
	}
	
	// 리뷰 등록
	@ApiOperation("리뷰/문의 등록")
	@PostMapping("")
	public ResponseEntity<Review> ReviewWrite(@RequestBody Review review){
		rService.writeReview(review);
		return new ResponseEntity<Review>(review, HttpStatus.OK);
		
	}
	
	// 문의 리스트 조회
	@ApiOperation("문의 리스트 조회")
	@GetMapping("/questionlist")
	public ResponseEntity<List<Review>> QuestionList(){
		List<Review> questionList = rService.getQuestion();
		return new ResponseEntity<List<Review>>(questionList,HttpStatus.OK);		
	}
	
	// 상품 아이디에 해당되는 리뷰 리스트 조회
	@ApiOperation("상품 아이디에 해당되는 리뷰 리스트 조회")
	@GetMapping("/productReviewList")
	public ResponseEntity<List<Review>> ProductReviewList(int productId){
		List<Review> productReviewList = rService.getProductReview(productId);
		return new ResponseEntity<List<Review>>(productReviewList,HttpStatus.OK);		
	}
	
	// 상품 아이디에 해당되는 문의 리스트 조회
	@ApiOperation("상품 아이디에 해당되는 문의 리스트 조회")
	@GetMapping("/productQuestionList")
	public ResponseEntity<List<Review>> ProductQuestionList(int productId){
		List<Review> productQuestionList = rService.getProductQuestion(productId);
		return new ResponseEntity<List<Review>>(productQuestionList,HttpStatus.OK);		
	}
	
	// 유저 아이디에 해당되는 리뷰 리스트 조회
	@ApiOperation("유저 아이디에 해당되는 리뷰 리스트 조회")
	@GetMapping("/userReviewList")
	public ResponseEntity<List<Review>> UserReviewList(String userId){
		List<Review> userReviewList = rService.getUserReview(userId);
		return new ResponseEntity<List<Review>>(userReviewList,HttpStatus.OK);		
	}
	
	// 유저 아이디에 해당되는 문의 리스트 조회
	@ApiOperation("유저 아이디에 해당되는 문의 리스트 조회")
	@GetMapping("/userQuestionList")
	public ResponseEntity<List<Review>> UserQuestionList(String userId){
		List<Review> userQuestionList = rService.getUserQuestion(userId);
		return new ResponseEntity<List<Review>>(userQuestionList,HttpStatus.OK);		
	}
}

```


</details>
<details>
<summary>ReviewServiceImpl.java</summary>


```java
@Service
public class ReviewServiceImpl implements ReviewService {
//	private static ReviewService reviewservice = new ReviewServiceImpl();

	
	//의존성 주입
	@Autowired
	private ReviewDao dao;
		
	// 리뷰 등록
	@Override
	public void writeReview(Review review) {
		dao.writeReview(review);
	}

	// 리뷰 수정
	@Override
	public void updateReview(Review review) {
		dao.updateReview(review);
	}
	
	// 리뷰 삭제
	@Override
	public void removeReview(int id) {
		dao.removeReview(id);
	}
	
	// 상품 아이디에 해당되는 리뷰 리스트 조회
	@Override
	public List<Review> getProductReview(int productId) {
		return dao.getProductReview(productId);
	}
	
	// 상품 아이디에 해당되는 문의 리스트 조회
	@Override
	public List<Review> getProductQuestion(int productId) {
		return dao.getProductQuestion(productId);
	}

	// 유저 아이디에 해당되는 리뷰 리스트 조회
	@Override
	public List<Review> getUserReview(String userId) {
		return dao.getUserReview(userId);
	}

	// 유저 아이디에 해당되는 문의 리스트 조회
	@Override
	public List<Review> getUserQuestion(String userId) {
		return dao.getUserQuestion(userId);
	}	
}
```


</details>
<details>
<summary>reviewMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.ReviewDao">

	<!-- 게시글 등록 -->
	<insert id="writeReview" parameterType="Review">
		INSERT INTO Review
		VALUES (0, #{productId}, #{userId}, #{type}, #{reviewTitle}, now(), #{reviewContent}, #{reviewStar}, 'N')
	</insert>
	
	<!-- 게시글 삭제 -->
	<update id="removeReview" parameterType="int">
		UPDATE review
		SET reviewDelete = 'Y'
		WHERE reviewId = #{reviewId}
	</update>	

	
	<!-- 게시글 수정 -->
	<!-- 컬럼이 등록 날짜만 관리를 하고 있다. -->
	<!-- 등록날짜 / 최근 조회날짜 / 수정 날짜 .... -->
	<update id="updateReview" parameterType="Review">
		UPDATE review
		SET	productId = #{productId},
			userId = #{userId},
			type = #{type},
			reviewTitle = #{reviewTitle},
			reviewDate = now(),
			reviewContent = #{reviewContent},
			reviewStar = #{reviewStar},
			reviewDelete = 'N'
		WHERE reviewId = #{reviewId}
	</update>
	
	<!-- 상품 아이디에 해당되는 리뷰 리스트 조회 -->
	<select id="getProductReview" resultType="Review">
		SELECT *
		FROM review 
		WHERE reviewDelete ='N' AND type = 'R' AND productId = #{productId}
	</select>
	
	<!-- 상품 아이디에 해당되는 문의 리스트 조회 -->
	<select id="getProductQuestion" resultType="Review">
		SELECT *
		FROM review 
		WHERE reviewDelete ='N' AND type = 'Q' AND productId = #{productId}
	</select>
	
	<!-- 유저 아이디에 해당되는 리뷰 리스트 조회 -->
	<select id="getUserReview" resultType="Review">
		SELECT *
		FROM review 
		WHERE reviewDelete ='N' AND type = 'R' AND userId = #{userId}
	</select>
	
	<!-- 유저 아이디에 해당되는 문의 리스트 조회 -->
	<select id="getUserQuestion" resultType="Review">
		SELECT *
		FROM review 
		WHERE reviewDelete ='N' AND type = 'Q' AND userId = #{userId}
	</select>

	
</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 나의 리뷰 리스트 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/be70cd44-07b4-4cbe-831f-050f08570fc7" width="700" height="370">


- 나의 리뷰 수정 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/09f481db-679b-4fc1-8eb7-6bccadce94a8" width="700" height="370">

- 나의 문의 리스트 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/2dfb3a71-762c-46cf-afc9-9882418a39ba" width="700" height="370">


- 나의 문의 수정 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/33cb3103-3c2a-4b82-b3fd-f419afe8417d" width="700" height="370">


</details>

-----------------------------------------------


#### ✔ 찜 & 장바구니 
- 사용자가 찜한 상품들 확인, 수정 가능함
- 한 번 찜 등록한 상품들은 중복될 수 없음
- 사용자가 장바구니에 담은 상품들 확인, 수량 수정, 삭제 가능

#### ⌨ 찜 CODE
<details>
<summary>ProductHeartController.java</summary>


```java
@RestController
@RequestMapping("/api/heart")
@Api(tags = "찜 상품 컨트롤러")
public class ProductHeartController extends HttpServlet {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private HeartService hService;
	
	// 찜 상품 등록
	@ApiOperation("찜 상품 등록")
	@PostMapping("")
	public ResponseEntity<ProductHeart> heartWrite(@RequestBody ProductHeart productHeart){
		// 이미 찜 상품에 등록이 되어있는지 확인
		List<ProductHeart> DBlist = hService.getHeartList(productHeart.getUserId());
		boolean flag = false;
		for(ProductHeart sample : DBlist) {
			// 이미 찜한 상품이라면 flag가 true로 바뀜
			if(sample.getProductId() == productHeart.getProductId()) {
				flag = true;
				break;
			}
		}
		if(flag) {
			// db에 저장은 안되지만 OK
			return new ResponseEntity<>(HttpStatus.OK);
		}else {
			hService.writeHeart(productHeart);
			return new ResponseEntity<ProductHeart>(productHeart, HttpStatus.OK);
		}
		
	}
	
	// 유저 아이디에 해당하는 찜 상품 리스트
	@ApiOperation("유저 아이디에 해당하는 찜 상품 리스트")
	@GetMapping("/list/{id}")
	public ResponseEntity<List<ProductHeart>> heartList(@PathVariable String id){
		List<ProductHeart> heartList =  hService.getHeartList(id);
		return new ResponseEntity<List<ProductHeart>>(heartList, HttpStatus.OK);
	}
	
	// 찜 상품 아이디에 해당하는 찜 상품 하나만 조회
	@ApiOperation("찜 상품(heartId) 아이디에 해당하는 찜 상품 하나만 조회")
	@GetMapping("/{id}")
	public ResponseEntity<ProductHeart> heartListOne(@PathVariable int id){
		ProductHeart productHeart = hService.getProductHeartOne(id);
		return new ResponseEntity<ProductHeart>(productHeart, HttpStatus.OK);		
	}
	
	// 찜 상품 아이디에 해당하는 찜 상품 삭제
	@ApiOperation("찜 상품(heartId) 아이디에 해당하는 찜 상품 삭제")
	@DeleteMapping("/{id}")
	public ResponseEntity<Void> ProductHeartRemove(@PathVariable int id){
		hService.removeProductHeart(id);
		return new ResponseEntity<Void>(HttpStatus.OK);		
	}
}

```


</details>
<details>
<summary>HeartServiceImpl.java</summary>


```java
@Service
public class HeartServiceImpl implements HeartService {
	
	// 의존성 주입
	@Autowired
	private HeartDao dao;
	
	// 찜 상품 등록
	@Override
	public void writeHeart(ProductHeart productHeart) {
		dao.writeHeart(productHeart);
		
	}
	
	// 한 유저가 가지고 있는 찜 상품 리스트 조회
	@Override
	public List<ProductHeart> getHeartList(String id) {
		return dao.getHeartList(id);
	}
	
	// 찜 상품 하나만 조회
	@Override
	public ProductHeart getProductHeartOne(int id) {
		return dao.getProductHeartOne(id);
	}
	
	// 찜 상품 삭제
	@Override
	public void removeProductHeart(int id) {
		dao.removeProductHeart(id);
		
	}
}
```


</details>
<details>
<summary>heartMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.HeartDao">
	
	<!-- 찜 상품 등록 -->
	<insert id="writeHeart" parameterType="ProductHeart">
		INSERT INTO ProductHeart
		VALUES (0, #{userId}, #{productId});
	</insert>
	
	<!-- 한 유저가 가지고 있는 찜 상품 리스트 조회 -->
	<select id="getHeartList" parameterType="String">
		SELECT *
		FROM ProductHeart
		WHERE userId = #{userId};
	</select>
	
	<!-- 찜 상품 하나만 조회 -->
	<select id="getProductHeartOne" parameterType="int">
		SELECT *
		FROM ProductHeart
		WHERE heartId = #{heartId};
	</select>
	
	<!-- 찜 상품 삭제 -->
	<delete id="removeProductHeart" parameterType="int">
		DELETE FROM ProductHeart
		WHERE heartId = #{heartId};
	</delete>

</mapper>
```


</details>


#### ⌨ 장바구니 CODE
<details>
<summary>ProductBasketController.java</summary>


```java
@RestController
@RequestMapping("/api/basket")
@Api(tags = "장바구니 상품 컨트롤러")
public class ProductBasketController extends HttpServlet {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private BasketService bService;
	
	// 장바구니 상품 등록
	@ApiOperation("장바구니 상품 등록")
	@PostMapping("")
	public ResponseEntity<ProductShoppingBasket> basketWrite(@RequestBody ProductShoppingBasket productShoppingBasket){
		bService.writeBasket(productShoppingBasket);
		return new ResponseEntity<ProductShoppingBasket>(productShoppingBasket, HttpStatus.OK);
	}
	
	// 유저 아이디에 해당하는 장바구니 상품 리스트 조회
	@ApiOperation("유저 아이디에 해당하는 장바구니 상품 리스트 조회")
	@GetMapping("/list/{id}")
	public ResponseEntity<List<ProductShoppingBasket>> basketList(@PathVariable String id){
		List<ProductShoppingBasket> basketList =  bService.getBasketList(id);
		return new ResponseEntity<List<ProductShoppingBasket>>(basketList, HttpStatus.OK);
	}
	
	// 장바구니 상품 아이디에 해당하는 상품 하나 조회
	@ApiOperation("장바구니 상품 아이디에 해당하는 상품 하나 조회")
	@GetMapping("/{id}")
	public ResponseEntity<ProductShoppingBasket> basketListOne(@PathVariable int id){
		ProductShoppingBasket basketListOne = bService.getBasketHeartOne(id);
		return new ResponseEntity<ProductShoppingBasket>(basketListOne, HttpStatus.OK);		
	}
	
	// 장바구니 상품 아이디에 해당하는 상품 삭제
	@ApiOperation("장바구니 상품 아이디에 해당하는 상품 삭제")
	@DeleteMapping("/{id}")
	public ResponseEntity<Void> ProductBasketRemove(@PathVariable int id){
		bService.removeProductBasket(id);
		return new ResponseEntity<Void>(HttpStatus.OK);		
	}
}

```


</details>
<details>
<summary>BasketServiceImpl.java</summary>


```java
@Service
public class BasketServiceImpl implements BasketService {
	
	// 의존성 주입
	@Autowired
	private BasketDao dao;
	
	// 장바구니 상품 등록
	@Override
	public void writeBasket(ProductShoppingBasket productShoppingBasket) {
		dao.writeBasket(productShoppingBasket);
		
	}
	
	// 유저 아이디에 해당하는 장바구니 상품 리스트 조회
	@Override
	public List<ProductShoppingBasket> getBasketList(String id) {
		return dao.getBasketList(id);
	}
	
	// 장바구니 상품 아이디에 해당하는 상품 하나 조회
	@Override
	public ProductShoppingBasket getBasketHeartOne(int id) {
		return dao.getBasketHeartOne(id);
	}

	// 장바구니 상품 아이디에 해당하는 상품 삭제
	@Override
	public void removeProductBasket(int id) {
		dao.removeProductBasket(id);
	}

}
```


</details>
<details>
<summary>BasketMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.BasketDao">
	<!-- 장바구니 상품 등록 -->
	<insert id="writeBasket" parameterType="ProductShoppingBasket">
		INSERT INTO ProductShoppingBasket
		VALUES
		(0, #{userId}, #{productId}, #{productSize}, #{productOption}, #{productCnt}, #{productDetail})
	</insert>
	
	<!-- 유저 아이디에 해당하는 장바구니 상품 리스트 조회 -->
	<select id="getBasketList" parameterType="String">
		SELECT *
		FROM ProductShoppingBasket
		WHERE userId = #{userId};
	</select>
	
	<!-- 장바구니 상품 아이디에 해당하는 상품 하나 조회 -->
	<select id="getBasketHeartOne" parameterType="int">
		SELECT *
		FROM ProductShoppingBasket
		WHERE productShoppingBasketId = #{productShoppingBasketId};
	</select>
	
	<!-- 장바구니 상품 아이디에 해당하는 상품 삭제 -->
	<delete id="removeProductBasket" parameterType="int">
		DELETE FROM ProductShoppingBasket
		WHERE productShoppingBasketId = #{productShoppingBasketId};
	</delete>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 찜 상품 등록 화면 (수정해야해) 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/cbc8e372-97c4-4a31-ae4e-5b6cd9d1e223" width="700" height="370">


- 장바구니 상품 등록 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/86a3ea79-a8ec-4351-baaa-3fec9d09be01" width="700" height="370">


</details>

-----------------------------------------------


#### ✔ 주문내역 
- 사용자가 구매한 상품들 리스트 확인 가능함 

#### ⌨CODE
<details>
<summary>OrderController.java</summary>


```java
@RestController
@RequestMapping("/api/order")
@Api(tags = "주문 컨트롤러")
public class OrderController extends HttpServlet{
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private OrderService oService;

        // 유저 아이디에 맞는 주문 내역 조회
	@ApiOperation(value = "해당 유저 주문 내역 조회", notes = "유저 아이디에 맞는 주문 내역 조회")
	@GetMapping("/UserList")
	public ResponseEntity<List<ProductOrder>> OrderUserList(String userId){
		List<ProductOrder> orderUserList = oService.getOrderUserList(userId);
		return new ResponseEntity<List<ProductOrder>>(orderUserList,HttpStatus.OK);		
	}
}

```


</details>
<details>
<summary>OrderServiceImpl.java</summary>


```java
@Service
public class OrderServiceImpl implements OrderService {
	
	// 의존성 주입
	@Autowired
	private OrderDao dao;

       // 유저 아이디에 맞는 주문 내역 조회
	@Override
	public List<ProductOrder> getOrderUserList(String userId) {
		return dao.getOrderUserList(userId);
	}

}
```


</details>
<details>
<summary>orderMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.OrderDao">
        <!-- 유저 아이디에 맞는 주문 내역 조회 -->
	<select id="getOrderUserList" parameterType="String" resultType="ProductOrder">
		SELECT *
		FROM ProductOrder 
		WHERE userId = #{userId}
	</select>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 사용자 주문 목록 화면 (수정해야해)  
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/cbc8e372-97c4-4a31-ae4e-5b6cd9d1e223" width="700" height="370">


</details>

-----------------------------------------------


#### ✔ 공지사항 & 이벤트 
- 관리자가 올린 공지사항과 이벤트 게시글 확인 가능함
- 관리자만 게시글 등록, 수정, 삭제 가능함
- 공지사항과 이벤트의 테이블 구조가 유사해 noticeType 컬럼으로 구분하여 하나의 테이블로 관리함 

#### ⌨CODE
<details>
<summary>ManagerController.java</summary>


```java
@RestController
@RequestMapping("/api/manager")
@Api(tags = "관리자 컨트롤러")
public class ManagerController extends HttpServlet{
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private ManagerService mService;

        // 공지사항 전체 리스트
	@ApiOperation(value = "공지사항 전체 리스트", notes = "얘는 삭제된 공지사항은 안 뜸")
	@GetMapping("/managerNotice/List")
	public ResponseEntity<List<ManagerNotice>> managerNoticeList(){
		List<ManagerNotice> managerNoticeList = mService.getManagerNoticeList();
		return new ResponseEntity<List<ManagerNotice>>(managerNoticeList,HttpStatus.OK);		
	}
	
	// 이벤트 전체 리스트
	@ApiOperation(value = "이벤트 전체 리스트", notes = "얘는 삭제된 이벤트는 안 뜸")
	@GetMapping("/managerEvent/List")
	public ResponseEntity<List<ManagerNotice>> managerEventList(){
		List<ManagerNotice> managerEventList = mService.getManagerEventList();
		return new ResponseEntity<List<ManagerNotice>>(managerEventList,HttpStatus.OK);		
	}

        // 공지사항, 이벤트 상세조회
	@ApiOperation(value = "공지사항 상세조회", notes = "공지사항/이벤트 아이디에 해당하는 글 상세조회")
	@GetMapping("/managerNotice/{id}")
	public ResponseEntity<ManagerNotice> managerNoticeDetail(@PathVariable int id) {
		ManagerNotice managerNotice = mService.getOneManagerNotice(id);
		return new ResponseEntity<ManagerNotice>(managerNotice, HttpStatus.OK);		
	}
}

```


</details>
<details>
<summary>ManagerServiceImpl.java</summary>


```java
@Service
public class ManagerServiceImpl implements ManagerService {
	
	@Autowired
	private ManagerDao dao;

        // 공지사항 전체 리스트
	@Override
	public List<ManagerNotice> getManagerNoticeList() {
		return dao.getManagerNoticeList();
	}
	
	// 이벤트 전체 리스트
	@Override
	public List<ManagerNotice> getManagerEventList() {
		return dao.getManagerEventList();
	}	

        // 공지사항 상세
	@Override
	public ManagerNotice getOneManagerNotice(int id) {
		dao.updateViewCnt(id);
		return dao.getOneManagerNotice(id);
	}

}
```


</details>
<details>
<summary>managerMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.ManagerDao">

        <!-- 공지사항 전체 리스트 -->
	<select id="getManagerNoticeList" resultType="ManagerNotice">
		SELECT *
		FROM ManagerNotice
		WHERE noticeDelete = 'N' AND noticeType = 'N'
	</select>
	
	<!-- 이벤트 전체 리스트 -->
	<select id="getManagerEventList" resultType="ManagerNotice">
		SELECT *
		FROM ManagerNotice
		WHERE noticeDelete = 'N' AND noticeType = 'E'
	</select>

        <!-- 공지사항 상세 조회 -->
	<select id="getOneManagerNotice" resultType="ManagerNotice" parameterType="int">
		SELECT *
		FROM ManagerNotice
		WHERE noticeId = #{noticeId}
	</select>
	
	<!-- 조회수 증가 -->
	<update id="updateViewCnt" parameterType="int">
		update ManagerNotice
		set `noticeViews` = noticeViews +1  
		where noticeId = #{noticeId}
	</update>


</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 공지사항과 이벤트 목록 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/b40886db-e91a-425f-9a70-a9c08ada0284" width="700" height="370"> 



</details>