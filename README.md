# Google Online Assessment Questions: The Real Format, Past Questions Mapped to LeetCode, 7 Patterns to Drill, and Where to Practice (Free Options vs AlgoMonster's Lifetime Plan)

Google's online assessment is usually **two coding questions in 60 to 90 minutes**, taken alone on HackerRank or Google's own platform, graded automatically against hidden test cases with no interviewer watching. It goes mainly to direct applicants for intern and new-grad software engineering roles, and it's the filter between your application and the technical phone screen. This guide covers the exact format, real past questions reported by candidates from the 2018–2021 batches with their closest LeetCode matches, the seven patterns that cover most tests, and an honest comparison of prep options, including AlgoMonster's plans.

> **Quick take:** If you want structured prep, start with AlgoMonster's free plan, and take Pro Lifetime if the price works for you; a recent promotion listed it at **$189 one-time** (an extra-10% code briefly brought it to $170.10). If you'd rather spend nothing, the LeetCode mappings in this article plus a free question list elsewhere will carry you. 👉 [Check AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)

## The plans, side by side

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Limited access to the pattern library; upgrade anytime | $0 | — | [Start with the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro (annual) | 500+ lessons, 1,000+ illustrations, 3,000+ editorials; company question banks from Google, Meta, Amazon and others, updated monthly; flowcharts, ~48 code templates, speedrun drills, AI coding interview practice, AI teaching assistant, Discord community | Shown at checkout | Annual | [View Pro's current annual price](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Everything in Pro (including Foundation, Low-Level Design, LLM Fundamentals, Agentic Workflows) plus free updates to that content; a curated set of 300 problems | Listed at $189 in a recent promotion; regular price may differ | One-time | [See the current Lifetime offer](https://algo.monster/special-offer?fpr=li69) |

Two caveats before you buy. Specialized courses built with external partners, such as Quant SWE Interview Prep, are sold separately and not part of any plan above. And AlgoMonster's promotional windows come and go; the special-offer page itself says it comes down after each promotion ends. Confirm the live price on the page rather than relying on any number quoted in an article, this one included. 👉 [See the current Lifetime offer on the special-offer page](https://algo.monster/special-offer?fpr=li69)

## The format: what the test actually looks like

|  | What to expect |
| --- | --- |
| Questions | Two, in most reports |
| Time | 60 to 90 minutes for both, including reading and testing |
| Platform | HackerRank, or Google's own coding platform |
| Languages | Python, Java, C++, Go, and a few others |
| Scoring | Hidden test cases per question; the pass bar is not published |
| Interviewer | None; the test is automated |

A few details that change how you should run the session:

- **The clock starts when you open the link.** You get a short window after the invite arrives, and once you open it the timer runs. Only open the link when you have a full 90 minutes ahead of you.
- **Both questions matter.** Google doesn't publish the pass bar, but candidate reports consistently say you need to pass most hidden tests on both questions. Solving one perfectly and bombing the other is a risky position.
- **Partial credit is scarce on hard hidden tests.** Reports from 2025–2026 test-takers describe hard questions where almost nothing is awarded for a partially correct solution, so complexity matters, not just output.
- **Statements run longer than LeetCode's.** Questions are standard DSA underneath, but they're wrapped in workplace scenarios with more constraints to parse.
- **Google is piloting new interview formats** (AI assistant available, a round on reading and improving existing code), but reports say the OA itself is unchanged in those trials.
- **Non-engineering roles get a different assessment.** Sales and similar roles receive a role-knowledge or work-style test, not coding.

## Who gets the OA, and who skips it

Direct applicants for intern and new-grad SWE roles are the main recipients. Candidates who come through a referral or a recruiter, and experienced engineers, usually go straight to the technical phone screen. Two practical consequences: if you're applying cold, plan your prep around the OA, because it's your first real gate. If you're applying through a referral, don't assume you'll get one; your first timed test may be the phone screen itself.

## Real Google OA questions reported by candidates (2018–2021)

Google doesn't publish its OA questions and rotates them between batches, so treat everything below as candidate-reported history, useful for calibrating difficulty and style, not as a currently circulating bank. The list is compiled from LeetCode discuss threads and prep-site archives covering US/EU batches.

| Batch | Reported question | Closest LeetCode problem |
| --- | --- | --- |
| 2020 | Min Amplitude (change up to 3 elements to minimize the range) | — |
| 2020 | Ways to Split String | — |
| 2019 | Compare Strings | 1170. Compare Strings by Frequency of the Smallest Character |
| 2019 | Largest Subarray Length K | 239. Sliding Window Maximum |
| 2019 | Maximum Time | — |
| 2019 | Most Booked Hotel Room | — |
| 2019 | Watering Flowers 2.0 | — |
| 2019 | Time to Type a String | 1165. Single-Row Keyboard |
| 2019 | Min Number of Chairs | 253. Meeting Rooms II |
| 2019 | Maximum Level Sum of a Binary Tree | 1161. Maximum Level Sum of a Binary Tree |
| 2019 | Minimum Domino Rotations For Equal Row | 1007. Minimum Domino Rotations For Equal Row |
| 2019 | K Closest Points to Origin | 973. K Closest Points to Origin |
| 2018 | Min Abs Difference of Server Loads | 1049. Last Stone Weight II |
| 2021 | Min Decreasing Partitions (split array into strictly decreasing subsequences, minimize count) | — |
| 2021 | Max Area Serving Cake (largest equal piece for N guests) | binary search on answer |
| 2021 | Rose Garden (earliest day for n bouquets of k adjacent blooms) | 1482. Minimum Number of Days to Make m Bouquets (same mechanic) |
| 2021 | Key Formatting | 482. License Key Formatting |
| 2021 | Fill 2D Array (magic square with 1 to n²) | — |
| 2021 | Pick Up Coupons (min consecutive coupons to win, −1 if impossible) | — |

A few of these are worth knowing in detail because they show the flavor. Min Amplitude gives you `[-1, 3, -1, 8, 5, 4]` and allows changing up to 3 elements; the answer is 2. Rose Garden with `a = [1, 2, 4, 9, 3, 4, 1]`, k = 2, n = 2 returns day 4, and the official-style solution is a day-by-day simulation of which roses bloom. Max Area Serving Cake with radii `[1, 1, 1, 2, 2, 3]` and 6 guests returns 7.0686, because each guest gets a quarter of the radius-3 cake's area and the radius-2 cakes cover the rest. Key Formatting asks for O(n): given `'2-4A0r7-4k'` and K = 4, return `'24A0-R74K'`.

## The 7 patterns that cover most tests

| Pattern | The tell | Practice (LeetCode) |
| --- | --- | --- |
| Matrix Traversal | a grid, plus "islands", "spread", or "reach the border" | 200 Number of Islands (M), 1020 Number of Enclaves (M), 994 Rotting Oranges (M) |
| Tree DFS | a tree and a question about a path or depth | 112 Path Sum (E), 543 Diameter of Binary Tree (E), 236 Lowest Common Ancestor (M) |
| Graphs / Topological Sort | nodes and edges; "before", "requires", "fewest steps" | 1971 Find if Path Exists in Graph (E), 207 Course Schedule (M), 127 Word Ladder (H) |
| Prefix Sum + hash map | "subarray", "sum", "multiple of k" | 560 Subarray Sum Equals K (M), 974 Subarray Sums Divisible by K (M), 523 Continuous Subarray Sum (M) |
| Sliding Window | "contiguous", "longest", "at most k" | 3 Longest Substring Without Repeating Characters (M), 1004 Max Consecutive Ones III (M), 904 Fruit Into Baskets (M) |
| Simulation | a list of rules and a sequence of moves | 54 Spiral Matrix (M), 289 Game of Life (M), 874 Walking Robot Simulation (M) |
| In-place Reversal | a linked list and O(1) extra space | 206 Reverse Linked List (E), 92 Reverse Linked List II (M), 25 Reverse Nodes in k-Group (H) |

Recent candidate reports add a few harder appearances: shortest path in a weighted grid (Dijkstra or 0-1 BFS), counting valid bracket substrings, and a simplified LRU cache. AlgoMonster publishes its question-type statistics broken down by company, refreshed monthly, which is handy for judging how much weight each pattern carries at Google specifically. 👉 [See AlgoMonster's company-by-company question stats](https://algo.monster/problems/stats?fpr=li69)

## How to actually run the 90 minutes

- **Budget 45 minutes per question.** Timebox it, and if you're stuck past roughly 20 minutes, submit a correct brute force if the constraints allow, then optimize.
- **Read each statement twice.** The scenario wrapper is where most misreads happen.
- **Write your own edge cases before submitting.** Hidden tests love boundary values; candidates who dry-run one invented edge case before each submit catch most of them.
- **Respect the constraints.** A default O(n²) fails immediately when n reaches 100,000, and reports flag this as the most common silent killer.
- **Don't sink 40 minutes into over-optimizing question one.** Candidates report more failures from a crushed second question than from an imperfect first.
- **Preview the platform beforehand.** Know where the run button and custom-test input are before the timer starts, and confirm your language template compiles.

## Other prep options, in plain terms

- **aonecode.com** lists a set of Google OA questions free on its site, several with an online judge; its paid side is one-on-one tutoring with ex-Google and ex-Facebook engineers. Good for free problem statements; tutoring pricing isn't listed publicly.
- **swe180.com** sells 4 Google-style practice sets, 2 problems each with a 45-minute limit and hidden test cases, unlocked via a 30-day Google pass or a subscription. Its claim that "passing the OA guarantees an interview" is a marketing claim, not a Google policy; the underlying observation that most candidates are filtered at the OA stage matches candidate reports.
- **designgurus.io** sells Grokking the Coding Interview, all 42 patterns, for **$79 one-time**, plus a timed Grokking 75 edition and a Google-specific course.
- **placementpapers.app** offers a free format breakdown and an 8-week prep plan (arrays and hashing → trees and graphs → DP and greedy → timed mocks → weak-topic repair).

If you're on a zero budget, the free aonecode list plus the LeetCode mappings in this article are genuinely enough to start. What AlgoMonster adds is structure: a flowchart that maps any new problem to a pattern, templates, and a curated ~300-problem set instead of an open-ended grind, which matters most if you have limited evenings.

## FAQ

**How many questions are on the Google OA?** Two in most reports, occasionally one. Plan for two.

**What score do I need to pass?** Google doesn't publish the bar. Candidate reports say both questions need to pass most hidden tests.

**What happens after passing?** Technical phone screen, then onsite rounds, then hiring committee review. The OA result determines whether you get the phone screen at all.

**I was referred. Do I still get an OA?** Usually not; referrals and experienced hires typically skip straight to the phone screen.

**Does Google's new AI-assisted interview process change the OA?** Reports from the pilot period say the OA itself is unchanged.

## Where that leaves you

If your only need is practice problems and you have more time than money, work through the batch mappings above, then the 7-pattern table; that's free and targeted. If you want a guided path and a modest budget, AlgoMonster's free plan tells you within an evening whether its style works for you, and the annual Pro covers a single recruiting season. If you expect to be job-hunting again within a couple of years, Pro Lifetime makes more sense than paying annually twice, and it was listed at $189 in the most recent promotion. Before checking out, confirm three things on the page: the current price, whether any promo code field is active, and the refund terms, since they aren't summarized in the material I reviewed. 👉 [Check AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)
