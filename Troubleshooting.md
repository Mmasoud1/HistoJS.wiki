

## Analysis Phase

### Loading Boundaries

**getApiKey**:

**Error:**  Status 401 Unauthorized

**Solution:**  Login to DSA server on the server first and then in HistoJS


***


**Create Boundaries From Dapi**:

**MemoryError:** Unable to allocate 1.01 GiB for an array with shape (16125, 16843) and data type float32.

**Solution:** Free memory, close any memory hungry applications (e.g., online streaming media) 

***

**Flask**

**OSError:** [Errno 98] Address already in use

**Solution:** netstat -tulpn    // to find which PID to kill if possible, then  $ kill -9 pid

<br/>
<br/>


**Flask 1.1.2**

**ImportError:** cannot import name 'escape' from 'jinja2' (/usr/local/lib/python3.8/site-packages/jinja2/__init__.py)

**[Solution:](https://github.com/pallets/flask/issues/4494)** pip uninstall Jinja2, itsdangerous, werkzeug   and then  pip install  Jinja2==3.0.3, itsdangerous==2.0.1, werkzeug==2.0.2

Installing flask-1.1.4 will also installing Jinja2-2.11.3 Werkzeug-1.0.1 click-7.1.2 flask-1.1.4 itsdangerous-1.1.0


<br/>
<br/>

**Save feature data locally**

**Connection Error:** Cross-Origin Request Blocked, 414 URI Too Long

**Solution:** install proper Flask version (e.g., 1.1.2)


***

**Get Python Packages:**  pip freeze > requirements.txt

**Get outdated packages:** pip list --outdated
