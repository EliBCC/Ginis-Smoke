# The Gini's Smoke

**Effect of Income Inequality on Health Impacts from Air Pollution in Canadian Cities**

323 final project. The full write-up, code and figures are in [`FinalPaper.ipynb`](FinalPaper.ipynb).

## Motivation

Air pollution is a major factor impacting health, with effects primarily on the respiratory system. Another factor which is known to have wide-ranging health impacts is wealth. In their 2008 study _Does income inequality modify the association between air pollution and health?_, Charafeddine & Boden looked at the interaction between the two in cities in the United States. They hypothesised a positive interaction between income inequality and the impacts of air pollution, but in fact found a negative one.

Their study had some limitations: they used county-level air quality data as a proxy for the air quality in cities, and they looked only at self-reported health, which may be too noisy to show marginal results.

In this project, I continue their work by looking at the interaction between the Gini coefficient and health impacts of air pollution in 14 Canadian cities. I improve on their research by using city-level air quality data rather than county level, and by looking at asthma, lung cancer and respiratory disease in addition to self-reported health. I predicted that higher income inequality would make the health effects of air pollution worse.

## Findings

### Inequality may interact with air pollution, but the evidence is weak

I split the cities into four groups by Gini coefficient (below 0.30, 0.30–0.35, 0.35–0.40, and 0.40 and up). If inequality had no effect, each group should show roughly the same trend line between air quality and health. Instead, the higher Gini group's trend line is steeper than the lower Gini group's for every outcome. That suggests a positive interaction between inequality and the effects of air pollution on health.

![Four scatter plots, one per health outcome, against PM2.5. For each, the higher-inequality group (4 cities) has a steeper trend line than the lower-inequality group (6 cities). Slopes: perceived health +0.6 vs +0.2, respiratory deaths −2.3 vs −1.0, lung cancer +7.0 vs −2.9, asthma −0.4 vs −0.3.](figures/gini-groups.png)

"Steeper" isn't the same as "worse", though. For perceived health the steeper line goes the wrong way (more pollution, better health), and respiratory deaths fall with pollution in both groups. The lowest and highest groups only have 2 cities each, so their trend lines are almost random and are left out above.

A linear regression controlling for smoking, exercise, second-hand smoke and low income (Figure 16 in the notebook) points the same way: the lower Gini category is associated with better health and less respiratory illness than the others. The effect is weak, however.

## Conclusion

Income inequality may have a negative impact on health outcomes, and may interact with air quality. However, the quality and quantity of my data were not enough to answer the research question with confidence, and any effects that are present are likely weak relative to factors like smoking.

One possibility is that the air quality data is simply not precise enough. Even city-level data may hide large neighbourhood or street-level variation, and an annual average hides spikes: Vancouver has some of the worst air quality in North America during forest fire season, but its annual PM2.5 is low for Canada because that period lasts only a few days. Large, infrequent spikes may matter more than the average.

This project is still useful in demonstrating an approach to finding the interaction between wealth inequality and air pollution on human health. Future researchers may continue this work with more appropriate datasets, and establish causal links if any exist.

## Data

| Measure | Source | Year |
|---|---|---|
| Gini coefficient | Xia, Ma & Moloney, _Geographical concentration of COVID-19 cases by social determinants of health in 16 large metropolitan areas in Canada_ | 2020 |
| PM2.5 (annual mean) | WHO Ambient Air Quality Database | 2018 |
| Health outcomes, smoking, exercise, low income | Statistics Canada Health Profile | 2013 |
| City boundaries (map) | Statistics Canada 2016 Census boundary files | 2016 |

The years don't line up. Wealth demographics change slowly, so the Gini data being from 2020 shouldn't be a big issue. The health data being from 2013 is more serious: the Log4Shell vulnerability, discovered in November 2021, caused Statistics Canada to take down more recent data during the project period.

All source files except the boundary files (which the notebook downloads) are in [`Data/`](Data).

## Running it

- **Notebook:** open `FinalPaper.ipynb` in Jupyter. It uses pandas, numpy, geopandas, matplotlib, shapely, fiona and scikit-learn, and needs an internet connection for the map boundary files.
- **README charts:** `python figures/make_figures.py` from the repository root rebuilds both charts above from `Data/`. It needs pandas, numpy, matplotlib and openpyxl.

## Works Cited

Charafeddine, R., & Boden, L. I. (2008). Does income inequality modify the association between air pollution and health? _Environmental Research, 106_(1), 81–88. https://doi.org/10.1016/j.envres.2007.09.005

Statistics Canada. (2013). Health Profile.

Statistics Canada. (2016). 2016 Census - Boundary files. In Census Program. Statistics Canada.

World Health Organization. (2018). Fourth WHO Ambient Air Quality Database.

Xia, Y., Ma, H., & Moloney, G. (2020). Geographical concentration of COVID-19 cases by social determinants of health in 16 large metropolitan areas in Canada – a cross-sectional study. MedRxiv.
