# 零基础学习 Vibe Coding：7 天入门程序（含讲解 + 实操）

> 适合对象：**完全零基础**，但想快速上手“和 AI 一起写代码”的同学。  
> 学习目标：从“不会写代码”到“能做一个可演示的小项目”。

---

## 1. 什么是 Vibe Coding（先讲人话）

**Vibe Coding** 可以理解成：

- 你先说清楚你要做什么（需求/体验/界面/功能）
- AI 帮你生成代码、解释代码、修 bug
- 你负责做“产品经理 + 测试 + 决策者”

### 核心心法（零基础最重要）

1. **先要结果，再学细节**：先把功能跑起来。
2. **小步快跑**：每次只改一个点，马上运行验证。
3. **提示词要具体**：场景、输入、输出、限制条件都说清楚。
4. **永远可回退**：每次改动前保存版本（Git）。

---

## 2. 学习路径总览（7 天）

- **Day 1**：环境搭建 + 第一个可运行程序
- **Day 2**：学会“提需求给 AI”
- **Day 3**：做一个命令行小工具
- **Day 4**：做一个网页小应用
- **Day 5**：加上数据存储
- **Day 6**：测试、调试、重构
- **Day 7**：打包展示 + 作品复盘

---

## 3. 准备工具（尽量傻瓜化）

建议安装：

- VS Code
- Python 3.11+
- Git
- 一个 AI 编程助手（如 ChatGPT / Copilot / 其他）

验证命令：

```bash
python --version
git --version
```

---

## 4. 实操主线项目：AI 待办清单（Todo Assistant）

你将做一个小项目：

- 能新增待办
- 能列出待办
- 能标记完成
- 能删除任务
- 最后升级成网页版

---

## 5. Day 1 实操：15 分钟跑通

### 步骤 1：创建项目

```bash
mkdir vibe-todo
cd vibe-todo
python -m venv .venv
source .venv/bin/activate   # Windows 用 .venv\Scripts\activate
```

### 步骤 2：让 AI 生成第一个脚本

把下面提示词发给 AI：

```text
请用 Python 写一个命令行 Todo 程序，要求：
1) 使用 list 存储任务
2) 支持 add/list/done/remove 四个命令
3) 输入错误时给出友好提示
4) 代码要有中文注释，适合零基础阅读
5) 最后给我运行示例
```

### 步骤 3：自己创建 `todo.py`

下面是可直接运行的基础版本（你也可以对比 AI 输出）：

```python
# todo.py

tasks = []


def show_help():
    print("可用命令：")
    print("  add 任务内容")
    print("  list")
    print("  done 任务编号")
    print("  remove 任务编号")
    print("  exit")


def list_tasks():
    if not tasks:
        print("当前没有任务。")
        return
    for i, task in enumerate(tasks, start=1):
        status = "✅" if task["done"] else "⬜"
        print(f"{i}. {status} {task['title']}")


while True:
    user_input = input("\n请输入命令：").strip()

    if user_input == "exit":
        print("已退出。")
        break

    if user_input == "list":
        list_tasks()
        continue

    if user_input.startswith("add "):
        title = user_input[4:].strip()
        if title:
            tasks.append({"title": title, "done": False})
            print("添加成功！")
        else:
            print("任务内容不能为空。")
        continue

    if user_input.startswith("done "):
        idx_str = user_input[5:].strip()
        if idx_str.isdigit():
            idx = int(idx_str) - 1
            if 0 <= idx < len(tasks):
                tasks[idx]["done"] = True
                print("任务已标记完成。")
            else:
                print("任务编号不存在。")
        else:
            print("请输入正确的任务编号。")
        continue

    if user_input.startswith("remove "):
        idx_str = user_input[7:].strip()
        if idx_str.isdigit():
            idx = int(idx_str) - 1
            if 0 <= idx < len(tasks):
                removed = tasks.pop(idx)
                print(f"已删除：{removed['title']}")
            else:
                print("任务编号不存在。")
        else:
            print("请输入正确的任务编号。")
        continue

    show_help()
```

运行：

```bash
python todo.py
```

---

## 6. Day 2：学会“高质量提问”（Vibe Coding 成败关键）

### 差提示词 vs 好提示词

**差提示词**：

- “帮我写个待办工具”

**好提示词**（模板）：

```text
你是资深 Python 教练。
请帮我改进一个命令行 Todo 程序。
背景：我是零基础。
目标：增加“按关键字搜索任务”功能。
输入：search 关键字
输出：打印匹配任务编号与状态。
限制：
- 不使用第三方库
- 保持单文件
- 每段代码都加中文注释
请先给思路，再给完整代码，最后给3组测试输入输出示例。
```

### 练习任务

1. 新增 `search` 命令。
2. 新增 `clear`（清空全部任务）命令。
3. 让 AI 解释 `if`, `for`, `list`, `dict` 分别在代码里的作用。

---

## 7. Day 3~Day 5：从脚本进化到网页

建议你让 AI 分 3 步完成（每一步都要可运行）：

1. **Flask 最小网页**：显示“你好，Todo”
2. **网页表单新增任务**：支持列表展示
3. **保存到本地 JSON 文件**：重启后任务不丢失

示例提示词：

```text
请把我的命令行 todo.py 改成 Flask 网页版。
要求：
1) 首页显示任务列表
2) 支持新增任务
3) 使用 tasks.json 持久化
4) 项目结构清晰（app.py + templates/index.html）
5) 给出完整目录结构和启动命令
```

---

## 8. Day 6：测试与调试（新手必须建立的能力）

让 AI 帮你“自己打自己”：

```text
请为这个 Todo 项目设计 10 条测试用例，覆盖：
- 正常输入
- 空输入
- 非法编号
- 重复操作
并告诉我每条的预期输出。
```

再让 AI 帮你定位 bug：

```text
这是报错信息：
<粘贴完整报错>
请你：
1) 用一句话解释错误原因
2) 给我最小改动修复方案
3) 给我修复后的完整函数
```

---

## 9. Day 7：作品打包与展示

最终交付建议：

- `README.md`（项目介绍 + 功能 + 启动方法）
- 演示截图/GIF
- 3 条你遇到的问题与解决过程
- 下一步计划（如：登录、多用户、云部署）

你可以把项目发到 GitHub，并用下面模板写简介：

```text
这是我 7 天完成的第一个 Vibe Coding 项目：AI Todo Assistant。
我学会了：
1) 把需求拆解成可执行小任务
2) 用高质量提示词让 AI 输出更稳定
3) 通过测试和报错迭代代码
```

---

## 10. 给你的“每日执行清单”（可直接照做）

每天 45~90 分钟：

1. 10 分钟：复习昨天代码（读注释）
2. 25 分钟：按今天目标改一个功能
3. 15 分钟：让 AI 解释你看不懂的 3 行代码
4. 10 分钟：写学习日志（今天做了什么、卡在哪里）

---

## 11. 常见坑位（提前避坑）

- 一次让 AI 改太多，结果很难定位问题
- 只复制代码不运行
- 不保存历史版本，改坏了回不去
- 报错不贴全，只贴一行

---

## 12. 下一步升级方向

当你完成这个入门项目后，可以按这个顺序升级：

1. Todo + 截止日期 + 优先级
2. 接入 SQLite
3. 增加用户系统
4. 部署到云平台（Render / Railway 等）
5. 做成你自己的学习管理工具

---

如果你愿意，我下一步可以直接给你：

- 一个**可复制的 7 天打卡表（Markdown）**
- 每天的**AI 提示词清单**
- 以及一个**可直接运行的 Flask Todo 完整代码模板**
