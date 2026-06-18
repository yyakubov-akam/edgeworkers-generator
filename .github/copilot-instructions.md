# EdgeWorkers Code Generation Rules

## Hard Constraints (never violate)

- No Node.js built-ins: no fs, http, crypto, path, buffer modules
- No fetch() outside httpRequest() — use the EW-specific httpRequest API
- Event handler must export onClientRequest / onClientResponse / onOriginRequest etc.
  — no custom entry points
- [add from compiled doc after you read it]

## Reference

Before writing any EdgeWorker code, read @docs/_compiled/edgeworkers-reference.md

## Output Structure

All generated EdgeWorker functions must be written to /functions/<function_name>/ where <function_name> is a short, descriptive, lowercase-hyphenated name derived from the task (e.g. echo-request-headers, geo-based-redirect).

Each function folder must contain:

**main.js** — the EdgeWorker code

**bundle.json** — exactly this format:
{
    "edgeworker-version": "0.1",
    "description": "< short human-readable description of what the function does>"
}

After creating both files, package the bundle:
tar -czvf /functions/<function_name>/<function_name>.tgz \
    -C /functions/<function_name> main.js bundle.json

Do not proceed to packaging if either main.js or bundle.json is missing.
