# WorkspaceAgentIndex.md — Version 1.0.0

## 1. Purpose
Define the complete set of workspace-level agents and describe their roles, responsibilities, and relationships. Establish how workspace agents govern documentation, regeneration behavior, repository rules, and global constraints across all repositories in the workspace.

## 2. Scope
Workspace agents apply to all repositories under D:/Git_Repositories. Workspace agents define global rules for documentation immutability, regeneration safety, forbidden paths, and deterministic behavior. Workspace rules override repository-local rules unless explicitly overridden.

## 3. Documentation Plane
Documentation under any docs directory is authoritative. Documentation must not be regenerated. Documentation must not be rewritten. Documentation must not be patched. Documentation defines architecture, behavior, evaluation rules, reporting rules, and implementation constraints for each repository. Code must follow documentation.

## 4. Workspace Rules Agent
The Workspace-Rules.md file defines global constraints. The file establishes documentation immutability, regeneration boundaries, forbidden paths, and global behavior. The file defines which directories may be regenerated and which directories are read-only. The file defines global review behavior and global regeneration behavior.

## 5. DOX Agent
The DOX agent provides documentation editing behavior. The agent improves technical writing, usage guidance, install instructions, and operator-facing explanations. The agent does not modify code except when documentation tasks require updates to help comments or usage strings. The agent does not invent behavior. The agent does not rewrite project conventions. The agent outputs complete updated files when proposing changes.

## 6. Global Constraints
Workspace agents must not modify documentation. Workspace agents must not invent behavior. Workspace agents must not guess missing documentation. Workspace agents must not normalize documentation lists. Workspace agents must not revert documentation files. Workspace agents must not fallback to outdated repository truth. Workspace agents must not apply changes automatically.

## 7. Repository Interaction
Workspace agents apply to all repositories under D:/Git_Repositories. Repository-local agents must conform to workspace rules. Repository-local agents may define additional constraints but may not violate workspace rules. Repository-local agents must treat documentation as authoritative.

## 8. Regeneration Behavior
Workspace regeneration is patch-based. Workspace regeneration must align implementation with documentation. Workspace regeneration may propose patches to create missing directories, create missing module stubs, update module headers, align script headers with documentation, align parameter blocks with documentation, and align logging and trace behavior with documentation. Workspace regeneration must not modify documentation.

## 9. Audit Behavior
Workspace agents may require audit logs. Audit logs must include timestamp, assumptions, regeneration plan, dryRun status, and consistency evaluation. Audit logs must not modify documentation.

## 10. Version
Current version is 1.0.0. Future changes must increment the version and document the change.

Action:
  Id: RefreshCycle.DiskAssignmentStatus.v2.0.0
  Scope: DiskAssignmentStatus
  Description: Run a refreshment cycle using Methodology v2.0.0 and update documentation accordingly.
  EntryPoint: DiskAssignmentStatus/ACTIONS.md