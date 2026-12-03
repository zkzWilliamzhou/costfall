# costfall

> **Install note (2026-12-03):** this project is not yet published to npm/PyPI. Source version is 0.1.0. Install directly from GitHub until the first registry release.

**Cost analysis and optimization tool. Track, analyze, and optimize infrastructure costs.**

## 描述

costfall 通过多维度成本分析，帮助团队理解和优化基础设施支出。

## 功能特性

- **成本追踪**：实时追踪云资源成本
- **异常检测**：识别异常支出模式
- **优化建议**：提供具体的降本建议
- **预算预测**：基于历史数据预测未来成本

## 安装

```bash
pip install "git+https://github.com/zkzWilliamzhou/costfall.git"
```

## 使用

```bash
# 分析AWS成本
costfall analyze aws --profile production

# 生成优化报告
costfall report --format html --output report.html

# 设置预算告警
costfall budget set --limit 1000 --alert 80
```

## 许可证

MIT