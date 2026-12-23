# Updating the catalogue

Edit [incidents.json](incidents.json) to add a public report or update an existing entry. The site reads this file directly.

## Choose and check sources

- Focus on Australian incidents and include major international events selectively. Use public notices from the organisation or regulator and reputable reporting.
- Check for an existing entry under the organisation, supplier and other affected brands. Group reports about the same event and keep separate incidents distinct.
- Say what is confirmed, what is still under investigation and which services were affected. Distinguish precautionary outages from confirmed breaches and counts of records from counts of people.
- Never include personal records, leaked material or operational attack instructions.

## Record the update

1. Keep existing IDs and history. For a new entry, follow the structure of a nearby record. Use the existing sector, type, status and tag names where they fit.
2. Use public report dates in `YYYY-MM-DD` format. Set `firstReported` to the earliest report included and `lastUpdated` to the latest material update. Earlier reports belong in the history even when discovered later.
3. Include a short summary and describe the information or services affected. Add a dated item to `updates` with its own text and sources. Give each source a descriptive title and public URL, and include it in the entry’s source list.
4. Keep histories newest first. Sort incidents by `lastUpdated`, then `firstReported`, both descending, and then by organisation A–Z. Set the file’s `updatedAt` to the refresh time in UTC.

## Preview and publish

Run `python3 -m json.tool incidents.json > /dev/null` to check the JSON. From the repository root, run `python3 -m http.server 8000` and open [the local catalogue](http://localhost:8000/). Check the entry, filters, source links and history. Opening the HTML file directly can prevent the browser from loading the data.

GitHub Pages serves the root of `main`. For a new deployment, choose **Settings → Pages → Deploy from a branch → main → / (root)** and save. No build step is needed.
