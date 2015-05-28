# OpenStates v2.0

A complete rewrite of OpenStates app, likely backed with OCDKit.

- Remove Core Data. Use other methods of caching.
- Transfer watched bill IDs to OCD format. See a [[snippet of watched bills|OS-1.x:-Watched-Bills-plist-snippet]] from the UserDefaults plist.
  - Old format example: `tx||833||HB 24`
- Saved Locations: a default State plus saved "Favorites". If we include cities, a default city
- Full iOS 7/8 redesign
- Better Voiceover support
- Make sure legislative session is front-and-center if it is used as a filter (1.x app filters on session, but it is not obvious)
- MapBox GL maps
- improved sharing of links, pages on openstates.org, the app itself, etc.
- Stylesheet system. [Classy](https://github.com/cloudkite/Classy) or [NUI](https://github.com/tombenner/nui) or Pixate's [Freestyle](http://www.freestyle.org/).

# OpenStates vX.X

- Notifications on followed bills and legislators