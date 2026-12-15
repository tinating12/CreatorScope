# CreatorScope MY · Post-campaign case study

Open **dist/index.html** or the identical **CreatorScope-Final.html** in Chrome. The research dashboard works offline. YouTube playback and manual API refresh need an internet connection.

## Interview walkthrough

1. Open **Campaign Tracking**. This page keeps the four original Balanced picks fixed while you explore other shortlists elsewhere. The simulated January 2027 briefs each have one earlier reference video selected for topic and format.
2. Select Fikri ZamRi. **Watch on YouTube** opens the original video. **Source history** shows two dated observations, with a change of 419 views between 12 and 13 December 2026. The other three examples lack comparable history.
3. Review the mention, disclosure, link and format. Keep uncertain items pending. Four manual checks change the example from Published to Verified. The proposed agreement stays Planned. Completed requires real acceptance and is unavailable here. Checklist edits stay in this browser when storage is available.
4. Compare the scorecard and choose **Export report · MD**. The English report uses the active evidence source and checklist. **CreatorScope-Post-Campaign.md** is the initial export. The earlier selection report covers planning.

## Evidence and assumptions

The 24 public video records were matched to indexed YouTube listings on 14 December 2026. Four are used here. Their views have different counting dates and upload ages. The selected videos are not proof of sponsorship. Playback, audience location, spending and commercial results remain unverified.

The hypothetical $10,000 plan sets a 181,616-view benchmark. The 1% engagement target and 100% delivery goal are illustrative. The scorecard needs all four view counts. Pooled engagement requires complete likes, comments and positive views for every video. Three lack comments. Simulated CPV divides $10,000 by the research total. Achievement is result divided by target, reversed for CPV. No actual campaign delivery or ROI is claimed.

**Refresh YouTube** checks the four IDs only when requested. Enter a restricted YouTube Data API v3 key locally or set YOUTUBE_API_KEY and run **node server.js**. See [GUIDE.md](GUIDE.md) for setup, CSV fields and history retention. Public research, API results and matching imported observations are separate views. API checks never overwrite research. CSVs are unverified and must match the ID, channel and publication date. Use provider and source_as_of for comparable changes. Day 7, 14 and 30 require a dated snapshot on that exact UTC calendar day after publication. None was available in the source data.

## Checks

Run from this folder with Node 20+ and Python 3. No packages are required.

```sh
python3 build.py
node --test tests/*.test.js
python3 verify.py
node report.js > report.md
```

All 46 tests passed. Chrome checks covered navigation, four link destinations, switching creators, checklist edits, the missing-key warning and report downloads. API calls used mocked responses because no key was configured. Live authenticated refresh, playback, other browsers and mobile layouts remain unverified.
