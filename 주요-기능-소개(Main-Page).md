## 📌 주요 기능
#### ✔ Session 유무에 따라 Header 정보 변경
- 로그인 이전에는 Header에 로그인 / 회원가입을 보여주고, 로그인을 했을 때는 마이페이지 / 로그아웃을 띄워줌
- 로그 아웃 클릭 시 로그인 페이지로 이동

#### 🖥 Visual
<details>
<summary>Img</summary>


- 로그인 전 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/dd53ed9c-472e-411f-b064-73dcf04d9296" width="700" height="370">


- 로그인 후 화면
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/c94391fc-fae2-4857-9fbf-76daf463bd04" width="700" height="370">


</details>


--------------------------

#### ✔ Main 인기상품 리스트
- Main 페이지에서 상품 판매수량 순위에 따른 인기상품 리스트를 보여줌
- 상품 클릭 시 상품 상세 페이지로 이동

#### ⌨CODE
<details>
<summary>ProductController.java</summary>


```java
@RestController
@RequestMapping("/api/product")
@Api(tags = "상품 컨트롤러")
public class ProductController extends HttpServlet {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private ProductService pService;	
	
	// 인기상품 리스트 추출
	@ApiOperation("인기상품 리스트 추출")
	@GetMapping("/bestProducts")
	public ResponseEntity<List<Product>> productList1(){
		List<Product> productList = pService.getBestProduct();
		return new ResponseEntity<List<Product>>(productList,HttpStatus.OK);		
	} 
}

```


</details>
<details>
<summary>ProductServiceImpl.java</summary>


```java
@Service
public class ProductServiceImpl implements ProductService {
	
	// 의존성 주입
	@Autowired
	private ProductDao dao;
	
	// 인기상품 조회
	@Override
	public List<Product> getBestProduct(){
		return dao.getBestProduct();
	}

}
```


</details>
<details>
<summary>ProductMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.ProductDao">	
	
	<!-- 인기 상품 조회 -->
	<select id="getBestProduct" resultType="Product">
		SELECT productId, productName, price, productImg, regDate, orderCnt
		FROM Product
		WHERE productDelete = 'N' AND productType = 1
		ORDER BY orderCnt DESC
		LIMIT 10;
	</select>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 인기상품 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/8e98078a-92d3-45e5-b899-713c2027d2c0" width="700" height="370">


</details>

--------------------------

#### ✔ Main 최신상품 리스트
- Main 페이지에서 상품 등록일 최신순으로 최신상품 리스트를 보여줌
- 상품 클릭 시 상품 상세 페이지로 이동

#### ⌨CODE
<details>
<summary>ProductController.java</summary>


```java
@RestController
@RequestMapping("/api/product")
@Api(tags = "상품 컨트롤러")
public class ProductController extends HttpServlet {
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	
	@Autowired
	private ProductService pService;	
	
	// 최근 등록 상품 리스트 추출
	@ApiOperation("최근 등록 상품 리스트 추출")
	@GetMapping("/latelyProducts")
	public ResponseEntity<List<Product>> productList2(){
		List<Product> productList = pService.getLatelyProduct();
		return new ResponseEntity<List<Product>>(productList,HttpStatus.OK);		
	}
}
```


</details>
<details>
<summary>ProductServiceImpl.java</summary>


```java
@Service
public class ProductServiceImpl implements ProductService {
	
	// 의존성 주입
	@Autowired
	private ProductDao dao;
	
	// 최근 상품 조회
	@Override
	public List<Product> getLatelyProduct() {
		return dao.getLatelyProduct();
	}

}
```


</details>
<details>
<summary>ProductMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.ProductDao">
	
	<!-- 최근 상품 조회 -->
	<select id="getLatelyProduct" resultType="Product">
		SELECT productId, productName, price, productImg, regDate, orderCnt
		FROM Product
		WHERE productDelete = 'N' AND productType = 1
		ORDER BY regDate DESC
		LIMIT 10;
	</select>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 최신상품 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/2acb943a-5b4a-46df-8b46-d12672be3d21" width="700" height="370">


</details>

--------------------------

#### ✔ YouTube API 연결
- Main 페이지 하단에서 NC다이노스 구단 유튜브 채널의 영상을 업로드 최신순으로 보여줌
- 영상 클릭 시 영상 실행 및 해당 유튜브 페이지로 이동

#### 🖥 Visual
<details>
<summary>Img</summary>


- YouTube API 연결 화면 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/aac40eee-73cb-4a0c-89f5-1ec3cba631c7" width="700" height="370">


</details>
