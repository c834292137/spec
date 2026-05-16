# Service 示例

以下示例仅展示风格，实际代码必须使用当前项目已有异常类、响应对象、转换器和工具类。

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserMapper userMapper;

    /**
     * 创建用户。<p>
     * 用户名必须唯一，创建后默认启用。
     *
     * @param request 创建用户请求
     * @return 用户信息
     */
    @Transactional(rollbackFor = Exception.class)
    public UserResponse create(CreateUserRequest request) {
        UserEntity existing = userMapper.selectByUsername(request.getUsername());
        if (existing != null) {
            throw new BusinessException("用户名已存在");
        }

        UserEntity entity = new UserEntity();
        entity.setUsername(request.getUsername());
        entity.setStatus(UserStatus.ENABLED.getCode());
        userMapper.insert(entity);

        return toResponse(entity);
    }

    /**
     * 根据用户ID查询用户详情。
     *
     * @param id 用户ID
     * @return 用户详情
     */
    public UserResponse getById(Long id) {
        UserEntity entity = userMapper.selectById(id);
        if (entity == null) {
            throw new BusinessException("用户不存在");
        }
        return toResponse(entity);
    }

    /**
     * 转换用户响应对象。
     *
     * @param entity 用户持久化对象
     * @return 用户响应对象
     */
    private UserResponse toResponse(UserEntity entity) {
        UserResponse response = new UserResponse();
        response.setId(entity.getId());
        response.setUsername(entity.getUsername());
        response.setStatus(entity.getStatus());
        return response;
    }
}
```

要求：

- 业务校验放在 Service。
- 事务边界放在 Service。
- 转换逻辑优先复用项目已有 converter。
- 异常使用项目已有异常体系。
- 重要方法补充方法注释。
