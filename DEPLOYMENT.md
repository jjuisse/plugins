# Stage Manager deployment

The [Stage Manager web app](https://ffxiv.jjammin.com/stage-manager/) runs
separately from this plugin feed. The website URL stays the same when the plugin updates.
The production app supports paired browser playback, timed cues, four-corner
calibration, stage boundaries, and position previews.

For a web update, review the three modules in `web/` and the integration
changes in `web-integration.patch` before applying them to the web project.
Run the web tests and check pairing, playback, pausing and movement between
slides with an existing venue. Publish through the web project's own workflow.

Use [the release guide](RELEASING.md) to publish plugin updates. No website
or database changes are required to switch the plugin feed.
