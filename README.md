# CogmemAi Python SDK

The smart memory layer for everything Ai. Persistent, encrypted recall for any Ai system: agents, assistants, robots, and the tools you already use. Holds the top published score on LongMemEval ([the result](https://hifriendbot.com/tech/)).

## Install

```bash
pip install cogmemai
```

## Quick Start

```python
from cogmemai import CogmemAi

client = CogmemAi("cm_your_api_key_here")

# Save a memory
client.save_memory(
    content="This project uses React with TypeScript",
    memory_type="architecture",
    category="frontend",
    importance=8,
)

# Search memories
results = client.recall_memories("what framework does this project use?")
for memory in results["memories"]:
    print(f"[{memory['importance']}] {memory['content']}")

# Load project context
context = client.get_project_context(project_id="my-project")

# Extract memories from conversation
client.extract_memories(
    user_message="Let's use PostgreSQL for the database",
    assistant_response="Good choice. I'll set up the schema with...",
)
```

## All Methods

### Core Memory
- `save_memory(content, memory_type, category, subject, importance, scope, project_id)`, Save a memory
- `recall_memories(query, limit, memory_type, scope)`, Semantic search
- `extract_memories(user_message, assistant_response, previous_context)`, Ai extracts facts from conversation
- `get_project_context(project_id, include_global, context)`, Load top memories with smart ranking
- `list_memories(memory_type, category, scope, limit, offset)`, Browse with filters
- `update_memory(memory_id, content, importance, scope)`, Edit a memory
- `delete_memory(memory_id)`, Delete permanently
- `get_usage()`, Check usage stats and tier

### Documents & Sessions
- `ingest_document(text, document_type, project_id)`, Extract memories from docs
- `save_session_summary(summary, project_id)`, Capture session accomplishments

### Import / Export
- `export_memories()`, Back up memories as JSON
- `import_memories(memories)`, Bulk import from JSON
- `get_memory_versions(memory_id)`, Version history

### Team & Collaboration
- `get_team_members(project_id)`, List team members
- `invite_team_member(email, project_id, role)`, Invite a member
- `remove_team_member(member_id)`, Remove a member

### Memory Relationships & Promotion
- `link_memories(memory_id, related_memory_id, relationship_type)`, Link related memories
- `get_memory_links(memory_id)`, Get linked memories
- `get_promotion_candidates()`, Find cross-project patterns
- `promote_to_global(memory_id)`, Promote to global scope

### Guard & Review (the memory that says no, and checks the work)
- `guard_check(action, kind=, context=, project_id=)`, Ask before acting: allow, ask or deny against remembered rules and the intent
- `review_work(work, intent=, project_id=)`, Review finished work (a description, output, message or transcript) against the intent
- `get_intent(project_id)`, Read the project intent document
- `set_intent(project_id, content, changed_by=)`, Write the project intent document

## Ai Wearables

Building glasses, a pin, a pendant or a watch? CogmemAi gives it a memory, free to start. Your device or its companion app sends what it hears as text. CogmemAi keeps the commitments, appointments, people and preferences, drops the small talk, and answers when the wearer asks.

The wearable endpoint is called over REST; this SDK does not wrap it yet.

```python
import requests

API = "https://hifriendbot.com/wp-json/hifriendbot/v1/cogmemai"
HEADERS = {"Authorization": "Bearer cm_your_api_key_here"}


def call(path, body):
    res = requests.post(f"{API}/{path}", json=body, headers=HEADERS, timeout=30)
    res.raise_for_status()
    return res.json()


# 1. Send what the device heard
saved = call("wearable/ingest", {
    "device_id": "glasses-0042",
    "wearer_only": True,
    "segments": [{"speaker": "wearer", "text": "Dentist with Dr. Okafor is Thursday at 2:30."}],
})

# 2. When the wearer asks, recall the answer
answer = call("recall", {
    "query": "when is my dentist appointment",
    "project_id": saved["project_id"],
    "scope": "project",
    "limit": 3,
})
```

- **Free plan:** 500 memories, 500 extractions a month and 5 projects, no card required. Each device uses one project, and each request uses 1 to 3 extractions depending on its length.
- **Where it runs:** in the cloud. The device or its app needs an internet connection; nothing is installed on the wearable.
- **Bystanders:** set `wearer_only` to `true` and speech from other people is dropped before processing.

Full guide: [Memory for Ai Wearables](https://hifriendbot.com/memory-for-wearables/) · [API reference](https://hifriendbot.com/developer/api/)

## Error Handling

```python
from cogmemai.client import CogmemAiError

try:
    client.save_memory(content="test")
except CogmemAiError as e:
    print(f"Error {e.status_code}: {e}")
```

## Get an API Key

1. Sign up at [hifriendbot.com/developer/](https://hifriendbot.com/developer/)
2. Generate an API key
3. Start saving memories

## Links

- [Developer Dashboard](https://hifriendbot.com/developer/)
- [JavaScript SDK (npm)](https://www.npmjs.com/package/cogmemai-sdk)
- [MCP Server (npm)](https://www.npmjs.com/package/cogmemai-mcp)
- [GitHub](https://github.com/hifriendbot/cogmemai-python)
