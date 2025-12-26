# Zheng Platform API Documentation

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Base Classes and Components](#base-classes-and-components)
4. [API Module](#api-module)
5. [UPMS (User Permission Management System)](#upms-user-permission-management-system)
6. [CMS (Content Management System)](#cms-content-management-system)
7. [Payment Module](#payment-module)
8. [OSS (Object Storage Service)](#oss-object-storage-service)
9. [UCenter (User Center)](#ucenter-user-center)
10. [Common Utilities](#common-utilities)
11. [Usage Examples](#usage-examples)

---

## Overview

The Zheng Platform is a comprehensive Java-based microservices framework built with Spring, MyBatis, Dubbo, and Shiro. It provides a modular architecture with multiple subsystems including user management, content management, payment processing, and object storage.

### Key Technologies
- **Framework**: Spring MVC, Spring Boot
- **ORM**: MyBatis
- **RPC**: Apache Dubbo
- **Security**: Apache Shiro
- **Cache**: Redis, EhCache
- **Database**: MySQL
- **Build Tool**: Maven

---

## Architecture

The platform follows a modular architecture:

```
zheng-api/          - API Gateway and Test APIs
zheng-upms/         - User Permission Management System
zheng-cms/          - Content Management System
zheng-pay/          - Payment Processing Module
zheng-oss/          - Object Storage Service
zheng-ucenter/      - User Center Module
zheng-common/       - Common Utilities and Base Classes
```

Each module typically contains:
- `*-rpc-api/` - RPC service interfaces
- `*-rpc-service/` - RPC service implementations
- `*-web/` or `*-server/` - Web controllers and REST endpoints
- `*-dao/` - Data access layer

---

## Base Classes and Components

### BaseController

**Package**: `com.zheng.common.base.BaseController`

Base controller class providing common functionality for all controllers.

#### Methods

##### `exceptionHandler(HttpServletRequest request, HttpServletResponse response, Exception exception)`
Unified exception handler for all controllers.

**Returns**: String path to error page (`/403.jsp`, `/error.jsp`)

**Example**:
```java
@Controller
public class MyController extends BaseController {
    // Automatically handles exceptions
}
```

##### `jsp(String path)`
Returns JSP view path.

**Parameters**:
- `path` - View path without `.jsp` extension

**Returns**: String path with `.jsp` extension

**Example**:
```java
return jsp("/user/list"); // Returns "/user/list.jsp"
```

##### `thymeleaf(String path)`
Returns Thymeleaf view path.

**Parameters**:
- `path` - View path without `.html` extension

**Returns**: String path with application folder prefix and `.html` extension

**Example**:
```java
return thymeleaf("/index"); // Returns "/appname/index.html"
```

---

### BaseService

**Package**: `com.zheng.common.base.BaseService<Record, Example>`

Generic service interface providing CRUD operations for all entities.

#### Methods

##### `countByExample(Example example)`
Counts records matching the example criteria.

**Returns**: int - Number of matching records

**Example**:
```java
UpmsUserExample example = new UpmsUserExample();
example.createCriteria().andUsernameEqualTo("admin");
int count = upmsUserService.countByExample(example);
```

##### `selectByExample(Example example)`
Selects records matching the example criteria.

**Returns**: `List<Record>` - List of matching records

**Example**:
```java
UpmsUserExample example = new UpmsUserExample();
example.createCriteria().andStatusEqualTo((byte) 1);
List<UpmsUser> users = upmsUserService.selectByExample(example);
```

##### `selectByPrimaryKey(Integer id)`
Selects a record by primary key.

**Parameters**:
- `id` - Primary key value

**Returns**: Record - The matching record or null

**Example**:
```java
UpmsUser user = upmsUserService.selectByPrimaryKey(1);
```

##### `selectByExampleForStartPage(Example example, Integer pageNum, Integer pageSize)`
Selects records with pagination (page-based).

**Parameters**:
- `example` - Query criteria
- `pageNum` - Page number (1-based)
- `pageSize` - Number of records per page

**Returns**: `List<Record>` - List of records for the specified page

**Example**:
```java
UpmsUserExample example = new UpmsUserExample();
List<UpmsUser> users = upmsUserService.selectByExampleForStartPage(example, 1, 10);
```

##### `selectByExampleForOffsetPage(Example example, Integer offset, Integer limit)`
Selects records with pagination (offset-based).

**Parameters**:
- `example` - Query criteria
- `offset` - Number of records to skip
- `limit` - Maximum number of records to return

**Returns**: `List<Record>` - List of records

**Example**:
```java
UpmsUserExample example = new UpmsUserExample();
List<UpmsUser> users = upmsUserService.selectByExampleForOffsetPage(example, 0, 10);
```

##### `insert(Record record)`
Inserts a new record.

**Parameters**:
- `record` - Entity to insert

**Returns**: int - Number of affected rows

**Example**:
```java
UpmsUser user = new UpmsUser();
user.setUsername("newuser");
user.setPassword("password");
int result = upmsUserService.insert(user);
```

##### `insertSelective(Record record)`
Inserts a new record, only including non-null fields.

**Parameters**:
- `record` - Entity to insert

**Returns**: int - Number of affected rows

**Example**:
```java
UpmsUser user = new UpmsUser();
user.setUsername("newuser");
// Only username will be inserted, other fields will use defaults
int result = upmsUserService.insertSelective(user);
```

##### `updateByPrimaryKey(Record record)`
Updates a record by primary key.

**Parameters**:
- `record` - Entity with updated values

**Returns**: int - Number of affected rows

**Example**:
```java
UpmsUser user = upmsUserService.selectByPrimaryKey(1);
user.setPassword("newpassword");
int result = upmsUserService.updateByPrimaryKey(user);
```

##### `updateByPrimaryKeySelective(Record record)`
Updates a record by primary key, only updating non-null fields.

**Parameters**:
- `record` - Entity with updated values

**Returns**: int - Number of affected rows

**Example**:
```java
UpmsUser user = new UpmsUser();
user.setUserId(1);
user.setPassword("newpassword");
// Only password will be updated
int result = upmsUserService.updateByPrimaryKeySelective(user);
```

##### `deleteByPrimaryKey(Integer id)`
Deletes a record by primary key.

**Parameters**:
- `id` - Primary key value

**Returns**: int - Number of affected rows

**Example**:
```java
int result = upmsUserService.deleteByPrimaryKey(1);
```

##### `deleteByPrimaryKeys(String ids)`
Deletes multiple records by primary keys.

**Parameters**:
- `ids` - Comma-separated primary key values

**Returns**: int - Number of affected rows

**Example**:
```java
int result = upmsUserService.deleteByPrimaryKeys("1,2,3");
```

---

### BaseResult

**Package**: `com.zheng.common.base.BaseResult`

Standard response wrapper for API calls.

#### Fields

- `code` (int) - Status code: 1 for success, others for failure
- `message` (String) - Success message or error description
- `data` (Object) - Response data payload

#### Example

```java
// Success response
BaseResult result = new BaseResult(1, "success", userData);

// Error response
BaseResult result = new BaseResult(0, "User not found", null);
```

---

## API Module

### ApiService

**Package**: `com.zheng.api.rpc.api.ApiService`

Main API service interface.

#### Methods

##### `hello(String name)`
Simple greeting method for testing.

**Parameters**:
- `name` - Name to greet

**Returns**: String - Greeting message

**Example**:
```java
@Autowired
private ApiService apiService;

String greeting = apiService.hello("world");
// Returns: "Hello world"
```

---

### TestController

**Package**: `com.zheng.api.server.controller.TestController`

Test controller for API validation.

#### Endpoints

##### `GET /test`
Test endpoint that calls the ApiService.

**Response**: String - Greeting message

**Example**:
```bash
curl http://localhost:8080/api/test
# Returns: "Hello world"
```

---

## UPMS (User Permission Management System)

### UpmsApiService

**Package**: `com.zheng.upms.rpc.api.UpmsApiService`

Core service for user permission management operations.

#### Methods

##### `selectUpmsPermissionByUpmsUserId(Integer upmsUserId)`
Gets all permissions for a user (combines user and role permissions).

**Parameters**:
- `upmsUserId` - User ID

**Returns**: `List<UpmsPermission>` - List of permissions

**Example**:
```java
List<UpmsPermission> permissions = upmsApiService.selectUpmsPermissionByUpmsUserId(1);
```

##### `selectUpmsPermissionByUpmsUserIdByCache(Integer upmsUserId)`
Gets all permissions for a user with caching.

**Parameters**:
- `upmsUserId` - User ID

**Returns**: `List<UpmsPermission>` - List of permissions (cached)

**Example**:
```java
List<UpmsPermission> permissions = upmsApiService.selectUpmsPermissionByUpmsUserIdByCache(1);
```

##### `selectUpmsRoleByUpmsUserId(Integer upmsUserId)`
Gets all roles for a user.

**Parameters**:
- `upmsUserId` - User ID

**Returns**: `List<UpmsRole>` - List of roles

**Example**:
```java
List<UpmsRole> roles = upmsApiService.selectUpmsRoleByUpmsUserId(1);
```

##### `selectUpmsRoleByUpmsUserIdByCache(Integer upmsUserId)`
Gets all roles for a user with caching.

**Parameters**:
- `upmsUserId` - User ID

**Returns**: `List<UpmsRole>` - List of roles (cached)

**Example**:
```java
List<UpmsRole> roles = upmsApiService.selectUpmsRoleByUpmsUserIdByCache(1);
```

##### `selectUpmsRolePermisstionByUpmsRoleId(Integer upmsRoleId)`
Gets all permissions for a role.

**Parameters**:
- `upmsRoleId` - Role ID

**Returns**: `List<UpmsRolePermission>` - List of role-permission mappings

**Example**:
```java
List<UpmsRolePermission> rolePermissions = upmsApiService.selectUpmsRolePermisstionByUpmsRoleId(1);
```

##### `selectUpmsUserPermissionByUpmsUserId(Integer upmsUserId)`
Gets direct user permissions (excluding role permissions).

**Parameters**:
- `upmsUserId` - User ID

**Returns**: `List<UpmsUserPermission>` - List of user-permission mappings

**Example**:
```java
List<UpmsUserPermission> userPermissions = upmsApiService.selectUpmsUserPermissionByUpmsUserId(1);
```

##### `selectUpmsSystemByExample(UpmsSystemExample example)`
Gets systems matching the criteria.

**Parameters**:
- `example` - Query criteria

**Returns**: `List<UpmsSystem>` - List of systems

**Example**:
```java
UpmsSystemExample example = new UpmsSystemExample();
example.createCriteria().andStatusEqualTo((byte) 1);
List<UpmsSystem> systems = upmsApiService.selectUpmsSystemByExample(example);
```

##### `selectUpmsOrganizationByExample(UpmsOrganizationExample example)`
Gets organizations matching the criteria.

**Parameters**:
- `example` - Query criteria

**Returns**: `List<UpmsOrganization>` - List of organizations

**Example**:
```java
UpmsOrganizationExample example = new UpmsOrganizationExample();
example.createCriteria().andPidEqualTo(0);
List<UpmsOrganization> orgs = upmsApiService.selectUpmsOrganizationByExample(example);
```

##### `selectUpmsUserByUsername(String username)`
Gets a user by username.

**Parameters**:
- `username` - Username

**Returns**: `UpmsUser` - User object or null

**Example**:
```java
UpmsUser user = upmsApiService.selectUpmsUserByUsername("admin");
```

##### `insertUpmsLogSelective(UpmsLog record)`
Inserts an operation log.

**Parameters**:
- `record` - Log record

**Returns**: int - Number of affected rows

**Example**:
```java
UpmsLog log = new UpmsLog();
log.setUserId(1);
log.setAction("login");
log.setResult("success");
int result = upmsApiService.insertUpmsLogSelective(log);
```

---

### UpmsUserService

**Package**: `com.zheng.upms.rpc.api.UpmsUserService`

User management service extending BaseService.

#### Additional Methods

##### `createUser(UpmsUser upmsUser)`
Creates a new user with additional business logic.

**Parameters**:
- `upmsUser` - User entity

**Returns**: `UpmsUser` - Created user with generated ID

**Example**:
```java
UpmsUser user = new UpmsUser();
user.setUsername("newuser");
user.setPassword("encrypted_password");
user.setRealname("New User");
UpmsUser created = upmsUserService.createUser(user);
```

---

### SSOController

**Package**: `com.zheng.upms.server.controller.SSOController`

Single Sign-On controller for authentication.

#### Endpoints

##### `GET /sso/index`
Authentication center index page.

**Query Parameters**:
- `appid` (required) - Application ID
- `backurl` (optional) - Return URL after authentication

**Example**:
```bash
GET /sso/index?appid=myapp&backurl=http://example.com/callback
```

##### `GET /sso/login`
Login page (GET) or login processing (POST).

**Query Parameters**:
- `backurl` (optional) - Return URL after login

**POST Parameters**:
- `username` (required) - Username
- `password` (required) - Password
- `rememberMe` (optional) - Remember me flag

**Response**: 
- GET: Login page view
- POST: `UpmsResult` with success/error status

**Example**:
```bash
# GET - Show login page
GET /sso/login?backurl=http://example.com/callback

# POST - Process login
POST /sso/login
Content-Type: application/x-www-form-urlencoded

username=admin&password=password&rememberMe=true
```

##### `POST /sso/code`
Validates authentication code.

**Parameters**:
- `code` (required) - Authentication code

**Response**: `UpmsResult` with validation result

**Example**:
```bash
POST /sso/code
Content-Type: application/x-www-form-urlencoded

code=abc123-def456-ghi789
```

##### `GET /sso/logout`
Logs out the current user.

**Response**: Redirect to referrer or home page

**Example**:
```bash
GET /sso/logout
```

---

### ManageController

**Package**: `com.zheng.upms.server.controller.ManageController`

Backend management controller.

#### Endpoints

##### `GET /manage/index`
Backend management dashboard.

**Response**: JSP view with system list and user permissions

**Example**:
```bash
GET /manage/index
```

---

## CMS (Content Management System)

### CmsArticleService

**Package**: `com.zheng.cms.rpc.api.CmsArticleService`

Article management service.

#### Additional Methods

##### `selectCmsArticlesByCategoryId(Integer categoryId, Integer offset, Integer limit)`
Gets articles by category with pagination.

**Parameters**:
- `categoryId` - Category ID
- `offset` - Number of records to skip
- `limit` - Maximum number of records

**Returns**: `List<CmsArticle>` - List of articles

**Example**:
```java
List<CmsArticle> articles = cmsArticleService.selectCmsArticlesByCategoryId(1, 0, 10);
```

##### `countByCategoryId(Integer categoryId)`
Counts articles in a category.

**Parameters**:
- `categoryId` - Category ID

**Returns**: long - Number of articles

**Example**:
```java
long count = cmsArticleService.countByCategoryId(1);
```

##### `selectCmsArticlesByTagId(Integer tagId, Integer offset, Integer limit)`
Gets articles by tag with pagination.

**Parameters**:
- `tagId` - Tag ID
- `offset` - Number of records to skip
- `limit` - Maximum number of records

**Returns**: `List<CmsArticle>` - List of articles

**Example**:
```java
List<CmsArticle> articles = cmsArticleService.selectCmsArticlesByTagId(1, 0, 10);
```

##### `countByTagId(Integer tagId)`
Counts articles with a tag.

**Parameters**:
- `tagId` - Tag ID

**Returns**: long - Number of articles

**Example**:
```java
long count = cmsArticleService.countByTagId(1);
```

---

### NewsController

**Package**: `com.zheng.cms.web.controller.NewsController`

News content controller.

#### Endpoints

##### `GET /news`
News homepage with article list.

**Query Parameters**:
- `page` (optional, default: 1) - Page number
- `sort` (optional, default: "orders") - Sort field
- `order` (optional, default: "desc") - Sort order (asc/desc)

**Response**: Thymeleaf view with articles, categories, tags

**Example**:
```bash
GET /news?page=1&sort=ctime&order=desc
```

##### `GET /news/category/{alias}`
Articles by category.

**Path Parameters**:
- `alias` - Category alias

**Query Parameters**:
- `page` (optional, default: 1) - Page number

**Response**: Thymeleaf view with category articles

**Example**:
```bash
GET /news/category/technology?page=1
```

##### `GET /news/tag/{alias}`
Articles by tag.

**Path Parameters**:
- `alias` - Tag alias

**Query Parameters**:
- `page` (optional, default: 1) - Page number

**Response**: Thymeleaf view with tagged articles

**Example**:
```bash
GET /news/tag/java?page=1
```

##### `GET /news/article/{articleId}`
Article detail page.

**Path Parameters**:
- `articleId` - Article ID

**Response**: Thymeleaf view with article details and comments

**Example**:
```bash
GET /news/article/123
```

##### `POST /news/comment/{articleId}`
Adds a comment to an article.

**Path Parameters**:
- `articleId` - Article ID

**Request Body**: `CmsComment` object
- `content` (required) - Comment content

**Response**: `CmsResult` with success status

**Example**:
```bash
POST /news/comment/123
Content-Type: application/x-www-form-urlencoded

content=Great article!
```

---

### BlogController

**Package**: `com.zheng.cms.web.controller.BlogController`

Blog content controller (similar to NewsController).

#### Endpoints

##### `GET /blog`
Blog homepage.

**Query Parameters**: Same as NewsController

##### `GET /blog/category/{alias}`
Blog articles by category.

##### `GET /blog/tag/{alias}`
Blog articles by tag.

##### `GET /blog/details/{articleId}`
Blog article detail page.

##### `POST /blog/comment/{articleId}`
Adds a comment to a blog post.

---

### SearchController

**Package**: `com.zheng.cms.web.controller.SearchController`

Search functionality controller.

#### Endpoints

##### `GET /search/{keyword}`
Searches articles by keyword.

**Path Parameters**:
- `keyword` - Search keyword

**Query Parameters**:
- `page` (optional, default: 1) - Page number
- `sort` (optional, default: "orders") - Sort field
- `order` (optional, default: "desc") - Sort order

**Response**: Thymeleaf view with search results

**Example**:
```bash
GET /search/java?page=1&sort=ctime&order=desc
```

---

### TopicController

**Package**: `com.zheng.cms.web.controller.TopicController`

Topic/special feature controller.

#### Endpoints

##### `GET /topic/list`
Lists all topics.

**Query Parameters**:
- `page` (optional, default: 1) - Page number

**Response**: Thymeleaf view with topic list

**Example**:
```bash
GET /topic/list?page=1
```

##### `GET /topic/{topicId}`
Topic detail page.

**Path Parameters**:
- `topicId` - Topic ID

**Response**: Thymeleaf view with topic details

**Example**:
```bash
GET /topic/123
```

---

### QaController

**Package**: `com.zheng.cms.web.controller.QaController`

Q&A (Question and Answer) controller.

#### Endpoints

##### `GET /qa`
Q&A homepage.

**Query Parameters**: Same as NewsController

**Response**: Thymeleaf view with Q&A list

**Example**:
```bash
GET /qa?page=1
```

##### `GET /qa/category/{alias}`
Q&A by category.

**Path Parameters**:
- `alias` - Category alias

**Query Parameters**:
- `page` (optional, default: 1) - Page number

**Response**: Thymeleaf view with category Q&A

**Example**:
```bash
GET /qa/category/technology?page=1
```

##### `GET /qa/tag/{alias}`
Q&A by tag.

**Path Parameters**:
- `alias` - Tag alias

**Query Parameters**:
- `page` (optional, default: 1) - Page number

**Response**: Thymeleaf view with tagged Q&A

**Example**:
```bash
GET /qa/tag/java?page=1
```

##### `GET /qa/question/{articleId}`
Question detail page.

**Path Parameters**:
- `articleId` - Question/article ID

**Response**: Thymeleaf view with question details and answers

**Example**:
```bash
GET /qa/question/123
```

##### `POST /qa/answer/{articleId}`
Adds an answer to a question.

**Path Parameters**:
- `articleId` - Question ID

**Request Body**: `CmsComment` object
- `content` (required) - Answer content

**Response**: `CmsResult` with success status

**Example**:
```bash
POST /qa/answer/123
Content-Type: application/x-www-form-urlencoded

content=This is the answer
```

---

### PageController

**Package**: `com.zheng.cms.web.controller.PageController`

Single page controller for static pages.

#### Endpoints

##### `GET /page/{alias}`
Displays a single page by alias.

**Path Parameters**:
- `alias` - Page alias

**Response**: Thymeleaf view with page content

**Example**:
```bash
GET /page/about
```

---

### IndexController

**Package**: `com.zheng.cms.web.controller.IndexController`

CMS index controller.

#### Endpoints

##### `GET /`
CMS homepage with systems, categories, and tags.

**Response**: Thymeleaf view

**Example**:
```bash
GET /
```

---

## Payment Module

### PayPayService

**Package**: `com.zheng.pay.rpc.api.PayPayService`

Payment service extending BaseService.

**Note**: This service provides standard CRUD operations for payment records. See BaseService for available methods.

---

### AlipayController

**Package**: `com.zheng.pay.web.controller.AlipayController`

Alipay payment integration controller.

#### Endpoints

##### `POST /alipay/pay`
Creates an Alipay payment request.

**Response**: String - Alipay payment form HTML

**Example**:
```bash
POST /alipay/pay
```

**Note**: This endpoint currently uses hardcoded values. In production, these should be passed as parameters.

---

## OSS (Object Storage Service)

### AliyunOssController

**Package**: `com.zheng.oss.web.controller.AliyunOssController`

Aliyun OSS (Object Storage Service) controller.

#### Endpoints

##### `GET /aliyun/oss/policy`
Generates OSS upload policy and signature.

**Query Parameters**:
- `callback` (optional) - JSONP callback function name

**Response**: JSON object with policy, signature, and upload URL

**Example**:
```bash
GET /aliyun/oss/policy

# Response:
{
  "accessid": "...",
  "policy": "...",
  "signature": "...",
  "dir": "...",
  "host": "...",
  "expire": 1234567890
}
```

##### `POST /aliyun/oss/callback`
OSS upload success callback.

**Request Parameters**:
- `filename` - Uploaded file name
- `size` - File size
- `mimeType` - MIME type
- `width` (optional) - Image width
- `height` (optional) - Image height

**Response**: `OssResult` with file URL and metadata

**Example**:
```bash
POST /aliyun/oss/callback
Content-Type: application/x-www-form-urlencoded

filename=image.jpg&size=1024&mimeType=image/jpeg&width=800&height=600
```

---

## UCenter (User Center)

### SignController

**Package**: `com.zheng.ucenter.web.controller.SignController`

User registration and authentication controller.

#### Endpoints

##### `GET /signup`
Registration page.

**Response**: Thymeleaf view

**Example**:
```bash
GET /signup
```

##### `POST /signup`
Processes user registration.

**Request Parameters**:
- User registration data

**Response**: `UcenterResult` with success/error status

**Example**:
```bash
POST /signup
Content-Type: application/x-www-form-urlencoded

username=newuser&password=password&email=user@example.com
```

##### `GET /signin`
Login page.

**Response**: Thymeleaf view

**Example**:
```bash
GET /signin
```

##### `POST /signin`
Processes user login.

**Request Parameters**:
- `username` - Username
- `password` - Password

**Response**: `UcenterResult` with success/error status

**Example**:
```bash
POST /signin
Content-Type: application/x-www-form-urlencoded

username=user&password=password
```

##### `GET /signout`
Logs out the current user.

**Response**: String "signout"

**Example**:
```bash
GET /signout
```

##### `GET /password_reset`
Password reset page.

**Response**: Thymeleaf view

**Example**:
```bash
GET /password_reset
```

---

## Common Utilities

### RedisUtil

**Package**: `com.zheng.common.util.RedisUtil`

Redis utility class for cache operations.

#### Methods

##### `get(String key)`
Gets a value from Redis.

**Parameters**:
- `key` - Redis key

**Returns**: String - Value or null

**Example**:
```java
String value = RedisUtil.get("user:1");
```

##### `set(String key, String value, int expire)`
Sets a value in Redis with expiration.

**Parameters**:
- `key` - Redis key
- `value` - Value to store
- `expire` - Expiration time in seconds

**Example**:
```java
RedisUtil.set("user:1", "data", 3600);
```

##### `lpush(String key, String value)`
Pushes a value to the left of a list.

**Parameters**:
- `key` - List key
- `value` - Value to push

**Example**:
```java
RedisUtil.lpush("session:ids", sessionId);
```

---

### RequestUtil

**Package**: `com.zheng.common.util.RequestUtil`

HTTP request utility class.

#### Methods

##### `getIpAddr(HttpServletRequest request)`
Gets the client IP address from request.

**Parameters**:
- `request` - HTTP servlet request

**Returns**: String - IP address

**Example**:
```java
String ip = RequestUtil.getIpAddr(request);
```

---

### Paginator

**Package**: `com.zheng.common.util.Paginator`

Pagination utility class.

#### Constructor

```java
Paginator(long total, int page, int rows, HttpServletRequest request)
```

**Parameters**:
- `total` - Total number of records
- `page` - Current page number
- `rows` - Records per page
- `request` - HTTP request for URL generation

**Example**:
```java
long total = 100;
int page = 1;
int rows = 10;
Paginator paginator = new Paginator(total, page, rows, request);
model.addAttribute("paginator", paginator);
```

---

### PropertiesFileUtil

**Package**: `com.zheng.common.util.PropertiesFileUtil`

Properties file utility class.

#### Methods

##### `getInstance()`
Gets the singleton instance.

**Returns**: `PropertiesFileUtil` instance

##### `get(String key)`
Gets a property value.

**Parameters**:
- `key` - Property key

**Returns**: String - Property value

**Example**:
```java
PropertiesFileUtil util = PropertiesFileUtil.getInstance();
String appName = util.get("app.name");
```

---

## Usage Examples

### Example 1: Creating a User with Permissions

```java
@Controller
@RequestMapping("/user")
public class UserController extends BaseController {
    
    @Autowired
    private UpmsUserService upmsUserService;
    
    @Autowired
    private UpmsApiService upmsApiService;
    
    @RequestMapping(value = "/create", method = RequestMethod.POST)
    @ResponseBody
    public Object createUser(@RequestBody UpmsUser user) {
        // Create user
        UpmsUser created = upmsUserService.createUser(user);
        
        // Get user permissions
        List<UpmsPermission> permissions = 
            upmsApiService.selectUpmsPermissionByUpmsUserId(created.getUserId());
        
        // Return result
        return new BaseResult(1, "success", created);
    }
}
```

### Example 2: Querying Articles with Pagination

```java
@Controller
@RequestMapping("/article")
public class ArticleController extends BaseController {
    
    @Autowired
    private CmsArticleService cmsArticleService;
    
    @RequestMapping(value = "/list", method = RequestMethod.GET)
    public String listArticles(
            @RequestParam(defaultValue = "1") int page,
            HttpServletRequest request,
            Model model) {
        
        // Create example
        CmsArticleExample example = new CmsArticleExample();
        example.createCriteria()
            .andStatusEqualTo((byte) 1);
        example.setOrderByClause("ctime desc");
        
        // Get articles with pagination
        int rows = 10;
        List<CmsArticle> articles = cmsArticleService.selectByExampleForOffsetPage(
            example, (page - 1) * rows, rows);
        
        // Get total count
        long total = cmsArticleService.countByExample(example);
        
        // Create paginator
        Paginator paginator = new Paginator(total, page, rows, request);
        
        // Add to model
        model.addAttribute("articles", articles);
        model.addAttribute("paginator", paginator);
        
        return thymeleaf("/article/list");
    }
}
```

### Example 3: Using Redis Cache

```java
@Service
public class UserService {
    
    public UpmsUser getUserById(Integer userId) {
        // Try cache first
        String cacheKey = "user:" + userId;
        String cached = RedisUtil.get(cacheKey);
        
        if (cached != null) {
            return JSON.parseObject(cached, UpmsUser.class);
        }
        
        // Get from database
        UpmsUser user = upmsUserService.selectByPrimaryKey(userId);
        
        // Cache for 1 hour
        if (user != null) {
            RedisUtil.set(cacheKey, JSON.toJSONString(user), 3600);
        }
        
        return user;
    }
}
```

### Example 4: SSO Authentication Flow

```java
@Controller
public class AppController extends BaseController {
    
    @RequestMapping("/protected")
    public String protectedPage(HttpServletRequest request) {
        // Check if user is authenticated
        String code = request.getParameter("upms_code");
        String username = request.getParameter("upms_username");
        
        if (code == null || username == null) {
            // Redirect to SSO login
            String appid = "myapp";
            String backurl = request.getRequestURL().toString();
            return "redirect:/sso/index?appid=" + appid + "&backurl=" + backurl;
        }
        
        // Validate code
        // ... validation logic ...
        
        // User is authenticated
        return thymeleaf("/protected/index");
    }
}
```

### Example 5: File Upload with OSS

```javascript
// Frontend JavaScript example
fetch('/aliyun/oss/policy')
    .then(response => response.json())
    .then(data => {
        // Create form data
        const formData = new FormData();
        formData.append('key', data.dir + '${filename}');
        formData.append('policy', data.policy);
        formData.append('OSSAccessKeyId', data.accessid);
        formData.append('signature', data.signature);
        formData.append('file', fileInput.files[0]);
        
        // Upload to OSS
        fetch(data.host, {
            method: 'POST',
            body: formData
        })
        .then(response => {
            // File uploaded successfully
            console.log('Upload successful');
        });
    });
```

---

## Response Format

All API endpoints return responses in a standard format:

### Success Response

```json
{
    "code": 1,
    "message": "success",
    "data": {
        // Response data
    }
}
```

### Error Response

```json
{
    "code": 0,
    "message": "Error description",
    "data": null
}
```

---

## Error Codes

### Common Error Codes

- `1` - Success
- `0` - General failure
- `-1` - Invalid parameter
- `-2` - Unauthorized
- `-3` - Forbidden
- `-4` - Not found
- `-5` - Server error

### Module-Specific Error Codes

Each module may define additional error codes. Refer to the respective `*ResultConstant` classes:
- `ApiResultConstant`
- `UpmsResultConstant`
- `CmsResultConstant`
- `OssResultConstant`
- `UcenterResultConstant`

---

## Authentication

Most endpoints require authentication. The platform uses Apache Shiro for authentication and authorization.

### SSO Flow

1. Client requests protected resource
2. If not authenticated, redirect to `/sso/index?appid={appid}&backurl={backurl}`
3. User logs in at `/sso/login`
4. System generates authentication code
5. User redirected back with `upms_code` and `upms_username` parameters
6. Client validates code via `/sso/code`

### Permission Checking

Use Shiro annotations for permission checking:

```java
@RequiresPermissions("user:read")
@RequestMapping("/user/list")
public String listUsers() {
    // Only users with "user:read" permission can access
}
```

---

## Best Practices

1. **Always use BaseService methods** for CRUD operations
2. **Use Example classes** for query criteria instead of raw SQL
3. **Implement caching** for frequently accessed data
4. **Use selective updates** (`updateByPrimaryKeySelective`) to avoid overwriting fields
5. **Handle exceptions** properly - BaseController provides unified exception handling
6. **Validate input** before processing
7. **Use pagination** for large datasets
8. **Log important operations** using `insertUpmsLogSelective`

---

## Version Information

- **Java Version**: 1.7+
- **Spring Version**: 4.x
- **MyBatis Version**: 3.x
- **Dubbo Version**: 2.x

---

## Support

For issues and questions, please refer to the project README files in each module directory.

---

*Last Updated: 2024*
