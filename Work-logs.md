Welcome to the Loja-Faria wiki!

20/11

      Worked on the web services project, not yet integrated with online version;

      Added methods to the webservice as well the Data library to be used by the web service;

      Changed all use of Data library in Loja;

21/11

      Add functionality to the shop controller, calling the web service to make the purchase;

      Receive the response on the dashboard and display it as a notification;

22/11

      Implemented new names and rearanjed all calls to the web service, still yet to connect all. Web service returns no
        product yet.

3/12
       
     Web Api working correctly. Shop is getting product information trough http requests.

13/12

     Minor error on handling strings in the store controllers, all fixed. Started on calling the final store action to 
     call web api but having issues with javascript, usual...

10/12
      
      Fixed issue calling Cart rest web service. Carts now flow to the dashboard. Yet to implement ajax refresh on the 
      cart table. Not forgetting to implement log system as having only services may have loss of information.

11/02 e 12/02

      Added authentication control and login page to the web application. Still left to add table of users to dashboard.

15/02

      CI/CD to azure. Deployed new website version and dashboard can now add products.

17/02

      Authentication now haves password recovery through email.