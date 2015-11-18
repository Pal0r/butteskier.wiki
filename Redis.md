## Redis/Resque

Butteskier uses resque scheduler to run periodic tasks. 
***
To add a new task:  
1. Create a new rails job  
2. Add the job to the queue - config.resque_schedule.yml  
ensure redis is running:  
`redis-cli`  
To start redis:   
`redis-server`    
restart the workers:    
`rake resque:scheduler`    
`rake resque:work`  

To view the schedule que:  
`resque-web -L`  
www.butteskier.com/resque/overview
