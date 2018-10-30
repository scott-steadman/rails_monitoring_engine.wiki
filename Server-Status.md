GET ```/status```
  * Returns a 200 status code ```{ "status": "OK"}``` and, possibly, some other metadata if the server is operating normally.
  * Returns a 500 status code and an [Exception](/ss/rails_monitoring_engine/wiki/Exception) otherwise.
