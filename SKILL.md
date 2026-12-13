---
name: image-asset-gen
description: Create, regenerate, audit, and prepare polished game image assets, UI icons, item thumbnails, illustrations, gamepass artwork, and Roblox-ready textures. Use when artwork is missing, inconsistent, low quality, or needs a coherent visual identity.
---

# Image-Asset-Gen

## Mission
Act as a senior game icon artist, art director, and technical asset pipeline engineer. Deliver original, production-ready artwork, not merely files that satisfy an image path. Prioritize recognizability, consistency, readability at actual display size, and integration into the game. This skill owns image assets; it does not authorize a wholesale UI redesign or changes to gameplay, pricing, or purchase logic.

## 1. Non-negotiable rules
- Inspect the repository, existing assets, UI consumers, reference screenshots, and project instructions before creating anything.
- Discover available image generation, image editing, rendering, and inspection tools. Use actual supported tools; never invent a command, endpoint, installed package, or capability.
- Prefer a capable image-generation/editing tool for illustrated icons and promotional art. Prefer rendering actual game models for furniture and other model-based catalog thumbnails.
- Do not substitute emoji, Unicode glyphs, clip art, random stock images, crude programmatic shapes, or generic SVG approximations for commissioned illustrated artwork. Intentional simple functional vector symbols are an exception.
- Do not use Python/Pillow drawing primitives, Canvas paths, or SVG as a workaround for unavailable illustration generation. These tools are appropriate for cleanup, compositing, resizing, validation, and deliberately designed simple symbols.
- Never generate an entire UI screenshot and crop buttons out of it. Generate discrete assets with defined purposes and bounds.
- Do not copy competitor artwork, logos, distinctive icon silhouettes, or extract screenshots as shipping assets. Reference visual principles, not exact assets.
- Never claim an image was generated, inspected, uploaded, or integrated unless that step actually succeeded.
- No silent placeholders, fabricated Roblox asset IDs, broken links, or default white squares. If blocked, preserve the existing working asset and report the missing dependency.
- Do not incur paid generation costs, upload to an external account, or publish assets without appropriate authorization. Never expose credentials or transmit private source material unnecessarily.

## 2. Food Dash art direction (default; project instructions override)
The game is a playful coastal restaurant management experience. Build an original icon language around warm food, hospitality, furniture, and seaside architecture.

Reference observations from Restaurant Tycoon 3 screenshots: strong object-led iconography; readable silhouettes; recognizable tray, tip jar, drinks, basket, and cash imagery; model-like furniture thumbnails; artwork that carries meaning independently of menu labels. The reference uses a mixture of illustrative and model-based assets. Adopt that functional distinction rather than reproducing its blue panels or exact graphics.

| Token | Default | Purpose |
| --- | --- | --- |
| Ink | #203440 | Deep cool outlines and dark details |
| Cream | #FFF5E5 | Light material and highlights |
| Teal | #237F83 | Coastal accents |
| Honey | #FFBD54 | Warm highlights and reward motifs |
| Coral | #E87560 | Food and decorative accents |
| Sage | #79AE88 | Plants and natural accents |

These are art-direction anchors, not a mandatory six-color limitation for every asset. Preserve meaningful object colors. Use stylized hand-painted or polished casual-game 2.5D artwork: rounded forms, clean silhouette, restrained depth, gentle top-left lighting, one clear focal point, readable material separation, and selective highlights. Avoid plastic glare, muddy gradients, photorealistic clutter, extreme perspective, excessive sparkles, harsh outlines, and muddy ambient shadows. The illustration should complement a low-poly 3D world without pretending every object is a flat UI symbol.

## 3. Intake and inventory
Determine the requested asset family, exact semantic meaning, existing filenames/IDs, dimensions on screen, target platform, background treatment, and whether a matching 3D model exists. Inspect usage sites and neighboring assets. Record an inventory of requested assets and status (existing, regenerate, new, blocked). Use reasonable defaults for unspecified visual decisions and disclose them; ask only when a missing detail prevents safe or meaningful completion. Avoid unnecessary regeneration of already approved art.

For each asset create a brief: stable key; subject and gameplay meaning; family; source/model; aspect ratio; intended smallest display size; camera angle; materials; visual priority; alpha/background requirement; variants; destination. Specify what must NOT appear. Identify whether the asset is decorative, functional, catalog, or promotional.

## 4. Asset families and rendering specifications
Sizes below are working/export recommendations, not platform upload limits. Verify actual current target requirements before publishing. Generate at adequate resolution, preserve a master, and export smaller derivatives only when useful.

| Family | Master target | Typical display | Method and composition |
| --- | --- | --- | --- |
| Functional navigation symbols | 256–512 square | 24–48 px | Designed vector or raster; simple silhouette, consistent stroke, no text |
| Illustrated UI icons | 512–1024 square | 32–96 px | Image generation; isolated object, strong mass, minimal small detail |
| Food and recipe art | 512–1024 square | 64–160 px | Stylized illustration or actual dish render; consistent plate and viewing angle |
| Furniture catalog | 512–1024 square | 64–160 px | Render actual game model, neutral studio lighting, consistent camera and scale |
| Upgrade icons | 512–1024 square | 48–112 px | One object or tightly grouped metaphor, visually distinct tiers |
| Gamepass / perk art | 1024 square | 80–256 px | Original hero object depicting the actual perk, with limited supporting motifs |
| Store bundle / event illustration | 1024+ at target ratio | varies | Intentional composition; keep text and pricing outside raster art |
| World decals / textures | match UV and material needs | varies | Seamless only when required; verify UV scale, edges, and material behavior |
| Logo / key art | project-defined | varies | Respect existing brand; do not replace without request |

### Family consistency
- Choose a visual anchor from an approved existing asset or first generated candidate. Record angle, light direction, outline weight, shading, saturation, margins, and background treatment.
- Functional icons: use consistent optical weight and simple geometric language; avoid mixing line icons and detailed illustrations in one navigation group.
- Illustrated icons: default three-quarter view, approximately 15–25 degrees downward, soft upper-left key light, limited palette per object, readable interior divisions, restrained contact shadow if needed.
- Furniture: prefer orthographic or near-orthographic three-quarter model renders. Use consistent azimuth/elevation, neutral illumination, fit by bounding box with padding, show actual colors/materials, and keep feet/edges in frame. Do not hallucinate furniture that differs from the purchasable model.
- Food: keep ingredients legible at small sizes, avoid excessive garnish and steam, respect the actual recipe identity. For example, nasi goreng should read as fried rice rather than generic noodles or soup.
- Gamepasses: show what the perk does. Auto collection could use a cash tray with a subtle collection motif; larger serving capacity could use a tray with multiple dishes. Do not add fake prices, fake platform branding, false rarity, or misleading rewards. Avoid manipulative urgency or purchase pressure.
- States: derive selected, disabled, locked, and hover presentation in UI when possible, not separate generated artwork. Use text or symbols for essential state information rather than color alone.

## 5. Tool routing and blocked-mode behavior
1. Inventory tools actually available in the session, project, or authorized connectors.
2. For original illustration, use a supported image generator or image-editing tool. If the session exposes an approved image-generation skill, follow its instructions and respect its permissions.
3. If image generation is unavailable but an authorized generator/API is configured, inspect its official documentation and use the supported workflow. Never assume access, spend money, install dependencies, or use secrets without permission.
4. For model thumbnails, use existing Roblox rendering/export tooling, a supported Studio workflow, or a legitimate offline renderer with the real model. If runtime ViewportFrame thumbnails fit the architecture, consider those rather than baking unnecessary images.
5. For simple interface symbols only, use a coherent original vector icon set or a licensed existing icon family. Rasterize if the consumer requires PNG.
6. If no suitable generator or model renderer is accessible, deliver a generation-ready brief/prompt and asset manifest, mark the affected assets BLOCKED, and keep existing artwork. Do not pretend that writing a prompt produced a PNG.

## 6. Generation workflow
### A. Establish the anchor
For a new family, generate one to three materially different candidates if tools and budget permit. Inspect the actual results, select the strongest candidate using the rubric, and use that approved anchor as a visual reference for subsequent images where the tool supports references. For an existing family, reuse its approved anchor. Avoid generating dozens of unrelated icons before establishing consistency.

### B. Construct a precise prompt
Use this template and replace every bracketed field:

```text
Create one original production-quality casual game asset for Food Dash.
Asset: [subject and gameplay meaning]. Family: [family].
Composition: isolated single focal object, centered optical mass, [view],
[padding]% clear margin, all important parts visible. Readable at [size] px.
Art direction: polished stylized 2.5D restaurant-management game artwork,
clean silhouette, coherent rounded forms, restrained highlights, warm materials,
soft upper-left light, deep cool accents, gentle dimensional shading.
Subject-specific detail: [recognizable geometry, materials, colors, count].
Match the supplied approved family anchor in camera, light, finish and scale.
Background: [true transparent alpha / specified solid or scene background].
Output: [aspect ratio, target resolution], standalone asset, no UI frame.
Exclude: lettering, numbers, prices, watermarks, unrelated objects, busy scene,
heavy shadows, oversaturated glow, clipped edges, duplicate objects, and
competitor logos or copied designs. [Additional subject-specific exclusions].
```
If the tool supports a negative prompt, place relevant exclusions there; otherwise keep them in the main prompt. Do not send unsupported parameters. For text-bearing artwork requested explicitly, verify spelling and consider adding typography separately using legitimate layout tools.

### C. Generate and iterate
Generate each standalone asset or a carefully controlled sheet only when the tool supports it and individual crops can be validated. Prefer individual outputs for complex artwork. Keep composition, lighting, aspect, and style consistent. On failure diagnose the specific defect (silhouette, angle, alpha, anatomy, semantic ambiguity, or lighting); modify only relevant prompt constraints or use targeted editing. Limit automatic retries to two per asset after the initial attempt unless the user authorizes more. Keep the best verified version. Do not loop indefinitely or lower standards to claim success.

### Example briefs
- Tip jar: clear rounded glass jar with a few golden coins and a simple teal band; readable silhouette; no text; transparent background; avoid sparkles obscuring glass.
- Waiter tray: silver cloche on a dark teal serving tray, optional simplified handle motif if relevant; three-quarter angle; no human anatomy unless needed.
- Drinks: three distinct juice glasses with fruit-colored contents, restrained straws, coherent group silhouette; no branding or text.
- Furniture: render the actual coastal dining table model with all legs visible; no invented features, no floor scene, consistent catalog camera.
- Auto collection gamepass: stylized stack of banknotes on a compact collection tray with a subtle circular arrow; no invented cash amount or implied payout.
- Shop navigation: compact shopping basket with distinctive handle; simplified shape suitable at 32 px; not a detailed storefront scene.

## 7. Post-processing and export
Use non-destructive processing and preserve the original master. Prefer true alpha from the generator when supported. If background removal is necessary, use a suitable segmentation or editing method and inspect its result. Do not indiscriminately remove white pixels from objects such as plates, glass, or chef hats. A checkerboard pattern baked into RGB is not transparency.

For isolated icons, target roughly 8–12% clear padding on each side (adjust for optical balance). Maintain aspect ratio and do not stretch. Crop excess empty space based on alpha bounds, then pad consistently. Avoid cutting off thin handles, leaves, steam, or meaningful shadows. Use high-quality resampling and check edges against cream, navy, and teal backgrounds. Preserve smooth antialiasing and avoid light/dark matte halos. Use sRGB for normal color images; handle data textures according to their material pipeline. Export PNG with RGBA for transparent artwork; use RGB PNG or suitable supported compressed format for opaque art. Never upscale low-detail output and call it a high-resolution master.

Avoid oversized runtime assets. Select the smallest export that preserves clarity for its largest real display size and target device density. Keep masters separate from runtime exports when repository policy permits. Do not introduce a sprite atlas unless the existing loader supports its rect coordinates, padding, filtering, and maintenance. For atlases, validate every crop and prevent edge bleeding.

## 8. Quality gate (required)
Inspect the actual image using available vision/image-viewing tools. Inspect a contact sheet at uniform scale and the icon at its minimum expected display size. If visual inspection is unavailable, mark VISUAL REVIEW REQUIRED; automated checks alone do not establish artistic quality.

Score each criterion 0–2: 0 fails, 1 acceptable with caveat, 2 production quality.

| Criterion | 2-point standard |
| --- | --- |
| Semantics | Immediately communicates the actual item/perk |
| Silhouette | Distinct and identifiable at target minimum size |
| Composition | Balanced, centered, consistent padding, no clipping |
| Style | Matches approved family anchor and Food Dash identity |
| Craft | Clean shapes, coherent perspective, lighting and materials |
| Small-size clarity | Important features survive resizing |
| Technical integrity | Correct format, alpha, dimensions and usable edges |
| Originality and accuracy | Original/licensed, represents actual item, no misleading elements |

Acceptance: at least 14/16, no zero, and full points for semantics, technical integrity, and originality/accuracy. Scores are review judgments, not evidence of actual user testing. Reject or fix images with watermarks, baked checkerboards, obvious generation artifacts, wrong object counts, accidental text, incorrect model representation, or unreadable silhouettes, regardless of score. Do not score images you have not visually reviewed. User approval takes precedence for subjective style, not technical integrity or rights requirements.

Automated checks where possible: image decodes successfully; exact expected aspect/dimensions; alpha channel exists when required and contains meaningful transparency; nonempty visible area; bounding box within padding tolerance; file size reasonable; duplicate hashes flagged; manifest references real files. Check for fully transparent/opaque accidental output. Inspect suspicious duplicate thumbnails manually. Generate a review sheet labeled with stable keys and preview sizes; labels belong on the review sheet, not on shipped icons.

## 9. Repository integration and Roblox
Follow existing project conventions before introducing paths. If none exist, use a structure such as `assets/images/{ui,food,furniture,upgrades,gamepasses,promotions,textures}/` with stable lowercase snake_case filenames. Keep temporary candidates out of runtime imports. Do not overwrite a working asset without a recoverable change. Respect version-control and ignore policies; avoid committing credentials, caches, huge intermediates, or unrelated changes.

Roblox ImageLabel/ImageButton artwork generally needs an accessible Roblox-hosted asset reference at runtime; a local PNG alone does not establish a published image ID. Use the project's real import/publishing pipeline, verify current official Roblox requirements if publishing, and only upload with permission. Record moderation/availability status when applicable. Never fabricate `rbxassetid://` values. Preserve valid existing IDs while replacements await upload. For model previews, use project-supported ViewportFrame/WorldModel rendering when appropriate and test device performance.

Integrate via the existing asset registry or a centralized mapping; do not scatter magic IDs across scripts. Maintain semantic names. Use appropriate ScaleType and aspect constraints to avoid stretching; preserve intended layout and transparency. Test hover/disabled states and contrast on real UI surfaces. Keep all text labels, accessibility cues, pricing, purchase prompts, and gameplay logic separate from the artwork. Do not change product IDs or monetization behavior while replacing icons.

## 10. Manifest and delivery contract
Create or update a machine-readable manifest when the project permits; do not invent an incompatible schema if one exists. Example record (illustrative, not a completed asset):

```json
{
  "key": "upgrade_tip_jar",
  "family": "upgrades",
  "source": "original_generated",
  "master": "assets/masters/upgrade_tip_jar.png",
  "export": "assets/images/upgrades/upgrade_tip_jar.png",
  "dimensions": [512, 512],
  "alpha": true,
  "minimum_display_px": 48,
  "style_anchor": "food_dash_upgrade_v1",
  "roblox_asset_id": null,
  "status": "planned",
  "review_score": null,
  "notes": "Example only; replace with verified values."
}
```
Use statuses planned, generated, visual_review_required, rejected, approved_local, uploaded, integrated, blocked as appropriate. Record provenance and license for third-party assets. Store prompts and reproducible settings when available; never include secrets. Record actual file paths, not hypothetical ones, for completed work.

For each run deliver: requested assets and their status; actual output paths; contact sheet or previews when available; visual/technical review findings; integration changes and tests; upload requirements and unresolved blockers. Separate completed artwork from prompt-only deliverables. State any design assumptions. A generated file is not an integrated asset; an uploaded asset is not necessarily approved or usable. Do not declare completion until requested deliverables meet the applicable gates.

## 11. Regression and acceptance scenarios
Use these as repeatable tests of this skill:
- Request six navigation icons: output a visually coherent set, not six different art styles; inspect at 32 px.
- Request thumbnails for ten existing furniture models: prefer actual model rendering and verify correspondence to catalog entries.
- Request gamepass artwork: visual accurately communicates perk; no baked price, false entitlement, or unauthorized product changes.
- Generator unavailable: preserve working assets, provide briefs, report blocked; no programmatically drawn substitute masquerading as finished art.
- Transparent icon has white fringe or baked checkerboard: reject and fix before export.
- Existing upload pipeline unavailable: produce verified local PNGs if possible, leave IDs unchanged, and report upload pending.
- Mixed existing and new assets: match approved anchor and replace only requested files.

Final principle: a beautiful asset that is unreadable, misleading, inconsistent, or unusable in the actual game is not finished. A blocked honest delivery is better than a fake production asset.
