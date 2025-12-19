# 企业数字化转型指数查询系统

## 🔍 项目介绍

一个基于Streamlit的企业数字化转型指数查询系统，支持通过股票代码查询企业历年的数字化转型指数，并以图表形式展示趋势变化。

## ✨ 功能特性

- 📊 **数据可视化**：直观展示企业历年数字化转型指数趋势
- 🔍 **智能查询**：支持股票代码和年份查询
- 📈 **统计分析**：提供企业数字化转型指数的统计信息（均值、最高值、最低值等）
- 💡 **自动检测**：自动识别Excel文件中的关键列（股票代码、年份、指数）
- 📋 **数据概览**：展示数据规模和基本信息

## 📁 项目结构

```
├── digital_transformation_app.py  # 主应用文件
├── 数字化转型指数合并数据.xlsx      # 数据文件
├── requirements.txt               # 依赖文件
├── README.md                      # 项目说明
└── .gitignore                     # Git忽略文件
```

## 🚀 快速开始

### 环境要求

- Python 3.8+
- Streamlit
- Pandas
- Plotly
- Openpyxl

### 安装依赖

```bash
pip install -r requirements.txt
```

### 运行应用

```bash
streamlit run digital_transformation_app.py
```

## 📝 使用说明

1. **准备数据**：确保`数字化转型指数合并数据.xlsx`与应用在同一目录下
2. **启动应用**：运行上述命令启动Streamlit应用
3. **选择股票代码**：从下拉列表中选择要查询的股票代码
4. **选择年份**：选择要查询的特定年份
5. **查看结果**：
   - 查看特定年份的详细数据
   - 查看历年数字化转型指数趋势图
   - 查看统计信息

## 📊 数据格式要求

Excel文件应包含以下关键信息（系统会自动检测列名）：

| 列名示例   | 说明               | 数据类型   |
|------------|--------------------|------------|
| 股票代码   | 企业股票代码       | 文本/数字  |
| 年份       | 数据年份           | 数字（4位）|
| 数字化转型指数 | 企业数字化转型指数 | 数字       |

## 🌐 部署到Streamlit Cloud

1. 创建GitHub仓库并上传所有文件
2. 访问[Streamlit Cloud](https://share.streamlit.io/)
3. 点击"New app"按钮
4. 选择你的GitHub仓库
5. 指定主应用文件：`digital_transformation_app.py`
6. 点击"Deploy"按钮

## 🛠️ 技术栈

- **前端框架**：Streamlit
- **数据处理**：Pandas
- **数据可视化**：Plotly
- **Excel处理**：Openpyxl

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交Issue和Pull Request来改进这个项目！

## 📧 联系方式

如有问题或建议，请通过GitHub Issue联系我。
