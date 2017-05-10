Work in Progress...

---

## Concept
Running the application with `dummy` flag replaces the normal python scripts (from the `scanner/` directory) with heavily modified dummy versions (from the `dummy_scanner/` directory). These dummy scripts simulate the behavior of the scanning hardware. This enables rapid development of the webapp from a normal computer over localhost without requiring any scanner hardware or the installation of [libsweep](https://github.com/scanse/sweep-sdk/tree/master/libsweep) & [sweeppy](https://github.com/scanse/sweep-sdk/tree/master/sweeppy).

## Quickstart
Installing the webapp on your local machine is the same:
```bash
# Clone the repo
git clone https://github.com/scanse/sweep-3d-scanner
# Install app dependencies
npm install
```

Once installed, execute the webapp with the dummy flag:
```bash
# Launch the dummy app
node ./app.js -d
```

Then, use a web-browser on same computer (such as google chrome) to navigate to [`http://127.0.0.1:8080`](http://127.0.0.1:8080) to use the webapp over local host with a simulated scanner.
