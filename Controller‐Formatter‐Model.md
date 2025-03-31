With the goal of minimizing coupling with the server framework (Used to be play, was terrible, replaced with http4s), controllers use a Model-Formatter-Controller pattern:

1. Models are front-end agnostics, that is, they use backend models and classes, and in general can be started individually from a `main` method.
1. Formatters convert backend objects into JSON values (Play's JSON types, but those can be used as a standalone module). They are otherwise Server-agnostic, that is, they are usable regardless of the actual controller-router mechanism.
1. Controllers are server specific, and are a very thin wrapper on top of the formatters, passing it raw/JSON values, and maybe handling a few server specific idiosyncrasies (such as encoding and decoding UTF-8s).

Let's look at a concrete example, using two different routers: Choosing a random song from a given genre.

## Play implementation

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
import play.api.libs.json.JsValue

import common.json.JsonWriteable
import common.json.ToJsonableOps._

private object SongChooseFormatter {
  // Since Song is a backend class, there's no reason for it to know how to jsonify itself.
  private implicit object SongJsonable extends JsonWriteable[Song] {
    override def jsonify(a: Song) = ???
  // Same here, Genre might not know how to parse itself, since serializing and deserializing
  // is outside of scope of this model.
  def parseGenre(s: String): Genre = ???
}

private class SongChooseFormatter @Inject()($: SongChooserModel) {
  import SongChooseFormatter._
  private def chooseSong(genre: String): JsValue = $.chooseSong(parseGenre(genre)).jsonify
}
```

```scala
package songs
private class SongChooserModel {
  // Genre and Song are both pure model/backend classes.
  def chooseSong(g: Genre): Song = ???
}
```

## http4s implementation
The model and formatter remain the *almost* the same (the formatter has `public` visibility, since in the http4s implementation all routers are placed in the same package), with the only difference being in the router.

```scala
package http4s.routes

private class SongHttpRoutes @Inject() ($ : SongFormatter, decoder: Decoder) {
  val routes: HttpRoutes[IO] = HttpRoutes.of[IO] {
    // The "/song/" prefix is handled in the router module below.
    case req @ GET -> Root / genre => Ok($.chooseSong(decoder(genre)))
  }
}

// Main router
private[http4s] object RoutesModule extends ScalaModule {
  override def configure(): Unit = {
    bind[UrlEncoder].toInstance(Http4sUtils.encode)
    bind[UrlDecoder].toInstance(Http4sUtils.decode)
  }

  @Provides @Singleton private def provideRoutes(
      song: SongHttpRoutes,
  ): HttpRoutes[IO] = Router(
    "song" -> song.routes,
  )
}
```
