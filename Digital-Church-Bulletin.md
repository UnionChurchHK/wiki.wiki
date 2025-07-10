# Digital Church Bulletin
Using the url http://bulletin.unionchurchhk.org the current version of the church bulleting for Sudnay Services is made available.

The digital version of the bulletin, a pdf file, is hosted using the Ekklesia 360, a web-based Contenet Management System. As the platform assigns a dynamic url to each uploaded media that cannot be reassigned, a URL redirection service is used to redirect the url http://bulletin.unionchurchhk.org to the actual url of the digitial media.

This documents provides a brief explanation of how URL redirection works and the instruction on how to upload and configure the redirection service.

## How URL redirection works
URL redirection, in its simplest form, is a technique that automatically forwards a user from one web address to another. It's the digital equivalent of a mail forwarding service, ensuring that you and search engines alike are guided to the correct destination, even if the original address has changed. This process is fundamental to a smooth and user-friendly web experience, as well as being a crucial tool for website maintenance and search engine optimization (SEO).

The magic behind URL redirection primarily happens through a conversation between your web browser (the client) and the website's server. When you type a URL into your browser or click on a link, your browser sends a request to the server that hosts the website. If a redirection has been set up for that specific URL, the server doesn't send back the webpage you requested. Instead, it responds with a special message containing a 3xx HTTP status code and a new URL in the Location header. This 3xx status code is a signal to your browser that the requested page has moved. Your browser then immediately knows to make a new request to the URL provided in the Location header, and it's this new page that ultimately loads.

<img width="600" src="https://github.com/user-attachments/assets/c65f6d5d-b09a-4f8d-a89a-59d910355dda" />
<img width="600" src="assets/redidection.io/HowURLRedirectionWorks.png" />

## Operations

To make a new service bulletin available under the URL http://bulletin.unionchurchhk.org follow these steps:
- Upload the Service Bulletin
- Update the Redirection Service

### Upload Service Bulletin
- Login to <https://my.ekklesia360.com>
- Select **Media Library** in the Media section from the side menu<br>
  <details><img width="200" alt="Select Media Library" src="https://github.com/user-attachments/assets/18be9b44-69c1-403f-82cb-ff8da7b3f28e" /></details>
- Click **Add New Media**<br>
  <details><img width="350" alt="Add New Media" src="https://github.com/user-attachments/assets/c307025c-9eb5-44a3-9848-e9d9f7aedaa7" /></details>
- Upload the PDF Version of the church bulletin<br>
  <details><img width="350" alt="Upload File" src="https://github.com/user-attachments/assets/753780ea-e63b-44a3-a9cc-67f02e8966e2" /></details>

  - Choose the file to be uploaded
  - Set Title & Description
  - Select **Service Bulletin** as category
  - Add keywords as required
  - Click **Save** to upload<br>
  
- Select the previously uploaded for the list of media<br>
  <details><img width="350" alt="image" src="https://github.com/user-attachments/assets/d2fcecdc-32bf-4d7a-a7f5-f9314e85f335" /></details>
- Select the link of and copy it to clipboard to configure the redirection service<br>
  <details><img width="350" alt="Select link" src="https://github.com/user-attachments/assets/f0d277ff-1196-4f59-a2e7-3ecfe93ab665" /></details>

### Update the URL redirection service
- Login to <https://redirection.io> 
- Open the Manager and select **Communications** from the list of available projects<br>
  <details><img width="250" alt="image18" src="https://github.com/user-attachments/assets/391ac88f-d13d-4fea-92c2-2108121c9ada" /></details>
- Click **Rules** and click the edit icon for the rule **://bulletin.unionchurchhk.org**
  <details><img width="200" alt="Rules" src="https://github.com/user-attachments/assets/0103429c-4ab9-4267-916a-5ef02adf53ed" /><img width="500" alt"Edit rules" src="https://github.com/user-attachments/assets/b14cb687-76b9-4284-9561-d55f4d2e24df" /></details>
- Click **Edit Actions** in the section Actions
  <details><<img width="600" src="https://github.com/user-attachments/assets/ac61f3bd-81d3-4530-94a7-39326045ef16" /></details>
  - Paste the link of the new service bulletin under **Target URL**
    <details><img width="600" src="https://github.com/user-attachments/assets/39972464-5843-4208-b6e7-39f45ea02006" /> </details>

  - Ensure the Redirection status code is set to **307 Temporary redirection**
  - Click **Save actions**
  - Click **Save this rule**
- Click **Publish changes** to activate the updated redirection configuration<br>
  (It takes approximately 45 seconds to activate the new redirection)
  <details><img width="600" alt="publish-rules" src="https://github.com/user-attachments/assets/bdf36df9-5f63-45e7-90cb-cca92ee9ff8f" /></details>
- Test the [redirection](http://bulletin.unionchurchhk.org) by connecting to http://bulletin.unionchurchhk.org