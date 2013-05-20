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
[;; Supply either:
 ;; ?t -- entity-ids of tracks
 ;; ?a -- entity-ids of artists
 [(track-artists ?t ?a)
  [?t :track/artists ?a]]

 ;; Supply ?artist-name, and ?t will be bound to entity-ids of the
 ;; tracks by the artist(s) having ?artist-name
 [(artist-tracks ?artist-name ?t)
  [?a :artist/name ?artist-name]
  (track-artists ?t ?a)]

 ;; Supply ?title (the title of a track), and ?artist-name will be
 ;; bound to the names of artists contributing to a song having the
 ;; given ?title
 [(title-artist-names ?title ?artist-name)
  [?t :track/name ?title]
  (track-artists ?t ?a)
  [?a :artist/name ?artist-name]]

 ;; Supply ?a (artist entity-ids) and and integer ?max track duration,
 ;; and ?t, ?len will be bound to track entity-ids and lengths
 ;; (respectively) of tracks shorter than the given ?max
 [(short-track ?a ?t ?len ?max)
  [?t :track/artists ?a]
  [?t :track/duration ?len]
  [(< ?len ?max)]]

 ;; Same as short-track, but supply artist names instead of entity-ids
 [(artist-short-tracks ?artist-name ?t ?len ?max)
  [?a :artist/name ?artist-name]
  (short-track ?a ?t ?len ?max)]

 ;; Fulltext search on track.  Supply the query string ?q, and ?track
 ;; will be bound to entity-ids of tracks whose title matches the
 ;; search.
 [(track-search ?q ?track)
  [(fulltext $ :track/name ?q) [[?track ?tname]]]]

 ;; Generic transitive network walking, used by collaboration network
 ;; rule below

 ;; Supply:
 ;; ?e1 -- an entity-id
 ;; ?attr -- an attribute ident
 ;; and ?e2 will be bound to entity-ids such that ?e1 and ?e2 are both
 ;; values of the given attribute for some entity (?x)
 [(transitive-net-1 ?attr ?e1 ?e2)
  [?x ?attr ?e1]
  [?x ?attr ?e2]
  [(!= ?e1 ?e2)]]

 ;; Same as transitive-net-1, but search one more level of depth.  We
 ;; define this rule twice, once for each case, and the rule
 ;; represents the union of the two cases:
 ;; - The entities are directly related via the attribute
 ;; - The entities are related to the given depth (in this case 2) via the attribute
 [(transitive-net-2 ?attr ?e1 ?e2)
  (transitive-net-1 ?attr ?e1 ?e2)]
 [(transitive-net-2 ?attr ?e1 ?e2)
  (transitive-net-1 ?attr ?e1 ?x)
  (transitive-net-1 ?attr ?x ?e2)
  [(!= ?e1 ?e2)]]

 ;; Same as transitive-net-2 but to depth 3
 [(transitive-net-3 ?attr ?e1 ?e2)
  (transitive-net-1 ?attr ?e1 ?e2)]
 [(transitive-net-3 ?attr ?e1 ?e2)
  (transitive-net-2 ?attr ?e1 ?x)
  (transitive-net-2 ?attr ?x ?e2)
  [(!= ?e1 ?e2)]]

 ;; Same as transitive-net-2 but to depth 4
 [(transitive-net-4 ?attr ?e1 ?e2)
  (transitive-net-1 ?attr ?e1 ?e2)]
 [(transitive-net-4 ?attr ?e1 ?e2)
  (transitive-net-3 ?attr ?e1 ?x)
  (transitive-net-3 ?attr ?x ?e2)
  [(!= ?e1 ?e2)]]

 ;; Artist collaboration graph-walking rules, based on generic
 ;; graph-walk rule above

 ;; Supply an artist name as ?artist-name-1, an ?artist-name-2 will be
 ;; bound to the names of artists who directly collaborated with the
 ;; artist(s) having that name
 [(collab ?artist-name-1 ?artist-name-2)
  [?a1 :artist/name ?artist-name-1]
  (transitive-net-1 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?artist-name-2]]

 ;; Alias for collab
 [(collab-net-1 ?artist-name-1 ?artist-name-2)
  (collab ?artist-name-1 ?artist-name-2)]

 ;; Collaboration network walk to depth 2
 [(collab-net-2 ?artist-name-1 ?artist-name-2)
  [?a1 :artist/name ?artist-name-1]
  (transitive-net-2 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?artist-name-2]]

 ;; Collaboration network walk to depth 3
 [(collab-net-3 ?artist-name-1 ?artist-name-2)
  [?a1 :artist/name ?artist-name-1]
  (transitive-net-3 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?artist-name-2]]

 ;; Collaboration network walk to depth 4
 [(collab-net-4 ?artist-name-1 ?artist-name-2)
  [?a1 :artist/name ?artist-name-1]
  (transitive-net-4 :track/artists ?a1 ?a2)
  [?a2 :artist/name ?artist-name-2]]]
```

## Queries

The Query API is invokes as follows in
[Java](http://docs.datomic.com/javadoc/datomic/Peer.html#q(java.lang.Object,%20java.lang.Object...\)
):

```Java
// Assumes running in the Datomic-provided beanshell (i.e. that datomic.Peer.*, datomic.Connection, etc. are imported)
String uri = "datomic:free://localhost:4334/mbrainz";
Connection conn = connect(uri);

Database db = conn.db();
String rules = "[]"; // Replace with rules from the section above
String query =
  "[:find ?e" +
  ":in $ % ?name" +
  ":where [?e :artist/name ?name]]";

q(query, db, rules, "Lupe Fiasco");
```

and from [Clojure](http://docs.datomic.com/clojure/index.html#datomic.api/q):

```clojure
(require '[datomic.api :as d])

(def uri "datomic:free://localhost:4334/mbrainz")
(def conn (d/connect uri))

(def db (d/db conn))
(def rules []) ;; Replace with the rules from the section above
(def query
 [:find ?e
  :in $ % ?name
  :where [?e :artist/name ?name]]) ;; Replace with one of the queries below

(d/q query rules db "Lupe Fiasco")
```

### Data Sources

The data sources in the `:in` clause are the 2nd-through-nth
parameters to the Query function.  `$` (alone or as a prefix to a
name) binds a database value, `%` (alone or as a prefix to a name)
binds a ruleset, and a `?`-prefixed name binds a data literal ("Lupe
Fiasco" in the example above).

### Schema

Check out all installed attributes (including some system ones).

```clojure
[:find ?attr
 :where
 [?e :db/valueType]
 [?e :db/ident ?attr]]
```

Find the attributes present on a given entity.

```clojure
[:find ?attr-names
 :in $ ?e
 :where
 [?e ?attrs]
 [?attrs :db/ident ?attr-names]]
```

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
