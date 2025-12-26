# Zheng Platform Module Index

## Overview

This document provides a quick index of all modules, their key APIs, and primary responsibilities.

---

## Module Structure

### 1. zheng-api
**Purpose**: API Gateway and test endpoints

**Key Components**:
- `ApiService` - Main API service interface
- `TestController` - Test endpoints

**Endpoints**:
- `GET /test` - Test endpoint

---

### 2. zheng-upms (User Permission Management System)
**Purpose**: User authentication, authorization, and permission management

**Key Components**:
- `UpmsApiService` - Core permission and user operations
- `UpmsUserService` - User CRUD operations
- `UpmsRoleService` - Role management
- `UpmsPermissionService` - Permission management
- `UpmsSystemService` - System management
- `UpmsOrganizationService` - Organization management
- `UpmsLogService` - Operation logging
- `SSOController` - Single Sign-On authentication
- `ManageController` - Backend management dashboard

**Key APIs**:
- `selectUpmsPermissionByUpmsUserId()` - Get user permissions
- `selectUpmsRoleByUpmsUserId()` - Get user roles
- `selectUpmsUserByUsername()` - Get user by username
- `insertUpmsLogSelective()` - Log operations

**Endpoints**:
- `GET /sso/index` - SSO login page
- `POST /sso/login` - Process login
- `POST /sso/code` - Validate auth code
- `GET /sso/logout` - Logout
- `GET /manage/index` - Admin dashboard

---

### 3. zheng-cms (Content Management System)
**Purpose**: Content management including articles, blogs, Q&A, and pages

**Key Components**:
- `CmsArticleService` - Article management
- `CmsCategoryService` - Category management
- `CmsTagService` - Tag management
- `CmsCommentService` - Comment management
- `CmsSystemService` - CMS system management
- `CmsTopicService` - Topic/special feature management
- `CmsPageService` - Single page management
- `IndexController` - CMS homepage
- `NewsController` - News content
- `BlogController` - Blog content
- `QaController` - Q&A content
- `TopicController` - Topic management
- `PageController` - Single pages
- `SearchController` - Search functionality

**Key APIs**:
- `selectCmsArticlesByCategoryId()` - Get articles by category
- `selectCmsArticlesByTagId()` - Get articles by tag
- `countByCategoryId()` - Count articles in category
- `countByTagId()` - Count articles with tag

**Endpoints**:
- `GET /` - CMS homepage
- `GET /news` - News list
- `GET /news/category/{alias}` - News by category
- `GET /news/tag/{alias}` - News by tag
- `GET /news/article/{id}` - News article detail
- `POST /news/comment/{id}` - Add news comment
- `GET /blog` - Blog list
- `GET /blog/details/{id}` - Blog detail
- `GET /qa` - Q&A homepage
- `GET /qa/question/{id}` - Question detail
- `POST /qa/answer/{id}` - Add answer
- `GET /topic/list` - Topic list
- `GET /topic/{id}` - Topic detail
- `GET /search/{keyword}` - Search articles
- `GET /page/{alias}` - Single page

---

### 4. zheng-pay
**Purpose**: Payment processing integration

**Key Components**:
- `PayPayService` - Payment record management
- `PayInOrderService` - Incoming payment orders
- `PayOutOrderService` - Outgoing payment orders
- `PayMchService` - Merchant management
- `PayTypeService` - Payment type management
- `PayVendorService` - Payment vendor management
- `AlipayController` - Alipay integration

**Key APIs**:
- Standard BaseService CRUD operations

**Endpoints**:
- `POST /alipay/pay` - Create Alipay payment

---

### 5. zheng-oss (Object Storage Service)
**Purpose**: File upload and storage management

**Key Components**:
- `AliyunOssService` - Aliyun OSS service
- `AliyunOssController` - OSS API endpoints

**Key APIs**:
- `policy()` - Generate upload policy and signature

**Endpoints**:
- `GET /aliyun/oss/policy` - Get upload policy
- `POST /aliyun/oss/callback` - Upload callback

---

### 6. zheng-ucenter (User Center)
**Purpose**: User registration, login, and profile management

**Key Components**:
- `UcenterUserService` - User management
- `UcenterUserDetailsService` - User details
- `UcenterOauthService` - OAuth management
- `UcenterUserLogService` - User activity logging
- `SignController` - Registration and authentication

**Key APIs**:
- Standard BaseService CRUD operations

**Endpoints**:
- `GET /signup` - Registration page
- `POST /signup` - Register user
- `GET /signin` - Login page
- `POST /signin` - Login user
- `GET /signout` - Logout
- `GET /password_reset` - Password reset page

---

### 7. zheng-common
**Purpose**: Common utilities and base classes

**Key Components**:
- `BaseController` - Base controller class
- `BaseService` - Base service interface
- `BaseResult` - Standard response wrapper
- `RedisUtil` - Redis cache utilities
- `RequestUtil` - HTTP request utilities
- `Paginator` - Pagination utility
- `PropertiesFileUtil` - Properties file utilities
- `MD5Util` - MD5 encryption
- `AESUtil` - AES encryption
- `CaptchaUtil` - Captcha generation
- `CookieUtil` - Cookie utilities
- `EhCacheUtil` - EhCache utilities

**Key Utilities**:
- `RedisUtil.get()` - Get from cache
- `RedisUtil.set()` - Set cache with expiration
- `RequestUtil.getIpAddr()` - Get client IP
- `Paginator` - Pagination helper

---

## Service Layer Architecture

All services follow a consistent pattern:

```
*-rpc-api/          - Service interfaces (contracts)
*-rpc-service/       - Service implementations
*-web/ or *-server/  - Web controllers (REST endpoints)
*-dao/              - Data access layer (MyBatis mappers)
```

---

## Common Service Methods

All services extending `BaseService` provide:

### Query Methods
- `countByExample()` - Count matching records
- `selectByExample()` - Select all matching records
- `selectByPrimaryKey()` - Select by ID
- `selectByExampleForStartPage()` - Pagination (page-based)
- `selectByExampleForOffsetPage()` - Pagination (offset-based)
- `selectFirstByExample()` - Select first matching record

### Modification Methods
- `insert()` - Insert record
- `insertSelective()` - Insert (only non-null fields)
- `updateByPrimaryKey()` - Update by ID
- `updateByPrimaryKeySelective()` - Update (only non-null fields)
- `deleteByPrimaryKey()` - Delete by ID
- `deleteByPrimaryKeys()` - Delete multiple by IDs

---

## Authentication & Authorization

### SSO Flow
1. Client requests protected resource
2. Redirect to `/sso/index?appid={appid}&backurl={backurl}`
3. User logs in at `/sso/login`
4. System generates authentication code
5. Redirect back with `upms_code` and `upms_username`
6. Validate code via `/sso/code`

### Permission Checking
- Use Shiro annotations: `@RequiresPermissions("resource:action")`
- Check user permissions via `UpmsApiService.selectUpmsPermissionByUpmsUserId()`

---

## Response Format

All API responses follow standard format:

```json
{
    "code": 1,           // 1 = success, others = error
    "message": "success",
    "data": { ... }      // Response payload
}
```

---

## Module Dependencies

```
zheng-common
    ↑
    ├── zheng-api
    ├── zheng-upms
    ├── zheng-cms
    ├── zheng-pay
    ├── zheng-oss
    └── zheng-ucenter
```

---

## Quick Links

- **Full API Documentation**: See `API_DOCUMENTATION.md`
- **Quick Reference**: See `API_QUICK_REFERENCE.md`
- **Module READMEs**: See individual module directories

---

## Module Status

| Module | Status | Description |
|--------|--------|-------------|
| zheng-api | ✅ Active | API gateway and testing |
| zheng-upms | ✅ Active | User and permission management |
| zheng-cms | ✅ Active | Content management system |
| zheng-pay | ✅ Active | Payment processing |
| zheng-oss | ✅ Active | Object storage service |
| zheng-ucenter | ✅ Active | User center |
| zheng-common | ✅ Active | Common utilities |
| zheng-wechat | ⚠️ Partial | WeChat integration (not fully documented) |
| zheng-admin | ⚠️ Partial | Admin UI (not fully documented) |
| zheng-shop | ⚠️ Partial | E-commerce (not fully documented) |
| zheng-oa | ⚠️ Partial | Office automation (not fully documented) |
| zheng-eoms | ⚠️ Partial | Enterprise operations (not fully documented) |
| zheng-im | ⚠️ Partial | Instant messaging (not fully documented) |

---

*Last Updated: 2024*
