In general, you can securely host your OME-TIFF image data on any of the Digital Slide Archive(DSA) servers (e.g., [Styx](https://styx.neurology.emory.edu/girder/#collections)) available online. 

However, if you need to host your own OME-TIFF data on a local machine or private cluster, installing a DSA platform locally is required. Steps to follow for installation  are available with this [link](https://github.com/DigitalSlideArchive/digital_slide_archive/tree/master/devops/dsa).


After successfully installing and running the local instance of DSA, you can configure HistoJS interface to access your images from the **Settings** form by adding the DSA local platform to the **DSA Hosts** as shown: 

![image](https://github.com/Mmasoud1/HistoJS/assets/36082112/49f9cdf7-91f8-430a-a677-bfe71a5405c8)

<br>
<br>

<br>
<br>

If local server can't be added and HistoJS shows this message "**No response from server**"  

<br>
<br>

<img width="1287" height="673" alt="image" src="https://github.com/user-attachments/assets/9a80647c-48fb-4d29-8698-ae319567d3a1" />


<br>
<br>

This issue is often caused by a Cross-Origin Resource Sharing (CORS) configuration problem. To verify whether CORS is the cause, open the browser developer console **(F12 → Console)** and look for CORS-related errors similar to the following:

<br>
<br>

<img width="1497" height="183" alt="image" src="https://github.com/user-attachments/assets/74400c9b-3e6b-46c0-bef3-6f2556e68bb6" />


<br>
<br>

In this case make sure to login to DSA as administrator using :

user: **admin** 

and 

password: **password** 

<br>
<br>

<img width="602" height="317" alt="image" src="https://github.com/user-attachments/assets/2c6a9561-16da-4882-86ca-4a6bb73c1339" />

<br>
<br>

Then go to  **admin console** - **Server Configuration** - **Advanced Settings**  and properly configure  **CORS Allowed Origins** and set it to * 

<br>
<br>
<img width="1834" height="883" alt="image" src="https://github.com/user-attachments/assets/774d2d3e-94fc-41d5-acb0-6f7889378840" />



