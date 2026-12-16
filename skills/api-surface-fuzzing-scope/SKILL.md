# API Surface Fuzzing Scope

Use for hidden API discovery on subdomains, versioned endpoints, child resources, and non UI fields within official scope.

## Method
Map scope first, then known hosts, API versions, route patterns, OpenAPI, JS bundles, mobile config, GraphQL, websocket, export, download, admin, cron, and report paths. Fuzz only in scope hosts and paths, small relevant wordlists, low rate, stop on 429, anti bot, lock, or third party data. Prefer pattern mutations from real routes over blind brute force.
Endpoint found is not a bug. Prove auth bypass, BOLA, mass assignment, SQLi differential, state change, or data leak in own accounts. Include sort, filter, cookie, header, JSON, XML, and second order stored fields in input map. Record request budget, wordlist source, rate, and kill criteria before starting.
