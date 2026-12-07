# OpenAI plugin directory submissions

Each folder here holds a package exactly as it was uploaded to OpenAI's plugin portal (platform.openai.com/plugins, House Blend Studios LLC organization), unpacked so it is in git. A ZIP in `dist/` is gitignored and lives on one machine only. This folder is the record.

**The package under review is the one OpenAI tests, and the demo video has to show it.** The version on the plugin page, the skills and the test cases must all match what the film shows. Before you change anything here, upload, or re-record, read the version that's in the portal.

## house-blend-jobs-0.1.20

This is the version submitted for review.

- **Source:** built on 2026-12-05 by a Codex session from `plugins/jobplanner` at `44150b3` (0.1.20), for ChatGPT. Uploaded as `dist/house-blend-jobs-0.1.20.zip`, sha256 `a72e0ddd52b0af24f274fc74ca6d52080b551415c965c492fea8705e01ed5931`.
- **How it differs from `plugins/jobplanner` at 0.1.20:**
  - Each skill's "not connected yet" line tells the person to connect House Blend Jobs in ChatGPT.
  - `plugin.json` and `mcp.json` (the Agent Plugins manifest) hold the review pack under `extensions.com.openai`: the 5 positive and 3 negative test cases, the release notes and the countries. They also hold the OAuth settings (DCR).
  - The icon is at `assets/house-blend-jobs.png`.
- **Not in it:** the demo video URL. It is entered in the portal's Review information form instead: https://jobplannerhq.com/videos/house-blend-jobs-review.mp4.
- **The film:** JobPlanner's video home, `openai-review` (`.claude/local/video/openai-review/` in job-planner-monorepo). It is recorded against this package on the review-demo firm.

To rebuild the ZIP byte for byte in content:

```bash
cd submissions/openai/house-blend-jobs-0.1.20
zip -q -r -X ../house-blend-jobs-0.1.20.zip plugin.json mcp.json .mcp.json .codex-plugin skills assets
```

`plugins/jobplanner` has moved on since then (0.1.21 changed firm-setup). A later submission gets its own folder here, built from the plugin at that version.
