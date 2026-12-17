# Template: deployment configuration

## How to use this template

- **Destination:** `.gitar/review/deployment-config.md`. Use the configuration repository instead when every service deploys the same way.
- **What belongs here:** how a configuration value travels from code to a running service, and what breaks when one link is missing. Gitar cannot see your deployment platform, so it depends on this context.
- Keep the final file under about 30 lines.
- When a new value must be registered in several places, also draft a check rule from `rule-paired-changes.md`.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Where is a configuration value declared, given a default, injected, and set for each environment?
2. Which environments exist, and where do their secrets live?
3. What happens when a required value is missing or empty: a startup failure, a silent default, or a runtime error?
4. Which files must change together when a service gets a new value?

## Final file

# Deployment configuration

## Configuration chain

1. Declared in `<path>`, with defaults in `<path>`.
2. Injected by `<deploy manifest or chart>`.
3. Set per environment in `<values files, CI variables, or secret store>`.

## Rules

- A new required value needs <locations>. Otherwise <what breaks>.
- <how empty values behave, and how to avoid them>.
- <where secrets live, referenced by name only>.

## Example (delete before committing)

## Configuration chain

1. Declared in `src/main/resources/application.yml`, for example `${PAYMENT_TIMEOUT:5s}`.
2. Injected by `deploy/helm/templates/deployment.yaml` from `values-<env>.yaml`.
3. Secrets come from the `payments/<env>` path in the secret store and are referenced by name in the chart.

## Rules

- A new property without a default must appear in `values-staging.yaml` and `values-production.yaml`. Otherwise the service fails to start.
- The chart renders a missing value as an empty string, which overrides the default in `application.yml`. Remove the key rather than leaving it empty.
