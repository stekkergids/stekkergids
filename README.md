# Stekkergids

**Onafhankelijke rekentool, vergelijkingen en open data over stekkerbatterijen en thuisbatterijen in Nederland en België.**

Stekkergids rekent per huishouden uit wat een stekkerbatterij oplevert nu de salderingsregeling in Nederland op 1 januari 2027 stopt, en wat hij in België oplevert met injectievergoeding en capaciteitstarief. Geen verkooppraatjes: we rekenen met gemeten rendement, echte terugleververgoedingen per energieleverancier en actuele winkelprijzen.

### Rekenen en vergelijken

| | Nederland | België |
|---|---|---|
| Startpunt | [stekkergids.nl](https://stekkergids.nl/) | [stekkergids.be](https://stekkergids.be/) · [en français](https://stekkergids.be/fr/) |
| Beste stekkerbatterij | [Vergelijking NL](https://stekkergids.nl/beste-stekkerbatterij/) | [Vergelijking BE](https://stekkergids.be/beste-stekkerbatterij/) |
| Terugverdientijd | [Terugverdientijd berekenen](https://stekkergids.nl/stekkerbatterij/terugverdientijd/) | [Is een thuisbatterij rendabel?](https://stekkergids.be/thuisbatterij/rendabel/) |
| Vergoeding voor teruglevering | [Per energieleverancier](https://stekkergids.nl/stekkerbatterij/per-energieleverancier/) | [Injectievergoeding](https://stekkergids.be/stekkerbatterij/injectievergoeding/) |
| Persoonlijke check | [Stekkercheck](https://stekkergids.nl/stekkercheck/) | [Rekencheck](https://stekkergids.be/rekencheck/) |

### Open data

- [`terugleververgoeding-data`](https://github.com/stekkergids/terugleververgoeding-data): netto terugleververgoeding 2027 per Nederlandse energieleverancier en de jaaropbrengst van een stekkerbatterij, plus de Vlaamse gemiddelde injectievergoeding. CSV en JSON, licentie CC BY 4.0.
- Rekentool op je eigen site: zie hieronder.

### Rekentool op je eigen site (gratis)

Energiecoöperaties, gemeenten, Energiehuizen en installateurs mogen de rekentool gratis insluiten. Geen advertenties en geen mailformulier in de ingesloten versie; de berekening draait in de browser van de bezoeker. Enige voorwaarde: de bronregel met link blijft staan.

| Versie | Cijfers | Uitleg en code |
|---|---|---|
| Nederland | terugleververgoeding per leverancier, regels 2027 | [stekkergids.nl/rekentool-embedden](https://stekkergids.nl/rekentool-embedden/) |
| Vlaanderen (NL) | injectievergoeding 3,16 ct/kWh (VNR 2025), prijzen incl. Bebat | [stekkergids.be/rekentool-embedden](https://stekkergids.be/rekentool-embedden/) |
| Belgique (FR) | mêmes chiffres belges, en français | [stekkergids.be/fr/integrer-le-simulateur](https://stekkergids.be/fr/integrer-le-simulateur/) |

Vlaamse versie:

```html
<iframe id="sg-rekentool-be" src="https://stekkergids.be/embed/rekentool/" title="Rekentool thuisbatterij Vlaanderen van Stekkergids.be" loading="lazy" style="width:100%;height:2900px;border:0"></iframe>
<p style="font-size:14px;margin:8px 0 0">Bron: <a href="https://stekkergids.be/stekkerbatterij/terugverdientijd/">Rekentool door Stekkergids.be</a></p>
<script>window.addEventListener("message",function(e){if(e.origin==="https://stekkergids.be"&&e.data&&e.data.sgEmbed==="rekentool"){var f=document.getElementById("sg-rekentool-be");if(f)f.style.height=(e.data.h+20)+"px";}});</script>
```

Version française :

```html
<iframe id="sg-simulateur-be" src="https://stekkergids.be/fr/embed/simulateur/" title="Simulateur batterie domestique de Stekkergids.be" loading="lazy" style="width:100%;height:2900px;border:0"></iframe>
<p style="font-size:14px;margin:8px 0 0">Source : <a href="https://stekkergids.be/fr/simulateur/">Simulateur par Stekkergids.be</a></p>
<script>window.addEventListener("message",function(e){if(e.origin==="https://stekkergids.be"&&e.data&&e.data.sgEmbed==="rekentool"){var f=document.getElementById("sg-simulateur-be");if(f)f.style.height=(e.data.h+20)+"px";}});</script>
```

### Hoe we rekenen

Uitgangspunten, bronnen en wat we bewust niet meetellen: [zo vergelijken we](https://stekkergids.nl/zo-vergelijken-we/) · [over Stekkergids](https://stekkergids.nl/over-stekkergids/)

### Lezen

[Medium](https://medium.com/@stekkergids) · [Substack](https://stekkergids.substack.com/) · [dev.to](https://dev.to/stekkergids) · [X](https://x.com/stekkergids) · [LinkedIn](https://www.linkedin.com/company/stekkergids/) · [Bluesky](https://bsky.app/profile/stekkergids.nl)

Uitleg bij de dataset: [Wat een stekkerbatterij oplevert na 2027: één regressie op open data](https://dev.to/stekkergids/wat-een-stekkerbatterij-oplevert-na-2027-een-regressie-op-open-data-per-energieleverancier-39ll)

<sub>Stekkergids is onafhankelijk. Sommige links op onze sites zijn affiliatelinks; die staan altijd als advertentie gemarkeerd en veranderen de rekensom niet.</sub>
