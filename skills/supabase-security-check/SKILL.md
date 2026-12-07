---
name: supabase-security-check
description: 小网站（Supabase + Nginx + 自动化平台）上线前安全自查、怀疑被攻击时的排查顺序、钥匙泄漏后的换钥清单。新建表/函数/视图/接口要上线、觉得有人在打你、配置文件可能泄漏时用。
---

# Supabase 小网站安全自查（上线前 12 问 + 泄漏后换钥清单）

这份是乌托邦 AI 整理的通用自查清单，只写做法，不涉及任何具体网站的配置。

适合：用 Supabase 做数据库、自己有一台云服务器跑网站和接口、再挂一个 N8N 之类自动化平台的小团队。

## 一、先记住三句话

1. **Supabase 的 `public` 里新建的东西，多数项目默认对外开放。** 新建表、函数、视图之后，网页里那把公开钥匙（anon key）很可能直接就能调。先用下面第 ① 条 SQL 核一下你的项目是不是这样。
2. **SQL 没报错，不等于权限真的改了。** 改完一定回读数据库里的真实权限，再拿公开钥匙从外面实打一次。
3. **关了一个入口，不等于全关了。** 同一个后端可能有好几个域名、好几条路径能到，要一条条数。

## 二、上线前 12 问（答不上来就先别上）

| # | 问自己 | 防什么 |
|---|---|---|
| 1 | 不登录的人能调它吗？调了返回什么？ | 公开钥匙直接读写 |
| 2 | 随便注册一个号能调它吗？（登录用户单独再测一遍） | 关了匿名，攻击者注册个号继续 |
| 3 | 它是 `SECURITY DEFINER` 函数吗？函数里有没有判断「你是谁」？传空值能不能绕过？ | 高权限函数挂公网 |
| 4 | 返回内容里有没有卡密、邮箱、手机号、密码、订单号？前端是拿来显示还是拿来比对？ | 不登录接口吐敏感字段 |
| 5 | 它的授权里有没有 `PUBLIC`？ | 撤了 anon 但 PUBLIC 还在，等于没撤 |
| 6 | 数据库的「默认授权」反转过没有？ | 每新建一个对象就自动复发 |
| 7 | 表有没有开 RLS？授权和 RLS 两道是不是都有？ | 全靠「没写策略」挡着 |
| 8 | 它一共有几个入口？（域名、路径、身份各数一遍）加固了 A，B 加固了吗？ | 绕路进来 |
| 9 | 加固之后，自己的调用方还通不通？等一笔真流量验证 | 关门忘了给自己配钥匙，断了没人发现 |
| 10 | 它替代的老东西关了吗？是撤了权限，还是只是没人用？ | 下线的配置、老域名、老备份成后门 |
| 11 | 有没有 6 位数字验证码这类短凭据？防爆破装了吗？老版本接口也装了吗？ | 一晚上撞开 |
| 12 | 出了事多久能知道？这条请求过不过你自己的日志？查不到数据时告警是喊「我看不见了」还是打印 0？ | 出了事靠客户投诉才知道 |

## 三、Supabase 五条必跑 SQL（在 SQL Editor 里跑，只读）

**① 默认授权：新建对象出生时给了谁**
```sql
select n.nspname as schema,
       pg_get_userbyid(d.defaclrole) as grantor,
       case d.defaclobjtype when 'r' then 'table' when 'f' then 'function'
            when 'S' then 'sequence' when 'T' then 'type' end as obj_type,
       d.defaclacl::text as default_acl
from pg_default_acl d join pg_namespace n on n.oid = d.defaclnamespace
order by 1,3;
-- default_acl 里出现 anon= / authenticated= / 空名字(=) → 新建即对外开放
```
反转（只影响之后新建的，存量还要一个个撤）。`for role` 后面写**实际建对象的那个角色**，Supabase 里通常是 `postgres`：
```sql
-- 撤掉 public 这个 schema 里新建对象给 anon / authenticated 的默认授权
alter default privileges for role postgres in schema public revoke all on tables    from anon, authenticated;
alter default privileges for role postgres in schema public revoke all on functions from anon, authenticated;
alter default privileges for role postgres in schema public revoke all on sequences from anon, authenticated;
-- 函数「谁都能执行」是 Postgres 全库级的默认，不能加 in schema，要这样写：
alter default privileges for role postgres revoke execute on functions from public;
```
> 默认授权只能由设定它的那个角色（或超级用户）改。改完重跑 ① 回读；改不动就记下来，以后每次新建对象都手动撤一次。

**② 谁靠 PUBLIC 拿到了权限**（撤 anon 之前先查这个）
```sql
select p.proname as obj, 'function' as kind, a.privilege_type
from pg_proc p join pg_namespace n on n.oid = p.pronamespace
cross join lateral aclexplode(p.proacl) a
where n.nspname = 'public' and a.grantee = 0
union all
select c.relname, 'table/view', a.privilege_type
from pg_class c join pg_namespace n on n.oid = c.relnamespace
cross join lateral aclexplode(c.relacl) a
where n.nspname = 'public' and a.grantee = 0
order by 1;
```
> 从来没单独改过权限的函数，权限栏是空的（NULL），等于「谁都能执行」，但这条 SQL 查不出来。所以一定要接着跑 ③，以 `has_function_privilege` 的结果为准。

**③ 高权限函数，匿名和登录用户能不能调**
```sql
select p.proname as fn,
       pg_get_function_identity_arguments(p.oid) as args,
       has_function_privilege('anon', p.oid, 'EXECUTE') as anon_can,
       has_function_privilege('authenticated', p.oid, 'EXECUTE') as auth_can
from pg_proc p join pg_namespace n on n.oid = p.pronamespace
where n.nspname = 'public' and p.prosecdef
order by anon_can desc, auth_can desc, p.proname;
```
这条只列 `SECURITY DEFINER`（按建函数者权限跑）的函数，最危险的先看。普通函数把 `and p.prosecdef` 去掉再跑一遍，它们虽然受 RLS 约束，但匿名能调也要心里有数。

逐个看 `anon_can = true` 的：它是不是**真的必须**让不登录的人调（比如匿名下单）？不是就撤。

**④ 绕过 RLS 的视图**
```sql
select c.relname as view_name,
       pg_get_userbyid(c.relowner) as owner,
       coalesce(array_to_string(c.reloptions, ','), '(无选项=按属主权限跑=绕过RLS)') as opts,
       has_table_privilege('anon', c.oid, 'SELECT') as anon_can,
       has_table_privilege('authenticated', c.oid, 'SELECT') as auth_can
from pg_class c join pg_namespace n on n.oid = c.relnamespace
where c.relkind in ('v','m') and n.nspname = 'public';
```
视图没有 `security_invoker=true`、又对 anon/authenticated 开放 = 底表的 RLS 白写。

**⑤ 没开 RLS 的表**
```sql
select c.relname, c.relrowsecurity as rls_on,
       has_table_privilege('anon', c.oid, 'SELECT') as anon_select
from pg_class c join pg_namespace n on n.oid = c.relnamespace
where c.relkind in ('r','p') and n.nspname = 'public'
order by rls_on, c.relname;
```

**撤权模板**（先核谁在用，再撤；撤完必须回读）
```sql
REVOKE EXECUTE ON FUNCTION public.<函数名>(<参数类型>) FROM PUBLIC;
REVOKE EXECUTE ON FUNCTION public.<函数名>(<参数类型>) FROM anon;
REVOKE EXECUTE ON FUNCTION public.<函数名>(<参数类型>) FROM authenticated; -- 登录用户也不该调时才撤
GRANT  EXECUTE ON FUNCTION public.<函数名>(<参数类型>) TO service_role;
```
> 只撤 anon 不撤 PUBLIC，匿名照样能调。只撤 PUBLIC 不补 `GRANT authenticated`，登录用户的正常功能会断。

## 四、服务器这一层最容易漏的

- **网站静态目录里不能有 `.env`、备份文件、老版本代码。** 网站根目录要是配错一层，生产配置就可能被人直接下载。上线后从外网直接请求 `/.env`、`/.git/config`、各子目录下的 `.env` 和 `*.bak` 试一下，应该都是 404。
- **下线的域名和配置要真拆掉。** 域名不解析了，但服务器上那段配置还在，带着正确的 Host 头照样能进。
- **「只允许本机访问」在反向代理后面是假的。** 服务挂在 Nginx 后面时，程序看到的来源永远是本机。
- **同一个后端好几个入口。** 在 Nginx 配置里找同一个转发目标出现了几次，每一处的防护都要在。
- **管理面板（数据库面板、服务器面板、自动化平台后台）不对公网开放。** 从另一台真正的公网机器去打，别从自己电脑测（代理会骗你）。
- **防护要能扛重启。** 封禁名单、限流规则重启后还在不在，要实测。

## 五、钥匙泄漏了，按这个顺序走

1. **先关门。** 把暴露的入口堵上，从外网回读确认真的 404 了，再做别的。
2. **列清单。** 拿泄漏时那份配置，逐条和现在在用的值比（比指纹，不要把明文贴到聊天或日志里），列出到底哪些钥匙出去了。
3. **最大的那把先处理。** 云账号的主账号钥匙（能删服务器、改域名解析的那种）立刻停用。以后业务程序只用**最小权限的子账号钥匙**；全权钥匙只放在自己电脑的私密目录，不放任何服务器。
4. **逐层换，一层都别漏。** 常见要改的地方：
   - 服务器上的生产配置文件
   - 自动化平台（N8N 等）里的凭证库，**每个实例都要换**，没被引用的旧凭证也置空
   - 服务器面板里存的**域名解析账户**（漏了它，证书自动续签会失败）
   - CDN 证书同步脚本、对象存储上传工具
   - 本地开发工具、镜像里打包进去的配置
   - 第三方平台后台（短信、支付、机器人回调地址）
5. **两头验。** 新钥匙真能用（跑一笔真业务）；旧钥匙真死了（拿旧值去调，应该被拒）。
6. **备份里也要清。** 服务器上的备份文件、日志里可能还躺着旧钥匙，要脱敏。
7. **查后门。** 云账号里有没有多出来的子账号、钥匙、权限策略、角色；数据库里有没有多出来的函数和用户。

## 六、怎么证明「真修好了」（四条缺一不算）

1. **回读元数据**：重跑上面的 SQL，权限变成你要的样子。不看命令有没有报错。
2. **外面打一次（正）**：拿网页里的公开钥匙去调，应该被拒（401 / 42501）。
3. **自己人打一次（反）**：用服务端钥匙或自己的调用方去调，应该照常通。
4. **等一笔真流量**：真实用户的正常业务走通，攻击请求从成功变成被拒。

常见的「假成功」：
- 执行撤权的角色和当初授权的角色不是同一个，SQL 不报错，权限一点没变。
- 单页应用找不到路径时会返回首页 200，看起来「接口通了」，其实是首页。
- 从自己电脑测，走了代理，看到的是假地址。
- 文件改了，但程序没重新加载、缓存没更新。

## 七、别做的事

- 别用「封 IP」代替修权限。浏览器直连数据库的请求根本不经过你的服务器，封了也没用。
- 别拍脑袋定限流次数。先看真实用户正常一天的量，再定，免得把真客户挡在外面。
- 别一出事就把功能全关。先确认是一个对象、一类入口还是全站，只关出事的那一块。

---

乌托邦 AI · <https://cal.wutuobangai.com> · 有问题在本仓库提 Issue
