# MyBatis 示例

Mapper 接口示例：

```java
@Mapper
public interface UserMapper {

    /**
     * 根据用户ID查询用户。
     *
     * @param id 用户ID
     * @return 用户实体
     */
    UserEntity selectById(@Param("id") Long id);

    /**
     * 根据用户名查询用户。
     *
     * @param username 用户名
     * @return 用户实体
     */
    UserEntity selectByUsername(@Param("username") String username);

    /**
     * 新增用户。
     *
     * @param entity 用户实体
     * @return 影响行数
     */
    int insert(UserEntity entity);
}
```

XML 示例：

```xml
<select id="selectByUsername" resultType="com.example.UserEntity">
    select
        id,
        username,
        status,
        created_time,
        updated_time
    from sys_user
    where username = #{username}
      and deleted = 0
</select>
```

要求：

- 值参数使用 `#{}`。
- `${}` 只能用于白名单字段。
- SQL 保持可读。
- 查询应包含软删除、租户、数据权限等项目要求条件。
- Mapper 方法应补充方法注释。
