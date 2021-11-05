Below are a list of research projects that our group is working on (or wants to work on but we need help!)

**If you are interested in working on one of these projects or gaining some research experience follow these steps:** 

1. Create a [Github account](https://github.com/join)
2. Create an [issue](https://github.com/BITS-Research/Lab/issues/new) in this repository.
3. Title the issue with a description of the project you want to work on (see below for specific projects we need help with). Then describe the following:
- Why you are interested in this research project (e.g. Do you have experience with this topic? Does it sound cool and you just want to find out more? etc.) 
- Spend 5 minutes googling some of the keywords of the project. What did you find? What ideas or questions does this spark for you in working on this research project?
- What is your availability for working on this research? (e.g. I can devote 5-10 hours per week for the next two quarters)
- Suggest a time to meet with me in the next seven days to discuss, and leave an email where I contact you. 
5. I'll follow up with you to schedule a time to meet. 
6. That's it! 

**Projects that need immediate research help**

- **Issues using open data**: We would like to update to data collected for a [previous study](https://asistdl.onlinelibrary.wiley.com/doi/full/10.1002/pra2.2017.14505401172) of how open data issues are communicated to public data owners. This project will require you to apply categories to existing issues that we have scraped from the web. No experience is needed to work on this project, but an interest in qualitative coding would be helpful. 

- **An interactive tool for data privacy judgements** - We are interested in developing a software package to conduct interactive surveys. This project will require you to be able to work in Python, and understand general web development. This will be a fun, and ongoing project with potential for very high impact. 

- **Web accessibility of Elected Officials Websites** - Candidates running for mayor or city council often develop websites that make clear their positions on important issues to voters. But, often these websites don't include design that makes them accessible to all voters. We have been building automated tools to assess candidate websites see https://github.com/BITS-Research/access-2020-localelections - but we need help collecting more web addresses for the 2022 election cycle. If you want to sign up for a project to do over the summer of 2022 (or in Spring 2022) please submit an issue and we will get in touch!

- **Building computational models for city council debate analysis** - City and county council data is rarely studied or used in large-scale comparative studies because each city and county may use entirely unique archiving systems compared to one another. We built [Council Data Project](https://github.com/CouncilDataProject) to 1: improve the accessibility of council information, and 2: to generate standardized council meeting datasets as easily as possible. What can we do with this data? We can measure:
    - topical shift over time (i.e. what topics are "trending" in council)
    - topical latency (i.e. how long does it take for a topic to be discussed after it is discussed by activists)
    - how to build purely computational methods for segmenting the multi-hour-long meetings into their discreet parts (i.e. public comment, discussion on bill a, discussion on bill b, etc.)
    - fine tuning models for audio classification (i.e. label each sentence in the transcript with the speaker)
    - measure the sentiment of the meeting (i.e. what was the language that public commenters used to discuss a policy vs what was the council members used to discuss a policy)
    - And much more! **For the web-devs and data visualization minds**, all of these ideas also should have some web application component to them, for after we build the model, we will want to deploy it to all deployed instances of Council Data Project. Many of these are more fleshed out on our roadmap: https://github.com/CouncilDataProject/cdp-roadmap/issues -- some Python experience encouraged.

Below are projects that are not started or in the early stages of development. If you are interested in one of these projects it will take some additional time to get started, but all of these have potential for being a capstone, independent study, or gaining research experience.

- **Fines and Fees in Public Libraries** We've previously collected a bunch of data on public libraries that have eliminated or reduced fines for late materials -- > https://github.com/OpenDataLiteracy/FinesAndFees ... We want to update this dataset. This will require conducting basic web searches and entering data on a spreadsheet - no experience is required. 

- **The transfer of open data into research literature**: In a [previous study](https://arxiv.org/abs/1802.03074) we collected all mentions, citations, and references to open data that were used in scientific publications. We have now updated this data and we are looking for help coding and analyzing the data for publication. **If you are new to research this is an excellent project to start with.**  

- **Persistence of Controversial Data on the Web** : Datasets used in the machine vision are often flagged by the research community as potentially harmful, and then pulled down by the dataset creator / institution supporting the controversial work. Here are some examples from [Adam Harvey](https://twitter.com/adamhrv/status/1278604672408997889):

    - HRT Transgender dataset (2017)
    - MS-Celeb (2019) *partial
    - Duke MTMC (2019)
    - Unconstrained College Students (2019)
    - UMD Faces (2019)
    - Brainwash (2019)
    - MegaFace (2020)
    - Oxford Town Centre (2020)
    - TinyImages (2020)

    You can still find many of these available - either through following links on github where other researchers have downloaded them and are still promoting their use, or even in the Internet Archive's WayBack Machine (e.g. the TinyImages Dataset [here](https://web.archive.org/web/20191220012349/http://horatio.cs.nyu.edu/mit/tiny/data/index.html)) Also see this [FT story](https://www.ft.com/content/cf19b956-60a2-11e9-b285-3acd5d43599e) on who is using your face. 

    This idea is related to another project that I have some literature around: How do privacy breaches / illicit data scraping / unethical access to data get mentioned in scientific literature: A number of very public data breaches - such as Facebook leaks, Ashley Madison data dumps, PII exposure in FOIA, Craigslist scraping have received media attention for breaking social norms (and in some cases laws) around data access. However, these data sources are still very popular in some social science fields. This project would do an exploratory study to see how this data is referenced and described in social science publications. If you're interested in this project I have a number of publications that draw upon this data as a starting point.