---
layout: draft
title: R Weekly 2026-W50
description: Draft of the R Weekly
image: https://rweekly.org/public/facebook.png
---

+ [How to have (my) content shared by R Weekly?](https://github.com/rweekly/rweekly.org#how-to-have-my-content-shared-by-r-weekly)

This week’s release was curated by [Ryo Nakagawara](https://bsky.app/profile/rbyryo.bsky.social), with help from the R Weekly team members and contributors.

### Highlight



### Insights

+ [From Newcomer to Steward: Julia Silge on Building and Maintaining R Packages](https://ropensci.org/blog/2026/12/03/15yo-julia-silge/)

### R in the Real World



### R in Organizations



### R in Academia



### Tutorials

+ [Interpreting Machine Learning Models with SHAP Values in R](https://shap-uros2026.pyranhia.eu/) - Many machine learning models are accurate but opaque. This tutorial opens the black box with SHAP values: what they are, how they’re computed, and how to read them. With far more practice than theory.

+ [Introducing ggpyramid - Population Pyramids as ggplot2 Layers](https://matanhakim.com/posts/2026-12-02-ggpyramid-0-1-0/) - ggpyramid 0.1.0 is on CRAN. It draws population pyramids from ordinary ggplot2 layers, so one plot can count records or sum tables, show shares, label its bars and compare two populations, and still be faceted and themed like any other ggplot.

+ [(ggmosaic2) Visualizing loglinear models: the pressure model](https://friendly.github.io/ggmosaic2/articles/pressure-model.html)

+ [Box & Cox Come to Multivariate Town](https://friendly.github.io/blog/posts/2026-12-Box-Cox/)

+ [How well does generative AI translate between Python and R?](https://nrennie.rbind.io/blog/plotnine-ggplot2-generative-ai/)

### Resources

+ [Developing a Lean IDE for R (slides)](https://www.fharrell.com/talk/leanride/)

### New Packages

+ [{RChiSquare}](https://cran.r-project.org/package=RChiSquare) - Chi-square goodness-of-fit and two-sample tests in one, two and three dimensions, with a [paper on arXiv](https://arxiv.org/abs/2612.01655).

<!-- <p class="added-hostname"><a href="https://rweekly.org/live" target="_blank" class="externalLink">📦 <i>Go Live for More New Pkgs</i> 📦</a></p> --> 
<p class="added-hostname"><a href="https://dirk.eddelbuettel.com/cranberries/cran/new/" target="_blank" class="externalLink">📦 <i>Keep up to date wtih CRANberries</i> 📦</a></p>

+ [RGUI](https://github.com/jkatr2/RGUI) - Sublime Text package for Windows that sends R code to RGui: run the current line or selection, source the whole script or a selection so it stops at the first error, and copy a data frame to the clipboard for pasting into Excel.

**CRAN**

+ [{stamp} 0.1.1](https://cran.r-project.org/package=stamp): Reproducible Artifact Store with Sidecars and Version History - A neat data engineering and workflow utility for versioning R objects alongside metadata sidecar files.
+ [{MEXGB} 1.0.0](https://cran.r-project.org/package=MEXGB): Mixed-Effect Extreme Gradient Boosting for Longitudinal Data - Combines the predictive power of XGBoost with random effects to properly handle clustered or repeated-measures longitudinal data.
+ [{spice} 0.1.0](https://cran.r-project.org/package=spice): Circuit Simulation with a 'SPICE3f5'-Derived Engine - Brings classic electronic circuit simulation directly into R, making it one of the most domain-unique additions on the list.
+ [{volumr} 0.1.0](https://cran.r-project.org/package=volumr): Interactive Volume Rendering of Gridded Three-Dimensional Fields - Enables interactive 3D volumetric visualization directly in R without needing external desktop software like ParaView.
+ [{tsvisibility} 0.1.0](https://cran.r-project.org/package=tsvisibility): Visibility Graphs and Partial Visibility Curves of Time Series - Converts time series data into complex network graphs to analyze structural dynamics and regime shifts.
+ [{maplore} 0.1.0](https://cran.r-project.org/package=maplore): Context Components that Help Readers Understand 'mapgl' Maps - Enhances interactive `mapgl` web maps with explanatory legends, annotations, and narrative context components.
+ [{zuhttp} 0.1.0](https://cran.r-project.org/package=zuhttp): Minimal HTTP Client Using Native System TLS - A lightweight, zero-bloat alternative to `httr2` or `curl` that relies directly on the OS's native TLS stack.
+ [{proxmint} 0.1.2](https://cran.r-project.org/package=proxmint): Client for the 'Proxmint' Free Proxy List - Useful for scraping workflows that require rotating through public proxy endpoints directly from R.
+ [{whatsnew} 1.0.0](https://cran.r-project.org/package=whatsnew): Package Version Comparison - A handy developer and sysadmin utility for auditing and diffing installed R package versions across environments.
+ [{GammaGammaCov} 0.1.0](https://cran.r-project.org/package=GammaGammaCov): Gamma-Gamma Spend Models with Covariates - Extends classic customer lifetime value (CLV) monetary spend modeling by allowing customer-level covariates.
+ [{softcats} 1.0.0](https://cran.r-project.org/package=softcats): Regression on Predicted Categories with Calibrated Probabilities - Solves the statistical bias that occurs when using upstream machine learning class predictions as downstream regression covariates.
+ [{stringSAS} 0.1.0](https://cran.r-project.org/package=stringSAS): SAS-Inspired Character Manipulation Functions - Implements familiar SAS string functions (like `SCAN`, `SUBSTR`, and `COMPRESS`) in R, easing code migration for legacy analytics teams.


### Updated Packages

<i>🔍 [Search on R-universe](https://r-universe.dev/search/) 🔍</i>

+ [{gptr} 1.3.0](https://broccolito.github.io/gptr/) - LLM agents that work on the objects in your live R session, with Claude, OpenAI, Gemini, Ollama or a Claude Code or Codex login; typed decisions with probabilities, and agent calls recorded as R scripts you can replay without model calls.
+ [parlayapiR 0.1.8](https://github.com/JacobiusMakes/parlayapiR/releases/tag/v0.1.8) includes an [offline basketball example](https://jacobiusmakes.github.io/parlayapiR/articles/line-shopping-and-devigging.html) that matches quotes by team and shows how the same price looks under two win-probability estimates.
+ [vistributions 0.2.2](https://blog.rsquaredacademy.com/posts/vistributions-0-2-2/) - distribution plots whose captions, shaded regions and input checks agree with the exact probabilities.
+ [{ggplot2} 4.0.5](https://cran.r-project.org/package=ggplot2): Create Elegant Data Visualisations Using the Grammar of Graphics - The foundational R data visualization package, implementing the layered grammar of graphics for building complex plots.
+ [{sf} 1.1-4](https://cran.r-project.org/package=sf): Simple Features for R - The industry standard for modern spatial vector data analysis in R, seamlessly integrating geometric operations with `dplyr` and `ggplot2`.
+ [{future} 1.83.0](https://cran.r-project.org/package=future): Unified Parallel and Distributed Processing in R for Everyone - A widely used framework providing a simple, uniform API for asynchronous and parallel computing across local cores or remote clusters.
+ [{S7} 1.0.1](https://cran.r-project.org/package=S7): An Object Oriented System Meant to Become a Successor to S3 and S4 - A major milestone in R's core architecture, combining the simplicity of S3 with the formal structure and multiple dispatch of S4.
+ [{easystats} 0.7.7](https://cran.r-project.org/package=easystats): Framework for Easy Statistical Modeling, Visualization, and Reporting - A popular meta-package uniting tools like `performance`, `parameters`, and `report` to streamline statistical model inspection.
+ [{lavaan} 0.7-4](https://cran.r-project.org/package=lavaan): Latent Variable Analysis - The go-to open-source package for Structural Equation Modeling (SEM), confirmatory factor analysis, and latent growth modeling.
+ [{sparklyr} 1.9.7](https://cran.r-project.org/package=sparklyr): R Interface to Apache Spark - Enables R users to filter, aggregate, and run distributed machine learning on massive datasets via `dplyr` syntax.
+ [{RPostgres} 1.5.0](https://cran.r-project.org/package=RPostgres): C++ Interface to PostgreSQL - A fast, `DBI`-compliant database driver essential for production data engineering workflows in R.
+ [{paletteer} 1.7.1](https://cran.r-project.org/package=paletteer): Comprehensive Collection of Color Palettes - A massive convenience meta-package giving you a single, unified syntax to access thousands of color palettes from across the R ecosystem.
+ [{shinyelectron} 0.3.0](https://cran.r-project.org/package=shinyelectron): Export 'Shiny' Applications as Desktop Apps using 'Electron' - A unique deployment tool that packages interactive Shiny web apps into standalone, cross-platform desktop executables.
+ [{mini007} 0.6.0](https://cran.r-project.org/package=mini007): Lightweight Framework for Orchestrating Multi-Agent Large Language Models - Brings multi-agent LLM orchestration workflows natively into R.
+ [{grumpy} 1.0.0](https://cran.r-project.org/package=grumpy): Read 'NumPy' '.npy' and '.npz' Files - A handy interoperability utility for reading Python NumPy binary arrays directly into R without needing a Python runtime via `reticulate`.
+ [{messydates} 1.2.0](https://cran.r-project.org/package=messydates): A Flexible Class for Messy Dates - A specialized date-handling class designed to parse, store, and compute with imprecise, uncertain, or incomplete historical dates (e.g., `"2026-12-??"` or date ranges).
+ [{retroglyph} 0.0.11](https://cran.r-project.org/package=retroglyph): A Trusted Mini-Agent to Reconstruct Individual Patient Data from Kaplan-Meier Images - A clever niche tool for meta-analysis that reverse-engineers raw survival data directly from published plot images.
+ [RcppEigen 0.5.0.1-1 on CRAN: It takes a village!](http://dirk.eddelbuettel.com/blog/2026/12/03#rcppeigen_0.5.0.1-1)
+ [myman 0.16.0 on CRAN: Three more waves!](http://dirk.eddelbuettel.com/blog/2026/12/02#myman_0.16.0)

### Videos and Podcasts

+ [Listen to the R-Weekly Highlights Podcast](https://serve.podhome.fm/r-weekly-highlights)

+ [shinyelectron: Turn a Shiny App into a Desktop App](https://www.youtube.com/watch?v=YifE_USlYYE)

+ [Full Year Statcast Data in Minutes!](https://www.youtube.com/watch?v=IT9zJ8Rn6K8)

### Gist & Cookbook



### Shiny Apps

+ [Hue R](https://j-ydi.github.io/Hue_R/) - Browser-based Shiny app (Shinylive) giving the RGB and HEX codes of every named R colour and 2,918 palettes, with colour vision simulation and a colour-blind check.


### R Internationally

+ [(Japanese) R言語で統計的因果探索 lingamr パッケージ](https://speakerdeck.com/bob3bob3/lingamr-20261121)
+ [Japan.R 2026 event page](https://japanr.connpass.com/event/409561/)

<!--<div class="post-more-begin></div><div class="post-more-end"></div>-->

### R Project Updates

Updates from [R Core](http://developer.r-project.org/blosxom.cgi/R-devel/NEWS):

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

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:4hek375gabqb27dz6biquuwv/app.bsky.feed.post/3n3wytmmpck2x" data-bluesky-cid="bafyreidbpuyktoames6oq6vrfe46h5voaqp4i6ycgjmmuvlimzyx7z545u" data-bluesky-embed-color-mode="system"><p lang="en">When you generate a matrix of functions in R it prints them as question marks lol.

Under the hood it&#x27;s actually a list with a dim attribute, and unpacking it with matrix subsetting still requires list subsetting as well.

The more you know 🌠
#RStats<br><br><a href="https://bsky.app/profile/did:plc:4hek375gabqb27dz6biquuwv/post/3n3wytmmpck2x?ref_src=embed">[image or embed]</a></p>&mdash; Adam Austin (<a href="https://bsky.app/profile/did:plc:4hek375gabqb27dz6biquuwv?ref_src=embed">@ataustin.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:4hek375gabqb27dz6biquuwv/post/3n3wytmmpck2x?ref_src=embed">December 6, 2026 at 4:07 AM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>
