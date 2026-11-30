# Arction reference ADAS domain

This repository owns the synthetic motion-status interface and its logical provider. The Body domain consumes the interface through its public ID and version. The vehicle integration repository owns the system requirements and deployment.

Build and validate the complete model from the [vehicle repository](../ee-arch-vehicel-model1/README.md). Its candidate exercise tests an ADAS v2 provider against both the existing Body v1 consumer and an updated Body v2 consumer.
