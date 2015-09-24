Development Environment Setup

1.  It is recommended that a virtual environment be created for development.  I like to create a virtual environment called 'venv34' in the mrfitty directory like this:

    `python3 -m venv venv34`

    Activate the new virtual environment:

    `venv34/bin/activate`

2.  Now setuptools must be installed in the venv34.

    `wget https://bootstrap.pypa.io/ez_setup.py -O - | python`
