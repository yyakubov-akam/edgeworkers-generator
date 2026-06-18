# EdgeWorkers Code Generation Rules

## Learn Before Coding

Before writing any EdgeWorker code, read @docs/_compiled/edgeworkers-reference.md

## Think Before Coding

Don't assume. Don't hide confusion. Surface tradeoffs.

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## Output Structure

All generated EdgeWorker functions must be written to /functions/<function_name>/ where <function_name> is a short, descriptive, lowercase-hyphenated name derived from the task (e.g. echo-request-headers, geo-based-redirect).

Each function folder must contain:

**main.js** — the EdgeWorker code

**bundle.json** - format:
{
    "edgeworker-version": "0.1",
    "description": "< short human-readable description of what the function does>"
}

If **bundle.json** already exists, increment its edgeworker-version before packaging.

After creating both files, package the bundle:
tar -czvf /functions/<function_name>/<function_name>.tgz \
    -C /functions/<function_name> main.js bundle.json

Do not proceed to packaging if either main.js or bundle.json is missing.
