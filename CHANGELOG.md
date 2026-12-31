# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [11.4.0] - 2026-12-31

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.6.1 → 44.7.0 (minor)

## [11.3.2] - 2026-12-31

### Changed
- Maven wrapper: use the script-only wrapper of maven-wrapper 3.4.0 without the `maven-wrapper.jar`

## [11.3.1] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.6.0 → 44.6.1 (patch)

## [11.3.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.5.0 → 44.6.0 (minor)

## [11.2.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.2.0 → 44.5.0 (minor)

## [11.1.0] - 2026-12-23

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.1.0 → 44.2.0 (minor)

## [11.0.0] - 2026-12-22

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.4.0 → 44.1.0 (major)

## [10.1.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.3.0 → 43.4.0 (minor)

## [10.0.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.7.0 → 43.3.0 (major)
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.6 → 5.7 (minor)
- **org.apache.httpcomponents.core5:httpcore5**, **httpcore5-h2**: 5.4.4 → 5.5.1 in the OpenSearch adapter (required by httpclient5 5.7)

## [9.4.0] - 2026-12-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.6.0 → 42.7.0 (minor)
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.5 → 5.6.6 (patch)

## [9.3.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.5.0 → 42.6.0 (minor)

## [9.2.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.2.0 → 42.5.0 (minor)

## [9.1.0] - 2026-12-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.0.0 → 42.2.0 (minor)

## [9.0.0] - 2026-12-03

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.46.0 → 42.0.0 (major)

## [8.2.0] - 2026-12-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.45.1 → 41.46.0 (minor)

## [8.1.0] - 2026-12-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.44.0 → 41.45.1 (minor)

## [8.0.0] - 2026-11-27

### Added
- Delete maintenance jobs are run: one `DeleteSearchItemCommand` per task deletes the id from every target stored with the job, without any provider call; an already absent document counts as success (see docs/maintenance-jobs.md)
- Outcome per target (`deleted`, `already-absent`, `failed`) for delete tasks; a retry only processes the targets without a final outcome

### Changed
- **Breaking** (maintenance enabled only): new required property `jeap.opensearch.indexwriter.maintenance.delete-command-topic` and new contract annotations `@JeapMessageProducerContract` and `@JeapMessageConsumerContract` for `DeleteSearchItemCommand` on it (see docs/consumer-contracts.md); startup fails without them or if it equals `upsert-command-topic`. The service principal needs Kafka ACLs for the topic
- **Breaking** (maintenance API): a delete job without `indexMajorVersion` deletes from every schema major configured for the index type (selection `all`) instead of the highest only; delete jobs accepted before keep their single target
- **Breaking** (maintenance API): delete reports show `target-selection` and a `targets` list instead of `target`, and every id lists its `targets` with their `deletion-outcome` instead of a single `deletion-outcome`
- Job and task indices are upgraded in place to schema version 3 on startup; 7.0.0 still starts on them, but cannot read delete jobs with selection `all`: delete those jobs and their tasks before rolling back (see docs/maintenance-jobs.md)
- `command-consumer-concurrency` applies per command topic: upsert and delete tasks each get that many consumers per instance
- Delete jobs stored by 6.24.0 to 7.0.0 start running after the upgrade

## [7.0.0] - 2026-11-27

### Added
- Upsert maintenance jobs are run: one `UpsertSearchItemCommand` per task, the current data of the job's schema major replaces or creates the document in the stored target index (see docs/maintenance-jobs.md)
- Task state `indexing-disabled` for tasks whose UPSERT operation flag is off; counts as not succeeded
- Transient provider and OpenSearch errors are retried with back-off up to `task-max-attempts`; commands whose result cannot be stored (task index unavailable, write block, missing permission) are delivered again
- Stalled jobs are dispatched again at most `task-max-redispatches` times (default 3, after `task-redispatch-after`, default 2 hours), then reported as stuck
- Metrics `jeap.opensearch.indexwriter.maintenance.task`, `jeap.opensearch.indexwriter.maintenance.commands` and `jeap.opensearch.indexwriter.maintenance.jobs.stuck`

### Changed
- **Breaking** (maintenance enabled only): new required property `jeap.opensearch.indexwriter.maintenance.upsert-command-topic`, a topic specific to the service instance; startup fails without it
- **Breaking** (maintenance enabled only): the service instance must declare new contract annotations `@JeapMessageProducerContract` and `@JeapMessageConsumerContract` for `UpsertSearchItemCommand` on this topic (see docs/consumer-contracts.md); startup fails without them. The service principal needs Kafka ACLs to produce to and consume from the topic
- **Breaking** (maintenance enabled only): job and task indices are upgraded in place to schema version 2 on startup and need `indices:admin/mapping/put`. Instances before 7.0.0 no longer start once the indices are upgraded: upgrade all instances together, and reset `_meta.maintenance_schema_version` to 1 before a rollback (see docs/maintenance-jobs.md)
- Upsert jobs stored by 6.24.0 to 6.27.0 start running after the upgrade

## [6.27.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.42.0 → 41.44.0 (minor)

## [6.26.0] - 2026-11-26

### Changed
- `DELETE` no longer queries the SearchItem Provider; it removes the document from the indices of all registered major versions of the index type, so delete events are processed even if the object no longer exists at the provider. Fails permanently if no `IndexType` is registered for the index type

## [6.25.0] - 2026-11-25

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.41.0 → 41.42.0 (minor)

## [6.24.0] - 2026-11-24

### Added
- Opt-in maintenance job API to submit and report upsert and delete jobs (`jeap.opensearch.indexwriter.maintenance.enabled`, default `false`); jobs are stored but not yet executed (see docs/maintenance-jobs.md)

### Changed
- Documentation (getting-started, configuration, startup-behaviour, index-types) now leads with the non-rollover default: a deployed index has no ISM lifecycle policy attached unless IaC deliberately attaches one; rollover is described as an explicit, separately-configured alternative. No implementation change — the service was already rollover-agnostic.

## [6.23.0] - 2026-11-19

### Added
- `JobTargetAcceptanceCheck` refuses maintenance job targets whose applied ISM policy contains a rollover action (see docs/maintenance-target-policy-check.md)
- Metric `jeap.opensearch.indexwriter.maintenance.policy.check` counts policy checks by outcome
- Opt-in startup probe `jeap.opensearch.indexwriter.maintenance.policy-check.verify-permission-on-startup` for the ISM explain permission; documented required permissions

### Fixed
- Declare `reactive-streams` explicitly; `opensearch-java` 3.11.0 needs it at runtime but does not declare it

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.39.0 → 41.41.0 (minor)

## [6.22.0] - 2026-11-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.37.0 → 41.39.0 (minor)

## [6.21.0] - 2026-11-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.36.0 → 41.37.0 (minor)

## [6.20.0] - 2026-11-12

### Added
- `CurrentSearchItemFetcher` requests the current data of an object for a fixed schema major (`index_major_version`) and rejects responses whose index type, major, minor, origin id or payload do not match; `PayloadCheck.LENIENT` opts out of the strict payload check
- `SearchItemProvider.findCurrentSearchItem` requests a fixed schema major via `index_major_version`
- Metric `jeap.opensearch.indexwriter.currentsearchitem.fetch` times `CurrentSearchItemFetcher` provider calls

## [6.19.0] - 2026-11-11

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.34.0 → 41.36.0 (minor)

## [6.18.0] - 2026-11-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.29.1 → 41.34.0 (minor)

## [6.17.1] - 2026-11-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.29.0 → 41.29.1 (patch)

## [6.17.0] - 2026-10-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.27.0 → 41.29.0 (minor)

## [6.16.0] - 2026-10-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.25.0 → 41.27.0 (minor)

## [6.15.0] - 2026-10-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.23.0 → 41.25.0 (minor)

## [6.14.0] - 2026-10-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.21.0 → 41.23.0 (minor)

## [6.13.0] - 2026-10-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.20.0 → 41.21.0 (minor)

## [6.12.0] - 2026-10-14

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.19.0 → 41.20.0 (minor)

## [6.11.0] - 2026-10-12

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.18.1 → 41.19.0 (minor)

## [6.10.0] - 2026-10-11

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.17.1 → 41.18.1 (minor)
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.4 → 5.6.5 (patch)

## [6.9.0] - 2026-10-07

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.14.0 → 41.17.1 (minor)

## [6.8.0] - 2026-10-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.13.0 → 41.14.0 (minor)

## [6.7.0] - 2026-10-01

### Added
- New metrics `jeap.opensearch.indexwriter.kafka.lag`, `jeap.opensearch.indexwriter.searchitem.fetch` and
  `jeap.opensearch.indexwriter.opensearch.write` to break down processing time between Kafka transit,
  the SearchItem fetch and the OpenSearch write, in addition to the existing `indexing` timer.

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.10.0 → 41.13.0 (minor)

## [6.6.0] - 2026-09-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.9.0 → 41.10.0 (minor)

## [6.5.0] - 2026-09-23

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.7.0 → 41.9.0 (minor)

## [6.4.0] - 2026-09-17

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.5.1 → 41.7.0 (minor)

## [6.3.1] - 2026-09-17

### Removed
- Removed the `org.wiremock.integrations:wiremock-spring-boot-standalone` version management from the root pom: the same version is already managed by `jeap-internal-spring-boot-parent`.
- Removed the local `opensearch.version` property and the explicit version on `org.opensearch.client:opensearch-java`: the parent already manages that artifact at the same 3.10.0 (as `opensearch-java.version`).

## [6.3.0] - 2026-09-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.3.0 → 41.5.1 (minor)

## [6.2.1] - 2026-09-16

### Fixed
- Resolve static-analysis findings in native analysis compatibility checks and related tests.

## [6.2.0] - 2026-09-15

### Added
- Apply native IndexType analysis to templates and reject incompatible deployed analysis before mutating that IndexType; requires `indices:monitor/settings/get` permission.

## [6.1.0] - 2026-09-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.1.0 → 41.3.0 (minor)

## [6.0.0] - 2026-09-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.11.0 → 41.1.0 (major)

## [5.8.0] - 2026-09-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.9.2 → 40.11.0 (minor)
- **org.wiremock.integrations:wiremock-spring-boot-standalone**: 4.2.2 → 4.2.3 (patch)

## [5.7.0] - 2026-09-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.8.0 → 40.9.2 (minor)

## [5.6.0] - 2026-09-03

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.7.0 → 40.8.0 (minor)
- **org.opensearch.client:opensearch-java**: 3.9.0 → 3.10.0 (minor)

## [5.5.0] - 2026-09-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.5.0 → 40.7.0 (minor)

## [5.4.0] - 2026-08-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.4.0 → 40.5.0 (minor)

## [5.3.0] - 2026-08-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.2.0 → 40.4.0 (minor)

## [5.2.0] - 2026-08-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.1.0 → 40.2.0 (minor)

## [5.1.0] - 2026-08-24

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.0.0 → 40.1.0 (minor)

## [5.0.0] - 2026-08-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 39.5.0 → 40.0.0 (major)

### Changed
- Install the Avro class whitelist in `KafkaIndexWriterMessageListenerTest`, required by Avro 1.12.2 in tests without a Spring context

## [4.1.0] - 2026-08-19

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 39.0.1 → 39.5.0 (minor)

## [4.0.0] - 2026-08-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.6.0 → 39.0.1 (major)

## [3.8.0] - 2026-08-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.1.0 → 38.6.0 (minor)

## [3.7.1] - 2026-08-09

### Dependencies
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.3 → 5.6.4 (patch)

## [3.7.0] - 2026-08-05

### Dependencies
- Updated dependencies

## [3.6.1] - 2026-08-02

### Dependencies
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.2 → 5.6.3 (patch)

## [3.6.0] - 2026-07-31

### Fixed
- `jeap.opensearch.indexwriter.connection.url` is no longer passed unchanged to the AWS transport, which expects a host name and prefixes it with `https://` itself. A configured URL including its scheme therefore resulted in `UnknownHostException: https` on startup when `signing-region` was set, even though the documented configuration contained the scheme.

### Changed
- The connection URL is validated when the configuration properties are initialized. A missing URL, an unsupported scheme, credentials, a path, a query or a fragment now fail the startup with an error naming the property. `http` is rejected when `signing-region` is set, as AWS SigV4 signed requests are always sent over `https`.
- A connection URL without a scheme is interpreted as `https` instead of resulting in an unencrypted connection. Configure `http://` explicitly for a cluster that is reachable without TLS, i.e. a local or test instance.

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.0.0 → 38.0.1 (patch)

## [3.5.0] - 2026-07-29

### Fixed
- A failure to deserialize the search item data into the index type's `dataClass()` is wrapped in an `IndexingException` again. Jackson 3 reports a shape mismatch as `JacksonException`, a `RuntimeException`, whereas Jackson 2 wrapped conversion failures in `IllegalArgumentException` — so the `catch` clause no longer matched and the raw Jackson exception escaped without the index type and data class context.

## [3.4.0] - 2026-07-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.4.0 → 37.6.0 (minor)

## [3.3.0] - 2026-07-23

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.2.0 → 37.4.0 (minor)

## [3.2.0] - 2026-07-22

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.0.0 → 37.2.0 (minor)

## [3.1.0] - 2026-07-21

### Changed
- Use the standalone WireMock Spring Boot integration without exposed Jetty dependencies.

## [3.0.0] - 2026-07-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.10.0 → 37.0.0 (major)

## [2.6.0] - 2026-07-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.9.0 → 36.10.0 (minor)

## [2.5.0] - 2026-07-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.7.0 → 36.9.0 (minor)

## [2.4.0] - 2026-07-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.3.1 → 36.7.0 (minor)

## [2.3.0] - 2026-07-08

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.2.0 → 36.3.1 (minor)

## [2.2.0] - 2026-07-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.1.0 → 36.2.0 (minor)

## [2.1.0] - 2026-06-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.0.0 → 36.1.0 (minor)

## [2.0.0] - 2026-06-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 35.11.1 → 36.0.0 (major)
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.1 → 5.6.2 (patch)

## [1.3.0] - 2026-06-29

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 35.11.0 → 35.11.1 (patch)
- **org.apache.httpcomponents.client5:httpclient5**: 5.4.4 → 5.6.1 (minor)

## [1.2.0] - 2026-06-23

### Changed

- Update parent from 35.8.0 to 35.11.0

## [1.1.0] - 2026-06-18

### Changed

- service now creates index templates
- update parent from 35.7.3 to 35.8.0

## [1.0.0] - 2026-06-17

### Changed

- initial official release
