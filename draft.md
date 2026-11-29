---
layout: draft
title: R Weekly 2026-W48
description: Draft of the R Weekly
image: https://rweekly.org/public/facebook.png
---


+ [How to have (my) content shared by R Weekly?](https://github.com/rweekly/rweekly.org#how-to-have-my-content-shared-by-r-weekly)

This week’s release was curated by [](), with help from the R Weekly team members and contributors.



### Highlight



### Insights



### R in the Real World

+ [What CDISC programming actually delivers](https://techworkslab.com/insights-what-cdisc-programming-delivers): why a submission team should treat CDISC work as engineering rather than data conversion, walking through SDTM and ADaM derivations, define.xml that matches the data, TLF traceability, and Pinnacle 21 and CDISC CORE conformance evidence that the whole package has to keep in agreement.



### R in Organizations

+ [“Just ask the model for translation”](https://rtask.thinkr.fr/just-ask-the-model-for-translation/)

### R in Academia



### Tutorials

+ [Data quality on the ISO/IEC 25012 model, without a data dictionary](https://halukdemirhan.com/writing/data-quality-without-a-data-dictionary/)

+ [Unidentified forecasting object: Using epidemiological forecasting methods to predict the number of reported UFO sightings](https://jcken95.github.io/projects/unidentified-forecasting-object.html)
+ [Rebuild what was known at a decision time in base R](https://github.com/JacobiusMakes/parlayapiR/tree/main/tutorials/point-in-time)
+ [What changes when the same ten people are measured twice? A reproducible example with R's sleep data](https://demoivre.ru/en/paired-analysis/)
+ [LightLogR: an interactive masterclass on personal light exposure](https://tscnlab.github.io/LightLogR_webinar/sleep-europe-masterclass.html) - A free R workshop developed for Sleep Europe 2026. Run examples directly in your browser, from importing and visualizing wearable light data to combining light measurements with sleep diaries using LightLogR, Global Light Commons, and glcdp. Includes downloadable code and data.

+ [How to build job-ready clinical data programming skills](https://edusharktraining.com/blog-clinical-data-programming-skills): a practical order for learning clinical data programming, covering fluency in SAS or R plus SQL, the statistics and estimands you actually use, CDISC SDTM before ADaM, and how a submission is organised around traceability and controlled terminology.

+ [Compare Bookmaker Odds in R with oddsapiio](https://odds-api.io/blog/compare-bookmaker-odds-r) - Pulls one fixture's odds from eight bookmakers into a data frame with the CRAN package {oddsapiio}, then computes bookmaker margins, the best price per outcome, no-vig fair odds and a {ggplot2} chart.
+ [More visits had long waits. What changed?](https://doesithold.hashnode.dev/more-visits-had-long-waits-what-changed) - A short base R example compares observed and directly standardized proportions in a fictional clinic, where the mix of scheduled visits and walk-ins changes.
+ [Agents in Production: Build an AI Chat App with Shiny and {shinychat}](https://www.jumpingrivers.com/blog/agents-in-production-shiny/)
+ [Dynamic Programming for PK Dose Sequences](https://al-garik.github.io/ks-blog/posts/2026-11-09-dp-PK/)
+ [Semantic segmentation in rplatypus and pyplatypus: what is in the box](https://datascienceguts.com/posts/2026-11-12-segmentation-tour/)
+ [Preparing the Data: Cattell's 16 Factor Personality Measure](http://www.deeplytrivial.com/2026/11/preparing-data-cattells-16-factor.html)

+ [r4sub: an R ecosystem for regulatory submission readiness](https://r4sub.github.io/r4sub/): a CRAN meta-package that installs and loads the R4SUB packages for clinical submission work (traceability, scoring, risk, data and profiling), aimed at building and checking SDTM and ADaM deliverables in R.

### Resources

+ [Quantitative Genetics from Scratch in R: a free online book](https://tidyecology.com/book/)

### New Packages

<!-- <p class="added-hostname"><a href="https://rweekly.org/live" target="_blank" class="externalLink">📦 <i>Go Live for More New Pkgs</i> 📦</a></p> --> 
<p class="added-hostname"><a href="https://dirk.eddelbuettel.com/cranberries/cran/new/" target="_blank" class="externalLink">📦 <i>Keep up to date wtih CRANberries</i> 📦</a></p>


**CRAN**

+ [{edgemodelr} 0.7.0](https://cran.r-project.org/package=edgemodelr): Run large language models locally in R from 'GGUF' files via 'llama.cpp', with model loading, streaming text completions, embedding extraction, and grammar-constrained output, and no external API.


**Bioconductor**



**GitHub or Bitbucket or GitLab**

+ [ggclusteroutline](https://github.com/nbatada/ggclusteroutline) - Reposition cluster labels on crowded UMAP, t-SNE and PCA plots, with optional outlines. [NSCLC before and after](https://github.com/nbatada/ggclusteroutline/blob/main/man/figures/label-positions.png)


+ [{OrthoScoreTraj} 0.4.0](https://github.com/Abdelmoumene-Chetibi/OrthoScoreTraj): Dropout-orthogonal gene signature scoring and UMAP-free geodesic trajectory inference for single-cell RNA-seq, with an RcppArmadillo backend and donor-aware GAM dynamic gene testing.
+ [mordew - Build, test and ship MCP servers as R packages](https://github.com/ThinkR-open/mordew)

### Updated Packages

+ [blorr 0.3.2](https://blog.rsquaredacademy.com/posts/blorr-0-3-2/) - logistic regression tools: pseudo-R² computed on the fitted rows, a Gini index that matches the AUC, corrected likelihood ratio test degrees of freedom, and exported plot data, with runnable checks for each fix.

<i>🔍 [Search on R-universe](https://r-universe.dev/search/) 🔍</i>

+ [{gridpin} 0.10.0](https://gridpin.r-universe.dev/gridpin) - Offline geocoding with one file per country: this release adds Poland and New Zealand, 13 countries in total. Installs from R-universe, not on CRAN.
+ [mvgam 2.0 on CRAN: State-Space models built on brms](https://ecogambler.netlify.app/blog/mvgam-2/)
+ [{shinyglass} 0.6.0](https://cran.r-project.org/package=shinyglass) - Liquid Glass themes for Shiny. This version adds a mouse-following shine on cards and buttons, a shrinking top bar on dashboards, glass sliders and progress bars, and a motion = FALSE switch.
+ [olsrr 0.7.1](https://blog.rsquaredacademy.com/posts/olsrr-0-7-1/) - corrected Breusch-Pagan (Holm), Cramér-von Mises and MSE/RMSE results, with before/after code for each fix.
+ [covr 4.0.0](https://www.jimhester.com/post/covr-4-0-0/) - faster coverage, experimental branch coverage, and coverage of Rust code and Shiny apps.
+ [prrd 0.1.0 at CRAN: Now With Real Concurrency](http://dirk.eddelbuettel.com/blog/2026/11/07#prrd_0.1.0)
+ [{ellmer} 0.5.2](https://cran.r-project.org/package=ellmer): Chat with Large Language Models - [diffify](https://diffify.com/R/ellmer)
+ [{dials} 1.4.5](https://cran.r-project.org/package=dials): Tools for Creating Tuning Parameter Values - [diffify](https://diffify.com/R/dials)
+ [{shinytest2} 0.6.0](https://cran.r-project.org/package=shinytest2): Testing for Shiny Applications - [diffify](https://diffify.com/R/shinytest2)
+ [{marquee} 1.3.0](https://cran.r-project.org/package=marquee): Markdown Parser and Renderer for R Graphics - [diffify](https://diffify.com/R/marquee)
+ [{cffr} 1.4.3](https://cran.r-project.org/package=cffr): Generate Citation File Format ('CFF') Metadata - [diffify](https://diffify.com/R/cffr)
+ [{geomorph} 4.1.2](https://cran.r-project.org/package=geomorph): Geometric Morphometric Analyses of 2D and 3D Landmark Data - [diffify](https://diffify.com/R/geomorph)
+ [{evgam} 1.0.3](https://cran.r-project.org/package=evgam): Generalised Additive Extreme Value Models - [diffify](https://diffify.com/R/evgam)
+ [{stm} 1.3.10](https://cran.r-project.org/package=stm): Estimation of the Structural Topic Model - [diffify](https://diffify.com/R/stm)
+ [{ieugwasr} 1.2.1](https://cran.r-project.org/package=ieugwasr): Interface to the 'OpenGWAS' Database API - [diffify](https://diffify.com/R/ieugwasr)
+ [{stream} 2.0.7](https://cran.r-project.org/package=stream): Infrastructure for Data Stream Mining - [diffify](https://diffify.com/R/stream)
+ [{KrigInv} 1.4.3](https://cran.r-project.org/package=KrigInv): Kriging-Based Inversion for Deterministic and Noisy Computer Experiments - [diffify](https://diffify.com/R/KrigInv)
+ [{scrutiny} 1.0.0](https://cran.r-project.org/package=scrutiny): Error Detection in Science - [diffify](https://diffify.com/R/scrutiny)
+ [{bgw} 0.1.5](https://cran.r-project.org/package=bgw): Bunch-Gay-Welsch Statistical Estimation - [diffify](https://diffify.com/R/bgw)
+ [{connectapi} 0.13.0](https://cran.r-project.org/package=connectapi): Utilities for Interacting with the 'Posit Connect' Server API - [diffify](https://diffify.com/R/connectapi)
+ [{RKaggle} 0.1.2](https://cran.r-project.org/package=RKaggle): 'Kaggle' Dataset Downloader 'API' - [diffify](https://diffify.com/R/RKaggle)
+ [{assertr} 3.1.0](https://cran.r-project.org/package=assertr): Assertive Programming for R Analysis Pipelines - [diffify](https://diffify.com/R/assertr)
+ [{grates} 1.8.1](https://cran.r-project.org/package=grates): Grouped Date Classes - [diffify](https://diffify.com/R/grates)
+ [{propagate} 1.3-0](https://cran.r-project.org/package=propagate): Propagation of Uncertainty - [diffify](https://diffify.com/R/propagate)
+ [{sdcTable} 0.34.1](https://cran.r-project.org/package=sdcTable): Methods for Statistical Disclosure Control in Tabular Data - [diffify](https://diffify.com/R/sdcTable)
+ [{cppRouting} 4.1](https://cran.r-project.org/package=cppRouting): Algorithms for Routing and Solving the Traffic Assignment Problem - [diffify](https://diffify.com/R/cppRouting)
+ [{DDIwR} 0.24](https://cran.r-project.org/package=DDIwR): DDI with R - [diffify](https://diffify.com/R/DDIwR)
+ [{dittodb} 0.1.12](https://cran.r-project.org/package=dittodb): A Test Environment for Database Requests - [diffify](https://diffify.com/R/dittodb)
+ [{rtrim} 2.4.0](https://cran.r-project.org/package=rtrim): Trends and Indices for Monitoring Data - [diffify](https://diffify.com/R/rtrim)
+ [{cati} 0.99.7](https://cran.r-project.org/package=cati): Community Assembly by Traits: Individuals and Beyond - [diffify](https://diffify.com/R/cati)
+ [{bayesammi} 1.0.0](https://cran.r-project.org/package=bayesammi): Bayesian Estimation of the Additive Main Effects and Multiplicative Interaction Model - [diffify](https://diffify.com/R/bayesammi)
+ [{dbparser} 2.3.0](https://cran.r-project.org/package=dbparser): Drugs Databases Parser - [diffify](https://diffify.com/R/dbparser)

### Videos and Podcasts

+ [Listen to the R-Weekly Highlights Podcast](https://serve.podhome.fm/r-weekly-highlights)


### Gist & Cookbook



### Shiny Apps
+ [firstR](https://firstr.dev) - A Shiny app to help you find your next open source issue to contribute to in R. Choose your topics and browse issues from big and small repos, each scored on how beginner-friendly it looks.


### R Internationally

+ [R for Journalists](https://ryomakom.github.io/r-course/index.html) (in Japanese)

<!--<div class="post-more-begin></div><div class="post-more-end"></div>-->

### R Project Updates

Updates from [R Core](http://developer.r-project.org/blosxom.cgi/R-devel/NEWS):

Updates from the [R Contribution Working Group (RCWG)](https://contributor.r-project.org/working-group): 
 - [R Project Sprint 2027](https://contributor.r-project.org/r-project-sprint-2027), Boston, USA, 3 days in week beginning April 12 (exact dates TBD). Application deadline **Friday 4 December**. 

### Call for Participation


### Upcoming Events in 3 Months

Events in 3 Months:

+ [A list of R conferences and meetings](https://jumpingrivers.github.io/meetingsR/events.html)

+ [This week's local R-User and applied stats events](https://community.rstudio.com/c/irl)

+ [Weekly R Workshops for Ukraine](https://sites.google.com/view/dariia-mykhailyshyna/main/r-workshops-for-ukraine)

### Grants & Funding


### Datasets


### Connect

<i>[Join the Data Science Learning Community](https://DSLC.io/)</i>

### rtistry


### Quotes of the Week
