
`> docker-compose run web dumpdata --help`  - helps for dump database tables
example

`> docker-compose run web dumpdata results.ResultsFact`

results: output to console json view of results.ResultsFact (taken from results/migrations/0009_add_facts_12_13_data.py ) 

remove docker container with volumes (e g there is some troubles with db etc)
 
`> docker-compose rm -v`