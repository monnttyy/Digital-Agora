# Digital Agora — Digital Learning Helper
CSCI250 | Monty Tostado

## Run locally (macOS/Linux)
Use Python 3.12 (recommended). Open Terminal in the repository folder.
```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --only-binary=:all: -r requirements.txt
export GOOGLE_API_KEY='YOUR_KEY_HERE'
python app.py
```
Open http://127.0.0.1:5000. On Windows PowerShell use `py -3.12 -m venv .venv`, `.\.venv\Scripts\Activate.ps1`, and `$env:GOOGLE_API_KEY='YOUR_KEY_HERE'` instead of the corresponding commands above.

Default model: gemini-3.5-flash-lite. If unavailable for your account, set GEMINI_MODEL to an available text-generation Gemini model before starting the server. Check actual versions with `python --version` and `python -m pip show Flask google-genai pypdf`.

Upload a PDF, read the summary, ask a question, and click Quiz Me. For the test use Adrian Cho's Science article (Dec. 9, 2024), https://doi.org/10.1126/science.zu1s9zr, saved as a PDF. The PDF is not redistributed in this repository. Ask how many qubits the chip contains (107 according to the article), then ask who the first US president was (expected refusal). Verify all generated results against the document.

The server extracts text from the uploaded PDF using pypdf, labels each page, and sends the extracted text along with the appropriate prompt to Gemini for each request. Local temporary files are removed when the server exits normally. This is a local classroom demo, not a production deployment. Never commit your API key. Stop with Ctrl+C.
