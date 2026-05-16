# JPA 示例

Entity 示例：

```java
@Entity
@Table(name = "sys_user")
@Getter
@Setter
@NoArgsConstructor
public class UserEntity {

    /** 用户ID */
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    /** 用户名 */
    @Column(name = "username", nullable = false)
    private String username;

    /** 用户状态：1-启用，0-禁用 */
    @Column(name = "status", nullable = false)
    private Integer status;
}
```

Repository 示例：

```java
public interface UserRepository extends JpaRepository<UserEntity, Long> {

    /**
     * 根据用户名查询用户。
     *
     * @param username 用户名
     * @return 用户实体
     */
    Optional<UserEntity> findByUsername(String username);
}
```

要求：

- Entity 字段应有业务含义注释。
- 谨慎在 JPA Entity 上使用 `@Data`。
- 避免懒加载导致序列化或事务外访问异常。
- 不要随意修改级联行为。
- 不建议直接把复杂 Entity 返回给前端。
