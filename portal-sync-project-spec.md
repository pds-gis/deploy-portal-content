# Portal Content Synchronization Tool - Project Specification

## Project Overview

Development of a Python tool to synchronize Portal content between two ESRI Portal environments:
- **Source (Test):** https://gistest.snoco.org/portal
- **Target (Production):** https://gis.snoco.org/portal

The tool will handle ongoing synchronization of web maps, Experience Builder applications, and dashboards, with automatic service URL transformation and dependency verification.

---

## Requirements

### Content & Scope

**Content Types to Sync:**
- Web maps
- Experience Builder applications
- Dashboards
- Potentially hosted layers

**Service Architecture:**
- Mix of hosted feature services (in Portal) and federated map/feature services (from ArcGIS Server)
- Services have identical naming on both test and production Portals
- Only REST endpoint hostnames differ between environments

**Service URL Pattern:**
- Test: `https://gistest.snoco.org/arcgis/rest/services/MyService/MapServer`
- Prod: `https://gis.snoco.org/arcgis/rest/services/MyService/MapServer`
- Pattern: Simple hostname replacement (gistest.snoco.org → gis.snoco.org)

### Sync Behavior

**Item Management:**
- Update existing items in production (overwrite)
- Items have same titles in test and production
- If item doesn't exist in prod yet, create it
- Preserve folder structure from test to prod
- User can select folder at runtime from list of folders

**Item Discovery:**
- Sync based on tags (e.g., 'SWAMP')
- Filter by specific content types (web map, experiences, dashboard, etc.)

**Mapping Strategy:**
- Maintain JSON mapping file: `{test_item_id: prod_item_id}`
- Hardcoded file path in script
- Automatically update mapping when new items are created in prod

**Service Dependency Verification:**
- Verify ALL referenced services (both hosted and federated) exist in prod
- Check before updating any items
- Abort entire sync operation if any required service is missing
- Feature layers will be published to both environments beforehand

**Error Handling:**
- If pre-flight validation fails (missing service): abort entire operation
- If individual item update fails during sync: log error and continue with remaining items

### Experience Builder Specifics

Experience Builder apps reference web maps (not services directly), so sync workflow is:
1. Sync web maps first
2. Sync Experience Builder apps (remap web map IDs from test → prod)

---

## Technical Approach

### Architecture Decision

**Format:** Standalone Python script with Typer CLI

**Rationale:**
- Deployment automation, not interactive geoprocessing → NOT a Python toolbox
- Needs to run regularly on schedule or on-demand
- Complex argument handling
- Better for CI/CD integration

**Development Workflow:**
- Prototype functions in Jupyter Notebook
- Test each piece interactively
- Transition to standalone script when complete

### Features

**CLI Arguments:**
- Tags to filter items
- Content types to sync
- Optional folder filter
- `--dry-run` flag for preview mode

**Dry-run Mode:**
- Show items found in test
- Show whether each has match in prod (existing vs. new)
- List all service dependencies
- Identify missing services in prod
- Preview folder operations
- No actual changes made

**Logging:**
- Console output
- Write to log file
- Report updates, creations, errors

---

## Workflow Outline

### Phase 1: Setup & Discovery
1. Load/create mapping file (JSON)
2. Connect to source (test) and target (prod) portals
3. Parse CLI arguments (tags, content types, optional folder filter)
4. Search source portal for items matching criteria

### Phase 2: Pre-flight Validation (Fail Fast)
For each item found:
1. Check mapping file for existing prod ID
2. If no mapping, search prod by title
3. Extract item definition/dependencies
4. Build list of all referenced services (hosted + federated)
5. **Verify ALL services exist in prod** - abort entire sync if any missing

### Phase 3: Transformation & Sync
Only if Phase 2 passes completely:
1. For each item:
   - Transform federated URLs (gistest → gis)
   - If item exists in prod: call `update()` with new definition
   - If new item: determine folder, create new item
   - Update mapping file with test_id:prod_id
   - Log error and continue if individual item fails
2. Save mapping file

### Phase 4: Reporting
- Log what was updated vs. created
- Report any warnings or issues
- Summary statistics

---

## Function Roadmap

Build functions in this order for logical progression:

### Phase 1: Core Utilities

**1. Mapping File I/O**
```python
load_mapping_file(filepath)
save_mapping_file(filepath, mapping_dict)
```
- Load/create the JSON mapping
- Handle file not existing on first run
- Return dict of `{test_id: prod_id}`

**2. URL Transformation**
```python
transform_federated_url(url, source_hostname, target_hostname)
```
- Simple string replacement for federated service URLs
- E.g., `gistest.snoco.org` → `gis.snoco.org`
- Return transformed URL

**3. Service Verification**
```python
verify_service_exists(url, gis_object)
```
- For federated: try to access REST endpoint (verify 200 response)
- For hosted: identify if hosted vs federated, then verify
- Return True/False

### Phase 2: Item Discovery & Matching

**4. Item Search**
```python
find_items_by_tag(gis, tags, item_types)
```
- Search portal by tag(s) and filter by content types
- Return list of Item objects
- Use GIS.content.search()

**5. Item Matching**
```python
find_matching_item_in_target(source_item, target_gis, mapping_dict)
```
- Check mapping file first
- If not found, search target by title
- Return target Item object or None

### Phase 3: Dependency Extraction

**6. Web Map Services**
```python
extract_services_from_webmap(webmap_item)
```
- Get web map JSON definition
- Parse `operationalLayers` for service URLs
- Return list of service URLs (both hosted and federated)

**7. Experience Builder Services**
```python
extract_services_from_experience(experience_item)
```
- Parse Experience Builder JSON structure
- Extract service dependencies
- Return list of service URLs

**8. Dashboard Services**
```python
extract_services_from_dashboard(dashboard_item)
```
- Parse Dashboard JSON structure
- Extract service dependencies
- Return list of service URLs

### Phase 4: Main Orchestration

**9. Validation**
```python
validate_all_services(item_list, source_gis, target_gis)
```
- For each item, extract its service dependencies
- Verify each service exists in target
- Collect all missing services
- Return validation result (pass/fail) and list of missing services

**10. Sync**
```python
sync_item(source_item, target_item, source_gis, target_gis, mapping_dict)
```
- Handle the actual update or creation
- Transform URLs in item definition
- Update existing or create new
- Update mapping dict
- Return success/failure

---

## Development Approach

**Current State:**
- Have basic notebook with Portal connection logic
- Can retrieve items by ID
- Ready to build out core functionality

**Next Steps:**
1. Start with mapping file I/O functions (#1)
2. Build URL transformation (#2)
3. Test with sample web map
4. Progress through remaining functions
5. Build main orchestration logic
6. Test dry-run mode
7. Transition to standalone script with Typer

**Development Style:**
- Pair programming approach
- Build functions incrementally in notebook
- Test each piece before moving to next
- Ask for guidance as needed

---

## Technical Considerations

### Content Type Handlers

Different logic needed for each content type:
- **Web Maps:** Transform `operationalLayers` JSON
- **Experience Builder:** Remap `datasources` and web map references
- **Dashboards:** Similar to Experience Builder

### Service Verification Strategy

- **Federated services:** Construct prod URL, access REST endpoint
- **Hosted services:** Search by name in prod portal
- Build verification into reusable function

### Folder Handling

- Query folders in source
- Match or create folders in target
- Preserve folder structure during item creation
- User can select specific folder at runtime

### Mapping File Management

- Read at start
- Update in-memory during sync
- Write only after successful completion (atomic operation)

---

## File Structure (Future)

```
deploy-portal-content.py
├── Argument parsing (tags, types, folders, dry-run)
├── Portal connection logic
├── Item discovery (search by tags/types)
├── Service verification functions
├── Content type handlers (web maps, apps, dashboards)
├── URL transformation utilities
├── Mapping file I/O
└── Reporting/logging

portal_mapping.json (hardcoded path)
```

---

## Current Notebook Status

**File:** `deploy-portal-content.ipynb`

**Completed:**
- Imports and setup
- Credential handling (with getpass)
- Source and target environment URLs
- GIS object connections
- Basic item retrieval by ID
- Item display with IPython

**Ready to add:**
- Core utility functions
- Service extraction logic
- Validation workflow
- Sync orchestration
