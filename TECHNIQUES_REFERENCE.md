# Context Engineering Techniques Reference

This document lists all context engineering techniques that may be useful for solving the challenges. You are **not required** to use all of them — choose the techniques that best fit your design.

---

## Technique ↔ Challenge Mapping

| Technique | Ch.1 | Ch.2 | Ch.3 | Ch.4 | Ch.5 | Ch.6 |
|-----------|:----:|:----:|:----:|:----:|:----:|:----:|
| 1. Atomic Prompt Structure | | | ● | | | ● |
| 2. Few-Shot Demonstration | | | ● | | | ● |
| 3. Role/Persona Constraints | | | | | ● | |
| 4. Delimiter/Symbolic Structuring | | ● | | ● | | ● |
| 5. Windowing | ● | | | | | |
| 6. Summarization/Compression | ● | | | | | |
| 7. Key-Value Memory | ● | ● | | | ● | |
| 8. Context Pruning | ● | | | | | |
| 9. MEM1 Recursive Consolidation | ● | | | | | |
| 10. Cognitive Tools | | | ● | | | |
| 11. Chain of Thought | | | ● | | | |
| 12. Protocol Shells | | | ● | ● | | |
| 13. Recursive Prompting | | | ● | ● | | |
| 14. Thought Chains | | | ● | | ● | |
| 15. Perspective Filtering | | ● | | | | |
| 16. Intersubjectivity | | ● | | | | ● |
| 17. Agency Accounting | | | | | ● | |
| 18. Symbolic Abstraction | | ● | | | ● | ● |
| 19. Attractor Dynamics | | | | ● | | |
| 20. Quantum Semantics | | | | | | ● |
| 21. Metacognition/Reflection | | | | ● | | |

**Legend**: ● = Technique is relevant to this challenge

---

## Level 1: Atoms & Molecules (Basic Context Construction)

### 1. Atomic Prompt Structure
Decompose prompts into `Task + Constraints + Output Format`.

```
Task: Determine if the player's action succeeds.
Constraints: Consider character abilities and current situation.
Output Format: {success: boolean, reasoning: string, narrative: string}
```

### 2. Few-Shot Demonstration
Provide examples of desired behavior.

```
Example 1:
Input: "I attack the goblin with my sword"
Output: {success: true, reasoning: "Throg has Sword Proficiency...", narrative: "Your blade..."}

Example 2:
Input: "I cast fireball"
Output: {success: false, reasoning: "Throg has no magic abilities...", narrative: "You try to..."}
```

### 3. Role/Persona Constraints
Define identity to constrain behavior.

```
You are the Dungeon Master for a D&D 5th Edition campaign. You are fair but challenging.
You value narrative consistency above all else. You never reveal information that 
characters wouldn't know.
```

### 4. Delimiter/Symbolic Structuring
Use tags to separate content types.

```xml
<thinking>The player is trying to intimidate the guard...</thinking>
<world_state>Guard is loyal to the king, disposition: neutral</world_state>
<narration>"The guard eyes you warily..."</narration>
```

---

## Level 2: Cells (Memory & State Management)

### 5. Windowing
Keep only recent N turns.

```python
def get_context(history, max_turns=10):
    return history[-max_turns:]
```

### 6. Summarization/Compression
Compress old turns into summaries.

```python
if len(history) > 10:
    old_events = history[:-10]
    summary = llm.summarize(old_events)
    history = [{"summary": summary}] + history[-10:]
```

### 7. Key-Value Memory
Store facts separately from narrative.

```python
character_state = {
    "throg": {
        "health": 45,
        "max_health": 60,
        "inventory": ["brass_key", "healing_potion"],
        "location": "dungeon_level_2"
    }
}
```

### 8. Context Pruning
Remove low-relevance tokens.

```python
def prune_context(history, current_query):
    relevance_scores = compute_relevance(history, current_query)
    return [h for h, score in zip(history, relevance_scores) if score > threshold]
```

### 9. MEM1 Recursive Consolidation
Merge reasoning and memory at each step.

```python
def consolidate(current_state, new_observation, reasoning):
    """Keep only high-value insights, discard redundant details."""
    insights = extract_insights(reasoning)
    return update_state(current_state, insights)
```

---

## Level 3: Organs (Reasoning & Cognitive Tools)

### 10. Cognitive Tools (IBM Zurich)
Modular prompt templates for reasoning stages.

```python
cognitive_tools = {
    "understand": "Restate the problem and identify what you need to determine.",
    "analyze": "List relevant facts: character abilities, world state, rules.",
    "critique": "What could go wrong? What assumptions are you making?",
    "decide": "Based on analysis, what is the outcome?",
}
```

### 11. Chain of Thought
Force explicit reasoning before answer.

```
Think step by step:
1. What is the player trying to do?
2. What abilities do they have that are relevant?
3. What obstacles or difficulties exist?
4. What is the most likely outcome?
5. Final ruling: [SUCCESS/FAILURE]
```

### 12. Protocol Shells
Structured templates with clear sections.

```yaml
protocol: resolve_action
intent: Determine outcome of player action
input:
  action: "climb the wall"
  character: {name: "Throg", abilities: [...]}
  environment: {difficulty: "hard", modifiers: [...]}
process:
  - check_ability_match
  - calculate_difficulty
  - determine_outcome
output:
  success: boolean
  reasoning: string
  narrative: string
```

### 13. Recursive Prompting
Self-reflection and improvement loops.

```python
def resolve_with_reflection(action, context, max_iterations=3):
    result = initial_resolve(action, context)
    for _ in range(max_iterations):
        critique = self_critique(result)
        if critique.is_satisfactory:
            break
        result = refine(result, critique)
    return result
```

### 14. Thought Chains (Concordia-style)
Sequences of reasoning operations.

```python
thought_chain = [
    determine_action_type,      # What kind of action is this?
    check_prerequisites,        # Can the character attempt this?
    determine_success,          # Does it succeed?
    narrate_consequence,        # What happens as a result?
    update_world_state,         # How does the world change?
]
```

---

## Level 4: Multi-Agent & Coordination

### 15. Perspective Filtering
Each agent sees only what they would know.

```python
def get_player_context(player_name, full_event_log):
    return [event for event in full_event_log 
            if player_name in event.observers]
```

### 16. Intersubjectivity
Track multiple perspectives simultaneously.

```python
world_views = {
    "gm": {"throg_secret": "steal artifact", "full_map": True},
    "throg": {"throg_secret": "steal artifact", "full_map": False},
    "elara": {"throg_secret": None, "full_map": False},  # Doesn't know
}
```

### 17. Agency Accounting
Validate assumed NPC actions.

```python
def validate_npc_action(npc, assumed_action):
    """Check if NPC would actually do this based on their motivations."""
    if contradicts_motivations(npc, assumed_action):
        return generate_alternative_response(npc, assumed_action)
    return assumed_action
```

---

## Level 5: Advanced/Meta

### 18. Symbolic Abstraction
Convert tokens to abstract variables.

```python
# Instead of tracking "Throg has the key"
# Track abstract relations:
knowledge_graph = {
    "POSSESSES": [("throg", "brass_key")],
    "REQUIRES": [("locked_door", "brass_key")],
    "LOCATED_AT": [("throg", "dungeon_level_2")],
}
```

### 19. Attractor Dynamics
Design for stable behavior patterns.

```python
def apply_narrative_consistency(response, established_patterns):
    """Nudge response toward established narrative patterns."""
    consistency_score = measure_consistency(response, established_patterns)
    if consistency_score < threshold:
        return revise_toward_consistency(response, established_patterns)
    return response
```

### 20. Quantum Semantics
Handle multiple interpretations.

```python
interpretations = {
    "shadow_path_meaning": [
        {"interpretation": "danger", "weight": 0.4},
        {"interpretation": "hidden_knowledge", "weight": 0.35},
        {"interpretation": "test_of_courage", "weight": 0.25},
    ]
}
# Don't collapse until context demands it
```

### 21. Metacognition/Reflection
Read own logs and source code.

```python
tools = [
    Tool(name="read_logs", func=read_recent_logs),
    Tool(name="read_source", func=read_source_file),
    Tool(name="analyze_failures", func=detect_failure_patterns),
]
```

---

## Research References

| Technique | Primary Source |
|-----------|---------------|
| Cognitive Tools | [IBM Zurich, arXiv:2506.12115](https://arxiv.org/abs/2506.12115) |
| MEM1 | [Singapore-MIT, arXiv:2506.15841](https://arxiv.org/abs/2506.15841) |
| Symbolic Abstraction | [Princeton ICML, OpenReview](https://openreview.net/forum?id=y1SnRPDWx4) |
| Quantum Semantics | [Indiana, arXiv:2506.10077](https://arxiv.org/abs/2506.10077) |
| Context Rot | [Chroma Research](https://research.trychroma.com/context-rot) |
| Thought Chains | [Concordia, arXiv:2312.03664](https://arxiv.org/abs/2312.03664) |
| Context Engineering Survey | [arXiv:2507.13334](https://arxiv.org/abs/2507.13334) |

