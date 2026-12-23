# Top10 for Agentic Applications FA translation

## Glossary

**OWASP Top 10 For Agentic Applications 2026**, version 2026, December 2025
  - ASI01: Agent Goal Hijack: «ربودن هدف عامل»
  - ASI02: Tool Misuse and Exploitation: «سوءاستفاده و بهره‌برداری از ابزارها»
  - ASI03: Identity and Privilege Abuse: «سوءاستفاده از هویت و دسترسی‌ها»
  - ASI04: Agentic Supply Chain Vulnerabilities: «آسیب‌پذیری‌های زنجیره تأمین عامل‌محور»
  - ASI05: Unexpected Code Execution (RCE): «اجرای غیرمنتظره کد (RCE)»
  - ASI06: Memory & Context Poisoning: «آلوده‌سازی حافظه و زمینه»
  - ASI07: Insecure Inter-Agent Communication: «ارتباط ناامن بین عامل‌ها»
  - ASI08: Cascading Failures: «خرابی‌های زنجیره‌ای»
  - ASI09: Human-Agent Trust Exploitation: «سوءاستفاده از اعتماد انسان به عامل»
  - ASI10: Rogue Agents: «عامل‌های سرکش»

Where the English source shortens a title (for example "Goal Hijack" or "Supply Chain Vulnerabilities"), the Persian may shorten it the same way.

**Agentic Threats and Mitigations**, version 1.1, December 2025.
Threat names stay in Latin script in the text, like the T-codes. Add the Persian gloss in parentheses at the first mention in a section, unless the source already explains the name there. T3 has no gloss.
  - T1 Memory Poisoning: «آلوده‌سازی حافظه»
  - T2 Tool Misuse: «سوءاستفاده از ابزار»
  - T3 Privilege Compromise: no Persian gloss; the name stays in Latin script
  - T4 Resource Overload: «اضافه‌بار منابع» (the source also writes T4 Memory Overload: «اضافه‌بار حافظه»)
  - T5 Cascading Hallucination Attacks: «حملات توهم زنجیره‌ای»
  - T6 Goal Manipulation: «دستکاری هدف» (the source also writes T6 Broken Goals: «اهداف مختل‌شده»)
  - T7 Misaligned & Deceptive Behaviors: «رفتارهای ناهم‌راستا و فریبنده»
  - T8 Repudiation & Untraceability: «انکار و ردیابی‌ناپذیری»
  - T9 Identity Spoofing & Impersonation: «جعل هویت و جازدن خود به‌جای دیگری»
  - T10 Overwhelming Human in the Loop: «فشار بیش از حد بر انسان در حلقه»
  - T11 Unexpected RCE and Code Attacks: «اجرای غیرمنتظره کد از راه دور و حملات کد»
  - T12 Agent Communication Poisoning: «آلوده‌سازی ارتباطات عامل‌ها» (the source also writes T12 Shared Memory Poisoning: «آلوده‌سازی حافظه مشترک»)
  - T13 Rogue Agents in Multi-Agent Systems: «عامل‌های سرکش در سامانه‌های چندعاملی»
  - T14 Human Attacks on Multi-Agent Systems: «حملات انسانی به سامانه‌های چندعاملی»
  - T15 Human Manipulation: «دستکاری انسان»
  - T16 Insecure Inter-Agent Protocol Abuse: «سوءاستفاده از پروتکل‌های ناامن بین عامل‌ها»
  - T17 Supply Chain Compromise: «به‌خطرافتادن زنجیره تأمین»

**OWASP Top 10 for LLM Applications 2025**, version 2025, November 2024
LLM Top 10 names stay in Latin script in the text, like the ASI and T names. Glosses used so far:
  - LLM01:2025 Prompt Injection: «تزریق پرامپت»
  - LLM06:2025 Excessive Agency: «عاملیت بیش از حد» (also acceptable: «عاملیت افراطی»)

The other LLM Top 10 names should follow the Persian translation of the LLM Top 10 2025 once it is public.

**Terms used across the document**
  - agent: «عامل» (plural «عامل‌ها», not «عوامل», which reads as "factors")
  - agentic: «عامل‌محور»
  - autonomy, autonomous: «خودمختاری»، «خودمختار» («استقلال» only for "independence")
  - Least Agency: «اصل حداقل عاملیت»
  - least privilege: «اصل حداقل دسترسی»; as an adjective, «با حداقل دسترسی»
  - privilege: «دسترسی» (plural «دسترسی‌ها»), not «امتیاز»
  - privilege escalation: «ارتقای سطح دسترسی»
  - prompt injection: «تزریق پرامپت»
  - indirect prompt injection: «تزریق غیرمستقیم پرامپت»
  - sandbox: «سندباکس»; sandbox escape: «فرار از سندباکس» («ایزوله» stays for "isolated")
  - penetration test: «آزمون نفوذ»
  - guardrail: «گاردریل»
  - trusted: «مورد اعتماد» («معتبر» only for "valid")
  - untrusted: «غیرقابل‌اعتماد» («نامعتبر» only for "invalid")
  - override (instructions, goals): «بازنویسی»
  - artefact, artifact: «مصنوعات»
  - exfiltrate, exfiltration: «خارج‌کردن غیرمجاز» (as a verb, «به‌طور غیرمجاز خارج کردن»)، «خروج غیرمجاز داده» («نشت» stays for "leak", «سرقت» for "steal")
  - payload: «پی‌لود»
  - drift: «انحراف» (not «دریفت» or «رانش»); "deviation" is also «انحراف»
  - provenance: «منشأ» («اصالت» stays for "authenticity")
  - human-in-the-loop (HITL): «انسان در حلقه»
  - orchestration: «هماهنگ‌سازی»، with (orchestration) at the first mention in a section
  - poisoning: «آلوده‌سازی» («آلودگی» for "contamination")
  - context: «زمینه»
  - Example Attack Scenarios (section heading): «نمونه‌هایی از سناریوهای حمله»

**Writing conventions**
  - Identifiers stay as they are: ASI01 to ASI10, LLM01:2025, T1 to T17, CVE ids, protocol and standard names (MCP, A2A, RCE, OAuth, PKI, mTLS, SBOM, AIBOM).
  - Product, company and people names stay in Latin script: Teams, Google Docs, GitHub, Google Gemini, Microsoft 365 Copilot.
  - Reference titles keep their published English title; a Persian gloss may follow in square brackets.
  - Spelling: «گفت‌وگو»، «جست‌وجو».
  - Persian digits in prose, Latin digits inside identifiers, versions and URLs. «گیومه» for quotation marks. Persian «ی» and «ک», never the Arabic forms. No bidirectional control characters.

**Public sources consulted**
  - Persian translation of the OWASP Top 10 2017: https://github.com/OWASP/Top10/tree/master/2017/fa («سندباکس»، «داده‌های غیرقابل اعتماد»، «مورد اعتماد»، «حملات ارتقا دسترسی»)
  - Firefox Persian localisation: https://github.com/mozilla-l10n/firefox-l10n/tree/main/fa («سندباکس کردن»، «شبکه‌های غیرقابل‌اعتماد»، «جست‌وجو»)
  - Terms approved by the Academy of Persian Language and Literature, cryptology working group of the Iranian Society of Cryptology (Shahrivar 1402): https://isc.org.ir/files/site1/files/%D9%85%D8%AC%D9%85%D9%88%D8%B9%D9%87_%D9%88%D8%A7%DA%98%D9%87_%D9%87%D8%A7%DB%8C_%D9%85%D8%B5%D9%88%D8%A8_5-6.pdf («آزمون نفوذ»، «حمله جعل هویت»، «اعتبارسنجی»، «پایش»)
  - Persian Wikipedia article titles: «عامل نرم‌افزاری»، «عدم انکار»، «ارکستراسیون (رایانش)»
  - ru-RU glossary in this repository, for the format and the reading of ASI09.
