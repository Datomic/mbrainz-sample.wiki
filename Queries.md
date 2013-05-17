## Rules

Some of the queries below use a rule set (supplied to query as \`%\`).
The rules contain basic lookups, joins, and a graph-walking rule for
finding the collaboration network of an artist to a depth of 3.  You
could increase the depth by adding more rules according to the
recursive pattern.  For an example of generating such a graph-walk
ruleset programmatically, see
[rules.clj](//github.com/Datomic/mbrainz-sample/blob/master/src/datomic/samples/mbrainz/rules.clj)

These rules are as follows:

```clojure
[[(artist-tracks ?aname ?t)
  [?a :artist/name ?aname]
  [?t :track/artists ?a]]

 [(track-artists ?t ?aname)
  [?t :track/artists ?a]
  [?a :artist/name ?aname]]

 [(title-artists ?title ?aname)
  [?t :track/name ?title]
  (track-artists ?t ?aname)]

 [(short-track ?a ?t ?len ?max)
  [?t :track/artists ?a]
  [?t :track/duration ?len]
  [(< ?len ?max)]]

 [(artist-short-tracks ?aname ?t ?len ?max)
  [?a :artist/name ?aname]
  (short-track ?a ?t ?len ?max)]

 [(track-search ?q ?track)
  [(fulltext $ :track/name ?q) [[?track ?tname]]]]

 ;; Generic sibling network, used by collaboration network rule below

 [(sibling-net-1 ?attr ?a1 ?a2)
  [?x ?attr ?a1]
  [?x ?attr ?a2]
  [(!= ?a1 ?a2)]]

 [(sibling-net-2 ?attr ?a1 ?a2) (sibling-net-1 ?attr ?a1 ?a2)]

 [(sibling-net-2 ?attr ?a1 ?a2)
  (sibling-net-1 ?attr ?a1 ?x)
  (sibling-net-1 ?attr ?x ?a2)
  [(!= ?a1 ?a2)]]

 [(sibling-net-3 ?attr ?a1 ?a2) (sibling-net-1 ?attr ?a1 ?a2)]

 [(sibling-net-3 ?attr ?a1 ?a2)
  (sibling-net-2 ?attr ?a1 ?x)
  (sibling-net-2 ?attr ?x ?a2)
  [(!= ?a1 ?a2)]]

 ;; Collaboration graph-walking rules

 [(collab ?aname1 ?aname2)
  [?a1 :artist/name ?aname1]
  (sibling-net-1 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?aname2]]

 [(collab-net-1 ?aname1 ?aname2) (collab ?aname1 ?aname2)]

 [(collab-net-2 ?aname1 ?aname2)
  [?a1 :artist/name ?aname1]
  (sibling-net-2 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?aname2]]

 [(collab-net-3 ?aname1 ?aname2)
  [?a1 :artist/name ?aname1]
  (sibling-net-3 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?aname2]]]
```

## Queries

### Entity lookup

The following queries return a set of 1-tuples containing only an
entity id.  You would usually use these queries in conjunction with
the
[Entity](http://docs.datomic.com/clojure/index.html#datomic.api/entity)
[API](http://docs.datomic.com/javadoc/datomic/Database.html#entity(java.lang.Object)).

```clojure
[:find ?e
 :in $ ?name
 :where [?e :artist/name ?name]]
```

```clojure
[:find ?e
 :in $ % ?name
 :where (artist-tracks ?name ?e)]
```

```clojure
[:find ?e
 :in $ ?name
 :where [?e :track/name ?name]]
```

```clojure
[:find ?t
 :in $ % ?aname ?max-length
 :where (artist-short-tracks ?aname ?t ?len ?max-length)]
```

#### Fulltext

The following query returns track entity ids based on a fulltext
search.

```clojure
[:find ?track
 :in $ % ?search
 :where (track-search ?search ?track)]
```

### Data lookup

These queries return tuples of attribute values, much like a SQL query
might.

```clojure
[:find ?artists
 :in $ % ?title
 :where (title-artists ?title ?artists)]
```

```clojure
[:find ?artist ?rname ?type
 :in $ ?aname
 :where [?a :artist/name ?aname]
 [?ar :abstractRelease/artists ?a]
 [?ar :abstractRelease/name ?rname]
 [?ar :abstractRelease/artistCredit ?artist]
 [?ar :abstractRelease/type ?type-e]
 [?type-e :db/ident ?type]]
```

The following query returns the names of artists who directly
collaborated with an artist having the given name.

```clojure
[:find ?aname2
 :in $ % ?aname
 :where (collab ?aname ?aname2)]
```

#### Graph walk

The following query walks the collaboration network of an artist with
the given name to a depth of 3.

```clojure
[:find ?aname2
 :in $ % ?aname1
 :where (collab-net-3 '?aname1 '?aname2)]
```

#### Aggregation

Aggregation queries to help you play "my favorite artist is better
than yours" with objective data:

```clojure
[:find (count ?tracks)
 :in $ ?aname
 :where
 [?a :artist/name ?aname]
 [?tracks :track/artists ?a]]
```

```clojure
[:find (count ?albums)
 :in $ ?aname
 :where
 [?a :artist/name ?aname]
 [?albums :abstractRelease/artists ?a]]
```

```clojure
[:find (count ?collaborators)
 :in $ % ?aname
 :where
 (collab ?aname ?collaborators)]
```

And a few by label.

```clojure
[:find (count ?releases)
 :in $ ?lname
 :where [?l :label/name ?lname]
 [?releases :release/label ?l]]
```

```clojure
[:find (count ?artists)
 :in $ ?lname
 :where [?l :label/name ?lname]
 [?r :release/label ?l]
 [?r :release/artists ?artists]]
```
