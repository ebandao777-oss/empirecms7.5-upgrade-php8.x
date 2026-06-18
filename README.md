---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: f114db32c8f49bbd4c4c544cd9de808d_6ce1419e6b1f11f1a99c5254007bceed
    ReservedCode1: M2x4VkVik14bRRskEYIomNQEonefqIOMKXplOi9oz6q29gzQz8PHRxXtl5VKIy0ZH5Qwu+fIa96JEcnEWyfoOWO0klI6nrpPpzG2ppzK5/E+ED8OUAHogGPjn52z6Gjw6OhUgBYIGO7sJqy9lx1iJSAE8cB04gN6gcb5/d1v284Vp2BuU0gntq/FNGw=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: f114db32c8f49bbd4c4c544cd9de808d_6ce1419e6b1f11f1a99c5254007bceed
    ReservedCode2: M2x4VkVik14bRRskEYIomNQEonefqIOMKXplOi9oz6q29gzQz8PHRxXtl5VKIy0ZH5Qwu+fIa96JEcnEWyfoOWO0klI6nrpPpzG2ppzK5/E+ED8OUAHogGPjn52z6Gjw6OhUgBYIGO7sJqy9lx1iJSAE8cB04gN6gcb5/d1v284Vp2BuU0gntq/FNGw=
---

# 帝国CMS 7.5 PHP 8 兼容性升级

将帝国CMS 7.5 全面升级到 PHP 8.x 的兼容性修改方案，覆盖 15 类问题、200+ 个文件。

## 核心修改清单

### 致命错误（必须修复）

| 问题 | 解决方案 | 范围 |
|------|----------|------|
| 数组键未加引号 `$var[key]` | 改为 `$var['key']`（变量/数字/常量键除外） | 11,000+ 处，全项目 |
| `count()` 对 null 抛 TypeError | 引入 `php8_count()` 包装函数 | ~363 处 |
| `get_magic_quotes_gpc()` 移除 | `define('MAGIC_QUOTES_GPC', function_exists(...) && get_magic_quotes_gpc())` | connect.php |
| `preg_replace /e` 移除 | 改为 `preg_replace_callback()` | SendEmail.inc.php |
| `each()` 移除 | 改为 `foreach` | doiconv.php |
| `create_function()` 移除 | 改为匿名闭包 | 模板引擎多处 |
| `split()` 移除 | 改为 `explode()` 或 `preg_split()` | 插件/标签 |

### 警告与语义变更

| 问题 | 解决方案 |
|------|----------|
| 未定义变量 Warning | 函数签名添加默认值 `= null`（~944 处） |
| PHP 4 风格构造函数 | 改为 `__construct()` |
| `mysql_*` 扩展移除 | 配置切换 `mysqli`，注意参数顺序 |
| `var $` 属性声明 | 改为 `public` |
| `0 == ""` 从 true 变 false | 关键比较用 `===` 或 `(int)` 转型 |
| `implode()` 参数顺序 | 确保分隔符在前 |
| GBK 站点 mbstring | 显式传入编码参数，不依赖 `func_overload` |

## 重点文件

- `e/class/connect.php` — 核心兼容定义（php8_count、MAGIC_QUOTES_GPC、error_reporting）
- `e/class/functions.php` — 1006 处数组键 + 46 处 count + 模板标签 create_function
- `e/class/classfun.php` — 1462 处数组键
- `e/class/moddofun.php` — 865 处数组键
- `e/class/SendEmail.inc.php` — /e 修饰符 + 构造函数（1244/1247 行必须确认）
- `e/admin/` — 后台全模块，数千处修改

## 执行步骤

1. **备份**：`xcopy /E /I /Y "项目目录" "项目目录_php8备份"`
2. **修改 connect.php**：添加 php8_count()、MAGIC_QUOTES_GPC、调整 error_reporting
3. **全局替换 count()**：不确定类型处改为 php8_count()
4. **修复未定义变量**：函数参数加默认值
5. **数组键加引号**：逐个判断，切勿批量替换
6. **修复 create_function / split**：全局搜索逐一替换
7. **验证**：后台登录、栏目管理、前台首页、搜索、邮件发送、模板标签渲染

## 关键注意事项

- 数组键加引号**不要批量替换**，需逐个区分字符串字面量、变量、常量和数字索引
- 双引号字符串内 `"$var[key]"` 改为 `"{$var['key']}"`
- 修改时保持文件原有编码（GBK/UTF-8）
- 确定是数组的 count() 保留原生写法，避免性能损耗
- `mysqli_query($link, $sql)` 参数顺序与 mysql 相反
- `$classid == 0` 等宽松比较在 PHP 8 中语义变化，关键逻辑加 `(int)` 转型
- `e/class/t_functions.php` 中模板标签的 create_function 嵌套调用容易遗漏
*（内容由AI生成，仅供参考）*
