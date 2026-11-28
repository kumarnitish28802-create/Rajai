# RAJ AI Frontend — Vercel + Google Colab

## A. Frontend deploy
1. ZIP extract करें और files GitHub repository में upload करें।
2. Vercel → Add New → Project → GitHub repository import करें।
3. Build command: `npm run build`; Output directory: `dist`.
4. Deploy करें। Framework Vite चुनें।

## B. Colab backend connect
पहले सुनिश्चित करें कि आपकी Colab notebook में Ollama चल रहा है और `raj_chat` function मौजूद है। फिर Colab में यह पहला cell चलाएँ:

```python
!pip -q install fastapi uvicorn nest-asyncio
!apt-get update -qq && apt-get install -y -qq cloudflared
```

फिर यह दूसरा cell चलाएँ:

```python
import secrets, threading, time, subprocess, re
import nest_asyncio
from fastapi import FastAPI, Header, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from contextlib import redirect_stdout
from io import StringIO
import uvicorn

nest_asyncio.apply()
RAJ_TOKEN = secrets.token_urlsafe(24)
app = FastAPI(title="RAJ AI API")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=False,
                   allow_methods=["*"], allow_headers=["*"])

class ChatRequest(BaseModel):
    message: str

@app.get("/health")
def health():
    return {"ok": True, "name": "RAJ"}

@app.post("/chat")
def chat_api(body: ChatRequest, x_raj_token: str = Header(default="")):
    if not secrets.compare_digest(x_raj_token, RAJ_TOKEN):
        raise HTTPException(status_code=401, detail="Invalid session token")
    try:
        output = StringIO()
        with redirect_stdout(output):
            result = raj_chat(body.message)  # आपकी notebook का chat function
        reply = result if isinstance(result, str) else output.getvalue()
        if not reply and result is not None:
            reply = str(result)
        if not reply:
            raise RuntimeError("raj_chat ने कोई text return/print नहीं किया")
        return {"reply": str(reply)}
    except Exception as exc:
        raise HTTPException(status_code=500, detail=f"RAJ error: {type(exc).__name__}: {exc}")

def serve():
    uvicorn.run(app, host="0.0.0.0", port=8000, log_level="warning")

threading.Thread(target=serve, daemon=True).start()
time.sleep(2)
logfile = open("/tmp/raj_tunnel.log", "w")
tunnel = subprocess.Popen(["cloudflared","tunnel","--url","http://127.0.0.1:8000"],
                          stdout=logfile, stderr=subprocess.STDOUT)
public_url = None
for _ in range(45):
    time.sleep(2)
    logfile.flush()
    text = open("/tmp/raj_tunnel.log").read()
    match = re.search(r"https://[a-zA-Z0-9-]+\.trycloudflare\.com", text)
    if match:
        public_url = match.group(0)
        break
print("RAJ API URL:", public_url or "Tunnel URL नहीं मिला; /tmp/raj_tunnel.log जाँचें")
print("RAJ SESSION TOKEN:", RAJ_TOKEN)
print("Colab runtime चालू रखें।")
```

अगर आपकी notebook में function का नाम `raj_chat` नहीं है, तो code में `raj_chat(body.message)` को सही function नाम से बदलें। अगर function text print नहीं करता बल्कि return करता है, यह cell return value भी पढ़ने की कोशिश करता है।

## C. Vercel frontend में connect
1. Deployed website खोलें।
2. Connect → Colab tunnel URL और RAJ SESSION TOKEN paste करें।
3. Save & test connection दबाएँ।
4. Backend connected दिखे तो chat भेजें।

## सुरक्षा और सीमाएँ
- यह temporary personal testing setup है। Quick tunnel URL और token किसी के साथ साझा न करें।
- Token केवल browser tab के sessionStorage में रहता है; Vite environment variable में न रखें।
- Colab runtime बंद/idle होने पर API बंद हो जाएगी। Runtime दोबारा शुरू करने पर नया URL और token मिल सकता है।
- CORS इस demo में खुला है; token फिर भी `/chat` endpoint पर आवश्यक है। Production के लिए allowed origin को अपने Vercel domain तक सीमित करें और backend को Cloud Run जैसे स्थायी host पर deploy करें।
- यह frontend `/chat` endpoint को एक message भेजता है। Chat history UI में दिखती है, पर backend को context के रूप में अभी pass नहीं होती।
