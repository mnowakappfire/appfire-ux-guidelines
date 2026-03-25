# Date and Time

> Source: [atlassian.design/foundations/content/date-time](https://atlassian.design/foundations/content/date-time)

Communicate date and time clearly and consistently. Date/time formatting is tied to a person's locale and account settings, handled by i18n libraries — never hardcode or manually localize.

## Date formats

Atlassian uses US date formatting (e.g. January 12, 2028). Four format lengths:

| Format | Example |
|---|---|
| **Full** | Sunday, August 14, 2028 |
| **Long** | November 8, 2008 |
| **Medium** | Sep 26, 1952 (abbreviated month; use when space is limited) |
| **Short** | 2028-10-22 (ISO 8601; avoid unless for data storage/sorting) |

**Month abbreviations:** First 3 letters (Jan, Feb, Mar…).
**Day abbreviations:** First 3 letters (Mon, Tue, Wed…).

### Rules

- Don't use ordinal numbers (1st, 2nd, 3rd) in dates.
- Use "to" for date ranges, not hyphens ("2014 to 2015"). Exception: financial years (FY2008-09).
- Use "and" if preceded by "between" ("between 2025 and 2026").

## Time formats

| Format | Example |
|---|---|
| **Full** | 3:30:10 p.m. Pacific Standard Time |
| **Long** | 11:18:30 p.m. PST |
| **Medium** | 8:50:28 a.m. |
| **Short** | 2:40 p.m. |

### 24-hour time

Use for serious communications (outages, security). Format: 00:00–23:59 with colon separator.

### Writing time

- Avoid leading zeros in timestamps ("5:29" not "05:29").
- Lowercase "a.m." and "p.m." with periods and a space before ("6:30 a.m.").
- Time ranges: single a.m./p.m. if same period ("6:30 to 10 p.m."); both if crossing ("10 a.m. to 2 p.m.").
- Use "noon"/"midday"/"midnight" instead of "12 am"/"12 pm".
- Avoid "fortnightly"/"bi-" — write "every 2 weeks", "twice a month", etc.

## Combined date and time

| Format | Example |
|---|---|
| **Full** | Wednesday, June 12, 2024 at 6:25:59 p.m. Eastern Standard Time |
| **Long** | April 25, 2027 at 9:05:32 p.m. PST |
| **Medium** | Sep 5, 1999, 1:25:59 a.m. |
| **Short** | 2028-10-22, 6:25 p.m. |

## Relative date and time

Use "ago" format for recent events. Round down to largest unit. Always provide actual timestamp via tooltip.

### Past

| Duration | Display | Compact |
|---|---|---|
| Last few seconds | just now | now |
| < 1 minute | a minute ago | 1 m |
| < 60 minutes | x minutes ago | X m |
| 60 minutes | 1 hour ago | 1 h |
| x hours | x hours ago | X h |
| 1 day | yesterday | 1 d |
| 2–6 days | x days ago | Truncated date |
| 7 days | 1 week ago | Truncated date |
| > 7 days | Full date stamp | Truncated date |

### Future

| Duration | Display | Compact |
|---|---|---|
| Next few seconds | shortly | now |
| < 1 minute | In 1 minute | in 1 m |
| < 60 minutes | In x minutes | in X m |
| 60 minutes | In 1 hour | in 1 hr |
| x hours | In x hours | in X hr |
| 1 day | tomorrow | Truncated date |
| 2–7 days | In x days | — |
| 7 days | In 1 week | — |
| > 7 days | Full date stamp | — |

## Style and punctuation

- Months and days are proper nouns (capitalized).
- Capitalize institutional holidays (Ramadan, Good Friday, MLK Day).
- Avoid apostrophes for years in UI; in casual writing: "the '70s".
