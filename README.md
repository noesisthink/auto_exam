# auto_exam
# 自动化考试接口服务说明文档
## 项目概述
本项目是基于 Flask 开发的自动化考试接口服务，提供用户状态管理、验证码存储、考试任务启动/终止等核心功能，结合 Playwright 实现自动化考试流程，并通过进程管理机制确保主进程退出时自动清理所有子进程（如 Playwright 启动的浏览器进程），避免进程残留。

## 技术栈
- 后端框架：Flask 2.x
- 跨域支持：flask-cors
- 进程管理：psutil、threading、asyncio
- 自动化测试：Playwright
- 其他：Python 3.8+

## 环境准备
### 1. 安装依赖
```bash
# 核心依赖
pip install flask flask-cors psutil

# Playwright 依赖（按需安装）
pip install playwright
playwright install chromium  # 安装浏览器内核
```

### 2. 目录结构
```
├── api.py                # 核心接口服务（当前代码文件）
├── sql/user_manage.py    # 用户数据管理模块（需自行实现）
├── user_exam.py          # 考试自动化逻辑（full_run_token 核心函数）
├── README.md             # 本说明文档
└── dist/                 # 静态文件目录（可选，用于文件下载）
```

## 核心功能
### 1. 接口列表
| 接口路径                | 请求方法 | 功能描述                     | 参数说明                     |
|-------------------------|----------|------------------------------|------------------------------|
| `/api/status/<id>`      | GET      | 查询用户状态                 | `id`：用户唯一标识           |
| `/api/will_qr/<id>`     | GET      | 查询用户待生成二维码信息     | `id`：用户唯一标识           |
| `/api/save_qr/<id>`     | GET      | 查询用户已保存二维码信息     | `id`：用户唯一标识           |
| `/api/save_data`        | POST     | 保存用户数据                 | FormData 格式，必传 `id`     |
| `/api/<id>/<code>`      | GET      | 保存用户验证码               | `id`：用户ID；`code`：验证码 |
| `/api/show_code/<id>`   | GET      | 查询用户验证码               | `id`：用户唯一标识           |
| `/api/delete_user/<id>` | DELETE   | 删除用户                     | `id`：用户唯一标识           |
| `/api/start_exam/<id>`  | GET      | 启动用户考试任务             | `id`：用户唯一标识           |
| `/api/show_all_user`    | GET      | 查询所有用户信息             | 无                           |
| `/files/<path:filename>`| GET      | 下载指定文件                 | `filename`：文件路径/名称    |

### 2. 关键特性
- **自动重置中断任务**：服务启动时自动检测未完成考试任务的用户，将状态重置为“已中断，请重新启动”；
- **进程自动清理**：主进程退出（正常/强制）时，递归杀死所有子进程（包括 Playwright 浏览器进程），避免残留；
- **异步任务处理**：考试任务通过守护线程异步执行，不阻塞接口响应；
- **跨域支持**：默认开启全量跨域，适配前端调用。

## 快速启动
### 1. 启动服务
```bash
python api.py
```
服务默认启动在 `http://0.0.0.0:5080`，可修改 `app.run` 中的 `host`/`port` 调整。

### 2. 接口调用示例（curl）
#### 启动用户考试任务
```bash
curl http://localhost:5080/api/start_exam/18655880608
```

#### 保存用户数据
```bash
curl -X POST \
  http://localhost:5080/api/save_data \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "id=18655880608&name=张三&age=20&status=正常"
```

#### 保存用户验证码
```bash
curl http://localhost:5080/api/18655880608/888888
```

#### 删除用户
```bash
curl -X DELETE http://localhost:5080/api/delete_user/18655880608
```

## 核心逻辑说明
### 1. 进程管理机制
服务内置进程清理逻辑，确保主进程退出时自动清理所有子进程：
- `kill_all_children` 函数：递归获取主进程的所有子进程，先尝试优雅终止（`terminate`），未退出的强制杀死（`kill`）；
- 退出钩子：通过 `atexit.register` 注册清理函数，处理正常退出场景；
- 信号捕获：监听 `SIGINT`（Ctrl+C）、`SIGTERM`（kill 命令），处理强制退出场景。

### 2. 考试任务执行流程
1. 调用 `/api/start_exam/<id>` 接口，创建守护线程执行 `run_exam` 函数；
2. `run_exam` 调用 `asyncio.run(full_run_token(id))` 启动异步考试任务；
3. `full_run_token` 函数（位于 `user_exam.py`）实现具体的自动化考试逻辑（如 Playwright 操作浏览器）；
4. 主进程退出时，自动清理该任务启动的所有子进程。

## 注意事项
1. **Playwright 进程清理**：确保 `user_exam.py` 中启动的浏览器进程属于当前主进程的子进程树，否则可能无法被自动清理；
2. **权限要求**：Windows 系统需管理员权限终止进程，Linux/macOS 需确保当前用户有进程管理权限；
3. **数据存储**：`user_manage.py` 需自行实现用户数据的增删改查逻辑（如对接数据库/本地文件）；
4. **线程安全**：多用户并发启动考试任务时，需确保 `user_exam.py` 中的逻辑线程安全。

## 常见问题
### 1. 主进程退出后 Playwright 进程残留
- 原因：Playwright 启动的浏览器进程为独立系统进程，未被 Python 线程管理；
- 解决：已内置 `kill_all_children` 函数自动清理，无需手动处理。

### 2. 接口调用跨域报错
- 原因：跨域配置未生效；
- 解决：确认 `CORS(app)` 已正确初始化，如需限制跨域源，可修改为 `CORS(app, resources={r"/api/*": {"origins": "指定域名"}})`。

### 3. 考试任务启动后无响应
- 检查 `full_run_token` 函数是否有未捕获的异常；
- 确认 Playwright 浏览器已正确安装（`playwright install chromium`）；
- 查看控制台输出，确认是否有进程启动失败日志。

## 维护与扩展
1. **新增接口**：在 `api.py` 中新增 `@app.route` 装饰器的函数即可，注意保持接口风格统一；
2. **扩展进程管理**：可在 `kill_all_children` 函数中新增自定义进程清理逻辑；
3. **日志记录**：建议新增日志模块（如 `logging`），记录接口调用、进程清理等关键操作，便于问题排查。
