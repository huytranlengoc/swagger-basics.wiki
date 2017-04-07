## Install swagger-server

```
$ npm install -g swagger
$ npm install -g http-server
$ swagger project create swagger-editor
```
* ( Choose express server and click Enter)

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
        - path/
           - index.yaml
           - <...>.yaml
        - index.yaml
```

**Sample**

```
$ mkdir src/definitions
$ mkdir src/info
$ mkdir src/path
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

** Running locally:

```
$ http-server --cors 
$ 

