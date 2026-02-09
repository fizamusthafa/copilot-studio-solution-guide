# Skill: Creating Copilot Studio Agent Solution.zip Files from Scratch

> A complete, field-tested guide to hand-authoring Power Platform unmanaged solution zip files that contain a Microsoft Copilot Studio agent with Power Automate flows. Everything here was learned the hard way — by building, breaking, and fixing real solution imports.

---

## Table of Contents

1. [Concepts You Must Understand First](#1-concepts-you-must-understand-first)
2. [Complete Folder Structure](#2-complete-folder-structure)
3. [File-by-File Reference](#3-file-by-file-reference)
   - [solution.xml](#31-solutionxml)
   - [customizations.xml](#32-customizationsxml)
   - [[Content_Types].xml](#33-content_typesxml)
   - [bot.xml](#34-botxml)
   - [configuration.json](#35-configurationjson)
   - [GPT System Instructions (gpt.default)](#36-gpt-system-instructions)
   - [Topics (ConversationStart, Escalate, etc.)](#37-topics)
   - [Actions (Flow-linked bot components)](#38-actions-flow-linked-bot-components)
   - [Workflows (Power Automate flow JSON)](#39-workflows-power-automate-flow-json)
   - [Assets/botcomponent_workflowset.xml](#310-assetsbotcomponent_workflowsetxml)
   - [Connection References](#311-connection-references)
4. [The GUID System — How Everything Links Together](#4-the-guid-system)
5. [Step-by-Step: Building a Solution from Zero](#5-step-by-step-building-a-solution-from-zero)
6. [Packaging the Zip](#6-packaging-the-zip)
7. [Import Pitfalls and How to Fix Them](#7-import-pitfalls-and-how-to-fix-them)
8. [Modifying an Existing Solution Zip](#8-modifying-an-existing-solution-zip)
9. [Making Two Solutions Coexist](#9-making-two-solutions-coexist)
10. [Quick-Reference Cheat Sheet](#10-quick-reference-cheat-sheet)

---

## 1. Concepts You Must Understand First

### What is a Solution Zip?

A Power Platform **unmanaged solution** is a `.zip` file containing XML, JSON, and YAML files that describe components (agents, flows, connection references, etc.) in a declarative format. When you import this zip into an environment via `make.powerapps.com > Solutions > Import`, Power Platform reads these files and creates the components.

### Managed vs. Unmanaged

| Aspect | Unmanaged (`<Managed>0</Managed>`) | Managed (`<Managed>1</Managed>`) |
|--------|-------------------------------------|----------------------------------|
| Editable after import? | Yes | No (locked) |
| Can delete individual components? | Yes | Only by removing the whole solution |
| Use case | Development, prototyping | Distribution to production |

**For hand-authoring, always use unmanaged.**

### The Publisher

Every solution belongs to a **publisher**, which owns a **customization prefix** (e.g., `crb50`). This prefix appears in every component schema name. You must reuse a publisher that already exists in the target environment, or define a new one in the solution manifest. The default publisher in most environments has prefix `new` or `cr***`.

### The CustomizationPrefix Rules

- Bot schema name: `{prefix}_{botName}` → e.g., `crb50_bankingIntakeAssistant`
- Bot component schema names: `{prefix}_{botName}.topic.{TopicName}`, `{prefix}_{botName}.gpt.default`, etc.
- Connection reference logical names: `{prefix}_shared{connector}_{hash}`

### GUIDs

Every workflow (Power Automate flow) has a GUID that must be consistent across **all** files that reference it. A mismatch = import failure. More on this in [Section 4](#4-the-guid-system).

---

## 2. Complete Folder Structure

```
MySolution.zip
├── [Content_Types].xml
├── solution.xml
├── customizations.xml
├── Assets/
│   └── botcomponent_workflowset.xml
├── bots/
│   └── {prefix}_{botName}/
│       ├── bot.xml
│       └── configuration.json
├── botcomponents/
│   ├── {prefix}_{botName}.gpt.default/
│   │   ├── botcomponent.xml
│   │   └── data                          ← YAML: system instructions
│   ├── {prefix}_{botName}.topic.ConversationStart/
│   │   ├── botcomponent.xml
│   │   └── data                          ← YAML: welcome message
│   ├── {prefix}_{botName}.topic.Escalate/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.Fallback/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.EndofConversation/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.Goodbye/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.Greeting/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.MultipleTopicsMatched/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.OnError/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.ResetConversation/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.Search/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.Signin/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.StartOver/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.topic.ThankYou/
│   │   ├── botcomponent.xml
│   │   └── data
│   ├── {prefix}_{botName}.component.{ActionName}/        ← one per flow action
│   │   ├── botcomponent.xml
│   │   └── data                          ← YAML: links to flow GUID
│   └── ...
└── Workflows/
    ├── {FlowName}-{GUID_UPPERCASE}.json
    └── ...
```

### Key Rules

- The `data` files have **no file extension** — they are YAML but named just `data`.
- Workflow JSON filenames include the GUID in **UPPERCASE**.
- Folder names under `botcomponents/` must exactly match the `schemaname` in their `botcomponent.xml`.
- The bot folder under `bots/` must match the `schemaname` in `bot.xml`.

---

## 3. File-by-File Reference

### 3.1 solution.xml

The **solution manifest**. Defines the solution identity, publisher, and root-level components.

```xml
<ImportExportXml version="9.2.25034.226" SolutionPackageVersion="9.2"
    languagecode="1033" generatedBy="CrmLive"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    OrganizationVersion="9.2.25034.226" OrganizationSchemaType="Full"
    CRMServerServiceabilityVersion="9.2.25034.00226">
  <SolutionManifest>
    <UniqueName>MyAgentSolution</UniqueName>
    <LocalizedNames>
      <LocalizedName description="My Agent Solution" languagecode="1033" />
    </LocalizedNames>
    <Descriptions />
    <Version>1.0.0.1</Version>
    <Managed>0</Managed>
    <Publisher>
      <UniqueName>Crcc06d</UniqueName>
      <LocalizedNames>
        <LocalizedName description="CDS Default Publisher" languagecode="1033" />
      </LocalizedNames>
      <Descriptions />
      <EMailAddress xsi:nil="true"></EMailAddress>
      <SupportingWebsiteUrl xsi:nil="true"></SupportingWebsiteUrl>
      <CustomizationPrefix>crb50</CustomizationPrefix>
      <CustomizationOptionValuePrefix>97645</CustomizationOptionValuePrefix>
      <Addresses>
        <Address>
          <AddressNumber>1</AddressNumber>
          <!-- All address fields can be xsi:nil="true" -->
        </Address>
        <Address>
          <AddressNumber>2</AddressNumber>
          <!-- All address fields can be xsi:nil="true" -->
        </Address>
      </Addresses>
    </Publisher>
    <RootComponents>
      <!-- One entry per Power Automate flow. type="29" = ModernFlow -->
      <RootComponent type="29" id="{aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee}" behavior="0" />
    </RootComponents>
    <MissingDependencies />
  </SolutionManifest>
</ImportExportXml>
```

**Critical fields:**

| Field | Purpose |
|-------|---------|
| `UniqueName` | Internal ID. No spaces. Must be unique across the environment. |
| `Version` | Semantic version `X.Y.Z.W`. Increment on every re-import. |
| `Managed` | `0` = unmanaged (editable), `1` = managed (locked). |
| `CustomizationPrefix` | Must match the prefix used in all component schema names. |
| `RootComponents` | Lists the top-level flows. The bot is auto-discovered via botcomponents. |

**RootComponent type codes:**

| type | Component |
|------|-----------|
| `29` | Modern Flow (Power Automate cloud flow) |
| `300` | Copilot Studio bot (sometimes auto-inferred) |

### 3.2 customizations.xml

Defines **workflows** (flows) and **connection references**. This is where StateCode/StatusCode live.

```xml
<ImportExportXml xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    OrganizationVersion="9.2.25034.226" OrganizationSchemaType="Full"
    CRMServerServiceabilityVersion="9.2.25034.00226">
  <Entities></Entities>
  <Roles></Roles>
  <Workflows>
    <Workflow WorkflowId="{guid-here}" Name="My Flow Name" Description="Optional description">
      <JsonFileName>/Workflows/MyFlow-GUID_UPPERCASE.json</JsonFileName>
      <Type>1</Type>
      <Subprocess>0</Subprocess>
      <Category>5</Category>
      <Mode>0</Mode>
      <Scope>4</Scope>
      <OnDemand>0</OnDemand>
      <TriggerOnCreate>0</TriggerOnCreate>
      <TriggerOnDelete>0</TriggerOnDelete>
      <AsyncAutodelete>0</AsyncAutodelete>
      <SyncWorkflowLogOnFailure>0</SyncWorkflowLogOnFailure>
      <StateCode>0</StateCode>     <!-- 0 = Draft, 1 = Activated -->
      <StatusCode>1</StatusCode>    <!-- 1 = Draft, 2 = Activated -->
      <RunAs>1</RunAs>
      <IsTransacted>1</IsTransacted>
      <IntroducedVersion>1.0.0.0</IntroducedVersion>
      <IsCustomizable>1</IsCustomizable>
      <BusinessProcessType>0</BusinessProcessType>
      <IsCustomProcessingStepAllowedForOtherPublishers>1</IsCustomProcessingStepAllowedForOtherPublishers>
      <ModernFlowType>0</ModernFlowType>
      <PrimaryEntity>none</PrimaryEntity>
      <LocalizedNames>
        <LocalizedName languagecode="1033" description="My Flow Name" />
      </LocalizedNames>
    </Workflow>
  </Workflows>
  <FieldSecurityProfiles></FieldSecurityProfiles>
  <Templates />
  <EntityMaps />
  <EntityRelationships />
  <OrganizationSettings />
  <optionsets />
  <CustomControls />
  <EntityDataProviders />
  <connectionreferences>
    <connectionreference connectionreferencelogicalname="crb50_sharedoffice365_abc12">
      <connectionreferencedisplayname>Office 365 Outlook</connectionreferencedisplayname>
      <connectorid>/providers/Microsoft.PowerApps/apis/shared_office365</connectorid>
      <iscustomizable>1</iscustomizable>
      <promptingbehavior>0</promptingbehavior>
      <statecode>0</statecode>
      <statuscode>1</statuscode>
    </connectionreference>
    <!-- More connection references... -->
  </connectionreferences>
  <Languages>
    <Language>1033</Language>
  </Languages>
</ImportExportXml>
```

**⚠️ CRITICAL: StateCode and StatusCode for Workflows**

| StateCode | StatusCode | Meaning | When to use |
|-----------|------------|---------|-------------|
| `0` | `1` | **Draft** | ✅ Always use this for imports |
| `1` | `2` | **Activated** | ❌ Causes "published update" errors |

**Always set workflows to Draft (0/1).** You activate them manually after import.

**JsonFileName must match the actual file** in the `Workflows/` folder, including GUID case.

### 3.3 [Content_Types].xml

Maps file paths to content types. Every extensionless `data` file needs an explicit `<Override>` entry.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">
  <Default Extension="xml" ContentType="application/octet-stream" />
  <Default Extension="json" ContentType="application/octet-stream" />
  <Default Extension="docx" ContentType="application/octet-stream" />
  <!-- One Override per extensionless 'data' file -->
  <Override PartName="/botcomponents/crb50_myBot.gpt.default/data"
            ContentType="application/octet-stream" />
  <Override PartName="/botcomponents/crb50_myBot.topic.ConversationStart/data"
            ContentType="application/octet-stream" />
  <!-- ... one per botcomponent that has a 'data' file ... -->
</Types>
```

**Rules:**

- `<Default Extension="...">` covers all files with that extension (xml, json, docx).
- Extensionless files (the `data` files) MUST have individual `<Override PartName="...">` entries.
- `PartName` paths use forward slashes and start with `/`.
- Missing an Override for a `data` file = that component gets silently ignored on import.

### 3.4 bot.xml

Located at `bots/{prefix}_{botName}/bot.xml`. Defines the agent entity.

```xml
<bot schemaname="crb50_myBot">
  <authenticationmode>2</authenticationmode>
  <authenticationtrigger>1</authenticationtrigger>
  <iconbase64>iVBORw0KGgo...base64 PNG...</iconbase64>
  <iscustomizable>0</iscustomizable>
  <language>1033</language>
  <name>My Agent Display Name</name>
  <description>A description of what this agent does.</description>
  <runtimeprovider>0</runtimeprovider>
  <synchronizationstatus>{ ... JSON blob ... }</synchronizationstatus>
  <template>default-2.1.0</template>
  <timezoneruleversionnumber>4</timezoneruleversionnumber>
</bot>
```

**Key fields:**

| Field | Value | Notes |
|-------|-------|-------|
| `schemaname` | `{prefix}_{botName}` | Must match folder name, all component references |
| `authenticationmode` | `2` | Integrated authentication |
| `language` | `1033` | English (US). Other: 1036=French, 1031=German |
| `name` | Display name | What users see in Copilot Studio |
| `iconbase64` | Base64 PNG | The agent's icon. Can copy from an existing solution. |
| `synchronizationstatus` | JSON | Copy from an existing exported bot. Contains provisioning state. |

### 3.5 configuration.json

Located at `bots/{prefix}_{botName}/configuration.json`. AI and behavior settings.

```json
{
  "$kind": "BotConfiguration",
  "settings": {
    "GenerativeActionsEnabled": true
  },
  "gPTSettings": {
    "$kind": "GPTSettings",
    "defaultSchemaName": "crb50_myBot.gpt.default"
  },
  "aISettings": {
    "$kind": "AISettings",
    "useModelKnowledge": false,
    "isFileAnalysisEnabled": false,
    "isSemanticSearchEnabled": true,
    "contentModeration": "Medium",
    "optInUseLatestModels": true
  },
  "recognizer": {
    "$kind": "GenerativeAIRecognizer"
  }
}
```

**Settings explained:**

| Setting | Purpose |
|---------|---------|
| `GenerativeActionsEnabled` | Allow agent to invoke Power Automate actions autonomously |
| `defaultSchemaName` | Points to the GPT instructions component. Must match exactly. |
| `useModelKnowledge` | `false` = only use your knowledge sources, not general LLM knowledge |
| `isSemanticSearchEnabled` | `true` = enable RAG over uploaded knowledge documents |
| `optInUseLatestModels` | `true` = use the latest GPT model available |
| `contentModeration` | `"Medium"` is default. Options: `"Low"`, `"Medium"`, `"High"` |

### 3.6 GPT System Instructions

**botcomponent.xml** (`componenttype` = `15`):

```xml
<botcomponent schemaname="crb50_myBot.gpt.default">
  <componenttype>15</componenttype>
  <description>What this agent does (shows in Copilot Studio UI).</description>
  <iscustomizable>0</iscustomizable>
  <name>My Agent Name</name>
  <parentbotid>
    <schemaname>crb50_myBot</schemaname>
  </parentbotid>
  <statecode>0</statecode>
  <statuscode>1</statuscode>
</botcomponent>
```

**data** (YAML, no file extension):

```yaml
kind: GptComponentMetadata
instructions: |-
  You are [Agent Name]. Your mission is [description].

  Today's date is {Today()}.

  ## SECTION 1
  - Instruction 1
  - Instruction 2

  ## SECTION 2
  ...
```

This is where all your agent's behavior, persona, constraints, and processing logic live. The `instructions` field is a YAML multi-line string (using `|-` for block scalar, strip trailing newline).

**Power Fx expressions** like `{Today()}` work inside the instructions.

### 3.7 Topics

Each topic has a `botcomponent.xml` + `data` file pair.

**botcomponent.xml** (`componenttype` = `9`):

```xml
<botcomponent schemaname="crb50_myBot.topic.ConversationStart">
  <componenttype>9</componenttype>
  <description>System topic description.</description>
  <iscustomizable>0</iscustomizable>
  <name>Conversation Start</name>
  <parentbotid>
    <schemaname>crb50_myBot</schemaname>
  </parentbotid>
  <statecode>0</statecode>
  <statuscode>1</statuscode>
</botcomponent>
```

**data** (YAML):

```yaml
kind: AdaptiveDialog
beginDialog:
  kind: OnConversationStart
  id: main
  actions:
    - kind: SendActivity
      id: sendMessage_M0LuhV
      activity:
        text:
          - "Hello! I'm {System.Bot.Name}. How can I help?"
        speak:
          - "Welcome. How can I help?"
```

**Standard system topics** (all should be included):

| Topic | Purpose |
|-------|---------|
| `ConversationStart` | First message when conversation begins |
| `EndofConversation` | Cleanup when conversation ends |
| `Escalate` | Hand off to a human agent |
| `Fallback` | When no topic matches |
| `Goodbye` | User says goodbye |
| `Greeting` | User says hello |
| `MultipleTopicsMatched` | Disambiguation |
| `OnError` | Error handling |
| `ResetConversation` | User wants to start over |
| `Search` | Generative answers / knowledge search |
| `Signin` | Authentication flow |
| `StartOver` | Restart |
| `ThankYou` | User says thanks |

**Pro tip:** Export any basic Copilot Studio agent to get the standard topic `data` files. They contain complex YAML you don't want to write by hand.

### 3.8 Actions (Flow-Linked Bot Components)

Two types:

**Type A: Agent-callable action** (`componenttype` = `9`) — the agent can invoke this flow:

```xml
<botcomponent schemaname="crb50_myBot.component.PostResults">
  <componenttype>9</componenttype>
  <iscustomizable>0</iscustomizable>
  <name>Post Results to Teams</name>
  <parentbotid>
    <schemaname>crb50_myBot</schemaname>
  </parentbotid>
  <statecode>0</statecode>
  <statuscode>1</statuscode>
</botcomponent>
```

```yaml
kind: TaskDialog
modelDisplayName: Post Results
action:
  kind: InvokeFlowTaskAction
  flowId: aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

outputMode: All
```

**Type B: Autonomous trigger** (`componenttype` = `17`) — external event triggers the agent:

```xml
<botcomponent schemaname="crb50_myBot.component.EmailTrigger_Ns_SomeHash">
  <componenttype>17</componenttype>
  <description>Triggers agent when a new email arrives.</description>
  <iconurl>https://...office365/icon.png</iconurl>
  <iscustomizable>0</iscustomizable>
  <name>When a new email arrives</name>
  <parentbotid>
    <schemaname>crb50_myBot</schemaname>
  </parentbotid>
  <statecode>0</statecode>
  <statuscode>1</statuscode>
</botcomponent>
```

```yaml
kind: ExternalTriggerConfiguration
externalTriggerSource:
  kind: WorkflowExternalTrigger
  flowId: ffffffff-gggg-hhhh-iiii-jjjjjjjjjjjj

extensionData:
  flowName: some-internal-flow-guid
  flowUrl: /providers/Microsoft.ProcessSimple/environments/{env-id}/flows/{flow-guid}
  triggerConnectionType: Office 365 Outlook
```

### 3.9 Workflows (Power Automate Flow JSON)

Located at `Workflows/{FlowName}-{GUID_UPPERCASE}.json`. This is standard Logic Apps workflow definition JSON.

```json
{
  "properties": {
    "connectionReferences": {
      "shared_office365": {
        "runtimeSource": "embedded",
        "connection": {
          "connectionReferenceLogicalName": "crb50_sharedoffice365_abc12"
        },
        "api": {
          "name": "shared_office365"
        }
      }
    },
    "definition": {
      "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
      "contentVersion": "1.0.0.0",
      "parameters": {
        "$connections": { "defaultValue": {}, "type": "Object" },
        "$authentication": { "defaultValue": {}, "type": "SecureObject" }
      },
      "triggers": {
        "When_a_new_email_arrives_(V3)": {
          "type": "OpenApiConnectionNotification",
          "inputs": {
            "host": {
              "connectionName": "shared_office365",
              "operationId": "OnNewEmailV3",
              "apiId": "/providers/Microsoft.PowerApps/apis/shared_office365"
            },
            "parameters": {
              "subjectFilter": "Intake",
              "includeAttachments": true
            }
          }
        }
      },
      "actions": { ... }
    }
  },
  "schemaVersion": "1.0.0.0"
}
```

**Key points:**

- `connectionReferenceLogicalName` must match an entry in `customizations.xml > connectionreferences`.
- The file must be named `{DescriptiveName}-{GUID_UPPERCASE}.json`.
- The GUID in the filename must match the `WorkflowId` in customizations.xml.
- Flow definitions follow the [Logic Apps schema](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-workflow-definition-language).

### 3.10 Assets/botcomponent_workflowset.xml

Links bot action components to their associated workflows. **Required for every flow ↔ bot component pairing.**

```xml
<botcomponent_workflowset>
  <botcomponent_workflow
      botcomponentid.schemaname="crb50_myBot.component.PostResults"
      workflowid.workflowid="aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee">
    <iscustomizable>1</iscustomizable>
  </botcomponent_workflow>
  <botcomponent_workflow
      botcomponentid.schemaname="crb50_myBot.component.EmailTrigger_Ns_SomeHash"
      workflowid.workflowid="ffffffff-gggg-hhhh-iiii-jjjjjjjjjjjj">
    <iscustomizable>1</iscustomizable>
  </botcomponent_workflow>
</botcomponent_workflowset>
```

### 3.11 Connection References

Defined in `customizations.xml`. Each connector used by your flows needs a connection reference.

**Common connectors:**

| Connector | connectorid |
|-----------|-------------|
| Office 365 Outlook | `/providers/Microsoft.PowerApps/apis/shared_office365` |
| SharePoint | `/providers/Microsoft.PowerApps/apis/shared_sharepointonline` |
| Microsoft Teams | `/providers/Microsoft.PowerApps/apis/shared_teams` |
| Word Online (Business) | `/providers/Microsoft.PowerApps/apis/shared_wordonlinebusiness` |
| Copilot Studio | `/providers/Microsoft.PowerApps/apis/shared_microsoftcopilotstudio` |

The `connectionreferencelogicalname` must be unique and follow the pattern `{prefix}_shared{connectorshortname}_{5char_hash}`.

---

## 4. The GUID System

This is where most hand-authored solutions break. Every Power Automate flow has ONE GUID that appears in **six** places:

```
Flow GUID: aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
                │
                ├─→ solution.xml
                │     <RootComponent type="29" id="{aaaa...}" />
                │
                ├─→ customizations.xml
                │     <Workflow WorkflowId="{aaaa...}">
                │       <JsonFileName>/Workflows/MyFlow-AAAA....json</JsonFileName>
                │
                ├─→ Workflows/MyFlow-AAAA...-BBBB-CCCC-DDDD-EEEE....json
                │     (the filename itself contains the uppercase GUID)
                │
                ├─→ botcomponents/.../data
                │     flowId: aaaa...-bbbb-cccc-dddd-eeee...
                │
                └─→ Assets/botcomponent_workflowset.xml
                      workflowid.workflowid="aaaa...-bbbb-cccc-dddd-eeee..."
```

### Case Convention

| Location | Case |
|----------|------|
| solution.xml `id="{...}"` | lowercase |
| customizations.xml `WorkflowId="{...}"` | lowercase |
| customizations.xml `<JsonFileName>` | UPPERCASE (in filename) |
| Workflow JSON filename | UPPERCASE |
| botcomponent data `flowId:` | lowercase |
| workflowset.xml `workflowid.workflowid=` | lowercase |

### Generating GUIDs

```powershell
# PowerShell
[guid]::NewGuid().ToString()
# Output: 9a84b96e-8e13-462e-9d0c-04d065f09fa7

# For uppercase (filenames):
[guid]::NewGuid().ToString().ToUpper()
# Output: 9A84B96E-8E13-462E-9D0C-04D065F09FA7
```

```python
# Python
import uuid
str(uuid.uuid4())
```

---

## 5. Step-by-Step: Building a Solution from Zero

### Step 1: Plan your components

Decide:
- Solution name and unique name
- Bot name and schema name
- How many Power Automate flows and their purposes
- What connectors you need

### Step 2: Generate GUIDs

Generate one GUID per flow:

```powershell
$flow1Guid = [guid]::NewGuid().ToString()
$flow2Guid = [guid]::NewGuid().ToString()
```

### Step 3: Create the folder structure

```powershell
$root = "MySolution"
New-Item -ItemType Directory -Path @(
    "$root/Assets",
    "$root/bots/crb50_myBot",
    "$root/botcomponents/crb50_myBot.gpt.default",
    "$root/botcomponents/crb50_myBot.topic.ConversationStart",
    # ... all topics ...
    "$root/botcomponents/crb50_myBot.component.MyAction",
    "$root/Workflows"
) -Force
```

### Step 4: Write each file

Follow the templates in [Section 3](#3-file-by-file-reference), replacing all placeholders.

### Step 5: Cross-reference check

Before zipping, verify:

```powershell
# Check that no GUID mismatches exist
$guid = "your-flow-guid"
Get-ChildItem -Recurse -File | ForEach-Object {
    $content = Get-Content $_.FullName -Raw -ErrorAction SilentlyContinue
    if ($content -imatch $guid) { Write-Output $_.Name }
}
# Should appear in: solution.xml, customizations.xml, a data file,
#                    botcomponent_workflowset.xml, and the JSON filename
```

### Step 6: Package and import

See [Section 6](#6-packaging-the-zip).

---

## 6. Packaging the Zip

### PowerShell

```powershell
$sourceDir = "C:\path\to\MySolution"
$zipPath   = "C:\path\to\MySolution_1_0_0_1.zip"

# Remove old zip if exists
if (Test-Path $zipPath) { Remove-Item $zipPath -Force }

# Create zip from folder contents (NOT the folder itself)
Compress-Archive -Path "$sourceDir\*" -DestinationPath $zipPath -Force

# Verify
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::OpenRead($zipPath)
$zip.Entries | ForEach-Object { $_.FullName }
$zip.Dispose()
```

**⚠️ Important:** The zip must contain the files at the root level (`solution.xml`, `customizations.xml`, `[Content_Types].xml` at the top), NOT inside a wrapper folder.

**Correct:**
```
MySolution.zip
  ├── solution.xml        ← at root
  ├── customizations.xml
  └── ...
```

**Wrong:**
```
MySolution.zip
  └── MySolution/         ← extra wrapper = IMPORT FAILS
        ├── solution.xml
        └── ...
```

---

## 7. Import Pitfalls and How to Fix Them

### Pitfall 1: "Published update of publishable component in an unmodified active context"

**Cause:** Workflow `StateCode=1` / `StatusCode=2` (Activated) in `customizations.xml`, or a previous failed import left orphaned active components.

**Fix:**
1. Set `<StateCode>0</StateCode>` and `<StatusCode>1</StatusCode>` for ALL workflows.
2. If still failing: delete the solution from the target environment, then delete any orphaned flows from Power Automate, then re-import.

### Pitfall 2: "Solution was exported from a [Full] environment"

**Cause:** The original solution was created in a Developer/Sandbox environment with full Dataverse. Your target is a "Standard" environment.

**Fix:** Import into a **Developer** or **Sandbox** environment. Create one free at the [Power Platform admin center](https://admin.powerplatform.microsoft.com).

### Pitfall 3: GUID collision with existing solution

**Cause:** Two solutions sharing the same workflow GUIDs or bot schema name.

**Fix:** Generate completely new GUIDs and rename the bot schema. See [Section 9](#9-making-two-solutions-coexist).

### Pitfall 4: Components silently missing after import

**Cause:** Missing `<Override PartName>` entry in `[Content_Types].xml` for a `data` file.

**Fix:** Add an Override for every extensionless file.

### Pitfall 5: Flow shows "invalid connection" after import

**Cause:** `connectionReferenceLogicalName` in the flow JSON doesn't match any entry in `customizations.xml`.

**Fix:** Ensure exact match between `connectionreferences > connectionreferencelogicalname` in customizations.xml and `connectionReferenceLogicalName` in each Workflow JSON.

### Pitfall 6: Agent doesn't respond with system instructions

**Cause:** `defaultSchemaName` in `configuration.json` doesn't match the GPT component's schema name.

**Fix:** Ensure `configuration.json > gPTSettings.defaultSchemaName` = `"{prefix}_{botName}.gpt.default"` and that folder/component exists.

---

## 8. Modifying an Existing Solution Zip

### Extract

```powershell
$zipPath = "C:\path\to\ExistingSolution.zip"
$extractDir = "C:\path\to\_extracted"
Expand-Archive -Path $zipPath -DestinationPath $extractDir -Force
```

### Edit files

Use any text editor. The files are plain XML, JSON, and YAML.

### Verify no broken references

```powershell
# Search for the old value you replaced
Get-ChildItem $extractDir -Recurse -File | ForEach-Object {
    $c = Get-Content $_.FullName -Raw -ErrorAction SilentlyContinue
    if ($c -match 'OLD_VALUE_HERE') { Write-Output "FOUND in: $($_.Name)" }
}
```

### Repackage

```powershell
Compress-Archive -Path "$extractDir\*" -DestinationPath $newZipPath -Force
```

---

## 9. Making Two Solutions Coexist

If you're cloning/forking a solution to run alongside the original, you MUST change these identifiers:

### What Must Be Unique

| Identifier | Where it appears |
|------------|-----------------|
| `UniqueName` in solution.xml | Solution manifest |
| Bot schema name (`{prefix}_{botName}`) | Everywhere — bot.xml, configuration.json, all botcomponent.xml files, folder names, [Content_Types].xml |
| Every workflow GUID | 6 places per flow (see Section 4) |
| Connection reference logical names | customizations.xml + flow JSONs |

### Systematic Replacement Script

```powershell
$extractDir = "C:\path\to\_extracted"
$oldBot = "crb50_originalBot"
$newBot = "crb50_newBot"

# Step 1: Replace bot schema name in all file CONTENTS
Get-ChildItem $extractDir -Recurse -File | ForEach-Object {
    $content = [System.IO.File]::ReadAllText($_.FullName)
    $updated = $content -replace [regex]::Escape($oldBot), $newBot
    if ($updated -ne $content) {
        [System.IO.File]::WriteAllText($_.FullName, $updated)
        Write-Output "Updated contents: $($_.Name)"
    }
}

# Step 2: Replace workflow GUIDs (repeat per flow)
$oldGuid = "old-guid-here"
$newGuid = [guid]::NewGuid().ToString()
Get-ChildItem $extractDir -Recurse -File | ForEach-Object {
    $content = [System.IO.File]::ReadAllText($_.FullName)
    $updated = $content -ireplace [regex]::Escape($oldGuid), $newGuid
    # Also handle uppercase in filenames referenced in XML
    $updated = $updated -ireplace [regex]::Escape($oldGuid.ToUpper()), $newGuid.ToUpper()
    if ($updated -ne $content) {
        [System.IO.File]::WriteAllText($_.FullName, $updated)
    }
}

# Step 3: Rename Workflow JSON files
Rename-Item "Workflows/OldFlow-$($oldGuid.ToUpper()).json" `
            "OldFlow-$($newGuid.ToUpper()).json"

# Step 4: Rename bot folder and botcomponent folders
Rename-Item "bots/$oldBot" $newBot
Get-ChildItem "botcomponents" -Directory | Where-Object {
    $_.Name -match [regex]::Escape($oldBot)
} | ForEach-Object {
    Rename-Item $_.FullName ($_.Name -replace [regex]::Escape($oldBot), $newBot)
}

# Step 5: Verify nothing old remains
$found = $false
Get-ChildItem $extractDir -Recurse | ForEach-Object {
    if ($_.Name -imatch [regex]::Escape($oldBot) -or
        $_.Name -imatch [regex]::Escape($oldGuid)) {
        Write-Output "OLD NAME: $($_.Name)"; $found = $true
    }
    if (-not $_.PSIsContainer) {
        $c = Get-Content $_.FullName -Raw -ErrorAction SilentlyContinue
        if ($c -imatch [regex]::Escape($oldBot)) {
            Write-Output "OLD CONTENT in: $($_.Name)"; $found = $true
        }
    }
}
if (-not $found) { Write-Output "ALL CLEAN" }
```

---

## 10. Quick-Reference Cheat Sheet

### Component Type Codes (botcomponent.xml)

| componenttype | Meaning |
|---------------|---------|
| `9` | Topic or callable action |
| `15` | GPT instructions (system prompt) |
| `17` | Autonomous trigger (external event) |
| `14` | Knowledge source (document reference) |

### Workflow States

| StateCode | StatusCode | State |
|-----------|-----------|-------|
| `0` | `1` | Draft ✅ |
| `1` | `2` | Activated ⚠️ |

### File Format Summary

| File | Format | Has Extension? |
|------|--------|----------------|
| solution.xml | XML | Yes |
| customizations.xml | XML | Yes |
| [Content_Types].xml | XML | Yes |
| bot.xml | XML | Yes |
| configuration.json | JSON | Yes |
| botcomponent.xml | XML | Yes |
| data (instructions, topics, actions) | YAML | **No** |
| Workflow JSONs | JSON | Yes |
| botcomponent_workflowset.xml | XML | Yes |

### Naming Conventions

```
Solution unique name:  PascalCaseNoSpaces
Bot schema name:       {prefix}_{camelCaseName}
Bot component schema:  {prefix}_{camelCaseName}.{type}.{Name}
Workflow filename:     {DescriptiveName}-{GUID_UPPERCASE}.json
Connection ref name:   {prefix}_shared{connector}_{5hexchars}
```

### Minimum Viable Agent Solution (No Flows)

If you just want an agent with system instructions and no Power Automate flows:

```
MinimalAgent.zip
├── [Content_Types].xml
├── solution.xml            (no RootComponents)
├── customizations.xml      (no Workflows, no connectionreferences)
├── bots/{prefix}_{bot}/
│   ├── bot.xml
│   └── configuration.json
└── botcomponents/
    ├── {prefix}_{bot}.gpt.default/
    │   ├── botcomponent.xml
    │   └── data
    └── {prefix}_{bot}.topic.ConversationStart/
        ├── botcomponent.xml
        └── data
```

---

## Appendix: Environment Requirements

| Environment Type | Copilot Studio agents? | Power Automate flows? | Recommended? |
|-----------------|----------------------|----------------------|-------------|
| Default | Limited | Yes | ❌ |
| Standard | Limited | Yes | ⚠️ |
| Developer | Full | Full | ✅ |
| Sandbox | Full | Full | ✅ |
| Production | Full | Full | ✅ (with caution) |

Create a free Developer environment: [Power Platform Admin Center](https://admin.powerplatform.microsoft.com) → Environments → + New → Developer.

---

*This guide was written based on hands-on experience building and debugging a Copilot Studio agent solution zip for Power Platform. Last verified: February 2026.*
