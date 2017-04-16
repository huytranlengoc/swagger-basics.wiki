## Overview Annotations ([Link ref](https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X))


| Annotation         | Description    | Example                                                 |
| ------------------ | -------------- | ------------------------------------------------------- |
| [@ApiModelProperty](https://github.com/huytranlengoc/swagger-basics/wiki/Springfox-annotation#apimodelproperty)  | Model      of parameter or response|  @ApiModelProperty(value = "User Id", required = true)  |
| [@ApiOperation](https://github.com/huytranlengoc/swagger-basics/wiki/Springfox-annotation#apioperation)      | Operation  of specific url|  @ApiOperation(value = "User information", notes = "retrieves user", response = User.class)       |
| [@ApiResponses](https://github.com/huytranlengoc/swagger-basics/wiki/Springfox-annotation#apiresponses-apiresponse)      | Responses of specific url  | @ApiResponses(value = {@ApiResponse(code = 200, message = "specified user", response = User.class)}) |
| [@ApiParam](https://github.com/huytranlengoc/swagger-basics/wiki/Springfox-annotation#apiparam) | ApiParam of query, path, header, body | @ApiParam(value = "name that need to be updated", required = true) @PathParam("username") String username |
| [@ApiImplicitParam](https://github.com/huytranlengoc/swagger-basics/wiki/Springfox-annotation#apiimplicitparam-apiimplicitparams)  | Override param or prior fitler param  | @ApiImplicitParam(name = "x-auth-token", value = "token", required = true, dataType = "string", paramType = "header") |

## Detail annotation:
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

### @ApiParam

Be used to describe parameter of request (include parameter in **path**, **query**, **body**, **header** or **form**)  
=> It will translate to Parameter Object  
**However, by default when use some annotation of request parameters like @PathVariable, @RequestParam, @RequestBody, springfox automatically recognize these parameters and translate to swagger docs**  


Example:

```
public ResponseEntity<?> createCourses(@RequestHeader(value="Accept") String accept,
			@RequestHeader(value="Accept-Language") String acceptLanguage,
			@PathVariable("userId") String userId, 
			@RequestBody Course course, 
			@RequestParam(value = "status", required = false) String status);
```

Result

![image](https://cloud.githubusercontent.com/assets/11662835/25072405/6042b1ee-22f7-11e7-839c-59cbd4d3a3b6.png)


### @ApiImplicitParam, @ApiImplicitParams

Be used to describe parameter of request (include parameter in **path**, **query**, **body**, **header** or **form**)  
=> it will translate to the Parameter Object.  
Just use in there cases: ([refer](https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X#apiimplicitparam-apiimplicitparams))
 * We don't use annotation of JAX-RS or Spring Request annotations (@PathVariable, @RequestParam,...)
 * We want to override existing parameter of JAX-RS annotations (or Spring annotations)
 * The parameter that is used by a filter or another resource prior to reaching its method of rest controller

Example:

```
 @ApiImplicitParams({
		@ApiImplicitParam(name = "x-auth-token", value = "token", required = true, dataType = "string", paramType = "header"),
		@ApiImplicitParam(name = "userId", value = "ID of User who created new course", required = true, dataType = "long", paramType = "path")})
 public ResponseEntity<?> createCourses(@PathVariable("userId") String userId, 
			@RequestBody Course course);

```
Result:

![a](https://cloud.githubusercontent.com/assets/11662835/25072515/5a7841d6-22fa-11e7-88b1-8f07f428ebb4.PNG)

