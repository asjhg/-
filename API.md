# 学生管理系统 API 文档

## 简介

本文档描述了学生管理系统的后端 API 接口规范。系统使用 RESTful API 设计，支持学生、成绩、课程的管理，以及统计数据的查询。

**基础 URL**: `http://localhost:8080/api`

**数据格式**: JSON

**编码**: UTF-8

---

## 目录

1. [认证接口](#认证接口)
2. [学生接口](#学生接口)
3. [成绩接口](#成绩接口)
4. [课程接口](#课程接口)
5. [统计接口](#统计接口)
6. [通用响应格式](#通用响应格式)
7. [错误码](#错误码)

---

## 认证接口

### 用户登录

**URL**: `/auth/login`

**Method**: `POST`

**请求体**:
```json
{
  "username": "admin",
  "password": "123456"
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "登录成功",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "username": "admin",
    "role": "管理员",
    "expireAt": "2024-01-01T12:00:00"
  }
}
```

### 用户登出

**URL**: `/auth/logout`

**Method**: `POST`

**Headers**:
```
Authorization: Bearer {token}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "登出成功",
  "data": null
}
```

---

## 学生接口

### 获取所有学生

**URL**: `/students`

**Method**: `GET`

**Headers**:
```
Authorization: Bearer {token}
```

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| page | int | 否 | 页码，默认 1 |
| size | int | 否 | 每页大小，默认 10 |
| keyword | string | 否 | 搜索关键词（姓名/学号）|
| major | string | 否 | 专业筛选 |

**响应示例**:
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "total": 50,
    "page": 1,
    "size": 10,
    "list": [
      {
        "id": 1,
        "name": "张三",
        "studentId": "2021001",
        "gender": "男",
        "age": 20,
        "major": "计算机科学",
        "phone": "13800138001",
        "email": "zhangsan@edu.com",
        "createTime": "2023-09-01T10:00:00",
        "updateTime": "2023-09-01T10:00:00"
      }
    ]
  }
}
```

### 获取单个学生

**URL**: `/students/{id}`

**Method**: `GET`

**路径参数**:
| 参数名 | 类型 | 描述 |
|--------|------|------|
| id | int | 学生ID |

**响应示例**:
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "name": "张三",
    "studentId": "2021001",
    "gender": "男",
    "age": 20,
    "major": "计算机科学",
    "phone": "13800138001",
    "email": "zhangsan@edu.com"
  }
}
```

### 创建学生

**URL**: `/students`

**Method**: `POST`

**请求体**:
```json
{
  "name": "张三",
  "studentId": "2021001",
  "gender": "男",
  "age": 20,
  "major": "计算机科学",
  "phone": "13800138001",
  "email": "zhangsan@edu.com"
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "创建成功",
  "data": {
    "id": 1,
    "name": "张三",
    "studentId": "2021001",
    "gender": "男",
    "age": 20,
    "major": "计算机科学",
    "phone": "13800138001",
    "email": "zhangsan@edu.com",
    "createTime": "2023-09-01T10:00:00"
  }
}
```

### 更新学生

**URL**: `/students/{id}`

**Method**: `PUT`

**路径参数**:
| 参数名 | 类型 | 描述 |
|--------|------|------|
| id | int | 学生ID |

**请求体**:
```json
{
  "name": "张三",
  "studentId": "2021001",
  "gender": "男",
  "age": 21,
  "major": "计算机科学",
  "phone": "13800138001",
  "email": "zhangsan@edu.com"
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "更新成功",
  "data": {
    "id": 1,
    "name": "张三",
    "studentId": "2021001",
    "gender": "男",
    "age": 21,
    "major": "计算机科学",
    "phone": "13800138001",
    "email": "zhangsan@edu.com",
    "updateTime": "2023-09-02T10:00:00"
  }
}
```

### 删除学生

**URL**: `/students/{id}`

**Method**: `DELETE`

**路径参数**:
| 参数名 | 类型 | 描述 |
|--------|------|------|
| id | int | 学生ID |

**响应示例**:
```json
{
  "code": 200,
  "message": "删除成功",
  "data": null
}
```

### 批量删除学生

**URL**: `/students/batch`

**Method**: `DELETE`

**请求体**:
```json
{
  "ids": [1, 2, 3]
}
```

**响应示例**:
```json
{
  "code": 200,
  "message": "批量删除成功",
  "data": {
    "deletedCount": 3
  }
}
```

---

## 成绩接口

### 获取所有成绩

**URL**: `/grades`

**Method**: `GET`

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| studentId | string | 否 | 学生学号 |
| courseName | string | 否 | 课程名称 |
| semester | string | 否 | 学期 |

**响应示例**:
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "studentId": "2021001",
      "studentName": "张三",
      "courseName": "高等数学",
      "score": 85.5,
      "semester": "2023-2024-1",
      "examType": "期末考试",
      "gradeLevel": "良好"
    }
  ]
}
```

### 获取学生成绩

**URL**: `/students/{studentId}/grades`

**Method**: `GET`

**路径参数**:
| 参数名 | 类型 | 描述 |
|--------|------|------|
| studentId | string | 学生学号 |

**响应示例**:
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "studentId": "2021001",
      "studentName": "张三",
      "courseName": "高等数学",
      "score": 85.5,
      "semester": "2023-2024-1",
      "examType": "期末考试",
      "gradeLevel": "良好"
    }
  ]
}
```

### 录入成绩

**URL**: `/grades`

**Method**: `POST`

**请求体**:
```json
{
  "studentId": "2021001",
  "courseName": "高等数学",
  "score": 85.5,
  "semester": "2023-2024-1",
  "examType": "期末考试"
}
```

**响应示例**:
```json
{
  "code": 201,
  "message": "成绩录入成功",
  "data": {
    "id": 1,
    "studentId": "2021001",
    "studentName": "张三",
    "courseName": "高等数学",
    "score": 85.5,
    "semester": "2023-2024-1",
    "examType": "期末考试",
    "gradeLevel": "良好"
  }
}
```

### 更新成绩

**URL**: `/grades/{id}`

**Method**: `PUT`

**请求体**:
```json
{
  "score": 90.0,
  "examType": "补考"
}
```

### 删除成绩

**URL**: `/grades/{id}`

**Method**: `DELETE`

---

## 课程接口

### 获取所有课程

**URL**: `/courses`

**Method**: `GET`

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| semester | string | 否 | 学期筛选 |

**响应示例**:
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "courseCode": "CS101",
      "courseName": "高等数学",
      "teacher": "王教授",
      "credit": 4,
      "hours": 64,
      "semester": "2023-2024-1",
      "description": "微积分、线性代数基础"
    }
  ]
}
```

### 创建课程

**URL**: `/courses`

**Method**: `POST`

**请求体**:
```json
{
  "courseCode": "CS101",
  "courseName": "高等数学",
  "teacher": "王教授",
  "credit": 4,
  "hours": 64,
  "semester": "2023-2024-1",
  "description": "微积分、线性代数基础"
}
```

### 更新课程

**URL**: `/courses/{id}`

**Method**: `PUT`

### 删除课程

**URL**: `/courses/{id}`

**Method**: `DELETE`

---

## 统计接口

### 获取统计数据

**URL**: `/statistics`

**Method**: `GET`

**响应示例**:
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "student": {
      "total": 50,
      "male": 28,
      "female": 22,
      "ratio": "1.27:1"
    },
    "grade": {
      "average": 82.5,
      "max": 98.5,
      "min": 45.0,
      "passRate": 92.0
    },
    "course": {
      "total": 12,
      "totalCredits": 38,
      "totalHours": 480,
      "averageCredits": 3.2
    }
  }
}
```

### 健康检查

**URL**: `/health`

**Method**: `GET`

**响应示例**:
```json
{
  "status": "UP",
  "timestamp": "2023-09-01T10:00:00",
  "version": "1.0.0"
}
```

---

## 通用响应格式

### 成功响应

```json
{
  "code": 200,
  "message": "success",
  "data": { ... }
}
```

### 错误响应

```json
{
  "code": 400,
  "message": "请求参数错误",
  "data": null,
  "error": {
    "field": "email",
    "detail": "邮箱格式不正确"
  }
}
```

---

## 错误码

| 状态码 | 说明 |
|--------|------|
| 200 | 请求成功 |
| 201 | 创建成功 |
| 204 | 删除成功（无返回内容）|
| 400 | 请求参数错误 |
| 401 | 未授权（Token 无效或过期）|
| 403 | 禁止访问（权限不足）|
| 404 | 资源不存在 |
| 409 | 资源冲突（如重复数据）|
| 500 | 服务器内部错误 |

---

## Java HttpClient 使用示例

### 同步请求

```java
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.URI;

public class ApiExample {
    public static void main(String[] args) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("http://localhost:8080/api/students"))
                .header("Authorization", "Bearer " + token)
                .GET()
                .build();
        
        HttpResponse<String> response = client.send(
                request, HttpResponse.BodyHandlers.ofString());
        
        System.out.println(response.body());
    }
}
```

### 异步请求

```java
HttpClient client = HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("http://localhost:8080/api/students"))
        .header("Authorization", "Bearer " + token)
        .GET()
        .build();

client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
        .thenApply(HttpResponse::body)
        .thenAccept(System.out::println)
        .join();
```

### POST 请求

```java
String jsonBody = """
    {
        "name": "张三",
        "studentId": "2021001",
        "gender": "男",
        "age": 20,
        "major": "计算机科学"
    }
    """;

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("http://localhost:8080/api/students"))
        .header("Content-Type", "application/json")
        .header("Authorization", "Bearer " + token)
        .POST(HttpRequest.BodyPublishers.ofString(jsonBody))
        .build();
```

---

## 本地开发模式

系统支持本地开发模式，无需启动后端服务器即可运行。

在 `ApiService` 中设置：

```java
ApiService.getInstance().setUseLocalData(true);  // 使用本地数据
ApiService.getInstance().setUseLocalData(false); // 使用HTTP API
```

---

**文档版本**: v1.0.0

**更新日期**: 2024-01-01
