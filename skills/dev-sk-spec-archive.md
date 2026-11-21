> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

This skill belongs to the Specifications shard. Ensure you have [[dev-init-spec]] in context before continuing.

# Skill: Archive Spec

Archive a completed or obsolete specification: set its status to `archived`. The spec folder stays where it is.

# Input

- Spec name to archive

# Actions

1. Read the root spec file to confirm status is `implemented`
   - If not yet implemented, confirm with the user before archiving
2. Set `status: archived` in the frontmatter of the root spec file and of each section file in `Mesh/Specs/(Spec) [Name]/`
3. Do not move, rename, or delete a file or the folder. An archived spec stays in `Mesh/Specs/(Spec) [Name]/`
4. Update session tracking in the root spec

# Output

- The root spec and each section of the spec have the status `archived`, in their folder
