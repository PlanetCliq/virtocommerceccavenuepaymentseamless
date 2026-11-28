# Upgrading

1. Review release notes and compatibility requirements for target tools, platforms, and dependencies.
2. Back up source, configuration, and affected data or engineering artifacts.
3. Record current versions and keep secrets outside version control.
4. Apply updates in a controlled development or test environment.
5. Run available automated checks and verify the primary workflows.
6. Review outputs, logs, and operational behavior; retain a tested rollback or recovery plan.

For the Virto Commerce payment module, confirm .NET and Virto Commerce compatibility, validate CCAvenue configuration, verify checksum and timestamp validation, and test success, failure, and webhook flows in the provider sandbox.

Document breaking changes and required operator actions before rollout.
