# PyWeChat API 接口文档

## 基础说明

- **HTTP API 基础地址**: `http://localhost:8000`
- **WebSocket 连接地址**: `ws://localhost:8000`
- **所有请求和响应均为 JSON 格式**
- **无认证机制，直接调用**

## 响应格式

### 成功响应
```json
{
  "success": true,
  "data": { /* 返回数据 */ }
}
```

### 错误响应
```json
{
  "success": false,
  "error": "错误信息"
}
```

## HTTP API 详细说明

### 1. 服务状态

#### 获取服务状态
```
GET /api/status
```

响应示例：
```json
{
  "status": "running",
  "clients": 1,
  "version": "1.0.0"
}
```

#### 获取客户端列表
```
GET /api/clients
```

响应示例：
```json
{
  "success": true,
  "data": [
    {
      "id": 0,
      "pid": 12345,
      "wxid": "your_wxid",
      "account": "your_account",
      "nickname": "你的昵称",
      "create_time": "2024-01-01 12:00:00"
    }
  ]
}
```

### 2. 消息接口

#### 发送文本消息
```
POST /api/message/send/text
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "目标微信ID",
  "content": "消息内容"
}
```

#### 发送图片消息
```
POST /api/message/send/image
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "目标微信ID",
  "file_path": "C:/path/to/image.jpg"
}
```

#### 发送文件消息
```
POST /api/message/send/file
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "目标微信ID",
  "file_path": "C:/path/to/file.pdf"
}
```

#### 发送视频消息
```
POST /api/message/send/video
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "目标微信ID",
  "file_path": "C:/path/to/video.mp4"
}
```

#### 发送群@消息
```
POST /api/message/send/room_at
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "群ID@chatroom",
  "content": "@所有人 大家好",
  "at_list": ["notify@all"]
}
```

#### 发送名片消息
```
POST /api/message/send/card
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "目标微信ID",
  "card_wxid": "名片微信ID"
}
```

#### 发送链接卡片
```
POST /api/message/send/link
```

请求体：
```json
{
  "client_id": 0,
  "to_wxid": "目标微信ID",
  "title": "链接标题",
  "desc": "链接描述",
  "url": "https://example.com",
  "image_url": "https://example.com/image.jpg"
}
```

### 3. 联系人接口

#### 获取好友列表
```
GET /api/contact/list?client_id=0
```

#### 获取好友信息
```
GET /api/contact/info?client_id=0&wxid=微信ID
```

#### 搜索好友
```
POST /api/contact/search
```

请求体：
```json
{
  "client_id": 0,
  "search": "搜索关键词"
}
```

#### 添加好友
```
POST /api/contact/add
```

请求体：
```json
{
  "client_id": 0,
  "v1": "v1信息",
  "v2": "v2信息",
  "remark": "备注名"
}
```

#### 删除好友
```
POST /api/contact/delete
```

请求体：
```json
{
  "client_id": 0,
  "wxid": "要删除的微信ID"
}
```

#### 修改好友备注
```
POST /api/contact/remark
```

请求体：
```json
{
  "client_id": 0,
  "wxid": "微信ID",
  "remark": "新备注"
}
```

### 4. 群组接口

#### 获取群列表
```
GET /api/group/list?client_id=0&detail=1
```

#### 获取群信息
```
GET /api/group/info?client_id=0&room_wxid=群ID
```

#### 获取群成员列表
```
GET /api/group/members?client_id=0&room_wxid=群ID
```

#### 创建群聊
```
POST /api/group/create
```

请求体：
```json
{
  "client_id": 0,
  "member_list": ["微信ID1", "微信ID2"]
}
```

#### 添加群成员
```
POST /api/group/add_members
```

请求体：
```json
{
  "client_id": 0,
  "room_wxid": "群ID@chatroom",
  "member_list": ["要添加的微信ID1", "要添加的微信ID2"]
}
```

#### 移出群成员
```
POST /api/group/remove_members
```

请求体：
```json
{
  "client_id": 0,
  "room_wxid": "群ID@chatroom",
  "member_list": ["要移出的微信ID"]
}
```

#### 修改群名称
```
POST /api/group/update_name
```

请求体：
```json
{
  "client_id": 0,
  "room_wxid": "群ID@chatroom",
  "name": "新群名"
}
```

### 5. 朋友圈接口

#### 获取朋友圈
```
GET /api/moments/list?client_id=0&max_id=0
```

#### 点赞朋友圈
```
POST /api/moments/like
```

请求体：
```json
{
  "client_id": 0,
  "object_id": "朋友圈对象ID"
}
```

#### 评论朋友圈
```
POST /api/moments/comment
```

请求体：
```json
{
  "client_id": 0,
  "object_id": "朋友圈对象ID",
  "content": "评论内容"
}
```

## WebSocket API 详细说明

### 连接

```javascript
const ws = new WebSocket('ws://localhost:8080');
```

### 消息类型

#### 1. 订阅事件

发送：
```json
{
  "type": "subscribe",
  "events": [11046, 11047]  // 事件类型列表，空数组表示订阅所有
}
```

响应：
```json
{
  "type": "subscribe_response",
  "success": true,
  "events": [11046, 11047]
}
```

#### 2. 发送消息

发送：
```json
{
  "type": "send_message",
  "message_type": "text",  // 消息类型
  "request_id": "唯一ID",
  "data": {
    "client_id": 0,
    "to_wxid": "目标ID",
    "content": "消息内容"
  }
}
```

响应：
```json
{
  "type": "send_message_response",
  "request_id": "唯一ID",
  "success": true,
  "data": { /* 发送结果 */ }
}
```

#### 3. 获取客户端列表

发送：
```json
{
  "type": "get_clients",
  "request_id": "唯一ID"
}
```

响应：
```json
{
  "type": "clients_response",
  "success": true,
  "data": [ /* 客户端列表 */ ]
}
```

#### 4. 心跳

发送：
```json
{
  "type": "ping",
  "timestamp": 1234567890
}
```

响应：
```json
{
  "type": "pong",
  "timestamp": 1234567890
}
```

### 事件推送

当有微信事件发生时，服务器会主动推送：

```json
{
  "type": "event",
  "event_type": 11046,
  "data": {
    "from_wxid": "发送者ID",
    "to_wxid": "接收者ID",
    "room_wxid": "群ID（如果是群消息）",
    "msg": "消息内容",
    "timestamp": 1234567890
  }
}
```

### 事件类型说明

| 事件类型 | 说明 |
|---------|------|
| 11046 | 文本消息 |
| 11047 | 图片消息 |
| 11048 | 语音消息 |
| 11049 | 好友请求消息 |
| 11050 | 名片消息 |
| 11051 | 视频消息 |
| 11052 | 表情消息 |
| 11053 | 位置消息 |
| 11054 | 链接卡片消息 |
| 11055 | 文件消息 |
| 11056 | 小程序消息 |
| 11057 | 转账消息 |
| 11058 | 系统消息 |
| 11059 | 撤回消息 |
| 11095 | 二维码收款通知 |
| 11025 | 用户登录成功 |
| 11026 | 用户登出 |

## 常见问题

1. **文件路径问题**
   - 所有文件路径必须使用绝对路径
   - Windows 路径格式：`C:/path/to/file` 或 `C:\\path\\to\\file`

2. **微信ID说明**
   - 个人微信ID：类似 `wxid_xxxxx`
   - 群聊ID：类似 `xxxxxx@chatroom`
   - 文件传输助手：`filehelper`

3. **client_id 说明**
   - 使用 `GET /api/clients` 查看可用客户端
   - 通常使用 `0` 表示第一个客户端

4. **错误处理**
   - 所有接口返回统一的 JSON 格式
   - 通过 `success` 字段判断是否成功