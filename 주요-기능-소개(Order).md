## 📌 주요 기능
#### ✔ 바로 구매하기(단일 상품 구매)
- 상품 구매가 완료되었을 때 상품 구매 내역이 db에 저장됨
- 상품 구매가 완료되면 해당 상품의 구매량 +1 증가됨

#### ✔ 장바구니 상품들 구매하기
- 상품 구매가 완료되었을 때 상품 구매 내역이 db에 저장됨
- 상품 구매가 완료되면 해당 상품의 구매량 +1 증가됨
- 장바구니에서 구매한 상품들은 장바구니 리스트에서 삭제됨
- Order 테이블에 가격 컬럼이 있는 이유는 상품들의 가격이 유동적으로 변경되지만, 주문한 상품의 가격은 변하면 안되기 때문에 가격 컬럼에 따로 저장함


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
	
	// 주문 내역 등록
	@ApiOperation(value = "주문 내역 등록", notes = "주문이 완료된 내역들을 db에 저장, 주문한 상품들의 구매량 +1 증가")
	@PostMapping("")
	public ResponseEntity<?> OrderWrite(@RequestBody List<ProductOrder> orderList){
		for(ProductOrder order : orderList) {
			oService.writeOrder(order);
			oService.updateOrderCnt(order.getProductId());
		}
		return new ResponseEntity<>("List processed successfully", HttpStatus.OK);		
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
	
	// 상품 구매량 증가
	@Override
	public void updateOrderCnt(int productId) {
		dao.updateOrderCnt(productId);
	}
	
	// 주문내역 등록 
	@Override
	public void writeOrder(ProductOrder order) {
		dao.writeOrder(order);
	}

}
```


</details>
<details>
<summary>OrderMapper.xml</summary>


```java
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.ssafy.video.model.dao.OrderDao">

	<!-- 상품 구매량 증가 -->
	<update id="updateOrderCnt" parameterType="int">
		UPDATE Product
		SET `orderCnt` = orderCnt +1  
		WHERE productId = #{productId}
	</update>
	
	<!-- 주문내역 등록 -->
	<insert id="writeOrder" parameterType="ProductOrder">
		INSERT INTO ProductOrder
		VALUES (0, #{userId}, #{productId}, #{productPrice}, #{productSize}, #{productOption}, #{productDetailOption}, #{productCnt}, now(), #{receiverName}, #{receiverPhone}, #{deliveryAddress1}, #{deliveryAddress2}, #{deliveryMemo})
	</insert>

</mapper>
```


</details>


#### 🖥 Visual
<details>
<summary>Img</summary>


- 단일 상품 구매페이지 (수정해야해) 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/cbc8e372-97c4-4a31-ae4e-5b6cd9d1e223" width="700" height="370">


- 장바구니 상품 구매페이지 (수정해야해) 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/c282d3f8-1171-4085-8d92-8264833c4678" width="700" height="370">


</details>