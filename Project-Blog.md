# 3/7/2022
Today I did some research on potential database frameworks to use and decided to use Postgres as most members of the team are familiar with this database. I also drew up some ideas for the schema which is relatively straightforward.

# 3/14/2022
This week I started a few github issues so that we could keep track of what had to be tackled next for the project. I also added the required documentation such as a code of conduct and contributing guidelines.

# 3/18/2022
This week I continued to work on the database. We decided to store most user information globally. This has the benefit of allowing us to optimize the number of query calls we need to execute with the drawback of lookup time for other user configuration settings. This could be done locally by using a browser cache.

# 3/25/2022
This past week I was working on the redirect logic for the extension. I researched npm/Chrome's API in order to understand what functions I could utilize to accomplish this. I ended up using Chrome's WebRequest onLoad function to hook into a link click event. After this I can return what I want to happen.  If the backend call decides that a link is suspicious I can return a redirect to the current page instead of going to the clicked link. I also started working on the frontend link filtering logic.

# 4/4/2022
This week I continued work on the redirect logic. I also finished writing the fetch request for filtering logic when a user clicks on a link. One fix I had to do was to add a timer to prevent a website from infinitely triggering the onLoad hook which would prevent the user from performing any actions.
