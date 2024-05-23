## Re-Generating Parser from ANTLR
```
antlr4 -Dlanguage=Python3 ltl.g4
```


## Engineering Debt

- While psycopg2-binary is convenient for development and avoids the need for PostgreSQL client libraries, it's not recommended for production due to potential issues with the statically linked libraries. However, it's generally fine for many use cases, especially in smaller projects or where environment control (like on personal or managed servers) limits easy installation of the regular psycopg2.

- MERMAID renders are bad, and often time out :(
  - I think the solution is here: See https://mermaid.js.org/config/usage.html?id=usage

