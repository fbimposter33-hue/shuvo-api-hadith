# SA Tools Hadith API

A free Hadith API by **SA Tools** ([satools.xyz](https://satools.xyz)), served straight from this repository through public CDNs. No API key, no sign-up — just GET the JSON.

- **10 books**, **74 editions**, **9 languages** (Arabic, Bengali, English, French, Indonesian, Russian, Tamil, Turkish, Urdu)
- Bengali editions for 8 books
- Every endpoint is available as `.json` and minified `.min.json`

**Live demo:** [হাদিসের আলো](https://shuvo.taste-of-bangladesh.cv/) — a Bengali Hadith and Quran site powered by this API.

## Base URLs

Primary (jsDelivr):

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/{endpoint}
```

Fallback mirrors — same paths, use them if the primary fails:

```
https://cdn.statically.io/gh/fbimposter33-hue/shuvo-api-hadith/1/{endpoint}
https://raw.githubusercontent.com/fbimposter33-hue/shuvo-api-hadith/1/{endpoint}
```

> Always include a fallback in your code: if one CDN is down or a file is too large for it, retry the same path on the next mirror, and try `.json` if `.min.json` fails (or the other way round).

## Endpoints

### List editions

All books and editions, with links:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions.min.json

Bengali editions only:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions-bn.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions-bn.min.json

Per-book summary (languages and editions per book):

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/books.json

### One edition (whole book)

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/{edition}.json
```

Example — Sahih al-Bukhari in Bengali:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-bukhari.json

### One hadith

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/{edition}/{hadithNo}.json
```

Example — hadith 1 of Sahih al-Bukhari in Bengali:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-bukhari/1.json

### One section (chapter)

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/{edition}/sections/{sectionNo}.json
```

Example — section 1 of Sahih al-Bukhari in Bengali:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-bukhari/sections/1.json

### Book info

Metadata for all books (sections, hadith ranges, grades and references):

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/info.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/info.min.json

## বাংলা সংস্করণসমূহ

বাংলা অনুবাদ পাওয়া যায় এই ৮টি গ্রন্থে:

| গ্রন্থ | Edition | লিংক |
|---|---|---|
| Sahih al-Bukhari | `ben-bukhari` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-bukhari.json |
| Sahih Muslim | `ben-muslim` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-muslim.json |
| Sunan Abu Dawud | `ben-abudawud` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-abudawud.json |
| Jami At Tirmidhi | `ben-tirmidhi` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-tirmidhi.json |
| Sunan an Nasai | `ben-nasai` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-nasai.json |
| Sunan Ibn Majah | `ben-ibnmajah` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-ibnmajah.json |
| Muwatta Malik | `ben-malik` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-malik.json |
| Forty Hadith of an-Nawawi | `ben-nawawi` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions/ben-nawawi.json |

শুধু বাংলা সংস্করণের তালিকা পেতে: https://cdn.jsdelivr.net/gh/fbimposter33-hue/shuvo-api-hadith@1/editions-bn.min.json

## Books

| Book id | Name |
|---|---|
| `bukhari` | Sahih al-Bukhari |
| `muslim` | Sahih Muslim |
| `abudawud` | Sunan Abu Dawud |
| `tirmidhi` | Jami At Tirmidhi |
| `nasai` | Sunan an Nasai |
| `ibnmajah` | Sunan Ibn Majah |
| `malik` | Muwatta Malik |
| `nawawi` | Forty Hadith of an-Nawawi |
| `qudsi` | Forty Hadith Qudsi |
| `dehlawi` | Forty Hadith of Shah Waliullah Dehlawi |

Edition names follow `{language}-{book}`, e.g. `ara-bukhari` (Arabic), `ben-bukhari` (Bengali), `eng-bukhari` (English). The full list with every language is in `editions.json`; `books.json` summarises which languages each book has.

## Credit and licence

This repository is a fork of [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) by Fawaz Ahmed, who collected and structured the data. All credit for the original work goes to him. The data is released under [The Unlicense](LICENSE), so it is free to use.

Maintained for SA Tools by Shuvo Ahmed — [satools.xyz](https://satools.xyz) · Live site: [হাদিসের আলো](https://shuvo.taste-of-bangladesh.cv/)
