# Improvement plan

        ## Immediate code and product upgrades

        - Address: No container packaging signal detected, which makes demos and deployment less portable.
- Address: Mixed filename conventions detected: PascalCase, kebab-case, snake_case.
- Address: Open maintenance markers detected: FIXME in 3 file(s), HACK in 3 file(s), TODO in 86 file(s), XXX in 1 file(s).
- Address: Large files that may benefit from decomposition: torch_geometric/edge_index.py (2067 lines), test/test_edge_index.py (1447 lines), torch_geometric/data/hetero_data.py (1318 lines).

        ## Productizing the idea

        - Upgrade: Turn upstream graph machine learning capabilities into a production-style application with operations-facing workflows.
- Upgrade: Add deployment packaging, monitoring hooks, and screenshot-ready demos instead of notebook-only output.
- Upgrade: Connect model behavior to concrete business decisions so the project is easier to evaluate and present.

        ## Output standard

        - Independent repo with docs, tests, container packaging, and CI hooks.
        - Distinct UI and interaction model from the rest of the portfolio.
        - Screenshot-ready demo flow for GitHub and LinkedIn.
