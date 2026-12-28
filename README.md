# Digital channels live dashboard

Daily monitoring of 43 Punjab digital news channels: vox pops with the share of pro-AAP opinions, candidate interviews, special stories with feedback, and negative coverage.

Live page: https://shilpi-280993.github.io/digital-channels-dashboard/

- `index.html` is the dashboard. It works on its own: download it and open it in a browser.
- `data.json` is the same data. An open page checks this file every 5 minutes and shows newer data without a reload.

New data is added once a day, each morning, for the day before.

**Counting rules:** only the 43 channels are counted. A special story is a video longer than 5 minutes, positive or negative; stories are sorted by format. A post is negative only if it criticises AAP, the CM, a minister or the Punjab government, or shows people protesting against them; other news is left out. Two AI models judge every such post separately, and doubtful ones are checked again. Source: MediaPulse.
