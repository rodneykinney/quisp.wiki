<img src="https://github.com/rodneykinney/quisp/blob/master/examples/BrowserShare.png" height=400 width=400>


    import quisp.Plot._
    import spray.json.DefaultJsonProtocol._
    import spray.json._
    val data = List(
      ("Firefox", 45.0),
      ("IE", 26.8),
      ("Chrome", 12.8),
      ("Safari", 8.5),
      ("Opera", 6.2),
      ("Others", 0.7)
    )
    pie(data)
      .title.text("Browser market share")
      .series(0).showPointLabels(
        PointLabelFormat(additionalFields =
          Map("format" -> "{point.name}: {point.percentage:.1f} %".toJson)))
  }