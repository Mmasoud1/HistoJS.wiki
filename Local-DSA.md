In general, you can securely host your OME-TIFF image data on any of the Digital Slide Archive(DSA) servers (e.g., [Styx](https://styx.neurology.emory.edu/girder/#collections)) available online. 

However, if you need to host your own OME-TIFF data on a local machine or private cluster, installing a DSA platform locally is required. Steps to follow for installation  are available with this [link](https://github.com/Mmasoud1/digital_slide_archive/blob/master/ansible/README.rst).


After successfully installing and running the local instance of DSA, you can configure HistoJS interface to access your images from the **Settings** form by adding the DSA local platform to the **DSA Hosts** as shown: 

![image](https://github.com/Mmasoud1/HistoJS/assets/36082112/49f9cdf7-91f8-430a-a677-bfe71a5405c8)

<br>
<br>

If local server can't be added and show this message "No response from server"  

<img width="1287" height="673" alt="image" src="https://github.com/user-attachments/assets/9a80647c-48fb-4d29-8698-ae319567d3a1" />

<br>

then the problem comes from CORS such that to be more verified :

<img width="1497" height="183" alt="image" src="https://github.com/user-attachments/assets/74400c9b-3e6b-46c0-bef3-6f2556e68bb6" />

<br> 
In this case make sure this advanced settings properly configured such that CORS Allowed Origins is set to * 

<img width="1834" height="883" alt="image" src="https://github.com/user-attachments/assets/774d2d3e-94fc-41d5-acb0-6f7889378840" />



