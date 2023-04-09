## neko_convenient接口文档

### 1 member用户微服务

- api均以微服务名开头从 gateway 访问微服务，去掉微服务名直接访问微服务



#### 1.1 MemberInfoController

##### 1.1.1 用户登录

- post请求，url传参

```bash
$baseUrl/member/member_info/log_in
```



- 参数

| 参数名       | 参数含义 |
| ------------ | -------- |
| userName     | 用户名   |
| userPassword | 密码     |



- 示例

```bash
$baseUrl/member/member_info/log_in?userName=$userName&userPassword=$userPassword
```



- 响应格式

```json
{
    "result": {
        "uid": "1642067605873348610",
        "userName": "NEKO",
        "sourceName": null,
        "userImagePath": null,
        "weightTypes": [
            "base"
        ],
        "roleTypes": [
            "user"
        ],
        "token": "de98e0a5-7332-4962-9681-8ae7c10626fb",
        "gender": null,
        "source": null,
        "realName": null,
        "idCardNumber": null,
        "phone": null,
        "mail": null,
        "level": 0,
        "point": 0,
        "isBan": false,
        "isDelete": false,
        "createTime": "2023-04-01T15:33:20",
        "updateTime": "2023-04-01T15:33:20"
    },
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.1.2 用户注册

- post请求，url传参

```bash
$baseURl/member/member_info/register
```



- 参数

| 参数名       | 参数含义 |
| ------------ | -------- |
| userName     | 用户名   |
| userPassword | 密码     |
| email        | 邮箱     |
| code         | 验证码   |



- 示例

```bash
$baseUrl/member/member_info/register?userName=koori&userPassword=Liekonggenji2&email=2665249580@qq.com&code=548822
```



- 响应格式

```json
{
    "result": 1,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.1.3 确认用户名是否重复

- get请求，url传参

```bash
$baseUrl/member/member_info/user_name_is_repeat
```



- 参数

| 参数名   | 参数含义 |
| -------- | -------- |
| userName | 用户名   |



- 示例

```bash
$baseUrl/member/member_info/user_name_is_repeat?userName=$userName
```



- 响应结果

```json
{
    "result": true,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.1.4 发送注册邮件

- post请求

```bash
$baseUrl/member/member_info/send_register_mail
```



- 参数

| 参数名 | 参数含义   |
| ------ | ---------- |
| mail   | 接收者邮件 |



- 示例

```bash
$baseUrl/member/member_info/send_register_mail?mail=$mail
```



- 响应格式

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



#### 1.2 AdminInfoController

##### 1.2.1 管理员登录

- post请求，url传参

```bash
$baseUrl/member/admin_info/log_in
```



- 参数

| 参数名       | 参数含义 |
| ------------ | -------- |
| userName     | 用户名   |
| userPassword | 密码     |



- 示例

```bash
$baseUrl/member/admin_info/log_in?userName=$userName&userPassword=$userPassword
```



- 响应格式

```json
{
    "result": {
        "adminId": "1642398369596944385",
        "userName": "NEKO",
        "userImagePath": null,
        "token": "2ee7d0a6-8317-43ea-8641-2dd5375db8be",
        "weightTypes": [
            "*"
        ],
        "roleTypes": [
            "*"
        ],
        "operateAdminId": null,
        "isDelete": false,
        "createTime": "2023-04-01T21:17:37",
        "updateTime": "2023-04-01T21:17:41"
    },
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.2.2 新增管理员

- put请求，请求体传参
- 需要 root 角色
- 需要登录状态

```bash
$baseUrl/member/admin_info/new_admin
```



- 参数

| 参数名       | 参数含义     |
| ------------ | ------------ |
| userName     | 用户名       |
| userPassword | 密码         |
| roleIds      | 角色id，数组 |



- 示例

```json
{
    "userName": "$userName",
    "userPassword": "$userPassword",
    "roleIds": [5, 15]
}
```



- 响应格式

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.2.3 确认用户名是否重复

- get请求，url传参
- 需要root角色
- 需要登录状态

```bash
$baseUrl/member/admin_info/user_name_is_repeat?userName=NEKO
```



- 参数

| 参数名   | 参数含义 |
| -------- | -------- |
| userName | 用户名   |



- 示例

```bash
$baseUrl/member/admin_info/user_name_is_repeat?userName=NEKO
```



- 响应格式

```json
{
    "result": true,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



#### 1.3 UserWeightController

##### 1.3.1 新增权限

- put请求，url传参
- 需要 admin 角色
- 需要登录状态

```bash
$baseUrl/member/user_weight/new_user_weight
```



- 参数

| 参数名     | 参数含义 |
| ---------- | -------- |
| weightType | 权限名   |



- 示例

```bash
$baseUrl/member/user_weight/new_user_weight?weightType=$weightType
```



- 响应状态

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.3.2 分页查询权限信息

- post请求，请求体传参
- 需要 admin 角色
- 需要登录状态

```bash
$baseUrl/member/user_weight/weight_info
```



- 参数

| 参数名      | 参数含义         |
| ----------- | ---------------- |
| queryWords  | 查询关键字，可选 |
| currentPage | 当前页数         |
| limited     | 每页数量         |



- 示例

```json
{
    "currentPage": 1,
    "limited": 8
}
```



- 响应格式

```json
{
    "result": {
        "records": [
            {
                "weightId": 1,
                "weightType": "base",
                "createTime": "2023-03-27T16:03:51",
                "updateTime": "2023-03-27T16:03:54"
            },
            {
                "weightId": 2,
                "weightType": "*",
                "createTime": "2023-04-01T21:18:11",
                "updateTime": "2023-04-01T21:18:14"
            },
            {
                "weightId": 3,
                "weightType": "high_read",
                "createTime": "2023-04-01T21:24:27",
                "updateTime": "2023-04-01T21:24:29"
            },
            {
                "weightId": 4,
                "weightType": "high_write",
                "createTime": "2023-04-01T21:24:43",
                "updateTime": "2023-04-01T21:24:46"
            },
            {
                "weightId": 5,
                "weightType": "root_read",
                "createTime": "2023-04-02T13:37:23",
                "updateTime": "2023-04-02T13:37:26"
            },
            {
                "weightId": 6,
                "weightType": "root_write",
                "createTime": "2023-04-02T13:37:34",
                "updateTime": "2023-04-02T13:37:36"
            }
        ],
        "total": 6,
        "size": 8,
        "current": 1,
        "orders": [],
        "optimizeCountSql": true,
        "searchCount": true,
        "maxLimit": null,
        "countId": null,
        "pages": 1
    },
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.4.4 查询指定roleId还未绑定权限信息

- post请求，url传参
- 需要 admin 角色
- 需要登录状态

```bash
$baseUrl/member/user_weight/unbind_weight_info
```



- 参数

| 参数名 | 参数含义 |
| ------ | -------- |
| roleId | 角色id   |



- 示例

```bash
$baseUrl/member/user_weight/unbind_weight_info?roleId=1
```



- 响应格式

```json
{
    "result": [
        {
            "weightId": 2,
            "weightType": "*",
            "createTime": "2023-04-01T21:18:11",
            "updateTime": "2023-04-01T21:18:14"
        },
        {
            "weightId": 3,
            "weightType": "high_read",
            "createTime": "2023-04-01T21:24:27",
            "updateTime": "2023-04-01T21:24:29"
        },
        {
            "weightId": 4,
            "weightType": "high_write",
            "createTime": "2023-04-01T21:24:43",
            "updateTime": "2023-04-01T21:24:46"
        },
        {
            "weightId": 5,
            "weightType": "root_read",
            "createTime": "2023-04-02T13:37:23",
            "updateTime": "2023-04-02T13:37:26"
        },
        {
            "weightId": 6,
            "weightType": "root_write",
            "createTime": "2023-04-02T13:37:34",
            "updateTime": "2023-04-02T13:37:36"
        }
    ],
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



#### 1.4 UserRoleController

##### 1.4.1 新增角色

- put请求，url传参
- 需要 root 角色
- 需要登录状态

```bash
$baseUrl/member/user_role/new_user_role
```



- 参数

| 参数名   | 参数含义 |
| -------- | -------- |
| roleType | 角色名   |



- 示例

```bash
$baseUrl/member/user_role/new_user_role?roleType=koori
```



- 响应状态

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.4.2 分页查询角色信息

- post请求，请求体传参
- 需要admin角色
- 需要登录状态

```bash
$baseUrl/member/user_role/role_info
```



- 参数

| 参数名      | 参数含义         |
| ----------- | ---------------- |
| queryWords  | 查询关键字，可选 |
| currentPage | 当前页数         |
| limited     | 每页数量         |



- 示例

```json
{
    "currentPage": 1,
    "limited": 8
}
```



- 响应状态

```json
{
    "result": {
        "records": [
            {
                "roleId": 1,
                "roleType": "user",
                "createTime": "2023-03-27T16:03:21",
                "updateTime": "2023-03-27T16:03:24"
            },
            {
                "roleId": 2,
                "roleType": "*",
                "createTime": "2023-04-01T21:17:57",
                "updateTime": "2023-04-01T21:18:00"
            },
            {
                "roleId": 3,
                "roleType": "admin",
                "createTime": "2023-04-01T21:21:11",
                "updateTime": "2023-04-01T21:21:13"
            },
            {
                "roleId": 4,
                "roleType": "root",
                "createTime": "2023-04-02T13:36:49",
                "updateTime": "2023-04-02T13:36:52"
            }
        ],
        "total": 4,
        "size": 8,
        "current": 1,
        "orders": [],
        "optimizeCountSql": true,
        "searchCount": true,
        "maxLimit": null,
        "countId": null,
        "pages": 1
    },
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.4.3 查询管理员角色信息

- post请求，无参数
- 需要root角色
- 需要登录状态

```bash
$baseUrl/member/user_role/admin_role_info
```



- 响应格式

```json
{
    "result": [
        {
            "roleId": 2,
            "roleType": "*",
            "isAdmin": true,
            "createTime": "2023-04-01T21:17:57",
            "updateTime": "2023-04-01T21:18:00"
        },
        {
            "roleId": 3,
            "roleType": "admin",
            "isAdmin": true,
            "createTime": "2023-04-01T21:21:11",
            "updateTime": "2023-04-01T21:21:13"
        },
        {
            "roleId": 4,
            "roleType": "root",
            "isAdmin": true,
            "createTime": "2023-04-02T13:36:49",
            "updateTime": "2023-04-02T13:36:52"
        }
    ],
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



#### 1.5 WeightRoleRelationController

##### 1.5.1 新增权重，角色关系

- put请求，请求体传参
- 需要 root 角色
- 需要登录状态

```bash
$baseUrl/member/weight_role_relation/new_relations
```



- 参数

| 参数名    | 参数含义     |
| --------- | ------------ |
| roleId    | 角色id       |
| weightIds | 权限id，数组 |



- 示例

```json
{
    "roleId": 1,
    "weightIds": [5, 15]
}
```



- 响应格式

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.5.2 获指定roleId权限，角色关系

- post请求，url传参
- 需要admin权限
- 需要登录状态

```bash
$baseUrl/member/weight_role_relation/relation_info_by_role_id
```



- 参数

| 参数名 | 参数含义 |
| ------ | -------- |
| roleId | 角色id   |



- 示例

```bash
$baseUrl/member/weight_role_relation/relation_info_by_role_id?roleId=1
```



- 响应格式

```json
{
    "result": [
        {
            "relationId": 1,
            "weightId": 1,
            "weightType": "base",
            "roleId": 1,
            "roleType": "user",
            "createTime": "2023-03-27T16:04:06",
            "updateTime": "2023-03-27T16:04:08"
        }
    ],
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 1.5.3 获指定uid权限，角色关系

- post请求，url传参
- 建议只提供给微服务远程调用

```bash
$baseUrl/member/weight_role_relation/relation_info_by_uid
```



- 参数

| 参数名 | 参数含义 |
| ------ | -------- |
| uid    | uid      |



- 示例

```bash
$baseUrl/member/weight_role_relation/relation_info_by_uid?uid=1642067605873348610
```



- 响应格式

```json
{
    "result": [
        {
            "relationId": 1,
            "weightId": 1,
            "weightType": "base",
            "roleId": 1,
            "roleType": "user",
            "createTime": "2023-03-27T16:04:06",
            "updateTime": "2023-03-27T16:04:08"
        }
    ],
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



### 2 product商品微服务

#### 2.1 CategoryInfoController

##### 2.1.1 获取层级商品分类信息

- get请求

```bash
$baseUrl/product/category_Info/level_category_info
```



- 响应格式
- level只有0-2

```json
{
    "result": [
        {
            "categoryId": 1,
            "parentId": null,
            "level": 0,
            "categoryName": "食品",
            "createTime": "2023-03-29T15:46:35",
            "updateTime": "2023-03-29T15:46:37",
            "child": [
                {
                    "categoryId": 5,
                    "parentId": 1,
                    "level": 1,
                    "categoryName": "生鲜",
                    "createTime": "2023-03-29T15:54:40",
                    "updateTime": "2023-03-29T15:54:43",
                    "child": [
                        {
                            "categoryId": 8,
                            "parentId": 5,
                            "level": 2,
                            "categoryName": "禽类",
                            "createTime": "2023-03-29T15:57:55",
                            "updateTime": "2023-03-29T15:57:57",
                            "child": []
                        },
                        {
                            "categoryId": 9,
                            "parentId": 5,
                            "level": 2,
                            "categoryName": "蔬菜",
                            "createTime": "2023-03-29T15:58:29",
                            "updateTime": "2023-03-29T15:58:31",
                            "child": []
                        },
                        {
                            "categoryId": 10,
                            "parentId": 5,
                            "level": 2,
                            "categoryName": "水果",
                            "createTime": "2023-03-29T15:58:40",
                            "updateTime": "2023-03-29T15:58:45",
                            "child": []
                        }
                    ]
                },
                {
                    "categoryId": 6,
                    "parentId": 1,
                    "level": 1,
                    "categoryName": "熟食",
                    "createTime": "2023-03-29T15:55:04",
                    "updateTime": "2023-03-29T15:55:07",
                    "child": []
                },
                {
                    "categoryId": 7,
                    "parentId": 1,
                    "level": 1,
                    "categoryName": "包装食品",
                    "createTime": "2023-03-29T15:57:40",
                    "updateTime": "2023-03-29T15:57:42",
                    "child": []
                }
            ]
        },
        {
            "categoryId": 2,
            "parentId": null,
            "level": 0,
            "categoryName": "生活",
            "createTime": "2023-03-29T15:52:30",
            "updateTime": "2023-03-29T15:52:32",
            "child": [
                {
                    "categoryId": 11,
                    "parentId": 2,
                    "level": 1,
                    "categoryName": "衣物",
                    "createTime": "2023-03-29T15:59:21",
                    "updateTime": "2023-03-29T15:59:23",
                    "child": [
                        {
                            "categoryId": 13,
                            "parentId": 11,
                            "level": 2,
                            "categoryName": "短袖",
                            "createTime": "2023-03-29T16:01:34",
                            "updateTime": "2023-03-29T16:01:36",
                            "child": []
                        }
                    ]
                },
                {
                    "categoryId": 12,
                    "parentId": 2,
                    "level": 1,
                    "categoryName": "工具",
                    "createTime": "2023-03-29T16:00:36",
                    "updateTime": "2023-03-29T16:00:40",
                    "child": [
                        {
                            "categoryId": 14,
                            "parentId": 12,
                            "level": 2,
                            "categoryName": "清洁工具",
                            "createTime": "2023-03-29T16:03:13",
                            "updateTime": "2023-03-29T16:03:16",
                            "child": []
                        }
                    ]
                }
            ]
        },
        {
            "categoryId": 3,
            "parentId": null,
            "level": 0,
            "categoryName": "图书",
            "createTime": "2023-03-29T15:54:05",
            "updateTime": "2023-03-29T15:54:07",
            "child": [
                {
                    "categoryId": 15,
                    "parentId": 3,
                    "level": 1,
                    "categoryName": "专业类",
                    "createTime": "2023-03-29T16:04:17",
                    "updateTime": "2023-03-29T16:04:20",
                    "child": [
                        {
                            "categoryId": 17,
                            "parentId": 15,
                            "level": 2,
                            "categoryName": "计算机图书",
                            "createTime": "2023-03-29T16:06:10",
                            "updateTime": "2023-03-29T16:06:12",
                            "child": []
                        }
                    ]
                },
                {
                    "categoryId": 16,
                    "parentId": 3,
                    "level": 1,
                    "categoryName": "娱乐类",
                    "createTime": "2023-03-29T16:05:34",
                    "updateTime": "2023-03-29T16:05:37",
                    "child": [
                        {
                            "categoryId": 18,
                            "parentId": 16,
                            "level": 2,
                            "categoryName": "轻小说",
                            "createTime": "2023-03-29T16:06:26",
                            "updateTime": "2023-03-29T16:06:27",
                            "child": []
                        }
                    ]
                }
            ]
        },
        {
            "categoryId": 4,
            "parentId": null,
            "level": 0,
            "categoryName": "电子产品",
            "createTime": "2023-03-29T15:54:18",
            "updateTime": "2023-03-29T15:54:20",
            "child": [
                {
                    "categoryId": 19,
                    "parentId": 4,
                    "level": 1,
                    "categoryName": "工具类",
                    "createTime": "2023-03-29T16:07:33",
                    "updateTime": "2023-03-29T16:07:36",
                    "child": [
                        {
                            "categoryId": 21,
                            "parentId": 19,
                            "level": 2,
                            "categoryName": "修理电器",
                            "createTime": "2023-03-29T16:09:20",
                            "updateTime": "2023-03-29T16:09:23",
                            "child": []
                        }
                    ]
                },
                {
                    "categoryId": 20,
                    "parentId": 4,
                    "level": 1,
                    "categoryName": "娱乐类",
                    "createTime": "2023-03-29T16:08:07",
                    "updateTime": "2023-03-29T16:08:11",
                    "child": [
                        {
                            "categoryId": 22,
                            "parentId": 20,
                            "level": 2,
                            "categoryName": "服务器",
                            "createTime": "2023-03-29T16:10:33",
                            "updateTime": "2023-03-29T16:10:36",
                            "child": []
                        }
                    ]
                }
            ]
        }
    ],
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 2.1.2 新增商品分类信息

- put请求，请求体传参
- 需要admin权限
- 需要登录状态

```bash
$baseUrl/product/category_Info/new_category_info
```



- 参数

| 参数名       | 参数含义                           |
| ------------ | ---------------------------------- |
| parentId     | 父分类id，如果是根节点则不传此参数 |
| level        | 分类层级，0，1，2,最大为2          |
| categoryName | 分类名                             |



- 示例

```json
{
    "parentId": 1,
    "level": 0,
    "categoryName": "koori"
}
```



- 响应结果

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



##### 2.1.3 删除叶节点商品分类信息

- delete请求，url传参
- 需要admin权限
- 需要登录状态
- 只能删除叶节点

```bash
$baseUrl/product/category_Info/delete_leaf_category_info
```



- 参数

| 参数名     | 参数含义 |
| ---------- | -------- |
| categoryId | 分类id   |



- 示例

```bash
$baseUrl/product/category_Info/delete_leaf_category_info?categoryId=28
```



- 响应格式

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



#### 2.2 RollSpuController

##### 2.2.1 获取商品轮播图信息

- get请求

```bash
$baseUrl/product/roll_spu/roll_spu_info
```



- 响应结果

```json
{
    "result": [
        {
            "rollId": 1,
            "rollName": "koori",
            "spuId": "koori",
            "spuName": "koori",
            "spuImage": "https://neko-bucket.oss-cn-shanghai.aliyuncs.com/neko/neko_market/2023-01-22/33593d54-5ca3-4ab5-8755-fe1e9ba2550c_882124CB-971C-4143-B2CB-47158B4761C3.png",
            "sort": 0,
            "createTime": "2023-04-09T13:10:34",
            "updateTime": "2023-04-09T13:10:36"
        },
        {
            "rollId": 2,
            "rollName": "koori",
            "spuId": "koori",
            "spuName": "koori",
            "spuImage": "https://neko-bucket.oss-cn-shanghai.aliyuncs.com/neko/neko_market/2023-01-22/33593d54-5ca3-4ab5-8755-fe1e9ba2550c_882124CB-971C-4143-B2CB-47158B4761C3.png",
            "sort": 1,
            "createTime": "2023-04-09T13:10:50",
            "updateTime": "2023-04-09T13:10:53"
        }
    ],
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```



### 3 third_party第三方微服务

#### 3.1 MailController

##### 3.1.1 发送注册邮件

- post请求
- 建议只提供给微服务远程调用

```bash
$baseUrl/third_party/mail/send_register_mail
```



- 参数

| 参数名   | 参数含义   |
| -------- | ---------- |
| receiver | 接收者邮件 |
| code     | 验证码     |



- 示例

```bash
$baseUrl/third_party/mail/send_register_mail?receiver=$receiver&code=$code
```



- 响应格式

```json
{
    "result": null,
    "responseStatus": "SUCCESS",
    "responseCode": 200,
    "responseMessage": "ok"
}
```

