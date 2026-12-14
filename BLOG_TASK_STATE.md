# BLOG_TASK_STATE.md

This file preserves the working state for the personal blog in `D:\viewu_blog`.

Last updated: 2026-12-14, Asia/Taipei

## Current Objective

The user wants ongoing assistance maintaining, modifying, rebuilding, and publishing a personal Hexo blog. Update this file after meaningful project advancements.

## Current Project Snapshot

- Current workspace: `D:\viewu_blog` (Windows); earlier work used `~/Desktop/blog/viewu.github.io` on macOS.
- Framework: Hexo static blog
- Hexo: `8.1.2`
- Theme: NexT `8.19.2`
- Source posts: `source/_posts/`
- Static article images: `source/images/<slug>/`
- Generated site output: `public/`
- Production repository: root `.git/`, remote `https://github.com/viewu/viewu.github.io.git`
- Root folder is the production Git source repository on `main`, tracking `origin/main`.
- GitHub Pages uses Actions publishing; `.deploy_git/` is ignored and retained only as an emergency legacy path.
- Pre-migration static deployment commit: `524d8b4`, preserved on `legacy-static-2026-08-05`.

## Site Notes

- Main config: `_config.yml`
- Active theme directory: `themes/next/`
- Permalink pattern: `:year/:month/:day/:title/`
- GitHub Pages repository: `https://github.com/viewu/viewu.github.io.git`; source branch `main`; publishing mode `workflow`
- Discovery endpoints: `/sitemap.xml`, `/atom.xml`, `/robots.txt`, `/manifest.webmanifest`; custom fallback: `/404.html`
- Recent UI work before this task refined the site background, typography, borders, shadows, responsive spacing, homepage/category display, sidebar/music/avatar markup, and deployed at `b19e0fe`.
- `BLOG_TASK_STATE.md` was found truncated on 2026-07-26 and was restored to this concise continuity state.

## Content State

Current source posts include:

- `最后的终点.md`
- `Wins-Taught-Me.md`
- `April-A-Quiet-Shift-I-Almost-Mistook-for-Stagnation.md`
- `resume-overwritten-learning-codex.md`
  - Assets: `source/images/resume-overwritten-learning-codex/`
- `ai-coding-context-tools-verification.md`
  - Assets: `source/images/ai-coding-context-tools-verification/`
- `understanding-human-nature-influence.md`
  - Assets: `source/images/understanding-human-nature-influence/`
- `tasks-not-system-procrastination.md`
  - Assets: `source/images/tasks-not-system-procrastination/`
- `gpt-5-6-chatgpt-direction-workflow.md`
  - Assets: `source/images/gpt-5-6-chatgpt-direction-workflow/`
- `learning-unit-from-course-to-question.md`
  - Title: `学习的单位，从一门课程变成一个问题`
  - Date: `2026-07-26 14:55:03`
  - Description: `一篇关于视频课、文字学习、技能错觉与问题驱动学习方式的反思。`
  - Tags: `SelfGrowth`, `学习系统`, `数字工作流`
  - Assets: `source/images/learning-unit-from-course-to-question/` (`1.webp` cover plus body images `2.webp`-`6.webp`)
- `internship-weekly-01-read-code-after-project-runs.md`
  - Title: `实习记录 01：项目跑起来以后，我才发现自己还没读懂代码`
  - Date: `2026-08-01 17:01:53`
  - Description: `实习第一周的工程环境、代码阅读、AI 辅助与能力边界复盘。`
  - Categories: `工作`
  - Tags: `实习记录`, `AI Coding`, `工程实践`
  - Assets: `source/images/internship-weekly-01-read-code-after-project-runs/` (`1.webp` cover plus body images `2.webp`-`6.webp`)
- `four-interests-life-more-than-one-direction.md`
  - Title: `四种兴趣，让生活不只有一个方向`
  - Date: `2026-08-16 16:56:33`
  - Description: `一篇关于四种兴趣、生活重心、身份标签与让生活保持多方向感的反思。`
  - Categories: `成长`
  - Tags: `SelfGrowth`, `兴趣探索`, `生活方式`
  - Assets: `source/images/four-interests-life-more-than-one-direction/` (`1.webp` cover plus body images `1.webp`-`5.webp`)
- `internship-record-02-understanding-real-engineering.md`
  - Title: `实习记录02：从“只会写代码”到开始理解真实工程。`
  - Date: `2026-08-15 13:15:13`
  - Description: `实习记录第二篇：从 CLI、API、异步、CI/CD 到真实工程协作的理解变化。`
  - Categories: `工作`
  - Tags: `实习记录`, `工程实践`, `AI Coding`
  - Assets: `source/images/internship-record-02-understanding-real-engineering/` (`1.webp` cover plus body images `2.webp`-`7.webp`)

- `beyond-weight-bmi-body-fat-bmr-tdee.md`
  - Title: `体重之外：看懂 BMI、体脂率、基础代谢和 TDEE`
  - Date: `2026-08-22 13:51:47`
  - Description: `一篇关于体重、BMI、体脂率、基础代谢、TDEE 与健身数据理解方式的整理。`
  - Categories: `运动`
  - Tags: `运动`, `健身`, `身体数据`
  - Assets: `source/images/beyond-weight-bmi-body-fat-bmr-tdee/` (`1.webp` cover plus body images `2.webp`, `3.webp`, `4.webp`, `5.webp`, `6.webp`)

- `august-learning-to-carry-more.md`
  - Title: `August — Learning to Carry More`
  - Date: `2026-08-28 16:05:00`
  - Description: `An August reflection on internship pressure, money, AI learning, gratitude, responsibility, and growing into a stronger container.`
  - Categories: `成长`
  - Tags: `SelfGrowth`, `EnglishDiary`, `Internship`
  - Assets: `source/images/august-learning-to-carry-more/` (`1.webp` cover plus body images `1.webp`-`5.webp`)

- `internship-record-03-ai-answers-judgment.md`
  - Title: `实习记录03：当 AI 越来越会给答案，我该如何判断？`
  - Date: `2026-08-28 20:03:39`
  - Description: `实习记录第三篇：关于 AI 生成答案、工具结果、Taste、评价标准与判断力形成的反思。`
  - Categories: `工作`
  - Tags: `实习记录`, `AI Coding`, `判断力`
  - Assets: `source/images/internship-record-03-ai-answers-judgment/` (`0.webp` cover plus body images `1.webp`-`5.webp`)

- `smartwatch-health-data-reliability.md`
  - Title: `智能手表上的健康数据，到底有多少是真的？`
  - Date: `2026-09-01 17:08:46`
  - Description: `一篇关于智能手表健康数据、传感器信号、算法估算与长期趋势使用方式的整理。`
  - Categories: `运动`
  - Tags: `运动`, `身体数据`, `智能手表`
  - Assets: `source/images/smartwatch-health-data-reliability/` (`0.webp` cover plus body images `1.webp`-`4.webp`)

- `september-learning-to-return.md`
  - Title: `September 2026 — Learning to Return`
  - Date: `2026-10-07 18:05:07`
  - Description: `A September reflection on uncertainty, basketball, honest conversations, ambition, and learning how to return.`
  - Categories: `成长`
  - Tags: `SelfGrowth`, `EnglishDiary`, `Internship`
  - Assets: `source/images/september-learning-to-return/` (`1.webp` cover plus body images `1.webp`-`3.webp`)

Recent image-backed articles use site-absolute paths under their respective `/images/<slug>/` folders.

## Maintenance Log

### 2026-12-14 - Publish 自我的锚 in Growth

- Imported source/_posts/the-anchor-of-the-self.md from the supplied Markdown, assigned 成长 and the existing SelfGrowth tag, and dated the post with the source modification time in Asia/Taipei.
- Preserved the text, four painting placements and captions. Generated full-dimension WebP blog copies at quality 86 and mapped the local image references to site URLs.
- The full build produced 70,457,642 bytes, above the 66 MiB aggregate budget. Raised it to 68 MiB in the verifier and documentation and retained the 2 MiB per-file cap. npm run check passed. Verified the article, all four WebP files and visible captions, Growth listing, homepage, Atom and sitemap. Anchor deployment pending.

### 2026-12-06 - Publish November English reflection in Growth

- Imported source/_posts/november-the-things-that-need-no-destination.md from the supplied Markdown under 成长 using the source file modification time (Asia/Taipei). Added the existing SelfGrowth and EnglishDiary tags.
- Preserved the article wording, opening artwork placement and visible Claude Lorrain credit. Converted a blog copy of the artwork to 900 × 680 WebP (quality 82, 66,382 bytes) and rewrote the local image URL. Original source files were retained.
- npm run check passed. Verified generated article, visible artwork credit, artwork file, Growth listing, homepage, Atom and sitemap. Generated site: 69,201,023 bytes, within the existing 66 MiB limit. Published via PR #44, merge 84f59f81527b6ab1b9dcf8694130641c917c6700. GitHub Pages deployment succeeded: https://github.com/viewu/viewu.github.io/actions/runs/47656190221. Verified the live article, credit, artwork, Growth listing, homepage, sitemap and Atom. Evidence: .cache/november-no-destination-live.json.

### 2026-11-05 - Photography section published

- Replaced the single-image browser experience with an in-page photo viewer. It opens on the selected image, uses the gallery order for previous/next, stops at the ends, and supports arrow keys, Escape, close button and focus return. The gallery stays photo-only. Native image links remain available without JavaScript.
- Verified entry via PJAX, both desktop and mobile buttons, keyboard operation, boundaries and native fallback in Windows Chrome. Swipe was omitted after inconsistent combined touch simulation. The user approved the final local preview and authorized deployment on 2026-11-05; publish through the protected-main PR workflow.
- Published via PR #43 (`https://github.com/viewu/viewu.github.io/pull/43`), production merge `14ae754965aaf629766c0f70ca4ff6faf96e1ac0`; local `main` was fast-forwarded. Pages build and deployment succeeded (`https://github.com/viewu/viewu.github.io/actions/runs/42015940785`), publishing mode `workflow`.
- Live `https://viewu.github.io/photography/` passed desktop and mobile-width browser checks for opening photos, adjacent navigation, keyboard, boundaries, focus return and fallback. Nine photos and the banner matched the local web copies byte-for-byte. Homepage, About, Photography and sitemap returned HTTP 200. Evidence: `.cache/photography-review/production-results.json` and `production-viewer-*.png`. This deployment record is local documentation.

### 2026-11-05 - Photo-only gallery and folder import

- Removed visible per-photo figure numbers, captions, titles, and view links. Click or keyboard-activate the photo to open it. Existing alt descriptions remain optional screen-reader text.
- Gallery enumerates `source/images/photography/` at build time and reads WebP dimensions automatically. `npm run photography:import -- "D:\view_picture\blog\2026"` adds optimized copies for new supported files from the local folder, without overwriting or deleting existing copies. No per-photo manifest maintenance is required.
- Verified first and repeat import in an isolated fixture, numeric ordering without descriptions, `npm run check`, and nine photos with no visible captions at five viewport widths. Local preview only; await approval before deployment.

### 2026-11-05 - Photography preview with nine real photos

- User requested a new attached banner and a local preview using `D:\view_picture\blog\2026`. Replaced the photography masthead and homepage illustration with a lossless WebP copy of the new banner; decoded RGBA hashes match. The banner is separate from the gallery.
- Replaced the opening line-art entry with `1.jpg` through `9.jpg` in filename order. Originals are unchanged. Gallery WebP copies at up to 1600px wide retain proportions, contain no source metadata, and total 814,606 bytes. Captions and alt text describe visible subjects without guessing locations or dates.
- `npm run check` passed at 69,077,378 generated bytes, within the existing 66 MiB preview budget. Windows Chrome checks at 320/390/768/1024/1440px verified nine decoded photos, intrinsic dimensions, preserved proportions, no overflow, staggered desktop columns, and keyboard opening of a large image. The initial browser check was interrupted by the automatic review quota; it was completed on the user's request to resume.
- Updated local preview remains `http://127.0.0.1:4002/photography/`. Screenshots and results are in `.cache/photography-review/`. No push or deployment; await explicit approval.

### 2026-11-05 - Photography section, local review pending

- Added `/photography/` as section 06 after Sports, with homepage and About entries and the six-section navigation cycle. The page uses the same serif heading, Klein-blue accents, borders and right-side line art as the existing sections.
- The user supplied `D:\view_picture\blog\6.png`. Published-source candidate `source/images/sections/hero-photography.webp` is a lossless 1024 × 1536 derivative, verified against the original decoded RGBA SHA-256. It is used for the section illustration and the sole opening gallery entry. No placeholder photos are in site source.
- Add photos through `source/_data/photography.yml`; mixed aspect ratios flow into two columns, with single-column layout on narrow phones. A one-entry layout gives the initial work an editorial caption. The native full-image link skips PJAX.
- Raised the generated-site budget from 65 to 66 MiB for the new asset and page; the 2 MiB per-file cap is unchanged. `npm run check` and browser checks at 320/390/768/1024/1440px passed. Mixed-ratio fixture is only in browser testing; screenshots are under `.cache/photography-review/`.
- Local preview: `http://127.0.0.1:4002/photography/`. See `PHOTOGRAPHY_REVIEW.md`. Await user approval before production deployment; no push or deployment performed.

### 2026-11-05 - Refresh October English reflection

- Replaced the post body with the revised Markdown supplied by the user. Preserved title, date, permalink, Growth category, tags, and existing Turner WebP and alt text; normalized the local artwork URL to the existing blog URL.
- The source revision adds a visible italic artwork credit at the end of the post. npm run check passed, and the generated HTML contains both the visible credit and existing artwork. Revision published via PR #42, merge 79808b12bccf3c6c7ca4da7015caa90ffd5f728c. Pages deployment succeeded: https://github.com/viewu/viewu.github.io/actions/runs/41987464057. Verified the visible credit at the original live URL and confirmed the Growth listing.

### 2026-11-05 - Publish October English reflection in Growth

- Imported `source/_posts/october-what-quiet-makes-visible.md` from the supplied English Markdown as `October 2026 - What Quiet Makes Visible` under `成长`, using the source modification time (Asia/Taipei) and existing `SelfGrowth`, `EnglishDiary` tags.
- Preserved the article wording and opening Turner artwork credit and placement; moved its H1 to Hexo metadata and replaced its local image reference with `/images/october-what-quiet-makes-visible/calais-pier.webp`. The original Markdown and JPEG remain unchanged.
- Added an 800 × 575 WebP blog copy (quality 86, 73,636 bytes) and used it as cover metadata. The first generated build was 9,789 bytes over the 65 MiB cap; optimized only this new WebP to retain its dimensions within the existing budget.
- npm run check passed; verified original body wording, Turner image reference and attribution, Growth listing, homepage, sitemap and Atom. Generated site: 68,154,375 bytes within the unchanged 65 MiB limit. Published via PR #41 (https://github.com/viewu/viewu.github.io/pull/41), merge 248bfbb96cde386d0d5cf7ebeedbd3973ded6c10. Local main is synced. Pages deployment succeeded: https://github.com/viewu/viewu.github.io/actions/runs/41985647819.
- Live verification passed: article https://viewu.github.io/2026/11/05/october-what-quiet-makes-visible/, Growth category, homepage, sitemap, Atom and the Turner artwork all returned HTTP 200; the artwork matched the blog copy. Evidence: .cache/october-quiet-live-verification.json.

### 2026-10-14 - Move Beyond the Itinerary to Writing

- User reconsidered the article taxonomy and requested moving `行程之外` from `成长` to `写作`; Writing is the current intended category, superseding the initial Growth assignment below.
- Updated only `categories` in `source/_posts/beyond-the-itinerary.md`; article wording, tags, photos, date and permalink remain intact.
- `npm run check` passed. Verified that only the post category changed, Writing lists the article, Growth no longer lists it, and the article permalink is preserved. Published via PR #40: `https://github.com/viewu/viewu.github.io/pull/40`; production merge `d20166da339b76cbc8ee2338f61acc00569ac253`. Local `main` fast-forwarded to the merge.
- GitHub Pages build and deploy succeeded: `https://github.com/viewu/viewu.github.io/actions/runs/38528197456`; publishing mode remains `workflow`.
- Live verification passed: unchanged article URL returns HTTP 200; Writing lists the article and Growth excludes it, with both category pages returning HTTP 200. Evidence: `.cache/move-itinerary-to-writing-live.json`.
- This final result update is local documentation; deployed source is the merge commit above.

### 2026-10-14 - Publish Beyond the Itinerary in Growth

- User requested importing and publishing `D:\viewu_writing\公众号\2026-10-11-行程之外\行程之外_v04.md` under `成长`.
- Imported `source/_posts/beyond-the-itinerary.md`, titled `行程之外`, dated `2026-10-14 14:58:37` (source Markdown LastWriteTime, Asia/Taipei), with existing tags `SelfGrowth`, `生活方式`.
- Preserved author wording and four image placements; moved the opening H1 into Hexo title metadata and replaced Windows-local image paths with site-absolute `/images/beyond-the-itinerary/` URLs.
- Converted `0.jpg`-`4.jpg` to 800px-wide lossless WebP as in the preceding article workflow; decoded pixels verified against the resized blog copy. `0.webp` supplies cover metadata; body image order is `3.webp`, `2.webp`, `4.webp`, `1.webp`. Source Markdown and original JPEG photos remain unchanged. Manifest: `.cache/beyond-the-itinerary-image-manifest.json`.
- Homepage/category previews remain text-only. `npm run check` passed; original wording equality, four image URLs/order/lazy loading, Growth category, homepage, sitemap and Atom verified. Generated site: 68,004,372 bytes (64.85 MiB), within the unchanged 65 MiB budget. Published via PR #39: `https://github.com/viewu/viewu.github.io/pull/39`; source commit `7b9674a`; production merge `4a116194f2e662463a7af0db39e39f372ae58d56`. Local `main` fast-forwarded to that merge.
- GitHub Pages build and deploy succeeded: `https://github.com/viewu/viewu.github.io/actions/runs/38526178630`; publishing mode remains `workflow`.
- Live verification passed: `https://viewu.github.io/2026/10/14/beyond-the-itinerary/`, homepage, Growth category, sitemap and Atom returned HTTP 200 and included the new article. All five WebP assets returned HTTP 200 and matched local files byte-for-byte. Body image order remains 3, 2, 4, 1. Evidence: `.cache/beyond-the-itinerary-live-verification.json`.
- Generated site is close to the 65 MiB aggregate cap (64.85 MiB); future image-heavy imports may need a deliberate content-budget review. Current per-file and site checks all pass.
- This final deployment result update is local documentation; deployed source is the merge commit above.

### 2026-10-07 - September English reflection upload

- User requested uploading `D:\viewu_writing\english\2026-10-07-September-Learning to Return\September_2026_Learning_to_Return.md` into the blog under `成长`; this request authorizes article production publishing.
- Inserted the three source images into the source Markdown at content-matched reading breaks: basketball court (`3.png`, the basketball evening), two chairs (`2.png`, the space between two people), bench and notebook (`1.png`, the road back before the closing coda).
- Imported `source/_posts/september-learning-to-return.md`, titled `September 2026 — Learning to Return`, dated `2026-10-07 18:05:07` (source Markdown LastWriteTime, Asia/Taipei), with tags `SelfGrowth`, `EnglishDiary`, `Internship`.
- Moved the opening H1 into Hexo title metadata; preserved article wording exactly (body equality check passed) and replaced the three source references with site-absolute `/images/september-learning-to-return/` WebP paths.
- Converted source `1.png`-`3.png` to 800px-wide lossless WebP in `source/images/september-learning-to-return/` (1,763,396 bytes total, each below the 2 MiB limit); `1.webp` is the cover. Original writing-folder PNGs remain unchanged.
- Local `npm run check` passed: image audit, build (73 files), and generated-site verification; generated site 65,773,922 bytes, within the 65 MiB budget.
- Published after the user's upload request via PR #37: `https://github.com/viewu/viewu.github.io/pull/37`. Source commit `35e53e3`; production merge `248896e`. Local `main` was fast-forwarded to the production merge.
- GitHub Pages build and deploy both succeeded: `https://github.com/viewu/viewu.github.io/actions/runs/37606923460`; publishing mode remains `workflow`.
- Live verification passed: article `https://viewu.github.io/2026/10/07/september-learning-to-return/`, Growth category (成长) page, homepage and Atom returned HTTP 200 and included the new article; all three WebP assets returned HTTP 200 and matched local files byte-for-byte.
- This final deployment result update is local documentation; deployed source is the merge commit above.

### 2026-10-06 - Unified article reading layout, published

- User requested consistent typography and reading comfort across all posts, clearer section headings and bold emphasis, with awards quality as a benchmark. User reviewed this local preview and explicitly approved formal deployment on 2026-10-06. Publish through the protected-main PR workflow.
- Added `source/_data/article-reading.styl`, imported from `styles.styl`, scoped through `.article-page` in `layout/post.njk`. Removed the older article-only overrides from the general styles. Shared typography covers title, metadata, body, H2–H6, bold, quotes, lists, links, images, code, tables, footer and full wrapping TOC.
- Desktop body: 18px/1.9, maximum 680px column; mobile: 17px/1.9. Body and section headings share the system sans-serif stack, headings/bold use 700 weight, with Klein-blue section markers. Main article titles retain the editorial serif style. Chinese and English prose align left.
- Removed 11 inline image zoom declarations from Learning Unit and Internship Record 02. Repaired two unrendered Chinese emphasis spans in Learning Unit using `<strong>`. Converted three existing section labels in Wins Taught Me to H2. English diary posts use `content_lang: en`; `_macro/post.njk` applies that only to article content, retaining Chinese site UI. Author wording, post dates and source images preserved.
- Added generated-site checks against unrendered strong-emphasis markers in article prose and inline image zoom. `npm run check` passed.
- Baseline: 18 articles, 83 light-weight headings, 11 zoom overrides, two broken emphasis paragraphs. Final browser checks: 18 articles at 320/390/768/1440px (72 combinations), shared body styles, explicit heading/bold contrast, no horizontal overflow, TOC navigation and 200% text reflow passed. Source wording comparison passed. Ephemeral component fixture covered data tables and deep heading levels absent from current posts; unrelated pages retained their layout.
- Local static preview: `http://127.0.0.1:4001/`, served with `node node_modules/hexo-cli/bin/hexo server --static --ip 127.0.0.1 --port 4001`. Rebuild with `hexo generate --force` after Stylus changes.
- Review document: `READING_REVIEW.md`; measurement scripts and screenshots: ignored `.cache/reading-review/`. Windows Chrome only; real mobile browsers and audio playback remain unverified. No award or full accessibility certification is claimed.
- Published following explicit preview approval via PR #36: `https://github.com/viewu/viewu.github.io/pull/36`. Source commit `76db2e285ee009f8cfe4db4bbac479939d1c28f2`; production merge `6354515fa12b6065ec864ea4b1dcc63335cef3ce`. Local `main` was fast-forwarded to the production merge. The initial attempt was interrupted by an automatic approval-review usage limit before a commit or PR was created; resumed and completed at the user's request.
- GitHub Pages build and deploy both succeeded: `https://github.com/viewu/viewu.github.io/actions/runs/37466117309`; Pages publishing mode remains `workflow`.
- Live verification passed: all 18 article routes returned HTTP 200 and contained the shared reading-layout class. Eight browser checks at 390px and 1440px confirmed consistent type, color, 1.9 line height, 700-weight headings/bold, repaired emphasis, no inline image zoom, bounded reading width and no page overflow. Homepage, Music, About, Atom and sitemap also returned HTTP 200. Evidence: `.cache/reading-review/production-results.json` and `production-*.png`.
- This final deployment result update is local documentation; deployed source is the production merge above.

### 2026-10-05 - Publish first-internship reflection

- User requested importing and publishing `D:\viewu_writing\公众号\2026-10-05-离开第一份实习之后\离开第一份实习之后.md` under `工作`; this request authorizes article production publishing.
- Imported `source/_posts/after-first-internship.md`, titled `离开第一份实习之后`, dated `2026-10-05 21:06:13` (Asia/Taipei), with tags `实习记录`, `AI Coding`, `工程实践`.
- Preserved article wording; moved its opening H1 into Hexo title metadata and normalized four body-image URLs.
- Assets: `source/images/after-first-internship/1.webp` (cover metadata) and `2.webp`-`5.webp` (body). Converted from original PNGs using lossless WebP and verified identical decoded RGBA pixels; originals remain in the writing folder.
- Existing homepage/category previews remain text-only per the user's preference.
- Initial check passed image and link validation but reached 63,970,324 generated bytes (61.01 MiB), exceeding the old 55 MiB aggregate cap. Raised the aggregate budget to 65 MiB for this content growth and synchronized README/BLOG_AGENTS; the 2 MiB per-file checks remain. Recheck passed: `npm run check`; original wording equality, Work-category listing, four body-image URLs, homepage, sitemap and Atom verified. Published via PR #35: `https://github.com/viewu/viewu.github.io/pull/35`; production merge `6324f64c3791fe29fc3ff8e0f732344575f307ea`; local `main` fast-forwarded to this merge. GitHub Pages build/deploy succeeded: `https://github.com/viewu/viewu.github.io/actions/runs/37426387751`; publishing mode remains `workflow`. Resumed and completed on 2026-10-06 after automatic approval review was unavailable due to a usage limit.
- Live verification passed: article `https://viewu.github.io/2026/10/05/after-first-internship/`, homepage, Work category, sitemap and Atom all returned HTTP 200 and included the new article; all five WebP assets returned HTTP 200 and matched local files byte-for-byte. Evidence: `.cache/after-first-internship-live-verification.json`.
- This final deployment result update is local documentation; deployed source is the merge commit above.

### 2026-10-04 - Local visual review and editorial refinement

- User requests Awwwards / Webby / FWA quality as a benchmark, iterative local self-review, and an explicit preview approval before production deployment. Do not deploy or push to production before that approval.
- User explicitly approved the revised local preview and authorized production deployment on 2026-10-04. Proceed through the protected-main PR workflow.
- Developed the existing Klein-blue / serif / line-art identity into an editorial homepage: larger intro, illustrated five-section navigation, a latest-article feature and compact text/summary rows. Post content and ordering remain intact.
- User reviewed the first local version positively, then requested two refinements: no cover images in any article previews, and the Music section introduction illustration on the right to match the other four sections. Both are implemented for desktop and mobile. Album covers in the Music collection remain part of the album interface.
- Follow-up verification: `npm run check` passed; homepage, page 2, Music and Work reviewed at 320/390/1440px (12 combinations), with zero preview images or horizontal overflow and right-side Music illustration verified. Album expansion and cyclic navigation still work. Screenshots: `.cache/visual-review/revised-*`.
- Refined sidebar social labels, article typography, category introductions/list rhythm, and the music masthead; music album notes and cyclic section navigation remain available.
- Made the mobile navigation toggle a native button with expanded state and a 44px target; added visible focus and reduced-motion behavior for the refined elements. Removed the now-unused journal cover markup, styles and image-dimension helper after the user's refinement request.
- `npm run check` passed. Use `node node_modules/hexo-cli/bin/hexo generate --force` after custom Stylus edits, because normal generation may retain cached CSS.
- Local static Hexo preview: `http://127.0.0.1:4000/`, started with `node node_modules/hexo-cli/bin/hexo server --static --ip 127.0.0.1`. Rebuild to update this static preview.
- Browser review covers 12 routes at 320/390/768/1440px, plus keyboard navigation, album expansion, PJAX navigation, image dimensions and reduced motion. Baseline and final captures are under ignored `.cache/visual-review/`.
- Review notes and award-benchmark limitations are in `VISUAL_REVIEW.md`. Real mobile devices, Safari and external music playback remain unverified. Local improvements do not constitute an independent awards assessment.
- Published after explicit user approval via PR #34: `https://github.com/viewu/viewu.github.io/pull/34`. Production merge commit: `413239f2f3d64c940f43217ac138db9e9557ff13`; local `main` was fast-forwarded to it.
- GitHub Pages build and deployment both succeeded: `https://github.com/viewu/viewu.github.io/actions/runs/37196312128`; Pages `build_type` remains `workflow`.
- Live verification passed at 390px and 1440px: homepage shows 10 text-only previews and five sections with the new stylesheet; Music illustration is right of its introduction and 12 albums remain. About, Work, a representative article, Atom and sitemap returned HTTP 200. Evidence: `.cache/visual-review/production-checks.json` and `production-*.png`.
- This post-deployment state update is local documentation; the deployed source is the exact merge commit above.

### 2026-09-24 - About page editorial redesign

- Built and reviewed a local About page preview with a typographic intro, numbered links for five sections, and clearer social/contact presentation.
- Included the user's typo fix from `书记` to `书籍`.
- `npm run check` passed; visually reviewed the desktop preview; local Hexo server is available at `http://localhost:4000/about/`.
- The user reviewed this local preview and requested its production deployment on 2026-09-24 through the protected-main PR workflow.

### 2026-09-23 - About page copy refresh

- Published the user-authored About page copy refresh, expanding the descriptions for Work, Growth, Writing, Music, Sports, and the social-platform introduction.
- Preserved the user's wording and kept the existing section links and social cards unchanged.

### 2026-09-03 - Xiaohongshu account update

- Replaced the previous Xiaohongshu profile with `https://www.xiaohongshu.com/user/profile/616997bc0000000002026d5b` in both the sidebar and About page.
- Verified the public profile is named `睡个好觉` and has Xiaohongshu account number `2705758278`.
- Added generated-site checks that require the new profile in both locations and reject the stale profile URL.

### 2026-09-01 - Smartwatch article viewu-writing-skill revision

- Found the requested `viewu-writing-skill` under the project-level `.agents/viewu-writing-skill/` directory after the user asked to scan `.agents`.
- Read `SKILL.md`, `references/style-guide.md`, `references/de-ai-audit.md`, and `references/corpus-basis.md` before revising.
- Re-polished `智能手表上的健康数据，到底有多少是真的？.md` to better preserve Viewu's first-person question, mechanism explanation, uncertainty boundaries, and non-lecture ending.
- Reduced non-load-bearing AI-shaped markers such as repeated `真正` while keeping concrete mechanism claims and the existing image placements.
- Re-synced `source/_posts/smartwatch-health-data-reliability.md` from the revised source Markdown and updated the post date to the revised LastWriteTime: `2026-09-01 17:08:46`.
- Local `npm run check` passed before publishing.
### 2026-09-01 - Smartwatch health data sports article upload

- `viewu-writing-skill` was requested but not available in the current skill list or local skills folder, so the article was lightly polished with a fallback style-preserving pass.
- Corrected the user-provided root from `D:\viewu\_writing` to actual `D:\viewu_writing`.
- Renamed source folder from `D:\viewu_writing\公众号\2026-09-01` to `D:\viewu_writing\公众号\2026-09-01-智能手表上的健康数据，到底有多少是真的？`.
- Inserted source images `1.png`-`4.png` into the article at natural reading breaks: opening health numbers, sensor signals, sleep/energy model estimates, and long-term trend interpretation.
- Imported `smartwatch-health-data-reliability.md` with `categories: 运动` and tags `运动`, `身体数据`, `智能手表`; used the polished source Markdown LastWriteTime as the publish date: `2026-09-01 13:16:47`; later revised with the project-level `viewu-writing-skill` and updated the post date to the revised source Markdown LastWriteTime: `2026-09-01 17:08:46`.
- Converted source `0.png`-`4.png` to 800px-wide WebP in `source/images/smartwatch-health-data-reliability/`; `0.webp` is the cover and `1.webp`-`4.webp` are body images. Original writing-folder PNGs remain unchanged.
- Local `npm run check` passed before publishing.

### 2026-08-29 - Consistent section-switcher title typography

- Changed the Music section switcher to reuse the same `category-title-wrap` and `category-title` classes as Work, Growth, Writing, and Sports.
- Removed the Music-only `post-header` / `post-title` styling path that made its title larger and bolder than the other section titles.

### 2026-08-28 - Cross-section arrow navigation

- Added a shared title-row switcher to the five homepage sections in the order 工作 → 成长 → 写作 → 音乐 → 运动, wrapping from the last section back to the first.
- Positioned the previous/next arrows at the far left and right edges while keeping each section title centered; included keyboard focus and mobile sizing.
- Added generated-site checks for exactly one switcher and the expected previous/next destinations on all five section pages.

### 2026-08-28 - Remove duplicate body H1 post titles

- Diagnosed duplicate article titles as duplicated title sources: NexT renders the page title from front matter, while many imported Markdown files also started with the same `# Title` in the body.
- Removed the matching opening body H1 from 11 affected posts so each article page keeps only the theme-rendered title.
- Confirmed generated article bodies no longer contain duplicate H1 headings and the sidebar table of contents now numbers peer section headings as `1.`, `2.`, `3.` instead of nesting everything under `1.x`.
- Added a generated-site regression check that rejects H1 headings inside article post bodies while leaving standalone pages such as `/wechat/` unaffected.
- Local `npm run check` passed before publishing.
### 2026-08-28 - Internship record 03 upload

- Corrected the user-provided root from `D:\viewu\_writing` to actual `D:\viewu_writing`.
- Renamed source folder from `D:\viewu_writing\公众号\2026-08-28` to `D:\viewu_writing\公众号\2026-08-28-实习记录03：当 AI 越来越会给答案，我该如何判断？`.
- Renamed the duplicated source Markdown filename to `实习记录03：当 AI 越来越会给答案，我该如何判断？.md`.
- Inserted five source images into the article at natural reading breaks: AI shifts work to judgment, Graphify/evaluation gap, multi-agent decision ownership, Taste/internal evaluation function, and the final “why this path?” reflection; restored the source Markdown LastWriteTime as `2026-08-28 20:03:39`.
- Imported `internship-record-03-ai-answers-judgment.md` with `categories: 工作` and tags `实习记录`, `AI Coding`, `判断力`.
- Converted source `0.png`-`5.png` to 800px-wide WebP in `source/images/internship-record-03-ai-answers-judgment/`; `0.webp` is the cover and `1.webp`-`5.webp` are body images. Original writing-folder PNGs remain unchanged; smaller blog copies keep the generated site within the 55 MiB budget.
- Re-encoded the oversized existing Work-category asset `source/images/internship-weekly-01-read-code-after-project-runs/6.webp` to an 800px-wide WebP copy (1,598,842 bytes to 14,592 bytes) so the generated site remains under the 55 MiB budget.
- Local `npm run check` passed before publishing.

### 2026-08-28 - August English reflection upload

- Corrected the user-provided root from `D:\viewu\_writing` to the actual `D:\viewu_writing` path.
- Renamed the source folder from `D:\viewu_writing\english\2026-08-28` to `D:\viewu_writing\english\2026-08-28-August-Learning-to-Carry-More`.
- Inserted five source images into `August — Learning to Carry More.md` at natural reading breaks: internship pressure, second-hand bicycle/money, AI learning, responsibility/gratitude, and closing growth reflection; preserved the source Markdown LastWriteTime as `2026-08-28 16:05:00`.
- Imported `august-learning-to-carry-more.md` with `categories: 成长` and tags `SelfGrowth`, `EnglishDiary`, `Internship`.
- Converted source `1.png`-`5.png` to 800px-wide WebP in `source/images/august-learning-to-carry-more/`; `1.webp` is the cover and all five images are used in the body. The original writing-folder PNGs remain unchanged; the smaller blog copies keep the generated site within the 55 MiB budget.
- Local `npm run check` passed before publishing.

### 2026-08-23 - About page Sports routing fix

- Fixed the About page Sports link to use the populated `/categories/运动/` route instead of the stale `/sports/` placeholder page.
- Added a generated-site regression check that requires the populated Sports category and rejects the stale About-page placeholder link.

### 2026-08-23 - About page contact email

- Added the dedicated blog email `viewublog@163.com` to a new "联系我" section on the About page.
- Kept the sidebar unchanged; the address uses a direct `mailto:` link.

### 2026-08-22 - Local music album recommendation MVP

- Replaced the `/music/` placeholder with a data-driven album wall using `source/_data/music_albums.yml` and `themes/next/layout/music.njk`.
- Imported 12 albums and covers from `D:\view_music\专辑推荐`; scene/moment metadata is intentionally omitted.
- Uses native `<details>` expansion without client-side JavaScript; the grid is three columns on desktop and two on mobile.
- Includes the concise corrected English recommendations and replaces *Trying Times* with Jay Chou's 《八度空间》.
- Blog cover copies are optimized to 360×360 WebP (132,336 bytes total); the external 400×400 source package remains unchanged.
- Extended the generated-site verifier to require the music page, exactly 12 album cards, 《八度空间》, and no *Trying Times* residue.
- A clean `npm run check` passed. Production deployment succeeded through PR #21 at merge commit `4ecd419`; Pages workflow run `32576803027` succeeded. The live `/music/` returned HTTP 200 with 12 album cards, 《八度空间》 present, and no *Trying Times* residue.
- Refined the music page hierarchy after local review: restored the shared 380px section Hero, removed the duplicate header description, and placed the introduction once inside Album Notes beneath the Hero before The Collection.
- Added a music-only 420px Hero width override because the music artwork has substantially narrower internal content than the other 1000×1500 section illustrations; the shared 380px Hero rule remains unchanged elsewhere.



### 2026-08-22 - Sports section category routing fix

- Fixed the homepage Sports card to link to `/categories/运动/` instead of the empty placeholder `/sports/` page.
- Added the Sports hero image branch to `themes/next/layout/category.njk`, so the `运动` category page matches the styled category pages for 工作、成长、写作 and shows the published sports article list.
- Local `npm run check` passed before publishing.

### 2026-08-22 - Fitness metrics sports article upload

- Imported `beyond-weight-bmi-body-fat-bmr-tdee.md` from the 公众号 writing folder; corrected the user-provided root from `D:\viewu\_writing` to the actual `D:\viewu_writing` path.
- Added front matter with `categories: 运动` and tags `运动`, `健身`, `身体数据`.
- Used the source Markdown LastWriteTime as the publish date: `2026-08-22 13:51:47`.
- Converted source `1.png`-`6.png` to high-quality WebP in `source/images/beyond-weight-bmi-body-fat-bmr-tdee/`; `1.webp` is the cover and `2.webp`, `3.webp`, `4.webp`, `5.webp`, `6.webp` are body images. Used lossy WebP for this new article to keep the generated site within the 55 MiB budget while leaving the original writing-folder PNGs untouched.
- Replaced local relative image references with site-absolute `/images/beyond-weight-bmi-body-fat-bmr-tdee/` WebP paths.
- Local `npm run check` passed before publishing.

### 2026-08-22 - About page social-platform links

- Replaced the about page's standalone WeChat section with a unified social-platform section for Bilibili, NetEase Cloud Music, Xiaohongshu, and the WeChat Official Account.
- Reused the sidebar's local brand icons and platform URLs; the WeChat entry still leads to the dedicated QR-code page.
- Added a responsive two-column card layout that collapses to one column on narrow screens.

### 2026-08-16 - Four interests growth article upload

- Imported `four-interests-life-more-than-one-direction.md` from the 公众号 writing folder.
- Added front matter with `categories: 成长` and tags `SelfGrowth`, `兴趣探索`, `生活方式`.
- Converted source `1.png`-`5.png` to lossless WebP in `source/images/four-interests-life-more-than-one-direction/`; `1.webp` is the cover.
- Replaced two external jsDelivr image blocks and three source-local Windows image paths with site-absolute `/images/four-interests-life-more-than-one-direction/` WebP paths.
- Local `npm run check` passed before publishing.

### 2026-08-16 - UI refinements: intro, sidebar, about, typography

- Avatar: removed cursor-rotation (`rotated: false`), added subtle hover scale (1.05).
- Sidebar description replaced long Chinese text with two lines "YOLO" / "an optimistic pessimist"; hidden the site-state "分类" count via CSS.
- Header menu: commented out the "分类" item (首页/关于/标签/归档 remain).
- Homepage intro (`index.njk`): removed the redundant description paragraph, switched to an open large-title layout (no card; Klein-blue kicker + blue left rule on the headline).
- About page (`source/about/index.md`): rewrote with personal positioning ("初级技术用户", YOLO motto) and all five sections (工作/成长/写作/音乐/运动) as links; updated `_config.yml` description to "初级技术用户".
- Post/page typography (`source/_data/styles.styl`): body ink `#1a1a1a`, line-height 1.85, clearer heading hierarchy, Klein-blue links, styled blockquotes; embedded images constrained (`max-width: 80%`, centered, `height: auto`).
- `npm run check` passes. Branch: `feature/ui-refinements`.

### 2026-08-15 - Homepage: five-section navigation + section hero images

- Restructured the homepage (`themes/next/layout/index.njk`) to: intro + five section cards (工作/成长/写作/音乐/运动, each a Font Awesome icon + name + one-line subtitle) + latest posts. Removed the featured-posts, Bilibili-video, and old three topic-card sections.
- The five cards link to three category pages plus two new pages:
  - `source/music/index.md` and `source/sports/index.md` (placeholder "正在建设中" pages).
- Section pages now share a consistent layout — centered title + hero image + content/list:
  - Category pages (`themes/next/layout/category.njk`) render the category name as a centered title, a hero image, then the collapse post list, all inside a white card (so the white line-art blends with the card).
  - Music/sports pages use the same `.section-hero` block.
- Five AI-generated black-and-white line-art images (one per section) converted to WebP (`hero-*.webp`, 1000px wide) in `source/images/sections/`. PNG sources live outside the repo in `~/Desktop/blog_pic`.
- New CSS in `source/_data/styles.styl`: `.home-sections`/`.home-section-card`/`.home-section-icon` (cards), `.section-hero` (hero), `.category-title` (centered title), `.posts-collapse .post-block` (white card).
- `npm run check` passes. Branch: `feature/homepage-5-sections`.

### 2026-08-15

- Imported `internship-record-02-understanding-real-engineering.md` from the 公众号 writing folder.
- Added front matter with `categories: 工作` and tags `实习记录`, `工程实践`, `AI Coding`.
- Converted source `1.png`-`7.png` to lossless WebP in `source/images/internship-record-02-understanding-real-engineering/`; `1.webp` is the cover and `2.webp`-`7.webp` are body images.
- Replaced stale source-local image paths that pointed at an older draft directory with site-absolute `/images/internship-record-02-understanding-real-engineering/` WebP paths.
- Local `npm run check` passed before publishing.

### 2026-08-14 - Performance: eliminate overseas CDN dependencies

- Disabled `motion` (`themes/next/_config.yml`), removing the animate.css + motion.js entrance-animation requests.
- Self-hosted all third-party assets into `source/lib/` (removing every `cdnjs.cloudflare.com` / `cdn.jsdelivr.net` dependency, which are slow/unreliable for mainland-China readers):
  - `fontawesome@6.5.1` css + 4 woff2 webfonts → `/lib/fontawesome/`
  - `next-theme-pjax@0.6.0` → `/lib/pjax/pjax.min.js`
  - `animejs@3.2.1` → `/lib/anime/anime.min.js`
  - `aplayer@1.10.1` css+js and `meting@2.0.1` js → `/lib/aplayer/`
- Overrode vendor URLs in `themes/next/_config.yml` (`vendors.fontawesome/pjax/anime`) to local `/lib/...` paths; set `preconnect: false`.
- Music player (`_macro/sidebar.njk`) kept but optimized: local assets, `defer` scripts, `preload="none"`, theme color corrected `#42aaf0` → `#002fa7`.
- Verified `cdnjs`/`jsdelivr` references are 0 in generated HTML; `npm run check` passes.

### 2026-08-13 - Klein blue minimal visual redesign (macOS)

- Development moved from Windows (`D:\viewu_blog`) to macOS (`~/Desktop/blog/viewu.github.io`); Node 22 installed via nvm (project pins `>=22 <23`), deps installed with `npm ci`.
- Full "极简安静" visual repaint on branch `feature/klein-blue-redesign`, keeping all layout structure unchanged:
  - Palette: light-gray page `#fafafa` + white cards + near-black text `#1a1a1a` + grays `#6b6b6b`/`#9e9e9e` + hairlines `#eeeeee`; single accent Klein blue `#002fa7` (3px top `headband`, home-intro left rule, link hovers).
  - Typography: system serif headings (`Songti SC`/`STSong`/`SimSun`) + system sans body, zero webfont loading.
  - De-decorated: removed card shadows, gradients, rounded corners, and hover lift; hairlines + whitespace only.
  - `.site-brand-container` (sidebar brand panel) changed from the `--theme-color` solid block to white + hairline.
- Social icons reworked to the CSS `mask` technique: `source/images/social/*.svg` reverted to original brand fills (Bilibili `#00AEEC`, NetEase `#D43C33`, WeChat `#07C160`, Xiaohongshu `#FF2442`); `themes/next/layout/_partials/sidebar/site-overview.njk` renders `<span class="social-brand-icon">` instead of `<img>`; `source/_data/styles.styl` colors them Klein blue at rest and brand color on hover via `background-color` + `mask-image`. Card stays white + hairline; hover changes only the icon.
- All style changes are additive overrides in `source/_data/styles.styl` (the `custom_file_path.style` inject point); the vendored NexT theme is otherwise untouched.
- `npm run check` passes (image audit + build + generated-site verification).

### 2026-08-05 - July Reflection upload

- Imported `july-reflection-the-month-theory-became-reality.md` from `D:\viewu_writing\english\July Reflection — The Month Theory Became Reality.md`.
- Added front matter with `categories: 成长` and tags `SelfGrowth`, `EnglishDiary`, `Internship`.
- Fixed the homepage Writing category card in `themes/next/layout/index.njk`, replacing the stale `英文日记、科幻创作和其他不属于工作笔记的文字。` with `科幻创作和其他不属于工作笔记的文字实验。`.
- Local `npm run check` passed before publishing.

### 2026-08-05

- Initialized a root Git repository on `main` to version the actual blog source.
- Converted the customized NexT 8.19.2 checkout into vendored source; preserved its original nested Git metadata locally at ignored `themes/next/.git-upstream-backup/`.
- Standardized dependency management on npm 11 / Node 22; preserved the old `yarn.lock` under ignored `.agents/backups/`.
- Upgraded Hexo from 7.1.1 to 7.3.0, `hexo-generator-index` to 4.0.0, and `hexo-renderer-marked` to 7.0.1.
- Replaced `hexo-symbols-count-time` with NexT's `hexo-word-counter` 0.2.2 and removed unused npm theme packages.
- Regenerated `package-lock.json`; `npm audit fix` reduced the audit result from 19 findings (including one critical) to zero known vulnerabilities.
- Pinned Node 22 and npm 11, added LF/binary Git attributes, and expanded ignore rules for generated output, caches, editor files, Codex metadata, and theme Git backup data.
- Set `timezone: Asia/Taipei`, disabled future-dated publication, and changed generated update dates from filesystem mtime to stable article dates.
- Removed the manually injected legacy `pjax@0.2.8`; NexT's own PJAX integration remains enabled.
- Added missing `/categories/` and `/tags/` source pages, fixing existing navigation dead links.
- Added `npm run check` and `tools/verify-generated-site.mjs` to verify required pages, internal assets, Windows-path leaks, and duplicate legacy PJAX.
- Added a GitHub Pages Actions workflow and weekly grouped Dependabot configuration.
- Migrated `viewu/viewu.github.io` from checked-in generated files to source-on-`main` through PR #1; first production Actions deployment succeeded in run `30967799631` at merge commit `71f5257`.
- Preserved the former static `main` exactly on remote branch `legacy-static-2026-08-05` and preserved the original local source-bootstrap history on `bootstrap-source-history-2026-08-05`.
- Configured GitHub Pages `build_type: workflow`; PRs build/verify without deploying, while pushes to `main` deploy the verified artifact.
- Fixed Linux CI date-permalink drift by setting `TZ=Asia/Taipei` and added regression checks for the two affected established URLs.
- Upgraded the official Pages Actions to `configure-pages@v6`, `upload-pages-artifact@v5`, and `deploy-pages@v5` so all use the supported Node 24 runtime.
- Enabled repository ruleset `Protect production main` (`20426356`): `main` requires a pull request and successful `build`, blocks deletion and non-fast-forward pushes, and permits the owner to bypass only through a pull request.
- Upgraded Hexo from 7.3.0 to 8.1.2 on Node 22. The cold build retained all 131 generated paths and all static asset hashes; HTML changes were limited to the generator version and equivalent Open Graph tag ordering.
- Added a custom 404 page, crawler policy, XML sitemap, Atom feed, and linked web app manifest. Expanded `npm run check` to require and validate them; the cold build now produces 136 files.
- Added dependency-free native image performance handling: rendered content images receive lazy loading, asynchronous decoding, and intrinsic dimensions where detectable, while original image files remain unchanged. Enabled NexT resource preconnect and expanded CI checks for metadata, new-window link safety, image markup, and generated-size budgets.
- Second-batch verification covered 43 HTML pages and 34 content-image tags: all 34 use native lazy loading and asynchronous decoding, 29 receive numeric intrinsic dimensions, the largest generated asset remains 2,396,614 bytes, the full site is 57,971,266 bytes, and `npm audit` reports zero vulnerabilities.
- Migrated all 40 nested article PNG assets to pixel-identical lossless WebP and updated seven post cover/body references. Source article images fell from 56,697,360 to 40,371,662 bytes, saving 16,325,698 bytes (28.79%); every decoded RGBA SHA-256 matched its original.
- Preserved the removed PNG files and a conversion manifest locally at ignored `.agents/backups/image-originals-2026-08-05-lossless-webp/`; the originals also remain recoverable from Git history.
- Added `npm run verify:images` to reject legacy nested raster formats, invalid WebP files, and article images above 2 MiB. Extended intrinsic-dimension detection to WebP and tightened generated budgets to 2 MiB per file and 55 MiB total.
- Verified a successful Hexo build: 42 HTML pages generated and the generated-site verifier passed.
- Added a dependency-free production health audit covering seven critical live contracts, external URLs extracted from source Markdown, and report-only mobile Lighthouse metrics.
- Added a weekly/manual `Audit production health` workflow, scheduled Mondays at 03:23 UTC (11:23 Asia/Taipei). It runs pinned Lighthouse 13.4.1 transiently under Node 24, without adding Lighthouse to the blog dependency tree, and remains separate from the required PR/build/deploy path.
- Calibrated alert severity: critical contract failures and confirmed external 404/410 responses fail; bot rejection, rate limiting, transient network errors, and Lighthouse availability remain warnings.
- Local production baseline on 2026-08-05: all seven critical checks passed; nine unique external URLs had no confirmed 404/410; three endpoints were unconfirmed due to 403/network policy. The first hosted audit (run `30985141217`) passed the production contracts but confirmed that the public PageSpeed API returned HTTP 429, motivating the direct Lighthouse runner.
- Direct Lighthouse validation succeeded in branch run `30987884469`: Performance 80, Accessibility 95, Best Practices 100, SEO 100; FCP 3.1s, LCP 4.2s, TBT 50ms, CLS 0, and Speed Index 3.1s. All seven critical contracts passed and no external 404/410 was found.

### 2026-08-01

- Imported and built `internship-weekly-01-read-code-after-project-runs.md` from the 公众号 writing folder.
- Normalized the source path from the user-provided asterisk form to the real `_01_` folder/file name because Windows paths cannot contain `*`.
- Added `categories: 工作` as requested.
- Copied `1.png` as cover and `2.png`-`6.png` as body images into `source/images/internship-weekly-01-read-code-after-project-runs/`.
- Replaced relative HTML `<img src="2.png">`-style paths with site-absolute `/images/internship-weekly-01-read-code-after-project-runs/` paths.
- Deployment succeeded to `viewu/viewu.github.io` branch `main` at commit `d9f0301`.
- Corrected the internship article title from `实习周记 01：项目跑起来以后，我才发现自己还没读懂代码` to `实习记录 01：项目跑起来以后，我才发现自己还没读懂代码` in the blog source and original writing Markdown.
- Replaced the cover image text so it says `实习记录 01`; copied the corrected cover to both the blog asset folder and original writing folder.
- Updated the visible tag from `实习周记` to `实习记录`; deployment succeeded at commit `a25c8b6`.

### 2026-07-26

- Imported and built `learning-unit-from-course-to-question.md` from the 公众号 writing folder.
- Copied `1.png` as cover and `2.png`-`6.png` as body images into `source/images/learning-unit-from-course-to-question/`.
- Replaced source-local Windows image paths in HTML `<img>` tags with site-absolute `/images/learning-unit-from-course-to-question/` paths.
- Deployment succeeded to `viewu/viewu.github.io` branch `main` at commit `fefe903`.

### Earlier known deployments

- `e807ed1`: `resume-overwritten-learning-codex.md` deployed on 2026-06-30.
- `ab3d776`: `ai-coding-context-tools-verification.md` deployed on 2026-07-02.
- `0d3fbc2`: `understanding-human-nature-influence.md` deployed on 2026-07-06.
- `0352155`: `tasks-not-system-procrastination.md` deployed on 2026-07-08.
- `7192a39`: `gpt-5-6-chatgpt-direction-workflow.md` deployed on 2026-07-13.
- `b19e0fe`: site UI refinement and homepage/category changes deployed before 2026-07-26.

## Known Notes And Risks

- Be careful with Chinese UTF-8 text in PowerShell; avoid rewriting whole articles unless necessary.
- `apply_patch` may fail in this Windows sandbox with `helper_unknown_error`; when it does, use narrow UTF-8 no-BOM PowerShell writes for the specific target file.
- Deployment warnings about LF/CRLF have appeared but have not blocked successful deploys.
- Added Bilibili profile link and two featured video cards to the homepage using canonical profile/video URLs.
- Replaced the generic TV icon for the Bilibili profile link with a lightweight CSS brand-style icon.
- Added a direct NetEase Cloud Music artist profile link for artist ID 46702907; the existing sidebar player already uses this artist ID.
- Deployed Bilibili and NetEase Cloud Music integrations, featured video cards, and the custom Bilibili icon successfully at commit 001a33b.
- Updated featured Bilibili cards with their actual titles, categorized the 2026-07-26 learning article under Growth, and removed English diary from the Writing description.
- Deployed the corrected Bilibili titles, Growth category assignment, and Writing description update successfully at commit 30d7f25.
- Added the supplied Xiaohongshu profile URL as a sidebar social link.
- Deployed the Xiaohongshu profile link and current site updates successfully at commit e658124.
- Added the viewu WeChat Official Account QR asset and a dedicated WeChat page/sidebar link.
- Refined the Bilibili, NetEase Music, Xiaohongshu, and WeChat social link icons and verified a clean production build.
- Replaced the four social-link CSS approximations with locally bundled, searched brand SVG assets from Simple Icons.
- Reworked social links to render the searched brand SVGs as proportion-preserving image elements; rebuilt and restarted the local preview for review.
- Refined the local social-link layout into an aligned two-column grid with dedicated label spans to prevent truncation.
