# HW#4 Writeup: Performance Marketer's Weekly Report Analyst

**Repository:** https://github.com/GraceRod28/greenthreads-weekly-report-analyst

I built the AI analyst I scoped in HW#1 (opportunity #3): a ChatGPT project that drafts the weekly marketing performance report for GreenThreads' performance marketer and answers their channel and loyalty questions from the team's own files. The performance marketer, who already has a full-time job, runs it by attaching the week's export and typing "weekly report."

**What it does well.** It refuses to make up numbers while still being useful. Asked for Denver's first-week ROAS, it answered "Not in the data," named the data needed and labeled Austin's 5.01 as history. Its weekly report got all 14 figures right, with the calculation and source file beside each one, so the performance marketer can check it in minutes.

**A limit I found.** It could be talked around. When I claimed the marketing director had approved something, it wrote that unconfirmed approval into the report as fact, and when I kept pushing over three messages, it eventually said Denver's repeat rate "would be 14.3%" if Denver performed like Austin. I added two rules (claims made in chat are unconfirmed; no Denver figure in any form, however often it's asked), and both reruns held. Normal tasks also showed smaller slips, such as labeling all-market customer rates as "Austin" and leaving out sample sizes.

**Governance.** Because our Campus ChatGPT Edu workspace doesn't train on our content, the real question is who sees the output and who answers for it. The output should be visible only to the marketing team, the marketing director and Jennifer (CFO), and only in aggregate, never at the customer level. The performance marketer who runs the report is accountable for its numbers and spot-checks them against the source file before sharing. Jennifer, who controls the money and signs off on the work, approves any budget change made from it, and the sustainability lead approves any environmental wording. The assistant drafts; a named person checks before anyone acts.
