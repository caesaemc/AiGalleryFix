# AiGalleryFix Design: Minimal Photo Cleanup

Date: 2026-06-15

## Product Intent

AiGalleryFix is an iOS photo management app for users who feel the native Photos app is too complex when they simply want to clean up their library.

The first version prioritizes deleting unwanted photos and videos. Organization and smart gallery features remain visible as top-level product areas, but the first real workflow centers on fast, safe cleanup.

## Home Screen

The home screen is a full-screen 2x2 spatial layout, not a button list and not a card dashboard.

```text
清理照片    整理照片

智能画廊    功能设置
```

Each module occupies one quarter of the screen edge-to-edge. Thin divider lines, restrained typography, and simple line geometry communicate structure. The screen should feel like four clean spaces, not four rounded buttons.

The four top-level modules are:

- `清理照片`: primary cleanup flow.
- `整理照片`: album organization and categorization.
- `智能画廊`: future intelligent browsing and discovery.
- `功能设置`: permissions, privacy, cleanup preferences, and safety settings.

## Transition Model

Selecting a quadrant expands that region diagonally until it fills the full screen.

- `清理照片` expands from top-left toward bottom-right.
- `整理照片` expands from top-right toward bottom-left.
- `智能画廊` expands from bottom-left toward top-right.
- `功能设置` expands from bottom-right toward top-left.

This transition should make the app feel simple but distinctive. It communicates that each quadrant is an entry into a full-screen mode.

## Cleanup Screen

The cleanup screen is immersive and media-first. It displays one photo or video resource at a time using the full screen.

The screen should not permanently show large buttons, toolbars, tab bars, or dense labels. The media is the interface.

Minimal visible UI:

- A faint progress indicator, such as `12 / 84`.
- A subtle bottom-right collapse cue.
- Optional contextual metadata only when useful, such as file size for large videos.

The bottom-right cue represents the gesture for restoring the screen back to the home grid. It can be shown as a folded-corner line, diagonal guide, or small understated `收起` label.

## Cleanup Interaction

The primary interaction is gesture-based:

- Swipe left: add current resource to the pending delete tray.
- Swipe right: keep current resource.
- Swipe up: open temporary tray / pending items.
- Swipe from the bottom-right corner upward-left: collapse back to the home grid.

The app should avoid direct destructive deletion during the main swipe flow. A left swipe means "add to pending delete", not "delete immediately".

## Adaptive Resource States

The app processes one media resource at a time. It can adapt the visual treatment based on what it detects:

- Similar photos: show the current item as the main resource and optionally surface a minimal related strip only when needed.
- Screenshots: show the screenshot full-screen with very light metadata.
- Large videos: emphasize size and duration because the cleanup value is high.
- Blurry photos: show a light hint that the image may be blurry, without forcing deletion.
- Live Photos or burst sets: support selecting the best resource and moving the rest into pending delete.

These states should not become separate top-level cleanup categories on the home screen. The user should feel they are reviewing concrete resources, not managing technical buckets.

## Safety Model

Deletion must feel reversible until final confirmation.

- Swiping left adds a resource to a temporary delete tray.
- The tray can be opened with an upward gesture.
- Final deletion happens only after explicit confirmation in the tray.
- The app should support undo for the most recent decision.

This preserves the clean gesture experience while reducing fear of accidental deletion.

## Visual Direction

The current visual direction is line-based, not photographic.

Use:

- Thin divider lines.
- Simple geometric expansion guides.
- Neutral white and soft gray backgrounds.
- Ink-black typography.
- A very restrained accent color for motion cues.

Avoid:

- Real images on the home screen.
- Dense album grids.
- Rounded card-heavy dashboards.
- Tab bars.
- Permanent action buttons in cleanup mode.
- Decorative gradients, blobs, or stock-style visuals.

## Current Preview

![Line concept](../../assets/line-concept-home-cleanup.png)

## Open Product Questions

- Should the first version include only `清理照片`, with the other quadrants as designed placeholders, or should all four modules open minimal screens?
- How much first-run gesture guidance is acceptable before the interface feels too instructional?
- Should the pending delete tray use a grid, a vertical list, or the same full-screen review style?
