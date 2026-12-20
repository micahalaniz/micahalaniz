# Data center cooling controls and remote troubleshooting

I travel across the U.S. on a specialized team that handles difficult cooling controls escalations at hyperscale data centers. These three independent simulations show how I check the evidence, work with the site team and explain the options to a customer.

[Plan an expansion](https://micahalaniz.github.io/cooling-capacity-advisor/) · [Troubleshoot an alarm](https://micahalaniz.github.io/shift-zero-demo/) · [Find sensor gaps](https://micahalaniz.github.io/dead-zone-mapper-demo/)

## [Cooling Capacity Advisor](https://micahalaniz.github.io/cooling-capacity-advisor/)

**The customer wants 12 new racks. Can the hall carry them during maintenance?**

[![Cooling Capacity Advisor shows six of twelve proposed racks fitting with one cooling unit offline](https://micahalaniz.github.io/cooling-capacity-advisor/preview.png)](https://micahalaniz.github.io/cooling-capacity-advisor/)

All 12 fit with every unit running. Take one offline and the full proposal is 150 kW short. Six racks fit at the exact limit. Add a 10% planning margin and only two fit.

Try changing the shared plant limit before recommending another cooling unit. The app compares a phased rollout with full deployment and generates a customer brief with annual cooling electricity estimates, assumptions and field checks.

[Watch 36 seconds](https://micahalaniz.github.io/cooling-capacity-advisor/walkthrough.mp4) · [Run the study](https://micahalaniz.github.io/cooling-capacity-advisor/) · [Check the math](https://github.com/micahalaniz/cooling-capacity-advisor#model-boundary) · [See the automated tests](https://github.com/micahalaniz/cooling-capacity-advisor/actions/workflows/check.yml)

## [Shift Zero](https://micahalaniz.github.io/shift-zero-demo/)

<a href="https://micahalaniz.github.io/shift-zero-demo/"><img align="right" width="154" alt="Play Shift Zero, a three-case data center simulation" src="https://micahalaniz.github.io/shift-zero-demo/preview.jpg"></a>

**One rack reads 96°F. Does the customer need more cooling?**

Replay ten minutes of readings, compare the dashboard with field measurements and check the point mapping. Then decide what you would tell the customer.

I designed these three cases for people practicing remote technical support and technical sales interviews. Each ends with a sample handoff you can compare with your own.

[Watch 36 seconds](https://micahalaniz.github.io/shift-zero-demo/walkthrough.mp4) · [Try the challenge](https://micahalaniz.github.io/shift-zero-demo/) · [Inspect the cases and code](https://github.com/micahalaniz/shift-zero-demo)

<br clear="right">

## [Dead Zone Mapper](https://micahalaniz.github.io/dead-zone-mapper-demo/)

<a href="https://micahalaniz.github.io/dead-zone-mapper-demo/Dead-Zone-Mapper.mp4"><img align="right" width="190" alt="Watch the 90-second Dead Zone Mapper walkthrough" src="https://micahalaniz.github.io/dead-zone-mapper-demo/Cover.jpg"></a>

**One failed sensor. Twelve racks to check.**

In a simulated hall with 616 racks, I traced one sensor failure to 12 newly uncovered racks carrying 112 kW. The [site handoff](https://github.com/micahalaniz/dead-zone-mapper-demo/blob/main/handoff.csv) lists each rack and leaves room for readings at three heights.

In the smaller 88-rack demo, you can take sensors offline yourself. Try the worst pair to see where the proposed layout still falls short.

[Explore the interactive map](https://micahalaniz.github.io/dead-zone-mapper-demo/) · [Watch the 90-second video](https://micahalaniz.github.io/dead-zone-mapper-demo/Dead-Zone-Mapper.mp4)

<br clear="right">

### How I checked the results

[![Verify demo](https://github.com/micahalaniz/dead-zone-mapper-demo/actions/workflows/verify.yml/badge.svg)](https://github.com/micahalaniz/dead-zone-mapper-demo/actions/workflows/verify.yml)

I wrote a [Python script](https://github.com/micahalaniz/dead-zone-mapper-demo/blob/main/verify.py) to calculate coverage independently from rack and sensor positions. All 14,608 rack counts matched across 166 scenarios. The demo distinguishes direct sample readings from estimates so you can see what still needs a field check.

[See the project and reproduce the tests](https://github.com/micahalaniz/dead-zone-mapper-demo#reproduce-the-coverage-check)

My field work focuses on Water Sled and iCOM-S systems, wireless sensor networks and alarm testing. I enjoy connecting people working remotely with the technicians on site. [Connect on LinkedIn](https://www.linkedin.com/in/micahalaniz/).
