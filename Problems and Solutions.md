# Problems and Solutions

## Logfiles

Tf Analyzer uses the logging package to save information about errorstates as well as some other miscellaneous information. Logfiles can be found at `/outputpath/logs/timestamp_tfanalyzer.log`. If an error occurs it should contain all the relevant information.

## Webconsole and Browser requirements

Tf Analyzer works on most modern browsers. Any browser that supports WebGL and that is supported by Angular (see [Angular Browser Support](https://angular.io/guide/browser-support)) should work.



If errors occur during the visualisation step it is best to log at the browser console to find out where the issue originates. How to open it depends on the browser that is used:

- On Firefox press `ctrl + shift + j` or go to the menu -> Web Developer -> Browser Console
- On Chrome and other Chromium based browsers (Edge, Vivaldi, Brave, ...) press `F12` or `ctrl + shift + j` or go to the menu -> More Tools -> Developer Tools
- On Safari the Developer Console has to be enabled before it can be used, please refer to the browsers [Documentation](https://support.apple.com/guide/safari/use-the-developer-tools-in-the-develop-menu-sfri20948/mac)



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

In this case, the `--redo_file_validation` argument can be used to validate the files regardless of how many new files were downloaded.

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
The web application currently listens on ports `4200` and `5000`. Ensure that no other program is using them (e.g. with `netstat` on Linux) before running the TF Analyzer.
