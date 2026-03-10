# Trip.com (携程) 旅行助手

携程网 (Trip.com / Ctrip.com) 自动化工具，支持机票搜索、酒店搜索、订单管理和价格监控。

## 功能

- **机票搜索**: 搜索航班并比较价格
- **酒店搜索**: 搜索酒店并筛选条件
- **订单管理**: 查看历史订单
- **价格监控**: 追踪产品价格变化
- **扫码登录**: 支持 QR 码登录

## 安装

```bash
# 安装依赖
pip install -r requirements.txt

# 安装 Playwright 浏览器
playwright install chromium
```

## 使用方法

### 机票搜索

```bash
trip flight <出发地> <目的地> <日期>
```

示例:
```bash
trip flight 北京 上海 2026-03-15
trip flight 上海 深圳 2026-03-20 --json
```

### 酒店搜索

```bash
trip hotel <城市> <入住日期> <离店日期>
```

示例:
```bash
trip hotel 上海 2026-03-15 2026-03-17
trip hotel 北京 2026-04-01 2026-04-03 --json
```

### 查看订单

```bash
trip order
trip order --json
```

### 价格监控

```bash
trip price <链接>
```

示例:
```bash
trip price https://www.trip.com/hotels/shanghai-hotel/12345/
```

### 扫码登录

```bash
trip login
```

## 选项

- `--headless`: 无头模式运行（不显示浏览器窗口）
- `--json`: 以 JSON 格式输出结果

## 数据存储

所有数据存储在 `~/.openclaw/data/ecommerce/`:

- `auth.db` - 登录会话信息
- `ecommerce.db` - 缓存和价格历史
- `trip_profile/` - 浏览器配置文件
- `trip_cookies.json` - Cookie 文件

## 技术架构

- **框架**: 内置 ecommerce-core 框架（自包含，无需外部依赖）
- **浏览器**: Playwright + Chromium
- **数据缓存**: SQLite
- **反检测**: 自动化控制特征隐藏

## 依赖说明

本 skill 包含完整的 `ecommerce_core` 框架代码，无需额外安装外部依赖包。所有功能自包含，直接可用。

## 注意事项

1. 首次使用需要运行 `playwright install chromium` 安装浏览器
2. 部分功能需要登录后才能使用
3. 建议使用 `--headless` 模式在后台运行
4. 价格监控数据保留 30 天

## 故障排除

### 无法找到元素

如果页面结构发生变化，可能需要更新 CSS 选择器。检查 Trip.com 网站的最新 HTML 结构。

### 登录问题

- 确保已安装最新版 Chrome
- 尝试删除 `~/.openclaw/data/ecommerce/trip_profile/` 目录后重试
- 检查网络连接

### 缓存问题

清除缓存:
```bash
rm ~/.openclaw/data/ecommerce/ecommerce.db
```
