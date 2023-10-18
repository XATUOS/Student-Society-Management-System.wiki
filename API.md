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
    "captcha": "captchaId",
    "image": "imageFileId"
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

## 用户 `/api/user`

### 注册

```http request
POST /api/user/register HTTP/1.1
Content-Type: application/json
```

* Data
  ```json
  {
    "username": "username",
    "password": "password",
    "email": "email",
    "phone": "phone",
    "captcha": "captchaId",
    "code": "code"
  }
  ```
* Response
  ```json
  {
    "id": "id",
    "username": "username",
    "token": "token"
  }
  ```

### 登录

### 创建的社团列表

### 管理的社团列表

### 加入的社团列表

### 申请创建社团

### 申请加入社团

## 社团服务中心 `/api/society`

### 员工列表

### 添加员工

### 删除员工

### 修改员工

### 添加社团

### 删除社团

### 审核社团

### 审核活动

### 用户 `/api/society/user`

## 社团 `/api/societies/:societyId`

### 成员列表

### 添加成员

### 删除成员

### 设置管理员

### 申请列表

### 同意申请

### 拒绝申请

### 创建活动

### 用户 `/api/societies/:societyId/user`
