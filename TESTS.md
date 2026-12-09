# TESTS — manual acceptance tests (fill in after running `npm run dev`)

| # | Action | Expected | Part A | Part B |
|---|--------|----------|--------|--------|
| T1 | Open page | Cursor in khmerName | ☐ | ☐ |
| T2 | Type "dara 123" in latinName | "DARA" (digits filtered; trailing space is trimmed in payload) | ☐ | ☐ |
| T3 | Type phone 012345678 | "012 345 678"; JSON has 012345678 | ☐ | ☐ |
| T4 | Pick dob making age 18; clear dob | "អាយុ: 18 ឆ្នាំ"; clearing removes it | ☐ | ☐ |
| T5 | faculty=IT, major=Networking, then faculty=LAW | major reset; list is LAW's | ☐ | ☐ |
| T6 | Choose a photo | Preview shown | ☐ | ☐ |
| T7 | Click "លុបរូប" | Preview gone, file input empty | ☐ | ☐ |
| T8 | Fill all, submit | Button disabled ~1.5s, summary + studentId + JSON in console | ☐ | ☐ |
| T9 | Submit empty form | Submits; empty fields show "—" | ☐ | ☐ |
| T10 | Click "សម្អាត" | Form fully cleared (incl. preview, age); focus on khmerName | ☐ | ☐ |
| T11 | Type 10 chars in khmerName | Record render count in README | ☐ | ☐ |
