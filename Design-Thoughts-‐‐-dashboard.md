Looks good. The math is correct:

```text
Applied: 8
Interview: 0
Final Round: 0
Offer: 0
```

Therefore:

```text
Interview Rate = (0 + 0 + 0) / 8 = 0
Offer Rate = 0 / 8 = 0
```

Now we're reaching the point where backend is becoming quite complete.

The next feature I'd build is:

```text
GET /api/jobs/recent
```

or simply improve the existing list endpoint with sorting:

```text
GET /api/jobs/analyses?limit=20
```

returning newest first.

Why?

Because once we build the dashboard frontend, the first screen can be:

```text
====================================
HireMind Dashboard
====================================

Total Jobs:      14
Applied:          8
Interview Rate:   0%

Recent Jobs
--------------------------------
Applied   Ciklum AI Engineer
Applied   FutureFit Backend
Saved     Staff Engineer
Saved     AI Platform Engineer
```

That's immediately useful.

After that, I would add:

```text
role_type
  backend
  fullstack
  ai
  data

seniority
  junior
  intermediate
  senior
  staff

work_mode
  remote
  hybrid
  onsite
```

and have the AI extract them automatically from the job posting.

Then you'll be able to answer:

```text
Remote jobs:
  15% interview rate

Hybrid jobs:
  5% interview rate

AI jobs:
  12% interview rate

Backend jobs:
  20% interview rate
```

That's where the analytics start getting genuinely interesting for your own job search.

So my vote for the next task:

```text
1. Recent jobs API
2. Dashboard frontend
3. Auto-tag jobs (AI/backend/fullstack/etc.)
4. Analytics by category
```

The dashboard will become much easier once the recent jobs endpoint exists.
