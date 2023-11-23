## 📌 주요 기능
#### ✔ 바로 구매하기(단일 상품 구매)
- 상품 구매가 완료되었을 때 상품 구매 내역이 db에 저장됨
- 상품 구매가 완료되면 해당 상품의 구매량 +1 증가됨

#### ✔ 장바구니 상품들 구매하기
- 상품 구매가 완료되었을 때 상품 구매 내역이 db에 저장됨
- 상품 구매가 완료되면 해당 상품의 구매량 +1 증가됨
- 장바구니에서 구매한 상품들은 장바구니 리스트에서 삭제됨
- Order 테이블에 가격 컬럼이 있는 이유는 상품들의 가격이 유동적으로 변경되지만, 주문한 상품의 가격은 변하면 안되기 때문에 가격 컬럼에 따로 저장함

#### ✔ 결제 방법 
- 각종 증권사 결제 API를 연동해 사용자들이 결제 서비스를 손쉽게 이용할 수 있게 함
- 사용자가 원하는 결제 방법으로 결제 가능함 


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


- 단일 상품 바로 구매 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/0d8a484d-a27e-42af-8638-81df1df5b6cc" width="700" height="370">

- 단일 상품 결제1(toss)
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/08c4fd1f-b3b0-4cc8-8a08-27ce0297929c" width="700" height="370">

- 단일 상품 결제2(toss) 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/aa26c7ef-b7f8-4454-a7c6-7663bca8c4ca" width="700" height="370">


- 장바구니 상품 구매
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/c13bbdea-d02d-4bf9-8493-109d8da2c7e5" width="700" height="370">

- 장바구니 상품 결제(무통장)
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/8afa9b19-67cc-4d69-a158-497736c7a88e" width="700" height="370">

- 결제 완료 페이지 
<img src="https://github.com/HeeHiHee/adhd_back/assets/111411965/6b65d036-b867-49e6-adac-7b2b97614ae1" width="700" height="370">


</details>