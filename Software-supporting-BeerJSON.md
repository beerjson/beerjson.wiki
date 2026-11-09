This is an incomplete list of software that can read and write the BeerJSON format.  Please let us know of additions and corrections to this list!

## Applications

| **Program**   | **Notes**     |
| ------------- | ------------- |
| [Brewcalc](https://github.com/brewcomputer/brewcalc) | |
| [Brewdio](https://brewdio.beer/) (also on [GitHub](https://github.com/brewdio/brewdio)) | Rust. Uses BeerJSON as its recipe format, and has a raw BeerJSON editor |
| [Brewfather](https://brewfather.app/) | Imports and exports BeerJSON for [recipes](https://docs.brewfather.app/getting-started/import-recipes), batches and [inventory](https://docs.brewfather.app/inventory) |
| [Brewlog](https://github.com/Gr3yh0und/brewlog) | Exports BeerJSON and BeerXML from a [Kleiner Brauhelfer 2](https://github.com/kleiner-brauhelfer/kleiner-brauhelfer-2) database |
| [Brewprints.io](https://brewprints.io) (also on [GitHub](https://github.com/soren-creates/brewprints-io)) | Reads BeerJSON 1.0.2, BeerXML 1.0 and Brewfather JSON, and produces printable brew logs |
| [Brewtarget](https://www.brewtarget.beer) (also on [GitHub](https://github.com/Brewtarget/brewtarget/)) | Supports most of BeerJSON, except for packaging types |
| [Brewken](https://github.com/Brewken/brewken/) | Shares a lot of code with Brewtarget |
| [Jales](https://github.com/malavv/jales) | Viewer and editor for BeerJSON files |
| [Werb](https://github.com/werb-dev/werb) | Reads BeerJSON recipes, validating against the published schemas |

## Libraries and tools

| **Project**   | **Language** | **Notes**     |
| ------------- | ------------ | ------------- |
| [@beerjson/beerjson](https://www.npmjs.com/package/@beerjson/beerjson) | JavaScript / TypeScript | The schemas themselves, plus generated TypeScript and Flow declarations and a validator |
| [beerjson.go](https://github.com/beerproto/beerjson.go) | Go | |
| [sudseer](https://github.com/jwjulien/sudseer) | Python | Reads and writes BeerXML and BeerJSON, plus basic beer maths |
| [BeerJSON Tool for Brewers](https://github.com/Kalilovisky/BeerJSON_Tool_for_Brewers) | Python | |
| [beercnv](https://github.com/gigatropolis/beercnv) / [beercnvserver](https://github.com/gigatropolis/beercnvserver) | Go | Converts between BeerXML and BeerJSON |
| [bjcp_beerjson_converter](https://github.com/leommxj/bjcp_beerjson_converter) | Python | Converts BJCP style guideline PDFs to BeerJSON |

## Related

| **Project**   | **Notes**     |
| ------------- | ------------- |
| [bjcp-json](https://github.com/beerjson/bjcp-json) | BJCP style guidelines expressed in BeerJSON |
| [BeerProto](https://github.com/beerproto/beerproto) | A separate format covering the same ground in Protocol Buffers, with generated Go, Python, Dart and ECMAScript bindings |
| [dotBeer](https://www.dotbeer.org/) | The internal file format used by Brewtarget and Brewken.  Draws inspiration from BeerJSON. |

## Checked, no BeerJSON support found

Recorded so nobody repeats the search.  Corrections very welcome, particularly from the vendors.

| **Program** | **Findings** |
| ----------- | ------------ |
| [BeerSmith](https://beersmith.com/) | [Documents BeerXML](https://beersmith.com/help2/importing_and_exporting_files.htm) plus its own `.bsmx` and `.bsm` formats.  No mention of BeerJSON |
| [Brewer's Friend](https://www.brewersfriend.com/) | Imports BeerXML and BeerSmith files.  No mention of BeerJSON |
| [BrewForge](https://brewforge.sh/) | Imports Brewfather JSON.  No mention of BeerJSON |

_Support last reviewed September 2026._
