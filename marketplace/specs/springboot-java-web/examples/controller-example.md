# Controller 示例

以下示例仅展示风格，实际代码必须使用当前项目已有包名、响应包装和异常体系。

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    /**
     * 创建用户。<p>
     * 用户名必须唯一，创建成功后返回用户基础信息。
     *
     * @param request 创建用户请求
     * @return 用户信息
     */
    @PostMapping
    public Result<UserResponse> create(@Valid @RequestBody CreateUserRequest request) {
        return Result.success(userService.create(request));
    }

    /**
     * 根据用户ID查询用户详情。
     *
     * @param id 用户ID
     * @return 用户详情
     */
    @GetMapping("/{id}")
    public Result<UserResponse> getById(@PathVariable Long id) {
        return Result.success(userService.getById(id));
    }
}
```

要求：

- Controller 保持轻量。
- 参数校验放在接口边界。
- 业务逻辑交给 Service。
- 使用项目已有统一响应包装。
- 方法应补充清晰注释。
