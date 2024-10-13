Our impact data integration feature involves connecting project data sources to our Python API. This allows us to display the impact data on the project's profile page and feed it to the ReFi Impact Dashboard.

## Structure

Given the varied data sources, each project we integrate has a dedicated JSON file listing the data source, metrics data to collect, and other parameters like denominators and corresponding database ID. Each JSON file is then stored in the project database, attached to its respective project.

We have a Python script that loops through all of the JSON files, requests the data from the various sources, and then updates the database. 

In our database, we have a table "CompanyImpactMetric" that stores the metrics and a table "CompanyImpactData" that stores the data consumed by the front-end via our API. 

Note that we don't call the project's data source(s) directly on profile page load. Everything comes from our own database.

## Challenges

- We don't think Baserow is the long- or even medium-term solution for storing impact data. It's API response page size is only 200, which means multiple calls are needed to, for example, load the dashboard. For this reason and to better support shared data, we think it necessary to find a different platform.
- The lack of any sort of standardisation (except in the case of Dune and The Graph) has meant that it can often take a lot of manual work to integrate even a single project's data. A hope is that more projects will leverage Dune and The Graph to make their on-chain data publicly available.