مرحله ۱ — نصب Graphify
ابتدا پروژه اصلی خودت را در VS Code باز کن. در Terminal نسخه Python را بررسی کن:
python --version




اگر نصب این پکیج از نظر سیاست امنیتی HSBC مجاز است، اجرا کن:
python -m pip install graphifyy




بعد بررسی کن که نصب شده:
graphify --help




مرحله ۲ — اتصال به VS Code Copilot
در ترمینال اجرا کن:
graphify vscode install
این دستور مخصوص VS Code Copilot Chat است. نیازی به نصب Claude Code یا Copilot CLI نداری.

سپس VS Code را Reload کن:

Ctrl + Shift + P → Developer: Reload Window









مرحله ۳ — ساخت Knowledge Graph
چون در محیط بانک هستی، پیشنهاد می‌کنم بار اول تحلیل را کاملاً محلی و بدون LLM انجام بدهی.

در Terminal پروژه اجرا کن:
$env:GRAPHIFY_BACKEND = "none"
$env:GRAPHIFY_QUERY_LOG_DISABLE = "1"

graphify extract . --code-only
graphify cluster-only . --no-label








برای باز کردن داشبورد:
Start-Process .\graphify-out\graph.html





مرحله ۵ — استفاده از Copilot Agent
حالا وارد Copilot در حالت Agent شو و مدل OpenAI خودت را انتخاب کن.

این Prompt را بده:

Use the existing Graphify knowledge graph in graphify-out/ to help me understand this repository.

I am taking ownership of this project from a departing colleague.

Explain the architecture, business logic, execution flows, data lineage, critical dependencies, operational risks and knowledge gaps.

Use the graph as your starting point and verify important findings against the actual source code.

Identify critical handover questions.

Use only the approved Copilot model. Do not call external APIs, upload repository content or modify application code.














Now enrich the existing Graphify knowledge graph and interactive HTML dashboard using all the semantic findings from your analysis.

- Add meaningful descriptions and business context to nodes.
- Replace generic community names with meaningful architectural and business domain names.
- Enrich relationships with semantic explanations.
- Include business logic, execution flows, data lineage, risks and handover questions.
- Support progressive disclosure to reduce visual complexity.
- Preserve all existing graph relationships and interactive functionality.

Save the enriched outputs as:

- `graphify-out/graph-enriched.json`
- `graphify-out/graph-enriched.html`

Preserve the original Graphify files. Make the enriched HTML self-contained and fully interactive.

Do not install additional packages, call external APIs or modify application code.



رحله ۶ — دستورات کاربردی دیگر
دستور در Terminal	کاربرد
graphify god-nodes --top 10	شناسایی ۱۰ مؤلفه مرکزی
graphify query "architecture"	بررسی معماری
graphify explain "ComponentName"	توضیح یک مؤلفه
graphify path "A" "B"	ارتباط دو مؤلفه
graphify affected "FunctionName"	تحلیل اثر تغییر یک تابع
graphify cycles	شناسایی وابستگی‌های چرخشی
graphify update .	به‌روزرسانی گراف

