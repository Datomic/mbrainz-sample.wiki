The
[mbrainz-sample schema](//github.com/Datomic/mbrainz-sample/tree/master/schema.edn)
is an adaptation of a subset of the full
[MusicBrainz schema](http://musicbrainz.org/doc/MusicBrainz_Database/Schema).
We didn't include some entities, and we made some simplifying
assumptions and combined some entities.  In particular:

* We omit any notion of [Work](http://musicbrainz.org/doc/Work)
* We combine Track, Tracklist and [Recording](http://musicbrainz.org/doc/Recording) into simply "track"
* We renamed [Release group](http://musicbrainz.org/doc/Release_Group) to "abstractRelease"

## Abstract Release vs. Release vs. Medium

NOTE: abstractRelease data are omitted from the 1968-1973 subset database.

(Adapted from the MusicBrainz [schema docs](http://musicbrainz.org/doc/MusicBrainz_Database/Schema))

An "abstractRelease" is an abstract "album" entity (e.g. "The Wall" by
Pink Floyd).  A "release" is something you can buy in your music store
(e.g. the 1984 US vinyl release of "The Wall" by Columbia, as opposed
to the 2000 US CD release by Capitol Records).

Therefore, when you query for releases e.g. by name, you may see
duplicate releases.  To find just the "work of art" level album
entity, query for abstractRelease.

The media are the physical components comprising a release (disks,
CDs, tapes, cartridges, piano rolls).  One medium will have several
tracks, and the total tracks across all media represent the track list
of the release.

## Relationship Diagram

![Mbrainz Relationships](https://github.com/Datomic/mbrainz-sample/raw/master/relationships.png)

## Entities

### abstractRelease
NOTE: abstractRelease data are omitted from the 1968-1973 subset database.

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:abstractRelease/name</td>
      <td>indexed string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:abstractRelease/artistCredit</td>
      <td>fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:abstractRelease/gid</td>
      <td>uniquely identifying, indexed uuid</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:abstractRelease/type</td>
      <td>enum ref, one of:
        <ul>
          <li>:release.type/album</li>
          <li>:release.type/single</li>
          <li>:release.type/ep</li>
          <li>:release.type/audiobook</li>
          <li>:release.type/other</li>
        </ul>
      </td>
      <td>one</td>
    </tr>
    <tr>
      <td>:abstractRelease/artists</td>
      <td>ref</td>
      <td>many</td>
    </tr>
  </tbody>
</table>

### artist

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:artist/startYear</td>
      <td>indexed long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/startMonth</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/startDay</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/endYear</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/endMonth</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/endDay</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/sortName</td>
      <td>indexed string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/name</td>
      <td>indexed, fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/gid</td>
      <td>uniquely identifying, indexed uuid</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/country</td>
      <td>ref</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/type</td>
      <td>enum ref, one of:
        <ul>
          <li>:artist.type/person</li>
          <li>:artist.type/group</li>
          <li>:artist.type/other</li>
        </ul>
      </td>
      <td>one</td>
    </tr>
    <tr>
      <td>:artist/gender</td>
      <td>enum ref, one of:
        <ul>
          <li>:artist.gender/male</li>
          <li>:artist.gender/female</li>
          <li>:artist.gender/other</li>
        </ul>
      </td>
      <td>one</td>
    </tr>
  </tbody>
</table>

### country

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:country/name</td>
      <td>unique string</td>
      <td>one</td>
    </tr>
  </tbody>
</table>

### label

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:label/startYear</td>
      <td>indexed long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/startMonth</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/startDay</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/endYear</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/endMonth</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/endDay</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/sortName</td>
      <td>indexed string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/name</td>
      <td>indexed, fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/gid</td>
      <td>uniquely identifying, indexed uuid</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/country</td>
      <td>ref</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:label/type</td>
      <td>enum ref, one of:
        <ul>
          <li>:label.type/distributor</li>
          <li>:label.type/holding</li>
          <li>:label.type/production</li>
          <li>:label.type/originalProduction</li>
          <li>:label.type/bootlegProduction</li>
          <li>:label.type/reissueProduction</li>
          <li>:label.type/publisher</li>
        </ul>
      </td>
      <td>one</td>
    </tr>
  </tbody>
</table>

### language

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:language/name</td>
      <td>unique string</td>
      <td>one</td>
    </tr>
  </tbody>
</table>

### medium

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:medium/position</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:medium/trackCount</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:medium/format</td>
      <td>enum ref, one of:
        <ul>
          <li>:medium.format/dvdVideo</li>
          <li>:medium.format/laserDisc</li>
          <li>:medium.format/cd</li>
          <li>:medium.format/hddvd</li>
          <li>:medium.format/vhs</li>
          <li>:medium.format/svcd</li>
          <li>:medium.format/dcc</li>
          <li>:medium.format/cdr</li>
          <li>:medium.format/slotMusic</li>
          <li>:medium.format/bluray</li>
          <li>:medium.format/waxCylinder</li>
          <li>:medium.format/cartridge</li>
          <li>:medium.format/umd</li>
          <li>:medium.format/miniDisc</li>
          <li>:medium.format/vinyl</li>
          <li>:medium.format/vinyl12</li>
          <li>:medium.format/sacd</li>
          <li>:medium.format/other</li>
          <li>:medium.format/dualDisc</li>
          <li>:medium.format/vinyl10</li>
          <li>:medium.format/dvd</li>
          <li>:medium.format/pianoRoll</li>
          <li>:medium.format/betamax</li>
          <li>:medium.format/vcd</li>
          <li>:medium.format/dat</li>
          <li>:medium.format/reel</li>
          <li>:medium.format/vinyl7</li>
          <li>:medium.format/dvdAudio</li>
          <li>:medium.format/digitalMedia</li>
          <li>:medium.format/hdcd</li>
          <li>:medium.format/videotape</li>
          <li>:medium.format/usbFlashDrive</li>
          <li>:medium.format/cassette</li>
          <li>:medium.format/cd8cm</li>
        </ul>
      </td>
      <td>one</td>
    </tr>
    <tr>
      <td>:medium/tracks</td>
      <td>component ref</td>
      <td>many</td>
    </tr>
  </tbody>
</table>

### release

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:release/year</td>
      <td>indexed long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/month</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/day</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/artistCredit</td>
      <td>fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/status</td>
      <td>indexed string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/barcode</td>
      <td>string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/name</td>
      <td>indexed, fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/gid</td>
      <td>uniquely identifying, indexed uuid</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/artists</td>
      <td>ref</td>
      <td>many</td>
    </tr>
    <tr>
      <td>:release/abstractRelease</td>
      <td>ref</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/language</td>
      <td>ref</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/media</td>
      <td>component ref</td>
      <td>many</td>
    </tr>
    <tr>
      <td>:release/packaging</td>
      <td>enum ref, one of:
        <ul>
          <li>:release.packaging/jewelCase</li>
          <li>:release.packaging/slimJewelCase</li>
          <li>:release.packaging/digipak</li>
          <li>:release.packaging/none</li>
          <li>:release.packaging/keepCase</li>
          <li>:release.packaging/cardboardPaperSleeve</li>
          <li>:release.packaging/other</li>
        </ul>
      </td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/script</td>
      <td>ref</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/label</td>
      <td>ref</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:release/country</td>
      <td>ref</td>
      <td>one</td>
    </tr>
  </tbody>
</table>

### script

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:script/name</td>
      <td>unique string</td>
      <td>one</td>
    </tr>
  </tbody>
</table>

### track

<table>
  <thead>
    <tr>
      <th>attribute</th>
      <th>type</th>
      <th>cardinality</th>
    </tr>
  </thead>
  <tfoot>
    <tr />
  </tfoot>
  <tbody>
    <tr>
      <td>:track/position</td>
      <td>long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:track/duration</td>
      <td>indexed long</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:track/artistCredit</td>
      <td>fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:track/name</td>
      <td>indexed, fulltext string</td>
      <td>one</td>
    </tr>
    <tr>
      <td>:track/artists</td>
      <td>ref</td>
      <td>many</td>
    </tr>
  </tbody>
</table>

---------------------------------------
