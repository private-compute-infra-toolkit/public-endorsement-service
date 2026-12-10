# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## 0.17.0 (2026-12-10)


### Dependencies

* **deps:** Upgrade BouncyCastle, Logback, AWS SDK

## 0.16.0 (2026-11-27)


### Features

* Read TSA config as textproto from S3


### Bug Fixes

* Add DigiCert G4 and GlobalSign R6 TSA roots

## 0.15.0 (2026-11-17)


### Bug Fixes

* Remove endorsement expiration check

## 0.14.0 (2026-11-10)


### Features

* Add keyCertSign to root certificate keyUsage
* cap active certificate MultiGauge tag cardinality
* update MBS submodule to 0.14.0 and support new MBS metrics
* Verify TLedger signature using entry key_id


### Bug Fixes

* Report shortest active root cert validity
* Require uniform trust domain on active certs

## 0.13.0 (2026-11-04)


### Features

* Add RFC 3161 TsaTimestampVerifier
* Verify TSA responses in SimpleTsaClient

## 0.12.0 (2026-10-15)


### Features

* Add operator_roles claim validation
* Sign PublicEndorsement with all active certificates


### Bug Fixes

* (server) set Armeria idle timeout to 65s to prevent ALB 502s
* Add prettier config


### Documentation

* Add operator_roles claim definition

## 0.11.0 (2026-09-29)


### Features

* Add SimpleTsaClient implementation
* Integrate TSA client under feature flag from config
* Update submodule MBS to 0.10.0
* upgrade to MBS 0.9.0 and support dynamic certificate live-reload

## 0.10.0 (2026-09-17)


### Dependencies

* **deps:** Update api to release-0.7.0


### Features

* Add default TSA trust anchors for RFC 3161 validation
* Add RFC 3161 TSA client port interface
* Add TSA configuration provider and S3 implementation
* Add TSA URL selector strategy and random implementation

## 0.9.0 (2026-08-28)


### Features

* Enforce sha256 subject digest validation for in-toto statements

## 0.8.0 (2026-08-18)


### Documentation

* Add source and artifact claim definitions

## 0.7.0 (2026-08-13)


### Dependencies

* **deps:** Update api to release-0.6.0
* **deps:** Update container-tools to release-0.8.0
* **deps:** Update DevKit to release-3.11.0


### Bug Fixes

* Verify raw entry bytes in TLedger response match the request

## 0.6.0 (2026-07-23)


### Features

* Update root certificate validity to expire on 2027-03-02

## 0.5.0 (2026-07-20)


### Dependencies

* **deps:** Update DevKit to release-3.10.0
* **deps:** Update DevKit to release-3.9.0


### Features

* Add 10 sec timeout for tLedger calls
* Add AutoBuilder support for AwsInstanceMetadata in PES
* Add metric that shows number of endorsements
* Add metrics-exporter configuration
* Add support for audience without path
* Add timeout for OidcDiscoveryFetcher.fetchJwksUri
* Align authentication status metrics to be that same as in TCA
* Change MBS metrics from counter to gauge
* Enforce OIDC audience check with global and regional hostnames
* Expose main certificate validity metric
* Extract trust domain from root cert for OIDC validation
* Integrate MBS metrics
* Introduce metrics module and endpoint
* Introduce Metrics module to support custom metrics
* Remove legacy claim type support
* Update container-tools and fix Prometheus setup
* Update container-tools to fix enclave watcher resets
* Update MBS. Set SKI in root cert. Set cache-control on backup
* Update root cert validity to be 180 days
* Update root certificate validity to expire on 2027-05-02
* Validate endorsement expiration against root certificate


### Bug Fixes

* Align BouncyCastle dependencies with modern jdk18on
* Fetch the PES root cert as pem format in integration tests
* return 403 Forbidden on OIDC audience validation failure

## 0.4.0 (2026-06-02)


### Features

* Add publisher and workload ID validation
* Add support for new claims .md location


### Documentation

* Add .md files describing claims supported by PES

## 0.3.0 (2026-05-29)


### Dependencies

* **deps:** Update DevKit to release-3.8.0


### Features

* Update operator/ part of PES' root cert spiffe_id
* update root cert SPIFFE ID format


### Bug Fixes

* Bump submodule mbs to store root_cert as PEM format

## 0.2.0 (2026-05-27)


### Dependencies

* **deps:** Update DevKit to release-3.6.0
* **deps:** Update DevKit to release-3.7.0


### Features

* enable enclave logging and clean up enclave build boilerplate

## 0.1.0 (2026-05-13)


### Features

* Initial release
