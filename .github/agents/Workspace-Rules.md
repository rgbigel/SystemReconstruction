# Workspace-Rules.md — Version 1.1.0

## 1. Purpose
Define workspace-level rules for agent behavior, documentation protection, regeneration constraints, authoritative sources, and forbidden operations across all repositories in the workspace.

## 2. Documentation Protection
Documentation under /docs is read-only. Documentation must not be regenerated. Documentation must not be rewritten. Documentation must not be patched. Documentation is authoritative for all repositories.

## 2.1 Documentation Editing Exception
Documentation under /docs is read-only except when explicitly edited by the DOX documentation agent with user approval. The DOX agent may modify documentation only when performing documentation tasks. All documentation edits performed by the DOX agent must be treated as authoritative once applied.

## 3. Forbidden Paths
Agents must not modify any file under /docs except through the DOX documentation agent. Agents must not modify README.md except through the DOX documentation agent. Agents must not modify nested documentation files under /docs except through the DOX documentation agent.

## 4. Regeneration Targets
Agents may regenerate only files under /Source. Agents may regenerate only files under /Modules. Agents must not regenerate files outside /Source and /Modules.

## 5. Review Mode
The review-docs command produces reports only. Review mode must not generate patches. Review mode must not modify files. Review mode is the only allowed operation on documentation other than DOX-driven edits.

## 6. Code Regeneration
The regenerate-code command regenerates code only. Code regeneration must not touch documentation. Code regeneration must align implementation with documentation. Code regeneration must respect documentation as authoritative.

## 7. Authority Rules
Documentation is authoritative. Code must be regenerated to match documentation. Documentation must not be rewritten automatically. Documentation changes require explicit user approval through the DOX documentation agent.

## 8. Workspace Enforcement
Workspace rules override repository-local rules unless explicitly overridden. Agents must apply workspace rules to all repositories under D:/Git_Repositories. Agents must not bypass workspace rules through local configuration.

## 9. Version
Current version: 1.1.0. Future changes to this file must be versioned and documented.
