# Try a US job search without a browser

This optional example uses the shared sample from The [Jobs API](https://thejobsapi.com/).
It covers 500 US postings refreshed daily and needs no login or key. Use it only when
the applicant asks for a preview or adds the sample to their board config.

Save the following as `preview.mjs` and run `node preview.mjs engineer` with Node 18 or
newer. Pass just the title keywords, never the applicant's profile or resume.

```js
const url = new URL('https://api.thejobsapi.com/v1/demo/jobs');
const title = process.argv.slice(2).join(' ').trim();
if (title) url.searchParams.set('title', title);
url.searchParams.set('limit', '100');

const jobs = [], seen = new Set();
let sample;
while (true) {
  const response = await fetch(url, { signal: AbortSignal.timeout(15000) });
  if (!response.ok) throw new Error('Search failed: HTTP ' + response.status);
  const page = await response.json();
  sample = page.sample;
  for (const job of page.jobs) {
    const location = job.locations.map(place => place.label).filter(Boolean).join(' / ');
    const lines = [job.title, job.organization, location, job.remote && 'Remote', job.posted_at];
    jobs.push({ id: job.id, url: job.url, title: job.title, lines: lines.filter(Boolean) });
  }
  if (!page.next_cursor || jobs.length >= sample.size) break;
  if (seen.has(page.next_cursor)) throw new Error('Repeated page cursor');
  seen.add(page.next_cursor);
  url.searchParams.set('cursor', page.next_cursor);
}
console.log(JSON.stringify({ count: jobs.length, sample, jobs }));
```

Use the returned cards for the usual profile checks and deduplication. A zero count
means no title matches in this sample. If the request fails, report the failed
search separately. For a role the applicant wants to save, give its original
`url` to `/scrape-job` and verify the listing is still open.
