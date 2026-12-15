# Schema Markup Examples (JSON-LD)

Copy-paste **JSON-LD structured data** templates for the schema types most sites actually need: Organization, LocalBusiness, Service, FAQPage, Product with Offer (shipping and returns included), Article and BreadcrumbList.

Every file in `examples/` is valid JSON, parsed in CI-style checks (see "Validate"), and written to Google's current rich result guidelines. Swap in your own details, keep what is true and visible on your page, and delete the rest.

## Files

| File | Type | Use it on | Notes |
|---|---|---|---|
| [`examples/organization.json`](examples/organization.json) | Organization | Home or About page, once per site | Real example: Arb Digital's own entity data. Add every official profile to `sameAs`. |
| [`examples/local-business.json`](examples/local-business.json) | LocalBusiness (Plumber) | Location or contact page | Use the most specific subtype ([full list](https://schema.org/LocalBusiness)). NAP must match your Google Business Profile exactly. |
| [`examples/service.json`](examples/service.json) | Service | Each service page | Link `provider` to your Organization `@id`. |
| [`examples/faq-page.json`](examples/faq-page.json) | FAQPage | Pages with a visible FAQ | Since 2023 Google shows FAQ rich results mainly for government and health sites, but the markup still helps machines understand Q&A content. |
| [`examples/product-offer.json`](examples/product-offer.json) | Product + Offer | Product pages | Includes `shippingDetails` and `hasMerchantReturnPolicy`, which Merchant listings expect. |
| [`examples/article.json`](examples/article.json) | Article | Blog posts | Author `url` should be a real author page. Keep `dateModified` honest. |
| [`examples/breadcrumb-list.json`](examples/breadcrumb-list.json) | BreadcrumbList | Any page below the home page | The last item can omit `item`. |

## How to add it to a page

```html
<script type="application/ld+json">
{ ...contents of the JSON file... }
</script>
```

Put it in `<head>` or `<body>`. Google reads both. Several blocks per page are fine. You can also merge them into one `@graph` array and connect nodes with `@id`.

## Rules that prevent manual actions

1. **Markup must describe content users can see** on that page. No hidden FAQs, no ratings you don't display.
2. **No self-serving reviews.** Don't add `AggregateRating` for your own business on your own site using reviews you collected yourself.
3. **One entity, one `@id`.** Reuse `https://yourdomain/#org` everywhere so every page points to the same organization.
4. **Keep it current.** Prices, availability and dates in schema must match the page.

Explainer: [What is schema markup](https://arbdigital.agency/what-is-schema-markup/).

## Validate

- Google Rich Results Test: https://search.google.com/test/rich-results
- Schema.org validator: https://validator.schema.org/
- Local syntax check (PowerShell):
  ```powershell
  Get-ChildItem examples\*.json | % { $null = Get-Content $_ -Raw | ConvertFrom-Json; "OK $($_.Name)" }
  ```
- or Python: `python -c "import json,glob;[json.load(open(p)) for p in glob.glob('examples/*.json')];print('all valid')"`

Need a generator instead of templates? Use the free [schema markup generator](https://arbdigital.agency/schema-markup-generator/) or the [FAQ schema generator](https://arbdigital.agency/faq-schema-generator/).

## Licence

MIT. Maintained by [Arb Digital](https://arbdigital.agency/) ([technical SEO](https://arbdigital.agency/technical-seo/)).
