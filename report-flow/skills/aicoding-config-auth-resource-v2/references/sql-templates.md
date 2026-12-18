# auth-resource.sql 模板（Vue2 老框架，Oracle，幂等）

> 风格对齐 ddl.sql：注释头 + 分段 + 文末回滚段。占位符 `{change-id}`、`{模块路由前缀}`（如 `sampleLedger`）、`{页面}`、`{组件名}`、`{系统标识}`（目标前端 `.env` 系统变量 `VUE_APP_SYSTEM` JSON 数组的 `cSystem` 字段；老仓库平铺值 `VUE_APP_CURRENT_SYSTEM`，**按仓库实际取值，不硬编码**）按实际 change 替换。**业务接口永不写 EVERYONE / AUTH_ROLE_RESOURCE_URL。**
>
> **注释排版硬规则（受限人工通道只认连续平铺语句）**：每段执行 SQL 的注释只写段头——段号 + 说明 + 预期值集中在段头注释里；SQL 语句之间不插注释、语句行尾不挂注释，一个段 = 段头注释块 + 连续平铺的多条 SQL。

## 文件骨架（单文件，段次）

```sql
-- =====================================================================
-- {change-id} 权限资源注册（Vue2 老框架：菜单树 + 接口 + 按钮 + 字段，目标库 dev，地址以环境配置为准）
-- 执行方式：人工执行（与 ddl.sql 同等待遇，agent 不直连数据库）
-- 红线：只含资源注册，不含任何角色授权语句；业务接口一律不加 EVERYONE
-- 幂等：注册段全部 MERGE，可重复执行
-- 回滚：按文末回滚段执行 DELETE
-- =====================================================================

-- 1. 菜单树：一级目录行（C_VIEWPATH='Layout'，N_PARKEYID=0；C_TYPE 写 '1'）
<目录 MERGE>

-- 2. 菜单树：页面/弹窗行（C_VIEWPATH 直读 views，N_PARKEYID 挂目录/页面行）
<页面 MERGE × 每页面>
<弹窗行 MERGE × 每弹窗（C_TYPE='5'，C_TEMPLATETYPE 按内容形态 1/2/3/4/-1）>

-- 3. 接口登记：AUTH_MODULE_URL（N_MODULEID 子查询挂页面行；C_TYPE 恒为 '1'，所有接口行统一）
<接口 MERGE × 每接口>

-- 4. 按钮资源：AUTH_RES_BUTTON（C_AREA/C_SUB_AREA 按父行 C_TEMPLATETYPE，见 auth-tables.md「C_AREA 配置矩阵」；C_ICON 按固定映射）
<按钮 MERGE × 每按钮>

-- 5. 字段资源：AUTH_RES_FIELD（C_AREA 按父行 C_TEMPLATETYPE，见 auth-tables.md「C_AREA 配置矩阵」；按 design.md 字段清单）
<字段 MERGE × 每字段>

-- 6. API 放行（本段无 SQL）——注释说明放行走权限系统 UI 真实角色绑定
<放行说明注释>

-- =====================================================================
-- 回滚（按需人工执行，注释形式 DELETE，顺序：字段 → 按钮 → 接口 → 菜单）
-- =====================================================================
```

## 一级目录 MERGE

```sql
MERGE INTO AUTH_RES_MENU t
USING (SELECT '/{模块路由前缀}' AS c_url FROM DUAL) s
ON (t.C_URL = s.c_url AND t.C_TYPE = '1')
WHEN NOT MATCHED THEN
  INSERT (C_MODNUMB, C_MODNAME, C_MODDESC, N_PARKEYID, C_TYPE, C_URL, C_VIEWPATH, C_VIEWNAME, C_SHOW, C_SIGN, C_ICON, N_ORDER, C_AUTH, C_TEMPLATETYPE, C_SYSTEM)
  VALUES ('{新生成UUID}', '{模块中文名}', '{模块中文名}', 0, '1', s.c_url, 'Layout', NULL, '0', '1', '{观测对齐的图标}', 0, '1', NULL, '{系统标识}');
```

要点：目录行 C_VIEWNAME 留空、C_TEMPLATETYPE 留空（模板类型属页面/弹窗行）；**C_SHOW='0' 是显示**；C_MODNUMB 由 agent 自己生成 UUID（全局唯一，不与现库撞即可）；C_SYSTEM 用 `{系统标识}` 占位（取目标前端 `.env` 系统变量：`VUE_APP_SYSTEM` JSON 的 `cSystem` 字段，老仓库平铺值 `VUE_APP_CURRENT_SYSTEM`）。

## 页面行 MERGE（每页面一份）

```sql
MERGE INTO AUTH_RES_MENU t
USING (SELECT '/{模块路由前缀}/{页面}' AS c_url FROM DUAL) s
ON (t.C_URL = s.c_url AND t.C_TYPE = '1')
WHEN NOT MATCHED THEN
  INSERT (C_MODNUMB, C_MODNAME, C_MODDESC, N_PARKEYID, C_TYPE, C_URL, C_VIEWPATH, C_VIEWNAME, C_SHOW, C_SIGN, C_ICON, N_ORDER, C_AUTH, C_TEMPLATETYPE, C_SYSTEM)
  VALUES ('{新生成UUID}', '{页面中文名}', '{页面中文名}',
          (SELECT ID FROM AUTH_RES_MENU WHERE C_URL = '/{模块路由前缀}' AND N_PARKEYID = 0),
          '1', s.c_url, '/{views下相对路径不含.vue}', '{组件name}', '0', '1', '{图标}', 0, '1', '{模板类型：查询页0/弹窗tabs1/Form2/Form+Table3/Form+Tabs4/自定义-1}', '{系统标识}');
```

要点：`C_VIEWPATH` 以 `/` 开头、不含 .vue、从 `src/views/` 起算（require 直读，错路径点菜单无响应）；`C_VIEWNAME` = 组件 `name`（keepAlive 唯一）；`C_TEMPLATETYPE` 取值：`0`=查询页面模板（查询列表页菜单行写 0）；`1`=tabs 标签页弹窗模板 `2`=Form 弹窗模板（弹窗里就一个 form）`3`=Form+Table 弹窗模板（弹窗里 form+明细表格，表格是否可编辑由其中字段配置决定）`4`=Form+Tabs 弹窗模板 `-1`=自定义模板（没有匹配模板就写 -1）——弹窗行（C_TYPE='5'）按弹窗内容形态从 1/2/3/4/-1 中取值，仅目录行留空；父行定位用 N_PARKEYID=0 条件（目录行唯一）。

## 接口登记 MERGE（AUTH_MODULE_URL，每接口一份）

```sql
MERGE INTO AUTH_MODULE_URL t
USING (SELECT '/{模块路由前缀}/{页面}/selectForPage' AS c_url FROM DUAL) s
ON (t.C_URL = s.c_url)
WHEN NOT MATCHED THEN
  INSERT (N_MODULEID, C_URL, C_TYPE, C_DESC)
  VALUES ((SELECT ID FROM AUTH_RES_MENU WHERE C_URL = '/{模块路由前缀}/{页面}' AND C_TYPE = '1'),
          s.c_url, '1', '{页面中文名}-分页查询');
```

`C_TYPE` 恒为 `'1'`（所有接口行统一写 1，不区分查询/写接口）；接口 URL 以 design.md 接口清单为准（Controller 映射+方法名）。

## 按钮登记 MERGE（AUTH_RES_BUTTON，每按钮一份）

```sql
MERGE INTO AUTH_RES_BUTTON t
USING (SELECT (SELECT ID FROM AUTH_RES_MENU WHERE C_URL = '/{模块路由前缀}/{页面}' AND C_TYPE = '1') AS menu_id FROM DUAL) s
ON (t.N_PARKEYID = s.menu_id AND t.C_NAME = '{按钮中文名}')
WHEN NOT MATCHED THEN
  INSERT (C_NAME, N_PARKEYID, C_AREA, C_STOREMETHOD, C_SUB_AREA, C_ICON, C_SIGN, N_ORDER, C_AUTH, C_SYSTEM)
  VALUES ('{按钮中文名}', s.menu_id, 'searchTable', '{handle}', '{操作列则columnTable，工具栏则NULL}', '{按固定映射或观测对齐图标}', '1', {按钮序号}, '1', '{系统标识}');
```

要点：

- 判重键 = `N_PARKEYID + C_NAME`；父行 ID 子查询放 USING 子句。
- `N_ORDER`＝按钮序号：按 design.md 按钮清单顺序从 1 起连续编号（同一父菜单行/页面独立编号），**不全部写 0**。
- **handle 写 `C_STOREMETHOD`**（initButtonItem 实证 `handle: cStoremethod`），**不写 C_CALLMETHOD**。handle 必须与 design.md 页面分发串一致：新增 `add`、查询 `search`、重置 `reset`、删除 `del`、导入 `daoru/show`、导出 `daochu/show`、自定义 `模块/动作`。
- 工具栏按钮不写 C_SUB_AREA（list.js 过滤 `!cSubArea`）；操作列按钮 `C_SUB_AREA='columnTable'`。
- `C_AREA` 按父菜单行 C_TEMPLATETYPE 取值：查询页面模板（'0'）= `searchTable`（弹窗模板 '2'/'3' 表单区按钮= `form`、'3' 表格上方按钮= `table`，详表见 auth-tables.md 表三 C_AREA 行）；⚠️ 拼写实证为 `searchTable`（字典注释 searchTabel 是错的）。
- **`C_ICON` 按固定映射填（硬规范，不做语义匹配、不观测）**：

| 操作 | handle（固定映射项） | 图标 |
|---|---|---|
| 新增 | `add` | `sunnyfont baseicon-add` |
| 修改 | 待实证 | `sunnyfont baseicon-update` |
| 删除 | `del` | `sunnyfont baseicon-del` |
| 导入 | `daoru/show` | `sunnyfont baseicon-import` |
| 导出 | `daochu/show` | `sunnyfont baseicon-export` |

- 映射表之外的操作（启用/禁用等）图标按现库同类行观测对齐；C_CLASS 等惯例列按现库同类按钮行对齐补齐。

## 字段资源 MERGE（AUTH_RES_FIELD，每字段一份）

```sql
MERGE INTO AUTH_RES_FIELD t
USING (SELECT (SELECT ID FROM AUTH_RES_MENU WHERE C_URL = '/{模块路由前缀}/{页面}' AND C_TYPE = '1') AS menu_id FROM DUAL) s
ON (t.N_PARKEYID = s.menu_id AND t.C_PROP = '{后端参数key}' AND t.C_AREA = '{searchForm或searchTable}')
WHEN NOT MATCHED THEN
  INSERT (C_LABEL, N_PARKEYID, C_AREA, C_FIELDTYPE, C_PROP, C_SELTYPE, C_SELVAL, C_SIGN, C_SHOW, C_REQUIRED, N_ORDER, C_SYSTEM)
  VALUES ('{字段中文名}', s.menu_id, '{searchForm或searchTable}', '{searchForm行按表单组件类型；searchTable行默认span}', '{后端参数key}', '{下拉类必填，否则NULL}', '{下拉取值}', '1', '0', '{需校验则0否则NULL}', {序号}, '{系统标识}');
```

要点：

- 判重键 = `N_PARKEYID + C_PROP + C_AREA`（同字段可同时出表单+表格两行）。
- `C_FIELDTYPE` 权威枚举（FormFieldTypes 字典 cKeynumb）：`span`/`Input`/`InputNumber`/`InputSearch`/`SelectSearch`/`Autocomplete`/`Select`/`Cascader`/`RadioGroup`/`Checkbox`/`Switch`/`date`/`datetime`/`daterange`/`datetimerange`/`month`/`monthrange`/`year`/`Index`/`Slot`（文本域=Input+cMeta{type:'textarea'}、多选=Select+cMeta{multiple:true}，非独立取值）；searchForm 行与 design.md 字段清单一致，**searchTable 表格列行默认一律 `span`**；下拉类（Select/SelectSearch/Cascader）`C_SELTYPE`+`C_SELVAL` 必填（0:数据字典 1:selectOption 2:工厂 3:自定义下拉 4:其它权限），无实证值问 PM 不猜。
- **C_SHOW 默认写 '0'**（反向语义：0=显示，1=隐藏）；未实证列（C_META/C_WIDTH/N_LG/C_DYNAMIC_*）留空，观测现有行有惯例值则对齐。
- 一个查询列表页通常 = 表单字段行 N + 表格列行 M（design.md 字段清单定）。

## 放行说明段（无 SQL，固定注释模板）

```sql
-- 6. API 放行（本段无 SQL）
--    业务模块接口一律不加 EVERYONE（EVERYONE 仅基础框架接口使用）。
--    放行方式：发起人在权限系统 UI 给真实角色绑定上述菜单+接口（人工操作，本文件永不生成授权语句）。
--    角色绑定前调用接口将报 SEC-00021，属预期；绑定后由平台生成 AUTH_ROLE_RESOURCE_URL 缓存行。
```

## 标准换算（design.md → 资源行）

| design.md 内容 | 产物 |
|---|---|
| 路由一条 `/a/b`（查询列表页，组件 `views/a/b.vue` name `BQuery`） | 菜单页面行 1（C_VIEWPATH=`/a/b`，C_VIEWNAME=`BQuery`，C_TEMPLATETYPE='0'）+ AUTH_MODULE_URL 查询行 1 + 字段行 N+M |
| 该页有 add 按钮且 Controller 有 insert | + AUTH_MODULE_URL 写接口行 1（C_TYPE 恒为 '1'）+ AUTH_RES_BUTTON 行 1（C_STOREMETHOD='add'，C_ICON='sunnyfont baseicon-add'） |
| 操作列按钮（行内） | + AUTH_RES_BUTTON 行（C_SUB_AREA='columnTable'） |
| 只读页（无按钮无字段消费） | 仅查询接口相关行 |
| 新业务域一级目录 | 目录行 1（C_VIEWPATH='Layout'，N_PARKEYID=0） |
| Controller 其它写方法 | 与 insert 同法，行数与接口一一对应写进注释 |
| 弹窗（C_TYPE='5'） | 弹窗资源菜单行 1（C_TEMPLATETYPE 按内容形态 1/2/3/4/-1）+ 弹窗字段行（C_AREA='form'/'table' 或自定义）+ 相关按钮行 |

**任何形态都不产 AUTH_ROLE_RESOURCE_URL 行**（业务接口不放 EVERYONE，放行走 UI 真实角色绑定）。

## 回滚（骨架）

```sql
-- 回滚（按需人工执行，注释形式 DELETE，顺序：字段 → 按钮 → 接口 → 菜单）
-- DELETE FROM AUTH_RES_FIELD  WHERE N_PARKEYID IN (SELECT ID FROM AUTH_RES_MENU WHERE C_URL LIKE '/{模块路由前缀}%');
-- DELETE FROM AUTH_RES_BUTTON WHERE N_PARKEYID IN (SELECT ID FROM AUTH_RES_MENU WHERE C_URL LIKE '/{模块路由前缀}%');
-- DELETE FROM AUTH_MODULE_URL WHERE C_URL LIKE '/{模块路由前缀}/%';
-- DELETE FROM AUTH_RES_MENU   WHERE C_URL LIKE '/{模块路由前缀}%';
```

## 完整实例

首个使用本技能的 change 产出后，将实例路径回填至此：`{change 目录}/auth-resource.sql`。
