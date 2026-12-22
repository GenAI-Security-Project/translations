# Top10 for Agentic Applications RU translation

## Glossary

**OWASP Top 10 For Agentic Applications 2026**, version 2026, December 2025
  - ASI01: Agent Goal Hijack: "Подмена цели агента"
  - ASI02: Tool Misuse and Exploitation: "Злоупотребление инструментами и их эксплуатация"
  - ASI03: Identity and Privilege Abuse: "Злоупотребление идентичностью и привилегиями"
  - ASI04: Agentic Supply Chain Vulnerabilities: "Уязвимости цепочки поставок агентных систем"
  - ASI05: Unexpected Code Execution (RCE): "Непредвиденное выполнение кода (RCE)"
  - ASI06: Memory & Context Poisoning: "Отравление памяти и контекста"
  - ASI07: Insecure Inter-Agent Communication: "Небезопасное взаимодействие между агентами"
  - ASI08: Cascading Failures: "Каскадные сбои"
  - ASI09: Human-Agent Trust Exploitation: "Злоупотребление доверием человека к агенту"
  - ASI10: Rogue Agents: "Агенты, вышедшие из-под контроля"

**Agentic Threats and Mitigations**, version 1.1, December 2025.
  - T1 Memory Poisoning: "Отравление памяти"
  - T2 Tool Misuse: "Злоупотребление инструментами"
  - T3 Privilege Compromise: "Компрометация привилегий"
  - T4 Resource Overload: "Перегрузка ресурсов" 
  - T5 Cascading Hallucination Attacks: "Атаки каскадных галлюцинаций"
  - T6 Goal Manipulation: "Манипулирование целями"
  - T7 Misaligned & Deceptive Behaviors: "Несоответствующее целям и обманное поведение"
  - T8 Repudiation & Untraceability: "Отказ от авторства и неотслеживаемость"
  - T9 Identity Spoofing & Impersonation / Agent Identity Compromise: "Подмена и имитация идентичности / Компрометация идентичности агента"
  - T10 Overwhelming Human in the Loop: "Перегрузка человека в контуре управления"
  - T11 Unexpected RCE and Code Attacks: "Непредвиденное выполнение кода (RCE)"
  - T12 Agent Communication Poisoning: "Отравление коммуникации между агентами"
  - T13 Rogue Agent in Multi-Agent Systems: "Агенты в мультиагентных системах, вышедшие из-под контроля"
  - T14 Human Attacks on Multi-Agent Systems: "Атаки людей на мультиагентные системы"
  - T15 Human Manipulation: "Манипулирование людьми"
  - T16 Insecure Inter-Agent Protocol Abuse: "Злоупотребление небезопасными межагентными протоколами"
  - T17 Supply Chain Compromise: "Компрометация цепочки поставок"

**OWASP Top 10 for LLM Applications 2025**, version 2025, November 2024
Based on the translation of Top10 LLM 2025 
  - LLM01:2025 Prompt Injection: "Промпт-инъекция"
  - LLM02:2025 Sensitive Information Disclosure: "Утечка конфиденциальной информации"
  - LLM03:2025 Supply Chain Vulnerabilities: "Уязвимость цепочки поставок"
  - LLM04:2025 Data and Model Poisoning: "Отравление данных и модели"
  - LLM05:2025 Improper Output Handling: "Некорректная обработка выходных данных"
  - LLM06:2025 Excessive Agency: "Чрезмерная агентность"
  - LLM07:2025 System Prompt Leakage: "Утечка системных инструкций"
  - LLM08:2025 Vector and Embedding Weaknesses: "Уязвимости векторов и эмбеддингов"
  - LLM09:2025 Misinformation: "Введение в заблуждение"
  - LLM10:2025 Unbounded Consumption: "Неограниченное потребление"
  
**OWASP AIVSS Agentic AI Core Security Risks**
  1. Agentic AI Tool Misuse: "Злоупотребление инструментами агентного ИИ"
  2. Agent Access Control Violation: "Нарушение контроля доступа агента" 
  3. Agent Cascading Failures: "Каскадные сбои агента" 
  4. Agent Orchestration and Multi-Agent Exploitation: "Эксплуатация оркестрации агентов и мультиагентных систем" 
  5. Agent Identity Impersonation: "Имитация идентичности агента"
  6. Agent Memory and Context Manipulation: "Манипулирование памятью и контекстом агента" 
  7. Insecure Agent Critical Systems Interaction: "Небезопасное взаимодействие агента с критическими системами" 
  8. Agent Supply Chain and Dependency Risk: "Риск цепочки поставок и зависимости агента"
  9. Agent Untraceability: "Неотслеживаемость агента" 
  10. Agent Goal and Instruction Manipulation: "Манипулирование целью и инструкциями агента"

**OWASP Non-Human Identities Top 10 (2025)**
  - Non-Human Identity: "Нечеловеческая идентичность (NHI)"
  - NHI1: Improper Offboarding: "Ненадлежащий вывод из эксплуатации"
  - NHI2: Secret Leakage: "Утечка секретов"
  - NHI3: Vulnerable Third-Party NHI: "Уязвимая сторонняя NHI"
  - NHI4: Insecure Authentication: "Небезопасная аутентификация"
  - NHI5: Overprivileged NHI: "Избыточно привилегированные NHI"
  - NHI6: Insecure Cloud Deployment Configurations: "Небезопасные конфигурации облачного развёртывания"
  - NHI7: Long-Lived Secrets: "Долгоживущие секреты"
  - NHI8: Environment Isolation: "Изоляция среды"
  - NHI9: NHI Reuse: "Повторное использование NHI"
  - NHI10: Human Use of NHI: "Использование NHI человеком"

## Terminology rules

  - Threat references (Agentic Threats and Mitigations): "T<n> <English name> (<русское название>)", no leading zero, e.g. "T2 Tool Misuse (Злоупотребление инструментами)"
  - Multi-agent: "мультиагентный"
  - Indirect prompt injection: "косвенная промпт-инъекция"
  - Permissions: "разрешения"
  - Privileges: "привилегии"
  - Access rights: "права доступа"
  - Logging: "журналирование"
  - Approval: "одобрение"
  - Human approval: "одобрение человеком"
  - High-impact (actions): "со значительными последствиями"
  - Exfiltration: "эксфильтрация"
  - Leakage: "утечка"
  - MCP server: "MCP-сервер"
  - AI agent: "ИИ-агент"
