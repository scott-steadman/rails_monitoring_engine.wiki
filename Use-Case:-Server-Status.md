GET ```<engine_path>/status```
  * Returns a 200 status code ```{ "status": "OK"}``` and, possibly, some other metadata if the server is operating normally.
  * Returns a 500 status code and an [Error](/ss/rails_monitoring_engine/wiki/Error) otherwise.

# Relevant Issues
- [8](/ss/rails_monitoring_engine/issues/8)