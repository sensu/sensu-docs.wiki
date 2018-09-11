Sensu docs now has a JSON validator test. The test is a Python script that looks for content inside the `{{< highlight json >}}{{< /highlight >}}` tags, within all .md files inside the content directory and then validates it against the Python json library.


Guidelines due to technical inconsistencies:
1.  Any JSON related log entries should be put into shell tags `{{< highlight shell >}}{{< /highlight >}}`. The validator will then skip over them. In using json tags, the Python json library throws an error for multi-line log snip-its as they are not valid JSON. Log entries will also retain their code look on the final documentation site.

Example:
`{"timestamp":"2018-06-10T16:39:15.988000+0200","level":"warn","message":"transport connection error","reason":"tcp connection lost"}
{"timestamp":"2018-06-10T16:39:15.989000+0200","level":"warn","message":"transport connection error","reason":"possible authentication failure. wrong credentials?","user":"sensu"}`

2. Some Sensu 2 JSON blocks should go into shell tags `{{< highlight shell >}}{{< /highlight >}}`. Through testing in the Python library and Sensu 2, there are examples that work with Sensu 2, `sensuctl create -f file.json`, but fail in the Python library. As well as, work in the Python library but fail for `sensuctl create -f file.json`.

Example that works in Sensu 2 but not in Python json library:
`{
  "type": "CheckConfig",
  "spec": {
    "name": "marketing-site",
    "command": "check-http.rb -u https://dean-learner.book",
    "subscriptions": ["demo"],
    "interval": 15,
    "handlers": ["slack"],
    "organization": "default",
    "environment": "default"
   }
}
{
  "type": "Handler",
  "spec": {
    "name": "slack",
    "type": "pipe",
    "command": "handler-slack --webhook-url https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX --channel monitoring'",
    "environment": "default",
    "organization": "default"
  }
}`


Things to make the test better:

- Add original file line numbers to JSON output so users can find their issue faster. Use a find to locate them for now.
- Possibly move the script to another language that has a json library that plays nicer with our doc code base (Go or Ruby?)