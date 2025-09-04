# Python Playwright POM (Page Object Model) 测试项目

这是一个基于 Python 和 Playwright 的自动化测试项目，使用页面对象模型（POM）设计模式来测试 [SauceDemo](https://www.saucedemo.com/) 网站的登录功能。

## 📋 项目概述

此项目展示了如何使用 Playwright 和页面对象模型（POM）进行现代化的 Web 自动化测试：

- **页面对象模型（POM）**: 将页面元素和操作封装到独立的页面类中
- **清晰的测试结构**: 测试逻辑与页面逻辑分离
- **可维护性**: 页面变化时只需修改页面对象，不需要修改测试用例
- **可复用性**: 页面对象方法可以在多个测试中复用

## 🏗️ 项目结构

```
Python-Playwright-POM/
├── pages/                  # 页面对象模型
│   ├── __init__.py
│   └── login_page.py       # 登录页面对象
├── tests/                  # 测试用例
│   ├── __init__.py
│   ├── conftest.py         # pytest 配置和 fixtures
│   └── test_login.py       # 登录功能测试
├── venv/                   # 虚拟环境 (git ignored)
├── .gitignore             # Git 忽略文件
├── requirements.txt        # 项目依赖
└── README.md              # 项目说明文档
```

## 🚀 快速开始

### 环境要求

- Python 3.8+
- pip (Python 包管理器)

### 1. 克隆项目

```bash
git clone <repository-url>
cd Python-Playwright-POM
```

### 2. 创建并激活虚拟环境

```bash
# 创建虚拟环境
python3 -m venv venv

# 激活虚拟环境
# macOS/Linux:
source venv/bin/activate
# Windows:
# venv\\Scripts\\activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

### 4. 安装 Playwright 浏览器

```bash
playwright install
```

### 5. 运行测试

```bash
# 运行所有测试
pytest

# 运行测试并显示详细输出
pytest -v

# 生成 HTML 测试报告
pytest --html=report.html

# 运行特定测试文件
pytest tests/test_login.py

# 运行特定测试方法
pytest tests/test_login.py::test_valid_login
```

## 📦 项目依赖

- **playwright**: Web 自动化测试框架
- **pytest**: Python 测试框架
- **pytest-playwright**: Playwright 的 pytest 插件
- **pytest-html**: 生成 HTML 测试报告

## 📝 测试用例

### 登录功能测试 (`tests/test_login.py`)

1. **有效登录测试** (`test_valid_login`)
   - 使用有效凭据 (`standard_user` / `secret_sauce`) 登录
   - 验证是否成功跳转到库存页面

2. **无效登录测试** (`test_invalid_login`)
   - 使用无效凭据 (`wrong_user` / `wrong_pass`) 登录
   - 验证是否显示错误消息

## 🎯 页面对象模型

### LoginPage 类 (`pages/login_page.py`)

**定位器 (Locators):**
- `username_input`: 用户名输入框
- `password_input`: 密码输入框  
- `login_button`: 登录按钮
- `error_message`: 错误消息元素

**操作方法 (Actions):**
- `load()`: 导航到登录页面
- `enter_username(username)`: 输入用户名
- `enter_password(password)`: 输入密码
- `click_login()`: 点击登录按钮
- `login(username, password)`: 复合操作，完整登录流程

**验证方法 (Validations):**
- `is_error_visible()`: 检查错误消息是否可见
- `get_error_message()`: 获取错误消息文本
- `is_logged_in()`: 检查是否登录成功

## ⚙️ 配置文件

### conftest.py

定义了 pytest fixtures:
- `browser`: 会话级别的浏览器实例
- `page`: 函数级别的页面实例

## 📊 测试报告

运行 `pytest --html=report.html` 后会生成详细的 HTML 测试报告，包含：

- 测试执行摘要
- 详细的测试结果
- 失败测试的截图和日志（如果有）
- 系统环境信息

## 🔧 开发指南

### 添加新的页面对象

1. 在 `pages/` 目录下创建新的页面类
2. 继承或参考 `LoginPage` 的结构
3. 定义页面元素定位器
4. 实现页面操作方法
5. 添加相应的验证方法

### 编写新的测试用例

1. 在 `tests/` 目录下创建测试文件
2. 导入需要的页面对象
3. 使用 `page` fixture 作为参数
4. 编写清晰的测试逻辑
5. 使用 assert 进行验证

### 最佳实践

- **保持页面对象的独立性**: 每个页面对象只关注自己的页面
- **使用有意义的方法名**: 方法名应该清楚地表达其功能
- **分离操作和验证**: 操作方法执行动作，验证方法检查状态
- **使用数据驱动测试**: 对于多组测试数据，考虑使用 pytest 参数化

## 🐛 故障排除

### 常见问题

1. **浏览器启动失败**
   ```bash
   playwright install
   ```

2. **依赖安装问题**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. **测试执行超时**
   - 检查网络连接
   - 确保目标网站可访问

## 🤝 贡献指南

1. Fork 此项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

此项目仅用于学习和演示目的。

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 项目 Issues
- Email: [your-email@example.com]

---

**Happy Testing! 🚀**
