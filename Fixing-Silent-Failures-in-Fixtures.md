### **Fixing Silent Failures in Fixtures**

#### **Issue**
- Some test fixtures were **silently failing** due to validation or other errors because they weren't using pattern matching with `{:ok, _}`.
- This led to undetected issues during test runs, compromising test reliability.

---

#### **Proposed Solution**
1. **Update Fixture Usage**:
   - Replace all instances of `create_` calls without the `{:ok, _}` pattern in test files to ensure proper validation and error handling.
   
2. **Regex Command**:
   - Use the following regex to identify and fix occurrences in the test directory:
     ```regex
     (?!\} =)\n\n(\s*)create_ -> \n\n$1{:ok, _} = create_
     ```
   - This ensures that every `create_` call is wrapped in `{:ok, _} =` for consistent pattern matching.

<img width="1274" alt="384625008-4a7553c0-c361-4b2d-b52d-8b22a32bca8e" src="https://github.com/user-attachments/assets/b93259c5-95f1-4fd6-86e9-ea82f8940f32">

---

#### **Why It Matters**
- **Validation Assurance**: Ensures that tests fail explicitly if fixtures are not created successfully, helping to catch errors early.
- **Improved Test Reliability**: Prevents silent failures, providing more trustworthy test results.

---

#### **Next Steps**
- Apply the regex across the test directory to refactor all fixture usages.
- Review and rerun tests to confirm no silent failures remain.
- Adopt this pattern as a standard for all new tests to avoid similar issues in the future.

---
https://github.com/3Stones-io/omedis/discussions/309