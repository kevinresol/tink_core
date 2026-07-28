# AGENTS.md

## Code comments

Prefer short comments that state non-obvious **why** or an invariant the next reader must preserve for correctness. Do not narrate what the next few lines of code obviously do.

Keep comments brief. If the design needs a long explanation, put a one-line pointer in code (issue/PR link) and leave the discussion on the issue or PR.

Do **not** leave comments whose only content is alternatives not taken or work deferred (“we’re not doing X”, “could have used Y”). That belongs on the PR or issue, not in source. Accumulating “what we are not doing” notes hurts readability for humans and agents alike.
