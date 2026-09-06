# DayOneLead for Microsoft 365 Copilot

This Microsoft 365 declarative agent connects to the hosted DayOneLead MCP server with OAuth dynamic client registration. It is generated for Microsoft 365 Agents Toolkit 1.1.16 and uses the Microsoft 365 app manifest 1.30, declarative-agent schema 1.8, and plugin schema 2.4.

## Provision, validate, and package

```sh
npx -y @microsoft/m365agentstoolkit-cli@1.1.16 auth login m365
npx -y @microsoft/m365agentstoolkit-cli@1.1.16 provision --env dev
npx -y @microsoft/m365agentstoolkit-cli@1.1.16 validate --env dev
npx -y @microsoft/m365agentstoolkit-cli@1.1.16 package --env dev
```

Provisioning requires a Microsoft 365 developer tenant with custom app upload and Copilot access. The provisioning flow creates a cross-tenant DCR authentication configuration and substitutes its ID into `appPackage/ai-plugin.json`.

## Publish

After tenant testing, submit the generated Microsoft 365 app package through Partner Center under **Apps and agents for Microsoft 365 and Copilot**. The listing should link to the DayOneLead privacy policy, terms, documentation, and support address.
