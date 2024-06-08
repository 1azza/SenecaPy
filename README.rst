SenecaPy
--------
**PLEASE NOTE I HAVE NOT WORKED ON THIS PROJECT IN A WHILE AND IT MAY NOT BE WORKING**
The reverse engineering process involved:
	•	Analyzing network traffic to identify API endpoints and their parameters.
	•	Decoding and understanding the structure of requests and responses.
	•	Handling authentication and session management.
	•	Ensuring compatibility with various functionalities offered by Seneca Learning.

A python library to interact with the senecalearning.com API

.. image:: example.gif

Installing
----------

**Python 3.8 or higher is required**

To install the library run the following command:

.. code:: sh

    # Linux/macOS
    python3 -m pip install -U SenecaPy

    # Windows
    py -3 -m pip install -U SenecaPy


To install the development version, do the following:

.. code:: sh

    $ git clone https://github.com/1azza/SenecaPy
    $ cd SenecaPy
    $ python3 -m pip install -U .



Quick Example
-------------

.. code:: py

    import seneca
    from pprint import pprint


    #This script will attempt to output answers from a seneca course

    url = input('Please enter url for seneca course')
    data = seneca.course.getanswers(url)
    pprint(data)
    






  
