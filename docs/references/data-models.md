# Data Models

Every entity returned by the Kitsu API (or the Gazu Python client) is a
dictionary. This page lists all available fields for each model. Every dict
includes `id` (string), `created_at`, and `updated_at` (ISO 8601 timestamps).

```mermaid
graph TD
    O[Organisation] --> P[Project]
    P --> E[Episode]
    E --> SEQ[Sequence]
    SEQ --> S[Shot]
    P --> AT[AssetType]
    AT --> A[Asset]
    P --> C[Concept]
    P --> CF[ConceptFolder]
    CF --> C
    A --> T[Task]
    S --> T
    C --> T
    T --> CM[Comment]
    T --> PF[PreviewFile]
```

## Project

### Project

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `code` | string | |
| `description` | string | |
| `file_tree` | dict | |
| `data` | dict | |
| `has_avatar` | bool | `false` |
| `fps` | string | `"25"` |
| `ratio` | string | `"16:9"` |
| `resolution` | string | `"1920x1080"` |
| `production_type` | string (`"short"`, `"featurefilm"`, `"tvshow"`) | `"short"` |
| `production_style` | string (`"2d"`, `"3d"`, `"2d3d"`, `"ar"`, `"vfx"`, `"stop-motion"`, `"motion-design"`, `"archviz"`, `"commercial"`, `"catalog"`, `"nft"`, `"video-game"`, `"immersive"`) | `"2d3d"` |
| `start_date` | string (date) | |
| `end_date` | string (date) | |
| `man_days` | int | |
| `nb_episodes` | int | `0` |
| `episode_span` | int | `0` |
| `max_retakes` | int | `0` |
| `is_clients_isolated` | bool | `false` |
| `is_client_stats_visible` | bool | `true` |
| `is_client_task_list_visible` | bool | `true` |
| `is_client_task_panel_visible` | bool | `true` |
| `is_client_playlist_version_change_allowed` | bool | `false` |
| `is_preview_download_allowed` | bool | `false` |
| `is_set_preview_automated` | bool | `false` |
| `homepage` | string | `"assets"` |
| `is_publish_default_for_artists` | bool | `false` |
| `is_bot_collaboration_enabled` | bool | `false` |
| `is_single_preview_per_revision` | bool | `false` |
| `revision_padding` | int | `0` |
| `hd_bitrate_compression` | int | `28` |
| `ld_bitrate_compression` | int | `6` |
| `project_status_id` | string (UUID) | |
| `project_status_name` | string | |
| `default_preview_background_file_id` | string (UUID) | |
| `team` | list of person IDs | |
| `asset_types` | list of entity type IDs | |
| `task_statuses` | list of task status IDs | |
| `task_types` | list of task type IDs | |
| `asset_type_workflows` | dict of asset type ID to list of task type IDs | `{}` |

`asset_type_workflows` lists the asset types whose production workflow replaces
the studio one. It comes with a project read by its ID and with the open
projects.

`revision_padding` is a display-only setting: the API always stores and
returns the bare revision integer. It is the minimum number of digits a
client should use when showing a revision (`0` = no padding, `3` turns
revision `7` into `v007`).

`team` stays a plain list of person IDs. The member dicts returned by
`GET /data/projects/<project_id>/team` additionally carry a `project_role`
key: the role explicitly set for this production, or `None` when the
person's global `role` applies. See the
[per-project roles section](/guides/permissions-roles#per-project-roles).

`hd_bitrate_compression` and `ld_bitrate_compression` are the bitrates, in
Mbit/s, of the high and low definition movies encoded for the project's
previews. A task type linked to the project can override each of them: the
project lists expose the links as `task_type_links`, a dict keyed by task type
id with `priority`, `hd_bitrate_compression`, `ld_bitrate_compression`,
`is_client_visible` and `task_status_ids`. `task_status_ids` lists the
[statuses the task type allows](/guides/production-setup#task-statuses-per-task-type)
in the production, empty when it allows all of them. A null bitrate inherits the project value. A bitrate
cannot exceed the instance high definition bitrate (28 Mbit/s by default), and
a low definition bitrate cannot exceed the high definition one it goes with,
inherited when unset; the API refuses such writes.

`is_client_stats_visible`, `is_client_task_list_visible` and
`is_client_task_panel_visible` choose what the clients of the production see in
Kitsu: the statistics pages, the asset, shot and edit lists and pages, and the
task panel. They default to `true` (null is treated as `true`) and are read and
written through `GET` and `PUT /data/projects/<project_id>`. When
`is_client_stats_visible` is `false`,
`GET /data/projects/<project_id>/episodes/stats` answers `403` to a client of
the production.

`is_client_playlist_version_change_allowed` says whether the clients of the
production can switch an entry of a playlist to another version in Kitsu. It
defaults to `false` (null is treated as `false`). It is a display setting: the
change of a client is not saved, since only the managers of a production and
the supervisor who created a playlist can update it.

`is_client_visible` on a task type link says whether clients see that task
type. It defaults to `true` (null is treated as `true`, i.e. visible to
clients) and is set with `POST /data/projects/<project_id>/settings/task-types`
(manager only; omitted means unchanged). Project templates copy the three
project settings and the per task type `is_client_visible` of their task type
links.

The project lists also expose `task_statuses_link`, a dict keyed by task status
id with `priority`, `roles_for_board` and `is_client_allowed`. A non-null
`is_client_allowed` overrides, for this production, the `is_client_allowed` of
the task status: whether a client can set that status when commenting,
including guests of a shared playlist. Null follows the task status value. It
is set with `PUT /data/projects/<project_id>/settings/task-status/<task_status_id>`
and the body `{"is_client_allowed": true | false | null}` (manager only; null
goes back to the task status value). Project templates copy it with their task
status links.

### ProjectStatus

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `color` | string (hex) | |

### ProjectTemplate

A reusable snapshot of a project's configuration. Templates have no
production data — no team, no dates, no tasks, no entities. See the
[Project Templates guide](/guides/project-templates) for end-to-end usage.

| Field | Type | Default |
|---|---|---|
| `name` | string (unique) | |
| `description` | string | |
| `fps` | string | `"25"` |
| `ratio` | string | `"16:9"` |
| `resolution` | string | `"1920x1080"` |
| `production_type` | string (`"short"`, `"featurefilm"`, `"tvshow"`) | `"short"` |
| `production_style` | string (same choices as Project) | `"2d3d"` |
| `max_retakes` | int | `0` |
| `is_clients_isolated` | bool | `false` |
| `is_client_stats_visible` | bool | `true` |
| `is_client_task_list_visible` | bool | `true` |
| `is_client_task_panel_visible` | bool | `true` |
| `is_client_playlist_version_change_allowed` | bool | `false` |
| `is_preview_download_allowed` | bool | `false` |
| `is_set_preview_automated` | bool | `false` |
| `is_publish_default_for_artists` | bool | `false` |
| `is_single_preview_per_revision` | bool | `false` |
| `revision_padding` | int | `0` |
| `homepage` | string | `"assets"` |
| `hd_bitrate_compression` | int | `28` |
| `ld_bitrate_compression` | int | `6` |
| `file_tree` | dict | |
| `data` | dict | |
| `metadata_descriptors` | list of dicts (see below) | `[]` |
| `task_types` | list of task type IDs | |
| `task_statuses` | list of task status IDs | |
| `asset_types` | list of entity type IDs | |
| `status_automations` | list of status automation IDs | |

The template's task type links also carry `priority`, the bitrates and
`is_client_visible` (default `true`), copied to and from projects. The task
types of a template also list their `task_status_ids`: the statuses available
for the task type, all the template ones when the list is empty.

Each entry in `metadata_descriptors` has the shape:

| Field | Type | Notes |
|---|---|---|
| `name` | string | Human-readable label |
| `field_name` | string | Slugified key used in the entity `data` dict |
| `entity_type` | string (`"Asset"`, `"Shot"`, `"Edit"`, `"Task"`, ...) | |
| `task_type_id` | string (UUID) or `None` | Only set for `"Task"` descriptors: the task type the column is scoped to |
| `data_type` | string (`"string"`, `"number"`, `"list"`, `"taglist"`, `"boolean"`, `"checklist"`, `"date"`, `"url"`, `"textarea"`, `"person"`) | |
| `choices` | list of strings | Empty for free-form types |
| `for_client` | bool | Whether the field is exposed to clients |
| `departments` | list of department IDs | |
| `position` | int | Optional ordering hint |

When the template is applied to a project, each descriptor in this snapshot
is materialized into a regular `MetadataDescriptor` row on that project.

## Entity

### Entity

Entities represent assets, shots, sequences, episodes, scenes, concepts and
concept folders. The `entity_type_id` determines which kind of entity it is.

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `code` | string | |
| `description` | string | |
| `canceled` | bool | `false` |
| `nb_frames` | int | |
| `nb_entities_out` | int | `0` |
| `is_casting_standby` | bool | `false` |
| `is_shared` | bool | `false` |
| `status` | string (`"standby"`, `"running"`, `"complete"`, `"canceled"`) | `"running"` |
| `project_id` | string (UUID) | |
| `entity_type_id` | string (UUID) | |
| `parent_id` | string (UUID) | |
| `source_id` | string (UUID) | |
| `preview_file_id` | string (UUID) | |
| `data` | dict | |
| `ready_for` | string (UUID, task type) | |
| `created_by` | string (UUID, person) | |
| `entities_out` | list of entity IDs | |

`parent_id` names the container of the entity: the sequence of a shot, the
episode of a sequence, the concept folder of a concept. It is empty for a
concept that sits at the root of its project.

#### Built-in keys of `data`

Besides the values of the metadata columns, the `data` dict of an entity holds
the keys of some built-in fields:

| Key | Meaning |
|---|---|
| `fps` | Frame rate of the shot |
| `frame_in` | First frame of the shot range |
| `frame_out` | Last frame of the shot range |
| `handle_in` | Movie frame where the Kitsu player starts the shot or asset movie, the first frame of the movie being 0 |
| `handle_out` | Movie frame where the Kitsu player stops the shot or asset movie |
| `max_retakes` | Retake cap of the shot |
| `resolution` | Size of the shot previews, such as `"1920x1080"` |

The metadata columns of the entities cannot take one of these keys as field
name: Kitsu refuses it. The project and task columns can, as their values live
in the project or task data. The full-text search skips these keys.

### ConceptFolder

Concept folders sort the concepts of a project. They are entities too: a
folder carries a `name` and a `project_id`, and a concept names its folder
through its `parent_id`. Folders hold concepts only, on a single level, and
never show up among the assets or the concepts of the project.

Everyone who can see the concepts of a project can list its folders.
Creating, renaming, deleting a folder and moving concepts are reserved to the
managers and the supervisors of the project. Deleting a folder keeps its
concepts: they go back to the root of the project.

::: code-group

```python [Python]
import gazu

project = gazu.project.get_project_by_name("My Production")

folder = gazu.concept.new_concept_folder(project, "Characters")
folders = gazu.concept.all_concept_folders_for_project(project)

# Publish a concept straight into the folder
concept = gazu.concept.new_concept(project, "Hero", concept_folder=folder)

# Move existing concepts to the folder, then back to the root
concepts = gazu.concept.all_concepts_for_project(project)
gazu.concept.move_concepts(project, concepts, folder)
gazu.concept.move_concepts(project, concepts)

folder["name"] = "Creatures"
gazu.concept.update_concept_folder(folder)
gazu.concept.remove_concept_folder(folder)
```

```bash [cURL]
# List the concept folders of a project
curl -H "Authorization: Bearer $TOKEN" \
  "$KITSU_URL/api/data/projects/$PROJECT_ID/concept-folders"

# Create a concept folder
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Characters"}' \
  "$KITSU_URL/api/data/projects/$PROJECT_ID/concept-folders"

# Move concepts to a folder (omit concept_folder_id to move them to the root)
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"concept_ids": ["'$CONCEPT_ID'"], "concept_folder_id": "'$FOLDER_ID'"}' \
  "$KITSU_URL/api/actions/projects/$PROJECT_ID/move-concepts"

# Rename, then delete a concept folder
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Creatures"}' \
  "$KITSU_URL/api/data/concept-folders/$FOLDER_ID"
curl -X DELETE -H "Authorization: Bearer $TOKEN" \
  "$KITSU_URL/api/data/concept-folders/$FOLDER_ID"
```

:::

### EntityType

Used for asset types (Character, Prop, Environment, etc.) and built-in types
(Shot, Sequence, Episode, Scene, Edit, Concept, ConceptFolder).

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `short_name` | string | |
| `description` | string | |
| `archived` | bool | `false` |
| `task_types` | list of task type IDs | |

`task_types` is the studio workflow of an asset type: an empty list accepts
every asset task type. A project can replace it, see
[Asset Type Workflows](/guides/production-setup#asset-type-workflows).

### EntityLink

Represents relationships between entities (e.g. casting: which assets appear
in which shots).

| Field | Type | Default |
|---|---|---|
| `entity_in_id` | string (UUID) | |
| `entity_out_id` | string (UUID) | |
| `data` | dict | |
| `nb_occurences` | int | `1` |
| `label` | string | `""` |

Casting an asset in a shot also casts it in the parent episode. The episode
link created that way carries `data: {"auto": true}` and is removed again once
the asset is cast in none of the episode's shots. A link set from the episode
side (no `auto` flag) is a decision of its own and only goes away when removed
from the episode. See the [Casting](/guides/casting) guide.

### AssetInstance

A specific instance of an asset placed in a shot or scene.

| Field | Type | Default |
|---|---|---|
| `asset_id` | string (UUID) | |
| `name` | string | |
| `number` | int | |
| `description` | string | |
| `active` | bool | `true` |
| `data` | dict | |
| `scene_id` | string (UUID) | |
| `target_asset_id` | string (UUID) | |

## Task

### Task

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `description` | string | |
| `priority` | int | `0` |
| `difficulty` | int | `3` |
| `duration` | float | `0` |
| `estimation` | float | `0` |
| `completion_rate` | int | `0` |
| `retake_count` | int | `0` |
| `sort_order` | int | `0` |
| `start_date` | string (datetime) | |
| `due_date` | string (datetime) | |
| `real_start_date` | string (datetime) | |
| `end_date` | string (datetime) | |
| `done_date` | string (datetime) | |
| `last_comment_date` | string (datetime) | |
| `nb_assets_ready` | int | `0` |
| `data` | dict | |
| `nb_drawings` | int | `0` |
| `last_preview_file_id` | string (UUID) | |
| `project_id` | string (UUID) | |
| `task_type_id` | string (UUID) | |
| `task_status_id` | string (UUID) | |
| `entity_id` | string (UUID) | |
| `assigner_id` | string (UUID) | |
| `assignees` | list of person IDs | |

### TaskType

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `short_name` | string | |
| `description` | string | |
| `color` | string (hex) | `"#FFFFFF"` |
| `priority` | int | `1` |
| `for_entity` | string | `"Asset"` |
| `allow_timelog` | bool | `true` |
| `archived` | bool | `false` |
| `department_id` | string (UUID) | |

### TaskStatus

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `short_name` | string | |
| `description` | string | |
| `color` | string (hex) | |
| `priority` | int | `1` |
| `is_done` | bool | `false` |
| `is_artist_allowed` | bool | `true` |
| `is_client_allowed` | bool | `true` |
| `is_retake` | bool | `false` |
| `is_feedback_request` | bool | `false` |
| `is_default` | bool | `false` |
| `is_wip` | bool | `false` |
| `for_concept` | bool | `false` |
| `archived` | bool | `false` |

### StatusAutomation

| Field | Type | Default |
|---|---|---|
| `entity_type` | string | `"asset"` |
| `in_task_type_id` | string (UUID) | |
| `in_task_status_id` | string (UUID) | |
| `out_field_type` | string (`"status"`, `"ready_for"`) | `"status"` |
| `out_task_type_id` | string (UUID) | |
| `out_task_status_id` | string (UUID) | |
| `import_last_revision` | bool | `false` |
| `archived` | bool | `false` |

### TimeSpent

| Field | Type | Default |
|---|---|---|
| `duration` | float | |
| `date` | string (date) | |
| `task_id` | string (UUID) | |
| `person_id` | string (UUID) | |

## Comment

### Comment

| Field | Type | Default |
|---|---|---|
| `object_id` | string (UUID) | |
| `object_type` | string | |
| `text` | string | |
| `data` | dict | |
| `replies` | list of dicts | `[]` |
| `checklist` | list of dicts | |
| `pinned` | bool | |
| `links` | list of strings | |
| `task_status_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `editor_id` | string (UUID) | |
| `preview_file_id` | string (UUID) | |
| `previews` | list of preview file dicts | |
| `mentions` | list of person IDs | |
| `department_mentions` | list of department IDs | |
| `acknowledgements` | list of person IDs | |
| `attachment_files` | list of attachment file dicts | |

### AttachmentFile

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `size` | int | `1` |
| `extension` | string | |
| `mimetype` | string | |
| `comment_id` | string (UUID) | |
| `reply_id` | string (UUID) | |
| `chat_message_id` | string (UUID) | |

### PreviewFile

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `original_name` | string | |
| `revision` | int | `1` |
| `position` | int | `1` |
| `extension` | string | |
| `description` | string | |
| `path` | string | |
| `source` | string | |
| `file_size` | int | `0` |
| `status` | string (`"processing"`, `"ready"`, `"broken"`) | `"processing"` |
| `validation_status` | string (`"validated"`, `"rejected"`, `"neutral"`) | `"neutral"` |
| `annotations` | dict | |
| `width` | int | `0` |
| `height` | int | `0` |
| `duration` | float | `0` |
| `data` | dict | |
| `task_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `source_file_id` | string (UUID) | |

### PreviewBackgroundFile

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `archived` | bool | `false` |
| `is_default` | bool | `false` |
| `original_name` | string | |
| `extension` | string | |
| `file_size` | int | `0` |

## File

### WorkingFile

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `description` | string | |
| `comment` | string | |
| `revision` | int | |
| `size` | int | |
| `checksum` | int | |
| `path` | string | |
| `data` | dict | |
| `validation_status` | string: `neutral`, `validated`, `rejected` | `neutral` |
| `task_id` | string (UUID) | |
| `entity_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `software_id` | string (UUID) | |

### OutputFile

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `canceled` | bool | `false` |
| `size` | int | |
| `checksum` | string | |
| `description` | string | |
| `comment` | string | |
| `extension` | string | |
| `revision` | int | |
| `representation` | string | |
| `nb_elements` | int | `1` |
| `source` | string | |
| `path` | string | |
| `data` | dict | |
| `quality` | string: `low`, `mid`, `high` | `null` |
| `file_status_id` | string (UUID) | |
| `entity_id` | string (UUID) | |
| `asset_instance_id` | string (UUID) | |
| `output_type_id` | string (UUID) | |
| `task_type_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `source_file_id` | string (UUID) | |
| `temporal_entity_id` | string (UUID) | |

### OutputType

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `short_name` | string | |

### FileStatus

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `color` | string (hex) | |

## Person and organisation

### Person

| Field | Type | Default |
|---|---|---|
| `first_name` | string | |
| `last_name` | string | |
| `full_name` | string | |
| `email` | string | |
| `phone` | string | |
| `contract_type` | string (`"open-ended"`, `"fixed-term"`, `"short-term"`, `"freelance"`, `"apprentice"`, `"internship"`) | `"open-ended"` |
| `active` | bool | `true` |
| `archived` | bool | `false` |
| `last_presence` | string (date) | |
| `desktop_login` | string | |
| `totp_enabled` | bool | `false` |
| `email_otp_enabled` | bool | `false` |
| `fido_enabled` | bool | `false` |
| `preferred_two_factor_authentication` | string (`"totp"`, `"email_otp"`, `"fido"`) | |
| `timezone` | string | |
| `locale` | string | |
| `use_12_hour_clock` | bool | `false` |
| `display_date_format` | string (`"YYYY-MM-DD"`, `"DD/MM/YYYY"`, `"MM/DD/YYYY"`) | `"YYYY-MM-DD"` |
| `data` | dict | |
| `role` | string (`"user"`, `"admin"`, `"supervisor"`, `"manager"`, `"client"`, `"vendor"`) | `"user"` |
| `project_role` | string or `None`, only in team listings | `None` |
| `position` | string (`"supervisor"`, `"lead"`, `"artist"`) | `"artist"` |
| `seniority` | string (`"senior"`, `"mid"`, `"junior"`) | `"mid"` |
| `daily_salary` | int | `0` |
| `has_avatar` | bool | `false` |
| `notifications_enabled` | bool | `false` |
| `notifications_slack_enabled` | bool | `false` |
| `notifications_slack_userid` | string | `""` |
| `notifications_mattermost_enabled` | bool | `false` |
| `notifications_mattermost_userid` | string | `""` |
| `notifications_discord_enabled` | bool | `false` |
| `notifications_discord_userid` | string | `""` |
| `is_bot` | bool | `false` |
| `expiration_date` | string (date) | |
| `studio_id` | string (UUID) | |
| `departments` | list of department IDs | |
| `preview_project_id` | string (UUID), set only on a production preview account | |
| `preview_opened_at` | string (datetime) | |
| `preview_open_until` | string (datetime), end of the access window | |

### Department

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `color` | string (hex) | |
| `archived` | bool | `false` |

### Studio

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `color` | string (hex) | |
| `archived` | bool | `false` |

### Organisation

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `hours_by_day` | float | `8` |
| `has_avatar` | bool | `false` |
| `use_original_file_name` | bool | `false` |
| `timesheets_locked` | bool | `false` |
| `format_duration_in_hours` | bool | `false` |
| `hd_by_default` | bool | `false` |
| `chat_token_slack` | string | `""` |
| `chat_webhook_mattermost` | string | `""` |
| `chat_token_discord` | string | `""` |
| `dark_theme_by_default` | bool | `false` |

## Playlist

### Playlist

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `shots` | list of dicts | |
| `project_id` | string (UUID) | |
| `episode_id` | string (UUID) | |
| `task_type_id` | string (UUID) | |
| `for_client` | bool | `false` |
| `for_entity` | string (`"shot"`, `"asset"`, `"sequence"`, `"edit"`, `"episode"`) | `"shot"` |
| `is_for_all` | bool | `false` |
| `created_by` | string (UUID) | |

### BuildJob

| Field | Type | Default |
|---|---|---|
| `status` | string (`"running"`, `"failed"`, `"succeeded"`) | `"running"` |
| `job_type` | string (`"archive"`, `"movie"`) | `"movie"` |
| `ended_at` | string (datetime) | |
| `playlist_id` | string (UUID) | |

## Notification

### Notification

| Field | Type | Default |
|---|---|---|
| `read` | bool | `false` |
| `change` | bool | `false` |
| `type` | string (`"comment"`, `"mention"`, `"assignation"`, `"reply"`, `"reply-mention"`, `"playlist-ready"`) | |
| `person_id` | string (UUID) | |
| `author_id` | string (UUID) | |
| `comment_id` | string (UUID) | |
| `task_id` | string (UUID) | |
| `playlist_id` | string (UUID) | |
| `reply_id` | string (UUID) | |

### News

| Field | Type | Default |
|---|---|---|
| `change` | bool | `false` |
| `author_id` | string (UUID) | |
| `comment_id` | string (UUID) | |
| `task_id` | string (UUID) | |
| `preview_file_id` | string (UUID) | |

### Subscription

| Field | Type | Default |
|---|---|---|
| `person_id` | string (UUID) | |
| `task_id` | string (UUID) | |
| `entity_id` | string (UUID) | |
| `task_type_id` | string (UUID) | |

## Chat

### Chat

| Field | Type | Default |
|---|---|---|
| `object_id` | string (UUID) | |
| `object_type` | string | `"entity"` |
| `last_message` | string (datetime) | |
| `participants` | list of person IDs | |

### ChatMessage

| Field | Type | Default |
|---|---|---|
| `chat_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `text` | string | |
| `attachment_files` | list of attachment file dicts | |

## Metadata

### MetadataDescriptor

| Field | Type | Default |
|---|---|---|
| `project_id` | string (UUID) | |
| `entity_type` | string | |
| `task_type_id` | string (UUID) | `None`, set only when `entity_type` is `"Task"` |
| `name` | string | |
| `data_type` | string (`"string"`, `"number"`, `"list"`, `"taglist"`, `"boolean"`, `"checklist"`, `"date"`, `"url"`, `"textarea"`, `"person"`) | |
| `field_name` | string | |
| `choices` | list of strings | |
| `for_client` | bool | `false` |
| `position` | int | |
| `departments` | list of department IDs | |

Valid `entity_type` values are `"Asset"`, `"Shot"`, `"Edit"`, `"Episode"`,
`"Sequence"`, `"Project"` and `"Task"`. A `"Task"` descriptor is scoped to one
task type of the project through `task_type_id` (required at creation) and its
values are stored in the `data` dict of the matching tasks.

## Schedule and budget

### ScheduleItem

| Field | Type | Default |
|---|---|---|
| `start_date` | string (date) | |
| `end_date` | string (date) | |
| `man_days` | int | |
| `project_id` | string (UUID) | |
| `task_type_id` | string (UUID) | |
| `object_id` | string (UUID) | |

### Milestone

| Field | Type | Default |
|---|---|---|
| `date` | string (date) | |
| `name` | string | |
| `project_id` | string (UUID) | |
| `task_type_id` | string (UUID) | |
| `department_id` | string (UUID) | |
| `color` | string (hex, `#RRGGBB`) | |
| `milestone_type` | string (`kickoff`, `review`, `approval`, `delivery`, `other`) | `"other"` |

### DayOff

| Field | Type | Default |
|---|---|---|
| `date` | string (date) | |
| `end_date` | string (date) | |
| `description` | string | |
| `person_id` | string (UUID) | |

### Closure

Days off for everyone, such as a public holiday or a summer closure, from
`date` to `end_date` included. These days are not working days for anyone.
Every user reads the closures on `/data/closures` and in the user context;
only an admin writes them. A closure lasts 366 days at most. Without
`end_date`, a new closure lasts one day.

| Field | Type | Default |
|---|---|---|
| `date` | string (date) | |
| `end_date` | string (date) | `date` |
| `description` | string | |

### Budget

| Field | Type | Default |
|---|---|---|
| `project_id` | string (UUID) | |
| `revision` | int | `1` |
| `name` | string | |
| `currency` | string | |

### BudgetEntry

| Field | Type | Default |
|---|---|---|
| `budget_id` | string (UUID) | |
| `department_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `start_date` | string (date) | |
| `months_duration` | int | |
| `daily_salary` | float | |
| `position` | string (`"supervisor"`, `"lead"`, `"artist"`) | `"artist"` |
| `seniority` | string (`"senior"`, `"mid"`, `"junior"`) | `"mid"` |
| `exceptions` | dict | |

### SalaryScale

| Field | Type | Default |
|---|---|---|
| `department_id` | string (UUID) | |
| `position` | string (`"supervisor"`, `"lead"`, `"artist"`) | `"artist"` |
| `seniority` | string (`"senior"`, `"mid"`, `"junior"`) | `"mid"` |
| `salary` | int | `0` |

### ProductionScheduleVersion

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `project_id` | string (UUID) | |
| `production_schedule_from` | string (UUID) | |
| `locked` | bool | `false` |
| `canceled` | bool | `false` |

### Software

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `short_name` | string | |
| `archived` | bool | `false` |
| `version` | string | |
| `file_extension` | string | |
| `secondary_extensions` | list of strings | |
| `monthly_cost` | int | `0` |
| `inventory_amount` | int | `0` |

### HardwareItem

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `short_name` | string | |
| `archived` | bool | `false` |
| `monthly_cost` | int | `0` |
| `inventory_amount` | int | `0` |

## Custom action

### CustomAction

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `url` | string | |
| `entity_type` | string | `"all"` |
| `is_ajax` | bool | `false` |

## Search

### SearchFilter

| Field | Type | Default |
|---|---|---|
| `list_type` | string | |
| `entity_type` | string | |
| `name` | string | `""` |
| `search_query` | string | `""` |
| `is_shared` | bool | `false` |
| `position` | int | |
| `department_id` | string (UUID) | |
| `search_filter_group_id` | string (UUID) | |
| `person_id` | string (UUID) | |
| `project_id` | string (UUID) | |

### SearchFilterGroup

| Field | Type | Default |
|---|---|---|
| `list_type` | string | |
| `entity_type` | string | |
| `name` | string | `""` |
| `color` | string | `""` |
| `is_shared` | bool | `false` |
| `position` | int | |
| `person_id` | string (UUID) | |
| `project_id` | string (UUID) | |
| `department_id` | string (UUID) | |

## System

### ApiEvent

| Field | Type | Default |
|---|---|---|
| `name` | string | |
| `user_id` | string (UUID) | |
| `project_id` | string (UUID) | |
| `data` | dict | |

### LoginLog

| Field | Type | Default |
|---|---|---|
| `person_id` | string (UUID) | |
| `ip_address` | string | |
| `origin` | string (`"web"`, `"script"`) | |

### DesktopLoginLog

| Field | Type | Default |
|---|---|---|
| `person_id` | string (UUID) | |
| `date` | string (datetime) | |

### Plugin

| Field | Type | Default |
|---|---|---|
| `plugin_id` | string | |
| `name` | string | |
| `description` | string | |
| `version` | string | |
| `maintainer_name` | string | |
| `maintainer_email` | string | |
| `website` | string | |
| `license` | string | |
| `revision` | string | |
| `frontend_project_enabled` | bool | `false` |
| `frontend_studio_enabled` | bool | `false` |
| `icon` | string | |
