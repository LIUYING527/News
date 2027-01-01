# News · 每日 GitHub 精选

每天读两张中文项目卡片，了解新仓库解决什么问题、适合谁用，以及如何开始。值得再看的项目可以按主题收藏。

**[打开每日精选](https://liuying527.github.io/News/)** · [历史日期索引](./data/index.json) · [查看采集流程](./.github/workflows/fetch_daily.yml)

## 浏览与收藏

- **今日精选**　点「访问 GitHub」查看原仓库。若首次打开时出现 API 密钥设置，关闭即可继续浏览。
- **历史**　按日期回看往期内容。日期索引保留最近 90 个出刊日期，更早的文件仍可在 [data](./data/) 里查找。
- **收藏**　点星标保存项目，添加自己的分类，例如“开发工具”或“待读源码”。
- **深入了解**　配置个人 DeepSeek API 密钥后，点击此按钮会自动以项目名发起提问。助手没有自动读取整个仓库，使用生成的安装命令前请核对项目文档。

## 每天的两个项目从哪里来

1. [采集脚本](./fetch_daily.py) 调用 GitHub 仓库搜索 API，用 `created:>昨天的日期` 筛选新建项目，按累计 Star 数降序取最多 15 个。这个列表与 GitHub Trending 榜单的统计口径不同。
2. 排除前三天已推荐的仓库，将剩余项目的名称、链接、语言、Star 数和描述交给 DeepSeek。默认请模型挑选 2 个项目，生成简介、亮点、适用人群和上手建议。
3. GitHub Actions 计划每天北京时间 09:00 执行，更新 `data/YYYY-MM-DD.json` 和 `data/index.json`。首页按 UTC 日期读取，若当天文件尚不可用，会尝试前一天。

## 本地预览与采集

在仓库根目录运行以下命令，然后打开 [本地页面](http://127.0.0.1:8000/)。仅查看已有数据时，无需 API 密钥。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

生成新一期时，请在另一个终端使用 Python 3.11，设置下列环境变量后运行采集脚本。

| 环境变量 | 用途 |
| --- | --- |
| `DEEPSEEK_API_KEY` | 供采集脚本生成中文推荐，与页面里输入的个人问答密钥分开配置 |
| `GITHUB_TOKEN` | 可选，用于 GitHub API 请求。仓库自带的工作流会传入该值 |
| `DAILY_COUNT` | 可选，期望推荐数，默认 `2` |

```sh
python -m pip install -r requirements.txt
python fetch_daily.py
```

如果当天已有文件，脚本会跳过。要重新生成并覆盖当天内容，可运行 `python fetch_daily.py --force`。在自己的 Fork 中定时运行时，将 `DEEPSEEK_API_KEY` 加入 Actions Secrets，允许工作流写入仓库内容，然后从 **Actions → 每日 GitHub 精选** 手动测试。

## 数据与隐私

个人 API 密钥、对话、收藏和自定义分类保存在浏览器的 `localStorage`。提问时，浏览器会把项目名和近期对话发送给 DeepSeek。登录后，收藏和聊天记录还会同步到 Supabase。请勿在共享设备保存密钥。

独立部署前，请在 [index.html](./index.html) 中配置自己的 Supabase 项目和可发布密钥。同步使用 `sync_data` 表，以 `user_id` 和 `app_name` 作为联合唯一键。请配置行级安全策略，限制用户只能访问自己的记录。不要将 API 密钥或包含密钥的 `config.py` 提交到仓库。
