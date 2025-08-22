# 网站邮箱联系人爬虫

🕷️ 一个专业的网站联系人信息自动提取工具，专门用于爬取 CommonObjective 等网站的供应商邮箱和联系信息。

## 🌟 功能特点

- ✅ **自动登录** - 智能处理网站登录和会话管理
- ✅ **全面提取** - 邮箱、电话、公司信息、网站等完整联系信息  
- ✅ **多格式导出** - 支持CSV、JSON、TXT多种数据格式
- ✅ **断点续传** - 支持中断后从指定页面继续爬取
- ✅ **智能重试** - 自动处理网络错误和连接超时
- ✅ **实时进度** - 详细的进度显示和统计信息
- ✅ **自动备份** - 定期自动保存数据防止丢失
- ✅ **突破保护** - 智能识别和绕过邮箱保护机制

## 🚀 快速开始

### 安装依赖
```bash
pip install requests beautifulsoup4
```

### 配置账号
1. 打开 `commonobjective_scraper.py` 文件
2. 修改以下配置：
```python
USERNAME = "your_email@example.com"    # 改为你的用户名
PASSWORD = "your_password"             # 改为你的密码
```

### 测试运行
```bash
python3 quick_test.py
```

### 正式运行
```bash
python3 commonobjective_scraper.py
```

## 📊 实际效果

基于 CommonObjective 网站的实际测试结果：
- 📈 **处理供应商**: 1164家公司
- 📧 **提取邮箱**: 1111个有效邮箱
- 🎯 **成功率**: 85.3%
- 📄 **覆盖范围**: 59页 (99.1%全站覆盖)

## 🛠️ 高级用法

### 指定页面范围
```python
# 只爬取前10页
scraper.scrape_all_suppliers(1, 10)

# 从第20页开始爬取
scraper.scrape_all_suppliers(start_page=20)

# 爬取指定范围
scraper.scrape_all_suppliers(15, 25)
```

### 自定义配置
使用 `config_template.py` 创建配置文件：
```bash
cp config_template.py config.py
# 编辑 config.py 修改配置
```

## 📁 输出文件

程序会自动生成以下文件：
1. `complete_suppliers_YYYYMMDD_HHMMSS.json` - 完整数据（JSON格式）
2. `complete_suppliers_YYYYMMDD_HHMMSS.csv` - Excel兼容表格
3. `emails_only_YYYYMMDD_HHMMSS.txt` - 纯邮箱列表

## 🔧 技术特点

- **智能邮箱提取**: 突破CloudFlare等邮箱保护机制
- **多源数据融合**: 从HTML文本、属性、链接等多个来源提取信息
- **会话管理**: 智能处理登录状态和Cookie
- **错误恢复**: 网络异常自动重试机制
- **内存优化**: 大数据量处理不会内存溢出

## 📋 常见问题

### Q: 登录失败怎么办？
A: 请检查用户名和密码是否正确，确保账号可以正常登录网站。

### Q: 爬取速度很慢？
A: 程序内置了延时机制防止被封IP，这是正常现象。

### Q: 中途中断了怎么办？
A: 程序会自动保存备份，可以从中断页面继续：
```python
scraper.scrape_all_suppliers(start_page=中断页面号)
```

## ⚖️ 使用声明

本工具仅供学习和研究使用，请遵守以下原则：
1. 遵守目标网站的robots.txt和服务条款
2. 合理控制请求频率，避免对服务器造成压力
3. 尊重数据版权，仅用于合法商业用途
4. 不要用于垃圾邮件或其他恶意行为

## 🔄 更新日志

- **v1.0.0 (2025-08-22)**: 
  - 🎉 初始版本发布
  - ✅ 支持 CommonObjective 全站供应商信息爬取
  - ✅ 多格式数据导出功能
  - ✅ 断点续传和自动备份功能
  - ✅ 智能邮箱保护突破

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

---

⭐ 如果这个项目对您有帮助，请给个 Star 支持一下！
