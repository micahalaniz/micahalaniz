# Which racks should the site team check first?

When I’m checking sensors on a data center floor, a good handoff saves a lot of walking. I built Dead Zone Mapper so someone working remotely can narrow the search before a technician heads down the aisle.

## [Dead Zone Mapper](https://micahalaniz.github.io/dead-zone-mapper-demo/)

<a href="https://micahalaniz.github.io/dead-zone-mapper-demo/Dead-Zone-Mapper.mp4"><img align="right" width="190" alt="Watch the 90-second Dead Zone Mapper walkthrough" src="https://micahalaniz.github.io/dead-zone-mapper-demo/Cover.jpg"></a>

**One failed sensor. Twelve racks to check.**

In a simulated hall with 616 racks, I traced one sensor failure to 12 newly uncovered racks carrying 112 kW. The [site handoff](https://github.com/micahalaniz/dead-zone-mapper-demo/blob/main/handoff.csv) lists each rack and leaves room for readings at three heights.

In the smaller 88-rack demo, you can take sensors offline yourself. Try the worst pair to see where the proposed layout still falls short.

[Explore the interactive map](https://micahalaniz.github.io/dead-zone-mapper-demo/) · [Watch the 90-second video](https://micahalaniz.github.io/dead-zone-mapper-demo/Dead-Zone-Mapper.mp4)

<br clear="right">

### How I checked the results

I wrote a [Python script](https://github.com/micahalaniz/dead-zone-mapper-demo/blob/main/verify.py) to calculate coverage independently from rack and sensor positions. All 14,608 rack counts matched across 166 scenarios. The demo distinguishes direct sample readings from estimates so you can see what still needs a field check.

[See the project and reproduce the tests](https://github.com/micahalaniz/dead-zone-mapper-demo#reproduce-the-coverage-check)

I work with cooling controls, wireless sensor networks and alarm testing. I’m always happy to compare notes on remote troubleshooting. [Connect on LinkedIn](https://www.linkedin.com/in/micahalaniz/).
