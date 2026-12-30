<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/openhealth-fhir/openhealth-assets/master/dark/transparent/png/OpenHealth-dark-transparent-320.png">
    <img src="https://raw.githubusercontent.com/openhealth-fhir/openhealth-assets/master/white/transparent/png/OpenHealth-white-transparent-320.png" width="160" alt="OpenHealth logo">
  </picture>
</p>

<h1 align="center">OpenHealth</h1>

<p align="center">
  Open-source healthcare interoperability and personal health management powered by HL7 FHIR.<br>
  HL7 FHIR 기반의 오픈소스 의료 정보 상호운용과 개인 건강 관리.
</p>

<p align="center"><a href="https://openhealth-fhir.github.io/openhealth-web/">Live demo (synthetic data)</a></p>

## Projects

| Area | Repository | What it does |
| --- | --- | --- |
| Web | [openhealth-web](https://github.com/openhealth-fhir/openhealth-web) | EMR, FHIR client and DICOM workstation |
| macOS | [openhealth-macos-emr](https://github.com/openhealth-fhir/openhealth-macos-emr) | Single-user EMR with local encrypted charts |
| macOS | [openhealth-swift-imaging-viewer](https://github.com/openhealth-fhir/openhealth-swift-imaging-viewer) | SwiftUI DICOM viewer |
| Imaging | [openhealth-lib-imaging](https://github.com/openhealth-fhir/openhealth-lib-imaging) | DICOM and 3D engine for Rust, WebAssembly, TypeScript and Swift |
| Domain | [openhealth-domain](https://github.com/openhealth-fhir/openhealth-domain) | Kotlin FHIR domain model |
| Terminology | [openhealth-domain-code](https://github.com/openhealth-fhir/openhealth-domain-code) | Multilingual clinical codes and Korean legacy mappings |
| Server | [openhealth-app-api](https://github.com/openhealth-fhir/openhealth-app-api) · [openhealth-app-saga-api](https://github.com/openhealth-fhir/openhealth-app-saga-api) | API server and saga orchestrator |
| Brand | [openhealth-assets](https://github.com/openhealth-fhir/openhealth-assets) | Logo and icons |

## Contributing

- [Development rules](https://github.com/openhealth-fhir/openhealth-dev-rules)
- [Branch and release rules](https://github.com/openhealth-fhir/openhealth-dev-rules/blob/master/docs/branching.md): the default branch is the release; work on `feature/*` or `bugfix/*` branches.
- Use synthetic data only. Never commit patient data or credentials.

> These projects are under development and are not a certified medical device or a production EMR.
