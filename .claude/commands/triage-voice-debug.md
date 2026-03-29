# /triage-voice-debug — Realtime Voice Session Triage

## Purpose
Structured debugging workflow for TriageOS's most complex feature: the **real-time medical voice assistant** (WebSocket bridge between browser and OpenAI Realtime API). Sub-500ms latency requirement — any degradation is P0.

---

## System Map (for context injection)

```
Browser (React)
    │ WebSocket: ws://[server]/realtime-ws
    │ Origin must be in server.js allowedOrigins[]
    ▼
server.js verifyClient()
    │ Session middleware runs BEFORE WebSocket upgrade
    ▼
realtimeVoice.js → handleRealtimeWebSocket(ws, req)
    │ Opens second WebSocket → OpenAI Realtime API
    │ Proxies audio frames bidirectionally
    ▼
OpenAI Realtime API (wss://api.openai.com/v1/realtime)
    │ Server-VAD for voice activity detection
    │ Returns: transcription + GPT-4o response audio
    ▼
clinicalAnalysis.js → analyzeTriageContent(message)
    │ Extracts: referralFlag, emergencyFlag, bodyParts
    ▼
sessionTracker.js → VoiceSession DB write
```

---

## Instructions for Claude

### Step 1: Classify the Error

Ask: "What symptom are you seeing?"

| Symptom | Likely Cause | Jump to |
|---|---|---|
| WebSocket 403 on connect | Origin not in allowedOrigins | → Origin Check |
| WebSocket connects then immediately closes | Session middleware failure | → Session Debug |
| Connection established but no audio | OpenAI API key / quota | → OpenAI Check |
| Audio works but no transcription | Server-VAD config | → VAD Tuning |
| High latency (>500ms) | Network hop or buffer size | → Latency Audit |
| Medical analysis not triggering | Keyword matching failure | → Analysis Debug |
| VoiceSession not updating | sessionTracker DB write failure | → DB Write Debug |

---

## Debugging Scripts

### Origin Check
```javascript
// Add to server.js verifyClient temporarily
verifyClient: (info, done) => {
    console.log('🔍 WS Origin:', info.origin);
    console.log('🔍 WS URL:', info.req.url);
    console.log('🔍 Allowed:', allowedOrigins);
    // rest of logic
}
```
Fix: Add origin to `allowedOrigins` array in BOTH `verifyClient` and `corsOptions`.

### Session Middleware Debug
```javascript
// Check if session is populated on WS connection
wss.on('connection', (ws, req) => {
    console.log('🔗 Session ID:', req.session?.id);
    console.log('🔗 Session User:', req.session?.user);
    // If undefined: session middleware not running before WebSocket
});
```
Fix: Ensure session middleware is registered BEFORE `wss` is created in `server.js`.

### OpenAI Realtime API Check
```javascript
// In realtimeVoice.js, add connection event logging
const openaiWS = new WebSocket('wss://api.openai.com/v1/realtime', {
    headers: { 'Authorization': `Bearer ${process.env.OPENAI_API_KEY}` }
});
openaiWS.on('open', () => console.log('✅ OpenAI Realtime connected'));
openaiWS.on('error', (e) => console.error('❌ OpenAI error:', e.message));
openaiWS.on('close', (code, reason) => console.log('🔌 OpenAI closed:', code, reason));
```
Common codes: `4401` = auth error, `4429` = rate limit, `4500` = server error.

### Latency Audit
```javascript
// Add timing to audio frame proxy
ws.on('message', (data) => {
    const start = Date.now();
    openaiWS.send(data);
    // Log how long it takes to get response
    openaiWS.once('message', (response) => {
        const latency = Date.now() - start;
        if (latency > 200) console.warn(`⚠️ High latency: ${latency}ms`);
        ws.send(response);
    });
});
```
Target: < 200ms server-side, < 500ms end-to-end.

### clinicalAnalysis.js Debug
```javascript
// Test keyword detection directly
const { analyzeTriageContent } = require('./utils/clinicalAnalysis');
const test = analyzeTriageContent("I think you should see a doctor about your knee pain");
console.log(test);
// Expected: { referralFlag: 'YES', bodyParts: ['knee'], emergencyFlag: 'NO' }
```
Common miss: keyword not in array. Check the keyword list — it's extensive but not exhaustive.

### VoiceSession DB Write Debug
```javascript
// In sessionTracker.js, add explicit write confirmation
const [result] = await db.execute(
    'INSERT INTO VoiceSession SET ?', [sessionData]
);
console.log('✅ VoiceSession write:', result.insertId, 'Thread:', threadId);
```
Check: `thread_id` must be UNIQUE — duplicate session = silent failure.

---

## Django Channels Migration Note

When migrating voice to Django Channels:
```python
# apps/voice/consumers.py
# Replaces: realtimeVoice.js handleRealtimeWebSocket

import json
from channels.generic.websocket import AsyncWebsocketConsumer
import websockets


class RealtimeVoiceConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        # Verify JWT from query param or cookie (no headers in WS)
        user = await self.get_user_from_scope()
        if not user:
            await self.close(code=4401)
            return

        # Open connection to OpenAI Realtime API
        self.openai_ws = await websockets.connect(
            'wss://api.openai.com/v1/realtime',
            extra_headers={'Authorization': f'Bearer {settings.OPENAI_API_KEY}'}
        )
        await self.accept()

    async def receive(self, bytes_data=None, text_data=None):
        # Proxy audio frames to OpenAI
        if bytes_data:
            await self.openai_ws.send(bytes_data)

    async def disconnect(self, close_code):
        if hasattr(self, 'openai_ws'):
            await self.openai_ws.close()
        # Write session summary to ChatSession model
        await self.finalize_session()
```

---

## Example Trigger
```
/triage-voice-debug
Symptom: WebSocket connects successfully but audio frames not reaching OpenAI
Environment: Production (TriageOS)
Last working: 2 hours ago
Recent changes: CORS config update
```
