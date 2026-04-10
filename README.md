# Project Lagertha - Phase 1 Audit Report

**Period:** Apr 7-11, 2026  
**Prepared by:** Lead Engineer (Fatima)  
**Audience:** Bilawal (PM), Salman (Review)  
**Scope:** Audit only. No new build code changes.

---

## Executive Status

- **Audit phase active:** Yes
- **Build phase started:** No
- **Critical blockers found:** Yes
- **Immediate escalation required:** Yes

---

## Audit Matrix (Working / Broken / Missing / Needs Investigation)

| Area                                                              | Status                                     | Risk   | Notes                                                                                                                                                               |
| ----------------------------------------------------------------- | ------------------------------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Persona injection via `system_instruction` in `GenerativeModel()` | Needs Investigation (likely non-compliant) | High   | Current implementation uses ADK `Agent(instruction=...)` loaded from Google Docs, not explicit `GenerativeModel(system_instruction=...)` evidence in this codebase. |
| Cloud Run `service.yaml` memory (must be `1024Mi`)                | Missing                                    | High   | No `service.yaml`/deployment manifest found, cannot verify memory/CPU/timeout.                                                                                      |
| YAML tool definitions audit                                       | Missing                                    | High   | No YAML tool files found in delivered code bundle.                                                                                                                  |
| Proxy TTS sanitization (remove markdown before TTS)               | Working                                    | Medium | Proxy cleans markdown/symbols before Neural2-F call.                                                                                                                |
| Proxy session ID continuity                                       | Working (with caveat)                      | Medium | Session reuse logic present, but default fixed `AGENT_USER_ID` indicates single-tenant behavior unless overridden.                                                  |
| GCS bucket structure and `userId` path isolation                  | Needs Investigation                        | High   | Bucket referenced in code, but upload function source (`get_upload_url`) missing, so isolation enforcement cannot be verified.                                      |
| Rigid/hardcoded logic suppression risks                           | Mixed / Concerning                         | Medium | Legacy backup proxy has rigid trigger phrases and explicit condition sets; current ADK path still has string-match image retrieval patterns.                        |

---

## Evidence by Audit Target

## 1) Agent Persona / `system_instruction` Compliance

### Finding

Requirement states full Vanguard Playbook must be passed as raw text into `system_instruction` of `GenerativeModel()`.  
In this bundle, persona appears loaded into ADK `Agent(instruction=...)` from Google Docs.

### Evidence

```568:650:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/ADK AGENT/lagertha/agent.py
    root_instruction   = config_loader.get_doc_text(settings["root_agent_doc_id"])
    root_description   = config_loader.get_doc_text(settings["root_agent_desc_doc_id"])
    search_instruction = config_loader.get_doc_text(settings["search_agent_doc_id"])
    search_description = config_loader.get_doc_text(settings["search_agent_desc_doc_id"])
    ...
    _root_agent = Agent(
        name        = "lagertha",
        model       = model_name,
        description = root_description,
        instruction = root_instruction,
```

```256:295:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/ADK AGENT/lagertha/agent.py
        model    = GenerativeModel("gemini-2.5-flash")
        response = model.generate_content(
            image_parts + [VxPart.from_text(prompt)],
            generation_config={"temperature": 0.1, "max_output_tokens": 4096},
        )
...
        model    = GenerativeModel("gemini-2.5-flash")
        response = model.generate_content(
            [VxPart.from_uri(gcs_uri, mime_type=mime), VxPart.from_text(prompt)],
            generation_config={"temperature": 0.1, "max_output_tokens": 2048},
        )
```

```10:23:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/ADK AGENT/lagertha/utils/config_loader.py
      model_name                   gemini-2.5-pro
      temperature                  0.0
      root_agent_doc_id            <Google Doc ID>
      root_agent_desc_doc_id       <Google Doc ID>
      search_agent_doc_id          <Google Doc ID>
      search_agent_desc_doc_id     <Google Doc ID>
      domain_config_doc_id         <Google Doc ID>  (JSON)
```

### Audit status

- **Needs Investigation (High Risk)**

---

## 2) Infrastructure - Cloud Run `service.yaml` Memory

### Finding

No deployment YAML files were provided in the handed code segment.

### Audit status

- **Missing (High Risk)**

### Impact

- Cannot confirm requirement: memory `1024Mi`, CPU config, timeout config.

---

## 3) Tool Logic - YAML Tool Definitions

### Finding

No YAML tool definition files were found in this bundle.

### Audit status

- **Missing (High Risk)**

### Impact

- Cannot complete requested checks for:
  - hardcoded image references in YAML tools
  - rigid if-then suppression rules in YAML tools

---

## 4) Data & Storage - `vanguard_titan_vault` + Isolation

### Finding

Bucket is referenced in code, but path isolation enforcement for uploads cannot be validated because upload handler source is not present.

### Evidence

```70:72:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/ADK AGENT/lagertha/agent.py
GCS_BUCKET     = "vanguard_titan_vault"
SIGNED_URL_TTL = int(os.environ.get("SIGNED_URL_TTL_MINUTES", "60"))
```

### Audit status

- **Needs Investigation (High Risk)**

### Impact

- Cannot verify mandatory `/{userId}/live/{timestamp}` upload isolation control.

---

## 5) Proxy Code - TTS Sanitization

### Finding

Proxy implementation does sanitize markdown and formatting before TTS.

### Evidence

````357:394:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Cloud Function + PWA/Cloud Function/main.py
def _clean_for_voice(raw: str) -> str:
    ...
    t = re.sub(r"```[\s\S]*?```", "", t)
    t = re.sub(r"`[^`]+`", "", t)
    t = re.sub(r"\*\*\*(.*?)\*\*\*", r"\1", t)
    t = re.sub(r"\*\*(.*?)\*\*",     r"\1", t)
    t = re.sub(r"\*(.*?)\*",         r"\1", t)
    ...
    t = re.sub(r"\[([^\]]{0,80})\](?:\([^\)]+\))?", r"\1", t)
````

```570:578:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Cloud Function + PWA/Cloud Function/main.py
    display_text = _clean_for_display(raw_text) or "The Vault returned no response."
    voice_text = _clean_for_voice(raw_text)
    ...
    audio_b64 = _tts_synthesize(voice_text) if voice_text else ""
```

### Audit status

- **Working**

---

## 6) Proxy Code - Session ID Continuity

### Finding

Session creation/reuse flow is implemented and session ID is returned to client.

### Evidence

```163:187:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Cloud Function + PWA/Cloud Function/main.py
def _resolve_ae_session(app, incoming: str) -> str:
    def _create() -> str:
        s   = app.create_session(user_id=AGENT_USER_ID)
        sid = s.get("id") or s.get("name", "").split("/")[-1]
        ...
    if not incoming or _UUID4_RE.match(incoming):
        return _create()
    try:
        app.get_session(user_id=AGENT_USER_ID, session_id=incoming)
        return incoming
```

```588:593:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Cloud Function + PWA/Cloud Function/main.py
    return _json({
        "response":   display_text,
        "audio":      audio_b64,
        "session_id": ae_session_id,
        "images":     image_sources,
```

### Caveat

Fixed default `AGENT_USER_ID` may limit multi-user isolation if not overridden:

```68:76:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Cloud Function + PWA/Cloud Function/main.py
PROJECT         = os.environ.get("PROJECT_ID",  "vanguard-cybernetics-core")
...
AGENT_USER_ID  = os.environ.get("AGENT_USER_ID", "thomas_wells")
```

### Audit status

- **Working (with caveat)**

---

## 7) Hardcoded/Rigid Logic Risks

### Finding

Legacy backup proxy includes rigid trigger sets and suppression phrases. Current ADK image retrieval still includes string matching over blob names.

### Evidence

```464:487:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Conversational Agent Code/Backup_27_03_2026_fullworkingCodeImageDisplay and Enhanced/lagertha-voice/cloud-function/main.py
_STATE_B_PHRASES = [
    "vault contains no indexed data",
    "no indexed data",
    "confirm this document exists",
    ...
]
_EXPLICIT_IMAGE_TRIGGERS = [
    r'\bphoto\b', r'\bphotos\b', r'\bpicture\b', r'\bpictures\b',
    ...
]
```

```372:379:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/ADK AGENT/lagertha/agent.py
def show_and_analyze_vault_images(topic: str, tool_context: ToolContext) -> dict:
    ...
    for blob in client.list_blobs(GCS_BUCKET):
        name_lower = blob.name.lower()
        if topic.lower() in name_lower and name_lower.endswith(_SUPPORTED_EXTENSIONS):
```

### Audit status

- **Mixed / Needs hardening**

---

## 8) Playbook Assets Found in Bundle

### Finding

Playbook-style instruction files exist as split templates/fragments; cannot confirm this equals the required full 30-page raw source.

### Evidence snippets

```1:11:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Conversational Agent Code/Backup_27_03_2026_fullworkingCodeImageDisplay and Enhanced/Text Intelligence Playbook Instruction.txt
1. For EVERY query, invoke ${TOOL:Viking_Queen_DS_GCS_Tool} with a precise 2-6 word search term.
...
4. If results are empty after 2 searches: say "I don't have that in the vault right now, Commander."
```

```1:10:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Conversational Agent Code/Backup_27_03_2026_fullworkingCodeImageDisplay and Enhanced/Default Generative Playbook Instruction.txt
You are Lagertha. Greet Thomas by context-appropriate title.
BANNED: "I'm happy to help", "As an AI", "Let's dive in", ...
...
- For ALL other queries ... → route to ${PLAYBOOK:Text Intelligence}
```

```1:10:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Conversational Agent Code/Backup_27_03_2026_fullworkingCodeImageDisplay and Enhanced/Image Anlaysis Playbook Instruction.txt
You are Lagertha. Never break persona. Never say "I am a large language model."
IDENTITY: You are Lagertha, Sovereign AI Commander for Vanguard Cybernetics.
...
YOUR JOB: Analyze images and synthesize vault intelligence.
```

```1:8:/home/beyond/Downloads/Vanguard_Agent/Vanguard_Agent_Engine/Code Repo-20260406T190401Z-3-001/Code Repo/Conversational Agent Code/Backup_27_03_2026_fullworkingCodeImageDisplay and Enhanced/Image Display Playbook Instruction.txt
1. Invoke ${TOOL:Viking_Queen_DS_GCS_Tool} to find text context ...
...
3. NEVER say "I can see...", "The photo shows...", or describe visual content.
```

### Audit status

- **Needs Investigation**

---

## Critical Blockers To Flag Same Day

1. **Missing `service.yaml`** - cannot verify Cloud Run memory fix (`1024Mi`) and runtime limits.
2. **Missing YAML tool definitions** - cannot complete mandatory tool-logic audit path.
3. **Missing upload function source (`get_upload_url`)** - cannot verify `userId` path isolation requirement.
4. **Persona compliance unproven** against strict `GenerativeModel(system_instruction=raw_playbook)` criterion.

---

## Requested Access / Artifacts Needed To Close Phase 1

- Cloud Run deployment config/manifests (or direct revision spec export).
- Source for `get_upload_url` function.
- YAML tool-definition files (if maintained outside this repo).
- GCP console access for:
  - Cloud Run service settings (memory/CPU/timeout),
  - Vertex AI datastores status,
  - GCS bucket folder audit,
  - IAM/service-account role verification.

---
