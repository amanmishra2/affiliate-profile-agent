# Affiliate profile agent: weekly AI-proposed tests on 120 therapist directory profiles

> A write-up of a system I built at a two-sided mental-health marketplace. It ran inside company systems, so the code isn't public.

I built a weekly test loop for 120 therapist profiles on a large online therapist directory, our affiliate channel. An AI model proposes edits for a test group, a person approves every change before it goes live, and someone runs the loop by hand each week. It drove 500+ mid-funnel inquiries, 150+ qualified opportunities and +$200K ARR (annual recurring revenue).

## The problem

The marketplace listed 120 therapist profiles on a large online therapist directory, our affiliate channel. Each profile is a page that brings in client inquiries. The directory's dashboard counts how often a profile shows up in search results, how often it's viewed, and the calls, emails and website visits it brings in.

The open question each week was which profile changes bring in more inquiries. Answering it meant knowing the live state of every profile, measuring what happened after a change, and comparing against profiles that didn't change. It also meant keeping a record, so each week starts from everything already tried.

## How it works

```mermaid
flowchart LR
    A["Scrape live profiles"] --> B["Scrape weekly metrics"]
    B --> C["AI analysis of week-over-week changes (Gemini)"]
    H["Control group: unchanged"] -.-> C
    C --> D["Proposed edits for the test group"]
    D --> E["Human review and approval"]
    E --> F["Apply to live profiles"]
    F --> G["Log the experiment"]
    G --> A
```

1. **Scrape.** A Playwright script reads the live state of every managed profile.
2. **Measure.** We scrape the week's metrics from the directory's dashboard: search-result views, profile views, calls, emails and website visits.
3. **Analyze and propose.** Gemini compares this week's metrics with last week's and proposes edits for the profiles in the test group. The control group stays unchanged as the baseline.
4. **Review.** A person reads the weekly report and the list of proposed edits.
5. **Apply.** Only the approved edits go to the live profiles, again through Playwright.
6. **Log.** Every applied experiment is written to a SQLite database that keeps profile state, experiments, changes, metrics and run history, so next week's analysis has the whole record.

## Where people stay in the loop

- **No live change without approval.** Nothing on a live profile changes until a person has reviewed the proposed edits and approved them. The AI proposes; it never publishes.
- **Run by hand each week.** Someone starts each weekly run, reads the report and decides when to apply. There's no scheduler.
- **Test and control are written down.** Which profiles are in the test group and which stay as the control is recorded, never implied.
- **Every experiment is logged.** Each week's analysis sees the full history of what was tested.
- **Coding agents stay out of live systems.** The project's rules bar AI coding agents and automated test runs from running scrapers or live profile updates. Code changes are checked offline first.
- **A run at a time.** Overlapping runs could collide in the browser or repeat a live action, so the rule is to start a run only after the last has finished.

## Results

The loop drove 500+ mid-funnel inquiries, 150+ qualified opportunities and +$200K ARR. It has been running for more than 9 months.

## Stack

Python · Playwright · Gemini API · SQLite

## What I'd change

- **Follow each test past the directory's counts.** The loop measures views, calls, emails and website visits. I'd link each experiment to the qualified opportunities and revenue it led to.
- **Lock against overlapping runs.** Running the steps side by side can collide in the browser or repeat a live action, and the guard is a rule to wait for each run to finish. I'd add a lock so a new run can't start while another is going.

## Related

- [Lead scoring and routing](https://github.com/amanmishra2/lead-scoring-and-routing): patients from the affiliate channel were among the lead sources that system routed.
