# AWS CDK in TypeScript and Go

Use with the implementation language guide. Trace the CDK app through to CloudFormation templates. Assess which environments, consumers and existing resources require manual comparison after configuration changes.

## Scope and evidence

- Check package or module versions, cdk.json, app entry, stack creation, actual construct uses, existing tests and templates. CDK v2 examples include aws-cdk-lib in TypeScript and github.com/aws/aws-cdk-go/awscdk/v2 in Go. Avoid applying this guide indiscriminately to SDK-only code or Lambda handlers deployed by CDK.
- Use generated evidence when revision, settings, account and region can be matched. Locate editable sources outside cdk.out. Source alone cannot establish synthesized output, live state or replacement behavior.
- Never launch the CDK app during static review. Even synth and diff may execute it, generate files, perform context lookups or access external services. Do not deploy, destroy, bootstrap, retrieve credentials or query the cloud. Identify existing template comparisons or tests needed for confirmation.

## Trace a change

1. **Responsibilities and dependencies** — Map ownership across App, Stage, Stack and Construct. Distinguish feature boundaries from deployment units. For a new environment, locate manual coordination across settings, props, stack references, outputs and explicit dependencies. Follow references, permissions and event wiring to consumers. Splitting constructs or stacks has no inherent value.
2. **Stable identity** — Look for display names, order or array indexes entering construct IDs or scopes. Distinguish path, logical ID and physical name changes after renaming, reordering or introducing a parent construct. Check existing ID overrides and migration mechanisms. For persistent resources compare logical IDs, types, properties, references and retention policies across old and new templates. If a presentation change could cause unintended replacement, address migration before recommending ID changes. Record future rename or unapplied diff risks as change precautions within maintainability findings. Exclude collisions impossible under current settings and future-only effects from current business impact.
3. **Configuration and resolution** — Trace environment settings, context, lookups, defaults and environment variable sources. Distinguish synthesis-time values from deployment-time tokens. Does parsing or branching on unresolved values complicate verification?
4. **Abstraction** — Compare rules hidden by L1, L2 and custom constructs with internals exposed to consumers. Examine wholesale prop forwarding, child-name lookups, scattered overrides and the reach of aspects. Consider centralizing or removing settings before adding wrappers.
5. **Verification** — Can existing template checks detect changes to important types, counts, properties, references and required ID stability? Give an example a bulk snapshot refresh could miss. Avoid requiring full output snapshots universally.

## Language details

- **TypeScript** — Check custom prop boundaries, spread precedence, optional values, defaults and resource reference types. Explain assumptions hidden by assertions and the cost of assembling CDK details at every call site.
- **Go** — Trace constructors, props structs, embedding, nil versus explicit values, pointers and jsii conversions. Generated interfaces and idioms such as jsii.String alone do not indicate overengineering. Focus on application-specific duplication and implicit contracts.

## Optional AWS CDK v2 references

Use these for version checks when needed. Review can run offline.

[Design](https://docs.aws.amazon.com/cdk/v2/guide/best-practices.html) · [Identifiers](https://docs.aws.amazon.com/cdk/v2/guide/identifiers.html) · [Tokens](https://docs.aws.amazon.com/cdk/v2/guide/tokens.html) · [Context](https://docs.aws.amazon.com/cdk/v2/guide/context.html) · [Go](https://docs.aws.amazon.com/cdk/v2/guide/work-with-cdk-go.html) · [Testing](https://docs.aws.amazon.com/cdk/v2/guide/testing.html)
