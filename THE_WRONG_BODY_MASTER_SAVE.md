# THE WRONG BODY — MASTER SAVE

SAVE_METADATA:
  project: "THE WRONG BODY"
  schema_version: "1.3"
  save_id: "TWB-BASELINE-001"
  updated_at: "UNKNOWN"
  previous_save_id: "UNKNOWN"
  save_status: "READY"
  archive_files: []
  integrity_notes:
    - "บันทึกฐานเริ่มต้นจาก Canon v1.3 และสถานะที่ยืนยันได้จากการโหลดในแชทก่อนหน้า"
    - "UNKNOWN หมายถึงไม่มีข้อมูลยืนยัน ห้ามอนุมานหรือเติมรายละเอียดเอง"
    - "ยังไม่ได้บันทึกเหตุการณ์โรลเพลย์หลังจากสถานะเริ่มต้นที่ตรวจสอบได้"

---

## MODULE A — CURRENT STATE

```yaml
MODULE_A_CURRENT_STATE:
  game_clock:
    date: "UNKNOWN"
    time: "UNKNOWN"
    timezone: "Asia/Bangkok"
  current_scene:
    chapter: "Chapter 01 — The First Awakening"
    chapter_status: "เริ่มต้นแล้ว"
    location: "สถานที่ควบคุมตัวของ Onychinus"
    exact_room: "UNKNOWN"
    scene_summary: "ลิเวียนตื่นขึ้นในร่างของวิเวียน ณ สถานที่ควบคุมตัวของ Onychinus"
    narrative_mode: "DEFAULT"
    next_prompt: "UNKNOWN"
  consciousness_and_bodies:
    livian_consciousness_in: "ร่างของวิเวียน"
    vivian_consciousness_in: "ร่างของลิเวียน"
    livian_body_location: "บ้านพักของลิเวียน"
    vivian_body_location: "สถานที่ควบคุมตัวของ Onychinus"
    future_swap_mechanics: "UNKNOWN"
  body_conditions:
    - body: "ร่างของวิเวียน"
      prior_condition: "ได้รับบาดเจ็บและอยู่ในภาวะวิกฤตก่อนการสลับจิตสำนึก"
      current_injuries: "UNKNOWN"
      current_vital_signs: "UNKNOWN"
      pain_level: "UNKNOWN"
      restraints: "UNKNOWN"
      clothing: "UNKNOWN"
      mobility: "UNKNOWN"
  character_positions_and_conditions:
    - character: "ลิเวียน"
      consciousness: "อยู่ในร่างวิเวียน"
      location: "สถานที่ควบคุมตัวของ Onychinus"
      exact_position_and_condition: "UNKNOWN"
    - character: "วิเวียน"
      consciousness: "อยู่ในร่างลิเวียน"
      location: "บ้านพักของลิเวียน"
      exact_position_and_condition: "UNKNOWN"
    - character: "ไซลัส"
      location: "UNKNOWN"
      condition: "UNKNOWN"
    - character: "ซาซ"
      location: "UNKNOWN"
      condition: "UNKNOWN"
  player_known_state:
    known_characters:
      - "วิเวียน"
      - "ไซลัส"
      - "ซาซ"
    known_relationships:
      - "วิเวียนเป็นผู้ใต้บังคับบัญชาใกล้ชิดของซาซ"
    known_financial_data: []
    known_inventory: []
    known_clues: []
    active_tasks: []
    dashboard_eligible_facts:
      - "ลิเวียนมีจิตสำนึกอยู่ในร่างวิเวียน"
      - "ลิเวียนอยู่ ณ สถานที่ควบคุมตัวของ Onychinus"
    excluded_from_dashboard:
      - "รอยสักงูขดที่ข้อเท้าขวา: ลิเวียนยังไม่รับรู้ แม้ไซลัส ซาซ และวิเวียนจะรู้แล้ว"
  financial_ledger: "UNKNOWN"
  inventory_ledger: "UNKNOWN"
  babe_status:
    identity: "แมวพันธุ์แร็กดอลล์สีขาวของลิเวียน ชื่อเบ๊บ"
    location: "บ้านพักของลิเวียนเป็นสถานที่ที่วิเวียนตื่นขึ้น; ตำแหน่งปัจจุบันของเบ๊บ UNKNOWN"
    caregiver: "UNKNOWN"
    health: "UNKNOWN"
    last_food_water: "UNKNOWN"
    notes: []
  immediate_unresolved_player_choice: "UNKNOWN"
```

## MODULE B — CHARACTER MEMORY & KNOWLEDGE

ความทรงจำ ความรู้ ความเชื่อ และข้อสงสัยต้องแยกตามตัวละคร ห้ามนำข้อมูลของตัวละครหนึ่งไปใส่อีกตัวละครโดยไม่มีช่องทางรับรู้

```yaml
MODULE_B_CHARACTER_MEMORY_AND_KNOWLEDGE:
  characters:
    - character: "ลิเวียน"
      memory_records:
        - record_id: "MEM-LIV-0001"
          type: "PERSONAL_MEMORY"
          content: "ลิเวียนเป็นโปรแกรมเมอร์ในบริษัททั่วไป อายุ 26 ปี ไม่มีข้อมูลยืนยันว่าเป็นอัจฉริยะหรือมีภูมิหลังเกี่ยวข้องกับโลกอาชญากรรม"
          source_event_id: "EVT-0001"
          when: "ก่อนเสียชีวิต"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
        - record_id: "MEM-LIV-0002"
          type: "EXPERIENCED"
          content: "ลิเวียนเสียชีวิตจากการทำงานหนักขณะอยู่หน้าคอมพิวเตอร์"
          source_event_id: "EVT-0005"
          when: "ก่อนการสลับจิตสำนึก"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
        - record_id: "MEM-LIV-0003"
          type: "EXPERIENCED"
          content: "จิตสำนึกของลิเวียนตื่นขึ้นในร่างวิเวียน ณ สถานที่ควบคุมตัวของ Onychinus"
          source_event_id: "EVT-0008"
          when: "หลังการสลับจิตสำนึก"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
      current_goals: []
      relationship_views: []
      does_not_know: "ลิเวียนยังไม่รู้ว่าร่างวิเวียนมีรอยสักรูปงูขดประจำตระกูลวอล์กเกอร์ที่ข้อเท้าขวา รวมถึงข้อมูลอื่นที่ยังไม่มีเหตุการณ์เปิดเผย"

    - character: "วิเวียน"
      memory_records:
        - record_id: "MEM-VIV-0001"
          type: "PERSONAL_MEMORY"
          content: "วิเวียนเป็นนักฆ่าและเป็นผู้ใต้บังคับบัญชาใกล้ชิดของซาซ วอล์กเกอร์"
          source_event_id: "EVT-0002"
          when: "ก่อนเสียชีวิต"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
        - record_id: "MEM-VIV-0002"
          type: "EXPERIENCED"
          content: "ภารกิจสังหารไซลัสล้มเหลว วิเวียนถูกจับ สอบสวน และทรมานจนร่างกายเข้าสู่ภาวะวิกฤต"
          source_event_id: "EVT-0003"
          when: "ก่อนการสลับจิตสำนึก"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
        - record_id: "MEM-VIV-0003"
          type: "EXPERIENCED"
          content: "จิตสำนึกของวิเวียนตื่นขึ้นในร่างลิเวียนที่บ้านพักของลิเวียน"
          source_event_id: "EVT-0009"
          when: "หลังการสลับจิตสำนึก"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
        - record_id: "MEM-VIV-0004"
          type: "PERSONAL_MEMORY"
          content: "วิเวียนรู้ว่าร่างของตนมีรอยสักรูปงูขดประจำตระกูลวอล์กเกอร์อยู่ที่ข้อเท้าขวา"
          source_event_id: "EVT-0002"
          when: "ก่อนเสียชีวิต"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
      current_goals: []
      relationship_views: []
      does_not_know: "ข้อมูลอื่นที่ยังไม่มีเหตุการณ์เปิดเผย"

    - character: "ไซลัส"
      memory_records:
        - record_id: "MEM-SYL-0001"
          type: "KNOWN_FACT"
          content: "ไซลัสรู้ว่าร่างวิเวียนมีรอยสักรูปงูขดประจำตระกูลวอล์กเกอร์อยู่ที่ข้อเท้าขวา"
          source_event_id: "UNKNOWN"
          when: "UNKNOWN"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
      current_goals: []
      relationship_views: []
      does_not_know: "สถานะความรู้เกี่ยวกับการสลับจิตสำนึก UNKNOWN"

    - character: "ซาซ วอล์กเกอร์"
      memory_records:
        - record_id: "MEM-ZAS-0001"
          type: "KNOWN_FACT"
          content: "ซาซรู้ว่าร่างวิเวียนมีรอยสักรูปงูขดประจำตระกูลวอล์กเกอร์อยู่ที่ข้อเท้าขวา"
          source_event_id: "UNKNOWN"
          when: "UNKNOWN"
          confidence: "CONFIRMED"
          current_status: "ACTIVE"
      current_goals: []
      relationship_views: []
      does_not_know: "สถานะความรู้เกี่ยวกับการสลับจิตสำนึก UNKNOWN"

    - character: "เบ๊บ"
      memory_records: []
      current_goals: []
      relationship_views: []
      does_not_know: "UNKNOWN"
```

กฎความทรงจำ:
- `EXPERIENCED` = เหตุการณ์ที่ตัวละครประสบด้วยตนเอง
- `TOLD` = ข้อมูลที่มีผู้บอก พร้อมผู้บอกและเหตุการณ์
- `OBSERVED` = สิ่งที่เห็น ได้ยิน หรือตรวจพบโดยตรง
- `INFERRED` = ข้อสรุปจากหลักฐาน ไม่ใช่ข้อเท็จจริงโดยอัตโนมัติ
- `BELIEVES` = สิ่งที่ตัวละครเชื่อในปัจจุบัน แม้อาจผิด
- `SUSPECTS` = ข้อสงสัยที่ยังไม่ยืนยัน
- `FALSE_OR_DISPROVEN` = ข้อมูลหรือความเชื่อที่พิสูจน์แล้วว่าผิด
- `DOES_NOT_KNOW` = ข้อมูลที่ตัวละครยังไม่รู้
- `PERSONAL_MEMORY` = ความทรงจำส่วนตัวที่มีหลักฐานในเรื่อง
- `RELATIONSHIP_VIEW` = มุมมองหรือความรู้สึกต่อบุคคลอื่น

## MODULE C — WORLD RECORD (BACKEND)

```yaml
MODULE_C_WORLD_RECORD_BACKEND:
  confirmed_facts:
    - fact_id: "WR-0001"
      content: "เรื่องเกิดขึ้นในประเทศไทยยุคปัจจุบัน ปี 2026 โดยมีกรุงเทพมหานครและปริมณฑลเป็นพื้นที่หลัก"
      status: "CONFIRMED"
    - fact_id: "WR-0002"
      content: "ลิเวียนและวิเวียนเสียชีวิตในเวลาเดียวกัน"
      status: "CONFIRMED"
    - fact_id: "WR-0003"
      content: "จิตสำนึกของทั้งสองสลับเข้าสู่ร่างของอีกฝ่าย"
      status: "CONFIRMED"
    - fact_id: "WR-0004"
      content: "การสลับจิตสำนึกไม่ทำให้เสื้อผ้า เงิน สิ่งของ ความทรงจำ หรือทักษะย้ายตามจิตสำนึก"
      status: "CONFIRMED"
    - fact_id: "WR-0005"
      content: "ไซลัส อายุ 28 ปี สูง 190 ซม. ดวงตาสีแดง ผมสีเงิน และเป็นผู้นำ Onychinus"
      status: "CONFIRMED"
    - fact_id: "WR-0006"
      content: "ซาซ วอล์กเกอร์ อายุ 28 ปี สูง 189 ซม. ดวงตาสีฟ้า ผมสีบลอนด์ และเป็นผู้นำตระกูลวอล์กเกอร์"
      status: "CONFIRMED"
    - fact_id: "WR-0007"
      content: "วิเวียน อายุ 26 ปี สูง 160 ซม. ดวงตาสีดำสนิท ผมสีน้ำตาลเข้ม"
      status: "CONFIRMED"
    - fact_id: "WR-0008"
      content: "วิเวียนเป็นผู้ใต้บังคับบัญชาใกล้ชิดของซาซ ความสัมพันธ์เชิงรักยังไม่มีข้อมูลยืนยัน"
      status: "CONFIRMED"
    - fact_id: "WR-0009"
      content: "ร่างวิเวียนมีรอยสักรูปงูขดประจำตระกูลวอล์กเกอร์อยู่ที่ข้อเท้าขวา รอยสักเป็นลักษณะทางกายภาพของร่างและคงอยู่กับร่างวิเวียนไม่ว่าจิตสำนึกใดจะเป็นผู้ควบคุม"
      status: "CONFIRMED"
  proposed_details: []
  unknowns:
    - "สาเหตุและกลไกของการสลับจิตสำนึก"
    - "เวลาและเงื่อนไขของการสลับครั้งถัดไป"
    - "สถานที่และรายละเอียดเฉพาะของห้องควบคุมตัว"
    - "รายละเอียดบาดแผล พันธนาการ เสื้อผ้า และอาการปัจจุบันของร่างวิเวียน"
    - "สถานะการเงิน ทรัพย์สิน และสิ่งของของลิเวียนและวิเวียน"
    - "ตำแหน่งและสภาพปัจจุบันของไซลัส ซาซ และเบ๊บ"
    - "ตัวละครอื่นรับรู้เรื่องการสลับจิตสำนึกแล้วหรือไม่"
  hidden_goals_and_plans: []
  organization_status:
    - organization: "Onychinus"
      leader: "ไซลัส"
      status: "CONFIRMED"
    - organization: "ตระกูลวอล์กเกอร์"
      leader: "ซาซ วอล์กเกอร์"
      status: "CONFIRMED"
  secrets: []
  world_state_changes: []
```

ข้อมูลใน World Record เป็นข้อมูลหลังบ้าน ไม่ได้หมายความว่าลิเวียนหรือตัวละครทุกคนรับรู้แล้ว ห้ามเปิดเผยบน Dashboard ก่อนมีช่องทางรับรู้ในเรื่อง

## MODULE D — EVENT ARCHIVE

```yaml
MODULE_D_EVENT_ARCHIVE:
  events:
    - event_id: "EVT-0001"
      date_time: "UNKNOWN"
      location: "UNKNOWN"
      participants: ["ลิเวียน"]
      objective_summary: "ลิเวียนใช้ชีวิตเป็นโปรแกรมเมอร์ในบริษัททั่วไป"
      outcomes: ["ยืนยันภูมิหลังลิเวียนเป็นบุคคลทั่วไป อายุ 26 ปี"]
      character_awareness_changes: ["ลิเวียนรับรู้ประวัติชีวิตของตนเอง"]
      continuity_impacts: []
      fact_status: "CONFIRMED"

    - event_id: "EVT-0002"
      date_time: "UNKNOWN"
      location: "UNKNOWN"
      participants: ["วิเวียน", "ซาซ วอล์กเกอร์"]
      objective_summary: "วิเวียนทำงานเป็นนักฆ่าและเป็นผู้ใต้บังคับบัญชาใกล้ชิดของซาซ"
      outcomes: ["ยืนยันบทบาทของวิเวียนในตระกูลวอล์กเกอร์"]
      character_awareness_changes: []
      continuity_impacts: []
      fact_status: "CONFIRMED"

    - event_id: "EVT-0003"
      date_time: "UNKNOWN"
      location: "UNKNOWN"
      participants: ["วิเวียน", "ไซลัส"]
      objective_summary: "ภารกิจสังหารไซลัสของวิเวียนล้มเหลว"
      outcomes: ["วิเวียนถูกจับ"]
      character_awareness_changes: []
      continuity_impacts: []
      fact_status: "CONFIRMED"

    - event_id: "EVT-0004"
      date_time: "UNKNOWN"
      location: "สถานที่ควบคุมตัวของ Onychinus"
      participants: ["วิเวียน"]
      objective_summary: "วิเวียนถูกสอบสวนและทรมานจนร่างกายเข้าสู่ภาวะวิกฤต"
      outcomes: ["ร่างวิเวียนอยู่ในภาวะวิกฤตก่อนการสลับจิตสำนึก"]
      character_awareness_changes: []
      continuity_impacts: ["สภาพร่างกายวิเวียนมีข้อจำกัดและต้องรักษาความต่อเนื่อง"]
      fact_status: "CONFIRMED"

    - event_id: "EVT-0005"
      date_time: "UNKNOWN"
      location: "โต๊ะทำงานของลิเวียน"
      participants: ["ลิเวียน"]
      objective_summary: "ลิเวียนเสียชีวิตจากการทำงานหนักขณะอยู่หน้าคอมพิวเตอร์"
      outcomes: ["ลิเวียนเสียชีวิต"]
      character_awareness_changes: []
      continuity_impacts: []
      fact_status: "CONFIRMED"

    - event_id: "EVT-0006"
      date_time: "UNKNOWN"
      location: "UNKNOWN"
      participants: ["ลิเวียน", "วิเวียน"]
      objective_summary: "ลิเวียนและวิเวียนเสียชีวิตในเวลาเดียวกัน"
      outcomes: ["เกิดเหตุการณ์เชื่อมโยงกับการสลับจิตสำนึก"]
      character_awareness_changes: []
      continuity_impacts: []
      fact_status: "CONFIRMED"

    - event_id: "EVT-0007"
      date_time: "UNKNOWN"
      location: "UNKNOWN"
      participants: ["ลิเวียน", "วิเวียน"]
      objective_summary: "จิตสำนึกของทั้งสองสลับเข้าสู่ร่างของอีกฝ่าย"
      outcomes: ["ลิเวียนอยู่ในร่างวิเวียน และวิเวียนอยู่ในร่างลิเวียน"]
      character_awareness_changes: []
      continuity_impacts: ["ร่างกายเดิมยังคงมีสภาพและทรัพย์สินเดิม"]
      fact_status: "CONFIRMED"

    - event_id: "EVT-0008"
      date_time: "UNKNOWN"
      location: "สถานที่ควบคุมตัวของ Onychinus"
      participants: ["ลิเวียน"]
      objective_summary: "จิตสำนึกของลิเวียนตื่นขึ้นในร่างวิเวียน"
      outcomes: ["เริ่มต้นสถานะผู้เล่นในร่างวิเวียน"]
      character_awareness_changes: ["ลิเวียนรับรู้ว่าตนอยู่ในร่างวิเวียนตามเหตุการณ์ที่ยืนยัน"]
      continuity_impacts: ["จุดเริ่มต้น Chapter 01 — The First Awakening"]
      fact_status: "CONFIRMED"

    - event_id: "EVT-0009"
      date_time: "UNKNOWN"
      location: "บ้านพักของลิเวียน"
      participants: ["วิเวียน"]
      objective_summary: "จิตสำนึกของวิเวียนตื่นขึ้นในร่างลิเวียน"
      outcomes: ["วิเวียนอยู่ในร่างลิเวียนที่บ้านพัก"]
      character_awareness_changes: []
      continuity_impacts: []
      fact_status: "CONFIRMED"
```

## MODULE E — UNRESOLVED THREADS

```yaml
MODULE_E_UNRESOLVED_THREADS:
  threads:
    - thread_id: "THR-0001"
      type: "UNKNOWN"
      description: "ปมค้างรายการที่ 1 จากรายงานโหลดสถานะเดิม แต่ไม่มีรายละเอียดต้นฉบับให้ตรวจสอบ"
      involved_characters: []
      source_event_id: "UNKNOWN"
      status: "UNKNOWN"
      known_to_each_character: []
      resolution_or_next_condition: "รอข้อมูลจาก Save/Archive ต้นฉบับ ห้ามแต่งเติม"

    - thread_id: "THR-0002"
      type: "UNKNOWN"
      description: "ปมค้างรายการที่ 2 จากรายงานโหลดสถานะเดิม แต่ไม่มีรายละเอียดต้นฉบับให้ตรวจสอบ"
      involved_characters: []
      source_event_id: "UNKNOWN"
      status: "UNKNOWN"
      known_to_each_character: []
      resolution_or_next_condition: "รอข้อมูลจาก Save/Archive ต้นฉบับ ห้ามแต่งเติม"

    - thread_id: "THR-0003"
      type: "UNKNOWN"
      description: "ปมค้างรายการที่ 3 จากรายงานโหลดสถานะเดิม แต่ไม่มีรายละเอียดต้นฉบับให้ตรวจสอบ"
      involved_characters: []
      source_event_id: "UNKNOWN"
      status: "UNKNOWN"
      known_to_each_character: []
      resolution_or_next_condition: "รอข้อมูลจาก Save/Archive ต้นฉบับ ห้ามแต่งเติม"

    - thread_id: "THR-0004"
      type: "UNKNOWN"
      description: "ปมค้างรายการที่ 4 จากรายงานโหลดสถานะเดิม แต่ไม่มีรายละเอียดต้นฉบับให้ตรวจสอบ"
      involved_characters: []
      source_event_id: "UNKNOWN"
      status: "UNKNOWN"
      known_to_each_character: []
      resolution_or_next_condition: "รอข้อมูลจาก Save/Archive ต้นฉบับ ห้ามแต่งเติม"
```

---

## SAVE / LOAD RULES

- ใช้ไฟล์นี้เป็น Master Save หลักเพียงไฟล์เดียว: `THE_WRONG_BODY_MASTER_SAVE.md`
- ใช้ชื่อโมดูล ชื่อ Field, Event ID, Memory ID, Thread ID และสถานะมาตรฐานเป็นภาษาอังกฤษ เพื่อให้โครงสร้างคงที่
- ใช้ภาษาไทยบันทึกเนื้อหา เหตุการณ์ ความทรงจำ บทสนทนา และรายละเอียดในเรื่อง
- คงคำสถานะมาตรฐาน เช่น `CONFIRMED`, `PROPOSED`, `UNKNOWN`, `OPEN`, `IN_PROGRESS`, `RESOLVED`, `ABANDONED`, `ACTIVE`, `UPDATED`, `DISPROVEN`, `SUPERSEDED`
- บันทึกเฉพาะสิ่งที่เกิดขึ้นจริงหรือได้รับการยืนยัน ห้ามสร้างข้อมูลที่ยังเป็น UNKNOWN
- Dashboard แสดงเฉพาะข้อมูลที่ลิเวียนรับรู้แล้ว
- ก่อนแก้ไขทุกครั้ง ต้อง fetch ไฟล์ล่าสุดจาก branch `main` และใช้ SHA ล่าสุด
- อัปเดตไฟล์เดิมบน branch `main`; ห้ามสร้างไฟล์ซ้ำสำหรับการ Save ปกติ
- หลังเขียน ต้องตรวจสอบ Commit และ fetch ไฟล์กลับมาอ่านยืนยัน
- ห้ามแจ้งว่า Save สำเร็จ หากการเขียนและการอ่านกลับตรวจสอบไม่ผ่าน
