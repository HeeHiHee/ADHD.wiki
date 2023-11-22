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
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/aa9b16e3-80bf-449c-8762-cb8a34e79e10" width="700" height="370">


- 모자 상품 페이지
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/1ddc50c6-a326-4c66-b5a9-23fe681a02cd" width="700" height="370">


</details>