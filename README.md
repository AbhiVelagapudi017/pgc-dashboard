# PGC Content Performance


Question: which PGC accounts and content types should a short-video
platform invest in next?

What I did: collected 40 public TikTok posts from 5 accounts (news,
sports, food) and built a dashboard that compares them by median
engagement rate and views per follower. Built with Claude Code; I
chose the metrics and the shortlist rule.

Finding: washingtonpost was the only account above its category
median on both engagement (7.8% vs 6.3%) and views per follower
(1.4x). I would test news publishers like it first, but not commit
budget yet.

Limits: 8 posts per account, posts measured within a week of
posting, rounded counts, and one account in sports so it can't be
compared. Next: re-measure after a week, add more accounts per
category, and add format labels.

![Shortlist](shortlist.png)


A small local web app that compares creators and content formats using public TikTok post data that you record by hand in a CSV. It helps answer one question: **which creators and formats should we invest in next?**

The whole app is `index.html`, with no build step and no dependencies.

```
index.html               the app
data/template.csv        blank template (header row only)
data/posts.csv           your data (loaded automatically)
data/posts_label.txt     optional one-line description, shown as a banner above the data
```

## Run it

1. Put your data in `data/posts.csv`. To start from scratch, copy `data/template.csv`.
2. Start a local server in this folder (Python 3 is the only requirement):
   ```bash
   python3 -m http.server 8000
   ```
3. Open <http://localhost:8000>.

**Workflow:** add rows to `data/posts.csv`, save the file, click **Reload**, pick a **Category**, review the **Shortlist** tab, add notes, then click **Export shortlist CSV**.

- `data/posts_label.txt` describes the data. Its text is shown in a blue banner and copied into the `data_label` column of every export. Edit it whenever the data changes.
- **Open CSV…** loads any CSV from your computer instead. **Reload** reads that file again; if your browser refuses, pick the file again.
- Opening `index.html` directly (by double-clicking it) can't read `data/posts.csv` automatically, but **Open CSV…** still works.
- Notes and the "Min posts to judge" setting are saved in this browser's local storage. They go into the exported CSV, so keep the export as your record.

## The CSV

The header row must contain these columns (any order; letter case and spaces vs `_` don't matter). `account` and `handle` are accepted for `creator`, and `video_url` and `url` are accepted for `post_url`.

| Column | What to enter |
|---|---|
| `creator` | The creator's handle. Spell it the same way every time. |
| `category` | Your category label, e.g. `Food`. This drives the filter and the shortlist baselines. |
| `post_url` | The post's URL. Each post must appear only once. |
| `post_date` | The date the post went up, as `YYYY-MM-DD`. |
| `date_recorded` | The date you copied the numbers, as `YYYY-MM-DD`. |
| `format` | *Optional column.* Your format label, e.g. `tutorial`, `skit`, `talking head`. Any text is fine; keep the spelling consistent. |
| `length_seconds` | Video length in seconds (decimals allowed). |
| `followers` | *Optional column.* The creator's follower count on the day you recorded the post, in any format described in "Count formats" below. |
| `views`, `likes`, `comments`, `shares` | Counts, in any format described in "Count formats" below. |

Use commas between columns. Wrap a value in double quotes if it contains a comma.

### Optional columns, and what goes missing without them

`format` and `followers` can be left out of the file entirely. If either column is present, every row needs a value in it. When a column is absent, the views that need it show a message instead of being filled with guesses:

| Missing column | What can't be built |
|---|---|
| `format` | Formats tab: "By format" and "By format and length" show **"No format data"**. "By length" still works. The shortlist still runs, with creators only; format candidates appear once a `format` column is added. |
| `followers` | The "Median views ÷ followers" column everywhere, and the **whole shortlist**, because its rule needs views ÷ followers. The rule isn't loosened automatically. |

### Count formats

`followers`, `views`, `likes`, `comments` and `shares` can be written in any of these ways:

| You write | Read as | Exact? |
|---|---|---|
| `1200000` | 1,200,000 | exact |
| `"1,200,000"` | 1,200,000 | exact (the commas must be in groups of three) |
| `1.2M`, `1.2m` | 1,200,000 | **rounded** |
| `45.3K`, `45.3k` | 45,300 | **rounded** |
| `2B` | 2,000,000,000 | **rounded** |

- **A number containing commas must be wrapped in double quotes** (`"1,200,000"`). Without the quotes, the commas split the number into extra columns. The app spots this because the row then has more values than the header, and it reports an error instead of reading shifted columns. Spreadsheet apps add the quotes automatically when they save a CSV.
- `K`/`M`/`B` values are converted by multiplying (`1.2M` → 1.2 × 1,000,000 = 1,200,000), with no guessing of the hidden digits.
- Values like `1,2`, `12,00`, `1.2` (a decimal without a suffix), `-5` or `1.2KM` count as errors.

**Rounded counts make metrics approximate.** A displayed `1.2M` could be anything from roughly 1,150,000 to 1,299,999, depending on whether TikTok rounds or cuts off the hidden digits. The smaller the displayed number, the bigger the possible error: up to about 8% for `1.2M`, around 10% for `1.0K`, and under 1% for `45.3K`. Any engagement rate or views ÷ followers calculated from a rounded count is approximate to the same degree, and so is any median that includes such a post. When the numbers you're comparing are close, record the exact count instead, which you can usually find by opening the post.

## Data checks

Everything found appears in the **Data issues** tab, with the line number (the header row is line 1).

**Errors.** The row is left out of every metric:
- A required value is empty.
- The row has more values than the header (usually an unquoted number containing commas).
- `length_seconds` isn't a positive number, or a count can't be read (see "Count formats" above).
- `views` or `followers` is 0, which would mean dividing by zero.
- `likes`, `comments` or `shares` is higher than `views`, and all of those values are exact.
- A date isn't a real `YYYY-MM-DD` date.
- `date_recorded` is earlier than `post_date`.
- The `post_url` has already appeared on an earlier line.

**Rounded.** The row is still used, but marked `≈ rounded`. The Data issues tab lists every post that used a `K`/`M`/`B` value and shows what it was converted to.

**Warnings.** The row is still used:
- After converting rounded counts, `likes`, `comments` or `shares` is higher than `views`. This is a warning rather than an error, because rounding alone can cause it.
- It was recorded fewer than 7 days after posting, so its views are probably still growing.
- The same format, category or creator is spelled more than one way (e.g. `tutorial` vs `Tutorial`). These are **not** merged automatically, so fix the spelling in the CSV.
- A creator appears in more than one category. They're shown once for each category.

Nothing is fixed silently: the app never changes your values.

## How each metric is calculated

All metrics use only rows without errors, after the category filter is applied.

**Per post**

- **Engagement rate (ER)** = (likes + comments + shares) ÷ views
- **Views ÷ followers** = views ÷ the followers value on the same row

**Per group** (a creator, a format, a length bucket, or a format × length combination)

| Metric | Calculation |
|---|---|
| Posts | The number of valid rows in the group. |
| Median views | The median of `views` across the group's posts. Shown as a raw number. |
| Median engagement rate | The **median of the per-post engagement rates**. It isn't total interactions ÷ total views, so one viral post can't dominate it. |
| Median views ÷ followers | The median of the per-post views ÷ followers values. It shows reach relative to audience size, so creators of different sizes can be compared. **Shown as a percentage with one decimal**: 0.004 is shown as `0.4%`, meaning the typical post got views equal to 0.4% of the follower count. Values below 0.05% display as `0.0%`. The underlying value isn't rounded, and the shortlist compares the unrounded values. |
| Posts / week | Posts ÷ weeks, where weeks = (days from the group's first `post_date` to its last, counting both days) ÷ 7, with a minimum of 1 week. **This measures how often you logged posts, not how often the creator actually posts**, because you only record some of their posts. |

The median is the middle value when the values are sorted. With an even count, it's the average of the two middle values.

### Length buckets

Each bucket **includes its lower bound and excludes its upper bound**:

| Bucket | Range | Exact boundary values |
|---|---|---|
| under 15s | 0 < length < 15 | 14.9s is here |
| 15s to under 30s | 15 ≤ length < 30 | **15s is here** |
| 30s to under 60s | 30 ≤ length < 60 | **30s is here** |
| 60s to under 3 min | 60 ≤ length < 180 | **60s is here** |
| 3 min or longer | length ≥ 180 | **180s is here** |

## Shortlist rule

Creators and formats are judged **separately within each category**:

1. **Category baseline:** the median per-post ER and the median per-post views ÷ followers across *all* valid posts in that category.
2. A creator (or a format) within that category is **shortlisted if both** of these hold:
   - its median ER is **strictly above** the category's median ER, **and**
   - its median views ÷ followers is **strictly above** the category's median views ÷ followers.
3. Median views is shown as a raw number, but it isn't part of the rule.
4. Format isn't needed. Without a `format` column, only creators are shortlisted. Follower counts are needed.

**A category with only one creator can never produce a shortlisted creator.** That creator's medians are the category medians, so they can't be strictly above them. The same applies to formats when a category has only one format. Add more creators to the category for a real comparison.

**Reason** gives the group's value, the category median, and the ratio between them for both measures, plus the median views and the number of posts.

**Warnings** on a shortlisted row:
- **Too few posts to judge:** the group has fewer posts than **Min posts to judge** (default 5, which you can change in the header).
- **Small category baseline:** the whole category has fewer posts than that minimum.
- **Recent posts:** some of the group's posts were recorded fewer than 7 days after posting.
- **Rounded counts:** some of the group's posts used `K`/`M`/`B` values, so its metrics are approximate. The Creators and Formats tables show the same note, e.g. "≈ 2 of 7 post(s) use rounded counts".

Groups with too few posts are still listed (with the warning) so you can see promising leads. They're sorted below the groups that have enough posts. Within each type (creators, then formats), rows are sorted by the weaker of the two ratios, so a row only ranks high if it's strong on both measures.

When **All categories** is selected, the shortlist shows every category, each against its own baseline. The Formats tab, however, then mixes categories together and shows a warning, so pick one category for a fair format comparison.

### Export columns

`type, name, category, posts, median_views, median_engagement_rate, median_views_per_follower, posts_per_week, posts_with_rounded_counts, category_median_engagement_rate, category_median_views_per_follower, reason, warning, notes, category_filter, data_source, data_label, exported_on`

Rates are exported as decimals (`0.0562` = 5.62%), including views ÷ followers (`0.0024` = 0.24%, shown in the app as `0.2%`).

## Limits worth knowing

- These are public counts copied by hand, so the data contains no watch time, completion rate or follower growth.
- Rounded counts (`1.2M`) make every metric built from them approximate (see "Count formats").
- `followers` is whatever you recorded on each row. If you record it on different days, reach comparisons shift slightly.
- With only a few posts per group, medians move a lot when you add a row. Take the "too few posts" warning seriously.
