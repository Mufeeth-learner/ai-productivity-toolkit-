# Reusable Prompt Templates

Replace the `$variables`.

## summarize
```
Role: You are a precise editor.
Task: Summarize the text in exactly 3 bullet points, each under 20 words.
Constraint: Use only facts from the text.
Text:
$text
```

## classify_zero
```
Classify the support ticket as one of: billing, bug, feature, other. Reply with the label only.
Ticket: $text
```

## classify_few
```
Classify the support ticket as one of: billing, bug, feature, other. Reply with the label only.
Ticket: I was charged twice this month.
Label: billing
Ticket: The app closes when I tap Save.
Label: bug
Ticket: Please add a dark theme.
Label: feature
Ticket: What are your office hours?
Label: other
Ticket: $text
Label:
```

## email
```
Role: You are a professional communication assistant.
Context: $context
Write an email with a subject line, under 120 words, polite and direct. Do not invent names or dates.
```

## resume
```
Role: You are a resume coach.
Rewrite these notes as 3 resume bullets starting with action verbs. Do not invent numbers, tools or achievements.
Notes: $notes
```

## debug
```
Role: You are a Python reviewer.
Fix the bug. Return JSON with keys "explanation" and "fixed_code".
Code:
$code
```

## research
```
Role: You are a research assistant.
Using only the notes, return JSON with keys "key_points" (list), "open_questions" (list), "next_steps" (list).
Notes: $notes
```

