# my-new-project

Final project for the Building AI course

## Summary
This project analyzes the distribution of fishers across Nordic countries. Using population and fisher data from Denmark, Finland, Iceland, Norway and Sweden, it calculates each country's percentage share of the total Nordic fishing workforce.

## Background
The fishing industry is a cornerstone of Nordic culture and economy, yet comparative data across countries is rarely presented in a simple, accessible way. This project addresses the following problems:

* Fishing workforce data is scattered and hard to compare across countries
* There is no simple tool to visualize each country's share of Nordic fishers
* Policy makers and researchers lack quick access to proportional fishing workforce insights

Fishing has shaped Nordic identity for centuries. Understanding how the workforce is distributed today matters for resource management, regional policy, and cultural preservation. Norway's dominance in the industry — accounting for over half of all Nordic fishers — is a striking fact that deserves attention.

## How is it used?
The script is run locally from the command line and instantly outputs each Nordic country's share of the total fishing workforce as a percentage. It is useful for:

* Researchers and students studying Nordic economies or maritime industries
* Policy makers comparing fishing industry sizes across countries
* Anyone curious about Nordic fisheries data

No special environment is needed — just Python. The user simply runs the script and reads the printed output.

```python
def main():
   countries = ['Denmark', 'Finland', 'Iceland', 'Norway', 'Sweden']
   pop = [5615000, 5439000, 324000, 5080000, 9609000]
   fishers = [1891, 2652, 3800, 11611, 1757]

   totPop = sum(pop)
   totFish = sum(fishers)

   for i in range(len(countries)):
      print("%s %.2f%%" % (countries[i], 100.0 * fishers[i] / totFish))

main()
```

## Data sources and AI methods
The fisher and population data is based on publicly available statistics from Nordic national statistical agencies and Eurostat. The data is hardcoded for simplicity in this version.

| Data | Source |
| ----------- | ----------- |
| Fisher counts | National statistics / Eurostat |
| Population figures | Nordic Statistics |

The AI/computational method used is straightforward statistical calculation — percentage share of a total. Future versions could apply clustering or trend analysis across time series data.

## Challenges
This project does not solve:

* Trends over time — it only shows a snapshot, not how the industry has changed
* Economic value of fishing per country, only headcount
* Regional differences within each country

Ethical considerations include ensuring data accuracy and being careful not to draw misleading conclusions from simple percentage comparisons, as countries differ greatly in size and economic structure.

## What next?
The project could grow in several directions:

* Adding time series data to show how the fishing workforce has changed over decades
* Expanding beyond Nordic countries to all of Europe or globally
* Building a simple web interface or visualization (e.g. a bar chart) to make results more accessible
* Incorporating economic data such as catch volume or revenue per fisher

To move forward, skills in data visualization (e.g. matplotlib), web scraping for live data, and web development would be helpful.

## Acknowledgments
* Data inspired by publicly available Nordic statistics
* README template by [Reaktor Innovations and University of Helsinki](https://www.elementsofai.com/) / Building AI course
* [Sleeping Cat on Her Back by Umberto Salvagnin](https://commons.wikimedia.org/wiki/File:Sleeping_cat_on_her_back.jpg#filelinks) / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
* etc
