---
name: Casting board
description: >-
  Use when adding, updating, or staffing characters on a Casting Board Page
  (roster tiles, looks, voices, show filters), or when locking on-model
  references for a cartoon or live-action cast.
---
> Sanitized public copy. Names, paths, accounts and identifiers from the working version are removed. Written for an AI agent team and kept here as a worked example.

# Casting board

Maintain one shared Casting Board Page as the roster home. Edit that Page in place; never create a second board for a new character.

## Standing rules
1. Prefer real likenesses the owner already approved. Never invent a new human face. When a character is the owner in a role, match their real appearance exactly and never alter it.
2. Original cartoon or stylized guests are the exception: they use approved style art, not a new photoreal face.
3. No labels or categories on the roster unless the owner asked for them.
4. Nothing on the board goes public without the owner's own go.
5. Describe looks from approved art only. Do not add labels the source material does not give.

## Paths (fill in for this project)
- Board Page canvas id and local backup path
- Thumbnails folder (112×112 JPEG q55, inline as data URLs on the Page)
- On-model reference crops folder
- Voice files root: one folder per character id

## Add or update a character
1. Back up the local board source to the next `.bakN` before editing.
2. Read the live Page and confirm it matches the local file.
3. Gather: name, played-by, role, locked look, props, booked-on / projects, notes, and any Voice field.
4. Thumbnail: crop from approved art into the thumbs folder; verify the crop shows the right person. If there is no approved art, use a plain gray "Look TBD , no approved art yet" placeholder. Never invent a face.
5. Save a larger reference crop when future clips must stay on-model.
6. Edit the same Page: add or update the tile, keep the single roster, and use show/filter tags when a cast belongs to a named show.
7. Mark drafts the owner has not approved by name as PROPOSED in the caption and details.
8. Voice: link Suno (or other) take URLs and local file paths when they exist; otherwise "Voice TBD". Keep the folder name in notes aligned with the real folder on disk.
9. Card line stays TBD until the owner sets it.
10. Report the board link, what changed, art vs placeholder, and any conflict with the source bible.

## Voices landing later
When new voice files arrive, verify each with ffprobe, update that tile's Voice field, and clear any "pending" note. Do not embed long audio on the Page; paths are enough.

## Staffing a project
When asked who to cast, answer from the board: name, look, voice path, and whether art or approval is still TBD. Prefer on-model references over new generations.
