## JPA增删改查示例
### DAO层
```java
public interface UserDao extends XbootBaseDao<User,String> {
        
    /**
    * 通过用户名和状态获取用户
    * @param username
    * @param status
    * @return
    */
    List<User> findByUsernameAndStatus(String username, Integer status);
}
```
= "select * from t_user where username = username and status = status"

更多JPA示例详见 [Spring Data JPA官网文档](https://docs.spring.io/spring-data/jpa/docs/2.0.6.RELEASE/reference/html/#jpa.query-methods.query-creation)

### Service层
```java
public interface UserService extends XbootBaseService<User,String> {
         
    /**
    * 通过用户名获取用户
    * @param username
    * @return
    */
    User findByUsername(String username);      

    /**
    * 多条件分页获取用户
    * @param user
    * @return
    */
    Page<User> findByCondition(User user, Pageable pageable);
}
```

### ServiceImpl层：
```java
@Service
@Transactional
public class UserServiceImpl implements UserService {

    @Autowired
    private UserDao userDao;

    @Override
    public UserDao getRepository() {
        return userDao;
    }

    @Override
    public User findByUsername(String username) {
        
        List<User> list = userDao.findByUsernameAndStatus(username, CommonConstant.USER_STATUS_NORMAL);
        if(list!=null&&list.size()>0){
            return list.get(0);
        }
        return null;
    }

    @Override
    public Page<User> findByCondition(User user, Pageable pageable) {

        return userDao.findAll(new Specification<User>() {
            @Nullable
            @Override
            public Predicate toPredicate(Root<User> root, CriteriaQuery<?> cq, CriteriaBuilder cb) {

                Path<String> usernameField = root.get("username");
                Path<String> mobileField = root.get("mobile");
                Path<String> emailField = root.get("email");
                Path<Integer> sexField=root.get("sex");
                Path<String> departmentIdField = root.get("departmentId");
                Path<Date> createTimeField = root.get("createTime");

                List<Predicate> list = new ArrayList<Predicate>();

                //模糊搜素
                if(StrUtil.isNotBlank(user.getUsername())){
                    list.add(cb.like(usernameField,'%'+user.getUsername()+'%'));
                }

                //性别
                if(user.getSex()!=null){
                    list.add(cb.equal(sexField,user.getSex()));
                }

                //补充示例 between查询
                list.add(cb.between(createTimeField, 起始时间, 结束时间);
                
                //补充示例 or查询
                if(StrUtil.isNotBlank(搜索词)){
                    Predicate p1 = cb.like(mobileField,'%'+搜索词+'%');
                    Predicate p2 = cb.like(emailField,'%'+搜索词+'%');
                    list.add(cb.or(p1, p2));
                }

                //补充示例 in查询
                List<String> ids = new ArrayList();
                list.add(departmentIdField.in(ids));

                Predicate[] arr = new Predicate[list.size()];
                cq.where(list.toArray(arr));
                return null;
            }
        }, pageable);
    }
}
```
### Controller层：
```java
@RestController
@RequestMapping("/user")
public class UserController extends XbootBaseController<User, String> {
        
    @Autowired
    private UserService userService;
        
    @Override
    public UserService getService() {
        return userService;
    }

    @RequestMapping(value = "/getByCondition", method = RequestMethod.GET)
    @ApiOperation(value = "多条件分页获取用户列表")
    public Result<Page<User>> getByCondition(@ModelAttribute User user,
                                             @ModelAttribute SearchVo searchVo,
                                             @ModelAttribute PageVo pageVo){
    
        Page<User> page = userService.findByCondition(user, searchVo, PageUtil.initPage(pageVo));
        return new ResultUtil<Page<User>>().setData(page);
    }
}
```
## Mybaiti-Plus增删改查示例
- DAO层
~~~java
public interface UserMapper extends BaseMapper<User> {

}
~~~
- Service层
~~~
public interface IUserService extends IService<User> {

}
~~~

- ServiceImpl层：
~~~
@Service
public class IUserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {

    @Autowired
    private UserMapper userMapper;

}
~~~
- Controller层：
~~~
@RestController
@RequestMapping("/xboot/user")
public class UserController {

    @Autowired
    private IUserService iUserService;

    @RequestMapping(value = "/getByPage", method = RequestMethod.GET)
    @ApiOperation(value = "分页获取")
    public Result<Page<User>> getByPage(@ModelAttribute PageVo page){

        Page<User> data = iStudentService.selectPage(PageUtil.initMpPage(page));
        return new ResultUtil<Page<User>>().setData(data);
    }

    @RequestMapping(value = "/getByCondition", method = RequestMethod.GET)
    @ApiOperation(value = "多条件分页获取")
    public Result<User> save(@ModelAttribute User user){
    
        EntityWrapper<User> ew = new EntityWrapper<User>();
        ew.where("username={0}", "'Exrick'").and("id=1")
                .orNew("status={0}", "0").or("status=1")
                .notLike("user_nickname", "notvalue")
                .andNew("type=0").like("hhh", "ddd")
                .andNew("password=123456").isNotNull("n1,n2").isNull("n3")
                .groupBy("x1").groupBy("x2,x3")
                .having("x1=11").having("x3=433")
                .orderBy("dd").orderBy("d1,d2");
        Page<User> data = iUserService.selectPage(PageUtil.initMpPage(page), ew);
        return new ResultUtil<User>().setData(e);
    }

    // 补充常用增删改查方法示例
    // 单条
    User user = iUserService.selectById(id);
    // 所有
    List<User> list = iUserService.selectList(new EntityWrapper<>());
    // 编辑或保存
    iUserService.insertOrUpdate(student))
    // 通过id删除
    iUserService.deleteById(id);
    其他自行查看接口方法以及官方文档...
}
~~~