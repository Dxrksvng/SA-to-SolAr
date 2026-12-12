# SA → SolAr: System Analyst to Solution Architect

คลังเอกสารอ่านเตรียมตัวสาย System Analyst (SA) ไปจนถึง Solution Architect เน้นงาน AI/LLM และโดเมน Telco
เอกสารทั้งหมดเป็น PDF ภาษาไทยปนอังกฤษ มีทั้งแบบ "Visual" (ภาพหน้าจอเครื่องมือจริง กดทำตามได้) และ "Theory" (ทฤษฎีฉบับเต็ม)

## โครงสร้าง

| โฟลเดอร์ | เนื้อหา | ไฟล์ |
|---|---|---|
| [`04_SA_Core`](04_SA_Core) | พื้นฐาน SA: OpenAPI, API testing, Sequence/ER diagram, SQL, User Story, FR/NFR, Elicitation, AWS เบื้องต้น | 11 |
| [`03_System_Design`](03_System_Design) | System Design: REST, DNS/HTTP cache, Redis, MongoDB, Message Queue, C4, CAP, CDN/LB, SQL vs NoSQL, case studies | 14 |
| [`05_Telco_AIS_Prep`](05_Telco_AIS_Prep) | เตรียมตัวโดเมน Telco: TM Forum Open API/ODA, OSS/BSS, ช่องทางดิจิทัลและ AI, KPI จาก Investor Relations, AI Governance | 8 |
| [`SA_Complete`](SA_Complete) | เส้นทาง SA → Solution Architect ฉบับรวม: `1_Visual_ลงมือทำ` (9 ไฟล์) + `2_Theory_ฉบับเต็ม` (17 ไฟล์) | 26 |

## ลำดับการอ่านที่แนะนำ

1. `04_SA_Core/00_Start_Here_Overview.pdf` — ภาพรวมพื้นฐาน SA
2. `03_System_Design` ตามเลขไฟล์ 01 → 14 (ไฟล์ 14 เป็น cheat sheet)
3. `SA_Complete` — เริ่มที่ `00_อ่านก่อน_README.txt` แล้วอ่าน Theory คู่กับ Visual ตามตารางจับคู่ในไฟล์นั้น
4. `05_Telco_AIS_Prep` — ปิดท้ายด้วยโดเมน Telco และ checklist

### จับคู่ Theory ↔ Visual (ใน `SA_Complete`)

| หัวข้อ | Theory | Visual |
|---|---|---|
| LLM Observability | 02 | 01 (Langfuse) |
| Kore.ai XO | 03 | 02 |
| SQL / MongoDB / Data Lineage | 04 | 03 |
| Enterprise Integration / API | 09 | 04 |
| Agent Evaluation | 07 | 05 |
| Security / PDPA / OWASP LLM | 11 | 06 |
| C4 / ADR | 12 | 07 |
| Cloud / AWS | 13 | 08 |

มีเฉพาะใน Theory: RAG Failure (01), LLM Caching (05), Agent Memory (06), Stakeholder Communication (08), NFRs (10), Telco BSS/OSS (14), TOGAF (15)

## หมายเหตุ

- เป็นเอกสารสรุปเพื่อการเรียนรู้ส่วนตัว ไม่ใช่เอกสารทางการของบริษัทใด ข้อมูลบริษัทอ้างอิงจากแหล่งสาธารณะ
- ส่วน PDPA ใน Visual 06 ยังไม่ได้ตรวจยืนยัน ควรเทียบกับตัวบทกฎหมายก่อนนำไปใช้
- ตัวเลข ราคา และเวอร์ชันเครื่องมืออาจเปลี่ยนไปแล้ว ตรวจสอบกับเอกสารทางการก่อนใช้งานจริง
