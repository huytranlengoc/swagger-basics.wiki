## Library (Use springfox)
#### Maven:
```
   <dependency>
       <groupId>io.springfox</groupId>
       <artifactId>springfox-swagger-ui</artifactId>
       <version>2.6.1</version>
   </dependency>
   <dependency>
       <groupId>io.springfox</groupId>
       <artifactId>springfox-swagger2</artifactId>
       <version>2.6.1</version>
   </dependency>
```
#### Gradle
dependencies {
	...
	compile('io.springfox:springfox-swagger2:2.6.1')
	compile('io.springfox:springfox-swagger-ui:2.6.1')
}

## Configuration

Create  SwaggerConfiguration.java in **configuration** package like the following:

```
@Configuration
@EnableSwagger2
public class SwaggerConfiguration {
        
        @Bean
        public Docket newsApi() {
                return new Docket(DocumentationType.SWAGGER_2)
                                .apiInfo(appInfo())
                                .useDefaultResponseMessages(false)
                                .select()
                                .apis(RequestHandlerSelectors.withClassAnnotation(RestController.class))
                                .paths(Predicates.not(PathSelectors.ant("/error")))
                                .build();
        }
        
        public ApiInfo appInfo() {
                return new ApiInfoBuilder().title("SSP api-docs")
                                .description("API document of SSP")
                                .contact("Recruit")
                                .license("Apache license 2.0")
                                .build();
        }
}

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