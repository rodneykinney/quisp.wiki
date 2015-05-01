<img src="https://github.com/rodneykinney/quisp/blob/master/examples/CityTemperatures.png" height="400" width="400">

    import quisp.Plot._
    import quisp.enums._
    line(months, tokyo)
        .title("Monthly Average Temperatures")
        .legend.enabled(true)
        .xAxis.categorical(true)
        .yAxis.label("Temperature")
        .series(0).name("Tokyo")
        .series(0).markerOptions.symbol(FlotSymbol.circle)
        .addSeries(months, newYork)
        .series(1).name("New York")
        .series(1).markerOptions.symbol(FlotSymbol.square)
        .addSeries(months, berlin)
        .series(2).name("Berlin")
        .series(2).markerOptions.symbol(FlotSymbol.diamond)
        .addSeries(months, london)
        .series(3).name("London")
        .series(3).markerOptions.symbol(FlotSymbol.cross)

---
##Highcharts

<img src="https://github.com/rodneykinney/quisp/blob/master/examples/CityTemperatures-Hc.png" height="400" width="400">

    import quisp.highcharts.Plot._
    import quisp.enums._
    line(tokyo)
      .xAxis.categories(months: _*)
      .series(0).name("Tokyo")
      .addSeries(newYork)
      .series(1).name("New York")
      .addSeries(berlin)
      .series(2).name("Berlin")
      .series(2).showPointLabels()
      .addSeries(london)
      .series(3).name("London")
      .legend.layout(Orientation.vertical)
      .legend.verticalJustification(VAlign.middle)
      .legend.horizontalJustification(HAlign.right)
      .title.text("Monthly Average Temperatures")
      .yAxis.title.text("Temperature")

---
##Data
      val months =
        List("Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")
      val tokyo = List(7.0, 6.9, 9.5, 14.5, 18.2, 21.5, 25.2, 26.5, 23.3, 18.3, 13.9, 9.6)
      val newYork = List(-0.2, 0.8, 5.7, 11.3, 17.0, 22.0, 24.8, 24.1, 20.1, 14.1, 8.6, 2.5)
      val berlin = List(-0.9, 0.6, 3.5, 8.4, 13.5, 17.0, 18.6, 17.9, 14.3, 9.0, 3.9, 1.0)
      val london = List(3.9, 4.2, 5.7, 8.5, 11.9, 15.2, 17.0, 16.6, 14.2, 10.3, 6.6, 4.8)
