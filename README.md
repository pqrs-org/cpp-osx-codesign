[![Build Status](https://github.com/pqrs-org/cpp-osx-codesign/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-codesign/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-codesign/blob/main/LICENSE.md)

# cpp-osx-codesign

A utility of `SecStaticCodeRef`.

## Requirements

cpp-osx-codesign depends the following classes.

- [pqrs::cf::array](https://github.com/pqrs-org/cpp-cf-array).
- [pqrs::cf::dictionary](https://github.com/pqrs-org/cpp-cf-dictionary).
- [pqrs::cf::number](https://github.com/pqrs-org/cpp-cf-number).
- [pqrs::cf::string](https://github.com/pqrs-org/cpp-cf-string).
- [pqrs::cf::url](https://github.com/pqrs-org/cpp-cf-url).
- [type_safe](https://github.com/foonathan/type_safe)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
