# (project-title)

(project-description)

ForgeRock no longer releases any of the most recent versions of their software under an open-source license. ForgeRock’s “Community Edition” versions are much older versions then their commercial offerings. Join our community for the latest and greatest.

See [Wren Security](http://wrensecurity.org) for more information.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

In order to build the project from source, you need the following software installed:

* Java (OpenJDK) >= 1.7
* Apache Maven >= 3.1.0

### Building

(build-instructions)

```
mvn clean install
```

## Running the tests

These instructions will test whether your build of the project is functioning correctly.

### Unit tests

(unit-tests-description)

```
mvn test
```

### Coding style tests

(style-tests-description)

```
mvn clean install -P precommit
```

## Deployment

(deployment-instructions)

## Built With

* [Maven](https://maven.apache.org/) - Dependency Management

## Contributing

Please read the [Contributor Guidelines](CONTRIBUTING.md) for details on the process of contributing code and submitting pull requests.

Please read also the [Code of Conduct](https://github.com/smolafilip/wrensec-website/wiki/Code-of-Conduct) for details on our code of conduct.

Please read the [Roadmap](ROADMAP.md) for details on the planned features and tasks.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/wrensecurity/(repository)/tags). 

## Authors

* **ForgeRock** - *Initial work* - [ForgeRock](https://forgerock.org)

See also the list of [contributors](CONTRIBUTORS.md) who participated in this project.

## License

This project is licensed under the CDDL-1.0 License - see the [LICENSE.md](LICENSE.md) file for details.

## Acknowledgments

* ForgeRock