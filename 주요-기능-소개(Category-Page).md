## 📌 주요 기능
#### ✔ Category별 상품 리스트 제공
- 유니폼, 모자, 의류, 팬상품 별로 상품 리스트를 보여줌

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


--------------------------