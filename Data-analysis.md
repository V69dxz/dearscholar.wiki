## Mysql scripts
Mysql script to pull data from the database sorted by respondent and survey date, where ra.### are survey questions.

`SELECT DISTINCT ra.uname, ra.surveydate,`
`ra.q1s, ra.q2sa, ra.q2sb, ra.q2sc, ra.q3s, ra.q4sa, ra.q4sb, ra.q5sa, ra.q5sa2, ra.q5sb, ra.q5sb2, ra.q6sa, ra.q6sa2, ra.q6sb, ra.q6sb2, ra.q7sa, ra.q7sb, ra.q8sa,`
`rb.q1o, rb.q2o, rb.q3o, rb.q4o, rb.q5o, rb.q5o2, rb.q6o, rb.q6o2, rb.q7o,`
`rc.q1ast, rc.q1bst, rc.q1cst, rc.q1dst`
`FROM responseTableModuleA ra`
`LEFT OUTER JOIN responseTableModuleB rb ON ra.uname=rb.uname AND ra.surveydate=rb.surveydate`
`LEFT OUTER JOIN responseTableModuleC rc ON ra.uname=rc.uname AND ra.surveydate=rc.surveydate`
`WHERE ra.timestamp between '2021-11-01' and '2022-01-01'`
`ORDER BY ra.uname, ra.surveydate`