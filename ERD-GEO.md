[[_TOC_]]

## **GEO**

---

### **Pengenalan**
Pada aplikasi GEO terdapat basis data yang digunakan untuk penyimpanan data dan membantu dalam suatu proses bisnis di dalamnya. basis data yang digunakan pada aplikasi GEO terdiri dari 12 tabel, yaitu:

<table><tr><td style="border:none">

- m_reason_message
- m_role
- m_users

</td><td style="border:none">

- m_user_role
- report_generation
- task_history

</td><td style="border:none">

- task_lock
- task_statistic
- task_statistic_agent

</td><td style="border:none">

- task_statistic_run
- user_status
- user_status_history

</td></tr></table>

---

### **Target Audiens**
Dokumen ini ditujukan untuk dikonsumsi oleh pihak-pihak berikut:
- Dev Manager
- Project Manager
- Product Owner

---

### **Entity Relationship Diagram**
Berikut penjelasannya mengenai pemodelan untuk menjelaskan hubungan antar data dalam basis data pada aplikasi ini dalam bentuk ERD.

<img width="1222" height="255" alt="image" src="https://github.com/user-attachments/assets/a47479d9-e872-4fd9-9d25-5940b7267a4f" />


:::mermaid
    graph TD
    m_users --- user_status
    m_users --- report_generation
    m_users --- task_statistic_agent
    m_users --- user_status_history
    m_users --- m_role
    m_role  --- m_user_role

    m_reason_message
    task_history
    task_lock
    task_statistic
    task_statistic_run
    
    click m_users "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4709/m_users"
    click m_reason_message "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4712/m_reason_message"
    click task_history "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4703/task_history"
    click task_lock "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4701/task_lock"
    click task_statistic "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4700/task_statistic"
    click task_statistic_run "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4696/task_statistic_run"
    click user_status "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4694/user_status"
    click report_generation "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4705/report_generation"
    click task_statistic_agent "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4698/task_statistic_agent"
    click user_status_history "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4693/user_status_history"
    click m_role "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4711/m_role"
    click m_user_role "https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/4707/m_user_role"
:::

#### **Penjelasan**
- m_reason_message tidak memiliki relasi dengan tabel manapun.
- task_history tidak memiliki relasi dengan tabel manapun.
- task_lock tidak memiliki relasi dengan tabel manapun.
- task_statistic tidak memiliki relasi dengan tabel manapun.
- task_statistic_run tidak memiliki relasi dengan tabel manapun.

---

## **Artikel Terkait di Wiki**

<br>

> [Database Dictionary Docs](/Anteraja-Docs/Common-Service/Internal-Services/GEO/Database-Dictionary-Docs)

---

| Apps Name        | GEO   |
|------------------|:-----:|
| Document Version | 1.0.0 | 

---