## Install swagger-server

```
$ npm install -g swagger
$ npm install -g http-server
$ npm install -g json-refs
$ swagger project create swagger-editor
```
* ( Choose `express` server and click Enter)

## Project structure

```
-- base/
     - swagger-editor/
     - src/
        - definitions/
           - index.yaml
           - <...>.yaml
        - info/
           - index.yaml
           - <...>.yaml
        - paths/
           - index.yaml
           - <...>.yaml
        - index.yaml
```

**Sample command**

```
$ mkdir src/definitions
$ mkdir src/info
$ mkdir src/paths
$ touch index.yaml
```

## Example yaml setup files:

**src/index.yaml**

```
swagger: '2.0'
info:
  $ref: ./info/index.yaml
paths:
  $ref: ./paths/index.yaml
definitions:
  $ref: ./definitions/index.yaml
```

## Running locally:

```
$ cd src/
$ http-server --cors -p 8081 -c-1
```

Let it run and open new tab:

```
$ cd swagger-editor/
$ swagger project edit -p 8082
```

Open address: http://localhost:8082/#!/  
Select **Preferences** -> **Preferences...**  
Change **Pointer Resolution Base Path** to: `http://localhost:8081`


