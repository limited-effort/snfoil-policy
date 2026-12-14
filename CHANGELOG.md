# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Require Ruby 3.4 or newer (previously 3.0).
- Require `activesupport` 8.1.4.1 or newer (previously 5.2.6), the first release with no known security advisories.

## [1.1.1] - 2025-04-23

### Changed

- Require Ruby 3.0 or newer (previously 2.6). ([#3](https://github.com/limited-effort/snfoil-policy/pull/3))

## [1.1.0] - 2022-10-05

### Changed

- **Breaking:** `SnFoil::Policy::Scope` is initialized as `Scope.new(entity, scope)` to match Pundit (previously `Scope.new(scope, entity = nil)`). The entity is now required. ([#2](https://github.com/limited-effort/snfoil-policy/pull/2))
- **Breaking:** Policies take options as keyword arguments, `new(entity, record, **options)`, instead of a positional hash. ([#2](https://github.com/limited-effort/snfoil-policy/pull/2))
- Calling `permission` again for the same action and entity class replaces the earlier definition instead of raising `SnFoil::Policy::Error`, so a subclass can override a permission it inherited. ([#2](https://github.com/limited-effort/snfoil-policy/pull/2))

### Fixed

- A subclass that adds a permission for an action its parent already defines no longer adds it to the parent and sibling policies. Each subclass gets its own copy of the inherited permissions. ([#2](https://github.com/limited-effort/snfoil-policy/pull/2))

## [1.0.1] - 2022-08-08

### Changed

- Require Ruby 2.6 or newer (previously 2.7).

### Known issues

- Same as 1.0.0: subclass permissions leak into the parent, and a subclass can't redefine an inherited permission. Fixed in 1.1.0.

## [1.0.0] - 2022-05-11

### Changed

- **Breaking:** The class method that holds the permission definitions is renamed from `i_permissions` to `snfoil_permissions`.
- Require Ruby 2.7 or newer (previously 2.5). ([#1](https://github.com/limited-effort/snfoil-policy/pull/1))

### Fixed

- Subclasses inherit their parent's permissions. Previously, calling an inherited permission method on a subclass raised `NoMethodError`.

### Known issues

- A subclass that adds a permission for an action its parent already defines also adds it to the parent and sibling policies, because the inherited permissions are only copied one level deep.
- Redefining an inherited permission in a subclass, for the same action and entity class, raises `SnFoil::Policy::Error`.

Both are fixed in 1.1.0.

## [0.0.4] - 2021-10-28

### Changed

- License changed from MIT to Apache-2.0.

### Known issues

- Same as 0.0.1: calling an inherited permission method on a subclass raises `NoMethodError`. Fixed in 1.0.0.

## [0.0.1] - 2021-10-12

Initial release.

### Added

- `SnFoil::Policy`, an `ActiveSupport::Concern` for building Pundit-style policies. Policies are initialized with `new(entity, record, options = {})` and expose `entity`, `record` and `options`.
- `permission` class method, which defines a predicate method such as `show?` from a block or a `with:` method name. Pass an entity class to define a different rule per entity type. The method returns `false` when no rule matches the entity.
- `SnFoil::Policy::Error`, raised when the same permission is defined twice for the same entity class.
- `SnFoil::Policy::Scope`, a default scope whose `resolve` returns the scope unchanged.
- Require Ruby 2.5 or newer and `activesupport` 5.2.6 or newer.

### Known issues

- Calling an inherited permission method on a subclass raises `NoMethodError`, because subclasses don't inherit the parent's permission definitions. Fixed in 1.0.0.
