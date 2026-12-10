# Feature Specification: Add Module Changelog

**Feature Branch**: `002-add-module-changelog`  
**Created**: 2026-12-09  
**Status**: Draft  
**Input**: User description: "Add a changelog for the module that can have Added, Removed and Modified as sections inside."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See what changed in each version (Priority: P1)

A module consumer or maintainer opens a single changelog file at the root of the repository and sees, for each released version (and for work not yet released), what was Added, Removed and Modified.

**Why this priority**: This is the core value of the request: a single, predictable place that records change history.

**Independent Test**: Open the changelog and confirm it has an Unreleased section and a section for the current module version, and that each of these contains exactly the three subsections Added, Removed and Modified.

**Acceptance Scenarios**:

1. **Given** the repository, **When** a reader opens the changelog, **Then** it contains an Unreleased section followed by one section per released version, newest first.
2. **Given** any version or Unreleased section, **When** the reader looks inside it, **Then** it contains the subsections Added, Removed and Modified, each using exactly those names.
3. **Given** the current module version, **When** the reader opens the changelog, **Then** a section for that version exists and lists the functionality the module currently provides, without invented history.

---

### User Story 2 - Contributors keep the changelog current (Priority: P2)

A contributor making a change reads the contribution guidelines, learns that the changelog must be updated for every change, and knows where and how to record it.

**Why this priority**: A changelog that is not maintained loses its value; the guidance keeps it accurate.

**Independent Test**: Read the contribution guidelines and confirm they contain a rule to record each change under Unreleased in the correct section.

**Acceptance Scenarios**:

1. **Given** the contribution guidelines, **When** a contributor prepares a change, **Then** they find an explicit rule to add an entry under Unreleased in Added, Removed or Modified.
2. **Given** a release is cut, **When** the maintainer follows the guidance, **Then** they know to move Unreleased entries into a new version section.

---

### User Story 3 - Discover the changelog from the docs and package (Priority: P3)

A reader of the project README can find and follow a link to the changelog, and the packaged module distribution includes the changelog so consumers of the package can read it.

**Why this priority**: Discoverability and distribution add value on top of the file itself.

**Independent Test**: Confirm the README links to the changelog and, if the packaging process copies documentation files, that the built package contains the changelog.

**Acceptance Scenarios**:

1. **Given** the README, **When** a reader looks for change history, **Then** they find a reference to the changelog.
2. **Given** the packaging process bundles module files, **When** a package is built, **Then** the changelog is included, provided this fits the existing packaging conventions.

---

### Edge Cases

- A version with nothing to report in a subsection: the subsection is still present and states that there are no changes, so the structure stays uniform.
- A change that fits more than one section (for example, a function replaced by another): it is recorded as Removed for the old behaviour and Added for the new, or as Modified when behaviour is changed in place.
- The module version is bumped without a changelog entry: the contribution guidance makes this a visible omission during review.
- Folder README files that list repository files would otherwise omit the new file: they are updated if they list root-level files.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The repository MUST contain a changelog file at its root.
- **FR-002**: The changelog MUST contain an Unreleased section and one section per released version, newest first, each labelled with its version (and release date where known from history).
- **FR-003**: Every Unreleased and version section MUST contain exactly the subsections Added, Removed and Modified, using exactly those names.
- **FR-004**: The changelog MUST be seeded from the current module version and the module's existing functionality, verified against the repository contents and history; it MUST NOT contain invented history.
- **FR-005**: The README MUST reference the changelog.
- **FR-006**: The contribution guidelines MUST require that each change is recorded in the changelog under Unreleased in the appropriate section, and describe how Unreleased entries move into a version section at release.
- **FR-007**: If the packaging process bundles module documentation or support files, the changelog MUST be included in the package, following existing packaging conventions.
- **FR-008**: Any folder README that lists repository files MUST be updated to list the changelog.
- **FR-009**: Changes MUST be minimal: no unrelated files or behaviour are altered, and existing tests and validation still pass.

### Key Entities

- **Changelog**: The single document recording change history for the module.
- **Version section**: A heading for one released module version, containing Added, Removed and Modified subsections.
- **Unreleased section**: A heading collecting changes not yet released, with the same three subsections.
- **Change entry**: A short description of one change placed in exactly one subsection.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A reader can find the changelog from the README in one step.
- **SC-002**: 100% of sections in the changelog (Unreleased and every version) contain exactly the three subsections Added, Removed and Modified.
- **SC-003**: The changelog has a section for the current module version, and every statement in it can be traced to the repository contents or history.
- **SC-004**: A contributor can determine where and how to record a change by reading the contribution guidelines alone.
- **SC-005**: All pre-existing tests and validation continue to pass after the change.

## Assumptions

- The changelog format follows the widely used "Keep a Changelog" layout, but limited to the three section names requested (Added, Removed, Modified) rather than its default set.
- The changelog file is named `CHANGELOG.md` and lives at the repository root, alongside the README and contribution guidelines.
- The current module version recorded in the module manifest is the latest released version; earlier history is only included where the repository history clearly supports it.
- Including the changelog in release notes metadata of the module manifest is done only if it fits existing conventions; otherwise it is out of scope.
- Automated enforcement of changelog updates (for example in a CI check) is out of scope; the rule is a documented contribution guideline.
