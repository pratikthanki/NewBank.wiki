We have the choice of In-memory vs Traditional Databases

I personally feel we should use an in-memory database for the following reasons:
1.	It doesn’t require installation making it easier to deploy as we are still developing.
2.	It makes experimentation easier, if we change the structure of the database, all we need to do is restart the application. For the database, this is a more complex process that entails rollbacks/coordination between different installations.
3.	Even when we have deployed to a production database, an in-memory database can still be retained and used for unit testing.

There are various types of in-memory, I will recommend that we go with one that uses SQL.
When we eventually change to a production database eventually, all we need to do is change our configuration and not our code. I am also recommending a database that its implementation language is Java. I found 3 likely choices with these characteristics and out of these, I think the H2 fits our purpose best for the following reasons:
1.	It uses JDBC. JDBC is an SQL-based API created by Sun Microsystems to enable Java applications to use SQL for database access.
2.	It has been recently updated.
3.	It supports stored procedures.


Please see the link below that shows its functions in comparison with others.

Please feel to critique and let me know your thoughts



[Please Click to see Database Comparisons](https://db-engines.com/en/system/Derby%3BH2%3BHyperSQL)

