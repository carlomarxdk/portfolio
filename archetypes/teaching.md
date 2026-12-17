---
# A course, a supervised project, or a community service.  New file: hugo new teaching/items/YYYYMM_short-name.md
date: {{ now.Format "2006-01-02" }}   # when it happens (only the year shows); future dates are fine
title: ""                             # course or project title; for service, the edition, e.g. "NeurIPS 2026"
course_type: service                  # one of: teaching, supervision, service
course_url: ""                        # optional: course, project or call page

# --- service only ---
service_kind: journal-review          # one of: committee, chair, journal-review, conference-review, ethics-review
series: ""                            # the journal or conference; same series in one year merges into one row (×N)
# role: ""                            # optional: more specific than the kind, e.g. "Session Chair (Machine Learning & AI)"
# cv_note: ""                         # optional: extra detail for the CV

# --- teaching only ---
# role: "Teaching Assistant"
# venue: "Technical University of Denmark"
# venue_url: "https://dtu.dk"

# --- supervision only ---
# supervision_kind: msc-thesis        # one of: msc-thesis, term-project
# venue: "Technical University of Denmark"
# venue_url: "https://dtu.dk"
---
