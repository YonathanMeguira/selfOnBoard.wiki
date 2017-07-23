### News API
***

The news API is based on nodeJS and is currently hosted on [Heroku](https://cyber-news-scrapr.herokuapp.com/news).

It returns a set of news in JSON format.

The API goes to 'http://www.technewsworld.com/perl/section/cyber-security/' and scrapes the news from there.

It returns an array of 10 news, then on the client side, a subset of this array is generated showing 3 random elements at all page loads.

Hence, the news will always be different.

Here is the [the link to the GIT that holds the API](https://github.com/jonathanmeguira/news-scraper)

### Rest of APIs
***

All the other APIs, you can find explanation on jdev01:4580/help