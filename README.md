# What AI search reads about med spas in 50 US cities

We asked the web search behind Claude, Anthropic's AI assistant, for the best med spa in each of the 50 biggest US cities, then counted every page it returned.

- **Best med spa:** 84% of the 469 pages were med spa directories, Yelp and other ranking sites. 12% were a provider's own website.
- **Where to go for Botox:** providers' own websites were the largest group, at 36% of 466 pages.

**[Read the study](https://www.webage.io/journal/med-spa-ai-search-study)** for the method, its limits and what it means for a med spa.

![Chart of the pages returned for the two questions, by type of website](what-ai-search-reads-about-med-spas.png)

## What was asked

- "best med spa in [city, state]" and "Where should I go for Botox in [city, state]?", once per city.
- Cities: the 50 most populous US cities in the Census Bureau's July 2025 estimates.
- Tool: Claude's web search, on its thorough setting, on December 21, 2026 (UTC). The pages it returned were logged, not a written answer.
- Agencies: two questions to ChatGPT, Gemini and Google's AI Mode, twice each, so 12 answers. They were asked from outside the US, with Google set to US results.

This is one tool on one day. Other AI tools read other sources, so their mix will differ.

## Files

### [pages-returned.csv](pages-returned.csv) (1,306 rows)

One row for each page returned. For the main results, keep the rows where `test` is "Best med spa" (469) or "Botox" (466). The other three tests ask the first question again in 10 cities, to see how steady the results are: just under two hours later, in other words, and on the tool's quick setting.

| Column | Meaning |
| --- | --- |
| `test` | Best med spa; Botox; Best med spa, repeated later; Best med spa, reworded; Best med spa, quick setting |
| `question` | The exact words asked |
| `city`, `state` | The city in the question |
| `position` | The page's place in the results, from 1 |
| `site` | The website |
| `source_type` | Med spa directory; Yelp; Other review or ranking site; Provider's own website (med spas, dermatologists, plastic surgeons and other clinics); City guide or magazine; Press release; Wikipedia; Other |
| `page_title`, `url` | The page |
| `collected_on_utc` | The date |

### [med-spas-on-the-lists.csv](med-spas-on-the-lists.csv) (2,005 rows)

The first ten businesses on each of the 222 lists that were read, in 49 cities. Yelp isn't included, because its results pages aren't open to automated reading.

| Column | Meaning |
| --- | --- |
| `city`, `state` | The city |
| `list_site`, `list_url` | The list |
| `position_on_list` | The business's place on the page |
| `name_as_listed` | The name as the list prints it |
| `business` | The same name, with branches of one brand in a city counted as one |
| `lists_naming_this_business` | How many of the city's lists name it |
| `lists_read_in_city` | How many lists were read in the city |

Being on many lists isn't a judgment on quality or safety.

### [agencies-named.csv](agencies-named.csv) (72 rows)

One row for each agency named in an answer about med spa marketing agencies.

| Column | Meaning |
| --- | --- |
| `engine` | ChatGPT, Gemini or Google AI Mode |
| `question` | The exact words asked |
| `run` | 1 or 2 |
| `asked_on` | The date |
| `agency` | The agency named |

## Check a number yourself

```python
import pandas as pd

pages = pd.read_csv("pages-returned.csv")
main = pages[pages["test"] == "Best med spa"]
print(main["source_type"].value_counts(normalize=True).round(3))
```

## License and credit

The data and the chart are free to use under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), including for commercial work. Please credit WebAge and link to the study:

> WebAge. "What AI search reads about med spas: our study of 50 cities." December 22, 2026. https://www.webage.io/journal/med-spa-ai-search-study

## Who made this

[WebAge](https://www.webage.io) is a web design, branding and SEO agency for US service businesses. It sells websites and SEO to med spas, so it has a stake in this question. None of the 12 answers about agencies named it.
