# I build tools for people who keep data centers running.

My experience checking temperature sensors in the field shapes how I write software. I want the person walking down the aisle to know which rack to check, why it matters and what to measure.

## [Dead Zone Mapper](https://micahalaniz.github.io/dead-zone-mapper-demo/)

<a href="https://micahalaniz.github.io/dead-zone-mapper-demo/Dead-Zone-Mapper.mp4"><img align="right" width="190" alt="Watch the 90-second Dead Zone Mapper walkthrough" src="https://micahalaniz.github.io/dead-zone-mapper-demo/Cover.jpg"></a>

**One sensor goes offline. Which racks just lost coverage?**

In a simulated hall with 616 racks, I traced one sensor failure to 12 newly uncovered racks carrying 112 kW. The [site handoff](https://github.com/micahalaniz/dead-zone-mapper-demo/blob/main/handoff.csv) lists each rack and leaves room for readings at three heights.

In the smaller 88-rack demo, you can take sensors offline yourself. Try the worst pair to see where the proposed layout still falls short.

[Explore the interactive map](https://micahalaniz.github.io/dead-zone-mapper-demo/) · [Watch the 90-second video](https://micahalaniz.github.io/dead-zone-mapper-demo/Dead-Zone-Mapper.mp4)

<br clear="right">

### How I checked the results

I wrote a [Python script](https://github.com/micahalaniz/dead-zone-mapper-demo/blob/main/verify.py) to calculate coverage independently from rack and sensor positions. All 14,608 rack counts matched across 166 scenarios. The demo distinguishes direct sample readings from estimates so you can see what still needs a field check.

[See the project and reproduce the tests](https://github.com/micahalaniz/dead-zone-mapper-demo#reproduce-the-coverage-check)

I'm interested in remote work building monitoring tools and helping teams troubleshoot data center issues. [Connect on LinkedIn](https://www.linkedin.com/in/micahalaniz/).
