hi!
this is a simple python script i made because i was frustrated with FDM.
its a very simple and lightweight script that currently only works with F---Fast & Filekeeper links.

### tutorial

### Windows:
1. grab the batch_downloader.py file and the python interpreter for windows
2. run:
```powershell
pip install curl_cffi
```
3. grab a set of links from the filehoster and put them into a links.txt inside the same folder as the python script
4. run the script using:
```powershell
python batch_downloader.py
```
5. wait for the downloads to finish!

### Linux / macOS:
additional macOS step: run "brew install python"

1. grab the batch_downloader.py file and make sure you have python 3.10+ installed
2. run:
```bash
pip3 install curl_cffi
```
*(if your Linux distro blocks global pip installs, run it inside a venv or use 'curl' which is already pre-installed on most systems)*\
3. execute the script using:
```bash
python3 batch_downloader.py
```
4. wait for the downloads to finish!

### accepted params
these are the command-line parameters batch_downloader.py accepts:

| Flag | Default | Description |
| :--- | :--- | :--- |
| `-i`, `--input` | `links.txt` | text file with one URL per line |
| `-o`, `--output` | `downloads` | folder to save downloaded files |
| `-w`, `--workers` | `4` | number of concurrent downloads |
| `-r`, `--retries` | `3` | retry attempts per URL on failure |
| `-t`, `--timeout` | `30` | connection timeout in seconds |
| `--overwrite` | `off` | overwrite files that already exist |
| `--referer` | *(none)* | custom `Referer` header |
| `--cookie` | *(none)* | custom `Cookie` header string |
| `-h`, `--help` | *(none)* | show help message |

### supported filehosters
here are some supported filehosters and commands to run them with:

- F--kingFast.co:\
this hoster is quite good, you can run with 8 workers and you'll get some speed.\
Windows command:
```powershell
python batch_downloader.py -w 8
```
macOS / Linux command:
```bash
python3 batch_downloader.py -w 8
```
if you want to configure other parameters, just launch it with no args\
if it throws up errors, try reducing worker limit to 4

- Filekeeper.net [EXPERIMENTAL]\
this hoster is also okay, but make sure you run with only TWO workers, as
Filekeeper.net enforces sp=5120&cn=2, meaning they enforce a maximum bandwidth
of 5 MB/s and a maximum connection per file of 2\
Windows command:
```powershell
python batch_downloader.py -w 2
```
macOS / Linux command:
```bash
python3 batch_downloader.py -w 2
```
if you want to configure other parameters, just launch it with no args
a common problem is seeing your download slow down to a crawl (50 KB/s).
this means filekeeper.net is actively throttling you, and you must wait
for a while for them to clear your IP.

additional filehoster support coming soon!