# Software Design Specification: Enterprise Architecture Platform (MyEA)
> ชื่อโครงงานปัจจุบัน MyEA (เดิม EAFlow) — เปลี่ยนชื่อเพื่อการสื่อสารโดยคงข้อกำหนด v2.1 เดิม ดู [บันทึกเพิ่มเติม](MyEA_Advisor_Reference_Update_G13.md) สำหรับสถานะเอกสาร สิทธิ์ และการทดสอบ Exchange.

**ArchiMate® 4 File-First + TOGAF® 10 ADM & Templates + LLM MCP Synthesis Platform**

> **เวอร์ชันเอกสาร:** 2.1 (Phase 1 Focus: TOGAF 10 ADM-Driven Data Collection, Analysis & Complete ArchiMate 4 Synthesis)  
> **มาตรฐานอ้างอิงหลักใน Workspace:**
> - **ฐานข้อมูลหลักและภาษาโมเดล:** **ArchiMate® 4 Specification** (โฟลเดอร์ `Archimate4/`)
> - **ขั้นตอนและเทคนิคการจัดทำ EA มาตรฐาน:** **TOGAF® 10 ADM & ADM Techniques** (โฟลเดอร์ `TOGAF10/ADMTechnique/` และรายละเอียดแต่ละเฟสใน `TOGAF10/EADeveopment/`)
> - **เนื้อหาประกอบมาตรฐาน TOGAF® 10:** โครงสร้าง Architecture Content, Partitioning, Landscape, Repository, Capability & Governance และ Core Concepts (โฟลเดอร์ `TOGAF10/ArchContent/`, `TOGAF10/ArchCapabilityGov/`, `TOGAF10/Concept/`)
> - **แม่แบบเก็บข้อมูลและเอกสารส่งมอบ:** **TOGAF® Standard, 10th Edition Template Deliverables** (โฟลเดอร์ `TOGAF Standard, 10th Edition Template Deliverables/`)
> - **สถาปัตยกรรมการสังเคราะห์ด้วย AI:** **Model Context Protocol (MCP)** สำหรับการทำงานร่วมกับ LLM อย่างมีโครงสร้างและปลอดภัย

---

## ส่วนที่ 1: วิสัยทัศน์ ขอบเขต และหลักการออกแบบ (Vision, Scope & Core Design Pillars)

### 1.1 ปัญหาและเป้าหมายของซอฟต์แวร์
การจัดทำสถาปัตยกรรมองค์กร (Enterprise Architecture: EA) ในองค์กรขนาดใหญ่เผชิญความท้าทายหลัก 4 ประการ:
1. **ข้อมูลมีปริมาณมาก กระจัดกระจาย และซับซ้อน** ทั้งในรูปแบบเอกสาร (แผนยุทธศาสตร์, SOP, TOR, นโยบายความมั่นคง/PDPA), ตาราง Inventory/CMDB, ไดอะแกรมเดิม และความรู้ที่อยู่ในตัวบุคคล
2. **ต้องอาศัยผู้เชี่ยวชาญหลายสาขา (Multi-Disciplinary Experts)** ตั้งแต่ผู้บริหาร/นักกลยุทธ์, Business Analyst, Data Architect, Application Architect, Infrastructure/Cloud Engineer ไปจนถึง Security/Compliance Officer ซึ่งแต่ละฝ่ายใช้ภาษาและมุมมองที่ต่างกัน
3. **กำแพงทางเทคนิคของภาษา Modeling (Notation Barrier)** ผู้เชี่ยวชาญส่วนใหญ่ไม่คุ้นเคยกับสัญลักษณ์และกฎ Metamodel ของ ArchiMate ทำให้การกรอกข้อมูลตรงเข้าเครื่องมือ Modeling แบบดั้งเดิมเกิดความล่าช้าและผิดพลาด
4. **ความไม่สอดคล้องข้ามโดเมน (Cross-Domain Inconsistency)** ข้อมูลจากแต่ละฝ่ายมักมีชื่อซ้ำ (Synonyms), ความสัมพันธ์ขาดหาย (Orphan Elements) หรือขัดแย้งกันเอง

### 1.2 แนวคิดหลักในการออกแบบซอฟต์แวร์ (4 Core Design Pillars)
1. **ArchiMate® 4 File เป็นฐานข้อมูลหลัก (File-First Single Source of Truth):**
   - จัดเก็บโมเดล EA ทั้งองค์กรในรูปแบบไฟล์มาตรฐาน **ArchiMate® 4 Model Exchange File (XML)** ตามโครงสร้าง Metamodel ในโฟลเดอร์ `Archimate4/` เพื่อความเป็นมาตรฐานสากล (Interoperability), ไม่ติด Vendor Lock-in และรองรับการควบคุมเวอร์ชันแบบ Git (Branch / Diff / PR / Audit Trail)
2. **ขับเคลื่อนขั้นตอนด้วยมาตรฐาน TOGAF® 10 ADM & ADM Techniques (โฟกัส Phase 1: Complete Baseline Synthesis):**
   - ใช้กระบวนการ **TOGAF® 10 Architecture Development Method (ADM)** และชุดเทคนิคมาตรฐานในโฟลเดอร์ `TOGAF10/ADMTechnique/` (พร้อมเนื้อหาประกอบใน `TOGAF10/`) เป็น **Workflow Engine** ของซอฟต์แวร์ โดยใน Software Phase 1 มุ่งเน้น **Architecture Capability Iteration** (Preliminary ↔ Phase A) และ **Architecture Development Iteration แบบ Baseline-First** (Phase B ↔ Phase C Data/App ↔ Phase D) ควบคู่กับ **Requirements Management**
   - ใช้ชุดแม่แบบจากโฟลเดอร์ `TOGAF Standard, 10th Edition Template Deliverables/` เป็นโครงสร้างเก็บข้อมูลมาตรฐาน เพื่อสังเคราะห์เข้าสู่ไฟล์ ArchiMate 4 Baseline (As-Is) ที่สมบูรณ์และผ่านกฎ Appendix B 100%
3. **ออกแบบการใช้งานให้เข้าใจง่าย (Intuitive, No-Jargon UX):**
   - ยึดหลัก **ArchiMate 4 Principle 4 (*People over Tools*)** และ **Principle 5 (*Communicating Architecture*)** โดยซ่อนความซับซ้อนของ ArchiMate Notation ไว้เบื้องหลัง ให้ผู้เชี่ยวชาญแต่ละด้านใช้งานผ่าน Smart Forms, Catalogs/Matrices แบบตารางที่คุ้นเคย หรือการสนทนาเชิงโต้ตอบ แล้วให้ระบบแปลงเป็น ArchiMate 4 Concepts และสร้าง Viewpoint Diagrams ให้อัตโนมัติ
4. **ทำงานร่วมกับ LLM ผ่าน MCP อย่างมีกรอบควบคุม (Guardrailed LLM + MCP Synthesis):**
   - ออกแบบ **MyEA MCP Server** เชื่อมต่อระหว่าง LLM กับ ArchiMate 4 Core Engine เพื่อช่วยสกัดข้อมูลจากเอกสารจำนวนมาก, จับคู่เอนทิตีซ้ำ, ตรวจหาจุดขัดแย้งข้ามฝ่าย, สร้างคำถามเจาะจงเพื่อไปสัมภาษณ์เก็บข้อมูลส่วนที่ขาด และเสนอโครงสร้างลงพื้นที่พักข้อมูล (**Staging-First + Human-in-the-Loop**) โดย **ห้าม LLM เขียนทับไฟล์ ArchiMate หลักโดยตรงหากไม่ผ่านการตรวจสอบกฎ Metamodel และการอนุมัติจากผู้เชี่ยวชาญ**

### 1.3 ขอบเขตการทำงานรายระยะ (Phased Scope Overview)

```mermaid
flowchart LR
    subgraph P1["Software Phase 1: TOGAF 10 ADM Baseline-First Synthesis (Scope หลัก)"]
        A1["Architecture Capability Iteration\n(Preliminary ↔ Phase A)\nTailoring, Principles, Stakeholders, Vision"] --> A2["Architecture Development Iteration\n(Phase B ↔ C1 Data ↔ C2 App ↔ D Tech)\nBaseline-First Collection + ADM Techniques"]
        A2 --> A3["LLM + MCP Synthesis\n& Multi-Expert Review\n(Staging, Dedupe, Reconcile)"]
        A3 --> A4["Completeness Audit\n& Certified ArchiMate 4 File\n(Complete As-Is Baseline Plateau)"]
    end

    subgraph P2["Software Phase 2 (Future): Target & Transition Planning Iteration"]
        B1["ADM Phase B–D (Target & Gap)\n& Alternatives/Trade-Offs"] --> B2["ADM Phase E–F\nTransition Plateaus, Work Packages\n& Migration Plan"]
    end

    subgraph P3["Software Phase 3 (Future): Architecture Governance Iteration"]
        C1["ADM Phase G–H\nCompliance Review & Change Mgmt"] --> C2["Live CMDB / CI-CD Sync\n& Continuous EA"]
    end

    A4 --> B1
    B2 --> C1
```

---

## ส่วนที่ 2: สถาปัตยกรรมฐานข้อมูลหลักบน ArchiMate® 4 File (ArchiMate 4 File-as-Database)

### 2.1 โครงสร้างการจัดเก็บไฟล์และดัชนี (File-First Storage Architecture)
เพื่อให้ไฟล์ ArchiMate 4 ทำหน้าที่เป็น **ฐานข้อมูลหลัก (Single Source of Truth)** ได้จริง พร้อมรองรับข้อมูลองค์กรขนาดใหญ่และการสืบค้นความเร็วสูงจากทั้ง UI และ LLM MCP ระบบจะแยกโครงสร้างจัดเก็บเป็น 4 ส่วนชัดเจน:

| ชั้นการจัดเก็บ | รูปแบบไฟล์ / เทคโนโลยี | บทบาทหน้าที่ |
| :--- | :--- | :--- |
| **1. Master Model Store (SSOT)** | **ArchiMate® 4 Exchange XML** (`.archimate4.xml`) + Git Version Control | ฐานข้อมูลหลักของโมเดล EA ทั้งองค์กร (Elements, Relationships, Junctions, Multiplicity, Profiles, Views, Organizations) ทุกการแก้ไขต้องผ่าน Validation และ Commit เป็น Snapshot ที่ย้อนดู Diff ได้ |
| **2. Derived Local Query Index (Ephemeral)** | Embedded Graph/SQLite + FTS5 + Vector Index (Rebuildable 100% จาก XML) | ดัชนีอ่านเร็วสำหรับค้นหา, ไล่สายสัมพันธ์แบบ Graph (k-hop / Impact Analysis), ตรวจสอบ Appendix B และส่งบริบทแบบจำกัดขอบเขตให้ MCP **ไม่ใช่แหล่งข้อมูลหลัก** (ลบและสร้างใหม่จาก XML ได้ตลอดเวลา) |
| **3. Staging & Evidence Workspace** | JSON/SQLite Staging Queue + Document Store (PDF, DOCX, XLSX, Transcript) | พื้นที่พักข้อมูลดิบ, เอกสารต้นทาง, ข้อเสนอที่ LLM สกัดได้ (Draft Changesets), รายการความขัดแย้ง (Conflicts) และประวัติการรีวิว ก่อนอนุมัติเขียนลง Master XML |
| **4. Template & Profile Registry** | JSON Schema (Mapping Rules ระหว่าง TOGAF 10 Templates ↔ ArchiMate 4) | เก็บโครงสร้างฟอร์มเก็บข้อมูลตาม TOGAF 10, รายการ Custom Profiles (Ch.14), กฎ Specialization และกฎ Appendix B Relationship Matrix |

### 2.2 โครงสร้าง ArchiMate® 4 Metamodel (อ้างอิง `Archimate4/` ครบทั้ง 7 Domains)
ซอฟต์แวร์ต้องรองรับโครงสร้างใหม่ของ **ArchiMate® 4 ("ArchiMate Hexagonion")** ซึ่งเปลี่ยนจากระบบ Layer เดิมมาเป็น **7 Domains** และรวม Behavior/Role/Collaboration/Path ไว้ใน **Common Domain** โดยมีรายละเอียดองค์ประกอบหลักดังนี้:

| ArchiMate 4 Domain | สัญลักษณ์สี / รหัส | Concrete Elements ตามมาตรฐาน ArchiMate 4 | บทบาทในการเก็บข้อมูล EA ระยะที่ 1 |
| :--- | :--- | :--- | :--- |
| **1. Motivation Domain** *(ศูนย์กลาง Hexagonion)* | ม่วง (`M`) | `Stakeholder`, `Driver`, `Assessment`, `Goal`, `Outcome`, `Principle`, `Requirement`, `Meaning`, `Value` | เก็บผู้มีส่วนได้ส่วนเสีย, ปัจจัยขับเคลื่อน, เป้าหมาย, ผลลัพธ์, หลักการ EA, ข้อกำหนด/ข้อจำกัด และผลประเมินจุดอ่อน/ความเสี่ยง |
| **2. Strategy Domain** | ส้ม (`S`) | `Resource`, `Capability`, `Value Stream`, `Course of Action` | เก็บแผนยุทธศาสตร์, ขีดความสามารถองค์กร (Capabilities), ห่วงโซ่คุณค่า (Value Streams) และทรัพยากรหลัก |
| **3. Common Domain** *(ใหม่ใน ArchiMate 4)* | เทาอุ่น (`C`) | **Active:** `Role`, `Collaboration`, `Path`<br>**Behavior:** `Service`, `Process`, `Function`, `Event`<br>**Composite:** `Grouping`, `Location` | **หัวใจสำคัญของ v4:** รวมพฤติกรรม (`Service`, `Process`, `Function`, `Event`), `Role`, `Collaboration` และ `Path` เป็นองค์ประกอบกลาง ใช้ข้ามได้ทุกโดเมน (จำแนกความเฉพาะเจาะจงด้วย Specialization) |
| **4. Business Domain** | เหลือง (`B`) | `Business Actor`, `Business Interface`, `Business Object`, `Product` | เก็บโครงสร้างหน่วยงาน/บุคคล/คู่ค้า, ช่องทางติดต่อธุรกิจ, ข้อมูลเชิงธุรกิจ (Conceptual) และผลิตภัณฑ์/บริการองค์กร |
| **5. Application Domain** | น้ำเงิน (`A`) | `Application Component`, `Application Interface`, `Data Object` | เก็บระบบสารสนเทศ/แอปพลิเคชัน, API/GUI Interface และโครงสร้างข้อมูลเชิงตรรกะ (Logical Data) |
| **6. Technology Domain** *(รวม Physical)* | เขียว (`T`) | **Active:** `Node`, `Technology Interface`, `Device`, `System Software`, `Equipment`, `Facility`, `Communication Network`, `Distribution Network`<br>**Passive:** `Artifact`, `Material` | เก็บโครงสร้างพื้นฐาน IT (Server, Cloud, OS, DBMS, Network, Software Artifact) และสินทรัพย์กายภาพ (อาคาร, อุปกรณ์ IoT/OT, วัสดุ) |
| **7. Implementation & Migration Domain** | ชมพู (`I`) | `Work Package`, `Deliverable`, `Plateau` | ใน Phase 1 ใช้ `Plateau` เพื่อระบุสถานะ **Baseline (As-Is)** และโครงการที่กำลังดำเนินการอยู่ (`Work Package` / `Deliverable`) เพื่อเตรียมพร้อมต่อยอด Phase 2 |

> [!IMPORTANT]
> **ข้อกำหนดสำคัญที่เปลี่ยนแปลงจาก ArchiMate 3.2 เป็น ArchiMate 4 (อ้างอิง Appendix E.4):**
> ซอฟต์แวร์ต้อง **ไม่สร้าง Element ที่ถูกยกเลิกแล้ว** ใน ArchiMate 4 (`Business/App/Tech Interaction`, `Constraint`, `Contract`, `Gap`, `Representation`, `Implementation Event` และ `Business/App/Tech Process/Service/Function/Role/Collaboration` แบบแยกชนิด) แต่ต้องแทนที่ด้วย **Generic Element ใน Common Domain** หรือ **Specialization Profile (Chapter 14)** ตามตารางด้านล่าง และรองรับ **Multiplicity บนความสัมพันธ์** (Section 5.6)

### 2.3 ความสัมพันธ์ Junctions, Multiplicity และ Relationship Derivation (Chapter 5 & Appendix B)
1. **Relationships ครบทั้ง 11 ชนิด:**
   - **Structural:** `Composition`, `Aggregation`, `Assignment`, `Realization`
   - **Dependency:** `Serving`, `Access` (รองรับ Access Type: Read / Write / Read-Write), `Influence` (รองรับ Strength `+/-`), `Association` (รองรับ Directed/Undirected)
   - **Dynamic:** `Triggering`, `Flow`
   - **Other:** `Specialization`
2. **Junctions:** รองรับ `And-Junction` และ `Or-Junction` สำหรับเชื่อมต่อความสัมพันธ์ชนิดเดียวกัน (เช่น Process Flow เงื่อนไขเลือกทาง หรือการทำงานร่วมกันของหลาย Function)
3. **Multiplicity (ฟีเจอร์ใหม่ของ ArchiMate 4 — Section 5.6):** ทุกความสัมพันธ์ (ยกเว้นจุดเชื่อม Junction) รองรับการกำหนด Multiplicity ที่ปลายทั้งสองด้าน (`n`, `*`, `n..m`) เช่น `1` Application Component มี `0..*` Data Objects เพื่อใช้วิเคราะห์ภาระพึ่งพาและความเข้มงวดของข้อมูล
4. **Normative Validation & Derivation Engine (Section 5.8 & Appendix B):**
   - ระบบฝัง **Appendix B Normative Relationship Matrix** แบบสมบูรณ์เพื่อตรวจความถูกต้องของความสัมพันธ์ทุกเส้นก่อนบันทึก
   - ระบบมี **Relationship Derivation Engine** คำนวณความสัมพันธ์ทางอ้อมอัตโนมัติ (เช่น `Application Component` → `Assignment` → `Function` → `Realization` → `Service` → `Serving` → `Process` สามารถ Derive เป็น `Application Component` —*Serving*→ `Process`) เพื่อสร้างมุมมองสรุปผู้บริหารและทำ **Impact / Blast-Radius Analysis**

### 2.4 กลไกการปรับแต่งภาษา (Language Customization Mechanisms — Chapter 14)
ซอฟต์แวร์ใช้กลไกมาตรฐานของ ArchiMate 4 Chapter 14 ในการขยายข้อมูลโดยไม่ทำลายความเข้ากันได้ของไฟล์ XML:

#### ก. Standard Predefined Profiles (Typed Attributes — Section 14.1)
รองรับ Data Types มาตรฐานครบทุกชนิด (`String`, `Integer`, `Real`, `Boolean`, `Currency`, `Date`, `URL`, `Structure`, `List`) โดยกำหนด 5 ชุด Profile พื้นฐานในระบบ:

| ชื่อ Profile | เชื่อมกับ Concepts | Attributes หลักที่จัดเก็บ | วัตถุประสงค์ |
| :--- | :--- | :--- | :--- |
| **`ProvenanceProfile`** *(บังคับทุก Concept)* | ทุก Element และ Relationship | `source_docs` (List), `evidence_quote` (String), `togaf_template_ref` (String), `extracted_by` (`human`/`llm-mcp`), `confidence_score` (Real 0–1), `verified_by` (String), `verified_at` (Date), `approval_status` (`staging`/`verified`/`disputed`) | ตรวจสอบย้อนกลับแหล่งที่มาของข้อมูลทุกชิ้นที่ LLM หรือผู้เชี่ยวชาญสร้างขึ้น |
| **`PrincipleProfile`** | `Principle` | `domain` (`Business`/`Data`/`App`/`Tech`), `statement` (String), `rationale` (String), `implications` (String) | รองรับฟิลด์มาตรฐานจาก `TOGAF® Template - Architecture Principles.docx` |
| **`CapabilityAssessmentProfile`** | `Capability`, `Assessment` | `baseline_maturity` (Integer 1–5), `target_maturity` (Integer 1–5), `baseline_performance` (String), `future_aspiration` (String), `capacity_status` (String) | รองรับข้อมูลจาก `TOGAF® Template - Capability Assessment.docx` |
| **`PortfolioHealthNFRProfile`** | `Application Component`, `Node`, `Device`, `System Software`, `Service` | `owner_unit` (String), `lifecycle_status` (`Active`/`Legacy`/`Retiring`/`Planned`), `criticality` (`Tier1`–`Tier4`), `sla_availability` (Real), `rto_hours` (Real), `rpo_hours` (Real), `fixed_cost` (Currency), `variable_cost` (Currency), `tech_debt_score` (Integer 1–5) | เก็บข้อมูลสุขภาพระบบ, ต้นทุน และ NFR สำหรับทำ Heatmap และวิเคราะห์ As-Is |
| **`RiskSecurityComplianceProfile`** | `Assessment`, `Requirement`, `Event`, `Data Object`, `Application Component` | `pdpa_classification` (`Public`/`Internal`/`Confidential`/`Sensitive-PII`), `severity` (Integer 1–5), `likelihood` (Integer 1–5), `compliance_frameworks` (List: `ISO27001`, `NIST-CSF`, `PDPA`, `Cybersecurity-Act`), `mitigation_owner` (String) | รองรับการวิเคราะห์ด้านความมั่นคงปลอดภัยไซเบอร์และกฎหมายคุ้มครองข้อมูลส่วนบุคคล |

#### ข. Standard Concept Specializations (`«stereotype»` — Section 14.2)
เพื่อให้สอดคล้องทั้ง ArchiMate 4, TOGAF 10 และ Risk & Security Overlay ระบบกำหนดชุด Specialization มาตรฐานดังนี้:
- **Common Domain:** `Role` → `«Business Role»`; `Service` → `«Business Service»`, `«Application Service»`, `«Technology Service»`; `Process` → `«Business Process»`, `«Application Process»`, `«Technology Process»`; `Function` → `«Business Function»`, `«Application Function»`, `«Technology Function»`; `Event` → `«Business Event»`, `«Application Event»`, `«Technology Event»`, `«Threat Event»`, `«Loss Event»`
- **Business Domain:** `Business Actor` → `«Organization»`, `«Organizational Unit»`, `«Individual»`, `«Threat Agent»`; `Business Object` → `«Contract»`
- **Application & Technology Domains (TOGAF ABB/SBB):** `Application Component` → `«Logical Application Component»` (ABB), `«Physical Application Component»` (SBB); `Application Interface` → `«GUI»`, `«Application-to-Application Interface»`; `Node` → `«Logical Technology Component»` (ABB), `«Physical Technology Component»` (SBB); `Data Object`/`Artifact`/`Material` → `«Representation»`
- **Motivation & Migration:** `Driver` → `«Metric»`; `Goal` → `«Business Objective»`; `Assessment` → `«Risk»`, `«Vulnerability»`, `«Gap»`; `Principle` → `«Control Objective»`, `«Business Policy»`; `Requirement` → `«Constraint»`, `«Control Measure»`, `«Business Rule»`; `Deliverable` → `«Gap»`; `Work Package` → `«Program»`, `«Project»`; `Grouping` → `«Risk Domain»`, `«Data Store»`

### 2.5 ตัวอย่างโครงสร้าง Canonical ArchiMate 4 XML (Master File Snippet)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<model xmlns="http://www.opengroup.org/xsd/archimate/4.0/"
       identifier="id-model-org-ea-baseline">
  <name xml:lang="th">Enterprise Architecture Baseline — ชื่อองค์กร</name>
  <metadata>
    <schema>ArchiMate 4.0</schema>
    <togafAlignment>TOGAF Standard, 10th Edition</togafAlignment>
  </metadata>

  <elements>
    <!-- Common Domain Behavior + Specialization + Provenance Profile -->
    <element identifier="id-proc-001" xsi:type="Process">
      <name xml:lang="th">กระบวนการอนุมัติจัดซื้อจัดจ้าง</name>
      <profiles>
        <profileRef ref="prof-spec-business-process"/>
        <profileRef ref="prof-provenance">
          <attribute name="togaf_template_ref">Phase B - Process/Event/Control/Product Catalog</attribute>
          <attribute name="source_docs">["SOP-PROC-2026.pdf#p12"]</attribute>
          <attribute name="confidence_score">0.94</attribute>
          <attribute name="approval_status">verified</attribute>
          <attribute name="verified_by">ba.somchai@org.th</attribute>
        </profileRef>
      </profiles>
    </element>

    <!-- Application Component (SBB) + Health/NFR Profile -->
    <element identifier="id-app-001" xsi:type="ApplicationComponent">
      <name xml:lang="th">ระบบ ERP จัดซื้อจัดจ้าง (e-Procurement)</name>
      <profiles>
        <profileRef ref="prof-spec-physical-app-component"/>
        <profileRef ref="prof-portfolio-health">
          <attribute name="lifecycle_status">Active</attribute>
          <attribute name="criticality">Tier1</attribute>
          <attribute name="sla_availability">99.5</attribute>
        </profileRef>
      </profiles>
    </element>

    <!-- Baseline Plateau Aggregating As-Is Architecture -->
    <element identifier="id-plat-baseline" xsi:type="Plateau">
      <name xml:lang="th">Baseline Architecture (As-Is 2026)</name>
    </element>
  </elements>

  <relationships>
    <!-- ArchiMate 4 Serving Relationship with Multiplicity -->
    <relationship identifier="id-rel-001" xsi:type="Serving"
                  source="id-app-001" target="id-proc-001"
                  sourceMultiplicity="1" targetMultiplicity="1..*">
      <name xml:lang="th">รองรับกระบวนการจัดซื้อ</name>
    </relationship>
  </relationships>
</model>
```

---

## ส่วนที่ 3: การเชื่อมโยงแม่แบบเก็บข้อมูล TOGAF® 10 กับ ArchiMate® 4 (Data Collection Mapping Blueprint)

อ้างอิงชุดแม่แบบทั้งหมดในโฟลเดอร์ `TOGAF Standard, 10th Edition Template Deliverables/` ซอฟต์แวร์จะแปลงโครงสร้างเอกสาร Word (`.docx`) และรายการ Artifacts มาตรฐาน ให้เป็น **Digital Intake Templates & Smart Catalogs/Matrices** ที่ผู้เชี่ยวชาญกรอกหรือให้ LLM สกัดข้อมูลเข้าได้โดยตรง โดยยึดหลัก **"Just enough for the purpose"** (ตาม `README.txt`) คือเลือกเปิดใช้เฉพาะ Template ที่จำเป็นต่อขอบเขตองค์กร

### 3.1 ตาราง Mapping แม่แบบ TOGAF 10 ระยะที่ 1 → ArchiMate 4 Concepts

| กลุ่มแม่แบบ / ADM Phase | แม่แบบอ้างอิงใน `TOGAF Standard, 10th Edition Template Deliverables/` | ข้อมูล/ตารางหลักที่ต้องรวบรวม | การแปลงเข้าสู่ ArchiMate® 4 Master File | ผู้เชี่ยวชาญที่รับผิดชอบ |
| :--- | :--- | :--- | :--- | :--- |
| **1. ขอบเขต ทีมงาน และหลักการ**<br>*(Preliminary Phase)* | • `Request for Architecture Work.docx`<br>• `Business Principles, Goals, and Drivers.docx`<br>• `Architecture Principles.docx`<br>• `Organizational Model for Enterprise Architecture.docx`<br>• `Tailored Architecture Framework.docx`<br>• `Architecture Repository.docx` | • Sponsors, Mission, Business Goals, Drivers, Strategic Plans, Time Limits<br>• ตาราง **Architecture Principles** (Business/Data/App/Tech: Name, Statement, Rationale, Implications)<br>• Scope of Organizations, Maturity Assessment, **RACI Matrix**, Constraints Table (Severity/Likelihood/Mitigation)<br>• ขอบเขต Artifacts/Tools/Libraries ที่เลือกใช้ | • `Stakeholder`, `Driver`, `Goal`, `Course of Action`<br>• `Principle` + `PrincipleProfile`<br>• `Business Actor «Organizational Unit»`<br>• `Role` + `Assignment «Responsibilities Assignment»` (RACI)<br>• `Assessment`, `Requirement «Constraint»`<br>• `Grouping` (Repository Libraries) | Executive Sponsor,<br>Chief Enterprise Architect |
| **2. วิสัยทัศน์ ผู้มีส่วนได้ส่วนเสีย และความพร้อม**<br>*(Phase A: Vision)* | • `Architecture Vision.docx`<br>• `Capability Assessment.docx`<br>• `Statement of Architecture Work.docx`<br>• `Communications Plan.docx`<br>• `Architecture Definition.docx` *(ส่วน Baseline)* | • **Stakeholder Map Matrix** (Stakeholders, Concerns, Viewpoints)<br>• Issues/Scenarios, Value Chain & Solution Concept<br>• **Business/IT/Architecture Capability Assessment** (Baseline vs Aspiration, Maturity, Capacity)<br>• **Metrics & KPIs Table**, Communication Matrix | • `Stakeholder`, `Driver`, `Assessment`, `Value Stream`, `Capability` + `CapabilityAssessmentProfile`<br>• `Driver «Metric»`, `Outcome`, `Requirement`<br>• `Plateau` ("Baseline As-Is") เป็น Container หลักของโมเดล | Chief EA,<br>Strategy & Business Leads |
| **3. สถาปัตยกรรมธุรกิจ**<br>*(Phase B: Business)* | • `Architecture Deliverables Phases C and D.docx` *(ตาราง Phase B Artifacts)*<br>• `Architecture Requirements Specification.docx` | • **Catalogs:** Organization/Actor, Driver/Goal/Objective, Role, Business Service/Function, Location, Process/Event/Control/Product, Contract/Measure, Business Capabilities, Value Stream & Stages<br>• **Matrices:** Business Interaction, Actor/Role, Value Stream/Capability, Strategy/Capability, Capability/Organization | • `Business Actor`, `Business Interface`, `Business Object` (`«Contract»`), `Product`<br>• Common Domain: `Role «Business Role»`, `Service «Business Service»`, `Function «Business Function»`, `Process «Business Process»`, `Event «Business Event»`, `Location`, `Collaboration`<br>• `Capability`, `Value Stream`, `Requirement «Control Measure»`<br>• Relationships: `Assignment`, `Serving`, `Flow`, `Triggering`, `Realization`, `Composition` | Business Analyst,<br>Process Owners |
| **4. สถาปัตยกรรมข้อมูล**<br>*(Phase C1: Data)* | • `Architecture Deliverables Phases C and D.docx` *(ตาราง Phase C Data)* | • **Catalog:** Data Entity / Data Component Catalog (พร้อม Data Classification / PDPA)<br>• **Matrices:** Data Entity/Business Function Matrix, Application/Data Matrix (CRUD)<br>• Conceptual/Logical Data, Data Dissemination, Data Security, Data Lifecycle | • `Business Object` (Conceptual) ←*Realization*— `Data Object` (Logical) ←*Realization*— `Artifact` (Physical)<br>• Relationships: `Access` (Read/Write/CRUD + Multiplicity), `Flow`, `Association`<br>• `RiskSecurityComplianceProfile` (PDPA / Sensitivity) | Data Architect,<br>Data Steward / DPO |
| **5. สถาปัตยกรรมแอปพลิเคชัน**<br>*(Phase C2: Application)* | • `Architecture Deliverables Phases C and D.docx` *(ตาราง Phase C App)*<br>• `Architecture Requirements Specification.docx` *(App Service Contracts, Interoperability)* | • **Catalogs:** Application Portfolio Catalog (Owner, Lifecycle, Criticality, Cost, SLA), Interface Catalog (API, Protocol, Format, Auth)<br>• **Matrices:** Application/Organization, Role/Application, Application/Function, Application Interaction | • `Application Component` (`«Logical»`/`«Physical»`) + `PortfolioHealthNFRProfile`<br>• `Application Interface` (`«GUI»`/`«A2A»`), `Service «Application Service»`, `Function «Application Function»`, `Process «Application Process»`<br>• Relationships: `Serving`, `Flow`, `Assignment`, `Realization`, `Composition` | Application / Solution Architect |
| **6. สถาปัตยกรรมเทคโนโลยีและกายภาพ**<br>*(Phase D: Technology)* | • `Architecture Deliverables Phases C and D.docx` *(ตาราง Phase D Tech)* | • **Catalogs:** Technology Standards Catalog, Technology Portfolio Catalog (Compute, OS, Middleware, DB, Cloud, Network, OT/Physical)<br>• **Matrix:** Application/Technology Matrix<br>• Environments & Locations (Prod/DR/Cloud/On-Prem), Platform Decomposition, Network & Communications | • `Node` (`«Logical»`/`«Physical»`), `Device`, `System Software`, `Communication Network`, `Technology Interface`, `Artifact`, `Equipment`, `Facility`, `Distribution Network`, `Material`<br>• Common Domain: `Path`, `Location`, `Service «Technology Service»`, `Function «Technology Function»`<br>• Relationships: `Realization` (`Artifact`/`Node` → `Application Component`), `Serving`, `Assignment`, `Composition` | Infrastructure / Cloud / Network Engineer |
| **7. ข้อกำหนด ความมั่นคงปลอดภัย และธรรมาภิบาล**<br>*(Requirements Mgmt + Security Overlay)* | • `Architecture Requirements Specification.docx`<br>• `Compliance Assessment.docx` *(8 Technical & Security Checklists สำหรับประเมิน Baseline)* | • Requirements Catalog (Success Measures, Business/App Contracts, Interoperability, ITSM, Constraints, Assumptions)<br>• Security Checklists (IAM, Data Protection, Network Security, Risk Register) | • `Requirement` (`«Constraint»`, `«Control Measure»`), `Principle «Control Objective»`, `Assessment` (`«Risk»`, `«Vulnerability»`), `Event «Threat Event»`, `Grouping «Risk Domain»`<br>• `RiskSecurityComplianceProfile` | Security Architect,<br>Compliance / PDPA Officer |

> [!NOTE]
> **แม่แบบ TOGAF 10 สำหรับ Phase 2 และ Phase 3 (รองรับการต่อยอดบนไฟล์ ArchiMate 4 เดิม):**
> `Architecture Roadmap.docx`, `Implementation and Migration Plan.docx`, `Architecture Building Blocks.docx`, `Solution Building Blocks.docx`, `Architecture Contract.docx`, `Implementation Governance Model.docx`, `Change Request.docx`, และ `Requirements Impact Assessment.docx` จะถูกเปิดใช้งานใน Phase 2–3 โดยต่อยอดจาก Baseline Plateau ที่สมบูรณ์แล้วใน Phase 1

---

## ส่วนที่ 4: สถาปัตยกรรมระบบซอฟต์แวร์โดยรวม (High-Level System Architecture)

```mermaid
flowchart TB
    subgraph UX["1. Presentation & Intuitive Role-Based UX Layer"]
        U1["Guided Intake & Smart Import\n(TOGAF 10 Forms + Doc Upload)"]
        U2["Plain-Language Catalogs\n& Cross-Domain Matrices"]
        U3["AI Synthesis & Conflict\nReview Workbench (HITL)"]
        U4["Completeness Dashboard\n& Auto Viewpoint Explorer"]
    end

    subgraph COLLAB["2. Multi-Expert Collaboration & Workflow Layer"]
        C1["Role-Based Workspace\n& RBAC per Domain"]
        C2["Staging & Approval Gate\n(Draft → Review → Commit)"]
        C3["Smart Questionnaire &\nSME Assignment Tracker"]
    end

    subgraph MCP["3. MyEA MCP Server & LLM Synthesis Layer"]
        M1["MCP Resources\n(Scoped Subgraphs & Schema)"]
        M2["MCP Tools\n(Extract, Validate, Resolve, Audit)"]
        M3["MCP Prompts\n(6 Domain Expert Personas)"]
        M4["LLM Gateway\n(Private/Local or Cloud LLM\n+ PII Redaction)"]
    end

    subgraph CORE["4. ArchiMate 4 Core Engine"]
        E1["ArchiMate 4 XML\nParser & Atomic Writer"]
        E2["Appendix B Metamodel\n& Multiplicity Validator"]
        E3["Entity Resolution &\nConflict Detector"]
        E4["Derivation, Completeness\n& Impact Engine"]
        E5["Template-to-ArchiMate\nBi-Directional Mapper"]
    end

    subgraph STORE["5. Storage & Integration Layer"]
        S1[("Master ArchiMate 4 XML\n+ Git Version History\n(Single Source of Truth)")]
        S2[("Derived Local Index\nGraph / SQLite FTS / Vector")]
        S3[("Staging & Evidence Store\n(Docs, Drafts, Audit Logs)")]
        S4["Import/Export Connectors\n(Archi XML, DOCX, XLSX,\nCMDB, OpenAPI, SQL)"]
    end

    UX --> COLLAB
    UX <--> MCP
    COLLAB --> CORE
    MCP <--> M4
    MCP --> CORE
    CORE --> S1
    CORE <--> S2
    COLLAB <--> S3
    CORE <--> S4
    S1 -.->|"Deterministic Rebuild"| S2
```

---

## ส่วนที่ 5: การออกแบบระบบทำงานร่วมกับ LLM ผ่าน MCP (LLM + MCP Synthesis Architecture)

เนื่องจากข้อมูล EA ขององค์กรมีปริมาณมาก ซับซ้อน และกระจายอยู่ในมือผู้เชี่ยวชาญหลายสาย การใช้ LLM ทั่วไปแบบอัปโหลดไฟล์ตรงๆ มักเจอปัญหา Context Window เต็ม, Hallucination สร้างความสัมพันธ์ผิดมาตรฐาน, ชื่อเอนทิตีซ้ำซ้อน และเขียนทับข้อมูลเดิมโดยไม่รู้ตัว ระบบจึงออกแบบ **MyEA MCP Server** ด้วยสถาปัตยกรรมแบบ **Guardrailed & Staging-First**

### 5.1 หลักการออกแบบสำคัญของ MyEA MCP Server
1. **Staging-First, Never Direct Blind Write:** LLM สามารถเสนอการสร้าง/แก้ไข Element และ Relationship ได้เฉพาะใน **Staging Area** เท่านั้น พร้อมต้องแนบ `evidence_quote`, `source_doc` และ `confidence_score` ทุกครั้ง การเขียนลงไฟล์ ArchiMate 4 หลักต้องผ่านการกดยืนยันจากผู้เชี่ยวชาญ (Human-in-the-Loop) หรือ Automated Policy Gate ที่กำหนดไว้
2. **Deterministic Metamodel Guardrails:** ทุกคำสั่ง `propose_element` และ `propose_relationship` ที่ LLM เรียกผ่าน MCP จะถูกตรวจสอบทันทีด้วย **Appendix B Validator** หาก LLM เสนอความสัมพันธ์ที่ผิดกฎ ArchiMate 4 (หรือใช้ Element เก่าของ v3.2 ที่ถูกตัดออกแล้ว) MCP Server จะปฏิเสธพร้อมส่ง Error Hint แนะนำรูปแบบที่ถูกต้องตาม ArchiMate 4 กลับให้ LLM แก้ไขตัวเอง (Self-Correction Loop)
3. **Context Window Optimization สำหรับองค์กรขนาดใหญ่:** LLM จะไม่โหลดไฟล์ ArchiMate XML ทั้งก้อนเข้า Prompt แต่จะดึงข้อมูลผ่าน MCP แบบ **Scoped Retrieval**:
   - **Domain Slice:** ดึงเฉพาะ Element ในโดเมนที่กำลังทำงาน
   - **k-Hop Subgraph Traversal:** ดึงเฉพาะโหนดรอบข้างที่เชื่อมโยงกับระบบ/กระบวนการที่กำลังวิเคราะห์ (เช่น 2-hop neighborhood)
   - **Semantic Similarity Search:** ค้นหา Element ที่มีชื่อหรือความหมายใกล้เคียงก่อนเสนอสร้างใหม่ เพื่อป้องกันข้อมูลซ้ำ (Deduplication)
4. **LLM-Agnostic & Open MCP Standard:** เชื่อมต่อได้ทั้งจาก **Built-in Web AI Co-pilot** ภายในซอฟต์แวร์ และจาก **External MCP Clients** (เช่น Claude Desktop, Cursor, Antigravity, Enterprise Internal AI Agent) โดยใช้สิทธิ์ RBAC เดียวกัน

### 5.2 ข้อกำหนด MCP Resources (การเปิดบริบทข้อมูลแบบ Read-Only)

| Resource URI | ข้อมูลที่ส่งกลับให้ LLM | วัตถุประสงค์การใช้งาน |
| :--- | :--- | :--- |
| `archimate://model/overview` | สรุปภาพรวมโมเดล: จำนวน Elements/Relationships แยกราย Domain, คะแนนความสมบูรณ์ (Completeness Score), รายการ Plateaus | ให้ LLM เข้าใจบริบทและสถานะปัจจุบันของ EA องค์กรโดยใช้ Token น้อยที่สุด |
| `archimate://model/domain/{domain}` | รายการ Elements, Specializations และความสัมพันธ์ภายในโดเมนที่ระบุ (`motivation`, `strategy`, `common`, `business`, `application`, `technology`, `implementation`) | ใช้เมื่อผู้เชี่ยวชาญเฉพาะด้านต้องการสังเคราะห์ข้อมูลในโดเมนของตน |
| `archimate://model/element/{id}/neighborhood?hops=2` | รายละเอียด Element พร้อม Profile Attributes, Evidence Citations และความสัมพันธ์เชื่อมโยงรอบข้างระยะ `k` hops | ใช้ตรวจสอบผลกระทบ, ตรวจความขัดแย้ง และเติมเต็มความสัมพันธ์ข้ามโดเมน |
| `archimate://model/partition/{partition_id}` | ขอบเขตและ Elements เฉพาะ Architecture Partition ที่แบ่งไว้ (ตาม `TOGAF10/ArchContent/4. Architecture Partitioning`) เช่น แยกตามสายธุรกิจหรือหน่วยงาน | ช่วยให้ทีมหลายสายและ LLM ทำงานสังเคราะห์คู่ขนานในองค์กรขนาดใหญ่ได้โดยไม่ชนกัน |
| `archimate://schema/archimate4-rules` | กฎ ArchiMate 4 Metamodel, รายการ Concrete Elements, Specializations ที่องค์กรเปิดใช้ และกฎ Appendix B | ป้องกัน LLM สับสนระหว่าง ArchiMate 3.2 กับ 4.0 |
| `togaf://adm/phase/{phase_id}` | ขั้นตอนมาตรฐาน, Inputs/Outputs และชุดเทคนิค ADM (`TOGAF10/ADMTechnique/`) ของเฟส ADM ปัจจุบัน | กำกับ LLM Co-pilot ให้เดินตามขั้นตอนมาตรฐาน TOGAF 10 ADM อย่างเป็นระบบ |
| `archimate://templates/togaf10/{template_id}` | โครงสร้างฟิลด์, ตาราง และคำนิยามของแม่แบบเก็บข้อมูล TOGAF 10 ที่เลือกใช้ | ใช้กำกับ LLM ให้สกัดข้อมูลจากเอกสารดิบได้ครบทุกช่องตามแม่แบบ |
| `archimate://staging/pending` | รายการ Draft Changesets ที่รออนุมัติ, รายการความขัดแย้ง (Conflicts) และรายการข้อมูลที่ยังขาด (Missing Links) | ให้ Chief EA หรือ Reconciler Agent ช่วยวิเคราะห์และปิดช่องว่าง |

### 5.3 ข้อกำหนด MCP Tools (ชุดเครื่องมือแบบ Deterministic)

| หมวดหมู่ | ชื่อ MCP Tool | พารามิเตอร์หลัก (Inputs) | การทำงานและ Guardrails (Outputs) |
| :--- | :--- | :--- | :--- |
| **1. Ingestion & Extraction** | `ingest_source_document` | `file_path`, `doc_type`, `domain_hint`, `owner_role` | แยกข้อความ/ตารางจาก PDF, DOCX, XLSX, CSV, OpenAPI, SQL พร้อมสร้าง Chunk Index และเลข Citation (`doc_id#page/row`) |
| | `parse_togaf_template_input` | `template_id`, `structured_payload` | แปลงข้อมูลจาก Smart Form / Excel ที่กรอกตามแม่แบบ TOGAF 10 ให้พร้อมสกัดเป็น ArchiMate 4 |
| **2. Entity Resolution & Reconciliation** | `search_existing_elements` | `query`, `domain?`, `element_type?`, `top_k` | ค้นหาแบบ Hybrid (Keyword + Semantic) เพื่อหาเอนทิตีเดิมที่อาจเป็นตัวเดียวกันก่อนสร้างใหม่ (เช่น "ระบบบัญชี SAP" vs "SAP ERP") |
| | `detect_duplicates_and_conflicts` | `staging_batch_id` | ตรวจจับชื่อพ้อง (Synonyms) และข้อมูลที่ขัดแย้งกันระหว่างเอกสาร/ผู้เชี่ยวชาญ (เช่น ฝ่ายธุรกิจบอกระบบ A เลิกใช้แล้ว แต่ฝ่าย IT บอกยัง Active) พร้อมสร้าง Conflict Ticket |
| | `propose_entity_merge` | `source_ids[]`, `canonical_id`, `rationale` | เสนอรวมเอนทิตีซ้ำพร้อมโอนย้ายความสัมพันธ์และ Evidence ทั้งหมดไปรวมไว้ที่ตัวหลัก (รอการอนุมัติ) |
| **3. Guardrailed Staging & Commit** | `propose_element` | `type`, `name`, `specialization?`, `profiles`, `evidence_refs[]`, `confidence` | ตรวจว่าเป็น ArchiMate 4 Concrete Element ที่ถูกต้อง + ตรวจ Profile Attribute Types → บันทึกลง Staging Queue (ส่งกลับ `staging_id` หรือ Validation Error) |
| | `propose_relationship` | `rel_type`, `source_id`, `target_id`, `source_mult?`, `target_mult?`, `access_type?`, `evidence_refs[]` | **ตรวจ Appendix B Normative Matrix + Multiplicity Syntax** ทันที หากผิดกฎส่งคืนรายชื่อ Relationship Types ที่อนุญาตระหว่างคู่นี้ให้ LLM แก้ไข |
| | `commit_approved_changeset` | `changeset_id`, `approver_id`, `commit_message` | *(เรียกได้เฉพาะหลังผ่าน Human Approval Gate)* ตรวจความสอดคล้องทั้งชุด → เขียนแบบ Atomic ลง Master ArchiMate 4 XML → สร้าง Git Commit → อัปเดต Local Index |
| **4. Completeness, ADM Techniques & Analysis** | `run_adm_technique` | `technique` (`principles_check`, `stakeholder_power_grid`, `btep_readiness`, `risk_assessment`, `interoperability_audit`, `pattern_match`), `scope` | รันการวิเคราะห์ตามเทคนิคมาตรฐานใน `TOGAF10/ADMTechnique/` บนข้อมูลในโมเดล เช่น ประเมินความเสี่ยงเบื้องต้น/คงเหลือ, ตรวจ Interoperability ข้ามระบบ หรือจัดกลุ่ม Stakeholder Power Grid |
| | `run_completeness_audit` | `scope_domain?`, `adm_phase?`, `quality_gate_profile` | รันกฎตรวจสอบความสมบูรณ์ครบทุกมิติ: Orphan Elements, Missing Cross-Domain Links, Uncited Elements, Unresolved Conflicts → คืน Score Card และรายการจุดขาด |
| | `generate_sme_followup_questions` | `audit_report_id`, `target_role` | วิเคราะห์จุดที่ข้อมูลขาดหรือขัดแย้ง แล้วสร้างชุดคำถามภาษาง่าย (Plain Thai) ที่เจาะจงสำหรับส่งให้ผู้เชี่ยวชาญแต่ละฝ่ายตอบ |
| | `derive_relationships_and_impact` | `element_id`, `direction`, `max_depth` | ใช้กฎ **ArchiMate 4 Section 5.8 Derivation** คำนวณความสัมพันธ์ทางอ้อมและวิเคราะห์ Blast Radius ข้ามโดเมน |
| **5. View & Export** | `generate_viewpoint_projection` | `viewpoint_id`, `plateau_id`, `heatmap_attr?` | สร้างนิยาม View (Layout + Filter ตาม Appendix C Viewpoints) เช่น Layered, Capability Map, Application Cooperation |
| | `export_deliverables` | `format` (`archimate4_xml`, `togaf_docx`, `excel_catalogs`, `asis_markdown`) | ส่งออกไฟล์ ArchiMate 4 มาตรฐาน หรือสร้างเอกสารแม่แบบ TOGAF 10 / รายงาน As-Is จากข้อมูลใน Master File |

### 5.4 ชุด MCP Prompts สำหรับผู้เชี่ยวชาญหลายด้าน (Multi-Expert Synthesis Personas)
ซอฟต์แวร์จัดเตรียม **MCP Prompt Templates** เฉพาะทาง 6 บทบาท เพื่อให้ LLM ทำหน้าที่เป็น Co-pilot ร่วมสังเคราะห์ข้อมูลกับผู้เชี่ยวชาญแต่ละด้านได้อย่างแม่นยำ:

1. **`prompt_strategy_motivation_synthesizer` (สำหรับผู้บริหาร / ฝ่ายกลยุทธ์):** สกัด `Stakeholder`, `Driver`, `Goal`, `Outcome`, `Principle`, `Capability`, `Value Stream` จากแผนยุทธศาสตร์องค์กร และช่วยสัมภาษณ์ประเมิน Capability Maturity
2. **`prompt_business_analyst_synthesizer` (สำหรับ Business Analyst / Process Owner):** สกัด `Business Actor`, `Role «Business Role»`, `Process «Business Process»`, `Service «Business Service»`, `Business Object`, `Product` จากคู่มือ SOP และผังองค์กร พร้อมจับคู่ Actor/Role และ Value Stream/Capability
3. **`prompt_app_data_synthesizer` (สำหรับ Application & Data Architect):** สกัด `Application Component`, `Application Interface`, `Data Object`, `Access` (CRUD) และ `Flow` จาก Application Inventory, OpenAPI/Swagger, ER Diagram และเอกสาร Integration
4. **`prompt_tech_physical_synthesizer` (สำหรับ Infrastructure / Cloud / OT Engineer):** สกัด `Node`, `Device`, `System Software`, `Communication Network`, `Facility`, `Equipment`, `Artifact` และ `Path` จาก CMDB, Cloud IaC (Terraform/K8s) และ Network Diagram พร้อมเชื่อมโยง Application-to-Technology
5. **`prompt_security_compliance_synthesizer` (สำหรับ Security / PDPA Officer):** สกัด `Assessment «Risk»/«Vulnerability»`, `Event «Threat Event»`, `Principle «Control Objective»`, `Requirement «Control Measure»` และจัดชั้นความลับข้อมูล PDPA บน `Data Object` และ `Application Component`
6. **`prompt_chief_ea_reconciler` (สำหรับ Chief Enterprise Architect):** ตรวจสอบภาพรวมข้ามโดเมน (Cross-Domain Traceability), เสนอทางออกสำหรับข้อขัดแย้งระหว่างฝ่าย, จัดการ Entity Deduplication และสรุปแผนการเก็บข้อมูลรอบถัดไปจนครบ Definition of Done

### 5.5 ลำดับการทำงานร่วมกันระหว่างผู้เชี่ยวชาญ, LLM และ MCP Server (Sequence Flow)

```mermaid
sequenceDiagram
    actor SME as ผู้เชี่ยวชาญเฉพาะด้าน (SME)
    participant UI as MyEA Web UI
    participant LLM as LLM Co-pilot
    participant MCP as MyEA MCP Server
    participant Core as ArchiMate 4 Core Engine
    participant XML as Master ArchiMate 4 XML

    SME->>UI: 1. อัปโหลดเอกสาร (SOP/CMDB/Excel) หรือกรอก Smart Form
    UI->>MCP: 2. เรียก ingest_source_document + เลือก Domain Prompt
    MCP->>LLM: 3. ส่งเนื้อหาเอกสาร + Scoped Context (จาก Resources)
    LLM->>MCP: 4. เรียก search_existing_elements (ตรวจซ้ำก่อนสร้าง)
    MCP-->>LLM: คืนรายการ Element เดิมที่คล้ายกัน
    LLM->>MCP: 5. เรียก propose_element / propose_relationship (แนบ Evidence)
    MCP->>Core: 6. ตรวจสอบกฎ ArchiMate 4 (Appendix B + Multiplicity + Profile)
    alt ผิดกฎ ArchiMate 4
        Core-->>MCP: Validation Error + กฎที่ถูกต้อง
        MCP-->>LLM: ส่ง Error Hint ให้ LLM แก้ไขอัตโนมัติ (Self-Correction)
    else ถูกต้องตามมาตรฐาน
        Core-->>MCP: บันทึกลง Staging Queue + ตรวจ Conflicts
        MCP-->>UI: แสดง Draft Changeset พร้อม Evidence Citation & Diff
    end
    SME->>UI: 7. รีวิว แก้ไข และกด Approve (Human-in-the-Loop)
    UI->>MCP: 8. เรียก commit_approved_changeset
    MCP->>Core: 9. Atomic Patch + Git Commit + Refresh Local Index
    Core->>XML: บันทึกไฟล์ ArchiMate 4 Master File
    Core-->>UI: อัปเดต Completeness Score & Auto-Generated Views
```

---

## ส่วนที่ 6: การออกแบบประสบการณ์ผู้ใช้ให้เข้าใจง่าย (Intuitive UX/UI & Multi-Expert Collaboration)

เพื่อแก้ปัญหาที่ผู้เชี่ยวชาญแต่ละด้านไม่รู้จักภาษา ArchiMate ซอฟต์แวร์ใช้แนวคิด **Progressive Disclosure (เปิดเผยความซับซ้อนตามระดับผู้ใช้)** แบ่งอินเทอร์เฟซเป็น 3 ระดับ โดยทั้งหมดอ่านและเขียนอยู่บนไฟล์ ArchiMate 4 เดียวกัน:

### 6.1 การแบ่งระดับประสบการณ์ผู้ใช้ (3-Tier Progressive UX)

| ระดับผู้ใช้ | กลุ่มเป้าหมาย | สิ่งที่ผู้ใช้เห็นและโต้ตอบ (No-Jargon vs Expert) | การแปลงเป็น ArchiMate 4 เบื้องหลัง |
| :--- | :--- | :--- | :--- |
| **Tier 1: Guided Intake & Conversational Mode** | ผู้บริหาร, Process Owner, เจ้าของระบบ, ฝ่ายกฎหมาย/PDPA | • **ฟอร์มคำถามภาษาง่าย** ตามแม่แบบ TOGAF 10 (ไม่มีศัพท์เทคนิค ArchiMate)<br>• **AI Interview Chat:** ตอบคำถามเป็นภาษาไทยธรรมชาติ หรืออัปโหลดไฟล์ Word/PDF/Excel ให้ AI ช่วยกรอกฟอร์มให้<br>• **One-Click Fact Check:** กด "ถูกต้อง / แก้ไข / ไม่ใช่" บนการ์ดสรุปข้อมูลที่ AI สกัดมา | ระบบและ MCP แปลงคำตอบเป็น Elements, Specializations, Relationships และ Provenance Attributes อัตโนมัติ |
| **Tier 2: Smart Catalogs, Matrices & Viewpoints** | Business Analyst, Data / App / Tech / Security Architect | • **Smart Catalog Grid (คล้าย Excel/Airtable):** กรอง ค้นหา แก้ไขข้อมูลเป็นชุด (Bulk Edit) พร้อมสีเตือนช่องที่ยังขาด<br>• **Interactive Cross-Domain Matrix:** ตารางติ๊กจับคู่ความสัมพันธ์ (เช่น App vs Data CRUD, App vs Tech, Actor vs Role) พร้อม AI Auto-Suggest<br>• **Auto-Generated Viewpoint Gallery:** ดูแผนภาพมาตรฐานที่สร้างให้อัตโนมัติพร้อมสลับ Heatmap (Cost, Tech Debt, Criticality, PDPA Risk) | ทุกแถวใน Catalog = Element; ทุกช่องใน Matrix = Relationship (ตรวจสอบ Appendix B แบบ Real-time) |
| **Tier 3: Chief EA Workbench & Model Inspector** | Chief Enterprise Architect, Lead EA Modeler | • **Interactive ArchiMate 4 Graph Canvas** (แสดงสัญลักษณ์มาตรฐาน ArchiMate 4 ครบทุกโดเมน, Multiplicity, Nesting)<br>• **Conflict Resolution & Diff Console** (เปรียบเทียบข้อมูลขัดแย้งข้ามฝ่าย + Git History)<br>• **Schema / Appendix B Audit Console & Raw XML Inspector** | ควบคุม Master ArchiMate 4 XML, Tailoring Profiles/Specializations และอนุมัติ Baseline Freeze |

### 6.2 หน้าจอและฟีเจอร์หลักของซอฟต์แวร์ในระยะที่ 1 (5 Core Screens)
1. **Project Setup & Tailoring Wizard:** เลือกขอบเขตองค์กร, เปิด/ปิดชุดแม่แบบ TOGAF 10 และ ArchiMate 4 Profiles ที่ต้องการใช้ ("Just enough for the purpose") และกำหนดทีมผู้เชี่ยวชาญแต่ละโดเมน
2. **Smart Import & AI Interview Hub:** พื้นที่ลากวางไฟล์เอกสาร/ตาราง/ไดอะแกรมเดิม หรือเปิดโหมดสนทนาให้ AI สัมภาษณ์เก็บข้อมูลทีละประเด็น โดยแสดงความคืบหน้าแบบ Checklist
3. **Synthesis & Conflict Review Workbench (HITL Center):**
   - แสดงการ์ดข้อเสนอจาก AI แบ่งเป็น 3 แท็บ: **New Proposals (เสนอใหม่)**, **Potential Duplicates (สงสัยซ้ำซ้อน)**, และ **Cross-Domain Conflicts (ข้อมูลขัดแย้งกัน)**
   - เมื่อคลิกที่รายการใด ระบบจะเปิด **Side-by-Side Evidence Viewer** ไฮไลต์ประโยค/แถวในเอกสารต้นทางที่ AI อ้างอิง เพื่อให้ผู้เชี่ยวชาญตรวจสอบและอนุมัติได้ภายในไม่กี่วินาที
4. **Completeness Dashboard & Targeted Follow-up Queue:**
   - แสดงเกจวัดความสมบูรณ์รายโดเมน (Motivation, Strategy, Business, Data, Application, Technology, Security) และคะแนน Cross-Domain Traceability
   - ปุ่ม **"สร้างชุดคำถามเก็บข้อมูลเพิ่มเติม"**: ระบบใช้ MCP สร้างรายการคำถามเฉพาะเจาะจง (เช่น *"ระบบ Billing Core ยังไม่มีข้อมูลว่าติดตั้งอยู่บน Server/Cloud ใด และเข้าถึงข้อมูลลูกค้าส่วนไหนบ้าง"*) แล้วส่งมอบหมาย (Assign) ให้ผู้เชี่ยวชาญที่เกี่ยวข้องตอบผ่านลิงก์ฟอร์มสั้นๆ
5. **Auto-Generated Viewpoint & Visual Explorer (อ้างอิง Chapter 13 & Appendix C):**
   - สร้างมุมมองอัตโนมัติจากไฟล์ ArchiMate 4 โดยไม่ต้องวาดมือใหม่ทุกครั้ง ครอบคลุมมุมมองหลักใน Phase 1:
     - *Motivation & Strategy:* Stakeholder View, Motivation View, Capability Map View, Value Stream View
     - *Business:* Organization View, Business Process Cooperation View, Product View
     - *Application & Data:* Application Structure View, Application Usage View, Application Cooperation View, Information Structure View
     - *Technology & Cross-Domain:* Technology View, Technology Usage View, Physical View, **Layered Overview View** (ภาพรวมเชื่อมทุกโดเมนในหน้าเดียว)

---

## ส่วนที่ 7: ขั้นตอนการจัดทำ EA ตามมาตรฐาน TOGAF® 10 ADM, ADM Techniques และเกณฑ์ความสมบูรณ์

ซอฟต์แวร์ใช้กระบวนการ **TOGAF® 10 Architecture Development Method (ADM)** ร่วมกับชุดเทคนิคมาตรฐานในโฟลเดอร์ `TOGAF10/ADMTechnique/` และเอกสารประกอบในโฟลเดอร์ `TOGAF10/` เป็น **แกนหลักของ Workflow Engine** เพื่อให้การจัดทำ EA ขององค์กรมีความเป็นระบบ ตรวจสอบได้ และทำซ้ำ (Iterative) ได้จริง

### 7.1 การประยุกต์ใช้ ADM Iteration Cycles และ Architecture Partitioning ในระยะที่ 1
อ้างอิงเอกสาร `TOGAF10/ADMTechnique/2. Applying Iteration to the ADM` และ `TOGAF10/ArchContent/3–4` (Architecture Landscape & Partitioning):
1. **การแบ่งรอบการทำงาน (ADM Iteration Cycles):**
   - **รอบที่ 1 — Architecture Capability Iteration (Preliminary ↔ Phase A):** ตั้งค่าขอบเขตองค์กร, ทีม EA, Architecture Principles, Stakeholder Map, Capability/Readiness Assessment และ Architecture Vision
   - **รอบที่ 2 — Architecture Development Iteration แบบ Baseline-First (Phase B ↔ Phase C1 Data ↔ Phase C2 App ↔ Phase D Tech):** เก็บข้อมูลและสังเคราะห์สถาปัตยกรรมปัจจุบัน (Baseline Architecture) วนรอบเชื่อมโยงข้ามโดเมนจนครบถ้วนสอดคล้องกัน *(สำหรับ Software Phase 1 จะหยุดที่ Baseline Freeze & Certification ส่วน Target/Gap จะต่อยอดใน Software Phase 2)*
   - **Requirements Management (ศูนย์กลาง ADM):** ทำงานคู่ขนานตลอดทุกเฟสเพื่อบันทึกข้อกำหนด ข้อจำกัด และผลกระทบจากการเปลี่ยนแปลง
2. **การแบ่งขอบเขตสำหรับองค์กรขนาดใหญ่ (Architecture Partitioning & Landscape Levels):**
   - รองรับการแบ่งโมเดลเป็น **Partitions** (เช่น ตามสายธุรกิจ, กลุ่ม Capability, หรือหน่วยงาน) และจำแนกระดับความละเอียดตาม **Architecture Landscape** 3 ระดับ (**Strategic**, **Segment**, **Capability**) เพื่อให้ผู้เชี่ยวชาญหลายทีมและ LLM MCP ทำงานสังเคราะห์ข้อมูลคู่ขนานกันแล้วผสาน (Integrate) เข้าสู่ไฟล์ ArchiMate 4 Master File เดียวกันได้โดยไม่ชนกัน

```mermaid
flowchart TD
    subgraph RM["Requirements Management (ศูนย์กลางควบคุมตลอดทุกเฟส)"]
        REQ["Requirements Catalog & Impact Tracker\n(เก็บ ข้อกำหนด, ข้อจำกัด, Assumptions ต่อเนื่อง)"]
    end

    subgraph ITER1["Iteration 1: Architecture Capability Cycle"]
        PRE["Preliminary Phase (6 Steps)\nขอบเขต, ทีม EA/RACI, Principles, Tailoring, Tools"]
        PHA["Phase A: Architecture Vision (11 Steps)\nStakeholders, Goals/Drivers, Capability & BTEP Readiness,\nInitial Risk, Vision, Statement of Architecture Work"]
        PRE <--> PHA
    end

    subgraph ITER2["Iteration 2: Architecture Development Cycle (Baseline-First ใน Software Phase 1)"]
        PHB["Phase B: Business Architecture\n(Steps 1, 2, 6–9 Baseline)"]
        PHC1["Phase C1: Data Architecture\n(Steps 1, 2, 6–9 Baseline)"]
        PHC2["Phase C2: Application Architecture\n(Steps 1, 2, 6–9 Baseline)"]
        PHD["Phase D: Technology Architecture\n(Steps 1, 2, 6–9 Baseline)"]
        PHB <--> PHC1
        PHC1 <--> PHC2
        PHC2 <--> PHD
        PHB <--> PHC2
    end

    subgraph SYNTH["LLM + MCP Synthesis & HITL Audit Loop"]
        MCP_S["สกัดจากเอกสาร/TOGAF Templates → Staging\nEntity Resolution + Conflict Detection + Appendix B Check"]
        GATE{"ผ่าน 5 Quality Gates\nความสมบูรณ์หรือไม่?"}
        ASK["MCP สร้าง Targeted Follow-up Questions\nส่งให้ SME ตอบเพิ่มเติม"]
        CERT["Baseline Freeze & Certification\nCertified ArchiMate 4 File + TOGAF 10 Deliverables"]
    end

    PHA --> PHB
    ITER2 <--> MCP_S
    ITER1 <--> REQ
    ITER2 <--> REQ
    MCP_S --> GATE
    GATE -->|"ยังไม่ครบ"| ASK --> ITER2
    GATE -->|"ผ่านครบทุกเกณฑ์"| CERT
```

### 7.2 รายละเอียด Workflow ตามเฟส ADM สำหรับ Software Phase 1 (อ้างอิง `TOGAF10/EADeveopment/`)

| เฟส ADM | ขั้นตอนมาตรฐาน TOGAF 10 ADM ที่รองรับใน Software Phase 1 | ADM Techniques (`TOGAF10/ADMTechnique/`) ที่ซอฟต์แวร์เรียกใช้ | บทบาทของ LLM + MCP & ผลลัพธ์ลง ArchiMate 4 File |
| :--- | :--- | :--- | :--- |
| **Preliminary Phase**<br>*(6 Steps)* | 1. Scope Enterprise Organizations Impacted<br>2. Confirm Governance & Support Frameworks<br>3. Define & Establish EA Team & Organization (RACI)<br>4. Identify & Establish Architecture Principles<br>5. Tailor TOGAF Framework & Templates<br>6. Develop Strategy & Plan for Tools & Techniques | • **Architecture Principles** (ตรวจคุณภาพ 5 ประการของ Principle: Understandable, Robust, Complete, Consistent, Stable)<br>• **Architecture Partitioning** (แบ่ง Partition ขององค์กร) | • Wizard ตั้งค่า Project + เลือกแม่แบบ TOGAF 10 ที่จำเป็น<br>• MCP ช่วยสกัด Draft Principles จากนโยบายองค์กรลง `Principle` + `PrincipleProfile` และสร้างโครงสร้าง `Business Actor` / `Role` (RACI) |
| **Phase A: Architecture Vision**<br>*(11 Steps)* | 1. Establish Architecture Project<br>2. Identify Stakeholders, Concerns & Requirements<br>3. Confirm Business Goals, Drivers & Constraints<br>4. Evaluate Capabilities (Business/IT/EA)<br>5. Assess Readiness for Business Transformation<br>6. Define Scope & 7. Confirm Principles<br>8. Develop Architecture Vision & 9. Value Propositions/KPIs<br>10. Identify Transformation Risks & Mitigation<br>11. Develop Statement of Architecture Work & Approval | • **Stakeholder Management** (Power/Interest Grid & Engagement Approach)<br>• **Business Transformation Readiness Assessment (BTEP)**<br>• **Risk Management** (Classification & Initial Risk Assessment)<br>• **Architecture Principles** | • MCP สกัด `Stakeholder`, `Driver`, `Goal`, `Outcome`, `Capability`, `Value Stream`, `Assessment «Risk»` จากแผนยุทธศาสตร์<br>• สร้าง `Plateau` ("Baseline As-Is") และจับคู่ Stakeholder → Viewpoints ที่ต้องแสดงผล |
| **Phase B: Business Architecture**<br>*(Baseline-First: Steps 1, 2, 6, 7, 8, 9)* | • **Step 1:** Select Reference Models, Viewpoints & Tools<br>• **Step 2:** Develop Baseline Business Architecture Description (Catalogs, Matrices, Diagrams)<br>• **Step 6:** Resolve Impacts Across Architecture Landscape<br>• **Step 7–9:** Conduct Formal Stakeholder Review, Finalize & Update Architecture Definition *(Steps 3–5 Target/Gap/Candidate Roadmap ต่อยอดใน Phase 2)* | • **Stakeholder Management** (รีวิวตาม Viewpoint)<br>• **Architecture Patterns** (อ้างอิง Reference Patterns)<br>• **Interoperability Requirements** (Business/Org Operating Model) | • MCP สกัด `Business Actor`, `Role`, `Process`, `Function`, `Service`, `Event`, `Business Object`, `Product`, `Location` จาก SOP/ผังองค์กร/แบบฟอร์ม Phase B<br>• ตรวจความเชื่อมโยง Actor/Role, Value Stream/Capability และส่งให้ BA/Process Owner รีวิว |
| **Phase C1: Data Architecture**<br>*(Baseline-First: Steps 1, 2, 6–9)* | • **Step 1:** Select Reference Data Models & Viewpoints<br>• **Step 2:** Develop Baseline Data Architecture (Data Catalog, Data/Function & App/Data Matrices)<br>• **Step 6–9:** Resolve Impacts, Stakeholder Review, Finalize & Update Document | • **Interoperability Requirements** (Information Interoperability & Data Exchange)<br>• **Risk Management** (Data Security / PDPA Classification) | • MCP สกัด `Data Object` และ `Access` (CRUD + Multiplicity) จาก ER/SQL/Data Catalog พร้อมเชื่อม `Realization` ไปยัง `Business Object`<br>• ตรวจ Orphan Data Entities ที่ไม่มีระบบสร้างหรือใช้งาน |
| **Phase C2: Application Architecture**<br>*(Baseline-First: Steps 1, 2, 6–9)* | • **Step 1:** Select Reference Models & Viewpoints<br>• **Step 2:** Develop Baseline Application Architecture (App Portfolio, Interface Catalog, App Matrices)<br>• **Step 6–9:** Resolve Impacts, Stakeholder Review, Finalize & Update Document | • **Interoperability Requirements** (Application Interfaces & Service Contracts)<br>• **Architecture Patterns** (ตรวจจับ Pattern เช่น Monolith/API/Event-driven)<br>• **Risk Management** (Tech Debt / Criticality) | • MCP สกัด `Application Component` (`«Logical»`/`«Physical»`), `Application Interface`, `Service`, `Flow` จาก Inventory/OpenAPI<br>• ตรวจ Duplicate Apps และเชื่อม `Serving` ไปยัง Business Processes |
| **Phase D: Technology Architecture**<br>*(Baseline-First: Steps 1, 2, 6–9)* | • **Step 1:** Select Reference Models & Viewpoints<br>• **Step 2:** Develop Baseline Technology Architecture (Tech Standards & Portfolio, App/Tech Matrix, Network/Environments)<br>• **Step 6–9:** Resolve Impacts, Stakeholder Review, Finalize & Update Document | • **Interoperability Requirements** (Technical/Protocol Interoperability)<br>• **Architecture Patterns** (Cloud/On-Prem/Hybrid/DR Patterns)<br>• **Risk Management** (Single Point of Failure, EOL/EOSL) | • MCP สกัด `Node`, `Device`, `System Software`, `Communication Network`, `Artifact`, `Facility`, `Equipment`, `Path` จาก CMDB/IaC<br>• เชื่อม `Realization`/`Serving` ขึ้นไปยัง Application Components และรัน Derivation Engine ตรวจ Blast Radius |
| **Requirements Management**<br>*(Continuous)* | 1. Identify & Record Requirements / Constraints / Assumptions<br>2. Monitor Baseline Requirements & Prioritize<br>3. Assess Impact of Changed Requirements Across Phases & Update Repository | • **Stakeholder Management**<br>• **Risk Management** | • MCP เชื่อมทุก `Requirement` (`«Constraint»`, `«Control Measure»`) เข้ากับ Elements ในทุกโดเมนเพื่อทำ Requirements Traceability Matrix อัตโนมัติ |

### 7.3 การนำชุด ADM Techniques (`TOGAF10/ADMTechnique/`) มาออกแบบเป็นฟีเจอร์ซอฟต์แวร์

| เอกสารใน `TOGAF10/ADMTechnique/` | การออกแบบเป็นความสามารถในซอฟต์แวร์ (Software Capability & MCP Support) | ช่วงที่ใช้งานหลัก |
| :--- | :--- | :--- |
| **1. Applying Iteration to the ADM** (`2. Applying Iteration...`) | **Iterative Workflow & Engagement Mode Selector:** รองรับการทำงานแบบวนรอบข้ามเฟส (Capability / Development / Transition / Governance Iteration) และสลับโหมด **Baseline-First** (Phase 1) หรือ **Target-First** (Phase 2) ได้ยืดหยุ่น | Phase 1–3 |
| **2. Architecture Principles** (`2. Architecture Principles`) | **Principle Authoring & Compliance Checker:** ฟอร์มมาตรฐาน 4 ส่วน (Name, Statement, Rationale, Implications) พร้อม MCP ตรวจสอบความสอดคล้องของโมเดลกับหลักการองค์กร | Phase 1 (Preliminary, A–D) |
| **3. Stakeholder Management** (`3. Stakeholder Management`) | **Stakeholder Power/Interest Grid & Viewpoint Matcher:** จัดกลุ่มผู้มีส่วนได้ส่วนเสีย (Keep Satisfied / Manage Closely / Monitor / Keep Informed) และผูก Viewpoints อัตโนมัติ | Phase 1 (Phase A, B–D Review) |
| **4. Architecture Patterns** (`4. Architecture Patterns`) | **Pattern Library & AI Pattern Tagging:** คลังรูปแบบสถาปัตยกรรม (Context, Problem, Solution) ให้ AI ระบุ Pattern ที่มีอยู่ใน Baseline (เช่น Legacy Point-to-Point vs API Hub) | Phase 1 (Analysis) & Phase 2 (Design) |
| **5. Gap Analysis** (`5. Gap Analysis`) | **Automated Matrix Gap Engine:** เปรียบเทียบ Plateau ต่างสถานะ (Retained / Introduced / Modified / Eliminated) — ใน Phase 1 ใช้ตรวจ **Capability/Maturity Gap** และ **Data Completeness Gap** ก่อนขยายสู่เต็มรูปแบบใน Phase 2 | Phase 1 (Capability) & Phase 2 (Full Gap) |
| **6. Interoperability Requirements** (`6. Interoperability Requirements`) | **Cross-Domain Interoperability Auditor:** วิเคราะห์ Operating Model และตรวจสอบความเข้ากันได้ของข้อมูล, API Interface, Protocol และ SLA ระหว่างระบบใน Application/Data/Tech | Phase 1 (Phase B–D) & Phase 2 |
| **7. Business Transformation Readiness Assessment** (`7. Business Transformation...`) | **BTEP Readiness Assessment Module:** แบบประเมิน Readiness Factors (Vision, Maturity Rating, Risks & Actions) พร้อมกราฟ Radar และสรุปประเด็นความเสี่ยงลง ArchiMate `Assessment` | Phase 1 (Phase A) & Phase 2 (Phase E–F) |
| **8. Risk Management** (`8. Risk Management`) | **Risk & Security Overlay Engine:** บันทึก Risk Classification, Initial Risk vs Mitigation & Residual Risk เชื่อมโยงกับ Assets ใน ArchiMate 4 (`Assessment «Risk»`, `Requirement «Control Measure»`) | Phase 1 (Phase A–D Baseline Risk) & Phase 2–3 |
| **9. Architecture Alternatives & Trade-Offs** (`9. Architecture Alternatives...`) | **Trade-Off Scoring Workbench:** เปรียบเทียบทางเลือก Target Architecture ตามเกณฑ์ถ่วงน้ำหนัก (Cost, Risk, Business Value, Strategic Fit) | Phase 2 (Target Design & Phase E–F) |

### 7.4 การอ้างอิงเนื้อหาประกอบมาตรฐาน TOGAF® 10 ในโฟลเดอร์ `TOGAF10/`
โฟลเดอร์ย่อยอื่นๆ ใน `TOGAF10/` ถูกนำมาใช้เป็นกรอบอ้างอิงเชิงโครงสร้างของซอฟต์แวร์ดังนี้:
- **`TOGAF10/EADeveopment/`**: กำหนดรายการ Steps, Inputs และ Outputs มาตรฐานของทุกเฟส ADM (Preliminary, A, B, C Data, C App, D, E, F, G, H และ Requirements Management) ใน Workflow Engine
- **`TOGAF10/ArchContent/`**: กำหนดโครงสร้าง **Content Framework & Enterprise Metamodel**, **Catalogs/Matrices/Diagrams**, **Architecture Partitioning**, **Architecture Landscape (Strategic/Segment/Capability)**, **Building Blocks (ABB/SBB)**, **Enterprise Continuum** และ **Architecture Repository** (ถูกจัดเก็บและจำแนกผ่าน ArchiMate 4 `Grouping` + Profiles)
- **`TOGAF10/ArchCapabilityGov/`**: กำหนดโครงสร้าง **Architecture Capability**, **Architecture Governance**, **Architecture Board**, **Architecture Contracts** และ **Architecture Compliance** (ใช้ตั้งค่า RACI/RBAC/Approval Gate ใน Phase 1 และขยายเต็มรูปแบบใน Phase 3)
- **`TOGAF10/Concept/`**: ใช้เป็น **Enterprise Glossary & Controlled Vocabulary** เพื่อให้ทั้งหน้าจอ UI ภาษาง่ายและ LLM MCP ใช้คำนิยามศัพท์ EA ที่ตรงกันทั้งองค์กร

### 7.5 เกณฑ์ตรวจสอบความสมบูรณ์ของไฟล์ ArchiMate 4 (Automated Completeness & Quality Gates)
ก่อนจะประกาศว่าไฟล์ ArchiMate 4 ขององค์กรใน Phase 1 **สมบูรณ์พร้อมใช้งาน (Certified Baseline)** ระบบต้องรัน Automated Audit ผ่านเกณฑ์ทั้ง 5 มิติ:

| มิติการตรวจสอบ | กฎการตรวจสอบอัตโนมัติ (Automated Validation Rules) | เกณฑ์ผ่านมาตรฐาน (Target Gate) |
| :--- | :--- | :--- |
| **1. ArchiMate 4 Conformance (Syntax & Semantics)** | • Elements ทั้งหมดต้องเป็น Concrete Concepts ใน ArchiMate 4 (ไม่มี Element ที่ถูกตัดออกใน v4)<br>• Relationships ทุกเส้นต้องผ่านตาราง **Appendix B Normative Matrix**<br>• Multiplicity และ Profile Attribute Types ถูกต้องตาม Schema | **100% Pass** *(0 Critical Errors — บังคับ)* |
| **2. Cross-Domain Traceability (No Orphans)** | • ทุก `Business Process` ต้องมี `Business Actor`/`Role` รับผิดชอบ และเชื่อมกับ `Capability` หรือ `Goal`<br>• ทุก `Application Component` ต้อง Serve อย่างน้อย 1 `Business Process`/`Function` และ Realized/Served โดย `Node`/`Artifact` ใน Technology Domain<br>• ทุก `Data Object` ต้องมี `Application Component` เข้าถึง (`Access` Read/Write) และเชื่อมกับ `Business Object`<br>• ทุก `Assessment «Risk»` ระดับสูง ต้องเชื่อมโยงกับ Asset ที่ได้รับผลกระทบ และระบุ `Requirement «Control Measure»` (ถ้ามี) | **≥ 90–95% Connected**<br>*(Orphans ที่เหลือต้องมีเหตุผลยกเว้นระบุไว้)* |
| **3. Entity Hygiene & Conflict-Free** | • ไม่มี Staging Proposals หรือ Cross-Domain Conflicts ที่ค้างสถานะ `disputed`<br>• ไม่มี Duplicate Candidates ที่มีความคล้ายคลึงสูง (`similarity > 0.85`) โดยยังไม่ถูกตัดสินใจ | **0 Unresolved Conflicts** |
| **4. Evidence & Provenance Coverage** | • Elements และ Relationships ที่สำคัญ (Tier 1–2) ต้องมี `source_docs` หรือ `verified_by` จากผู้เชี่ยวชาญยืนยันแล้ว | **100% Verified** สำหรับ Critical Assets<br>**≥ 85% Verified** สำหรับโมเดลทั้งหมด |
| **5. TOGAF 10 Template Coverage** | • Catalogs และ Matrices ที่เปิดใช้งานใน `Tailored Architecture Framework` มีข้อมูลครบตามขอบเขตที่กำหนด และสามารถ Export เป็นเอกสาร Deliverable ได้ | **100% ของชุด Template ที่เลือกใช้** |

---

## ส่วนที่ 8: ข้อกำหนดด้านความปลอดภัย ความเป็นส่วนตัว และประสิทธิภาพ (Security, Privacy & NFRs)

1. **Enterprise Data Privacy สำหรับ LLM & MCP:**
   - **Pluggable LLM Deployment:** รองรับทั้ง **On-Premise / Private VPC LLM** (สำหรับองค์กรภาครัฐ/ธนาคาร/โรงพยาบาลที่ห้ามส่งข้อมูลออกนอกองค์กร) และ **Enterprise Cloud LLM** แบบ Zero-Data-Retention
   - **PII & Secret Redaction Layer:** ระบบกรองและปิดบังข้อมูลส่วนบุคคล (เลขบัตรประชาชน, ชื่อบุคคล, IP ภายใน, Credentials) ก่อนส่งเนื้อหาเอกสารเข้า LLM ภายนอก
   - **IP & Standard Compliance:** โครงสร้างฟอร์มเก็บข้อมูลภายในซอฟต์แวร์พัฒนาเป็น Clean Digital Schemas ที่สอดคล้องเชิงแนวคิดกับ TOGAF 10 และ ArchiMate 4 โดยไม่นำข้อความที่มีลิขสิทธิ์ของ The Open Group ไปใช้เทรนหรือป้อนเป็นเนื้อหาให้ LLM สังเคราะห์โดยไม่ได้รับอนุญาต (ส่งเฉพาะข้อมูลจริงขององค์กรเข้ากระบวนการสังเคราะห์)
2. **Access Control & Governance:**
   - **Domain-Scoped RBAC:** กำหนดสิทธิ์ อ่าน / เสนอแก้ไข (Propose) / อนุมัติ (Approve) แยกตามโดเมน (เช่น Infra Engineer อนุมัติได้เฉพาะ Technology Domain, Chief EA อนุมัติข้ามโดเมนและ Freeze Baseline)
   - **Immutable Audit Trail:** บันทึกประวัติครบทุกการเปลี่ยนแปลงผ่าน Git History ของไฟล์ ArchiMate 4 ร่วมกับ Log ว่าข้อมูลใดมาจากเอกสารใด, AI เสนอเมื่อใด และผู้เชี่ยวชาญคนใดเป็นผู้อนุมัติ
3. **Performance & Scalability:**
   - รองรับโมเดล EA ระดับองค์กรขนาดใหญ่ได้อย่างน้อย **10,000+ Elements** และ **50,000+ Relationships** โดยการสืบค้นผ่าน Local Query Index ใช้เวลา `< 200 ms` และการตรวจสอบ Appendix B ต่อการแก้ไข 1 รายการใช้เวลา `< 50 ms`
4. **Standards Interoperability:**
   - ส่งออกและนำเข้าไฟล์ **Open Group ArchiMate Model Exchange File Format** ที่เปิดใช้งานต่อได้ในเครื่องมือมาตรฐานภายนอก (เช่น Archi, BiZZdesign, Sparx Enterprise Architect) โดยไม่สูญเสีย Profile Attributes และโครงสร้างโดเมน

---

## ส่วนที่ 9: สรุปโมดูลซอฟต์แวร์และแผนต่อยอดระยะยาว (Software Modules & Future Phases)

### 9.1 โครงสร้าง 6 โมดูลหลักของซอฟต์แวร์ในระยะที่ 1 (Phase 1 Core Modules)

| โมดูล | ความรับผิดชอบหลัก |
| :--- | :--- |
| **1. ADM Orchestration, Tailoring & Setup Module** | บริหารจัดการรอบการทำงาน TOGAF 10 ADM (Iteration Cycles & Phase Checklist), ตั้งค่าขอบเขตและ Architecture Partitioning, สร้าง Baseline Plateau, เลือกชุดแม่แบบ TOGAF 10, กำหนด Custom Profiles/Specializations และตั้งค่า RBAC/RACI |
| **2. Smart Data Collection & Ingestion Hub** | หน้าจอฟอร์มภาษาง่ายตามแม่แบบ TOGAF 10 + ฟอร์ม ADM Techniques (Principles, Stakeholder Power Grid, BTEP Readiness, Risk Register), ระบบนำเข้าเอกสาร/ตาราง/CMDB/OpenAPI/SQL และ Smart Catalog/Matrix Grid |
| **3. MyEA MCP Server & AI Synthesis Engine** | จัดการ MCP Resources, Tools (รวม `run_adm_technique`) และ 6 Domain Expert Prompts, ทำ Scoped Graph Retrieval, Entity Resolution, Conflict Detection และสร้างคำถามติดตามผลให้ SME |
| **4. Staging, Review & Approval Workbench (HITL)** | จัดการพื้นที่พักข้อมูล (Staging Queue), แสดงหลักฐานอ้างอิงเทียบต้นฉบับ, จัดการข้อขัดแย้งข้ามฝ่าย และอนุมัติ Commit ลงไฟล์หลัก |
| **5. ArchiMate® 4 Core & Validation Engine** | จัดการ Master ArchiMate 4 XML + Git Versioning, Ephemeral Graph/FTS Index, Appendix B Relationship Validator, Multiplicity Check, Derivation Engine และ Completeness Audit |
| **6. Auto-Viewpoint & Deliverable Export Module** | สร้างแผนภาพ Viewpoints มาตรฐาน (Appendix C) พร้อม Heatmap อัตโนมัติ, ส่งออกไฟล์ ArchiMate 4 XML และสร้างชุดเอกสาร TOGAF 10 / รายงาน As-Is EA |

### 9.2 แผนการต่อยอดสู่ระยะที่ 2 และ 3 (Roadmap Beyond Phase 1)
เมื่อไฟล์ ArchiMate 4 Baseline จาก Phase 1 สมบูรณ์แล้ว ซอฟต์แวร์สามารถต่อยอดบนฐานข้อมูลไฟล์เดิมได้ทันทีโดยไม่ต้องเปลี่ยนโครงสร้างหลัก:
- **Phase 2: Target Architecture, Gap Analysis & Migration Planning (TOGAF ADM Phase B–F):**
  - สร้าง **Target Plateau** และ **Transition Plateaus** บนไฟล์ ArchiMate 4 เดียวกัน
  - ใช้เครื่องมือเปรียบเทียบ Baseline vs. Target Plateau เพื่อสร้าง `Assessment «Gap»` / `Deliverable «Gap»` อัตโนมัติ พร้อมจำแนกสถานะ (`Retained`, `Introduced`, `Modified`, `Eliminated`)
  - สร้าง *Consolidated Gaps, Solutions, and Dependencies Matrix*, แบ่งกลุ่ม `Work Package` (`«Program»`/`«Project»`), จัดลำดับความสำคัญ (Value vs Risk Scoring) และส่งออก *Architecture Roadmap* และ *Implementation & Migration Plan*
- **Phase 3: Implementation Governance & Continuous EA (TOGAF ADM Phase G–H):**
  - บริหาร *Architecture Contracts* และ *Compliance Assessments* (8 Checklists)
  - ระบบรับ *Change Requests* และทำ *Requirements Impact Assessment* อัตโนมัติผ่าน Relationship Derivation Engine
  - เชื่อมต่อแบบ Automated Sync กับ CMDB, Cloud APIs (AWS/Azure/GCP) และ CI/CD Pipelines เพื่อให้ไฟล์ ArchiMate 4 เป็น **Living Enterprise Architecture** ตลอดเวลา
