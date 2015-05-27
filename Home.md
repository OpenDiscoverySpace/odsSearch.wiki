Welcome to the odsSearch wiki!

This wiki sketches notes we currently make about the odsSearch progress.

## Useful links

Given a resource inside the ODS Portal, one can see all its different representations.
Here links are provided for the development platform. We expect to produce similar links for beta. For production, this seems not entirely possible.

For odsdev.hoplahup.net: Die Zahl Pi
* [source in i2geo](http://i2geo.net/Coll_mmikula/DieZahlPi)
* [its LOM export in i2geo](http://i2geo.net/api/oai-pmh?verb=GetRecord&metadataPrefix=i2glom&identifier=oai:Coll_mmikula:DieZahlPi) and [as harvested](http://odsdev.hoplahup.net/data/old/I2GEO/ODS_I2GEO__oai_Coll_mmikula_DieZahlPi.xml)
* [Drupal user view](http://odsdev.hoplahup.net/de/edu-object/die-zahl-pi-82834) and [Drupal user edit](http://odsdev.hoplahup.net/node/82834/edit)
* [Drupal devel](http://odsdev.hoplahup.net/node/82834/devel) (all fields in the DB)
* [SOLR posted fields](http://odsdev.hoplahup.net/node/82834/devel/solr/apachesolr%3Asolr/entity)
* [ods dev's latest posts](http://odsdev.hoplahup.net/solr/postBodies/)
* [SOLR stored fields](http://odsdev.hoplahup.net/solr/collection1/itas?q=entity_id%3A82834&debugQuery=true) (click: _toggle all fields_)


## Roadmap for the search

- developer-internal test-suite and cleanup of the beta
- first production deployment with language adaptivity
- draft test-suite guidelines
- first test-suite infrastructure on the production to create P/R reports
- competence-adaptive first deployment
- April: updated search after first test-suites
- test-suite contributed for all ODS countries' languages
- updated search to be acceptable in all ODS languages
- test-suite results and refinements
Do note, that each deployment may require a reindexing that may be as long as 1 month.


## Current task list

- Gather sample docs for the dev set-up (Christoph and Martin)
- Set-up into VPN and dev (IntraSoft, Christoph and Martin)
- Bring back a few features into SOLR: (Paul)
  - Logging queries
  - solr/itas
- Empty SOLR and populate with test-suite