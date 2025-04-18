## todo


## Screenshot

## Terms
* Topic is more of a general title based on headline, sent to open AI to make it queryable. 
* Category is [listed here](https://github.com/spacesedan/sentiflow/blob/main/internal/topic_generation/topic_generation.go#L123)
* News API -https://newsapi.org/

## Flow so far

1. Goes through NewsAPI
2. Gather data and generate topics
3. Sends to openAI to make the topics queryable
   * Contains topic, category, link, and original title. 
4. Once queryable, it searches Reddit for that topic 
5. Get a sentiment response back


## End Goal

* The project can be visited by end users
* The visitor can click on topics based on trending headlines
* The visitor can search for past headlines
* They get a sentiment score based on how the internet (Reddit) feels.
* When a visitor lands, they see
    * Overview of varying content based on positive (green), negative (red), neutral
    * Search bar, which when typed, opensearch pops up.
    * Search bar can be searched by topic or category (NOTHING ELSE!)
    * Minimalist like Google Search page?
* When search is completed - 
    * they see the latest results:
    * They will just see one topic for now. (In the beginning, it'll just be one-offs)
    * If there's MORE than one topic, show that.
    * This is a URI for the topic (think craigslist)
    * Provide other topics to fill up the page (Newest topics)

## Frontend dev todos
* make sure FE dev knows how to use docker, and spin up the project
* FE dev needs to pick frontend stack
* Get access to the repo
* Frontend dev would need to know how.
* Provide a json simulation. 

## Roadmap

0.7.0 - Current
* Topics are categorized

0.8.0
* An API for Frontend to consume (payload for rest api)
* Schema for Frontend is defined
* Plug a database into the pipeline -- Currently everything into memory. Paste it to PostGres, Redis, OpenSearch.
* A basic frontend
* Add a changelog.md

0.9.0
* Provisioning on AWS
* Add a readme.md
* Domain/subdomain
* Flowchart of services and how they work
* Define SCHEMA of rest api ([OpenAPI Standard?](https://swagger.io/specification/))


0.10.0
* FrontEnd Polish and things look good?

1.0.0  - Launched
* The link exists
* Fully working project

## Future Releases

* More content sources (Google Trends, HackerNews)
* Build your own topic of interest -> "Marvel Rivals" versus gathering from NewsAPI
* Timeline for positive/negative/etc when sent to Reddit.
