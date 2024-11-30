#### **1. Renaming and Refactoring Processes**
- **Issue**: Simultaneous renaming (e.g., `LogCategory` to `Activity`) and implementing new features (e.g., writing tests) led to conflicts and duplicated work.
- **Challenges**:
  - Test failures due to incomplete renaming.
  - Overlapping work between branches.
- **Potential Solutions**:
  - **Code Freeze**: Avoid introducing new features during large refactors or renames.
  - **Work Isolation**: Focus changes on unrelated code to minimize conflicts.
  - **Smaller PRs**: Divide changes into manageable chunks to simplify merging and reduce undoing work.
  - **Refactor Only When Necessary**: Evaluate whether changes are essential or premature. Refactor when it significantly hinders development.

---

#### **2. Index Handling**
- **Issue**: Changing a column type by removing and re-adding it unintentionally dropped a scoped unique index. This caused issues with operations and tests.
- **Solution**:
  - Always verify indexes after modifying schema elements.
  - When re-adding indexes during schema changes, ensure they are scoped and properly aligned with the new schema.

---

#### **3. Translation Scopes**
- **Issue**: Merge conflicts arose from unscoped translations being added to the same `.po` files across different PRs.
- **Solution**:
  - Use **scoped translation files** based on resources or features (e.g., emails, activities) to reduce conflicts.

---

#### **4. Dividing Big Features into Smaller Tasks and PRs**
- **Issue**: Tasks like invite creation, email sending, and registration were entangled, leading to redundant work during branch merges.
- **Solution**:
  - **Independent Tasks**: Divide features into discrete tasks and handle dependencies via placeholders (e.g., `# TODO` and `# FIXME` comments).
  - **Efficient Merging**: Merge changes into the base branch first and then into dependent branches to avoid repeated work.
  - **Integration Task**: Consolidate individual tasks with a final integration and testing pass.

---

#### **5. General Workflow Improvements**
- **Key Practices**:
  - Document lessons learned and areas of improvement in shared threads for team-wide knowledge sharing.
  - Encourage ongoing discussions about workflow optimizations and create tasks for actionable feedback.
  - Leverage dry runs, placeholder code, and scoped modifications to minimize disruptions.

---

https://github.com/3Stones-io/omedis/discussions/307