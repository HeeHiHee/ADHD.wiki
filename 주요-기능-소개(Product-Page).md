## 📌 주요 기능
#### ✔ Category별 상품 리스트 제공
- Header에 있는 '판매상품' 클릭 시 카테고리별 상품 리스트를 보여줌 
- 유니폼, 모자, 의류, 팬상품 별로 상품 리스트를 보여줌
- Category 테이블에 부모 Category 컬럼을 생성해 상위 Category를 찾아갈 수 있게 함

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
	
	// 카테고리에 해당하는 상품 리스트 추출
	@ApiOperation("카테고리에 해당하는 상품 리스트 추출")
	@GetMapping("/list/{id}")
	public ResponseEntity<List<Product>> productList1(@PathVariable int id){
		List<Product> productList = pService.getCategoryProduct(id);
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
	
	// 분류별 상품 조회
	@Override
	public List<Product> getCategoryProduct(int id) {
		return dao.getCategoryProduct(id);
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
	
	<!-- 분류별 상품 조회 -->
	<select id="getCategoryProduct" resultType="Product" parameterType="int">
		SELECT p.*
		FROM Product p
		JOIN ProductCategory pc ON p.categoryId = pc.categoryId
		WHERE (pc.parentCategoryId = #{id} OR pc.categoryId = #{id}) AND productDelete = 'N';
	</select>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 유니폼 상품 페이지
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/cbc8e372-97c4-4a31-ae4e-5b6cd9d1e223" width="700" height="370">


- 모자 상품 페이지
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/c282d3f8-1171-4085-8d92-8264833c4678" width="700" height="370">


</details>

-----------------------------------------------

#### ✔ 상품 상세 페이지 
 - 상품 사이즈, 옵션, 상세옵션, 수량 선택 가능함
 - 장바구니 등록 또는 바로 구매 가능
 - 해당 상품에 대한 리뷰와 문의사항 CRUD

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
	
	// 상품 하나만 추출
	@ApiOperation("상품 하나만 추출")
	@GetMapping("/{id}")
	public ResponseEntity<Product> productList2(@PathVariable int id){
		Product product = pService.getProductOne(id);
		return new ResponseEntity<Product>(product, HttpStatus.OK);		
	}

        // 상품 아이디에 해당하는 사이즈 조회
	@ApiOperation(value = "사이즈 조회", notes = "상품 아이디에 해당하는 사이즈 조회")
	@GetMapping("/size/{id}")
	public ResponseEntity<List<ProductSize>> productSizeList(@PathVariable int id){
		List<ProductSize> productSizeList = pService.getProductSize(id);
		return new ResponseEntity<List<ProductSize>>(productSizeList,HttpStatus.OK);
	}
		
	// 상품 아이디에 해당하는 옵션 조회
	@ApiOperation(value = "옵션 조회", notes = "상품 아이디에 해당하는 옵션 조회")
	@GetMapping("/option/{id}")
	public ResponseEntity<List<ProductOption>> productOptionList(@PathVariable int id){
		List<ProductOption> productOptionList = pService.getProductOption(id);
		return new ResponseEntity<List<ProductOption>>(productOptionList,HttpStatus.OK);
	}
	
	// 선수 리스트 조회
	@ApiOperation(value = "선수 전체 리스트 조회")
	@GetMapping("/playerList")
	public ResponseEntity<List<Player>> playerList(){
		List<Player> playerList = pService.getPlayerList();
		return new ResponseEntity<List<Player>>(playerList,HttpStatus.OK);		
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
	
	// 상품 하나 조회
	@Override
	public Product getProductOne(int id) {
		return dao.getProductOne(id);
	}
 
        // 상품 아이디에 해당하는 사이즈 조회
	@Override
	public List<ProductSize> getProductSize(int id) {
		return dao.getProductSize(id);
	}
	
	// 상품 아이디에 해당하는 옵션 조회
	@Override
	public List<ProductOption> getProductOption(int id) {
		return dao.getProductOption(id);
	}
	
	// 선수 리스트 조회
	@Override
	public List<Player> getPlayerList() {
		return dao.getPlayerList();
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
	
	<!-- 상품 하나 조회 -->
	<select id="getProductOne" parameterType="int">
		SELECT *
		FROM Product
		WHERE productId = #{productId} AND productDelete = 'N';
	</select>

        <!-- 상품 아이디에 해당하는 사이즈 조회 -->
	<select id="getProductSize" resultType="String" parameterType="int">
		SELECT productSize
		FROM ProductSize
		WHERE productId = #{productId}
	</select>
	
	<!-- 상품 아이디에 해당하는 옵션 조회 -->
	<select id="getProductOption" resultType="String" parameterType="int">
		SELECT productOption
		FROM ProductOption
		WHERE productId = #{productId}
	</select>
	
	<!-- 선수 리스트 조회 -->
	<select id="getPlayerList" resultType="String">
		SELECT playerName
		FROM Player
	</select>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 상품 상세 페이지1 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/ce3281bb-4233-4de9-8ede-ad7efe13983b" width="700" height="370">

- 상품 상세 페이지2 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/450b6d6f-12ac-476e-bbb1-2a3587c1c9bb" width="700" height="370">

- 상품 상세 페이지3 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/4b7a9004-d7b8-4913-9076-7639a290043c" width="700" height="370">


</details>