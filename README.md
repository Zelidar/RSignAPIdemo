# RSign API Demo

A small Python desktop app that demonstrates how a CRM can initiate an electronic-signature request through the RSign API. It takes recipient details and sample CRM values, inserts them into an existing RSign template, and shows the API response in the desktop app.

## Demo workflow

1. Enter a test recipient’s name and email address, plus a sample customer number, contract number and free-text value.
2. Select **Send me the contract…**. The app validates the form and runs the API call in a background thread so the Tkinter interface remains responsive.
3. Read the send result in the app. The project demonstrates submission, not the subsequent signing process.

## Run locally

You’ll need Python 3 with Tkinter, the `requests` package, and an RSign test account with a compatible template. From the repository folder:

```bash
python -m pip install requests
python main_app.py
```

Before starting, create a **local, untracked** `myTestCompany.py` that defines `ReferenceKey`, `EmailId` and `Password` for your test account. Check the RSign endpoint in `GettingRSignAuthToken.py` and adapt the template code, role mapping and control identifiers in `RSignOperations.py` to your own template. The app sends a real email when configured, so use an address you control and fictitious contract details.

## Code map

| File | Responsibility |
| --- | --- |
| `main_app.py`, `ui_components.py` | Launch the Tkinter app and collect the demo inputs. |
| `event_handling.py` | Validate the form and run the send request in the background. |
| `RSignOperations.py` | Build the request, map CRM fields to template controls and handle the API response. |
| `GettingRSignAuthToken.py` | Authenticate and cache the token locally. |

This is a proof of concept, not a production integration. Keep test credentials, the token cache and logs containing recipient details out of version control.
