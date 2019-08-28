# Sending Form Data
###### https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data

***

### Where does the data go?
![](https://developer.mozilla.org/files/4291/client-server.png)
* 'https' is used for request and response.
* The form is information to be delivered in the HTTP request to the server.

***

### Form
* Action attribute: contains a valid URL (the url where the data will be sent).
* Method attribute: 'get' or 'post' (_how_ the data will be sent from browser to server).

### If a form is sent to the server via...
* `GET` the data sent to the server is **appended to the URL**.
* `POST` the data is **appended to the body of the HTTP request** (More secure).

