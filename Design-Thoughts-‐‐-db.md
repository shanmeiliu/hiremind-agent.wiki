So I have been thinking about the role of db here, it doesn't make sense to save all the info about the job into db, I would not go and check again for most time, it is only the time applied, the role and some key words like Python, AI, senior or junior or staff, fullstack or backend, salary matter, the most I can use the data is to build a dashboard and see how many jobs I have applied and which I got interview invitation, that could be helpful to develop my personal analysis,  what do you think?


Yes, I agree. For your actual use case, saving the **full job description + full resume every time** is not very valuable and can make the DB noisy.

Better design:

```text
Save compact job/application records
Do not save huge raw text by default
Keep raw text optional/debug-only
```

I’d change the DB concept from `job_analyses` to more like:

```text
job_applications
```

Useful fields:

```text
id
company
job_title
job_url
source           # linkedin / indeed / manual
location
work_mode        # remote / hybrid / onsite
seniority        # junior / intermediate / senior / staff
role_type        # backend / fullstack / frontend / ai / data
salary_min
salary_max
currency
keywords         # python, aws, ai, langgraph, postgres
match_score
decision         # apply / maybe / skip
status           # saved / applied / interview / rejected / offer
applied_at
interview_at
notes
created_at
updated_at
```

Then keep AI details as lightweight JSON:

```text
strengths
missing_skills
application_notes
transferable_skills
```

But I would stop storing:

```text
full resume_text
full job_description
```

or make them nullable/debug only.

This makes the dashboard much more useful:

```text
How many jobs did I analyze?
How many did I apply to?
Which keywords produce interviews?
Which job levels fit me best?
Remote vs hybrid response rate
AI/backend/fullstack success rate
Average score of jobs I applied to
```

So next refactor should be:

```text
1. Add job_url, source, status, applied_at
2. Add role_type, seniority, work_mode, salary fields
3. Stop requiring full text in saved detail view
4. Keep raw text optional
```

This is a better product direction. It turns the app from “LLM demo” into a real personal job-search analytics tool.
