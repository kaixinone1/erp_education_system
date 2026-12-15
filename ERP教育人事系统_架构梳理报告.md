# 乡镇教育人事管理系统（erp_education_system）全量架构梳理报告

- 梳理对象：`erp_education_system`（本工作区副本 `tp_education_system`，Git 提交 `8e07f6a`，提交说明「数据库自动备份 2026-10-07 09:10」）
- 梳理方式：**只读**。未启动系统、未启动数据库、未改任何代码；结论来自源码阅读、配置 JSON 解析、以及仓库内 2026-10-07 数据库备份 SQL 的交叉核对。
- 范围：`tp_education_system/backend`、`tp_education_system/frontend`、`backend/config`。根目录 `test_*.py`、`check_*.py`、`fix_*.py`、`backups/`、`数据库备份/`、`build/`、`deploy_package/`、`启动服务器.exe` 仅做存在性标注，未逐行分析。
- 仓库来源提示：本工作区 `origin` 指向 `https://github.com/kaixinone1/erp_education_system.git`，不是团队登记的 Gitee `gao-shubing/erp_education_system`。若 Gitee main 有更新，本报告结论需按新提交复核。

## 证据标记（全文通用）

| 标记 | 含义 |
|---|---|
| 【代码】 | 直接读源码确认（含文件与行号） |
| 【配置】 | 由 `backend/config/*.json`、`field_configs/` 解析得出；是配置事实，不代表运行时一定如此 |
| 【备份库】 | 由 `tp_education_system/数据库备份/taiping_education_20261007_091009.sql` 的表结构确认 |
| 【推断】 | 依据代码/配置做出的判断，未运行验证，需实测或业务确认 |

---

## 一、结论摘要（先看这 10 条）

1. **系统实际形态是「菜单配置驱动 + 动态 CRUD」**：`navigation.json` 的 69 个叶子菜单中，37 个走 `/data/:tableName` → `GenericDataView.vue` → `/api/data/{表名}`，其余 32 个是定制页面（其中「表结构管理」路径虽为 `/data/table-structure`，实际由静态路由 `TableStructure.vue` 承接）。【配置+代码】
2. **前端没有 API 层**：94 个 Vue 文件、约 4.3 万行，接口调用以 `fetch`/`axios` 散落在页面里；约 247 个不同 `/api` 地址，部分页面默认 `http://localhost:8000`，部分为空串，绕开 Vite 代理的方式不统一。【代码】
3. **后端「路由直连数据库」是主流**：后端 55 个文件（分布在 `routes/`、`services/`、`core/`、`utils/`）硬编码 `taiping_user/taiping_password` 与库名；`services` 59 个中 37 个没有任何引用，`core` 16 个中 8 个未使用。配置引擎只覆盖了系统的一部分。【代码】
4. **中文表名/字段名不是单一来源**：`table_name_mappings`、`table_name_cn`、`table_translations`、`merged_schema_mappings`、`field_mappings`、`field_name_mappings`、`field_configs/` 多套并存；同一表 16 处中文名不一致（名称不同或一侧为空），`merged_schema` 只覆盖 57 张表，而反向映射有 125 张。【配置】
5. **数据库名存在真实分裂**：55 个后端文件硬编码数据库连接，其中 52 个指向 `taiping_education`，3 个指向 `taiping_education_fifteen`（`snapshot_routes.py`、`performance_pay_standards_routes.py`、`core/dynamic_db.py`）；仓库里的 38 份备份全部是 `taiping_education`，`fifteen` 库没有备份证据。【代码+备份库】
6. **菜单存在确定断链**：`高龄到龄提醒`、`补贴发放管理` 两个菜单没有对应路由/页面；`绩效工资统计` 调用的 `/api/performance-pay/statistics` 后端不存在；`ReportView.vue` 依赖的 `/api/templates/*` 整族不存在。【代码+配置】
7. **导入功能是最高危写操作**：`/api/import/finalize` 可动态建表、可 `DROP TABLE ... CASCADE` 强制覆盖，并同时改写 `navigation.json`、`merged_schema_mappings.json`、`table_name_mappings.json`、`field_mappings.json`，无事务、无审计、无二次确认。【代码】
8. **认证只覆盖登录，不覆盖业务接口**：token 存在进程内存 `_active_tokens`，重启即失效；SHA256 固定盐；默认管理员 `admin/admin666` 自动创建；数据、备份、恢复等接口均未鉴权；CORS 为 `*`。【代码】
9. **定时任务与部署强绑定 Windows**：APScheduler 随进程启动，必须单 worker；遗留 3 个「临时备份验证」任务；`pg_dump/psql`、`explorer`、`tkinter`、`win32com`、`D:\erp_thirteen` 路径遍布备份/导出链路。【代码】
10. **重复实现与死代码规模大**：退休 3 套、导入 2 套、模板引擎多套、待办/清单 3 套表、备份 4 套；17 个未被引用的页面、7 个未引用组件、4 个未注册路由文件。改造前必须先做「单一事实源 + 断链修复」，否则越改越乱。【代码+配置】

---

## 二、系统分层与模块边界

### 2.1 运行拓扑与启动链路

```
浏览器
  └─ Vue3 SPA (Vite :5173 / 脚本宣称 :5174)
       ├─ 静态资源与路由：hash 路由，App.vue + Layout(Header/Sidebar/TagsView/AppMain)
       ├─ 导航：GET /api/navigation-admin/tree → backend/config/navigation.json
       └─ 业务：/api/* → Vite proxy → http://127.0.0.1:8000（vite.config.ts:28-42）
                                   ↑
FastAPI (main.py, uvicorn :8000) ── APScheduler（随进程启动，Daily/Interval 混合）
       ├─ routes/  37 个文件，约 1.95 万行，245 个接口
       ├─ services/ 59 个文件，约 1.99 万行（模板/Excel/PDF/导入/备份/待办）
       ├─ core/    16 个文件，约 5300 行（元数据/表名/字段/动态建表）
       ├─ config/  JSON 配置体系 + field_configs/
       └─ PostgreSQL localhost:5432
```

关键事实：

- `main.py` 是唯一入口，注册了 33 个路由模块（35 处 `include_router`，含 2 个动态自动表路由），另有 4 个路由文件从未注册（`import.py`、`menu_routes.py`、`report_designer_routes_v2.py`、`excel_to_pdf.py`）。【代码】
- 后端同时存在两套启动定时任务的位置：`@app.on_event("startup")`（main.py:37-43）和 `if __name__ == "__main__"`（main.py:369-373）。`start_scheduler()` 内部有 `scheduler.running` 保护，单进程不会重复注册；但多 worker 会每个进程一套调度器，因此**必须单 worker**。【代码】
- 端口存在三套说法：`main.py:377` 启动 8000；`vite.config.ts:24/28-42` 代理 8000、前端 5173；`启动全部服务器.bat:11/35/45` 宣称后端 8001、前端 5174；`启动后端.bat:10` 宣称 8001 但实际执行 `python main.py`（仍是 8000）；`重启后端.bat` 用 8000。【代码+脚本】
- `BackupSettings.vue:247` 直接 `axios.create({ baseURL: 'http://localhost:8000' })`，`Header.vue`、`TodoBusiness.vue`、`TodoWork.vue`、`todoNotification.ts` 默认 `VITE_API_BASE_URL || 'http://localhost:8000'`，而 `TodoHistory.vue`、`RetirementEstimate.vue` 用空串。部署到非本机或改端口时，这几处会绕过代理直连失败。【代码】

### 2.2 前端分层

| 层 | 位置 | 职责 | 现状判断 |
|---|---|---|---|
| 应用壳 | `App.vue`、`components/Layout/*` | Header/Sidebar/TagsView/AppMain、登录页分流、待办触发弹窗 | 结构清晰，Sidebar 只消费 `path/title/icon/requireAdmin`，`component` 字段基本不参与菜单渲染【代码】 |
| 路由 | `router/index.ts`（541 行） | 静态页面路由 + 4 条动态兜底路由 | 存在重复 `/data/:tableName` 注册；多个菜单路径无显式路由，落入 2/3 段兜底【代码】 |
| 页面 | `views/`（94 个 Vue） | 业务页面与薄包装页 | 定制页 + 动态数据页混放；存在 3 个 18 行「模板 ID 包装页」【代码】 |
| 组件 | `components/`（28 个 Vue） | 通用表格、模板操作器、导入面板、待办抽屉等 | 有 7 个组件无引用；`FieldConfigPanel` 有 3 份同名实现【代码】 |
| 组合式 | `composables/useExport.ts`、`useFilter.ts` | 导出/筛选复用 | 只覆盖部分页面，导出仍有多套实现【代码】 |
| 状态 | `store/app.ts`、`tags.ts`、`user.ts` | Pinia；登录态从 `localStorage.user_auth` 恢复 | 认证信息与「已选单位」都塞进 localStorage，无统一会话模型【代码】 |
| 工具 | `utils/tableNameManager.js`、`namingValidator.js`、`websocket.ts`、`eventBus.ts`、`todoNotification.ts` | 表名翻译校验、通知、WebSocket | `websocket.ts` 存在但后端没有任何 WebSocket 端点，属于死能力【代码】 |

**边界判断**：前端实际上以「页面」为边界，不以「领域」为边界。教师、绩效、退休、待办都各自直接拼 SQL 接口地址，没有共享的领域 API 模块。这导致同一个业务能力在不同页面调用不同接口族（例如模板填报同时存在 `/api/universal-template/*`、`/api/template-data-fill/*`、`/api/templates/*`、`/api/template-field-mapping/*`，其中后两族后端不存在）。【代码】

### 2.3 后端分层

| 层 | 文件规模 | 职责 | 现状判断 |
|---|---|---|---|
| 入口 | `main.py` 377 行 | 注册路由、CORS、静态目录、导航读写、`/api/select-folder`、教师搜索 | 入口里混入 tkinter/explorer 平台代码和业务查询，职责不纯【代码】 |
| 路由 | `routes/` 38 文件 / 245 接口 | HTTP 参数、SQL、业务编排混在一起 | 多数路由直接 `psycopg2.connect` 并写 SQL；`data_routes.py` 1842 行、`universal_template_routes.py` 3208 行是单体【代码】 |
| 服务 | `services/` 59 文件 | 模板引擎、Excel/PDF、导入、备份、待办、调度 | 实际在用的集中在 `universal_template_service`、`import_service`、`universal_import_service_v3`、`validation_service`、`db_backup_service`、`todo_reminder`、`scheduler_service`；其余 37 个无引用【代码】 |
| 核心 | `core/` 16 文件 | 元数据、表名、字段配置、动态建表、翻译 | `table_name_manager`、`field_config_manager`、`field_name_manager`、`metadata_engine`、`data_source_registry` 在用；`config_manager`、`data_export_engine`、`data_fill_engine`、`event_bus`、`system_index_manager`、`template_import_engine`、`template_preview_engine`、`unified_template_manager` 未使用【代码】 |
| 配置 | `config/` + `field_configs/` | 导航、表名、字段、模板、导入规则、索引 | 多套映射并存、多个写入者、无一致性校验【配置+代码】 |
| 工具/脚本 | `utils/`、`database/`、`scripts/` | 自动表框架、待办调度、退休计算、建表脚本 | `utils/auto_table_framework.py` 是第二套通用 CRUD（前缀 `/api/auto-table`），与 `routes/data_routes.py` 并行【代码】 |

**职责混淆的典型**：

- `routes/data_routes.py` 的通用 CRUD 内嵌业务：新增教师写「新增人员备注」、新增党员后刷新汇总表、职称表自动回填岗位聘任信息、岗位晋升自动算下一等级、批量状态变更走 `/api/status-change/process`。【代码】
- `main.py` 的 `/api/select-folder` 用 tkinter 在服务器端弹目录选择框；`/api/open-folder` 用 `explorer` 打开服务器本地目录。这是桌面程序写法，不是 Web 服务写法。【代码】
- `routes/status_change_routes.py`（1213 行）同时承担退休、去世、调动、离休等状态流转，并跨写 `todo_items`、`performance_pay_remarks`、`business_checklist`、党员表、`universal_templates`，是事实上的「人事状态总编排器」。【代码】

### 2.4 配置引擎与「中文名唯一来源」核查

**读取关系（【代码】确认）**：

- 表名中文：`core/table_name_manager.py` 读 `table_name_mappings.json`（36 条正向 / 125 条反向）；`core/metadata_engine.py` 读它并配合 `translation_service`、`pinyin_service` 生成英文名。
- 字段中文：`routes/data_routes.py` 的 `/api/data/schema/{table}` 读 `merged_schema_mappings.json`，`label` 取 `sourceField`，`name` 优先取 DB 实际列名；找不到映射时回退 `information_schema` 的列名（**可能是英文**）。【代码】
- 导入字段：`core/field_config_manager.py` 读 `field_mappings.json`（31 个 config、163 条全局映射），并在保存时**回写** `merged_schema_mappings.json`；`routes/import_routes.py` 同时写 `table_name_mappings.json`、`navigation.json`、`merged_schema_mappings.json`。【代码】
- 自动表框架：`utils/auto_table_framework.py:751` 只读 `table_translations.json`，而该文件只有 **1 张表**的翻译。也就是说 `/api/auto-table/*` 的中文标签几乎全部缺失，回退为原始列名。【代码+配置】

**配置源对照（【配置】）**：

| 文件 | 规模 | 被谁读 | 是否写 | 主要问题 |
|---|---|---|---|---|
| `table_name_mappings.json` | 36 正向 / 125 反向 | table_name_manager、admin、cleanup、import | 导入、重命名 | 规则要求它是唯一来源，但实际只覆盖 125 张表；与 DB 126 张表不对齐 |
| `merged_schema_mappings.json` | 57 表 / 159 mappings | data_routes、aggregate_query、validation、table_structure、party_statistics、import | 导入 v3、field_config_manager | 只覆盖 57 表；字段 `targetField` 有的英文、有的中文 |
| `field_mappings.json` | 31 config / 163 全局映射 | field_config_manager、field_config_routes | field_config_manager | 与 `field_configs/*.json`（37 个文件）双份保存，后者是兼容层 |
| `table_name_cn.json` | 13 表 | 少量脚本/工具 | 否 | 与反向映射 5 处中文名冲突 |
| `table_translations.json` | 1 表 | auto_table_framework | 否 | 覆盖极低，自动表页面中文标签缺失 |
| `field_name_mappings.json` | 中→英词典 | field_name_manager | 导入时增量写 | 与 `field_mappings.global_mappings` 职责重叠 |
| `field_configs/` | 37 个文件 | field_config_routes、兼容读取 | 是 | 中英文文件名混用，残留 `test_table_xyz.json` |

**已确认的中文名冲突（【配置】）**：

| 表名 | table_name_mappings | table_name_cn | merged_schema |
|---|---|---|---|
| `business_checklist` | 业务清单配置 | 业务清单 | 业务清单配置 |
| `retirement_cert_records` | 退休证签发记录 | 退休证书记录 | 退休证签发记录 |
| `retirement_report_form` | 退休呈报表 | 退休申报表 | — |
| `salary_data` | 工资数据 | — | 最新工资包数据 |
| `test_wage_fix` | 测试工资表修复 | — | 最新工资包数据测试 |

另有 6 张表只出现在 `table_name_cn` 或 `merged_schema`，未进入反向映射；`table_name_mappings` 中还有至少 5 条映射在备份库里找不到可用同名表（2 条超长表名被截断、1 个视图、`todo_work_items` 未建表、`chu_ru_jing_...` 未入库）。【配置+备份库】

### 2.5 数据存储与数据库

- 备份库共 **126 张表**，其中 6 张为中文表名：`教师死亡待办处理记录`、`教师死亡待办工作`、`死亡登记信息`、`高龄提醒处理记录`、`高龄提醒记录`、`高龄老人补贴信息`。【备份库】
- 字段命名三套并存：
  - 中文列：`teacher_basic_info`（`"姓名"`、`"身份证号码"`…）、6 张中文表、`template_configs`（`"模板id"`、`"配置json"`）。【备份库】
  - 英文列：`teacher_unit`、`post_appointment_info`、`salary_info`、`performance_pay_approval`、`todo_items` 等。【备份库】
  - 无意义英文列：`octogenarian_elderly_subsidy_info.field_53/field_55`、`party_member_info_summary_backup_2026.field_140`。【备份库】
- 由于 Postgres 标识符上限 63 字节，两张超长英文表名在库中被截断：
  - 配置/菜单：`zao_yang_shi_tai_ping_zhen_zhong_xin_xue_xiao_dang_yuan_xin_xi_biao`（67 字符）→ 库中实际：`..._xin_xi_`（63）
  - 配置/菜单：`shi_ye_dan_wei_tui_xiu_ren_yuan_tui_xiu_fei_bian_dong_ming_xi_biao_20150819`（75 字符）→ 库中实际：`..._ming_xi_b`（63）
  - 影响：`information_schema.columns WHERE table_name = '全名'` 取不到列 → 这两张表在通用视图里**筛选/搜索会被静默忽略、字典关联失效**；表结构管理按配置名也找不到实际表。`SELECT * FROM 表名` 因 Postgres 自动截断通常仍能出数据，所以页面不一定报错，问题更隐蔽。【代码+备份库+推断】
- 模板类表至少 7 张并存：`document_templates`、`templates`、`template_configs`、`universal_templates`、`template_field_mapping`、`template_field_mappings`、`data_filling_field_mappings`；另有 `universal_field_mapping`、`table_field_relations`、`saved_exports`。【备份库+代码】
- 待办/清单类表至少 3 套：`todo_items/todo_history/todo_templates`、`checklist_*`、`business_checklist*`；另有 `unified_todos`、`pending_triggers`、`custom_todo_stats`。【备份库+代码】
- 绩效类：`performance_pay_approval`(+`_detail`)、`performance_pay_remarks`、`performance_pay_standards`、`town_subsidy_standards`、`dict_salary_dictionary`、`dict_subsidy_dictionary`。【备份库+代码】
- 退休类：`retirement_report_data`、`retirement_report_form`、`retirement_info`、`retirement_cert_records`、`retirement_certificate_data`、`retirement_estimate`、`retirement_approval_stats`、`retirement_reminder_stats`、`tui_xiu_bu_chong_xin_xi`。【备份库+代码】

---

## 三、菜单节点 → 前端路由/页面 → 后端接口 → 数据表/字段映射 链路

### 3.1 链路总览（按菜单模块）

`navigation.json` 共 85 个节点、69 个叶子、8 个一级模块。38 个叶子路径为 `/data/...`，其中 37 个由 `GenericDataView` 动态承接、1 个（表结构管理）由静态路由承接；31 个为其他定制页。【配置+代码】

| 一级模块 | 叶子数 | 主要形态 | 关键后端接口族 | 主要数据表 |
|---|---|---|---|---|
| 系统管理 | 24 | 11 个定制页 + 13 个字典动态页 | `/api/auth`、`/api/admin`、`/api/migration`、`/api/system-tables`、`/api/tag-relations`、`/api/universal-template`、`/api/file-manager`、`/api/snapshots`、`/api/table-structure` | `system_users`、`navigation_modules/backups`、`employee_tag_relations`、`personal_dict_dictionary`、`template_configs`、`saved_exports`、`dict_*` |
| 预警督办 | 5 | 4 个定制页 + 1 个断链 | `/api/todo-system`、`/api/checklist-template` | `todo_items`、`todo_history`、`checklist_templates`、`checklist_template_items`、`business_checklist*` |
| 数据中心 | 4 | 4 个定制页 | `/api/aggregate-query`、`/api/import`、`/api/table-structure`、`/api/admin` | `teacher_basic_info`、`query_configs`、`employee_tag_relations`、动态导入表 |
| 人事管理 | 21 | 4 个定制页 + 17 个动态页 | `/api/data`、`/api/universal-template`、`/api/status-change` | `teacher_basic_info`、`teacher_education_record`、`teacher_personal_identity`、`teacher_unit`、`teacher_certificate_info`、`teacher_training_records`、`teacher_title_info`、`post_appointment_info`、`tui_xiu_bu_chong_xin_xi`、6 张中文表 |
| 薪酬管理 | 7 | 5 个定制页 + 2 个动态页 | `/api/universal-template`、`/api/performance-pay`、`/api/performance-pay-approval`、`/api/performance-pay/standards` | `template_configs`、`template_field_mappings`、`saved_exports`、`performance_pay_approval(_detail)`、`performance_pay_standards`、`town_subsidy_standards`、`salary_info`、`personal_statistics` |
| 学校管理 | 3 | 1 个动态页 + 2 个占位页 | `/api/data` | `school_information_table` |
| 党组织管理 | 4 | 4 个动态页 | `/api/data`、`/api/party/statistics` | `zao_yang...党员信息表`（库中截断）、`party_member_info_summary`、2 张备份表 |
| 报表管理 | 1 | 1 个定制页 | `/api/retirement/calculate` | `teacher_basic_info`、`teacher_personal_identity`、`teacher_unit`、`dict_personal_identity_dictionary`、`dict_unit_dictionary` |

### 3.2 关键业务链路（读代码确认）

#### A. 教师档案（人事管理 · 在职/退休/离世）

```
菜单 /data/teacher_basic_info
 → GenericDataView.vue
 → GET /api/data/schema/teacher_basic_info   （data_routes.py:297；读 merged_schema）
 → GET /api/data/teacher_basic_info?...      （data_routes.py:496；information_schema 取列 + 字典 JOIN）
 → POST/PUT/DELETE /api/data/teacher_basic_info[/{id}]（data_routes.py:921/1629/1727）
 → 写 teacher_basic_info（中文列） + 新增人员备注 + 可选触发 /api/status-change/process
```

- 子表：`teacher_education_record`、`teacher_personal_identity`、`teacher_unit`、`teacher_certificate_info`、`teacher_training_records`、`teacher_title_info`、`post_appointment_info`、`id_card`、`tui_xiu_bu_chong_xin_xi`，均走同一套 `/api/data/{表}`。【代码】
- 字典关联由 `merged_schema_mappings.json` 的 `relation_type/relation_table/relation_display_field` 驱动；`data_routes.py:122` 读取，形成 `JOIN dict_*`。【代码+配置】
- 字段中文名来自 `merged_schema` 的 `sourceField`；DB 列名优先。`teacher_basic_info` 是唯一被特判「列名是中文、不做转换」的表（`data_routes.py:929-930`）。【代码】
- 风险：通用 CRUD 中嵌入了教师备注、党员汇总刷新、职称回填等业务，任何表操作都可能间接触发跨模块写入。【代码】

#### B. 绩效工资（薪酬管理）

| 菜单 | 前端 | 接口 | 数据表 | 状态 |
|---|---|---|---|---|
| 绩效工资审批 | `salary/SalaryPerformanceApproval.vue`（18 行包装）→ `TemplateOperator(template-id="tpl_15cc984d")` | `/api/universal-template/config/{id}`、`/preview/{id}`、`/fill`、`/export`、`/save`、`/download/{id}` | `template_configs`、`template_field_mappings`、`saved_exports`，数据源由模板配置指向 `performance_pay_approval(_detail)` 等 | 可通；模板 ID 硬编码在前端【代码】 |
| 绩效工资历史 | `performance/PerformancePayHistory.vue` | `/api/performance-pay/list`、`/{id}`、`/{id}/download/{file_type}` | `performance_pay_approval`、`saved_exports` | 可通；与 `performance_pay_history_routes.py` 对应【代码】 |
| 绩效工资上传 | `performance/PerformancePayUpload.vue` | `/api/performance-pay/list`、`/{id}/upload-scanned`、`/{id}/download/scanned` | 同上 | 可通【代码】 |
| 绩效工资统计 | `performance/PerformancePayStatistics.vue` | `/api/performance-pay/statistics`、`/statistics/export` | 预期 `performance_pay_approval(_detail)` | **断链**：后端无这两个接口【代码】 |
| 绩效标准设置 | `performance/PerformanceStandards.vue` | `/api/performance-pay/standards/performance[/{id}]`、`/town[/{id}]` | `dict_salary_dictionary`、`dict_subsidy_dictionary`、`performance_pay_standards`、`town_subsidy_standards` | 可通，但**连接的是 `taiping_education_fifteen`**【代码】 |

补充：`performance_pay_routes.py` 还有 `/history`、`/download`、`/download-pdf`、`/upload-scan`、`/scans`、`/yearly-summary`，但前缀是 `/api/performance-pay-approval`；前端 `PerformancePayApprovalDesigner.vue`、`MonthlyPerformanceReport.vue`、`YearlyPerformanceSummary.vue`、`BackupManager.vue` 调用的 `/api/performance-pay-approval/current|save|load-from-database|export|export-monthly|export-yearly|template` 等**全部不存在**。这些组件目前均未被路由引用，属于「死组件调死接口」。【代码】

#### C. 退休业务（人事管理 + 报表管理）

| 菜单 | 前端 | 接口 | 数据表 | 状态 |
|---|---|---|---|---|
| 退休测算 | `retirement/RetirementEstimate.vue` | `GET /api/retirement/calculate`（retirement_routes.py:95） | `teacher_basic_info`、`teacher_personal_identity`、`teacher_unit`、`dict_personal_identity_dictionary`、`dict_unit_dictionary` | 可通；政策计算逻辑在路由内【代码】 |
| 职工退休呈报表 | `RetirementReportForm.vue`（18 行包装）→ `TemplateOperator(tpl_6218b894)` | `/api/universal-template/*` | `template_configs`、`template_field_mappings`、`saved_exports`、`retirement_report_data` | 可通；不使用 `/api/retirement/*`【代码】 |
| 职务升降退休人员申报表 | `RetirementPostChangeReport.vue`（18 行包装）→ `TemplateOperator(tpl_54316417)` | 同上 | 同上 | 可通；模板 ID 硬编码【代码】 |
| 退休教师列表 | `/data/teacher_basic_info?任职状态=退休,离休` | `/api/data/teacher_basic_info` | `teacher_basic_info` | 可通；依赖前端把查询串转成 filter【代码+推断】 |
| 离退休费变动明细表 | `/data/shi_ye_..._biao_20150819`（75 字符） | `/api/data/shi_ye_..._biao_20150819` | 库中实际 63 字符截断名 | 元数据/筛选风险，见 2.5【备份库】 |
| 退休补充信息 | `/data/tui_xiu_bu_chong_xin_xi` | `/api/data/tui_xiu_bu_chong_xin_xi` | 同表（英文列 + merged 中文标签） | 可通【配置】 |

重复实现证据：`retirement_data_routes.py`（`/api/retirement-data`，collect/list/detail/update/calculate/save/generate-report）与 `retirement_report_routes.py`（`/api/retirement`，collect/teachers/data/list/data/detail/data/update/generate-report）功能高度重叠；`report_designer_routes.py` 又实现了一套退休日期计算。三处计算逻辑（`retirement_routes.py`、`utils/retirement_calculator.py`、`utils/todo_scheduler.py`）并存。【代码】

#### D. 待办督办

```
待办工作 /todo/work → TodoWork.vue → TodoList.vue → GET /api/todo-system/todo-list → todo_items
待办历史 /todo/history → TodoHistory.vue → GET /api/todo-system/todo-history → todo_history
待办业务 /todo/business → TodoBusiness.vue → GET /api/todo-system/todo-list、/stats、/custom-todo、/return-todo
                                        → GET /api/checklist-template/list → checklist_templates
清单模板 /todo/checklist-template → ChecklistTemplateView.vue
                                        → /api/checklist-template/*（7 个）
                                        → /api/todo-system/*、/api/universal-template/list
                                        → /api/document-templates/list（后端不存在）
高龄到龄提醒 /todo/octogenarian-reminder → 无路由、无页面 → GenericDataView(octogenarian-reminder)
```

- 定时链路：`scheduler_service` 每 5 分钟 `trigger_monitor`，每天 2:00 `todo_deadline_check`/`archive`/`retirement_reminder_scan`/`octogenarian_scan`，每天 3:00 归档、备份等，共 13 个 job。【代码】
- `utils/todo_scheduler.py` 里还有一份独立的 `start_scheduler()`（退休/高龄扫描），与 `scheduler_service` 的二选一关系没有注释说明；当前只被 `scheduler_service` 引用其扫描函数，未被独立启动。【代码】
- 触发源表：`trigger_conditions`、`trigger_logs`、`pending_triggers`；待办结果：`todo_items`、`todo_history`、`custom_todo_stats`；清单：`checklist_*`、`business_checklist*`。【代码+备份库】
- `TodoBusiness.vue` 调用的 `/api/todo-system/return-todo` 在 `todo_system_routes.py` 中不存在（只有 `POST /todo/{id}/return`），是潜在 404。【代码】

#### E. 通用模板填报

```
菜单 通用模板系统 /system/universal-template
 → TemplateManager.vue
 → /api/universal-template/import|list|config/{id}|preview/{id}|field-mapping|fill|export|save|download/{id}|export-pdf|history
 → services/universal_template_service.UniversalTemplateEngine（2959 行）
 → document_templates / template_configs / template_field_mappings / saved_exports / table_field_relations
```

- 三个业务薄包装页（绩效审批、退休呈报表、职务升降申报表）共用 `TemplateOperator.vue`（1167 行），只差一个硬编码 `template-id`。模板元数据、占位符、字段映射、导出都在后端通用引擎里。【代码】
- 导出链：Excel 用 openpyxl 原样填充；PDF 依赖 LibreOffice（`C:\Program Files\LibreOffice...`，`universal_template_routes.py:263-264`）或 win32com；Word 导出使用硬编码路径 `D:\erp_thirteen\数据库信息\模板\...`（`universal_template_routes.py:1284-1285`）。这些路径在当前机器上很可能不存在。【代码】
- `TableStructure.vue`、`FieldConfigPanel`、`TemplateManager` 分别通过 `/api/table-structure/*`、`/api/field-configs/*`、`/api/universal-template/*` 修改同一批配置，缺少统一入口与变更日志。【代码】

#### F. 数据导入（数据中心）

```
DataImportWorkbench.vue
 → components/import/FileSelectionPanel.vue → /api/import/parse-file
 → components/import/FieldConfigPanel.vue  → /api/import/translate-table-name|translate-field-names|check-table-name
 → views/import/FieldConfigPanel.vue       → /api/import/optimize-field-names|validate-mapping-quality|get-translation-suggestions
 → components/import/DataPreviewPanel.vue  → /api/import/validate|export-error-data
 → components/import/ConfirmImportPanel.vue→ /api/import/analyze|finalize
```

`/api/import/finalize` 的写入面（【代码】）：

1. `field_name_manager.process_field_configs` 生成全局唯一英文字段名；
2. `table_name_manager.check_table_name` 判定新表/同名同构/同名异构；
3. `force_overwrite=true` 时执行 `DROP TABLE IF EXISTS ... CASCADE`（`import_routes.py:739-752`）；
4. `ImportService.import_data` 动态 `CREATE TABLE` / `ALTER TABLE ADD COLUMN` / upsert 数据；
5. `_update_schema_config` 写 `merged_schema_mappings.json`；
6. `_update_navigation_config` 写 `navigation.json`（新增模块/子模块/`table-*` 节点）；
7. 注册/清理 `table_name_mappings.json`。

同目录还有第二套 `UniversalImportServiceV3`（`/api/import/import-v3`），只写 `merged_schema`、不写导航，批量插入实现不同；前端目前只调 `/finalize`，v3 实际未被页面使用。【代码】

#### G. 系统管理

| 菜单 | 页面 | 接口 | 表/文件 | 状态 |
|---|---|---|---|---|
| 用户管理 | `system/UserManagement.vue` | `/api/auth/users`、`/api/auth/units` | `system_users`、`unit_hierarchy` | 可通；县级管理员才能管理【代码】 |
| 模块管理 | `system/ModuleManagement.vue` | `/api/data/modules`、`/api/navigation-admin/tree`、`PUT /api/navigation-admin/tree` | `navigation.json` | 可通；直接改文件【代码】 |
| 数据表管理 | `admin/TableManagementView.vue` | `/api/admin/tables`、`/api/admin/cleanup-table` | information_schema + 3 套配置 | 可通；可删表【代码】 |
| 数据迁移 | `system/DataMigration.vue` | `/api/migration/*`、`/api/table-structure/*` | `merged_schema`、标签表 | 可通【代码】 |
| 数据表导出导入 | `system/SystemTableExport.vue` | `/api/system-tables/export-fields`、`/import-from-workbook` | 任意表 | 可通；整表 Excel 覆盖【代码】 |
| 标签关系 | `system/TagRelations.vue` | `/api/tag-relations/*`、`/api/data/teacher_basic_info` | `employee_tag_relations`、`personal_dict_dictionary` | 可通【代码】 |
| 文件管理 | `system/FileManager.vue` | `/api/file-manager/list|delete|batch-delete|preview` | 本地文件系统 | 可通；无路径白名单证据【代码】 |
| 系统自动备份 | `system/SystemBackup.vue` | `/api/system/backup/*`（9 个） | 文件 + git + pg_dump | 可通；Windows 路径【代码】 |
| 数据库自动备份 | `system/BackupSettings.vue` | `/api/backup-config/*`（16 个） | `db_backup_status.json`、Feishu、git | 可通；硬编码 8000【代码】 |
| 按单位备份 | `system/UnitBackup.vue` | `/api/unit-backup` | 业务表按单位导出 | 路由未在菜单出现，页面仅通过 Router 手动可达【代码】 |
| 历史快照 | `system/SnapshotHistory.vue` | `/api/snapshots/*`（5 个） | `data_history_snapshots`（**fifteen 库**） | 可通但跨库【代码】 |
| 表结构管理 | `data/TableStructure.vue` | `/api/table-structure/*`（13 个） | `merged_schema` + information_schema | 可通【代码】 |
| 数据清理工具 | `admin/DataCleanupView.vue` | `/api/admin/list-deletable-tables`、`/cleanup-table` | 任意表 | 开发工具，建议下线【代码】 |

### 3.3 断链与不可达清单（均已读代码确认）

| # | 菜单/入口 | 现象 | 证据 |
|---|---|---|---|
| 1 | 高龄到龄提醒 `/todo/octogenarian-reminder` | 无显式路由，落入 `/:moduleId/:tableName` → `GenericDataView(tableName=octogenarian-reminder)`，表不存在；`component: OctogenarianReminder` 在 `views/` 中也没有文件 | `navigation.json`、`router/index.ts:259-266` |
| 2 | 补贴发放管理 `/system/octogenarian/subsidy` | 无显式路由，落入 `/system/:moduleId/:tableName` → `GenericDataView(tableName=subsidy)`；`SubsidyManagement.vue` 存在但未被 Router 引用，且它调用的 `/api/octogenarian/*` 后端不存在 | `router/index.ts:278-286`、`SubsidyManagement.vue` |
| 3 | 绩效工资统计 | `/api/performance-pay/statistics` 与 `/statistics/export` 后端不存在 | `PerformancePayStatistics.vue` vs `routes/performance_pay_*.py` |
| 4 | 报表查看 `/report-view/:templateId/:teacherId` | `ReportView.vue` 调 `/api/templates/*`、`/api/template-field-mapping/*`，后端整族不存在；仅 `ChecklistDrawer` 在 `template_type != 'universal'` 时跳转 | `ReportView.vue:171-553`、`router/index.ts:308-316` |
| 5 | 通用模板旧页 `UniversalTemplate.vue` | 调 `/api/universal-template/${id}`、`/refresh-placeholders`、`/batch-export`、`/summary-export`、`/save-remark`、`/field-mapping/${id}` 等，多数不存在；该页面未被路由引用 | `UniversalTemplate.vue` |
| 6 | 待办业务「退回」 | 前端调 `/api/todo-system/return-todo`，后端无此路径（只有 `/todo/{id}/return`） | `TodoBusiness.vue:645/715` |
| 7 | 文档模板列表 | `ChecklistTemplateView.vue` 调 `/api/document-templates/list`，后端无此路径 | `ChecklistTemplateView.vue` |
| 8 | 旧导入页 `views/import/FieldConfigPanel.vue` 等 | 调 `/api/data/table/{table}/fields`、`/api/data/tables`，`data_routes` 无此路径；该组件被 `DataImportWorkbench` 的组件版替代 | `views/import/FieldConfigPanel.vue` |
| 9 | 旧绩效设计器 | `PerformancePayApprovalDesigner` / `MonthlyPerformanceReport` / `YearlyPerformanceSummary` / `BackupManager` 调大量不存在接口，组件本身未挂载 | 见 3.2-B |

> 说明：上表 5/8/9 属于死页面/死组件，不影响当前菜单；1/2/3/4/6/7 会影响用户可见路径，应优先处理。

---

## 四、存量问题与风险清单（按影响面排序）

排序原则：**业务阻断/数据安全 > 数据一致性 > 维护成本 > 体验**。每条均给出证据与性质。

### S1（最高，需先处理）

#### R1. 数据库库名分裂：`taiping_education` vs `taiping_education_fifteen`
- 证据【代码】：55 个文件硬编码 `taiping_password`；其中 `routes/performance_pay_standards_routes.py:12`、`routes/snapshot_routes.py:16`、`core/dynamic_db.py:13` 指向 `taiping_education_fifteen`，其余（含 `data_routes.py:14/21`、`auth_routes.py:25`、`import_service.py:30`）指向 `taiping_education`。`启动后端.bat:11` 又声称数据库是 `taiping_education_fifteen`。
- 证据【备份库】：38 份 SQL 备份全部是 `taiping_education_*`，没有任何 `fifteen` 备份。
- 影响：绩效标准、历史快照读写的是另一个库；备份/恢复覆盖不到 `fifteen`，一旦故障这两块数据无备份。参数化/迁移时库名不一致会导致「页面能开、数据不对」。
- 判断：这是当前**第一优先**的数据安全风险。

#### R2. 导入功能可不可逆删表，且同时改写四类配置
- 证据【代码】：`routes/import_routes.py:718-752` 的 `force_overwrite` 分支执行 `DROP TABLE IF EXISTS "{old}" CASCADE`；`services/import_service.py:408-439` 动态 `CREATE TABLE`；`import_service.py:852-1032` 写 `merged_schema` 与 `navigation.json`；`core/field_config_manager.py:230-340` 再写一次 `merged_schema`。
- 影响：误操作会删业务表并级联删外键数据；配置 JSON 无事务、无审计、无版本号，多个写者并发会互相覆盖。
- 判断：需要在「改造第 0/3 阶段」加确认、审计、备份与锁，不能留到后期。

#### R3. 认证与授权不完整
- 证据【代码】：`auth_routes.py:30-31` token 存进程内字典；`:72-74` SHA256 固定盐 `erp13_{password}_salt`；`:95-103` 首次启动自动建 `admin/admin666`；`:139` 明文比对哈希；`main.py:56-60` CORS `allow_origins=["*"]`；`router/index.ts:511` 把 token 放在 URL query 里校验；业务接口（`/api/data/*`、`/api/system/backup/*`、`/api/unit-backup`、`/api/migration/*`）没有统一鉴权依赖。
- 影响：任何能访问后端端口的人可读写全部数据、触发备份/恢复/git pull；后端重启后所有用户被登出；默认口令可被直接利用。
- 判断：Web 化/上云前必须解决。

#### R4. 菜单断链与接口缺失（用户可见）
- 证据【代码】：见 3.3；`高龄到龄提醒`、`补贴发放管理`、`绩效工资统计`、`ReportView`、`TodoBusiness.return-todo`、`document-templates/list`。
- 影响：用户点击报错或看到空表；其中「高龄到龄提醒」是业务主入口之一。
- 判断：修复成本低、收益高，应在单一事实源建立后立即做。

#### R5. 中文名多源与字段映射覆盖不足
- 证据【配置】：7 套映射来源（`table_name_mappings`、`merged_schema`、`field_mappings`、`table_name_cn`、`table_translations`、`field_name_mappings`、`field_configs/`）；16 处中文名不一致（名称不同或一侧为空）；`merged_schema` 57 表 vs 反向映射 125 表 vs DB 126 表；`table_translations` 仅 1 表；6 张中文表、`dict_party_relation_status`、两张党员备份表没有 `merged_schema` 条目。
- 影响【推断】：无映射时 `data_routes` 回退 DB 列名。`dict_party_relation_status`、`party_member_info_summary_backup_2026` 是英文/无意义列，界面会显示 `name/description/field_140`，直接违反「面向用户全部中文」的项目宪法规则；同一张表在不同页面还可能显示不同中文名。
- 判断：这是「配置驱动」架构的根问题，必须先收敛。

### S2（高，紧随 S1）

#### R6. 备份/恢复/快照链路跨库、跨平台且缺审计
- 证据【代码】：`backup_routes.py:66/399` 与 `db_backup_service.py:255-285` 搜索 `C:\Program Files\PostgreSQL\*\bin\pg_dump.exe`、`C:\Program Files\Git\...`；`backup_routes.py:314` 提供 `rollback`、`:387` 提供 `restore-db`、`:274` 提供 `pull-updates`、`:237` 提供 `push`；`backup_config_routes.py` 另有 16 个配置/运行接口；`unit_backup_routes.py` 第三套；`snapshot_routes.py` 第四套（fifteen 库）。
- 影响：恢复/回滚是最高危操作，却没有鉴权与审计；在 Linux 沙箱下 `pg_dump` 路径全部失效；四套备份并存，状态文件与「最后备份时间」口径不一致。
- 判断：保留一套为主（`db_backup_service` + `backup_config`），其余标注为工具或下线。

#### R7. 定时任务重复、临时任务遗留、必须单 worker
- 证据【代码】：`services/scheduler_service.py` 注册 13 个 job，其中 `db_backup_temp_10/12/16` 是「2026-09-09 临时备份验证」遗留（`:240-280`）；`utils/todo_scheduler.py:466` 还有独立 `start_scheduler()`；`main.py:37` 与 `:369` 两处启动；`scheduler_service.py:14` 使用进程内 `BackgroundScheduler`。
- 影响：多 worker 会重复执行扫描/备份；临时任务会在每天 10/12/16 点额外触发全库备份，与 2 点任务叠加；任务失败只写日志，无告警闭环（`supervisor/state/ALERT_FALLBACK.txt` 已有 8000 端口连接失败记录）。
- 判断：在部署规范中锁定单 worker，删除临时 job，合并两套调度器。

#### R8. Windows 强依赖
- 证据【代码】：`main.py:253-271`（`D:\exports` + `explorer` + `tkinter`）；`routes/excel_to_pdf.py:33-87`（`win32com`、LibreOffice Windows 路径）；`universal_template_routes.py:263-264/1284-1285`（LibreOffice + `D:\erp_thirteen\...docx`）；`services/performance_excel_exporter.py:16/252/288`（`D:\erp_thirteen\...xlsx`）；`backup_routes.py:66/399`、`db_backup_service.py:255-285`（`C:\Program Files\...`）；根目录 `.bat`/`.ps1`/`supervisor`。
- 影响：Linux 沙箱无法直接运行；PDF/Word/备份/选择目录功能全部不可用；迁移到容器需要逐项替换。
- 判断：本期只读梳理不处理；改造时按「可替换适配器」处理，不要在业务代码里继续扩散。

#### R9. 端口与 API 基址不一致
- 证据【代码/脚本】：`main.py:377`=8000、`vite.config.ts:28-42`=8000、`启动全部服务器.bat:11/35/45`=8001+5174、`启动后端.bat:10`=8001（实际仍 8000）、`重启后端.bat`=8000、`BackupSettings.vue:247` 硬编码 `http://localhost:8000`、4 个文件默认 `VITE_API_BASE_URL || 'http://localhost:8000'`、2 个文件用空串。
- 影响：换端口或远程访问时，部分页面直连 localhost 失败；用户会看到「有的页面能用、有的页面 404」。
- 判断：统一为「前端只写相对路径 + 单一代理/网关」，删除所有页面级 baseURL。

#### R10. 配置/代码/数据库字段命名三元不一致
- 证据【代码+配置+备份库】：`teacher_basic_info` DB 列是中文，`merged_schema` 的 `targetField` 是英文（`name/gender/id_card`），`field_configs/教师基础信息字段配置.json` 的 `targetField` 又是中文；`data_routes.py:926-929` 只能对 `teacher_basic_info` 特判跳过转换。`data_routes.py:35-80` 对其他所有表执行「中文→英文」转换，若某表 DB 列实际是中文就会写失败。【推断：需逐表核对】
- 影响：新增/编辑在不同表上行为不一致；导入生成的表与历史表字段风格不统一；任何「统一改造」都可能碰坏特判。
- 判断：需要一张「表-列-类型-中文名-是否特判」的权威清单，作为后续重构的基线。

### S3（中，影响维护成本与交付效率）

#### R11. 重复实现
- 退休：`retirement_routes.py`、`retirement_data_routes.py`、`retirement_report_routes.py`、`report_designer_routes.py` 四套；计算函数三处（`retirement_routes.py:19/34`、`utils/retirement_calculator.py`、`utils/todo_scheduler.py:120`）。【代码】
- 导入：`import_service.py`（SQLAlchemy + 导航/配置）与 `universal_import_service_v3.py`（psycopg2 + 批量）两套；另有 v1/v2 完全未使用。【代码】
- 模板：`universal_template_service` 在用；`template_engine`、`smart_template_engine`、`word_template_engine`、`placeholder_template_engine`、`template_analyzer`、`pdf_filler`、`pdf_exporter` 等 20+ 个未使用。【代码】
- 待办/清单：`todo_*`、`checklist_*`、`business_checklist*` 三套表与多套路由。【备份库+代码】
- 备份：`backup_routes`、`backup_config_routes`、`unit_backup_routes`、`snapshot_routes`、`db_backup_service`、`system_backup_job` 六处。【代码】
- 判断：重复不是「多写几行」，而是同一业务存在多个事实源，改一处必漏另一处。

#### R12. 死代码规模
- 证据【代码】：59 个 service 中 37 个无引用；16 个 core 中 8 个无引用；94 个 Vue 中 17 个视图无引用、7 个组件无引用；37 个路由文件 4 个未注册；`src` 下还有 `*.backup_20260727*`、`vite.config.ts.timestamp-*.mjs`、`performance/PerformancePayApproval.vue.backup_*`。
- 影响：阅读成本、误改风险、构建体积；新人无法判断「哪套是现行」。
- 判断：按团队约定「先移到备份目录观察，不直接删」，在 P4 统一处理。

#### R13. 前端单体与硬编码
- 证据【代码】：`GenericDataView.vue` 2451 行、`components/import/FieldConfigPanel.vue` 1438 行、`TemplateOperator.vue` 1167 行；`GenericDataView.vue:1008-1016` 在 schema 接口失败时回退硬编码 `name/created_at` 字段；三个包装页硬编码 `tpl_*`；`data_routes.py:1811-1841` 的 `/ui-components/{table}` 返回硬编码三个动作；`dashboard_routes.py` 里状态值 `'pending'`、`'退休'`、`'去世'` 直接写在 SQL。【代码】
- 影响：违反「禁止硬编码」规则；模板 ID 换库/换环境即失效；通用页难以测试。
- 判断：P5/P6 处理，先抽 API client 与配置化动作。

#### R14. 数据表命名与测试数据污染
- 证据【备份库】：`test_import_2026`、`test_table_xyz`、`test_wage`、`test_wage_fix`、`employee_tag_relations_backup`、`teacher_certificate_info_backup`；`octogenarian_elderly_subsidy_info`（英文无意义列）与 `高龄老人补贴信息`（中文列）并存；`field_configs/test_table_xyz.json`。
- 证据【配置】：`navigation.json` 的「备份查询」下直接挂了两张 `party_member_info_summary_backup_*` 业务备份表；`merged_schema` 里还有 `test_slash_fields`。
- 影响：菜单出现测试/备份数据；同一业务两份表，报表口径可能取错。
- 判断：需要业务确认后再下线，不能自行删。

#### R15. 工程化缺口
- 证据：仓库无 `requirements.txt`/`pyproject.toml`/`Pipfile`（已查找确认）；后端依赖需从 import 反推：`fastapi/uvicorn/psycopg2/sqlalchemy/pydantic/apscheduler/openpyxl/pandas/xlrd/python-docx/reportlab/PyPDF2/pdfplumber/pdf2image/pillow/bs4/requests/fuzzywuzzy/pypinyin/deep_translator/playwright/pythoncom/win32com` 等；前端无 `npm test`/lint 脚本，只有 `dev/build/preview`；无数据库迁移框架（大量 `database/migrate_*.py` 一次性脚本）。
- 影响：新环境搭建不可复现；改动无法自动回归；表结构变更靠人记。
- 判断：P0 必须补齐依赖清单与启动脚本（Linux 版）。

### S4（低，但应记录）

- R16. 日志与调试残留：`print` 遍布路由/服务（如 `import_service.py` 的「[导航配置]」日志），根目录大量 `test_*/check_*/fix_*.py`，`backend/` 下有 `debug_fill_log*.txt`、`api_response.html`、`preview_simulation.html` 等临时产物。【代码】
- R17. 静态目录与文件服务：`main.py:63-72` 挂载 `uploads/templates_test`、`static`、`static/templates`，无鉴权；文件管理接口也无路径白名单证据。【代码】
- R18. 前端 WebSocket 死能力：`utils/websocket.ts` 存在，后端无 WebSocket 端点；`eventBus.ts` 与之并存。【代码】
- R19. 菜单节点 `component` 字段与实际路由脱节（如 `Modules` vs `ModuleManagement.vue`），当前靠 `path` 匹配，`component` 仅作元数据，容易误配。【代码】
- R20. 重复菜单 ID/路径：`personnel-title-post` 作为模块 ID 出现两次、路径分别为 `/personnel/active/title-post` 与 `/personnel/sub-personnel-title-post`；后者无对应路由，点击落入兜底动态页。【配置+代码】

---

## 五、改造切入建议（按依赖顺序，不并行跳步）

> 原则：先把「可运行、可回滚、可核对」立起来，再动业务；每一步有独立验收与回滚点。以下顺序不建议调换。

### 阶段 0：基线冻结与可运行化（不改业务逻辑）
1. 冻结当前 commit，打 tag；把本报告附录 A 作为「菜单-路由-接口-表」基线快照。
2. 生成并提交 `requirements.txt`（按 import 反推，去掉 win32com/pythoncom 或用 extras 隔离）；补 Linux 启动脚本与 `.env.example`。
3. 统一端口为 **8000**、前端 **5173**；删除页面级 `http://localhost:8000`，全部改相对路径；`启动*.bat` 统一口径。
4. 库名统一：先确认 `taiping_education_fifteen` 是否真实存在且含数据；若不存在，把 3 处 fifteen 改回 `taiping_education`；若存在，纳入备份范围并在配置中显式声明「双库」。
5. 做一次「备份→恢复→核对行数」演练，记录基线行数。
- 验收：Linux 单 worker 启动成功；登录、首页统计、教师基础信息 CRUD、通用模板填报、待办列表可用；备份可恢复。
- 回滚：保留原 Windows 启动方式与备份文件，不改表结构。

### 阶段 1：建立单一事实源与一致性校验（只读 + 配置整理）
1. 以 `table_name_mappings.json` + `merged_schema_mappings.json` 为主，合并 `table_name_cn`/`table_translations`，消除 16 处冲突；补 6 张中文表和 `dict_party_relation_status` 等缺失映射。
2. 为 69 个菜单叶子建立清单（附录 A），标注：路由是否存在、接口是否存在、表是否存在、是否有字段映射、是否为死页面。
3. 写一个**只读**校验脚本（建议放 `tools/`，不写库）：检查菜单路径可达、表名与 DB 一致、中文名唯一、映射覆盖、63 字节超限。
4. 处理超长表名：二选一——重命名为 ≤63 字节的英文名（需同步菜单/映射/代码），或在系统中登记「DB 实际名」并让 `information_schema` 查询使用实际名。
- 验收：校验脚本 0 冲突、0 断链、0 超长；菜单清单与实际一致。
- 回滚：只改配置与新增只读脚本，保留原文件备份。

### 阶段 2：修复用户可见断链
按 3.3 的 1/2/3/4/6/7 逐项处理：补路由/补页面/补接口，或从 `navigation.json` 下线并通知业务。
- 高龄到龄提醒：优先补 `OctogenarianReminder.vue` 或改为待办系统筛选视图。
- 补贴发放管理：确认 `SubsidyManagement.vue` 是否现行；若是，补 `/api/octogenarian/*` 并把路由挂回；若否，下线菜单。
- 绩效工资统计：补 `/api/performance-pay/statistics` 与导出，或暂时下线菜单。
- ReportView：确认是否仍需要旧报表；若需要，补 `/api/templates/*`；若已被 `UniversalReportView` 取代，删除跳转分支。
- 验收：69 个菜单逐一点击无 404/空白；3.3 清单清零。

### 阶段 3：安全与危险操作收敛
1. 统一鉴权依赖（至少覆盖 `/api/data/*` 写操作、`/api/system/*`、`/api/backup-config/*`、`/api/unit-backup/*`、`/api/migration/*`、`/api/admin/*`）；token 改持久化（DB/Redis），密码改 bcrypt/argon2，去掉默认 admin 或强制首次改密。
2. CORS 改白名单；token 不再走 URL query。
3. 导入 `force_overwrite` 增加「二次确认 + 自动备份 + 操作审计」；备份/恢复/`git pull`/`rollback` 增加权限与审计日志。
4. 文件管理/导出路径增加白名单，禁止任意路径读写。
- 验收：未登录访问业务 API 返回 401；危险操作有审计记录；默认口令不存在。
- 回滚：鉴权开关可按路由灰度（先只记日志不拦截），确认无遗漏后再强制。

### 阶段 4：去重与分层（先备份后移动）
1. 前端：新增 `src/api/`（按领域：teacher/performance/retirement/todo/template/system），页面只调 api 层；统一导出组合式函数。
2. 后端：合并退休三套路由为一套（保留 `/api/retirement` 对外契约，内部收敛）；导入只保留一套（建议 `ImportService` 作为唯一入口，v3 逻辑并入或明确定位为内部批处理）；模板只保留 `universal_template_service`。
3. 调度器合并为一套（`scheduler_service`），删除 `db_backup_temp_*`，把 `utils/todo_scheduler` 的扫描函数作为纯函数调用。
4. 死代码按团队约定**移到备份目录观察**，不直接删除；附「替代关系表」。
- 验收：删除清单逐项回归；接口契约不变；定时任务列表与预期一致。
- 回滚：备份目录可整体还原；路由契约未变。

### 阶段 5：数据模型收敛与迁移
1. 模板表、待办/清单表、绩效表、退休表分别确定主表，其余标为历史表；写迁移脚本 + 回滚脚本。
2. 统一字段命名策略：新表英文列 + `merged_schema` 中文标签；历史中文列保持只读兼容，不再扩散。
3. 建立迁移框架（Alembic 或最小版本表），停止新增一次性 `database/migrate_*.py`。
- 验收：所有报表/导出取数口径一致；迁移可重复执行；回滚演练通过。
- 回滚：保留迁移前全库备份；每步迁移单独可回滚。

### 阶段 6：前端页面治理
1. 拆分 `GenericDataView.vue`（表格/筛选/表单/导入导出/状态流转），去掉 schema 失败时的硬编码回退。
2. 三个模板包装页的 `tpl_*` 改为配置（菜单参数或模板配置表），不再写死在代码。
3. 动态动作栏改为配置驱动（`ui_components.json` 目前是空的，`/ui-components/{table}` 返回硬编码数组）。
- 验收：核心页面单文件 < 800 行；无硬编码模板 ID；无英文列名出现在界面。

---

## 六、附录

### 附录 A：69 个菜单叶子链路全量清单

> 说明：`映射` 列「Y/字段数」表示 `merged_schema_mappings.json` 是否存在该表及字段数；`N` 表示无字段映射，界面标签回退数据库列名（可能是英文）。`可通` 为读代码判断，未运行验证。

#### A1 系统管理（24）

| 菜单节点 | 路由 / 组件 | 后端接口 | 数据表 | 映射 | 状态 |
|---|---|---|---|---|---|
| 用户管理 | `/system/users` / `UserManagement.vue` | `/api/auth/users`、`/api/auth/units` | `system_users`、`unit_hierarchy` | — | 可通 |
| 系统自动备份 | `/system/backup` / `SystemBackup.vue` | `/api/system/backup/*` | 文件/git | — | 可通 |
| 数据库自动备份 | `/system/db-backup` / `BackupSettings.vue` | `/api/backup-config/*` | `db_backup_status.json` | — | 可通 |
| 模块管理 | `/system/module-mgt` / `ModuleManagement.vue` | `/api/data/modules`、`/api/navigation-admin/tree` | `navigation.json` | — | 可通 |
| 数据表管理 | `/system/table-mgt` / `TableManagementView.vue` | `/api/admin/tables`、`/api/admin/cleanup-table` | information_schema + 配置 | — | 可通 |
| 数据迁移 | `/system/data-migration` / `DataMigration.vue` | `/api/migration/*`、`/api/table-structure/*` | `merged_schema`、标签表 | — | 可通 |
| 数据表导出导入 | `/system/table-export` / `SystemTableExport.vue` | `/api/system-tables/*` | 任意表 | — | 可通 |
| 标签关系管理 | `/system/tag-relations` / `TagRelations.vue` | `/api/tag-relations/*` | `employee_tag_relations`、`personal_dict_dictionary` | — | 可通 |
| 通用模板系统 | `/system/universal-template` / `TemplateManager.vue` | `/api/universal-template/*` | `template_configs`、`template_field_mappings`、`saved_exports` | — | 可通 |
| 文件管理 | `/system/file-manager` / `FileManager.vue` | `/api/file-manager/*` | 本地文件 | — | 可通 |
| 历史快照 | `/system/snapshot-history` / `SnapshotHistory.vue` | `/api/snapshots/*` | `data_history_snapshots`（fifteen 库） | — | 跨库 |
| 学历类型字典 | `/data/dict_education_type_dictionary` / GenericDataView | `/api/data/dict_education_type_dictionary` | `dict_education_type_dictionary` | Y/1 | 可通 |
| 单位名称字典 | `/data/dict_unit_dictionary` | 同上 | `dict_unit_dictionary` | Y/1 | 可通 |
| 标签字典 | `/data/personal_dict_dictionary` | 同上 | `personal_dict_dictionary` | Y/1 | 可通 |
| 绩效工资标准字典 | `/data/dict_salary_dictionary` | 同上 | `dict_salary_dictionary` | Y/2 | 可通 |
| 乡镇补贴标准字典 | `/data/dict_subsidy_dictionary` | 同上 | `dict_subsidy_dictionary` | Y/1 | 可通 |
| 个人身份字典 | `/data/dict_personal_identity_dictionary` | 同上 | 同表 | Y/1 | 可通 |
| 教师资格字典 | `/data/dict_teacher_dictionary` | 同上 | 同表 | Y/2 | 可通 |
| 任职状态字典 | `/data/dict_dictionary` | 同上 | `dict_dictionary` | Y/4 | 可通 |
| 学历层次字典 | `/data/dict_education_level_dictionary` | 同上 | 同表 | Y/1 | 可通 |
| 岗位名称字典 | `/data/dict_dictionary_personal` | 同上 | 同表 | Y/1 | 可通 |
| 岗位等级字典 | `/data/dict_grade_dictionary` | 同上 | 同表 | Y/1 | 可通 |
| 职称字典 | `/data/title_info` | 同上 | `title_info` | Y/1 | 可通 |
| 组织关系状态字典 | `/data/dict_party_relation_status` | 同上 | `dict_party_relation_status`（英文列） | N | 中文标签缺失 |

#### A2 预警督办（5）

| 菜单节点 | 路由 / 组件 | 后端接口 | 数据表 | 状态 |
|---|---|---|---|---|
| 待办业务管理 | `/todo/business` / `TodoBusiness.vue` | `/api/todo-system/todo-list|stats|custom-todo`、`/api/checklist-template/list` | `todo_items`、`checklist_templates` | 部分接口路径不符（return-todo） |
| 清单模板管理 | `/todo/checklist-template` / `ChecklistTemplateView.vue` | `/api/checklist-template/*`、`/api/todo-system/*`、`/api/universal-template/list` | `checklist_templates`、`checklist_template_items`、`checklist_trigger_conditions`、`business_checklist*` | 可通；`document-templates/list` 缺失 |
| 待办工作 | `/todo/work` / `TodoWork.vue` + `TodoList.vue` | `/api/todo-system/todo-list`、`/todo/{id}/return` | `todo_items`、`todo_history` | 可通 |
| 待办历史 | `/todo/history` / `TodoHistory.vue` | `/api/todo-system/todo-history` | `todo_history` | 可通 |
| 高龄到龄提醒 | `/todo/octogenarian-reminder` / **无页面** | 无 | 预期 `高龄提醒记录`、`高龄提醒处理记录` | **断链** |

#### A3 数据中心（4）

| 菜单节点 | 路由 / 组件 | 后端接口 | 数据表 | 状态 |
|---|---|---|---|---|
| 聚合查询 | `/performance/aggregate-query` / `AggregateQuery.vue` | `/api/aggregate-query/tables|fields|query|dict-values|tags` | `teacher_basic_info`、`personal_dict_dictionary`、`employee_tag_relations`、`query_configs` | 可通 |
| 数据导入 | `/import/workbench` / `DataImportWorkbench.vue` | `/api/import/parse-file|validate|translate-*|finalize` | 动态表 + 4 类配置 | 可通但高危 |
| 表结构管理 | `/data/table-structure` / `TableStructure.vue` | `/api/table-structure/*` | `merged_schema` + information_schema | 可通 |
| 数据清理工具 | `/admin/data-cleanup` / `DataCleanupView.vue` | `/api/admin/list-deletable-tables`、`/cleanup-table` | 任意表 | 可通（开发工具） |

#### A4 人事管理（21）

| 菜单节点 | 路由 / 组件 | 后端接口 | 数据表 | 映射 | 状态 |
|---|---|---|---|---|---|
| 教师基础信息 | `/data/teacher_basic_info` | `/api/data/teacher_basic_info` | `teacher_basic_info`（中文列） | Y/15 | 可通（特判） |
| 职称岗位管理（子模块） | `/personnel/active/title-post` / 无显式路由 | 落入 `/:parentId/:moduleId/:tableName` | — | — | 模块节点，点击可能进入空动态页 |
| 教师学历记录 | `/data/teacher_education_record` | `/api/data/teacher_education_record` | 同表 | Y/8 | 可通 |
| 教师个人身份 | `/data/teacher_personal_identity` | 同上 | 同表 | Y/3 | 可通 |
| 教师培训记录 | `/data/teacher_training_records` | 同上 | 同表 | Y/11 | 可通 |
| 教师所在单位 | `/data/teacher_unit` | 同上 | 同表（英文列） | Y/3 | 可通 |
| 身份证属性 | `/data/id_card` | 同上 | `id_card` | Y/28 | 可通 |
| 教师资格证信息 | `/data/teacher_certificate_info` | 同上 | 同表 | Y/9 | 可通 |
| 退休教师列表 | `/data/teacher_basic_info?任职状态=退休,离休` | 同上 | `teacher_basic_info` | Y/15 | 可通（筛选依赖前端转换） |
| 离退休费变动明细表 | `/data/shi_ye_..._biao_20150819`（75 字符） | 同上 | 库中 63 字符截断名 | Y/11 | 元数据/筛选风险 |
| 退休补充信息 | `/data/tui_xiu_bu_chong_xin_xi` | 同上 | 同表 | Y/13 | 可通 |
| 职务升降退休人员申报表 | `/personnel/retired/post-change-report` / 包装页 | `/api/universal-template/*` | `template_configs`、`saved_exports` | — | 可通（模板 ID 硬编码） |
| 职工退休呈报表 | `/personnel/retired/retirement-report` / 包装页 | 同上 | 同上 + `retirement_report_data` | — | 可通（模板 ID 硬编码） |
| 离世教师列表 | `/data/teacher_basic_info?任职状态=去世` | `/api/data/teacher_basic_info` | `teacher_basic_info` | Y/15 | 可通 |
| 教师死亡待办处理记录 | `/data/教师死亡待办处理记录` | `/api/data/教师死亡待办处理记录` | 同表（中文列） | N | 可打开；无字典关联 |
| 教师死亡待办工作 | `/data/教师死亡待办工作` | 同上 | 同表 | N | 同上 |
| 死亡登记信息 | `/data/死亡登记信息` | 同上 | 同表 | N | 同上 |
| 高龄老人补贴信息 | `/data/高龄老人补贴信息` | 同上 | 同表（中文列） | N | 同上；另有英文表并存 |
| 补贴发放管理 | `/system/octogenarian/subsidy` / **无路由** | `/api/octogenarian/*`（不存在） | `高龄老人补贴信息` | — | **断链** |
| 岗位聘任信息 | `/data/post_appointment_info` | `/api/data/post_appointment_info` | 同表（英文列） | Y/16 | 可通 |
| 职称评定信息 | `/data/teacher_title_info` | `/api/data/teacher_title_info` | 同表 | Y/9 | 可通 |

> 注：A4 共 21 个叶子，其中「职称岗位管理」被菜单重复挂在「在职教师管理」和「人事管理」下（模块 ID 均为 `personnel-title-post`），另有 2 个无子节点的模块路径。

#### A5 薪酬管理（7）

| 菜单节点 | 路由 / 组件 | 后端接口 | 数据表 | 状态 |
|---|---|---|---|---|
| 绩效工资审批 | `/salary/performance/approval` / 包装页 → `TemplateOperator(tpl_15cc984d)` | `/api/universal-template/*` | `template_configs`、`template_field_mappings`、`saved_exports`、`performance_pay_approval(_detail)` | 可通（模板 ID 硬编码） |
| 绩效工资历史 | `/performance/pay-history` | `/api/performance-pay/list`、`/{id}`、`/{id}/download/{type}` | `performance_pay_approval`、`saved_exports` | 可通 |
| 绩效工资统计 | `/performance/pay-statistics` | `/api/performance-pay/statistics`、`/statistics/export` | 预期 `performance_pay_approval(_detail)` | **断链** |
| 绩效工资上传 | `/performance/pay-upload` | `/api/performance-pay/list`、`/{id}/upload-scanned` | 同上 | 可通 |
| 绩效标准设置 | `/performance/standards` | `/api/performance-pay/standards/performance|town` | `dict_salary_dictionary`、`dict_subsidy_dictionary`、`performance_pay_standards`、`town_subsidy_standards` | 可通（fifteen 库） |
| 岗位设置遗留绩效统计表 | `/data/personal_statistics` | `/api/data/personal_statistics` | 同表 | 可通（Y/3） |
| 最新工资包数据 | `/data/salary_info` | `/api/data/salary_info` | 同表 | 可通（Y/10） |

#### A6 学校 / 党组织 / 报表（9）

| 菜单节点 | 路由 / 组件 | 后端接口 | 数据表 | 映射 | 状态 |
|---|---|---|---|---|---|
| 学校信息表 | `/data/school_information_table` | `/api/data/school_information_table` | 同表 | Y/4 | 可通 |
| 学生管理 | `/school/student` / `SchoolPlaceholder.vue` | 无 | — | — | 占位页 |
| 考勤管理 | `/school/attendance` / `SchoolPlaceholder.vue` | 无 | — | — | 占位页 |
| 党员信息表 | `/data/zao_yang_..._biao`（67 字符） | `/api/data/zao_yang_..._biao` | 库中 63 字符截断名 | Y/22 | 元数据/字典风险 |
| 党员信息汇总表 | `/data/party_member_info_summary` | `/api/data/party_member_info_summary` | 同表（中文列） | Y/8 | 可通 |
| 党员汇总备份（2026-08） | `/data/party_member_info_summary_backup_2026_08` | 同上 | 同表（中文列） | N | 可通；无映射 |
| 党员汇总备份（2026） | `/data/party_member_info_summary_backup_2026` | 同上 | 同表（`field_140` 等英文列） | N | 中文标签缺失 |
| 退休测算 | `/report/retirement/estimate` | `/api/retirement/calculate` | `teacher_basic_info`、`teacher_personal_identity`、`teacher_unit`、`dict_*` | — | 可通 |

### 附录 B：配置源与写入者对照

| 配置 | 主要读取方 | 主要写入方 | 备注 |
|---|---|---|---|
| `navigation.json` | `main.py`、`Sidebar.vue`、`ModuleManagement.vue`、`import_service` | `import_service._update_navigation_config`、`PUT /api/navigation-admin/tree` | 无 schema 校验、无版本 |
| `merged_schema_mappings.json` | `data_routes`、`aggregate_query`、`validation_service`、`table_structure`、`party_statistics`、`auto_table` | `import_service`、`universal_import_service_v3`、`field_config_manager`、`table_structure` | 多写者 |
| `table_name_mappings.json` | `table_name_manager`、`admin`、`cleanup`、`import` | `import_service`、`table_name_manager` | 规则上的唯一来源 |
| `field_mappings.json` | `field_config_manager`、`field_config_routes` | `field_config_manager` | 与 `field_configs/` 双份 |
| `field_name_mappings.json` | `field_name_manager` | 导入时增量 | 与 `global_mappings` 重叠 |
| `field_configs/*.json` | `field_config_routes` | `field_config_routes` | 兼容层；含测试文件 |
| `table_translations.json` | `auto_table_framework` | 无 | 仅 1 表 |

### 附录 C：死代码与未注册清单（读代码确认）

- 未注册路由文件（4）：`routes/import.py`、`routes/menu_routes.py`、`routes/report_designer_routes_v2.py`、`routes/excel_to_pdf.py`。
- 未引用的 service（37）：`a3_region_detector`、`auto_fill_extension_service`、`auto_template_analyzer`、`cleanup_service`、`data_aggregator`、`dom_placeholder_extractor`、`excel_engine`、`excel_exporter`、`excel_to_html`、`excel_to_image`、`field_extractor_v2`、`field_mapping_service`、`field_matcher`、`final_word_exporter`、`menu_backup_service`、`navigation_service`、`pdf_exporter`、`pdf_filler`、`pdf_handler`、`performance_excel_exporter`、`placeholder_extractor`、`placeholder_template_engine`、`report_service`、`simple_exporter`、`simple_placeholder_extractor`、`smart_template_engine`、`smart_template_processor`、`template_analyzer`、`template_exporter`、`template_helper`、`template_processor`、`universal_exporter`、`universal_import_service_v2`、`universal_placeholder_extractor`、`universal_word_exporter`、`word_exporter`、`word_template_engine`。
- 未引用的 core（8）：`config_manager`、`data_export_engine`、`data_fill_engine`、`event_bus`、`system_index_manager`、`template_import_engine`、`template_preview_engine`、`unified_template_manager`。
- 未被任何文件引用的视图（17）：`RetirementReportFill.vue`、`death/DeathTodoList.vue`、`import/ConfirmationImport.vue`、`import/DataPreviewGrid.vue`、`import/FileSelectionAndOwnershipPanel.vue`、`octogenarian/DeathRecords.vue`、`octogenarian/SubsidyManagement.vue`、`performance/PerformancePayApprovalDynamic.vue`、`report/Department.vue`、`report/TemplateManagement.vue`、`system/FilterConditionManager.vue`、`system/UniversalTemplate.vue`、`template/TemplatePreview.vue`、`template/components/DataFillWizard.vue`、`DataFilling.vue`、`SchoolMultiSelect.vue`、`UnitCascader.vue`。
- 未被引用的组件（7）：`BackupManager.vue`、`DocumentPreview.vue`、`Layout/SidebarItem.vue`、`MonthlyPerformanceReport.vue`、`PerformancePayApprovalDesigner.vue`、`RetirementForm.vue`、`YearlyPerformanceSummary.vue`。
- 重复命名：`FieldConfigPanel`（3 份）、`RetirementReportForm`（views + components）、`Teacher`（personnel + report）。

### 附录 D：端口 / 库名 / 路径清单

| 项 | 位置 | 值 |
|---|---|---|
| 后端端口 | `main.py:377` | 8000 |
| 后端端口（文档/脚本） | `启动全部服务器.bat:11/35/45`、`启动后端.bat:10` | 8001 |
| 后端端口（重启脚本） | `重启后端.bat` | 8000 |
| 前端端口 | `vite.config.ts:24` | 5173 |
| 前端端口（脚本） | `启动全部服务器.bat:10/44` | 5174 |
| Vite 代理 | `vite.config.ts:28-42` | 127.0.0.1:8000 |
| 主库 | 55 个文件 | `taiping_education` |
| 副库 | `performance_pay_standards_routes.py:12`、`snapshot_routes.py:16`、`core/dynamic_db.py:13` | `taiping_education_fifteen` |
| 备份库 | `数据库备份/*.sql`（38 份） | `taiping_education` |
| Windows 模板路径 | `universal_template_routes.py:1284-1285`、`performance_excel_exporter.py:16` | `D:\erp_thirteen\数据库信息\模板\...` |
| pg_dump/psql | `backup_routes.py:66/399`、`db_backup_service.py:255` | `C:\Program Files\PostgreSQL\...` |
| LibreOffice | `universal_template_routes.py:263-264`、`excel_to_pdf.py:84-87` | `C:\Program Files\LibreOffice\...` |
| 默认导出目录 | `main.py:253` | `D:\exports` |

### 附录 E：需业务确认的问题

1. `taiping_education_fifteen` 是否是生产库？若是，为什么只有绩效标准和历史快照使用它？备份策略是什么？
2. 「高龄到龄提醒」「补贴发放管理」是否仍在使用？对应页面 `OctogenarianReminder`/`SubsidyManagement` 哪个是现行版本？
3. `ReportView.vue`（旧报表设计器）是否已被 `UniversalReportView.vue` 取代？若已取代，哪些待办仍会跳旧路由？
4. 模板表 7 张、待办表 3 套，哪套是现行主数据？备份表 `party_member_info_summary_backup_*` 是否允许从菜单下线？
5. `test_import_2026`、`test_table_xyz`、`test_wage*` 是否可清理？`field_configs/test_table_xyz.json` 是否可删？
6. 三个硬编码模板 ID（`tpl_15cc984d`/`tpl_6218b894`/`tpl_54316417`）在目标环境是否稳定存在？是否需要改为按名称查询？
7. `admin/admin666` 是否已在生产修改？是否存在其他共享账号？
8. 当前生产是否单 worker 运行？`supervisor` 是否会拉起多个进程？

---

## 七、本次梳理的边界与未验证项

- 未启动 FastAPI、未连接 PostgreSQL、未执行前端构建；因此「可通/断链」均基于静态代码与配置匹配，未做运行时 200/404 验证。
- 未逐张核对 126 张表的全部列与 `merged_schema` 的 57 张表；仅对教师、党员、离退休费、高龄、模板、待办、绩效等关键表做了列级核对。
- 未分析根目录备份 SQL 中的业务数据内容（只取表结构）；未分析 `backups/`、`build/`、`deploy_package/`、`启动服务器.exe`。
- 前端构建产物 `frontend/dist` 未检查；若生产实际运行的是构建产物，路由/接口结论仍需以源码为准复核。
