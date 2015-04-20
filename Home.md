See other wiki pages for more complex examples.

<img src="https://github.com/rodneykinney/quisp/blob/master/examples/Simple.png" height=300 width=300>

    import quisp.Plot._
    line(0 to 100, (i: Double) => math.sin(i * .04 * math.Pi)).yAxis.range(-1,1)
