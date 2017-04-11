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

## Annotations

| Annotation         | Description    | Example                                                 |
| ------------------ | -------------- | ------------------------------------------------------- |
| @ApiModelProperty  | Api Model      |  @ApiModelProperty(value = "User Id", required = true)  |
| @ApiOperation      | Api Operation  |  @ApiOperation(value = "User information", notes = "retrieves user", response = User.class)       |
| @ApiResponses      | Api Responses  | @ApiResponses(value = {@ApiResponse(code = 200, message = "specified user", response = User.class)}) |
| @ApiImplicitParam  | ApiImplicitParam | @ApiImplicitParam(name = "x-auth-token", value = "token", required = true, dataType = "string", paramType = "header") |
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