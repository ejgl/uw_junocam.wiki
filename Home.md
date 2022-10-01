Welcome to the uw_junocam wiki!

To install uw_junocam, follow these steps:

First clone the git repository, then navigate to the repository folder.

In a terminal, run:

    conda create --name uw_junocam -c conda-forge python numpy Pillow astropy astroquery httpx rich flask
    pip install pds.api_client

Next, run:

    cd uw_junocam_client
    npm install
    npm start --port 3001

