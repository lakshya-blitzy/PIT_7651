# PIT_7651

## Install (Python 3.12)

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

## Run

uvicorn app:app

Serves http://127.0.0.1:8000/; database tables are created on startup.
