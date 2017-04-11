## Library (Use springfox)

```
   <dependency>
       <groupId>io.springfox</groupId>
       <artifactId>springfox-swagger-ui</artifactId>
       <version>2.2.2</version>
   </dependency>
   <dependency>
       <groupId>io.springfox</groupId>
       <artifactId>springfox-swagger2</artifactId>
       <version>2.2.2</version>
   </dependency>
```

## Configuration

Active @EnableSwagger2

```
        @Bean
	public Docket newsApi() {
		return new Docket(DocumentationType.SWAGGER_2)
				.groupName("business-api")
				.select()
				.apis(RequestHandlerSelectors.any())
				.paths(PathSelectors.any())
				.build();
	}
	
	@Bean
	public ApiInfo appInfo() {
		return new ApiInfoBuilder().title("Spring boot + swagger")
				.description("spring boot with swagger")
				.contact("ngoc huy")
				.license("apache license")
				.build();
	}
```

## Annotations ([Link ref](https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X))


| Annotation         | Description    | Example                                                 |
| ------------------ | -------------- | ------------------------------------------------------- |
| @ApiModelProperty  | Api Model      |  @ApiModelProperty(value = "User Id", required = true)  |
| @ApiOperation      | Api Operation  |  @ApiOperation(value = "User information", notes = "retrieves user", response = User.class)       |
| @ApiResponses      | Api Responses  | @ApiResponses(value = {@ApiResponse(code = 200, message = "specified user", response = User.class)}) |
| @ApiParam | ApiParam | @ApiParam(value = "name that need to be updated", required = true) @PathParam("username") String username |
| @ApiImplicitParam  | ApiImplicitParam | @ApiImplicitParam(name = "x-auth-token", value = "token", required = true, dataType = "string", paramType = "header") |

#### @ApiOperation

```
 @ApiOperation(value = "Finds something",
    notes = "searching and generate resource",
    response = User.class,
    responseContainer = "List")
```
#### @ApiResponses, @ApiResponse

```
@ApiResponses(value = { 
	  @ApiResponse(code = 400, message = "Invalid ID"),
      @ApiResponse(code = 404, message = "User not found") 
      @ApiResponse(code = 200, message = "OK", response = User.class)})
```
#### @ApiParam
use with @PathParam, @QueryParam, @HeaderParam, @FormParam, @BeanParam and translate to parameter object

```
public Response updateUser(
      @ApiParam(value = "name that need to be updated", required = true) @PathParam("username") String username,
      @ApiParam(value = "Updated user object", required = true) User user) {...}
```
#### @ApiImplicitParam, @ApiImplicitParams
it will translate to the Parameter Object.

```
 @ApiImplicitParams({
    @ApiImplicitParam(name = "name", value = "User's name", required = true, dataType = "string", paramType = "query"),
    @ApiImplicitParam(name = "email", value = "User's email", required = false, dataType = "string", paramType = "query"),
    @ApiImplicitParam(name = "id", value = "User ID", required = true, dataType = "long", paramType = "query")
  })
```

#### @ApiModelProperty

```
@ApiModelProperty(value = "status of user", allowableValues = "available,none")
  public String getStatus() { return status }
```

## Using Swagger2Markup

### Config

```
  <dependency>
      <groupId>io.springfox</groupId>
      <artifactId>springfox-staticdocs</artifactId>
      <version>2.6.0</version>
  </dependency>
```
**Test Class**
```
@WebAppConfiguration
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes = Application.class, loader = SpringApplicationContextLoader.class)
public class Swagger2MarkupTest {

    @Autowired
    private WebApplicationContext context;

    private MockMvc mockMvc;

    @Before
    public void setUp() {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(this.context).build();
    }

    @Test
    public void convertSwaggerToMarkdown() throws Exception {
        this.mockMvc.perform(get("/v2/api-docs")
                .accept(MediaType.APPLICATION_JSON))
                .andDo(Swagger2MarkupResultHandler.outputDirectory("src/docs/markdown/generated")
                    .withMarkupLanguage(MarkupLanguage.MARKDOWN).build())
                .andExpect(status().isOk());
    }
}
```
###