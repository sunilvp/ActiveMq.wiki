Welcome to the ActiveMq wiki!

Steps for configuring git:  
git remote add origin https://github.com/sunilvp/ActiveMq.git    
git push -u origin master
With this  we will have the repository setting on the intellij.  

Steps for configuring git on intellij:
Change the network proxy setting to enable it to communicate with git. 
Setting http proxy: 135.245.168.45 and port as 8000 in use proxy settings. 
And in the github settings check if the git connection is working fine. 

Starting multiple activemq instances:
 `./activemq create instanceB`  
 inside the main bin folder of downloaded activeMq with this we will create a new instanse inside bin folder with name of given name.

Settings which has to be changed for multiple activemq instance to be running , common port numbers has to be changed:
In the configuration file we have to change, the transport connectors to specify a different port numbers so that it will start in a seperate port.  

` <transportConnector name="openwire" uri="tcp://0.0.0.0:61618?maximumConnections=1000&'    
`amp;wireformat.maxFrameSize=104857600"/>`    
            `<transportConnector name="amqp" uri="amqp://0.0.0.0:5674?maximumConnections=1000&`    `amp;wireformat.maxFrameSize=104857600"/>`    

and change in jetty.xml the management console port for both so on different port it will be listening on.   

Then start the instance with cd new-folder/bin/ ./instanceName console wil start an perticular instance.  


Setting up network and transport connectors:  
      `  <networkConnectors>  
                 <networkConnector name="local" uri="static:(tcp://localhost:61618)" duplex="true" />  
                 <networkConnector name="reomote" uri="static:(tcp://135.250.28.233:61616)" duplex="true" />  
        </networkConnectors>`  
