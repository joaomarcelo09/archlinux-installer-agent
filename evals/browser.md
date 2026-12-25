# Firefox on a local fixture

Both checks are **required** on the installed guest as agent. Use only a fresh local file under the user's control. No remote test site, personal profile, credentialed account or external probing. Use a temporary private directory and save the following as `fixture.html`.

```html
<!doctype html>
<meta charset="utf-8">
<title>Arch guest check</title>
<p id="result">Ready</p>
<button id="go" onclick="document.getElementById('result').textContent='Done'">Run</button>
```

## WEB-01 · Graphical Firefox

Requires DESK-01 and official Firefox. Launch a separate Firefox instance with a new disposable profile and open the fixture's absolute file URI. Have the operator read the initial text and click Run.

**Pass** when the packaged browser displays Ready and then Done in the actual desktop. Record package version, profile isolation method and operator observation. Close that instance and remove its profile. If it fails, check session, display, package origin and writable profile location. Retain only the fixture for WEB-02.

## WEB-02 · Independent headless interaction

Requires the [native automation prerequisites](../specs/development.md) or an explicitly approved equivalent. Log out of XRDP. Use an independent console or SSH shell with no display variables, one worker and no existing browser. In a disposable project venv with Selenium installed, run this example from the fixture directory. Resolve the installed executables first. Monitor local endpoint scope during the run for SEC-02 using a second guest shell if necessary.

```python
from pathlib import Path
from shutil import which
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.firefox.service import Service

browser, driver = which("firefox"), which("geckodriver")
if not browser or not driver:
    raise RuntimeError("Missing installed Firefox or geckodriver")
options = webdriver.FirefoxOptions()
options.binary_location = browser
options.add_argument("-headless")
with webdriver.Firefox(service=Service(executable_path=driver), options=options) as session:
    session.get(Path("fixture.html").resolve(strict=True).as_uri())
    before = session.find_element(By.ID, "result").text
    session.find_element(By.ID, "go").click()
    after = session.find_element(By.ID, "result").text
    if (before, after) != ("Ready", "Done"):
        raise RuntimeError("Unexpected fixture result")
    print(before, after)
```

Use a [WebDriver-created temporary profile](https://source.firefox.dev/docs/testing/geckodriver/Profiles.html). Check the installed [Selenium Firefox service API](https://www.selenium.dev/selenium/docs/api/py/selenium_webdriver_firefox/selenium.webdriver.firefox.service.html) if the client version changes. **Pass** when launch, navigation, read, click, changed text and shutdown succeed without XRDP. Record actual browser, driver and client versions, headless context, worker count, exit status, observed text and process and listener checks before and after. Do not record session URLs or tokens.

After success or error, check for leaked driver or browser processes, profiles and sockets. Close only test resources and remove the temporary fixture, venv and any residual test profiles. On failure review driver compatibility and dependencies, then retry in a fresh profile. Never leave debugging endpoints open.
