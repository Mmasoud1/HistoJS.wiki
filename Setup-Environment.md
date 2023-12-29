
- Install requirements
```bash
    3.4 < python < 3.8  is recommended
```


For deploying HistoJS on a cluster or a local client-side machine, first download or clone HistoJS repository:  
```bash
    git clone https://github.com/Mmasoud1/HistoJS.git
```


Then create histojs conda env 

```bash
    conda env create -f histojs.yml
```




After creating the histojs environment, from the root level of the repository open a new terminal, activate the env and run the python ResApi file:

```bash
    source activate histojs
    python RestApi.py
```

To run the local host in the browser, just start up a simple local server from the root level of the repository with any available port number 8xxx (e.g. 8020)

```bash
    python -m http.server 8xxx
```


-In the browser url open the local host: 

```bash
    http://localhost:8020/
```       
      
  


For using the backbone DSA server, you need to create a user account on any DSA servers and upload your OME image, cells mask, and channels metadata CSV file to your collection as in this link:

```bash
    https://styx.neurology.emory.edu/girder/#folder/658d5f2ca45554f5d9171e01
``` 


Please note: if the name of the OME image file is $fileName$.ome.tif (e.g. TONSIL-1_40X.ome.tif), the cell mask must be $fileName$_cellMask.tiff (e.g. TONSIL-1_40X_cellMask.tiff), and the Channel metadata CSV file should be $fileName$_channel_metadata.csv (e.g. TONSIL-1_40X_channel_metadata.csv)

The Channel metadata CSV file must have at least two columns: 'channel_number' and 'channel_name'

![Screenshot 2023-12-29 at 13-10-48 LUNG-3-PR_40X_channel_metadata](https://github.com/Mmasoud1/HistoJS/assets/36082112/2c8bc4ba-f162-4e3c-b32f-31b6e69b106d)



