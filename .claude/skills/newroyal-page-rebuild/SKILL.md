---
name: newroyal-page-rebuild
description: Review, mock up and rebuild a page or template on newroyal.ae (New Royal Advertising, WordPress + Breakdance + Code Snippets) the way the owner approved on 2026-12-05. Use when the user asks to review, redesign, rework or rebuild any newroyal.ae page, or to fix leftovers from old Breakdance sections.
---

# Rebuilding a newroyal.ae page

The flow the owner works with: **review → mockup → (approval) → build live → verify → report.** Never build before an explicit OK on the mockup.

## Standing rules (from the owner)
- Small keyword H1 on purpose, plus a big human display title (H2 `.nrb-title`, one orange `.nrb-hl` phrase).
- One shared design system: the `.nrb` tokens and components from the /blog sheet (navy #00183D, orange #FA9600, lime #E1FA00, cream #FFF7ED, system font). Each page gets its own scope class (`.nra` About, `.nre` calendar, `.nrx` show pages, `.nrc` contact, `.nrw` work, `.nrb` blog). Crumbs and H1 are set sentence case, untracked, per page.
- No case-study links in money-page heroes. Blog stays out of the main menu. Keep "All Rights Reserved".
- "75+ brands", "Response in under 2 hours" and "quote within 24 hours" are current claims. Never invent numbers, quotes or logos.
- The address is the Google Business Profile one: 27 Street, Al Qouz Ind.second, Al Quoz, Dubai, UAE. Directions link: https://maps.google.com/?cid=15580493770132452407
- Phones: +971 56 422 0364 (main, WhatsApp), office +971 4 234 2210. Emails: info@, design@, marketing@newroyal.ae. Hours: Mon to Sat 9 AM to 7 PM, Sunday closed.
- Share names and details before deleting anything; deletions need the owner's OK.
- Avoid repeating the same quote button many times on one page (owner dislikes it): one primary action plus the form.

## 1. Review
- Capture the live page with Playwright at 1440, 1280 and 390 (first screen and full page), abort analytics hosts, hide `.cf_modal_container` (Cloudflare Zaraz consent box).
- Measure: H1 count, text under 13px, headings, links, forms, words, page height, overflow.
- Report briefly: what works, what does not (repetition, cramped forms, mobile order, claims that contradict each other, circular links), the proposal.

## 2. Mockup
- Build static HTML in the `.nrb` system with real data only (REST: /wp/v2/exhibition with acf, media by search).
- Render it inside the live page in the browser only: find the old H1, walk up to the node whose parent contains `footer`, remove it and its following siblings, insert the body, move the live Bit Form wrapper (`form[id^="form-bitforms_"]`'s `.bde-shortcode`) into the new slot, inject blog.css + page CSS + JS.
- Send now-vs-proposed images (first screen at 1280, full desktop, phone).

## 3. Build live
- One Code Snippet per page, scope `front-end`, registering a shortcode (`[nra_<page>_page]`) that returns `ob_start()` output: `<style>` (shared .nrb base with blog-only rules dropped + page rules, minified) + PHP body + `<script>`.
- Code Snippets strips backslashes on save: the code must contain none (use `[^0-9]`, `[[:space:]]`, real UTF-8 characters, `"'"` for an apostrophe). Lint with `php -l`, check `code_error` after POST /code-snippets/v1/snippets (active false), then POST /snippets/{id}/activate.
- Test locally first: a PHP stand-in for the WordPress functions, render, and compare the visible words with the approved mockup (must be identical).
- Insert a Breakdance `EssentialElements\Shortcode` element at root position 0 (content.shortcode.full_shortcode, design.container.width 100%, meta.friendlyName "… (Code Snippet #N)").
- For a template, preview first with a condition `return isset($_GET['nrx']);` on the new element and `return !isset($_GET['nrx']);` on the old sections, test with `?nrx=1`, then switch.

## 4. Old sections: delete, do not hide
Breakdance still renders hidden sections (conditions and the disable switch both): their shortcodes run, Bit Form loads a second instance, WP Grid Builder loads its filter scripts, post loops render posts and add block stylesheets. So once the new page is verified and the owner agreed, delete the old sections. Save a copy of the tree first (get_post_tree output). Shared templates (e.g. 22395, used by /blog and the industry/venue/month archives) cannot lose their sections: fix those another way (e.g. empty the main query on /blog with pre_get_posts, snippet #110).
- Unused Breakdance library blocks (post type breakdance_block) cannot be removed with the normal tools: use a temporary admin-only REST route in a snippet that calls `wp_trash_post`, run it once, switch it off, ask the owner to delete that snippet.
- Footer quote band (template 8653, element 106): hidden on pages where it links back to itself. Current condition: `return !is_home() && !is_page(1412) && !is_page(848);`

## 5. Verify and purge
- Purge with spc_purge_cache (posts scope for CPTs, 50 IDs per call; urls scope for single pages).
- Check every affected URL without a cache-busting query: HTTP 200, the new body once, no old `bde-section-<post>-` sections, one H1, no PHP warnings, schema still present (snippet #92: Event, FAQPage, ItemList), one Bit Form instance (`bitforms_<form>_<post>_N` ids) and it is the visible one.
- Browser check: no page errors (ignore the Zaraz `removeChild` error on Escape after closing the consent box by clicking outside, and "Failed to fetch" from the phone field asking cloudflare.com/cdn-cgi/trace when the test box blocks it), forms take input, filters and viewers work.
- Compare the visible text with the pre-change page or the approved mockup word for word.

## 6. Report
Short: what changed, what was checked, what is left for the owner (snippets to delete manually, open questions). Plain language, no internal jargon.

## Photos: geotag and business details before upload (owner's request)
- Before uploading a photo of the business, write the Google Business Profile pin into it: GPS 25.1316994 N, 55.2445526 E (WGS-84), plus Artist/Copyright "New Royal Advertising LLC", a description, keywords, and XMP/IPTC contact info (27 Street, Al Qouz Ind.second, Al Quoz, Dubai, AE; +971 56 422 0364; info@newroyal.ae; https://newroyal.ae/).
- For WebP, add EXIF and XMP chunks at the RIFF level (set the VP8X EXIF and XMP flags) so the picture is not re-compressed; read it back with Pillow and check the pixels are identical.
- Upload with wp_upload_media (size + sha256 → one-time link → curl -T → upload_id). Then download the public URL and confirm the GPS survived; purge the file URL if Cloudflare still has an older copy.
- WordPress resized copies drop the metadata, so pages that should carry the tagged file use the original (wp_get_attachment_image_src(id, 'full') in a plain img tag, no srcset).
- Contact page workshop photo: media 27971 (geotagged interior). Workshop front from the Google profile: media 27966 (in the library, not used).

## Live pieces (2026-12-05)
Snippets: #99 blog, #101 work, #107 About (page 846), #108 calendar (template 19842), #109 show pages (template 18994), #110 /blog empty main query, #112 contact (page 848). #92 schema + exhibition glue, #98 show-page photo viewer (reads `.nres-evphoto`). Inactive temporary snippet #111 can be deleted.
