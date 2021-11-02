# General notes

This project behaves like an API - only json views are provided.

In dev and prod environments, it uses sidekiq to run two background jobs: a) bitly url shortener b) web scraper

The bitly API key is stored in the rails secrets, I'll email the secrets.yml.key.

# Commits and branches

## Master

During the 4 hour limit I periodically committed everything directly into master. 

By the end of it I managed to cover the required use cases but my search algorithm was a bit faulty.

## Overtime

In this branch I finished the search functionality. It traverses the bi-directional friendships from a source member, and returns all of the possible paths that might lead to the topic (if found outside the direct friendships).

In the end I select the shortest path and return it to the user in a hash format like this one:

`{`
`"topic result 1" => [member_2nd_degree, ..., member_nth_degree, target_member],`
`"topic result 2" => [member_2nd_degree, ..., member_nth_degree, target_member]`
`}`

# Further development

Some important things that I'd love to continue working on (but ran out of time :)

1. Authentication and authorization
2. Tests for background jobs
3. Improvement of the search algorithm. Some ideas for this: 
* I tried hard to provide the shortest path but maybe it is just nice to have and I can stop the traversing as soon as a first path is found 
* asynchronously create a weighted tree every time a friendship is added and perform the search on it. We would sacrifice real time results but we would have lots of room of improvement for performance and scalability