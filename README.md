# CI/CD Tools and Practices Final Project Template

## Project Name: ci-cd-final-project

This repository contains the final project for the IBM Coursera course **CI/CD Tools and Practices**.

## Project Overview

This project focuses on implementing Continuous Integration and Continuous Delivery (CI/CD) for a Python-based RESTful microservice using GitHub Actions, Tekton, and OpenShift Pipelines.

## Objectives

- Automate continuous integration using GitHub Actions.
- Perform automated code linting using Flake8.
- Execute unit tests using Nose.
- Create reusable Tekton tasks.
- Build container images using Buildah.
- Deploy the application to an OpenShift cluster.

## Technologies Used

- Python
- Flask
- GitHub Actions
- Flake8
- Nose
- Tekton
- OpenShift
- Kubernetes
- Buildah

## Setup

Clone the repository:

```bash
git clone https://github.com/SadgunaPrabhath/ci-cd-final-project.git
cd ci-cd-final-project
```

Install the prerequisite software:

```bash
bash bin/setup.sh
```

Exit the shell and open a new terminal to activate the Python virtual environment:

```bash
exit
```

## Continuous Integration

The GitHub Actions workflow is designed to perform the following steps:

1. Checkout the source code.
2. Install project dependencies.
3. Perform linting with Flake8.
4. Run unit tests with Nose.

## Continuous Delivery

The planned OpenShift pipeline consists of:

1. Cleanup workspace.
2. Clone GitHub repository.
3. Perform Flake8 linting.
4. Execute Nose unit tests.
5. Build container image using Buildah.
6. Deploy the application to OpenShift.

## Project Files

- `.github/workflows/workflow.yml` - GitHub Actions workflow.
- `.tekton/tasks.yml` - Tekton task definitions.
- `requirements.txt` - Python dependencies.
- `README.md` - Project documentation.

## License

Licensed under the Apache License. See [LICENSE](/LICENSE).

## Author

**Sadguna Prabhath**

GitHub: [SadgunaPrabhath](https://github.com/SadgunaPrabhath)

## Acknowledgements

IBM Skills Network and Coursera for providing the original project template and learning resources.

---

© IBM Corporation 2023. All rights reserved.
