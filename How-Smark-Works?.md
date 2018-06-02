Smark is a Smark application builder, it consists of two components:

1. A web application that creates application specifications, which is a XML file and generate the application codes on the fly.
2. A standalone thread/server that build the application , run the application and works as the query server to serve the SQL queries from web builder to let user interactively build queries.

Smark builder generate the application XML that contains the tasks configurations, it also generates the code that locates in the the generated sub packages.The generated codes should not be manually changed by end users.




