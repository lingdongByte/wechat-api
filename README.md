# PyWeChat 扩展 API 服务

基于 PyWeChat 的 HTTP、WebSocket 与 MCP 扩展，提供消息、联系人、群组、朋友圈等自动化能力。

## 功能特性
- 消息收发：文本、图片、视频、文件、名片、链接、表情、群@ 等
- 联系人管理：查询、搜索、添加、删除、备注等
- 群组管理：列表、成员、创建、邀请、移除、信息更新等
- 朋友圈：查询、点赞、评论、发布、图片上传
- 实时事件推送：通过 WebSocket 订阅消息事件
- MCP 服务：通过 Model Context Protocol 提供 AI 助手直接调用的能力

## 效果演示

### HTTP 接口调试
![HTTP API](docs/http-api.png)

### AI Agent 调用 (N8N 集成)
![AI Agent](docs/n8n-aiagent-call-wechat-mcp.png)

### WebSocket 实时消息
![WebSocket Demo](docs/websocket-demo.png)

## 快速开始

### 一键启动 HTTP/WebSocket/MCP 务）
- 双击 `start.bat`
- 自动步骤：检测 Python → 创建并激活虚拟环境 → 安装依赖 → 检查工具 DLL → 启动服务
- 服务地址：
  - `http://localhost:8000`
  - `ws://localhost:8080`
 
### 手动启动
```bash
# 创建并激活虚拟环境（Windows）
python -m venv venv
venv\Scripts\activate.bat

# 安装依赖
pip install -r requirements.txt

# 启动 HTTP/WebSocket/MCP 服务
python main.py 
```

## 环境与依赖
- Python 3.8+（建议使用系统可用的最新版本）
- 微信客户端（4.x），默认路径：`C:\Program Files\Tencent\Weixin\Weixin.exe`
- PyWeChat 工具文件位于 `pywechat/pywechat-0.0.1/pywechat/tools`：
  - `wx.exe`, `go_wechat3.exe`, `HPSocket4C.dll`
  - `loader_*.dll`, `helper_*.dll`（至少需一对，版本需匹配）
- 核心依赖（`requirements.txt`）：
  - `flask`, `flask-cors`, `websockets`, `pyee`, `requests`, `psutil`, `loguru`, `xmltodict`
  - `mcp`, `fastmcp`, `uvicorn`, `starlette` (用于 MCP 服务)

## API 概览

### HTTP API
- 基础信息
  - `GET /api/status` 获取服务状态
  - `GET /api/clients` 获取微信客户端列表
- 消息接口
  - `POST /api/message/send/text` 文本
  - `POST /api/message/send/image` 图片
  - `POST /api/message/send/video` 视频
  - `POST /api/message/send/file` 文件
  - `POST /api/message/send/card` 名片
  - `POST /api/message/send/link` 链接卡片
  - `POST /api/message/send/room_at` 群@消息
  - `POST /api/message/send/emotion` 表情
  - `POST /api/message/forward` 转发
  - `POST /api/message/send/text_cdn` 文本（CDN）
- 联系人接口
  - `GET /api/contact/list` 好友列表
  - `GET /api/contact/info` 好友信息
  - `POST /api/contact/search` 搜索好友
  - `POST /api/contact/add` 添加好友
  - `POST /api/contact/delete` 删除好友
  - `POST /api/contact/remark` 修改备注
  - 其他协议接口：`/api/contact/info/simple`、`/api/contact/info/detail`、`/api/contact/batch` 等
- 群组接口
  - `GET /api/group/list` 群列表（支持同步返回与超时）
  - `GET /api/group/members` 成员列表
  - `POST /api/group/create` 创建群聊
  - `POST /api/group/add_members` 添加成员
  - `POST /api/group/remove_members` 移除成员
  - 信息更新：`/api/group/update_*`
- 朋友圈接口
  - `GET /api/moments/list` 获取朋友圈
  - `POST /api/moments/like` 点赞
  - `POST /api/moments/comment` 评论
  - `POST /api/moments/post` 发布
  - `POST /api/moments/upload_image` 上传图片
- Webhook 接口（企业微信风格）
  - `POST /cgi-bin/webhook/send?key=<wxid>`（`key` 可为个人 `wxid` 或 `@chatroom` 群标识）
  - 发送文本：
    ```json
    {
      "msgtype": "text",
      "text": {
        "content": "hello",
        "mentioned_list": ["wxid_abc"]  // 可选，群@时使用
      }
    }
    ```

### MCP API
MCP 服务通过工具调用（Tools）暴露功能，主要工具包括：
- 基础服务
  - `service_status`: 获取服务状态
  - `service_clients`: 获取客户端列表
- 消息发送
  - `message_send_text`: 发送文本
  - `message_send_image`: 发送图片
  - `message_send_file`: 发送文件
  - `message_send_video`: 发送视频
  - `message_send_room_at`: 发送群@消息
  - `message_send_link`: 发送链接卡片
  - `message_send_card`: 发送名片
  - `message_send_emotion`: 发送表情
  - `message_forward`: 转发消息
- 联系人管理
  - `contact_list`: 获取联系人列表
  - `contact_info`: 获取联系人详情

### WebSocket
- 连接地址：`ws://localhost:8080`
- 客户端发送
  - 订阅事件
    ```json
    {"type": "subscribe", "events": []}
    ```
  - 发送消息
    ```json
    {
      "type": "send_message",
      "message_type": "text",
      "request_id": "unique_id",
      "data": {"client_id": 0, "to_wxid": "filehelper", "content": "消息内容"}
    }
    ```
  - 获取客户端列表
    ```json
    {"type": "get_clients", "request_id": "unique_id"}
    ```
  - 心跳
    ```json
    {"type": "ping", "timestamp": 1234567890}
    ```
- 事件类型（示例）
  - `11046` 文本
  - `11047` 图片
  - `11055` 文件
  - `11059` 撤回
  - `11095` 二维码收款通知

## 项目结构
```
wechat-api/
├── pywechat/
│   ├── pywechat-0.0.1/
│   │   └── pywechat/
│   │       ├── core.py
│   │       ├── events.py
│   │       ├── utils.py
│   │       └── tools/         # wx.exe, go_wechat3.exe, DLL 等
├── extension/
│   ├── config.py
│   ├── db/                    # 数据库操作
│   ├── http/
│   │   ├── server.py
│   │   └── handlers/
│   │       ├── message.py
│   │       ├── contact.py
│   │       ├── group.py
│   │       ├── moments.py
│   │       └── webhook.py
│   ├── mcp/                   # MCP 服务
│   │   └── server.py
│   └── websocket/
│       ├── server.py
│       ├── manager.py
│       └── bridge_simple.py
├── docs/                      # 文档目录
├── main.py
├── start.bat
├── start_mcp.bat
├── setup_pywechat.py
├── requirements.txt
└── README.md
```

## 使用示例
```python
import requests

# 发送文本消息
requests.post('http://localhost:8000/api/message/send/text', json={
  'client_id': 0, 'to_wxid': 'filehelper', 'content': 'Hello World'
})

# 获取好友列表
contacts = requests.get('http://localhost:8000/api/contact/list?client_id=0').json()['data']

# 创建群聊
requests.post('http://localhost:8000/api/group/create', json={
  'client_id': 0, 'member_list': ['wxid_1', 'wxid_2']
})
```

## 常见问题
- 缺少依赖（如 `flask_cors`、`xmltodict`）
  - 运行 `start.bat` 或在虚拟环境中执行 `pip install -r requirements.txt`
  - 首次导入失败时，`main.py` 会尝试自动安装依赖
- 工具 DLL 缺失（如 `loader_*.dll`、`helper_*.dll`）
  - 将对应版本 DLL 放置到 `pywechat/pywechat-0.0.1/pywechat/tools`
  - `start.bat` 会在启动前进行检查并提示
- 微信客户端路径
  - Windows 默认：`C:\Program Files\Tencent\Weixin\Weixin.exe`
  - 如路径不同，请确保系统已安装微信客户端
- 大量日志输出
  - 已对群用户列表与用户信息事件做日志抑制（仅 INFO 级别）

## 日志
- 输出到 `logs/wechat-api.log` 与控制台

## 交流与反馈
欢迎加入 QQ 交流群，获取最新更新与技术支持：

![QQ Group](docs/qq-group.png)

## 许可证
- 基于 PyWeChat 扩展，请遵守相关许可协议
