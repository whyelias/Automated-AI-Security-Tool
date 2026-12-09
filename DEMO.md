# Demo

SentinelScan is a command-line tool that reads a security log, uses an LLM
(Qwen via an OpenAI-compatible API) to label each entry BENIGN, SUSPICIOUS, or
MALICIOUS with a 1–5 severity and a reason, and can generate a detection rule
from what it finds.

## 1. Command-line options
`python logtriage.py --help`

![help output](screenshots/01-help.png)

## 2. Full run on a log file with a Sigma rule
`python logtriage.py --input windows_security_events.csv --output results.csv --json results.json --rule sigma --rule-out rule.txt`

![end-to-end run](screenshots/02-run.png)

## 3. Generated detection rule
`cat rule.txt`

![generated rule](screenshots/03-rule.png)

## 4. Unit tests passing
`python -m pytest`

![pytest passing](screenshots/04-tests.png)

## 5. Semgrep static analysis
`semgrep scan --config auto logtriage.py`

![semgrep results](screenshots/05-semgrep.png)

## What I would improve next
SentinelScan works end to end, but large logs take several minutes with no feedback, so next I would add a progress indicator and cache repeated lines to cut down on model calls.
