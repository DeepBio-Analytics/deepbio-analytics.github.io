Website for DeepBio Analytics (deepbioanalytics.com)

## Outreach links and UTM convention

There is no analytics script on the site yet. To make tracking possible later without changing any emails already sent, tag every link that goes into outreach with UTM parameters:

```
https://deepbioanalytics.com/?utm_source=email&utm_campaign=<batch>
```

- `utm_source`: where the link was placed (`email`, `referral`, `linkedin`).
- `utm_campaign`: a short label for the batch, for example `2026-12-cold-a`.
- To send a prospect to a page matched to their need, link that page directly and keep the same parameters, for example `https://deepbioanalytics.com/vr-system.html?utm_source=email&utm_campaign=<batch>`.

The parameters are ignored by GitHub Pages, so the links work today and become measurable as soon as an analytics tool is added.
