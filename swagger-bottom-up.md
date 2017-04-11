## Library (User springfox)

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
| @ApiResponses      | Api Responses  | @ApiResponses(value = {@ApiResponse(code = 200, message = "specified user", response = User.class)})

## Using Swagger2Markup

### Config

```
  <dependency>
      <groupId>io.springfox</groupId>
      <artifactId>springfox-staticdocs</artifactId>
      <version>2.6.0</version>
  </dependency>
```

###