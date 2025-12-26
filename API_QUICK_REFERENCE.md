# Zheng Platform API Quick Reference

## Quick Reference Guide

### BaseService Common Operations

```java
// Count records
int count = service.countByExample(example);

// Select all
List<Entity> list = service.selectByExample(example);

// Select by ID
Entity entity = service.selectByPrimaryKey(id);

// Select with pagination (page-based)
List<Entity> list = service.selectByExampleForStartPage(example, pageNum, pageSize);

// Select with pagination (offset-based)
List<Entity> list = service.selectByExampleForOffsetPage(example, offset, limit);

// Insert
int result = service.insert(entity);

// Insert selective (only non-null fields)
int result = service.insertSelective(entity);

// Update
int result = service.updateByPrimaryKey(entity);

// Update selective (only non-null fields)
int result = service.updateByPrimaryKeySelective(entity);

// Delete by ID
int result = service.deleteByPrimaryKey(id);

// Delete multiple
int result = service.deleteByPrimaryKeys("1,2,3");
```

### Example Query Patterns

```java
// Create example
EntityExample example = new EntityExample();

// Simple criteria
example.createCriteria()
    .andFieldEqualTo(value)
    .andStatusEqualTo((byte) 1);

// Multiple criteria (OR)
EntityExample.Criteria criteria1 = example.createCriteria();
criteria1.andField1EqualTo(value1);

EntityExample.Criteria criteria2 = example.createCriteria();
criteria2.andField2EqualTo(value2);
example.or(criteria2);

// Ordering
example.setOrderByClause("field1 asc, field2 desc");

// Limit
example.setLimit(10);
example.setOffset(0);
```

### Common REST Endpoints

#### UPMS (User Permission Management)
```
GET  /sso/index?appid={appid}&backurl={url}    - SSO login page
POST /sso/login                                 - Process login
POST /sso/code                                  - Validate code
GET  /sso/logout                                - Logout
GET  /manage/index                              - Admin dashboard
```

#### CMS (Content Management)
```
GET  /                                          - CMS homepage
GET  /news                                      - News list
GET  /news/category/{alias}                     - Articles by category
GET  /news/tag/{alias}                          - Articles by tag
GET  /news/article/{id}                         - Article detail
POST /news/comment/{id}                         - Add comment
GET  /blog                                      - Blog list
GET  /blog/details/{id}                         - Blog detail
GET  /search/{keyword}                          - Search articles
GET  /topic/list                                - Topic list
GET  /topic/{id}                                - Topic detail
GET  /qa                                        - Q&A homepage
GET  /qa/category/{alias}                       - Q&A by category
GET  /qa/tag/{alias}                            - Q&A by tag
GET  /qa/question/{id}                          - Question detail
POST /qa/answer/{id}                            - Add answer
GET  /page/{alias}                              - Single page
```

#### Payment
```
POST /alipay/pay                                - Create Alipay payment
```

#### OSS (Object Storage)
```
GET  /aliyun/oss/policy?callback={fn}           - Get upload policy
POST /aliyun/oss/callback                       - Upload callback
```

#### User Center
```
GET  /signup                                    - Registration page
POST /signup                                    - Register user
GET  /signin                                    - Login page
POST /signin                                    - Login user
GET  /signout                                   - Logout
GET  /password_reset                            - Password reset page
```

### Response Format

```java
// Success
new BaseResult(1, "success", data)

// Error
new BaseResult(0, "error message", null)

// Using constants
new ApiResult(ApiResultConstant.SUCCESS, data)
```

### Redis Operations

```java
// Get
String value = RedisUtil.get("key");

// Set with expiration
RedisUtil.set("key", "value", 3600);

// List push
RedisUtil.lpush("list:key", "value");
```

### Controller Patterns

```java
@Controller
@RequestMapping("/resource")
public class ResourceController extends BaseController {
    
    @Autowired
    private ResourceService resourceService;
    
    // List with pagination
    @RequestMapping(value = "", method = RequestMethod.GET)
    public String list(@RequestParam(defaultValue = "1") int page,
                       HttpServletRequest request,
                       Model model) {
        ResourceExample example = new ResourceExample();
        int rows = 10;
        List<Resource> list = resourceService.selectByExampleForOffsetPage(
            example, (page - 1) * rows, rows);
        long total = resourceService.countByExample(example);
        Paginator paginator = new Paginator(total, page, rows, request);
        model.addAttribute("list", list);
        model.addAttribute("paginator", paginator);
        return thymeleaf("/resource/list");
    }
    
    // Detail
    @RequestMapping(value = "/{id}", method = RequestMethod.GET)
    public String detail(@PathVariable("id") Integer id, Model model) {
        Resource resource = resourceService.selectByPrimaryKey(id);
        model.addAttribute("resource", resource);
        return thymeleaf("/resource/detail");
    }
    
    // Create
    @RequestMapping(value = "", method = RequestMethod.POST)
    @ResponseBody
    public Object create(@RequestBody Resource resource) {
        int result = resourceService.insertSelective(resource);
        return new BaseResult(1, "success", result);
    }
    
    // Update
    @RequestMapping(value = "/{id}", method = RequestMethod.PUT)
    @ResponseBody
    public Object update(@PathVariable("id") Integer id,
                        @RequestBody Resource resource) {
        resource.setId(id);
        int result = resourceService.updateByPrimaryKeySelective(resource);
        return new BaseResult(1, "success", result);
    }
    
    // Delete
    @RequestMapping(value = "/{id}", method = RequestMethod.DELETE)
    @ResponseBody
    public Object delete(@PathVariable("id") Integer id) {
        int result = resourceService.deleteByPrimaryKey(id);
        return new BaseResult(1, "success", result);
    }
}
```

### Service Implementation Pattern

```java
@Service
public class ResourceServiceImpl extends BaseServiceImpl<Resource, ResourceExample>
        implements ResourceService {
    
    @Autowired
    private ResourceMapper resourceMapper;
    
    @Override
    public void initMapper() {
        baseMapper = resourceMapper;
    }
    
    // Custom methods
    @Override
    public List<Resource> customMethod(Integer param) {
        // Custom implementation
        return resourceMapper.selectCustom(param);
    }
}
```

### Exception Handling

```java
// BaseController automatically handles:
// - UnauthorizedException -> /403.jsp
// - InvalidSessionException -> /error.jsp
// - Other exceptions -> /error.jsp

// For AJAX requests, exception info is added to request attributes
```

### View Rendering

```java
// JSP view
return jsp("/path/to/view");

// Thymeleaf view
return thymeleaf("/path/to/view");
```

### Permission Checking

```java
// Require permission
@RequiresPermissions("resource:read")
@RequestMapping("/resource/list")
public String list() { ... }

// Require role
@RequiresRoles("admin")
@RequestMapping("/admin")
public String admin() { ... }
```

### Logging

```java
private static Logger _log = LoggerFactory.getLogger(MyClass.class);

_log.debug("Debug message");
_log.info("Info message");
_log.warn("Warning message");
_log.error("Error message", exception);
```

### Common Utilities

```java
// Get client IP
String ip = RequestUtil.getIpAddr(request);

// Get property
PropertiesFileUtil util = PropertiesFileUtil.getInstance();
String value = util.get("property.key");

// Pagination
Paginator paginator = new Paginator(total, page, rows, request);
```

### Module Structure

```
module-name/
├── module-name-rpc-api/        # Service interfaces
├── module-name-rpc-service/    # Service implementations
├── module-name-web/            # Web controllers (or module-name-server)
└── module-name-dao/            # Data access layer
```

### Common Annotations

```java
@Controller                    // Spring MVC controller
@RequestMapping("/path")       // Request mapping
@ResponseBody                  // Return JSON response
@Autowired                     // Dependency injection
@PathVariable("id")            // Path variable
@RequestParam("name")          // Request parameter
@RequestBody                   // Request body (JSON)
@RequiresPermissions("perm")   // Shiro permission check
@Api(value = "...")            // Swagger API documentation
@ApiOperation(value = "...")   // Swagger operation documentation
```

### Database Transaction

```java
@Transactional
public void transactionalMethod() {
    // Multiple database operations
    // All succeed or all fail
}
```

### Cache Pattern

```java
public Entity getEntity(Integer id) {
    String cacheKey = "entity:" + id;
    String cached = RedisUtil.get(cacheKey);
    
    if (cached != null) {
        return JSON.parseObject(cached, Entity.class);
    }
    
    Entity entity = service.selectByPrimaryKey(id);
    
    if (entity != null) {
        RedisUtil.set(cacheKey, JSON.toJSONString(entity), 3600);
    }
    
    return entity;
}
```

---

## Common Patterns Summary

1. **CRUD Operations**: Use BaseService methods
2. **Queries**: Use Example classes with criteria
3. **Pagination**: Use `selectByExampleForOffsetPage` or `selectByExampleForStartPage`
4. **Updates**: Prefer `updateByPrimaryKeySelective` over `updateByPrimaryKey`
5. **Inserts**: Use `insertSelective` for partial inserts
6. **Caching**: Check Redis first, then database
7. **Error Handling**: Let BaseController handle exceptions
8. **Responses**: Use BaseResult for consistent API responses
9. **Views**: Use `thymeleaf()` for Thymeleaf templates, `jsp()` for JSP
10. **Permissions**: Use Shiro annotations for authorization

---

*For detailed documentation, see API_DOCUMENTATION.md*
