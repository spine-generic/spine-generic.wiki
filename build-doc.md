Doc is built via sphinx on ReadTheDocs. 
Before building the doc you might want to create a virtual environment:
~~~
virtualenv venv
source venv/bin/activate
~~~

Then install the libs, incl. the ones needed for the documentation:
~~~
pip install -r requirements.txt .[docs]
~~~

Then you can build the doc:
~~~
cd docs
make html
open _build/html/index.html
~~~