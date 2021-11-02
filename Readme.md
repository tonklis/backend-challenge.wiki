# Setup notes

In dev and prod environments, the project uses sidekiq to run two background jobs: 1) bitly url shortener 2) web scraper

The bitly API key is stored in the rails secrets, I'll email the secrets.yml.key.

# Commits and branches

## Master

During the 4 hour limit I periodically committed everything directly into master. 

By the end of I managed to cover the required use cases but my search algorithm was a bit faulty.

## Overtime

In this branch I finished the search functionality. It traverses the bi-directional friendships from a source member, and returns all of the possible paths that might lead to the topic (if found outside the direct friendships).

In the end I select the shortest path and return it to the user in a hash format like this one:

`{`
`"topic result 1" => [member_2nd_degree, ..., member_nth_degree, target_member],`
`"topic result 2" => [member_2nd_degree, ..., member_nth_degree, target_member]`
`}`

# Further development

Some things I wanted to do but ran out of time:

1. add tests for background jobs
2. authentication and authorization
3. improvement of the search algorithm
