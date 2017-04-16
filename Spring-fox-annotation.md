### @ApiModelProperty

Be used to describe model of parameter from request or model of result from response

Example:

```
  @ApiModelProperty(value = "status of user", allowableValues = "available,deleted")
  public String getStatus() { return status }
```
Result:

![a](https://cloud.githubusercontent.com/assets/11662835/25072034/be4e51c4-22ef-11e7-8e2f-9bccb1290989.PNG)

### @ApiOperation

Be used to describe operation of specific path

Example:

```
 @ApiOperation(value = "Retrieves all users",
    notes = "get list of users",
    response = User.class,
    responseContainer = "List")
```

Result:

![a](https://cloud.githubusercontent.com/assets/11662835/25072049/2ca2225e-22f0-11e7-8541-59cb258f6731.PNG)

### @ApiResponses, @ApiResponse

Be used to describe a response or a list of responses of specific path

Example:

```
@ApiResponses(value = { 
      @ApiResponse(code = 400, message = "Invalid ID"),
      @ApiResponse(code = 404, message = "User not found") 
      @ApiResponse(code = 200, message = "OK", response = User.class)})
```
Result:

![image](https://cloud.githubusercontent.com/assets/11662835/25072090/07213b04-22f1-11e7-9789-9e98eed5d864.png)

### @ApiImplicitParam, @ApiImplicitParams

Example:

```
 @ApiImplicitParams({
    @ApiImplicitParam(name = "pageSize", value = "Size of page", required = false, dataType = "string", paramType = "query"),
    @ApiImplicitParam(name = "pageNumber", value = "Page no", required = false, dataType = "string", paramType = "query"),
  })

```
Result:

![image](https://cloud.githubusercontent.com/assets/11662835/25072106/425fed3c-22f1-11e7-9b3e-7fbbc0d60ff5.png)
