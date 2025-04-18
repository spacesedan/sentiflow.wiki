## todo

* Add a changelog.md
* Add a readme.md
* Verify that this is a versioned project
* Domain/subdomain
* Flowchart of services and how they work
* Define what that rest api looks like ([OpenAPI Standard?](https://swagger.io/specification/))

## Screenshot

## Terms
* Topic is based on headline, sent to open AI to make it querable
* Category is [listed here](https://github.com/spacesedan/sentiflow/blob/main/internal/topic_generation/topic_generation.go#L123)

## End Goal

* The project can be visited by end users
* The visitor can click on topics based on trending headlines
* The visitor can search for past headlines
* They get a sentiment score based on how the internet (Reddit) feels.
* When a visitor lands, they see
    * Overview of varying content based on positive (green), negative (red), neutral
    * Search bar, which when typed, opensearch pops up.
    * Search bar can be searched by topic, category
    * Minimalist like Google Search page?
* When search is completed, they see:
    * A bunch of topics that pop up
    * This is a URI for the headline (think craigslsist)
    * 

## Roadmap


0.7.0 - Current
* Topics are categorized


0.8.0
* An API for Frontend to consume (payload for rest api)
* Plug a database into the pipeline -- Currently everything into memory. Paste it to PostGres, Redis, OpenSearch.
* A basic frontend

0.9.0
* Provisioning on AWS

0.10.0
* FrontEnd Polish and things look good?

1.0.0  - Launched
* The link exists
* Fully working project

## Future Releases

* More content sources (Google Trends, HackerNews)
* 

