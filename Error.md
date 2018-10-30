An Error is a JSON encoding of a ruby Error instance and will look like this:

```json
{
  "error": {
    "class":      "ActionController::ParameterMissing",
    "message":    "param is missing or the value is empty: id or ids",
    "backtrace":  [
      ".../bundle/ruby/2.2.0/gems/actionpack-4.2.1/lib/action_controller/metal/strong_parameters.rb:249:in `require'",
      ".../app/controllers/foo_controller.rb:31:in `ids'",
      "..."
    ]
  }
}

```

# Relevant Issues
- [9](/ss/rails_monitoring_engine/issues/9)