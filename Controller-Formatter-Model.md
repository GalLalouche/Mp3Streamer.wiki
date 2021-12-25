With the goal of minimizing coupling with Play (and the hopes of some day replacing it with a micro framework), controller use a Model-Formatter-Controller pattern:

1. Models are front-end agnostics, that is, they use backend models and classes, and can generally be individually started from a `main` method.
1. Formatters convert backend objects into JSON values (Play's JSON instances, but those can be used as a standalone module). They are Play-agnostic, that is, they are usable regardless of the actual controller-router mechanism.
1. Controllers are Play specific, and all inherit from `InjectedController`. They are a very thing wrapper on top of the Formatters, passing it raw/JSON values, and maybe handling a few Play specific bugs (such as encoding and decoding UTF-8s). They usually use `PlayActionConverter` to help convert JSON values to Play actions.

Let's look at a concrete example: Choosing a random song.
```
# routes file
GET /song/:genre songs.SongChooseController.chooseSong(genre)
```

```scala
package songs
class SongChooseController @Inject()($: SongChooseFormatter, converter: PlayActionConverter, decoder: UrlDecodeUtils) extends InjectedController {
  // No parsing is done. This class exists to be routed to and receving HTTP parameters (REST or otherwise),
  // as well converting JSON values to Play actions via the `converter` helper class.
  def chooseSong(genre: String) = converter.ok($.chooseSong(decoder.decode(genre)))
}
```

```scala
package songs
import play.api.libs.json.{Json, JsValue}

import common.json.JsonWriteable
import common.json.ToJsonableOps._

private object SongChooseFormatter {
  private implicit object SongJsonable extends JsonWriteable[Song] {
    override def jsonify(a: Song) = ???
}

private class SongChooseFormatter @Inject()($: SongChooserModel) {
  import SongChooseFormatter._
  // Parsing a Genre string into a Genre object, and serializing a Song object to JSON.
  def chooseSong(genre: String): JsValue = $.chooseSong(Genre.parse(genre)).jsonify
}
```

```scala
package songs
private class SongChooserModel {
  def chooseSong(g: Genre): Song = ???
}
```
