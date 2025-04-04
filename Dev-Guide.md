
# Key Dependencies


### Server Side
The LTL tutor is implemented as a Flask web server, and uses:

- [ANTLR 4](https://github.com/antlr/antlr4), to generate the parser for various LTL syntaxes. 
- [SPOT](https://anaconda.org/conda-forge/spot) to generate LTL formulae, translate them to automata, and check the relations between them.
- [SQLAlchemy](https://www.sqlalchemy.org/) as an ORM. This is primarily used for logging.
- [Flask-Login](https://flask-login.readthedocs.io/en/latest/) for user session management.


### Client Side

- [BootStrap 4](https://getbootstrap.com/docs/4.6/getting-started/introduction/) for styling / responsive layout, etc.
- [Mermaid JS](https://mermaid.js.org/) to draw both traces and LTL syntax trees.


See [requirements.txt](https://github.com/brownplt/LTLTutor/blob/main/requirements.txt) and [conda-requirements.txt](https://github.com/brownplt/LTLTutor/blob/main/conda-requirements.txt) for a full list of dependencies.




#### ANTLR Use

To modify the parser, first:
   - Make your ANTLR changes in `src/ltl.g4`. 
   - Regenerate the parser (in Python) by running `antlr4 -Dlanguage=Python3 ltl.g4`.


# Testing

Tests currently consist only of Unit Tests. These are run using the [unittest](https://docs.python.org/3/library/unittest.html) framework, and are in the [test](https://github.com/brownplt/LTLTutor/tree/main/test) directory.

Test files must be of the form `test_*.py`

