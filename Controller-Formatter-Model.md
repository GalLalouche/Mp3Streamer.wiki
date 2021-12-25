With the goal of minimizing coupling with Play (and the hopes of some day replacing it with a micro framework), controller use a Model-Formatter-Controller pattern:

1. Models are front-end agnostics, that is, they use backend models and classes, and in general be started individually from a `main` method.
1. Formatters convert backend objects into JSON values (Play's JSON instances, but those can be used as a standalone module). They are otherwise Play-agnostic, that is, they are usable regardless of the actual controller-router mechanism.
1. Controllers are Play specific, and all inherit from `InjectedController`. They are a very thin wrapper on top of the Formatters, passing it raw/JSON values, and maybe handling a few Play specific bugs (such as encoding and decoding UTF-8s). They use `PlayActionConverter` to help convert JSON values to Play actions.

Let's look at a concrete example: Choosing a random song from a given genre.
```
# routes file
GET /song/:genre songs.SongChooseController.chooseSong(genre)
```

```scala
package songs
class SongChooseController @Inject()(
    $: SongChooseFormatter, 
    converter: PlayActionConverter, 
    decoder: UrlDecodeUtils,
  ) extends InjectedController {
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
  // Since Song is a backend class, there's no reason for it to know how to jsonify it self.
  private implicit object SongJsonable extends JsonWriteable[Song] {
    override def jsonify(a: Song) = ???
  // Same here, Genre might not know how to parse itself, since the serializing and deserializing of
  // outside of scope of this model
  def parseGenre(s: String): Genre = ???
}

private class SongChooseFormatter @Inject()($: SongChooserModel) {
  import SongChooseFormatter._
  // Parsing a Genre string into a Genre object, and serializing a Song object to JSON.
  def chooseSong(genre: String): JsValue = $.chooseSong(parseGenre(genre)).jsonify
}
```

```scala
package songs
private class SongChooserModel {
  // Genre and Song are both pure model/backend classes.
  def chooseSong(g: Genre): Song = ???
}
```
