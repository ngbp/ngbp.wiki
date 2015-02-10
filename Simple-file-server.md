You may find it convenient to run a simple server during development. If you have python installed (it comes pre-installed on Mac and most Linux systems) you can run this command (do it inside the ngbp folder):

    python -m SimpleHTTPServer 8080

This serves files on port `8080`.

In another terminal run the command `grunt watch`, then go to http://localhost:8080/build/ and you can make code changes and see them in the browser.