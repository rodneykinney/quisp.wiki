<img src="https://github.com/rodneykinney/quisp/blob/master/examples/BasicHistogram.png" height="400" width="400">

    import quisp.Plot._
    val rand = new scala.util.Random()
    def randomSum = (0 until 10).map(i => rand.nextDouble).sum - 5.0
    histogram((0 to 10000).map(i => randomSum))
      .title("Central Limit Theorem")

---

## Highcharts

<img src="https://github.com/rodneykinney/quisp/blob/master/examples/BasicHistogram-Hc.png" height="400" width="400">

    import quisp.highcharts.Plot._
    val rand = new scala.util.Random()
    def randomSum = (0 until 10).map(i => rand.nextDouble).sum - 5.0
    histogram((0 to 10000).map(i => randomSum))
      .title.text("Central Limit Theorem")
