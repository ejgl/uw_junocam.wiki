To install uw_junocam, follow these steps:

In a terminal, run:

    conda create --name uw_junocam -c conda-forge python numpy Pillow astropy astroquery httpx rich flask
    pip install pds.api_client

Next, run:

    cd uw_junocam_client
    npm start

