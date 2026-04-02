# TODO

Tracked work items for the project. Move items to in-progress when started and remove
(or archive) them when merged.

## CI Setup

- [ ] Configure GitHub Actions workflow for CI on pull requests
- [ ] Add build step to verify the project compiles without errors
- [ ] Add automated test run step to the CI pipeline
- [ ] Set up branch protection rules requiring CI to pass before merge
- [ ] Configure CI to publish test coverage reports
- [ ] Add status badges to `docs/README.md`

## Unit Tests

- [ ] Set up testing framework and configuration
- [ ] Write unit tests for all service-layer functions
- [ ] Write unit tests for utility functions in `src/utils/`
- [ ] Achieve minimum 80% code coverage across the `src/` directory
- [ ] Add snapshot tests for any serialization logic
- [ ] Document testing patterns and conventions in `src/README.md`

## Linting

- [ ] Add ESLint (or equivalent) configuration to the repository
- [ ] Add Prettier for consistent code formatting
- [ ] Configure pre-commit hooks via Husky or a similar tool
- [ ] Add lint step to the CI pipeline
- [ ] Resolve any existing lint warnings in the codebase
- [ ] Document lint rules and any project-specific exceptions

## Staging Environment

- [ ] Provision a staging environment that mirrors production
- [ ] Automate deployment to staging on merge to the `dev` branch
- [ ] Configure staging-specific environment variables and secrets
- [ ] Set up smoke tests that run against staging after each deploy
- [ ] Document how to access and use the staging environment
- [ ] Establish a process for resetting staging data when needed
