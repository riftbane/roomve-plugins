---
name: roomve-mcp
description: How to use the Roomve MCP connector of Roomve Workspace (workspace.roomve.it/mcp) without wasted calls - image generation with Gemini, a temporary storage space per account, and the projects of Roomve Workspace. Use it BEFORE the first Roomve tool call of a conversation (generate_image, edit_image, status, list_files, get_file, create_upload_url, delete_files, list_generations) and whenever a Roomve tool answers with an error, a full-space message, a missing file or a note that files were deleted. It explains the temporary space and how long files stay, paths, how to move files in and out (and into a project, where they last), and what to do for each error.
---

# Roomve MCP: how to work with it

Roomve MCP is part of Roomve Workspace (`https://workspace.roomve.it`). Its tools act as the person behind the
connector.

| Part | Tools | What it is |
|---|---|---|
| Images | `generate_image`, `edit_image` | Google Gemini image models. Any subject and style: illustrations, photos, icons, logos, concept art, UI mockups, sprites, textures. |
| Temporary space | `list_files`, `get_file`, `create_upload_url`, `delete_files`, `list_generations`, `status` | One private folder per account, with a quota. Generated images land there. **Its files are deleted some days after they were written** (`status` says how many; 7 by default). |
| Projects | `list_projects`, `project_files`, `project_read`, `project_write`, `project_pull`, `project_push`, `project_move`, `project_rename`, `project_delete`, `project_upload_url` | The projects of Roomve Workspace the person belongs to: a shared folder per project (assets, documents) and the names of its GitHub repos. Files move between a project and the space with `project_pull` and `project_push`. |
| Tasks | `project_tasks`, `task_read`, `task_create`, `task_update`, `task_comment`, `task_delete`, `github_search`, `github_orphans`, `task_issue_create`, `task_issue_link`, `task_from_issue`, `epic_create`, `epic_update`, `epic_delete` | The to-do list of a project (tasks with comments, each synced with at most one GitHub issue) and its roadmap (epics), written as the person. See **roomve-projects**. |
| Wiki | `wiki_pages`, `wiki_read`, `wiki_create`, `wiki_update`, `wiki_delete`, `wiki_publication`, `wiki_publish`, `wiki_domain` | The wiki of a project (lore, world, rules): pages in Markdown with images and maps, and its publication as a website on the person's domain. See **roomve-projects**. |
| Releases | `dist_status`, `dist_configure` | The GitHub releases of a linked repo served to programs (channels, platforms, access). See **roomve-projects**. |

There is no Blender any more (it was removed on 2026-12-03), and the space has no website: the person sees results
through you, through the download links, or in a project once you copy them there.

Before generating images read **roomve-images**. Before touching a project of Roomve Workspace read
**roomve-projects**.

## The four facts that prevent most errors

1. **The space is temporary.** Every file there is deleted a fixed number of days after it was written. A result
   that matters goes into a project with `project_push` (where the team sees it and it stays), or the person
   downloads it from its link. Say so when you hand over a result that only exists in the space.
2. **One folder, relative paths.** Generated images land in `images/`; `images/wood.png` is the same file for
   `edit_image`, for `reference_images`, for `get_file` and for `project_push`. Never use absolute paths, `..`, or
   names that start with a dot.
3. **Files from a project come in with `project_pull`.** To use an image of a project as a reference, copy it into
   the space first (`project_pull`), then pass its path in the space.
4. **A file attached to the chat is not in the space.** The tools receive text only. See below how a file gets in.

## Getting files to the person, and from the person

Results list every file written, with a download link (valid as long as the file is kept).

- **To keep a result:** `project_push(project, paths=["images/hero.png"], to="Art/Key art")`. Ask the person
  which project and folder if it is not obvious, and follow the structure the folder already has.
- **You have a shell (Claude Code):** save a file locally with `curl -fsSL "<url>" -o path/hero.png`. Bring a
  local file in with `create_upload_url(path="uploads/ref.png")` and run the `curl -T` command it returns (the link
  lasts 15 minutes).
- **You have no shell (a chat):** give the person the link. To bring a file in, ask the person to put it in a
  project folder on Workspace (or give you a public link to it), then copy it with `project_pull`. Do not pretend
  to run curl.
- **The chat has a code sandbox that holds the attachment:** the same `curl -T` works only if the sandbox may
  reach `workspace.roomve.it`, which is off unless the person or their organization enabled it. Try once; if the
  connection is refused, ask for the file through a project.
- Never rebuild a file from a preview (previews are downscaled) and never paste file contents back through a tool:
  always move the file itself.
- `get_file(path)` gives a fresh link for any file of the space, and a preview if it is an image.

The space has a quota. `delete_files` frees room; ask the person before deleting things they may still want.

## What each answer means and what to do

| The answer says | Do this |
|---|---|
| `The temporary space of the account is full` | `list_files`, copy into a project what must stay, then `delete_files` for the rest (ask first). Files also go by themselves after some days. |
| `No such file or folder in the account's space (files are deleted …)` | The file may have expired. `list_files` to see what is there; `project_pull` it again from the project, or generate it again. |
| `Invalid path` | Use a path relative to the space: no leading `/`, no `..`, no names starting with a dot. |
| `image_size … not supported by …` / `aspect_ratio … not supported by …` | The model does not have that size or ratio: see the table in **roomve-images**. |
| `prompt blocked by Gemini` / `image blocked by Gemini` | Rephrase the request; sending the same prompt again gives the same refusal. |
| `Gemini is not available or the rate limit was reached` | Wait a minute and call again once. |
| `image generation is NOT configured on this server` (in `status`) | Image tools cannot work now: tell the person. |
| `This account is not available. Connect again from the website.` | Only the person can fix it (the connector must be authorized again on Workspace's Connect page, or the account was disabled). Say so and stop. |
| A message about Roomve Workspace, GitHub or a project | See **roomve-projects**. |

## Habits that keep a long task on track

- Keep outputs in folders by kind: `images/`, `uploads/`, `projects/<name>/` (where `project_pull` puts copies).
- At the end of a piece of work, push the keepers into the project and tell the person where they are.
- `list_generations` recalls what was made earlier, with the paths of the files, when a conversation resumes
  (the files themselves may have expired: check with `list_files`).
