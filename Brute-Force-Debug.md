## Kill Ports

To list any process listening to the port 8080:

`lsof -i:8080`

To kill specific process

`kill -9 16085`

To kill violently 

`kill -9 $(lsof -t -i:8080)`

[Stackoverflow](https://stackoverflow.com/questions/11583562/how-to-kill-a-process-running-on-particular-port-in-linux/32592965)