# Grad applicant example

A fictional final-year undergraduate (Priya Example) applying for **fully funded, thesis-based MS programs**. Everything here is invented: names, university, paper and venue.

| File | Shows |
|------|-------|
| `cv.md` | A research CV: Research Interests, Education with CGPA and coursework, Research, Publications, a short Experience section, Teaching, Awards, Skills |
| `profile.yml` | A filled `grad:` block, and how the job-search keys map to grad meanings (`target_roles` = degree and field, `compensation` = funding need) |

## How the pieces connect

- `grad.cgpa`, `grad.cgpa_scale`, `grad.min_passing_grade` and `grad.key_courses` come from the transcript through `/career-ops intake`, confirmed by the candidate. The same values appear in `cv.md` → Education.
- `/career-ops find` searches with `field`, `research_interests`, `target_countries`, `intake` and `sources`.
- `/career-ops program` gates on `nationality`, `cgpa`, `tests` and `funding_required`. For a German program it converts the CGPA: 1 + 3 × (4.0 − 3.62) / (4.0 − 2.0) = 1.57 (estimate).
- `/career-ops sop` and `/career-ops professor` cite only what `cv.md` says: the thesis, the lab work and the workshop paper.

Do not copy these values. Use them to see the shape your own files should have.
