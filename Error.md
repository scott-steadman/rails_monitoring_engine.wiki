An Error is a JSON encoding of a ruby Error instance and will look like this:

```json
{
  "error": {
    "type":       "ActionController::ParameterMissing",
    "message":    "param is missing or the value is empty: id or ids",
    "backtrace":  [
      ".../bundle/ruby/2.2.0/gems/actionpack-4.2.1/lib/action_controller/metal/strong_parameters.rb:249:in `require'",
      ".../app/controllers/ydna_controller.rb:31:in `ids'",
      ".../app/controllers/ydna_controller.rb:37:in `remove_old_test_results'",
      ".../app/controllers/ydna_controller.rb:8:in `create'",
    ]
  }
}

```