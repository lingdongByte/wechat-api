# PyWeChat API 使用说明

## 导入 ApiPost

### 方法1：使用 Postman 格式文件 (apipost_collection.json)

1. 打开 ApiPost
2. 点击「导入」->「从文件导入」
3. 选择 `apipost_collection.json` 文件
4. 点击「导入」

### 方法2：使用 ApiPost 原生格式文件 (apipost.json)

1. 打开 ApiPost
2. 点击「导入」->「ApiPost数据」
3. 选择 `apipost.json` 文件
4. 点击「导入」

## 环境变量

导入后，需要设置环境变量：
- 变量名：`base_url`
- 初始值：`http://localhost:8000`

## 接口分类说明

### 1. 基础接口
- `GET /api/status` - 获取服务状态
- `GET /api/clients` - 获取客户端列表

### 2. 消息接口
- `POST /api/message/send/text` - 发送文本消息
- `POST /api/message/send/image` - 发送图片消息
- `POST /api/message/send/file` - 发送文件消息
- `POST /api/message/send/video` - 发送视频消息
- `POST /api/message/send/room_at` - 发送群@消息
- `POST /api/message/send/card` - 发送名片消息
- `POST /api/message/send/link` - 发送链接卡片
- `POST /api/message/send/emotion` - 发送表情消息
- `POST /api/message/forward` - 转发消息
- `POST /api/message/send/text_cdn` - CDN模式发送文本

### 3. 联系人接口
- `GET /api/contact/list` - 获取好友列表
- `GET /api/contact/info` - 获取好友信息
- `POST /api/contact/search` - 搜索好友
- `POST /api/contact/add` - 添加好友
- `POST /api/contact/delete` - 删除好友
- `POST /api/contact/remark` - 修改好友备注
- `POST /api/contact/accept` - 同意好友请求
- `POST /api/contact/pin_chat` - 置顶聊天
- `POST /api/contact/set_disturb` - 设置消息免打扰

### 4. 群组接口
- `GET /api/group/list` - 获取群列表
- `GET /api/group/info` - 获取群信息
- `GET /api/group/members` - 获取群成员列表
- `POST /api/group/create` - 创建群聊
- `POST /api/group/add_members` - 添加群成员
- `POST /api/group/remove_members` - 移出群成员
- `POST /api/group/update_name` - 修改群名称
- `POST /api/group/update_notice` - 修改群公告
- `POST /api/group/quit` - 退出群聊

### 5. 朋友圈接口
- `GET /api/moments/list` - 获取朋友圈
- `GET /api/moments/friend` - 获取好友朋友圈
- `POST /api/moments/like` - 点赞朋友圈
- `POST /api/moments/comment` - 评论朋友圈
- `POST /api/moments/post` - 发布朋友圈
- `POST /api/moments/upload_image` - 上传图片

## WebSocket 测试

打开 `websocket_demo.html` 或 `websocket_simple.html` 在浏览器中进行测试：

### WebSocket 连接地址
- 默认：`ws://localhost:8080`
- 如果端口被占用，服务会自动使用 8081、8082 等端口

### WebSocket 消息格式示例

#### 订阅事件
```json
{
  "type": "subscribe",
  "events": []  // 空数组表示订阅所有事件
}
```

#### 发送文本消息
```json
{
  "type": "send_message",
  "message_type": "text",
  "data": {
    "client_id": 0,
    "to_wxid": "filehelper",
    "content": "Hello World"
  }
}
```

#### 获取客户端列表
```json
{
  "type": "get_clients"
}
```

## 常见参数说明

### client_id
- 客户端ID，通常为 0
- 使用 `GET /api/clients` 查看可用客户端

### wxid 格式
- 个人微信ID：`wxid_xxxxx`
- 群聊ID：`xxxxxx@chatroom`
- 文件传输助手：`filehelper`

### 文件路径
- 必须使用绝对路径
- Windows: `C:/path/to/file` 或 `C:\\path\\to\\file`

## 响应格式

所有接口统一响应格式：

```json
{
  "success": true,    // 是否成功
  "data": { ... }     // 返回的数据
}
```

错误响应：
```json
{
  "success": false,
  "error": "错误信息"
}
```

## WebSocket 事件类型

常见事件类型：
- `11046` - 文本消息
- `11047` - 图片消息
- `11048` - 语音消息
- `11051` - 视频消息
- `11055` - 文件消息
- `11025` - 用户登录
- `11026` - 用户登出

## 注意事项

1. 确保 PyWeChat 服务已启动
2. 微信需要已登录并成功连接
3. 文件路径必须使用绝对路径
4. 群操作时需要正确的群ID格式
5. CDN模式发送文件需要先获取文件信息

## 故障排除

1. **连接失败**
   - 检查服务是否启动：访问 http://localhost:8000/api/status
   - 检查端口是否被占用

2. **发送消息失败**
   - 确保 client_id 正确
   - 确保 to_wxid 格式正确
   - 检查文件路径是否存在

3. **WebSocket 连接失败**
   - 检查控制台输出的实际端口号
   - 使用测试工具 `py test_websocket_simple.py`