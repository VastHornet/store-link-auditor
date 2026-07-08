[Store Link Auditor](https://apify.com/tugelbay/store-link-auditor?fpr=data)

# Store Link Auditor & Dofollow Checker API

![Store Link Auditor hero](https://images.apifyusercontent.com/rPcT9iPkinRF2nauDcwj02NlDfWuNUFVdNa0vuxYQGE/w:1800/cb:1/aHR0cHM6Ly9hcGkuYXBpZnkuY29tL3YyL2tleS12YWx1ZS1zdG9yZXMvYnBsUmRwbmQ4NWVHUWtXMU4vcmVjb3Jkcy9zdG9yZS1saW5rLWF1ZGl0b3ItaGVyby5wbmc.webp)

![Store Link Auditor input and output](https://images.apifyusercontent.com/iWD09SuUMOsmW5HuxKwyAM3U3z5C4fViyuJxoHhOhWI/w:1800/cb:1/aHR0cHM6Ly9hcGkuYXBpZnkuY29tL3YyL2tleS12YWx1ZS1zdG9yZXMvYnBsUmRwbmQ4NWVHUWtXMU4vcmVjb3Jkcy9zdG9yZS1saW5rLWF1ZGl0b3ItaW5wdXQtb3V0cHV0LnBuZw.webp)

![Store Link Auditor dataset preview](https://images.apifyusercontent.com/RrsBSq5xs6nbJq6jRcU5DteCyyWU8IhNQrWNcYKRgYw/w:1800/cb:1/aHR0cHM6Ly9hcGkuYXBpZnkuY29tL3YyL2tleS12YWx1ZS1zdG9yZXMvYnBsUmRwbmQ4NWVHUWtXMU4vcmVjb3Jkcy9zdG9yZS1saW5rLWF1ZGl0b3ItZGF0YXNldC1wcmV2aWV3LnBuZw.webp)

Audit store, marketplace, directory and profile pages for target-domain links. The actor checks whether a page links to your domain and flags the signals that usually weaken backlink value: `nofollow`, `ugc`, `sponsored`, and page-level `noindex`.

Use it when you submit products to directories, launch tools on marketplaces, monitor partner pages, or build a repeatable backlink evidence report instead of checking HTML by hand.

## What you get

- Final URL and HTTP status after redirects
- Page title and robots meta content
- Whether the page has `noindex`
- All matching links to your target domains
- `rel` values for each matching link
- A clean follow-like verdict when a matching link has no `nofollow`, `ugc`, or `sponsored`
- A weakened verdict when the page/link is present but likely discounted

## Input

| Field | Type | Description |
| --- | --- | --- |
| `startUrls` | Array | Store, directory, marketplace or profile pages to audit |
| `targetDomains` | Array | Domains you expect those pages to link to |
| `maxItems` | Integer | Maximum pages to audit |
| `requestTimeoutSecs` | Integer | Per-page request timeout |

## Example input

```
{
  "startUrls": [{ "url": "https://konabayev.com/" }],
  "targetDomains": ["konabayev.com"],
  "maxItems": 20,
  "requestTimeoutSecs": 30
}
```

## Example output

```
{
  "url": "https://konabayev.com/",
  "finalUrl": "https://konabayev.com/",
  "statusCode": 200,
  "targetDomains": ["konabayev.com"],
  "checkedAt": "2026-04-30T04:00:00+00:00",
  "pageTitle": "Tugelbay Konabayev",
  "robots": null,
  "noindex": false,
  "matchingLinks": [
    {
      "href": "https://konabayev.com/tools/",
      "text": "Tools",
      "rel": "",
      "domain": "konabayev.com",
      "followLike": true,
      "riskRel": []
    }
  ],
  "matchingLinkCount": 1,
  "cleanFollowLinkFound": true,
  "verdict": "follow-like-found"
}
```

## Verdicts

| Verdict | Meaning |
| --- | --- |
| `follow-like-found` | A matching link exists, the page is indexable, and rel is clean |
| `target-link-present-but-weakened` | A matching link exists but rel contains `nofollow`, `ugc`, or `sponsored` |
| `target-link-present-but-page-noindex` | A matching clean link exists, but the page has a `noindex` signal |
| `target-link-missing` | No matching link to the target domain was found |
| `timeout` | The page did not respond before the timeout |
| `http-error` | The request failed before HTML could be analyzed |

## Notes

This actor reports HTML evidence. It does not guarantee ranking impact. Search engines can discount links for many reasons even when the link is technically follow-like.