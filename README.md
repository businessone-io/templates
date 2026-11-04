# Business One Cloud Mailer Templates

## Supplier delivery reminders

Supplier dunning letters (`B1IO_OPURDUN`) use the `purdun.mjml.liquid`,
`purdun.txt.liquid` and `purdun.subject.txt.liquid` templates in
[`en`](templates/mail/default/v1/en) and [`de`](templates/mail/default/v1/de).
Publish these to the shared template store using the same paths as the other
mail templates. Mailer references them as
`cloud/templates/mail/default/v1/{en,de}/purdun.*`; German rules must explicitly
select the `de` paths.

The templates use the existing language-specific salutation and MJML footer
partials and tenant-logo/CDN fallback. Publish the `partials/` and `assets/`
alongside them, as for the other templates.

The mailer supplies `Company`, `BusinessPartner`, `PredefinedTexts` and the saved
supplier-letter `Document` snapshot. Reminders use `Document.DocNum` directly:
unlike purchase orders, supplier letters do not supply `DocumentSeries`.
`Document.DocumentLines` contains the normalized saved PO numbers, zero-based
PO line numbers, item codes, open quantities, units and delivery dates.
Displayed PO line numbers are one-based; null line numbers remain absent.
These templates do not query current purchase orders or use invoice totals.

Publishing templates does not enable supplier dispatch. The mailer configuration
and a validated supplier-letter PDF layout must be ready before activation.
