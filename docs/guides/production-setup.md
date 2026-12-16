# Creating and Structuring a Production

This section describes how a developer can use the Kitsu API to create, structure, and configure a production, from initial project setup to defining assets, shots, tasks, and metadata that support pipeline tracking and automation.

## 1. Production Setup

### Creating a Project

The project is the root container for all assets, shots, tasks, and metadata.

::: code-group
```python [Python]
project = gazu.project.new_project(name="Agent 327", production_type="short", production_style="2d")
```
:::

::: tip
If your studio repeatedly creates similar projects, you can capture a
project's configuration as a [project template](/guides/project-templates)
and pre-populate everything below — task types, statuses, asset types,
metadata descriptors, production settings — by passing `project_template=`
to `new_project()`.
:::


### Adding People to the Project Team

After creating your project, you can add people (users) to the project team by assigning them to the project.

::: code-group
```python [Python]
person = gazu.person.get_person_by_email("jane.doe@example.com")
project = gazu.project.get_project_by_name("Agent 327")

gazu.project.add_person_to_team(project, person)
```
:::

This operation ensures the user has access to project data according to their assigned permissions and responsibilities.



## 2. Defining the Production Entities

The next step is defining what is being produced and how work is organized.

### Defining Shot Structure

A production / project is organized hierarchically into episodes (optional, for episodic productions), sequences (series of shots), and shots.

Create episodes and sequences:

::: code-group
```python [Python]
gazu.shot.new_episode(project, name)

gazu.shot.new_sequence(project, name, episode=None)
```
:::

Adding a shot to a sequence:

::: code-group
```python [Python]
gazu.shot.new_shot(
    project="",
    sequence="",
    name="",
    nb_frames=50,
    frame_in=0,
    frame_out=50,
    description="",
    data={}
)
```
:::

Query or update shots:

::: code-group
```python [Python]
shot = gazu.shot.get_shot(shot_id)

gazu.shot.update_shot(shot)
```
:::

Trim the movie of a shot: the Kitsu player starts it on `handle_in` and stops
it on `handle_out`, both counted in frames from the start of the movie (the
first frame is 0). Assets take the same keys:

::: code-group
```python [Python]
gazu.shot.update_shot_data(shot, {"handle_in": 8, "handle_out": 96})

gazu.asset.update_asset_data(asset, {"handle_in": 8, "handle_out": 96})
```
:::

This hierarchy is critical for scheduling, task assignment, and reporting, so make sure to get it right from the start.

### Defining Asset Types

Assets represent reusable production elements. Kitsu supports both standard and custom asset types like characters, props, sets / environments, vehicles, FX elements... or any studio-specific category.

Asset types define how assets are grouped, which tasks and statuses apply to them, and how they fit in the pipeline.

To create or configure asset types:

::: code-group
```python [Python]
gazu.asset.new_asset_type(name)

gazu.asset.update_asset_type(asset_type)
```
:::

### Asset Type Workflows

The workflow of an asset type lists the task types its assets accept. The asset
type's `task_types` field sets the studio workflow, shared by all productions.
An empty list accepts every asset task type.

A production can replace the studio workflow of an asset type with its own:

::: code-group
```python [Python]
gazu.project.update_asset_type_workflow(project, asset_type, [modeling, rigging])

# An empty list goes back to the studio workflow.
gazu.project.update_asset_type_workflow(project, asset_type, [])
```
```bash [cURL]
curl -X PUT "$KITSU_URL/api/data/projects/$PROJECT_ID/settings/asset-types/$ASSET_TYPE_ID/task-types" \
  -H "Authorization: Bearer $KITSU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"task_type_ids": ["'$MODELING_ID'", "'$RIGGING_ID'"]}'
```
:::

The asset type and the task types must be part of the production settings, and
the task types must be asset task types: anything else returns a 400 error. You
must be a manager of the production. The project dict lists the workflows it
sets in `asset_type_workflows`.

Removing a task type from the production settings also removes it from the
workflows of the production. A workflow left empty is gone, so its asset type
follows the studio workflow again. Removing an asset type removes its workflow.

The workflow in effect drives the creation of tasks:

- Creating the tasks of an asset, a CSV import and the bulk creation for a task
  type only create tasks the workflow accepts.
- Asking for a task type outside the workflow on a single asset returns an
  error. The bulk creation skips these assets instead.

::: warning Tasks are not deleted
Changing a workflow removes no task. In Kitsu, the tasks outside the workflow
are masked in the asset list, the task type page, the asset page and the asset
type statistics. They show again once their task type is back in the workflow.
They are still returned by the API.
:::

### Creating Assets

Once asset types are defined, you can begin creating assets for your production. Assets can be any kind of production element you want to track, organize, or assign work to (e.g. characters, props, locations, FX elements).

To create a new asset, specify the project, asset type, and a name. You can also provide a description and any additional metadata if needed.

::: code-group
```python [Python]
gazu.asset.new_asset(project, asset_type, name, description="", data={})
```
:::

To update an existing asset's information (such as description or metadata):

::: code-group
```python [Python]
asset = gazu.asset.get_asset(asset_id)
asset["description"] = "Updated description"
gazu.asset.update_asset(asset)
```
:::


### Defining Task Types and Statuses

Tasks represent units of work (modeling, rigging, animation, etc.), while statuses represent progress (to do, in progress, review, approved, etc.).

Define task types:

::: code-group
```python [Python]
task_type = gazu.task.get_task_type_by_name('Animation')
gazu.project.add_task_type(project, task_type, priority=1)
```
:::

Movies uploaded on a task are encoded at the project's `hd_bitrate_compression`
and `ld_bitrate_compression` (Mbit/s, 28 and 6 by default). A task type can
use its own values in the project, for instance a lighter encoding for
animatics or a heavier one for final lighting. Calling `add_task_type` again
on a linked task type updates its bitrates and keeps its priority:

::: code-group
```python [Python]
gazu.project.update_project({**project, "hd_bitrate_compression": 20})
gazu.project.add_task_type(
    project, task_type, priority=1, hd_bitrate_compression=12, ld_bitrate_compression=3
)
```
:::

Define task statuses:

::: code-group
```python [Python]
status = gazu.task.get_task_status_by_name("Approved")
gazu.project.add_task_status(project, status)
```
:::

### Task Statuses per Task Type

By default, the tasks of every task type can take all the statuses of the
production. A production can restrict the statuses of a task type, for
instance to keep a client approval status off the modeling tasks:

::: code-group
```python [Python]
gazu.project.update_task_type_task_statuses(project, modeling, [todo, wip, wfa, done])

# An empty list makes all the statuses of the production available again.
gazu.project.update_task_type_task_statuses(project, modeling, [])
```
```bash [cURL]
curl -X PUT "$KITSU_URL/api/data/projects/$PROJECT_ID/settings/task-types/$TASK_TYPE_ID/task-statuses" \
  -H "Authorization: Bearer $KITSU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"task_status_ids": ["'$TODO_ID'", "'$WIP_ID'"]}'
```
:::

The task type and the statuses must be part of the production settings: a
production that lists no status accepts every studio status. Anything else
returns a 400 error. You must be a manager of the production. The project dict
lists the statuses of each task type in `task_type_links`, under
`task_status_ids`.

The API refuses, with a 400 error, a comment, a comment edit, a comment move
or a task update that moves a task to a status its task type does not allow.
This holds for every role, bots and guests of a shared playlist included. A
task keeps its current status even when its task type no longer allows it,
and a comment keeps its own status, so an edit of its text is accepted.
Status automations, the deletion of a comment, which brings back the status of
the previous one, and the creation of tasks, which uses the default status, are
not restricted.

Removing a status or a task type from the production settings also removes it
from these restrictions. A task type left with no status goes back to all the
statuses of the production. When a production that listed no status starts
listing its own, each task type keeps only the listed ones.


Create tasks:

::: code-group
```python [Python]
task_type_names = ["Modeling", "Rigging", "Animation"]
task_types = [gazu.task.get_task_type_by_name(name) for name in task_type_names]

gazu.task.create_asset_tasks(asset, task_types)
gazu.task.create_shot_tasks(shot, task_types)
```
:::

Assign tasks:

### Retrieve and Assign a Task

::: code-group
```python [Python]
modeling = gazu.task.get_task_type_by_name('Modeling')
main_char = gazu.asset.get_asset_by_name(project, 'Main character')
task = gazu.task.get_task_by_entity(main_char, modeling)
gazu.task.assign_task(task, person)
```
:::



## 3. Managing Metadata

Most studios need to track data that goes beyond built-in fields. Kitsu supports this through metadata descriptors: extra fields listed in the data attribute of entities.

### Defining Metadata Descriptors

::: code-group
```python [Python]
gazu.project.add_metadata_descriptor(
    project,
    name,
    entity_type="Asset",
    data_type='string',
    choices=[],
    for_client=False,
    departments=[]
)
```
:::

Valid entity types are `"Asset"`, `"Shot"`, `"Edit"`, `"Episode"`,
`"Sequence"`, `"Project"` and `"Task"`.

The field name of an entity column cannot be the key of a built-in field,
such as `frame_in` or `handle_in`: see
[the built-in keys of `data`](/references/data-models#built-in-keys-of-data).

### Task Metadata Descriptors

Task descriptors are scoped to one task type of the project: pass the
`task_type_id` argument (required for the `"Task"` entity type, forbidden for
the others). The column then shows up on the task type page in Kitsu.

::: code-group
```python [Python]
task_type = gazu.task.get_task_type_by_name("Compositing")
gazu.project.add_metadata_descriptor(
    project,
    "Render layer",
    entity_type="Task",
    task_type_id=task_type["id"],
)
```
:::

Values live in the `data` dict of each task. Write them with the merge helper
so other keys are preserved:

::: code-group
```python [Python]
gazu.task.update_task_data(task, {"render_layer": "bg"})
```
:::

### Using Metadata Descriptors

Meta columns allow you to attach structured data to assets, shots, and tasks. Common use cases include:

* Technical specifications
* Pipeline flags
* External IDs
* Delivery requirements

You can then visualize the metadata in the Kitsu dashboard or by reading the metadata field of an entity.

### Reading and Writing Metadata via the API

Writing metadata to an asset:

::: code-group
```python [Python]
gazu.asset.new_asset(
    project,
    asset_type,
    name,
    description=None,
    extra_data={},
    episode=None,
    is_shared=False
)
```
:::

## 4. Managing your production list

### Get a project

::: code-group
```python [Python]
project = gazu.project.get_project(project_id)
project = gazu.project.get_project_by_name(name="Agent 327")
```
:::

### List all projects

::: code-group
```python [Python]
projects = gazu.project.all_projects()
```
:::

### List all active projects

::: code-group
```python [Python]
projects = gazu.project.all_open_projects()
```
:::

## Next Steps

Once a production is structured and configured, you can [move on to people and permissions](/guides/team-management).
