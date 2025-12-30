# HA Boss Bridge

**Lightweight Home Assistant custom integration that exposes full automation, scene, and script configurations via REST API.**

[![HACS](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/custom-components/hacs)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Installation](#installation)
  - [Via HACS (Recommended)](#via-hacs-recommended)
  - [Manual Installation](#manual-installation)
- [Configuration](#configuration)
  - [UI Configuration](#ui-configuration-recommended)
  - [YAML Configuration](#yaml-configuration-legacy)
- [API Reference](#api-reference)
  - [Authentication](#authentication)
  - [Endpoints](#endpoints)
  - [Response Format](#response-format)
- [Integration with HA Boss](#integration-with-ha-boss)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Version History](#version-history)

---

## Overview

HA Boss Bridge is a custom Home Assistant integration that fills a critical gap in Home Assistant's API by exposing the **full configuration** of automations, scenes, and scripts.

**Repository:** https://github.com/jasonthagerty/ha-boss-bridge

**Primary Use Case:** Enable [HA Boss](https://github.com/jasonthagerty/ha_boss) to auto-discover which entities are actually used in your automations, enabling intelligent monitoring and healing.

---

## The Problem

Home Assistant's standard `/api/states` endpoint only returns **metadata** about automations:

```json
{
  "entity_id": "automation.bedroom_lights",
  "state": "on",
  "attributes": {
    "id": "1234567890",
    "mode": "single",
    "last_triggered": "2025-12-30T10:00:00+00:00"
  }
}
```

**Missing:** The actual `trigger`, `condition`, and `action` configurations that define what the automation does and which entities it uses.

**Why This Matters:**
- Can't discover which entities are used in automations
- Can't analyze automation logic or complexity
- Can't generate documentation from automation configs
- Can't optimize or find unused entities

---

## The Solution

HA Boss Bridge accesses Home Assistant's internal automation registry and exposes three REST API endpoints with **complete configuration details**:

```
GET /api/ha_boss_bridge/automations  → Full automation configs
GET /api/ha_boss_bridge/scenes       → Scene entity lists
GET /api/ha_boss_bridge/scripts      → Script sequences
```

**Example Response:**

```json
{
  "automations": [
    {
      "entity_id": "automation.bedroom_lights",
      "friendly_name": "Bedroom Lights",
      "state": "on",
      "mode": "single",
      "trigger": [
        {
          "platform": "state",
          "entity_id": "binary_sensor.bedroom_motion",
          "to": "on"
        }
      ],
      "condition": [
        {
          "condition": "sun",
          "after": "sunset"
        }
      ],
      "action": [
        {
          "service": "light.turn_on",
          "target": {
            "entity_id": "light.bedroom"
          },
          "data": {
            "brightness": 255
          }
        }
      ],
      "last_triggered": "2025-12-30T10:00:00+00:00"
    }
  ],
  "bridge_version": "1.1.0",
  "instance_id": "my-home",
  "count": 1
}
```

---

## Installation

### Via HACS (Recommended)

1. **Open HACS** in Home Assistant
2. Navigate to **Integrations**
3. Click the **three dots menu (⋮)** → **Custom repositories**
4. Add repository URL: `https://github.com/jasonthagerty/ha-boss-bridge`
5. Select category: **Integration**
6. Click **Install**
7. **Restart Home Assistant**
8. Navigate to **Settings** → **Devices & Services** → **Add Integration**
9. Search for **"HA Boss Bridge"**
10. Click to add (no configuration needed!)

### Manual Installation

1. Download the [latest release](https://github.com/jasonthagerty/ha-boss-bridge/releases)
2. Extract the `ha_boss_bridge` folder to your Home Assistant `config/custom_components/` directory
3. Directory structure should be:
   ```
   config/
   └── custom_components/
       └── ha_boss_bridge/
           ├── __init__.py
           ├── api.py
           ├── config_flow.py
           ├── const.py
           ├── manifest.json
           ├── strings.json
           ├── icon.svg
           └── translations/
               └── en.json
   ```
4. **Restart Home Assistant**
5. Navigate to **Settings** → **Devices & Services** → **Add Integration**
6. Search for **"HA Boss Bridge"** and click to add

---

## Configuration

### UI Configuration (Recommended)

**Version:** 1.1.0+

After installation, add the integration via the Home Assistant UI:

1. Navigate to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for **"HA Boss Bridge"**
4. Click to add
5. Click **Submit** (no configuration needed!)
6. API endpoints are immediately available

**Benefits:**
- ✅ No manual YAML editing required
- ✅ Prevents duplicate instances
- ✅ Clean UI presentation
- ✅ Custom bridge icon

### YAML Configuration (Legacy)

**Version:** 1.0.0+

For backward compatibility, you can configure via `configuration.yaml`:

```yaml
# configuration.yaml
ha_boss_bridge:
```

Then restart Home Assistant. The integration supports both configuration methods simultaneously.

---

## API Reference

### Authentication

All endpoints require **Home Assistant Bearer token authentication** and **admin access**.

**Creating a Long-Lived Access Token:**

1. Navigate to your HA profile: `http://your-ha-url:8123/profile`
2. Scroll to **"Long-Lived Access Tokens"**
3. Click **"Create Token"**
4. Give it a name (e.g., "HA Boss")
5. **Copy the token immediately** (cannot be retrieved later)
6. Store securely in your `.env` file or secrets manager

**Using the Token:**

```bash
curl -H "Authorization: Bearer YOUR_LONG_LIVED_TOKEN" \
     http://homeassistant.local:8123/api/ha_boss_bridge/automations
```

**Security Requirements:**
- ✅ Valid Bearer token (same as `/api/states`)
- ✅ User must have **admin privileges**
- ❌ Non-admin users receive `403 Forbidden`

### Endpoints

#### GET /api/ha_boss_bridge/automations

Returns full automation configurations including triggers, conditions, and actions.

**Response Fields:**
- `automations` (array): List of automation objects
  - `entity_id` (string): Automation entity ID
  - `friendly_name` (string): Display name
  - `state` (string): Current state (`on` or `off`)
  - `mode` (string): Execution mode (`single`, `parallel`, `queued`, `restart`)
  - `trigger` (array): Full trigger configuration
  - `condition` (array): Full condition configuration
  - `action` (array): Full action sequence
  - `last_triggered` (string|null): ISO 8601 timestamp of last execution
- `bridge_version` (string): HA Boss Bridge version
- `instance_id` (string): Home Assistant instance identifier
- `count` (integer): Number of automations returned

#### GET /api/ha_boss_bridge/scenes

Returns scene configurations with entity lists.

**Response Fields:**
- `scenes` (array): List of scene objects
  - `entity_id` (string): Scene entity ID
  - `friendly_name` (string): Display name
  - `entities` (array): List of entities controlled by the scene

#### GET /api/ha_boss_bridge/scripts

Returns script configurations with action sequences.

**Response Fields:**
- `scripts` (array): List of script objects
  - `entity_id` (string): Script entity ID
  - `friendly_name` (string): Display name
  - `sequence` (array): Full action sequence
  - `mode` (string): Execution mode
  - `fields` (object): Input parameters

### Response Format

All endpoints return JSON with consistent structure:

**Success Response (200 OK):**
```json
{
  "automations|scenes|scripts": [...],
  "bridge_version": "1.1.0",
  "instance_id": "my-home",
  "count": 42
}
```

**Unauthorized (401):**
```json
{
  "error": "Unauthorized"
}
```

**Forbidden (403):**
```json
{
  "error": "Unauthorized - admin access required"
}
```

**Error (500):**
```json
{
  "error": "Failed to retrieve automations",
  "details": "error message"
}
```

---

## Integration with HA Boss

HA Boss Bridge is designed to work seamlessly with [HA Boss](../), the AI-powered Home Assistant monitoring and automation service.

### How HA Boss Uses the Bridge

**Phase 1: Bridge Detection**
```python
# HA Boss auto-detects bridge availability
bridge_available = await bridge_client.is_available()
```

**Phase 2: Configuration Fetch**
```python
if bridge_available:
    # Get full automation configs
    automations = await bridge_client.get_automations()
else:
    # Fallback to /api/states (degraded mode)
    automations = await ha_client.get_states("automation.*")
```

**Phase 3: Entity Extraction**
```python
# Extract all entities used in automations
entities = entity_extractor.extract_from_configs(automations)
# Store in database for monitoring
await db.store_automation_entities(entities)
```

### Benefits for HA Boss Users

- ✅ **Auto-Discovery:** HA Boss automatically discovers which entities are used in automations
- ✅ **Intelligent Monitoring:** Focus monitoring on entities that actually matter
- ✅ **Graceful Degradation:** Works without bridge, just with limited data
- ✅ **Multi-Instance Support:** Each HA instance can have its own bridge

### Setup Instructions

1. **Install HA Boss Bridge** on your Home Assistant instance (see [Installation](#installation))
2. **Configure HA Boss** with your HA instance URL and token (see [HA Boss Configuration](Configuration))
3. **Run Auto-Discovery:**
   ```bash
   haboss discover --full
   ```
4. HA Boss will automatically detect the bridge and use it for enhanced discovery

---

## Security

HA Boss Bridge implements a **defense-in-depth security model** with three layers:

### Layer 1: Home Assistant Authentication

```python
requires_auth = True  # Bearer token required
```

All endpoints require valid Home Assistant authentication tokens (same as `/api/states`).

### Layer 2: Admin-Only Access

```python
if not request["hass_user"].is_admin:
    return self.json({"error": "Unauthorized"}, status_code=403)
```

Only users with **admin privileges** can access the bridge endpoints. Non-admin users receive `403 Forbidden`.

### Layer 3: Read-Only Endpoints

- ✅ Only **GET** methods exposed
- ❌ No POST/PUT/DELETE operations
- ❌ Cannot modify automations
- ❌ Cannot execute services

### Security Best Practices

**For Users:**
- ✅ Treat access tokens like passwords
- ✅ Use long-lived tokens with descriptive names
- ✅ Rotate tokens periodically
- ✅ Never commit tokens to version control
- ✅ Store tokens in environment variables or secrets managers

**For Developers:**
- ✅ All access attempts are logged
- ✅ Unauthorized attempts trigger warnings
- ✅ No sensitive data exposed in error messages
- ✅ Integration follows HA security best practices

### Audit Logging

All API access is logged to Home Assistant logs:

```
[homeassistant.components.ha_boss_bridge.api] INFO: Automations API accessed by admin@example.com
[homeassistant.components.ha_boss_bridge.api] WARNING: Unauthorized access attempt to automations API from user@example.com
```

**Monitoring Access:**
```bash
# View access logs
cat /config/home-assistant.log | grep ha_boss_bridge
```

---

## Troubleshooting

### Issue: API Returns Empty Array

**Symptom:**
```json
{
  "automations": [],
  "count": 0
}
```

**Possible Causes:**
1. **No automations exist** in Home Assistant
2. **Automations loaded via packages** that haven't initialized
3. **Integration restarted** before automation component loaded

**Solutions:**
1. Verify automations exist: **Settings** → **Automations & Scenes**
2. Reload automations: **Developer Tools** → **YAML** → **Automations**
3. Restart Home Assistant completely
4. Check logs for errors: `grep ha_boss_bridge home-assistant.log`

### Issue: 401 Unauthorized

**Symptom:**
```bash
curl http://ha:8123/api/ha_boss_bridge/automations
# Returns: 401 Unauthorized
```

**Causes:**
- Missing `Authorization` header
- Invalid or expired token

**Solution:**
```bash
# Create new long-lived token in HA profile
curl -H "Authorization: Bearer YOUR_NEW_TOKEN" \
     http://ha:8123/api/ha_boss_bridge/automations
```

### Issue: 403 Forbidden

**Symptom:**
```json
{
  "error": "Unauthorized - admin access required"
}
```

**Cause:** Token belongs to a non-admin user

**Solution:**
1. Log in as an admin user
2. Create a new long-lived token from admin account
3. Use the admin token for API requests

### Issue: Integration Not Found in UI

**Symptom:** "HA Boss Bridge" doesn't appear when searching for integrations

**Solutions:**
1. **Verify installation:**
   ```bash
   ls -la /config/custom_components/ha_boss_bridge/
   # Should show: __init__.py, api.py, manifest.json, etc.
   ```

2. **Check file permissions:**
   ```bash
   chmod -R 644 /config/custom_components/ha_boss_bridge/*.py
   chmod 755 /config/custom_components/ha_boss_bridge/
   ```

3. **Restart Home Assistant completely** (not just reload)

4. **Check logs for errors:**
   ```bash
   grep -i "ha_boss_bridge\|error" /config/home-assistant.log
   ```

5. **Verify HACS installation:**
   - HACS → Integrations → Search for "HA Boss Bridge"
   - If not found, add as custom repository

### Issue: Custom Icon Not Displaying

**Symptom:** Integration shows generic icon instead of bridge icon

**Cause:** Icon file missing or not loaded

**Solution:**
1. Verify `icon.svg` exists in integration folder
2. Clear browser cache (`Ctrl+Shift+R` or `Cmd+Shift+R`)
3. Restart Home Assistant
4. Check browser developer console for 404 errors

### Issue: YAML Configuration Not Working

**Symptom:** Adding `ha_boss_bridge:` to `configuration.yaml` doesn't enable integration

**Solution:**
1. **Check YAML syntax:**
   ```yaml
   # configuration.yaml
   ha_boss_bridge:  # Note: no spaces, just the domain name
   ```

2. **Validate configuration:**
   - **Developer Tools** → **YAML** → **Check Configuration**

3. **Restart Home Assistant** (full restart, not reload)

4. **Check for errors:**
   ```bash
   grep -i "ha_boss_bridge" /config/home-assistant.log
   ```

5. **Alternative:** Use UI configuration (v1.1.0+) instead

### Issue: HA Boss Not Detecting Bridge

**Symptom:** HA Boss logs show "Bridge not available, using fallback mode"

**Diagnosis:**
1. **Verify bridge is installed and running:**
   ```bash
   curl -H "Authorization: Bearer TOKEN" \
        http://ha:8123/api/ha_boss_bridge/automations
   # Should return JSON, not 404
   ```

2. **Check HA Boss configuration:**
   ```yaml
   home_assistant:
     url: "http://your-ha:8123"  # Correct URL?
     token: "your-token"         # Valid admin token?
   ```

3. **Check network connectivity:**
   ```bash
   # From HA Boss container/host
   ping your-ha-hostname
   curl http://your-ha:8123/api/
   ```

**Solution:**
1. Ensure HA Boss can reach HA instance
2. Verify token has admin privileges
3. Check HA Boss logs for detailed error messages
4. Restart HA Boss service

### Getting Help

If issues persist:

1. **Check Logs:**
   - Home Assistant: `/config/home-assistant.log`
   - HA Boss: `docker logs ha-boss` or `haboss logs`

2. **Create GitHub Issue:**
   - **Bridge Issues:** https://github.com/jasonthagerty/ha-boss-bridge/issues
   - **HA Boss Issues:** https://github.com/jasonthagerty/ha_boss/issues

3. **Include:**
   - HA Boss Bridge version
   - Home Assistant version
   - Installation method (HACS/manual)
   - Configuration method (UI/YAML)
   - Relevant log excerpts
   - Steps to reproduce

---

## Version History

### v1.1.0 (2025-12-30)

**Features:**
- ✅ UI-based configuration flow (`config_flow.py`)
- ✅ Custom bridge icon (SVG)
- ✅ Backward compatible with YAML configuration
- ✅ Prevents duplicate instances via UI

**Changes:**
- Added `config_flow: true` to `manifest.json`
- Created `strings.json` for UI text
- Created `translations/en.json`
- Added Material Design bridge icon

**Migration:**
- Existing YAML configurations continue to work
- Users can add via UI for cleaner setup

### v1.0.0 (2025-12-30)

**Initial Release**

**Features:**
- ✅ Three REST API endpoints (automations, scenes, scripts)
- ✅ Full trigger/condition/action configuration exposure
- ✅ Bearer token authentication
- ✅ Admin-only access control
- ✅ Read-only endpoints
- ✅ HACS compatible
- ✅ Comprehensive logging

**Files:**
- `custom_components/ha_boss_bridge/__init__.py` - Integration setup
- `custom_components/ha_boss_bridge/api.py` - REST endpoint handlers
- `custom_components/ha_boss_bridge/const.py` - Constants
- `custom_components/ha_boss_bridge/manifest.json` - Integration metadata

**Security:**
- Three-layer security model
- Audit logging for all access
- No write operations

---

## See Also

- **[HA Boss Home](../)** - Main documentation
- **[HA Boss Installation](Installation)** - Install and setup guide
- **[HA Boss Configuration](Configuration)** - Configuration reference
- **[HA Boss Auto-Discovery](Auto-Discovery)** - Entity discovery system
- **[HA Boss CLI Commands](CLI-Commands)** - Command reference

---

## Support

- **Bridge Issues:** https://github.com/jasonthagerty/ha-boss-bridge/issues
- **HA Boss Issues:** https://github.com/jasonthagerty/ha_boss/issues
- **Discussions:** https://github.com/jasonthagerty/ha_boss/discussions
- **Wiki:** https://github.com/jasonthagerty/ha_boss/wiki

---

**Last Updated:** December 30, 2025
**Bridge Version:** 1.1.0
**Status:** Production Ready ✅
