.. container:: tq-ai-onboarding

   .. rubric:: 推荐：先把 TqSdk Skills 交给 AI

   复制下面的提示词给你的 AI 编码工具，再写下想完成的任务。AI 会先读取使用规则，按需检查环境、安装 TqSdk，再帮你写代码或排错。

   .. code-block:: text

      请先下载并解压 TqSdk 官方技能包：
      https://doc.shinnytech.com/tqsdk/latest/ai_editor/skills/tqsdk-trading-and-data.zip
      先阅读其中的 SKILL.md，再按任务读取 references/ 中的说明。
      如果需要在本地运行代码，请先检查项目的 Python 环境和 TqSdk；未安装时按项目依赖要求安装到该环境，验证能导入后再继续，不要自动升级已有版本。

   如果聊天工具无法打开 ZIP，可以先在本地解压，再上传或粘贴 ``SKILL.md`` 和本次任务对应的专题。例如，导出 K 线时提供 ``references/market-data.md``。纯聊天环境可生成脚本，由你在项目中运行。

.. tqsdk_skills_ref_marker

推荐的 AI Agent 工具：

* `Trae <https://www.trae.cn/ide/download>`_
* `WorkBuddy <https://www.workbuddy.cn/>`_
* `ChatGPT <https://chatgpt.com/download/>`_：:ref:`tqsdk_codex`

详细说明请见 :ref:`tqsdk_skills` 。
