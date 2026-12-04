# GEDRoots Atlas

Open data on genealogy records, country by country: what records were kept, from when to when,
who may read them, and the legal age at marriage. [GEDRoots](https://github.com/gedroots/gedroots)
uses it to estimate the period of a record and to say where to look for a birth, a marriage, a
death or the parents of a person.

The Atlas is made of YAML files, one per country, in [`countries/`](countries). They are described
by a JSON Schema ([`schema.json`](schema.json)), so any language can read and validate them. The
data is dedicated to the public domain ([CC0 1.0](LICENSE)): reuse it in any software, with or
without credit.

## Files

- `countries/XX.yml`: the file of a country, named by its ISO 3166-1 alpha-2 code (`FR.yml`).
- `countries/generic.yml`: the rules for countries without a file, and for periods a country's file does not
  cover (no record kept in the period). Its `names` lists the countries without a file, so that a
  place in Canada is not read as being in the file's main country.

The country of a place is the last part of the place that matches one of the `names` of a file.
When a place names none, software may use the most frequent country of the family tree.

## Format 1

```yaml
# Sources of the data, in comments.
format: 1
code: FR
name: France
names: [France]
marriage_age:
  - { until: 1792, male: 14, female: 12 }
  - { from: 1804, until: 2006, male: 18, female: 15 }
records:
  - type: civil_registration
    local_name: état civil
    goals: [birth, marriage, death, parents]
    from: 1792
    public_after: { birth: 75, marriage: 75 }
```

| Field | Meaning |
| --- | --- |
| `format` | Version of the format: `1`. |
| `code` | ISO 3166-1 alpha-2 code, or `generic`. Same as the file name. |
| `name` | English name. |
| `names` | Names of the country found in places, in any language, compared without case or accents. A name belongs to one country only. |
| `marriage_age` | Minimum age at marriage, by period: `from` (included), `until` (excluded), `male`, `female`. The first period containing the year applies. |
| `records` | Kinds of records, best first. |
| `archives` | Archives putting registers online: for the whole country, or by region (French départements). In `generic.yml`, a country without a file goes in `region` by its names. |

A record:

| Field | Meaning |
| --- | --- |
| `type` | `civil_registration`, `registration_index` (indexes of the civil registers by period: French decennial tables, GRO indexes), `church_registers`, `census`, `probate`, `marriage_contracts`, `military_registers`, `death_index`, `population_registers`. |
| `local_name` | Name in the country, as archives call it. |
| `goals` | What it helps to find: `birth`, `marriage`, `death`, `parents`. |
| `from`, `until` | First and last years kept, included. Open when absent. |
| `online_until` | Last year that archives usually put online. |
| `index` | An index of other records: suggested only when the estimated period spans three years or more. |
| `public_after` | Years after which a record is open to everyone: a number, or one per goal (`{ birth: 75, marriage: 75 }`; `parents` uses `birth`). Later records are still suggested, with the last public year, because the people concerned and their descendants can usually ask for them. |
| `years` | Years of the record when it was not kept every year (census years). Years still closed are left out. |
| `extends_by` | Years to add after the event (a probate record follows the death). |
| `sex` | Only for people of this sex: `male` or `female`. |
| `born`, `offset` | Only for people born in these years (`[1847, 1921]`); the record's year is the birth year plus `offset` (military registers: the class of the year of birth + 20). |

Unknown fields are refused, so that a typo is caught. A change that readers must understand
differently raises `format`.

Archives of a region:

| Field | Meaning |
| --- | --- |
| `region` | Names of the region found in places (`[Haute-Loire]`), compared without case or accents. Absent: the whole country. |
| `records` | Kinds of records they hold (same values as a record's `type`). Absent: all. |
| `url` | Page listing the registers of the region, often a search form. |
| `search` | Address of the registers of one town, when the site takes it in its address. Variables: `{town}`, `{TOWN}` (capitals without accents), `{town_inverted}` (the article after the name: `Celle-sous-Chantemerle (La)`), `{from}` and `{to}` (years). Check it by hand on a few towns. |

## Adding or correcting a country

1. Copy the file of a similar country and rename it with the ISO code.
2. Fill the records from official sources (archives, laws on access delays), cited in comments.
3. Move the country's names from `generic.yml` to the new file.
4. Run `python3 scripts/check.py` (needs `pyyaml` and `jsonschema`): it validates every file
   against the schema and checks codes, periods and names. The same check runs on every pull
   request.

Cite your sources in the pull request.

## Versions

Software should pin a commit or a tag of this repository and embed the files at build time, so
that it works offline and its results do not change without notice. GEDRoots includes it as a git
submodule.
