<img src="https://github.com/rodneykinney/quisp/blob/master/examples/WorldPopulation.png" width="400" height="400">

    import quisp.Plot._
    area(List(502, 635, 809, 947, 1402, 3634, 5268))
      .yAxis.title.text("Millions")
      .title.text("Worldwide population by Region")
      .xAxis.categories("1750", "1800", "1850", "1900", "1950", "1999", "2050")
      .series(0).name("Asia")
      .addSeries(List(106, 107, 111, 133, 221, 767, 1766))
      .series(1).name("Europe")
      .addSeries(List(163, 203, 276, 408, 547, 729, 628))
      .series(2).name("Africa")
      .addSeries(List(18, 31, 54, 156, 339, 818, 1201))
      .series(3).name("America")
      .addSeries(List(2, 2, 2, 6, 13, 30, 46))
      .series(4).name("Oceana")
      .defaultSettings.stacked
      .defaultSettings.lineWidth(1)