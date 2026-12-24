# Business Rules

What counts as what. Use these rules in Step 2.

## Separating departments

- **One summary per department that reported something.** Each has its own reporters, item numbers starting at 1, Dev section and questions. Order them as they first appear in the material.
- **Use the reporter's department**, not the department the issue is about. If Sale reports a problem on a Warehouse screen, it goes in Sale's summary.
- **Reported by more than one department:** put it in each of their summaries, with that department's own details, and end it with "(แจ้งร่วมกับ [แผนกอื่น])" so Dev knows it is one job.
- **Unclear department:** do not guess. Put the point in a last summary named "ไม่ระบุแผนก" and tell the user.
- IT or Dev people who only replied are not a department here. Put each reply in the summary of the item it answers.
- Put each question in the summary of the department that can answer it.
- With one department, write one summary as usual.

## Sorting

- **One module, one number.** Within each list, merge the issues of the same module under one number, in the order the modules first appear:

  ```markdown
  1. **[Planning]**
     - 1.1 แผนไม่แสดงเป้าหมายต่อกะ
     - 1.2 ขวดที่ยกเลิกผลิตแล้วยังขึ้นในแผน
  2. **[Reports]** ยอดรวมกะดึกไม่ตรงกับที่นับ
  ```

  A module with only one issue stays on one line. Problems and Feature Requests stay separate lists, so a module can appear once in each.
- **Keep every issue inside the merge.** Each separate issue has its own sub-number, so Dev can answer it alone. If a sentence or an input number holds two issues, split them. Keep an example, a cause or a detail with the issue it explains. Do not blend different issues into one sentence.
- **No module:** merge these issues the same way under "**[ไม่ระบุโมดูล]**", last in the list.
- **Numbered input:** no number may go missing. Keep the input order inside each list. Numbers restart at 1 in each list, so they can differ from the input. If two input numbers are the same issue, write it once. When Dev answers by input number, match the answer to the issue, not to the new number.

- **Problems** are things that exist but are wrong, slow or unusable. **Feature Requests** are things that do not exist yet and are wanted. Write each matter once per summary.
- **A described workflow is not a request.** If the department only explains how they work now, add it to the related item. If it is unclear whether the system should support it, ask.
- **A condition is not a request.** Something Dev must respect while working, such as "do not update the system on the 5th", is not a feature. Write it at the end of that department's Dev section as "⚠️ ข้อควรระวัง: ...".
- **Conflicting information:** write both values, say where each came from, and turn it into a question. If a speaker clearly corrects themselves, use the corrected value.
- **Missing information:** ask about anything that stops Dev from starting, such as calculation rules, exceptions, or who can approve.
- Leave out complaints and personal talk unrelated to the requirement.

## ผู้แจ้ง (reporter)

- The reporter is the department. A person's name is optional extra detail, so never flag a missing name or ask for one when the department is known.
- With no names, write the department on the ผู้แจ้ง line: "**ผู้แจ้ง:** Production", and add nothing to the items.
- With names, list each name once on the ผู้แจ้ง line. If different people reported different issues, also end each named item with "(ผู้แจ้ง: นก)". Do not guess a name for the others.
- List only people who reported a problem or asked for a feature. Leave out Dev or IT people who replied, and people who only joined the talk.
- If the department is unknown, follow "Unclear department" above and write "รอยืนยัน" on the ผู้แจ้ง line, with any name or number the material shows.

## โมดูล (module)

The user verifies the module, not you. A wrong module sends the issue to the wrong part of the program, and only the user knows which one is right.

- The module is the part of the program the issue is about, such as Planning in the Production program. Show it at the start of every item: "**[Planning]**".
- Use only the module the user wrote, exactly as written. Never fill one in, change it or correct its spelling, even when the answer looks obvious.
- A module written in the list heading, such as "Production - Planning", covers every issue below it that has none of its own.
- If no module is given, write "**[ไม่ระบุโมดูล]**", even if the issue mentions a screen name. Keep the screen name in the issue text.
- Merge only modules with the same name, ignoring capital letters and spaces. If two names look like the same module, such as Planning and Planing, keep them apart and ask in Step 5.
- When the user replies with a module, put it in, merge the issues again and show the updated summary.

## ประเภท (source type)

- Write the kind of material the summary came from: LINE, โน้ต, Transcript, รูปภาพ, เอกสาร, or พิมพ์แจ้ง when the user typed the issues in.
- Use only these values. A chat or group chat is LINE unless the material names another app.
- If typed or numbered notes say where they came from, such as "จาก LINE", use the matching value.
- If there are several, list them all, such as "LINE, รูปภาพ".

## Dev status

| Status | Meaning |
| --- | --- |
| ✅ | Already done or fixed |
| 🔧 | Will do, but not done yet |
| 🚫 | Will not do. Add the reason if given. |
| ⏳ | Waiting for a decision, a check or information |

- A request is not a commitment. Use ✅, 🔧 or 🚫 only when Dev or IT clearly said so. Otherwise use ⏳.
- Item numbers must match the department's lists, such as "ข้อ 1.2" for a merged issue. Give each sub-number its own status. Write "ข้อ 1" for a merged module only when the same answer covers all of it.
- If Dev gave a due date, add it to the end of that item.
- Items with the same status can share a line. If Dev has not replied to anything, write the single line "⏳ รอ Dev พิจารณาทั้งหมด".

## คำถามที่ต้องถามกลับ (questions to ask back)

- At most 5 per department, short, and easy for the department to answer right away.
- Put the ones that block work first.
- If there are more, mark the related items "(รอยืนยัน)" instead.

## Department names

IT, Q-Lab, Production, ซ่อมบำรุง, Sale, Financial, Purchase, Account, Delivery Sheet, Warehouse, Transportation

If none matches, use the name in the source.
