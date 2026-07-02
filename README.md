# CloudFormation - Modules

Los módulos se versionan bajo el standard de **MAJOR.MINOR.PATCH** propuesto por:
https://semver.org/#semantic-versioning-200

Given a version number **MAJOR.MINOR.PATCH**, increment the:

1. **MAJOR** version when you make incompatible API changes
2. **MINOR** version when you add functionality in a backwards compatible manner
3. **PATCH** version when you make backwards compatible bug fixes

## No encuentras el módulo que necesitas?

¿Buscaste en este índice el módulo, y no lo encontraste? ¡Puedes crear un nuevo módulo! Visita:
**CloudFormation Module Contribution Guide / Guía de Contribución**

Naming convention for new modules: `infra-devops-cf-aws-{ResourceName}`

---

## Module Index

| Name | Repository | Description |
|---|---|---|
| AWS IAM SSO | `git@github.com:Pyxis-Portal/ptcs-aws-cf-iam-sso.git` | IAM Identity Center (SSO) configuration |
| AWS Lambda | `git@github.com:Pyxis-Portal/infra-devops-cf-aws-lambda.git` | Lambda function deployment |

---

## Module Structure Reference

Each CloudFormation module repository should follow this structure:

```
infra-devops-cf-aws-{ResourceName}/
├── README.md
├── templates/
│   └── {ResourceName}.yml
├── examples/
│   ├── simple/
│   │   └── {ResourceName}/
│   │       └── example-simple.yml
│   ├── intermediate/
│   │   └── {ResourceName}/
│   │       └── example-intermediate.yml
│   └── final/
│       └── {ResourceName}/
│           └── example-final.yml
```

## Related Resources

- [Terraform Modules Index](https://github.com/Pyxis-Portal/pyxistech-cloudops-tf-modules-index)
- [AI Governance - CloudFormation Rules](https://github.com/Pyxis-Portal/pyxistech-cloudops-ai-governance-core)
