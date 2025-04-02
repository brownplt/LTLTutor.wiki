
## Server Side
The LTL tutor is implemented as a Flask web server, and has the following key dependencies:

- [ANTLR 4](https://github.com/antlr/antlr4), which is used to generate the parser for various LTL syntaxes. To modify the parser, first:
   - Make your ANTLR changes in `src/ltl.g4`. 
   - Regenerate the parser (in Python) by running `antlr4 -Dlanguage=Python3 ltl.g4`.
- **[SPOT](https://spot.lre.epita.fr/)** : In order to generate LTL formulae, translate them to automata, and check the relations between them.
- [SQLAlchemy](https://www.sqlalchemy.org/) as an ORM. This is used for logging.
- [Flask-Login](https://flask-login.readthedocs.io/en/latest/) for user session management



## Client Side


- [BootStrap 4](https://getbootstrap.com/docs/4.6/getting-started/introduction/) for styling / responsive layout, etc.
- [Mermaid JS](https://mermaid.js.org/) : Which is used to draw both tracers and LTL syntax trees.


See [requirements.txt](https://github.com/brownplt/LTLTutor/blob/main/requirements.txt) and [conda-requirements.txt](https://github.com/brownplt/LTLTutor/blob/main/conda-requirements.txt) for exact dependencies.





## Engineering Debt

- While psycopg2-binary is convenient for development and avoids the need for PostgreSQL client libraries, it's not recommended for production due to potential issues with the statically linked libraries. However, it's generally fine for many use cases, especially in smaller projects or where environment control (like on personal or managed servers) limits easy installation of the regular psycopg2.



## Unit Tests

