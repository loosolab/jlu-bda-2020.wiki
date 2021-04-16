# Problems and Solutions

### Logfiles

Tf Analyzer uses the logging package to save information about errorstates as well as some other miscellaneous information. Logfiles can be found at `/outputpath/logs/timestamp_tfanalyzer.log`. If an error occurs it should contain all relevant information.

### Webconsole and Browser requirements

Tf Analyzer works on most modern browsers. Any browser that supports WebGL and that is supported by Angular (see [Angular Browser Support](https://angular.io/guide/browser-support)) should work.



If errors occur during the visualization step it is best to look at the browser console to find out where the issue originates. How to open it depends on the browser that is used:

- On Firefox press `ctrl + shift + j` or go to the menu -> Web Developer -> Browser Console
- On Chrome and other Chromium based browsers (Edge, Vivaldi, Brave, ...) press `F12` or `ctrl + shift + j` or go to the menu -> More Tools -> Developer Tools
- On Safari the Developer Console has to be enabled before it can be used, please refer to the browsers [Documentation](https://support.apple.com/guide/safari/use-the-developer-tools-in-the-develop-menu-sfri20948/mac)

---

## Known Issues
### generate_pickle.py throws FileNotFoundError

```
Traceback (most recent call last):
  [...]
  File "<path-to-repo>/bin/scripts/generate_pickle.py, line X, in parse
    tfs = [x for x in os.listdir(os.path.join(data_path, genome, biosource, [...])]
FileNotFoundError: [Errno 2] No such file or directory: '<output-directory>/data/...'
```

This usually occurs when the validation and sorting processes were interrupted during a previous run. The download scripts report no new data to be downloaded and the pipeline skips to the generation of dictionaries, but the required files may not have been created yet.

In this case, the `--redo_file_validation` argument can be used to validate the files regardless of wether new files have been downloaded or not.

### "Cannot find module..." when launching the web server

```
An unhandled exception occured: Cannot find module '@angular-devkit/build-angular/package.json'
Require stack:
[...]
```

To fix this, navigate to the `visualization/` directory and run

```bash
$ npm install --save-dev @angular-devkit/build-angular
```

Afterwards, run

```bash
$ ng serve
```

in the same folder or

```bash
$ python ../bin/tf_analyzer.py --visualize
```

to start the server.

### Ports/address already in use when running web app
The web application currently listens on ports `4200` and `5000`. Ensure that no other program is using them (e.g. with `netstat` on Linux) before running TF Analyzer.

#### Changing Ports and URL:

Ports for Angular and Flask can be adjusted if it is not possible to free up the used port. However this requires modifying the sourcecode, so it is recommended to free up the port if possible.

**For Flask:**

In the file `bin/scripts/visualization_app_api_start.py` in line 36
Change the port in `app.run(debug=True, port=5000)` to the port you want.

You can also change the host by changing that to `app.run(host="YourHost", debug=True, port=5000)`

**For angular:**

In the file `bin/tf_analyzer.py` in lines 131 and 271
Change `subprocess.call(['ng', 'serve']` to `subprocess.call(['ng', 'serve', '--port', 'YOURPORT']`.

You can also change the host by changing `['ng', 'serve']` to `['ng', 'serve', '--host', 'YourHost']`

If you change the port for the Flask api, make sure that you change the url for the html request in angular:

You can do this in the file `visualization/src/app/service/flask-api.service.ts` in line 20:
private `api_adress = "http://localhost:5000/"`.
Here change :5000 to the port your flask api is hosted on.

> If you changed your host for the flask api also change the url to the flask api by changing this variable.
### OS Error: Adress already in use
```
Traceback (most recent call last):
  File "/home/stud3/jlu-bda-2020/bin/scripts/visualization_app_api_start.py", line 36, in <module>
    app.run(debug=True, port=5000)
  File "/home/stud3/.conda/envs/tf_analyzer/lib/python3.9/site-packages/flask/app.py", line 990, in run
    run_simple(host, port, self, **options)
  File "/home/stud3/.conda/envs/tf_analyzer/lib/python3.9/site-packages/werkzeug/serving.py", line 1030, in run_simple
    s.bind(server_address)
OSError: [Errno 98] Address already in use
```

This usually occurs when the flask api was started already, but the building of the web app failed and you run the visualization again.

First make sure that the visualization web app gets build correctly:
```
$ ng serve
```
If this does not return an error shut down the process and kill the visualization_app_api_start.py process:

If it works just shut down this process and the visualization_app_api_start.py process:
```bash
$ netstat -tulpn | grep LISTEN
```
Here you have to look at the python process listening at the port used by flask (5000 unless it has been changed by the user). Note the Process ID (PID) of the python process. The PID is the number listend before the proces name, looking something like `PID/python`.

Once you have found the PID you can kill the process using:
```bash
$ kill PID
```

After that try running the visualization again:
```bash
$ python bin/tf_analyzer.py --visualize
```
