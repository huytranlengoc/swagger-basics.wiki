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

Example:

```
```
Result:


### @ApiOperation

Example:

```
```
Result:

### @ApiOperation

Example:

```
```
Result:


### @ApiOperation

Example:

```
```
Result: