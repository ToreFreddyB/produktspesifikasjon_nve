### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Norges%20vassdrags-%20og%20energidirektorat/Skredhendelser_1.1.xml)

<a href="skredhendelser-uml_feature_catalogue.png" title="Klikk for stor visning"><img src="skredhendelser-uml_feature_catalogue.png" alt="Datamodell Skredhendelser_UML" style="max-width: 100%; height: auto;" /></a>

#### SkredObsHistorisk

sted hvor det er beskrevet en skredhendelse fra historisk tid<br /><br />Merknad: Ofte er det skadestedet som er stedfestet og ikke selve skredet.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>posisjon</td>
      <td>sted som objektet eksisterer på<br /><br />-- Definition --<br />location where the object exists</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skred<wbr />ID</td>
      <td>unik ID for skredhendelsen</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skred<wbr />Type</td>
      <td>skredtype for skredhendelsen i henhold til kodeliste</td>
      <td><a href="#kodeliste-skredtypedetaljert">Skredtype<wbr />Detaljert</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skred<wbr />Navn</td>
      <td>navn på skredet, gitt av den som har registrert skredet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedsnavn</td>
      <td>lokalt stedsnavn</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skred<wbr />Tidspunkt</td>
      <td>tidsangivelse for når skredet gikk (dato og klokkeslett)</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nøyaktighet<wbr />Skred<wbr />Tidspunkt</td>
      <td>hvor nøyaktig tidsangivelsen er</td>
      <td><a href="#kodeliste-nøyaktighettidsangivelse">Nøyaktighet<wbr />Tidsangivelse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nøyaktighet<wbr />Skred<wbr />Posisjon</td>
      <td>hvor nøyaktig posisjonsangivelsen av skredhendelsen er</td>
      <td><a href="#kodeliste-nøyaktighetposisjonsangivelse">Nøyaktighet<wbr />Posisjonsangivelse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>utløsning<wbr />Årsak</td>
      <td>hva som utløste skredet eller som var årsaken til at skredet gikk</td>
      <td><a href="#kodeliste-utløsningårsak">Utløsning<wbr />Årsak</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>person<wbr />Berørt</td>
      <td>om personer var berørt (skadet/drept) av skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>bygning<wbr />Skadet</td>
      <td>om bygninger ble skadet i skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>veg<wbr />Skadet</td>
      <td>om veg/vegrelaterte installasjoner ble skadet i skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>bane<wbr />Skadet</td>
      <td>om jernbane/jernbanerelaterte installasjoner ble skadet i skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skog<wbr />Jord<wbr />Dyr<wbr />Skadet</td>
      <td>om skogbruk/jordbruk/bufe ble skadet i skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>fremkomstmiddel<wbr />Skadet</td>
      <td>om fremkomstmidler ble skadet i skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>annet<wbr />Skadet</td>
      <td>om andre økonomiske/samfunnsnyttige installasjoner ble skadet i skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>evakurering</td>
      <td>om det ble igangsatt evakuering i skredområdet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>redningsaskjon</td>
      <td>om det ble igangsatt redningsaksjon(er) i skredområdet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vær<wbr />Observasjon</td>
      <td>om det er gjort værobservasjoner i skredområdet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>skredtekniske<wbr />Parametre</td>
      <td>om det er registrert skredtekniske parametre om skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>flodbølge</td>
      <td>om skredet utløste flodbølgeaktivitet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>øyenvitne</td>
      <td>om det var noen øyenvitner til skredet</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dokumentasjon</td>
      <td>om det finnes noen form for dokumentasjon (bilder, rapporter, avisartikler, osv.)</td>
      <td><a href="#kodeliste-janeiukjent">Ja<wbr />Nei<wbr />Ukjent</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Pers<wbr />Omkommet</td>
      <td>hvor mange som omkom i skredet</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Omkommet<wbr />Bebyggelse</td>
      <td>antall omkomne som befant seg i/ved bebyggelse</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Omkommet<wbr />Veg</td>
      <td>antall omkomne som befant seg på veg, gangveg, osv.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Omkommet<wbr />Bane</td>
      <td>antall omkomne som befant seg på tog</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Omkommet<wbr />Friluftsliv</td>
      <td>antall omkomne som bedrev friluftsaktiviteter</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Omkommet<wbr />Anlegg</td>
      <td>antall omkomne som jobbet på anlegg</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tot<wbr />Ant<wbr />Omkommet<wbr />Andre</td>
      <td>antall omkomne som befant seg på annet sted/bedrev annen aktivitet</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kilde</td>
      <td>navn på etat el.l. som registrerte skredhendelsen, eventuelt kilde hvis skredhendelsen er importert fra andre databaser</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>beskrivelse</td>
      <td>beskrivelse av skredhendelsen</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>registrering<wbr />Status</td>
      <td>status for registeringen</td>
      <td><a href="#kodeliste-registreringstatus">Registrering<wbr />Status</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>registrert<wbr />Dato</td>
      <td>dato for når registeringen ble utført</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>endret<wbr />Dato</td>
      <td>dato for endring av registeringen</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>super<wbr />ID</td>
      <td>SuperhendelseID - benyttes hvis skredhendelsen er en del av en superhendelse (for eksempel en stor flom som har ført til flere skredhendelser i et større område)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-skredtypedetaljert"></a>«CodeList» SkredtypeDetaljert

**Definisjon:** hvilke skredmasser som er forbundet med skredfaren eller skredhendelsen

Merknad 1: Ulike typer skredmasser som bl.a. stein, snø, fjell, jord og kombinasjoner av disse
Merknad 2: Denne kodelisten er mer detaljert enn Skredtype definert i SOSI-standarden SKRED


-- Definition - -
what type of avalanche/landslide masses related to  the avalanche/landslide hazard or event  Note: Various types of avalanche/landslide masses, such as rock, snow, soil and combinations of these

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/samfunnssikkerhet/flom-og-skred/skredtypedetaljert">https://register.geonorge.no/sosi-kodelister/samfunnssikkerhet/flom-og-skred/skredtypedetaljert</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-nøyaktighettidsangivelse"></a>«CodeList» NøyaktighetTidsangivelse

**Definisjon:** angir nøyaktighet for tidsangivelsen

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Ikke registrert</td>
      <td>Tidsangivelse ikke registrert

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent dato og tidspunkt</td>
      <td>Ukjent dato og tidspunkt

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>Eksakt</td>
      <td>Tidsangivelsen er eksakt</td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 1 min</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 2 min</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 5 min</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 10 min</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 15 min</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 30 min</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 1 time</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 4 timer</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 12 timer</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 1 dag</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 2 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 4 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 8 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 16 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/-32 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 64 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/-128 dager</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 6 måneder</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 1 år</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 2 år</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 5 år</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 10 år</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 25 år</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 50 år</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent når på dagen</td>
      <td>Skredet gikk på oppgitt dato, men klokkeslettet er ukjent</td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent når på året</td>
      <td>Skredet gikk i oppgitt år, men det er ukjent når på året det skjedde</td>
      <td></td>
    </tr>
    <tr>
      <td>Usikkert</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-nøyaktighetposisjonsangivelse"></a>«CodeList» NøyaktighetPosisjonsangivelse

**Definisjon:** angir nøyaktighet for posisjonsangivelsen

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>+/- 10 m</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 50 m</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 100 m</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 200 m</td>
      <td>+/- 200 m

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 250 m</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 500 m</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 1 km</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 2 km</td>
      <td>+/- 2 km

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 5 km</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>&gt; 5 km</td>
      <td>&gt; 5 km

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 10 km</td>
      <td>+/- 10 km

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 50 km</td>
      <td>+/- 50 km

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>+/- 100 km</td>
      <td>+/- 100 km

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
    <tr>
      <td>Eksakt</td>
      <td>Stedsangivelsen er eksakt</td>
      <td></td>
    </tr>
    <tr>
      <td>Usikkert</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ikke registrert</td>
      <td>Nøyaktighet på stedsangivelse er ikke registrert.

Merknad: Fra og med 2015 benyttes ikke denne verdien for nye data.</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-utløsningårsak"></a>«CodeList» UtløsningÅrsak

**Definisjon:** hva som utløste skredet eller som var årsaken til at skredet gikk

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Ikke gitt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Naturlig utløst</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Erosjon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Infiltrasjon av vann</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Høyt poretrykk</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Rotsprenging/rotvelt</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Frostsprenging</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Smelting</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kalving</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kunstig utløst</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ski eller skuterutløst</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ski eller skuterfjernutløst</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kunstig utløst testheng</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kunstig utløst eksplosiva</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Utfylling</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Graving</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Feil på drenering</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Tett stikkrenne</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-janeiukjent"></a>«CodeList» JaNeiUkjent

**Definisjon:** enkel kodeliste med valgene Ja, Nei, Ukjent

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Ja</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Nei</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ukjent</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-registreringstatus"></a>«CodeList» RegistreringStatus

**Definisjon:** status for registreringen av skredhendelsen og kvalitetsnivå på denne

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/legg_inn_riktig_url">http://skjema.geonorge.no/legg_inn_riktig_url</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Registrert</td>
      <td>Indikerer kun at objektet er registrert.</td>
      <td></td>
    </tr>
    <tr>
      <td>Registrert og godkjent</td>
      <td>Registreringa har vært gjennom en kvalitetskontroll hos en av leverandørene eller av en superbruker. Kvaliteten på skredregistreringa og kvalitetskontrollen kan variere.

Merknad: &lt;i&gt;Kvalitetsnivå A-C &lt;/i&gt;erstatter &lt;i&gt;Registrert og godkjent &lt;/i&gt;for skredhendelser registrert fra og med 2015 for bedre å differensiere kvaliteten på skredregistreringer.</td>
      <td></td>
    </tr>
    <tr>
      <td>Godkjent kvalitet A</td>
      <td>Krav om at registreringen representerer en faktisk skredhendelse.</td>
      <td></td>
    </tr>
    <tr>
      <td>Godkjent kvalitet B</td>
      <td>Registreringa møter følgende krav:
&lt;ul&gt;
&lt;li&gt;Nøyaktighet i tidsangivelse for skredhendelsen på +/- 1 dag eller bedre.   &lt;/li&gt;
&lt;li&gt;Posisjonsnøyaktighet for skredhendelsen på +/- 50 m eller bedre.   &lt;/li&gt;
&lt;li&gt;Det ikke finnes duplikatregistreringer av skredhendelsen.   &lt;/li&gt;
&lt;/ul&gt;</td>
      <td></td>
    </tr>
    <tr>
      <td>Godkjent kvalitet C</td>
      <td>Registreringa møter følgende krav:
&lt;ul&gt;
&lt;li&gt;Nøyaktighet i tidsangivelse for skredhendelsen på +/- 1 dag eller bedre.      &lt;/li&gt;
&lt;li&gt;Posisjonsnøyaktighet: Det kreves enten 1) løsne- og utløpsområde som polygon (ingen krav til stedfestingsmetode), eller 2) skredpunkt (nøyaktighet +/- 50 m eller bedre) OG utløpspunkt (nøyaktighet +/- 50 m eller bedre) OG løsnepunkt (nøyaktighet +/- 500 m eller bedre).    &lt;/li&gt;
&lt;li&gt;Korrekt skredtype er benyttet.    &lt;/li&gt;
&lt;li&gt;Det ikke finnes duplikatregistreringer av skredhendelsen.      &lt;/li&gt;
&lt;/ul&gt;</td>
      <td></td>
    </tr>
  </tbody>
</table>
