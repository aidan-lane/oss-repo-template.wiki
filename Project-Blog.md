# 3/7/2022
Today I did some research on potential database frameworks to use and decided to use Postgres as most members of the team are familiar with this database. I also drew up some ideas for the schema which is relatively straightforward.

# 3/14/2022
This week I started a few github issues so that we could keep track of what had to be tackled next for the project. I also added the required documentation such as a code of conduct and contributing guidelines.

# 3/18/2022
This week I continued to work on the database. We decided to store most user information globally. This has the benefit of allowing us to optimize the number of query calls we need to execute with the drawback of lookup time for other user configuration settings. This could be done locally by using a browser cache.