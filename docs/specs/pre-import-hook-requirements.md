# Pre-Import Hook System Requirements

## Overview

This document specifies the functional requirements for the pre-import hook system. The system allows users to define custom Python modules that can arbitrarily transform transactions before they enter the import pipeline, enabling complex classification and manipulation logic that exceeds the capabilities of the YAML-based rules engine.

**System Name:** Pre-Import Hook System
**Version:** 1.0
**Related Issue:** https://github.com/LaunchPlatform/beanhub-extract/issues/2

## Requirements

### Hook Definition

**REQ-001:** Ubiquitous

**Requirement:**
The system shall support a `hooks` field in the input configuration containing a `pre_import` field that accepts either `null` or a string value.

**Rationale:**
Users must be able to optionally enable a hook per input source. Null disables the hook.

**Verification:**
Validate pydantic model accepts null/string and rejects other types.

---

**REQ-002:** Ubiquitous

**Requirement:**
The `pre_import` field shall accept module URIs in the format `module://package.module.ClassName`.

**Rationale:**
The `module://` prefix provides a clear, unambiguous scheme for identifying custom hooks separate from built-in extractors and other identifiers.

**Verification:**
Test that `module://my_pkg.HookClass` is parsed correctly, while `mercury` (without prefix) is rejected for hooks.

---

### Hook Loading

**REQ-003:** Ubiquitous

**Requirement:**
The system shall provide a function `load_pre_import_hook(module_path: str) -> type` that dynamically loads a hook class from a fully qualified module path.

**Rationale:**
Dynamic loading allows users to define hooks in their own Python packages without modifying beanhub-import.

**Verification:**
Test that a hook class can be loaded from a valid module path and returned.

---

**REQ-004:** Event Driven

**Requirement:**
When the module path format is invalid (missing class name), the system shall raise a `ValueError` with a descriptive message.

**Rationale:**
Clear error messages help users debug configuration mistakes.

**Verification:**
Test that `module://NoClassName` raises ValueError with "Invalid module path".

---

**REQ-005:** Unwanted Behaviour

**Requirement:**
If the module cannot be imported, the system shall raise an `ImportError` with context about which module failed.

**Rationale:**
Users need to know if their package is not installed or not in PYTHONPATH.

**Verification:**
Test that `module://nonexistent_pkg.Hook` raises ImportError with "Failed to import module".

---

**REQ-006:** Unwanted Behaviour

**Requirement:**
If the class does not exist in the module, the system shall raise an `AttributeError` with the class name.

**Rationale:**
Typo in class name is a common mistake; errors should identify the missing attribute.

**Verification:**
Test that `module://pkg.NonexistentClass` raises AttributeError with class name.

---

### Hook Interface Validation

**REQ-007:** Ubiquitous

**Requirement:**
The system shall provide a function `validate_hook_interface(hook_cls: type, module_path: str) -> None` that validates the hook implements the required interface.

**Rationale:**
Interface validation ensures hooks receive and return the expected type, preventing runtime errors.

**Verification:**
Test that valid hooks pass and invalid hooks raise ValueError.

---

**REQ-008:** Unwanted Behaviour

**Requirement:**
If the hook is not a class, the system shall raise a `ValueError` indicating it is not a class.

**Rationale:**
Users might accidentally pass a function instead of a callable class; errors should clarify the expectation.

**Verification:**
Test that passing a lambda raises ValueError with "is not a class".

---

**REQ-009:** Unwanted Behaviour

**Requirement:**
If the hook class is not callable (does not implement `__call__`), the system shall raise a `ValueError` indicating the hook must be callable.

**Rationale:**
The hook must be invokable to transform transactions; non-callable objects cannot serve this purpose.

**Verification:**
Test that a class without `__call__` raises ValueError with "must be callable".

---

**REQ-010:** Ubiquitous

**Requirement:**
The hook interface validation shall accept any class with a `__call__` method that accepts a single `Transaction` parameter and returns a single `Transaction`.

**Rationale:**
The duck-typed interface allows maximum flexibility while ensuring type safety at runtime.

**Verification:**
Test that a class with proper `__call__` signature passes validation.

---

### Hook Execution

**REQ-011:** Ubiquitous

**Requirement:**
The system shall provide a function `apply_pre_import_hook(txn: Transaction, hook: type) -> Transaction` that applies the hook to a transaction.

**Rationale:**
Separating hook application into its own function enables testing and reuse.

**Verification:**
Test that a hook transforming a transaction returns the transformed transaction.

---

**REQ-012:** Event Driven

**Requirement:**
When a pre-import hook is configured, the system shall apply the hook to each transaction after extraction and before filtering.

**Rationale:**
The hook operates on raw transactions before any import rules are applied, giving maximum transformation power.

**Verification:**
Integration test verifying hook transforms transactions in the process_imports pipeline.

---

**REQ-013:** Unwanted Behaviour

**Requirement:**
If the hook raises an exception during execution, the system shall propagate the exception with context about which hook failed.

**Rationale:**
Hook errors should not be silently ignored; users need to know their code is broken.

**Verification:**
Test that a hook raising an exception causes process_imports to raise with hook context.

---

**REQ-014:** Ubiquitous

**Requirement:**
The system shall pass the same `Transaction` object to the hook that was returned by the extractor.

**Rationale:**
Preserving the original transaction ensures hooks have access to all metadata and fields.

**Verification:**
Test that hook receives a Transaction with all expected fields populated.

---

**REQ-015:** Ubiquitous

**Requirement:**
The system shall use the transaction returned by the hook for subsequent processing (filtering, rules matching).

**Rationale:**
The hook's output becomes the input to the rest of the pipeline, enabling arbitrary transformation.

**Verification:**
Test that transformations in the hook affect subsequent rule matching.

---

### Error Handling

**REQ-016:** Unwanted Behaviour

**Requirement:**
If the hook returns `None`, the system shall raise a `ValueError` indicating hooks must return a Transaction.

**Rationale:**
A None return is likely a bug in the hook; the pipeline cannot proceed with no transaction.

**Verification:**
Test that a hook returning None raises ValueError.

---

**REQ-017:** Unwanted Behaviour

**Requirement:**
If the hook returns a non-Transaction value, the system shall raise a `TypeError` indicating the hook must return a Transaction.

**Rationale:**
Type safety ensures the pipeline receives the expected type.

**Verification:**
Test that a hook returning a string raises TypeError.

---

### Configuration Schema

**REQ-018:** Ubiquitous

**Requirement:**
The `InputConfigDetails` model shall include an optional `hooks` field which contains an optional `pre_import` field of type `str | None`.

**Rationale:**
The configuration model must support the hook field for YAML parsing.

**Verification:**
Test that YAML with `hooks: { pre_import: module://pkg.Hook }` parses correctly.

---

**REQ-019:** Ubiquitous

**Requirement:**
The `InputConfig` model shall inherit the `hooks` field from `InputConfigDetails`.

**Rationale:**
The hook configuration flows from input config details to the rendered input config.

**Verification:**
Test that `RenderedInputConfig.input_config.config.hooks.pre_import` is accessible.

---

### Use Cases

**REQ-020:** Event Driven

**Requirement:**
When a user configures `hooks: { pre_import: module://my_rules.BankClassifier }`, the system shall load the `BankClassifier` class and use it to transform all transactions from matching files.

**Rationale:**
This is the primary use case: custom classification beyond YAML rules.

**Verification:**
Integration test with a mock classifier hook.

---

**REQ-021:** State Driven

**Requirement:**
While a file is being processed, when transactions are extracted, each transaction shall be passed through the hook before being filtered.

**Rationale:**
The hook operates in the extraction-to-filtering window of the pipeline.

**Verification:**
Verify hook execution order in integration test.

---

**REQ-022:** Ubiquitous

**Requirement:**
The system shall allow multiple different hooks to be configured for different input sources.

**Rationale:**
Different file formats may require different transformation logic.

**Verification:**
Test that two different input configs can have different `hooks.pre_import` values.

---

## Interface Specification

### Hook Class Signature

```python
from beanhub_extract.data_types import Transaction

class MyPreImportHook:
    def __init__(self, transaction: Transaction):
        self.transaction = transaction

    def __call__(self) -> Transaction:
        # Transform and return the transaction
        return transformed_txn
```

### Configuration Example

```yaml
inputs:
  - match: "bank/*.csv"
    config:
      extractor: "module://my_extractors.BankExtractor"
      hooks:
        pre_import: "module://my_rules.BankClassifier"
      default_file: "bank.bean"
```

## Tradeoffs and Design Decisions

### Runtime vs Compile-time Validation
- **Decision:** Runtime validation using duck typing
- **Rationale:** Allows flexible interfaces; implementing a formal protocol would require changes to both this repo and beanhub-extract
- **Trade-off:** Errors are discovered at runtime rather than configuration load time

### Module Path vs Entry Points
- **Decision:** Module path approach (e.g., `module://pkg.Class`)
- **Rationale:** Simpler implementation; no package installation or registration required
- **Trade-off:** Users must manage PYTHONPATH; no discoverability

### Fail-fast vs Silent Continuation
- **Decision:** Fail-fast on hook errors
- **Rationale:** Custom hooks represent explicit user intent; silent failures could corrupt import data
- **Trade-off:** A broken hook blocks the entire import

### Single Hook vs Multiple Hooks
- **Decision:** Single hook per input source
- **Rationale:** Simpler configuration; users can compose multiple transformations in one hook class
- **Trade-off:** Less modular; users must manage composition themselves
