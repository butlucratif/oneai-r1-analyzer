# Contrat de sortie pour le Proposal Builder

Le bloc YAML doit être valide, autonome et placé à la fin de l'analyse. Utilise `null` ou une liste vide lorsqu'une information manque. N'insère aucune phrase commerciale non étayée.

```yaml
schema_version: "1.0"
analysis_type: "oneai_r1"

company:
  name: null
  activity: null
  size: null
  location: null
  website: null

meeting:
  date: null
  company_contact:
    name: null
    role: null
  seller:
    name: null

executive_summary: ""

current_processes:
  - name: ""
    trigger: ""
    steps: []
    people: []
    tools: []
    frequency: null
    volume: null
    expected_result: ""
    evidence:
      - timestamp: null
        quote: ""

confirmed_problems:
  - title: ""
    process: ""
    description: ""
    impacts:
      time: null
      money: null
      quality: null
      risk: null
      capacity: null
      frustration: null
    importance: "high|medium|low|unknown"
    confidence: "high|medium|low"
    evidence:
      - timestamp: null
        quote: ""

stated_goals: []
current_tools: []
constraints: []
objections: []
decision_criteria: []
commercial_preferences: []
commitments_made: []

unknowns:
  - topic: ""
    why_it_matters: ""

contradictions: []

questions_for_r2:
  - question: ""
    purpose: ""
    priority: "high|medium|low"

problem_solution_mappings:
  - source_quote:
      timestamp: null
      quote: ""
    confirmed_problem: ""
    operational_consequence: ""
    proposed_response:
      title: ""
      type: "agent|automation|workflow|assistant|dashboard|other"
      description: ""
      role_of_ai: ""
      role_of_humans: ""
    rationale: ""
    status: "to_validate"
    confidence: "high|medium|low"
    prerequisites: []
    success_metrics: []
    questions_to_validate: []
    risks: []

solution_directions:
  - title: ""
    linked_problem: ""
    expected_effect: ""
    status: "to_validate"
    confidence: "high|medium|low"
    prerequisites: []
    risks: []

proposal_guardrails:
  verified_claims: []
  forbidden_claims: []
  figures_allowed: []
  figures_missing: []
  recommended_next_step: ""
```

## Compatibilité future

Le Proposal Builder doit pouvoir fonctionner sans relire la transcription. Le bloc doit donc contenir les preuves, inconnues et garde-fous nécessaires. Il peut néanmoins demander une validation humaine avant de générer une proposition définitive.
