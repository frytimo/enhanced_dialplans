# Enhanced Dialplans for FusionPBX

Build, debug, and maintain dialplans faster with a visual editor that keeps XML as the single source of truth.

## Why This App

Enhanced Dialplans replaces brittle, split-brain dialplan editing with a modern workflow:

- Visual drag-and-drop editing for conditions, actions, and anti-actions.
- Live synchronization with XML so what you see is what FreeSWITCH executes.
- Rule-based linting to catch mistakes before they impact calls.
- Better maintainability for teams migrating from older dialplan workflows.

## Core Capabilities

- **Visual Dialplan Builder**: Quickly assemble nested call logic without hand-editing every line.
- **Unified XML Authority**: The XML view is authoritative and synchronized with the visual model.
- **Inline Validation**: Warnings and errors appear while editing.
- **Search and Filtering**: Find dialplans by context, name, number, or description.
- **Enable/Disable Controls**: Toggle dialplans safely during rollout and testing.
- **Extensible Lint Rules**: Load additional custom validation rules from other apps.

## Screenshots

### Dialplan List and Discovery

![Enhanced Dialplans list view](docs/images/20260609_dialplans_list.jpg)

### Visual Editor Canvas

![Enhanced Dialplans editor canvas](docs/images/20260609_editor_canvas.jpg)

### XML Editor Workflow

![Enhanced Dialplans XML editor](docs/images/20260609_xml_editor.jpg)

### Capabilities Gallery

**Mismatch Detection Alert**

![Mismatch detection](docs/images/detect_mismatch_dialplans.png)

The system detects when the visual model and XML drift out of sync and displays a warning in the Dialplan Manager. Click the notification to instantly repair and restore consistency—ensuring your live configuration always matches your intended logic.

**Drag & Drop Visual Editing**

![Drag and drop editing](docs/images/draganddrop.png)

Build complex dialplans by dragging conditions, actions, and anti-actions onto the canvas. No XML hand-editing required. The visual hierarchy mirrors FreeSWITCH's execution logic, making call flow obvious at a glance.

**Deeply Nested Structures**

![Nested structures](docs/images/nested.png)

Handle multi-level Regex conditions, nested actions, and complex routing logic. The editor scales from simple 2-node routes to enterprise-grade dialplans with dozens of nested branches—all visualized and synchronized.

**Autocomplete for Application Names**

![Autocomplete](docs/images/autocomplete.png)

When entering application names (bridge, voicemail, transfer, etc.), context-aware autocomplete suggestions appear. Reduces typos, speeds up authoring, and prevents silent failures from misspelled FreeSWITCH applications.

**Inline Validation Notices**

![Validation notice](docs/images/notice.png)

The editor displays informational messages about your configuration—like "break='never' is redundant here" or "this condition will never execute." These hints help you clean up unnecessary settings and optimize performance.

**Validation Errors**

![Validation error](docs/images/error.png)

Critical issues appear as errors (e.g., "Application is required—FreeSWITCH will skip this action"). Catch problems before save, preventing incomplete or broken configurations from reaching production.

## Quick Start

1. Open **Dialplan** in FusionPBX.
2. Select **Enhanced Dialplan Manager**.
3. Open an existing dialplan or create a new one.
4. Build logic visually, then confirm in XML view.
5. Save and test your call flow.

## How It Works: Visual ↔ XML Synchronization

Enhanced Dialplans maintains a **real-time, bidirectional sync** between the visual canvas and the XML representation. Every action you take is immediately reflected in both views.

### Example: Building a Simple Route

When you:
1. Add a **Condition** node (e.g., check if destination is 2000)
2. Add an **Action** node (e.g., bridge to an extension)
3. Add an **Anti-Action** (e.g., send to voicemail if no answer)

The XML automatically updates to reflect:

```xml
<extension name="Route to Extension 2000">
  <condition field="destination_number" expression="^2000$">
    <!-- This condition node is now in the visual tree -->
    <action application="bridge" data="user/2000@${domain}"/>
    <!-- And also in the XML as an action element -->
    <anti-action application="voicemail" data="default ${domain} 2000"/>
    <!-- Anti-action synced too -->
  </condition>
</extension>
```

Any changes you make in the **visual editor** instantly appear in the **XML view**, and vice versa. No save-then-refresh cycles needed.

### XML Comments Are Now Supported

You can now document dialplan logic directly in the XML editor using standard XML comments. These persist when you switch between visual and XML modes:

```xml
<extension name="Customer Support Route">
  <!-- This extension routes inbound calls to the customer support team -->
  <!-- Updated 2026-06-09: Added fallback to on-call rotation -->
  <condition field="destination_number" expression="^support$">
    <action application="bridge" data="group/support_agents"/>
    <!-- If all agents are busy, try the on-call number -->
    <anti-action application="bridge" data="user/oncall@${domain}"/>
  </condition>
</extension>
```

Comments are preserved in the XML and visible whenever you open the dialplan again, making it easy to:
- Document intent and business logic
- Track why certain routing decisions were made
- Leave notes for team members on complex flows
- Maintain a change history within the XML itself

### Real-Time Feedback Loop

As you edit, the system continuously:
- Validates structure and data completeness
- Displays inline warnings and errors
- Highlights mismatches between visual and XML models
- Suggests fixes based on extensible lint rules

You see problems as you build them, not after deployment.

## Install

Requires PHP 8.1+ and FusionPBX 5.4+.

```bash
cd /var/www/fusionpbx/app
git clone https://github.com/frytimo/enhanced_dialplans

cd /var/www/fusionpbx
php core/upgrade/upgrade.php --schema
php core/upgrade/upgrade.php --defaults
php core/upgrade/upgrade.php --permissions
php core/upgrade/upgrade.php --menu
```

Log out and back in so menu and permissions refresh.

## Upgrade and Migration Guide

If you are upgrading from the original FusionPBX dialplan editor:

1. Run the migration tool:

```bash
php app/enhanced_dialplans/resources/migrate_to_unified.php
```

2. Open each critical dialplan in Enhanced Dialplans and verify expected XML output.
3. Save the dialplan in the enhanced editor to finalize migration to unified XML authority.

### What Changes During Migration

- Older hybrid behavior (detail fields vs XML competing for authority) is removed.
- XML becomes the only authoritative representation after save.
- This reduces drift and makes troubleshooting more predictable.

## Permissions

- `dialplan_view`
- `dialplan_add`
- `dialplan_edit`
- `dialplan_delete`
- `dialplan_xml`

## Developer Notes

### Custom Lint Rules

Any app can contribute dialplan lint rules with this file:

- `app/<your_app>/resources/javascript/dialplan_lint_rules.js`

The loader at `app/enhanced_dialplans/dialplan_lint_rules_loader.php` discovers these files, executes each one in isolation, and merges `DialplanLintRules` into the editor.

Example rule:

```javascript
var DialplanLintRules = [
	{
		id: 'action-missing-data',
		severity: 'warning', // error | warning | info
		description: 'Action or anti-action has an application but no data',
		check: function (tree) {
			var findings = [];

			function walk(nodes) {
				if (!nodes) return;
				for (var i = 0; i < nodes.length; i++) {
					var node = nodes[i];

					if ((node.type === 'action' || node.type === 'anti-action') &&
						node.enabled !== false &&
						node.attributes &&
						node.attributes.application &&
						!node.attributes.data) {
						findings.push({
							node: node,
							message: 'Application is set but data is empty'
						});
					}

					if (node.type === 'condition' && node.children) {
						walk(node.children);
					}
				}
			}

			walk(tree.children || []);
			return findings;
		}
	}
];
```

Rule expectations:

- `check(tree)` must return an array of `{ node, message }` objects.
- Rules should be self-contained and not rely on page globals.
