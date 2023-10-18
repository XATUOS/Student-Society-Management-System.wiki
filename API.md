# API

## 基础 `/api`

### 版本号

```http request
GET /api/version HTTP/1.1
Accept: application/json
```

* Response
  ```json
  {
    "version": "0.0.1"
  }
  ```

### 验证码

```http request
GET /api/captcha HTTP/1.1
```

* Response
  ```json
  {
    "captcha": "captcha"
  }
  ```

### 文件资源

```http request
GET /api/file/:fileId HTTP/1.1
```

* Response
  * Binary File Data

### 文件上传

```http request
POST /api/file HTTP/1.1
Content-Type: multipart/form-data
```

* Data
  * Binary File Data

* Response
  ```json
  {
    "id": "id"
  }
  ```