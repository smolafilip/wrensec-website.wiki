# High-Level Roadmap

This roadmap pertains to the whole of Wren Secuity and all projects under it.

## Get the Projects to Buildable State

All the projects need to be brought to a buildable state, at first just using the [wrensec-deps](https://github.com/WrenSecurity/wrensec-deps) repository and installing the dependencies straight into the local Maven repository. Later, the dependencies should be deployed on a public repository and the [wrensec-deps](https://github.com/WrenSecurity/wrensec-deps) repository should no longer be needed.

This has been done for:
* Wren:IDM 5.0.0
* Wren:AM 13.0.0, 13.5.0

## Prepare Open-Source Environment

The common documents for open-source projects need to be set up for both Wren Security in general, and for each project. This includes the Contributor Guidelines, Code of Conduct, READMEs, and others.

Documents that have been created:
* Contributor Guidelines
* Code of Conduct
* Branching Guidelines
* Project README (skeleton)
* Project ROADMAP (skeleton)
* Project CONTRIBUTORS (skeleton)

## Build Up Backlog

A backlog of issues and feature requests for the projects needs to be created. All the issues and requests that people keep in different places should be submitted as issues to the GitHub projects, so that they can be worked on publicly.

## Prepare the Projects for Further Advancement

There are several steps to this preparation. The licensed and legally problematic files need to be either replaced or removed. Dependencies so far taken from [wrensec-deps](https://github.com/WrenSecurity/wrensec-deps) have to be compiled and signed by Wren Security and deployed to a public repository. The groupId of all the projects needs to be changed to `org.wrensecurity`.

## Set up DevOps

Set up continuous integration and automatic testing.

## Write Custom Project Documentation

Because the ForgeRock documentation is licensed under CC BY-NC-ND, we need to create our own from scratch. This includes references, tutorials, samples, and such.