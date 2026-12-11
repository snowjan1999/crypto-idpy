# ID reader Python example: exchange liveness check

Adds passive liveness to account checks on a trading app. This is the ID reader Python version, written in Python.

Liveness runs on the selfie before the user reaches the document step.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Fixes and questions are welcome. Open an issue if something breaks.
