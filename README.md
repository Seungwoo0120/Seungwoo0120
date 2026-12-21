# SeungWoo Noh

I study Computer Engineering at **The University of Hong Kong** and build backend tools and robotics software. At **i4 Technology**, I worked on a simulator for planning robot routes.

**[Portfolio](https://seungwoo-portfolio-flax.vercel.app/)** · [LinkedIn](https://www.linkedin.com/in/seungwoo-noh/) · [Project index](https://seungwoo-portfolio-flax.vercel.app/projects/)

[![Patrol Pro. The front sensor reading rises near a flame, while side and rear readings fall. Try the interactive illustration.](./patrol-pro.svg)](https://seungwoo-portfolio-flax.vercel.app/#patrol)

**Patrol Pro** · I built the Arduino fire detector for our team’s patrol robot. A flame made the front reading rise and the side and rear readings fall. I measured the baseline at each position and set separate thresholds.

[Move the flame](https://seungwoo-portfolio-flax.vercel.app/#patrol) · [See the hardware](https://seungwoo-portfolio-flax.vercel.app/projects/patrol-pro/) · [Watch the team demo](https://youtu.be/wIAHvmdjDIE)

## Both bids say 49¢. Would you trust the quote?

In my Python test, the market feed reports 48¢ at `10 ms` while my local order book says 49¢. Both show 49¢ at `20 ms`. The best bid alone can’t tell me whether the rest of the book is correct, so my replay waits for the full snapshot at `30 ms`.

[Step through the test](https://seungwoo-portfolio-flax.vercel.app/#orderbook) · [Python test](https://github.com/emanepe/elections/blob/99813a5c3f271a3ea474eed001df00fc913967ea/orderbook/test_diagnostics.py#L71-L84) · [Replay logic](https://github.com/emanepe/elections/blob/99813a5c3f271a3ea474eed001df00fc913967ea/orderbook/study.py#L120-L133)

## More work

- **HK Health Companion** · I preserved form input on failed saves and tested the retry flow. [Team PR #23](https://github.com/Seungwoo0120/Gen-AI-Hackathon/pull/23)
- **TutorCoach** · I updated the [PostgreSQL schema](https://github.com/hkucepai/PersonalizedAITutors/commit/e2b78271e92da397af7bb6cfcbfa1630fc5ad516) and added a [Docker Compose health check](https://github.com/hkucepai/PersonalizedAITutors/commit/f3b50397589cb050eef49d9ebf83da4d981a9b2c) for local development.
- **SignalForge** · I built a personal dashboard for comparing simulated strategy runs. [Try it](https://signalforge-beryl.vercel.app) · [Source](https://github.com/Seungwoo0120/signalforge)
