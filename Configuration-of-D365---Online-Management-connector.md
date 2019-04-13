1. Create a new custom connector
Go to [https://web.powerapps.com](https://web.powerapps.com). Navigate to **Custom connectors** located under **Data** at the left navigation.

2. Click on **Create custom connector** and choose **Import an OpenAPI from URL**
![Create custom connector](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.48.46-AM.png)

3. Enter the name of your choice, and paste https://raw.githubusercontent.com/dynamicscode/Dynamics365CustomConnectors/master/D365-Online-Management-API.swagger.json in URL.
![Create custom connector](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.49.19-AM.png)

4. Use an appropriate Service URL. Refer to [https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/online-management-api/get-started-online-management-api](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/online-management-api/get-started-online-management-api)
![Service URL](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.52.11-AM.png)

5. Fill Client Id and Secret of an app created in [Pre-requisite](Pre-requisite). Resource URL should be the same as above step 4.
![Security](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.54.06-AM.png)

6. Once you save the security configuration, Redirect URL will be displayed. Ensure you have entered it in Reply URL of an app created in [Pre-Requisite](Pre-Requisite)
![Redirect URL](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.55.08-AM.png)

7. On the next page, all you need to do is clicking Create Connector.
![Create connector](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.54.26-AM.png)

8. On the test page, you can create a new connection and you will need to give a consent to your app.
![Create connection](http://blog.dynamicscode.net/wp-content/uploads/2019/04/Screenshot-2019-04-14-at-10.54.52-AM.png)

9. Now, create a Flow and search your connector!