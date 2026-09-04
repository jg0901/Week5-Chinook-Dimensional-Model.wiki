## Business question answers

### Q1 — Top revenue by genre per country
 
**Rock is the top-revenue genre in 22 of 24 countries.**
 
| Genre ranked #1 | Countries |
|---|---|
| Rock | 22 |
| Alternative & Punk | 1 |
| TV Shows | 1 |
| Latin | 1 |
 
(25 rows across 24 countries — one country has a tie for first, so `RANK()`
correctly returns two rows for it.)
 
Leading markets, all on Rock:
 
| Country | Revenue | Units |
|---|---|---|
| USA | 155.43 | 157 |
| Canada | 105.93 | 107 |
| Brazil | 80.19 | 81 |
| France | 64.35 | 65 |
| Germany | 61.38 | 62 |
| United Kingdom | 36.63 | 37 |
 
Revenue equals exactly `$0.99 × units` in every row — no Rock track is
premium-priced.
 
#### The finding: purchases track the catalogue, not taste
 
Each genre's share of revenue closely matches its share of the catalogue:
 
| Genre | Tracks | % of catalogue | Revenue | % of revenue | Difference |
|---|---|---|---|---|---|
| Rock | 1,297 | 37.0 | 826.65 | 35.5 | −1.5 |
| Latin | 579 | 16.5 | 382.14 | 16.4 | −0.1 |
| Metal | 374 | 10.7 | 261.36 | 11.2 | +0.5 |
| Alternative & Punk | 332 | 9.5 | 241.56 | 10.4 | +0.9 |
| Jazz | 130 | 3.7 | 79.20 | 3.4 | −0.3 |
| TV Shows | 93 | 2.7 | 93.53 | 4.0 | +1.3 |
| Blues | 81 | 2.3 | 60.39 | 2.6 | +0.3 |
| Drama | 64 | 1.8 | 57.71 | 2.5 | +0.7 |
| Sci Fi & Fantasy | 26 | 0.7 | 39.80 | 1.7 | +1.0 |
 
Rock does not win because customers prefer it. It wins because it is 37% of
the catalogue. Every genre sells roughly in proportion to how many of its
tracks the store carries. The three non-Rock countries are single-customer
markets where one purchase decides the ranking.


### Q2 — Customer segmentation by spending tier

**Customers cannot be meaningfully segmented by spend.**

The brief's example thresholds (High > $50, Medium $20–50, Low < $20) place
all 59 customers in one tier — spend ranges only $36.64 to $49.62. We used
quartiles instead, which guarantee separation:

| Tier | Customers | Spend range | Revenue | % |
|---|---|---|---|---|
| Top 25% | 15 | 39.62 – 49.62 | 654.30 | 28.1% |
| Upper Mid | 15 | 37.62 – 39.62 | 584.30 | 25.1% |
| Lower Mid | 15 | 37.62 – 37.62 | 564.30 | 24.2% |
| Bottom 25% | 14 | 36.64 – 37.62 | 525.70 | 22.6% |

Four tiers, essentially equal revenue — against a typical retail pattern of
50–70% from the top quartile. **30 of 59 customers spent exactly $37.62** and
were split across three tiers by the bucketing, so the middle boundaries are
arbitrary.

We label the tiers "Top 25%" rather than "High" because `NTILE` measures
relative position, not an absolute threshold.

---

### Q3 — Monthly sales trend

**Flat, with no trend in either direction.**

Over the last two years (2024-01 to 2025-12): $928.11 revenue, 889 tracks,
163 orders — averaging $38.67 and 6.8 orders per month.

- 20 of 24 months: **exactly 38 tracks across exactly 7 orders**
- 16 of 24 months: revenue **exactly $37.62**
- 12 of 23 months: MoM growth **exactly 0.0%**

Only six months deviate, each for one of two reasons:

| Cause | Months |
|---|---|
| Premium content burst | 2024-07 (2 premium), 08 (10), 09 (18), 10 (5); 2025-11 (12), 12 (1) |
| Fewer tracks sold | 2024-09 (29), 2025-02 (28), 2025-04 (34) |

"Last 2 years" is anchored to the data's maximum date via a
`months_from_latest` column rather than a hardcoded date, so the view stays
correct if the data is extended.

---

### Q4 — Employee sales performance by quarter

**No sales employee outperforms another. The rankings measure customer
allocation.**
 
Across 20 quarters:
 
| Rep | Customers | Quarters won | Total revenue | Revenue / customer |
|---|---|---|---|---|
| Jane Peacock | 21 | 11 | 833.04 | 39.67 |
| Margaret Park | 20 | 8 | 775.40 | 38.77 |
| Steve Johnson | 18 | 4 | 720.16 | **40.01** |
 
(23 wins across 20 quarters — three quarters ended in ties, so `RANK()`
returns two rows for those.)
 
#### Two rankings, opposite orders
 
| By total revenue | By revenue per customer |
|---|---|
| 1. Jane Peacock | 1. **Steve Johnson** |
| 2. Margaret Park | 2. Jane Peacock |
| 3. Steve Johnson | 3. Margaret Park |
 
The rep who won the fewest quarters extracts the most from each account.
 
#### Share of revenue equals share of customers
 
| Rep | % of customers | % of revenue |
|---|---|---|
| Jane Peacock | 35.6 | 35.8 |
| Margaret Park | 33.9 | 33.3 |
| Steve Johnson | 30.5 | 30.9 |
 
Within 0.6 percentage points. Revenue is allocated, not earned. The books are
otherwise indistinguishable — every rep's customers bought **38 tracks across
7 orders** on average, the same signature seen at customer, month and country
level.
 
#### Why "quarters won" exaggerates the gap
 
Winning a quarter is a **threshold event** — first place or nothing. A rep
with a persistent small edge does not win slightly more often, they win
disproportionately more often, because the edge tips every close quarter their
way.
 
Jane holds five percentage points more customers than Steve and converts that
into 55% of wins against his 20%. Quarters won is in exact book-size order:
21 > 20 > 18 produces 11 > 8 > 4.

---

### Q5 — Popular tracks by quantity sold

**No track sold more than twice.**

| | Tracks | % of catalog |
|---|---|---|
| Sold 2 units | 256 | 7.3% |
| Sold 1 unit | 1,728 | 49.3% |
| **Never sold** | **1,519** | **43.4%** |
| Catalog total | 3,503 | |

A "top 20" is an arbitrary slice of the 256 tracks tied at the maximum. Our
first ranking surfaced eight TV episodes at the top purely because the
tiebreak sorted on revenue, favouring $1.99 video over $0.99 audio — changing
the tiebreak produces a different, equally valid list.

**The real finding at this grain: 43% of the catalog has never been
purchased.** That is our beyond-revenue theme — catalog coverage rather than
sales.

---

### Q6 — Regional pricing insights

**Unit prices do not differ by region.** One global price list, two price
points.

| Country | Customers | Units | Revenue | Premium units | Avg price |
|---|---|---|---|---|---|
| USA | 13 | 494 | 523.06 | 34 | 1.0588 |
| Germany | 4 | 152 | 156.48 | 6 | 1.0295 |
| France | 5 | 190 | 195.10 | 7 | 1.0268 |
| Brazil | 5 | 190 | 190.10 | 2 | 1.0005 |
| Canada | 8 | 304 | 303.96 | 3 | 0.9999 |
| UK | 3 | 114 | 112.86 | 0 | **0.9900** |

Average price is an **identity**, not a correlation:

```
avg_price = 0.99 + 0.01 × (% of units that were premium)
```

It reproduces every country's average to four decimals with no residual. The
UK proves it cleanest — zero video purchases, average exactly $0.99.

Underneath, `units = 38 × customers` in every country, so country revenue is a
direct function of headcount. The USA does not lead because Americans buy
more; it leads because 13 of 59 customers live there.