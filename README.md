# PGC Content Performance Dashboard

Question: which PGC accounts should a short-video platform invest in
next?

What I did: collected 40 public TikTok posts from 5 accounts (news,
sports, food), measured on December 15 and again on December 22,
2026. I built a dashboard that compares accounts by median engagement
rate and views per follower, and shortlists accounts that beat their
category median on both. Built with Claude Code; I chose the metrics
and the shortlist rule.

Finding: washingtonpost is the strongest candidate. It beat its news
category median on both engagement (7.7% vs 6.6%) and views per
follower (2.6% vs 1.8%) in both measurements. foodnetwork also passed
this week, but only narrowly on engagement (6.2% vs 5.9%), and its
category looks skewed by tasty's unusually low views. I would test
news publishers like washingtonpost first and treat food as unproven.

Limits: 8 posts per account, rounded counts, no content-format data,
and sports has one account so it can't be compared.

Next steps: add more accounts per category and label content formats.

Related: [TikTok GamePlan "Catch Up" product teardown](TikTok-GamePlan-Catch-Up-Teardown.pdf)

![Shortlist](Shortlist.png)

## How to run

No install needed. In the project folder, run:

    python3 -m http.server 8000

Then open http://localhost:8000. The app reads data/posts.csv. After
you change the file, click Reload. You can also click Open CSV... to
pick a file directly.

## Data file (data/posts.csv)

One row per post. Columns:

- creator (or account): the account name
- category: for example news, sports, food
- post_url (or video_url): link to the post
- post_date: YYYY-MM-DD
- date_recorded: YYYY-MM-DD, the day the numbers were collected
- length_seconds: video length in seconds
- views, likes, comments, shares: counts
- followers: the account's follower count (optional)
- format: content format such as skit or tutorial (optional)

Counts can be plain numbers (1200000), numbers with commas in groups
of three in quotes ("1,200,000"), or rounded values with K, M or B
(1.2M). Rounded counts are marked as approximate everywhere they are
used, because TikTok's displayed number may be rounded.

## Data checks

Rows with problems are listed in the Data issues tab and left out of
the metrics. Nothing is silently fixed. Checks include: empty required
fields, numbers that are invalid or negative, unreadable dates, a
recorded date earlier than the post date, likes, comments or shares
above views, duplicate post URLs, and rows with more values than the
header (usually an unquoted comma). Posts recorded less than 7 days
after posting get a warning, because their views are probably still
growing.

## How the metrics work

- Engagement rate: (likes + comments + shares) / views for each post.
  An account's figure is the median across its posts, so one viral
  post does not dominate.
- Median views: the median of views across an account's posts.
- Median views / followers: the median of each post's views divided by
  the account's followers. It shows reach relative to audience size.
- Posts per week: logged posts divided by the weeks between the first
  and last post (minimum one week). It measures how often I logged
  posts, not how often the account posts.
- Length buckets: under 15s, 15s to under 30s, 30s to under 60s, 60s
  to under 3 min, 3 min or longer. A value exactly on a boundary goes
  in the higher bucket (15s is in 15s to under 30s).

## Shortlist rule

An account makes the shortlist only if it is strictly above its
category median on both engagement rate and views / followers.
Category medians are taken over all valid posts in that category.
Groups with fewer posts than the minimum (default 5) still appear but
get a warning. If the file has a format column, formats are
shortlisted the same way. Without it, only accounts are shortlisted.
A category with only one account cannot produce a shortlist entry,
because the account cannot beat its own median.

Your notes on each row are saved in the browser, and Export shortlist
CSV downloads the shortlist with your notes.

## Limitations

- Small sample: 8 posts per account is too few for firm conclusions.
- Counts are rounded, so metrics are approximate.
- Views grow over time, so compare posts recorded at similar ages.
- Hand-picked posts, not a random sample.
- Accounts differ in many ways besides category, so results show
  where to look first, not proof of what works.
