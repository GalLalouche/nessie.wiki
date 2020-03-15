Nessie is a team-based rogulelike, written in Scala.

* Strive to make code as functional as possible
  * Monadic randoms
  * Lenses galore
  * Reactive views
* Complete separation of View and Game state
* Absolutely no RNG in combat
  * No accuracy
  * No damage rolls
  * No critical strikes
  * RNG is only used for map generation, mob stats and placement, loot tables, etc.