This document outlines the design plans of this crate moving forward.

# Prior Art

The [Google Chrome Sandbox][chrome-sandbox] will be used extensively as
a basis for this project.

[chrome-sandbox]: https://chromium.googlesource.com/chromium/src/+/b4730a0c2773d8f6728946013eb812c6d3975bec/docs/design/sandbox.md

# Goals

## Ergonomic API

The API will be restructured to be ergonomic and extensible. It should
allow for ease of adding incremental and future improvements and
capabilities to the library and tools. It should also allow for
extension by users of the library.

## Complete isolation

This library should enable sandboxing code on platforms to the point
where (in so far as software is concerned), isolated processes are
confined to such a degree as they have no indication that any other
processes exist and the only means of interacting with other software on
the system is by explicitly provisioned capabilities.

There are a number of key aspects of isolation that would be desired
across platforms:

* Restrict knowledge and interaction of processes to those within the
	context.
* Restrict or remove access to networking addresses or devices.
* Restrict or remove access to the file system.
* Restrict or remove access to metadata of the system along with its
	users and processes.
* Restrict or remove access to system resources.

## User Mode

This entire library should allow for isolating a process using only
user-level privileges.

## Cross-platform

This API should allow for easy cross-platform use and provide a
framework for users to extend it to platforms not covered by the given
library.

The tools that can be used to achieve sandboxing differ greatly across
platforms:

* Linux has a _namespaces_ API which is sufficiently powerful on its
	own,
* FreeBSD has APIs for *jails* and *capsicum*,
* Darwin (macOS) provides a *sandbox*,
* WinNT has something

### Alternatives

Alternatives to using the system provided sandboxing utilities would be
to build a cross-platform application VM that would essentially act as
an intermediary for all system calls. This would be a much
heavier-weight approach and this is intended to be a lightweight
sandboxing library.

Some systems provide differing levels of granularity in what
capabilities can be offered to a process. A more cross platform
alternative would be to instead always maximally restrict the process in
the context and have instead configure some master process within the
context to act as a configurable proxy to the outside world. This,
however, could not be used to transparently manage control of the system
calls and would only allow for management of communication to external
processes.

# Structure

## Contexts 

This library is intended to provide an _isolation context_ in which
software can be run. These contexts should provide for as much isolation
as possible by default and should be configurable to reduce the amount
of isolation in as granular a manner as possible.

The manner in which contexts can be configured should be as cross
platform as possible, however the way in which certain aspects of
isolation are achieved are heavily platform dependant.
