# docrenders-sdk (JavaScript / TypeScript)

Official JS/TS SDK for the [DocRenders API](https://www.docrenders.com).

## Installation

```bash
npm install docrenders-sdk
```

## Usage

```ts
import DocRendersClient from "docrenders-sdk";

const client = new DocRendersClient(process.env.PDFGEN_API_KEY!);

// Render to raw bytes
const pdf = await client.render({
  markdown: "# Invoice\n\nDue: **$1,200**",
  template: "invoice",
  options: { format: "A4" },
});

// Render and get a signed download URL (expires in 15 min)
const { url, expires_at } = await client.renderSignedURL({
  markdown: "# Report",
});

// Upload a file (Node.js)
import { readFileSync } from "fs";
const content = readFileSync("invoice.md");
const pdf = await client.renderFile({
  file: new Blob([content]),
  filename: "invoice.md",
});

// Check usage
const usage = await client.usage();
console.log(`${usage.renders_used} / ${usage.renders_limit} renders used`);
```

## Built-in templates

Pass `template` and `data` instead of `markdown`/`html` to use a named built-in template — the template owns the layout, `data` fills in the variables. See the [template reference](https://docrenders.com/docs#built-in-templates) for the full field list per template.

```ts
// Render a Stripe invoice object (API v86+) with the stripe-invoice template.
// Field names mirror Stripe's own Invoice object; amounts are in major
// currency units (Stripe's minor-unit amount / 100).
const pdf = await client.render({
  template: "stripe-invoice",
  data: {
    account_name: "Acme Software Inc.",
    invoice_number: invoice.number,
    status: invoice.status,
    invoice_date: new Date(invoice.created * 1000).toISOString().slice(0, 10),
    billing_name: invoice.customer_name,
    billing_email: invoice.customer_email,
    items: invoice.lines.data.map((line) => ({
      description: line.description,
      quantity: line.quantity,
      unit_amount: (line.pricing?.price_details?.unit_amount_decimal ?? line.amount) / 100,
      amount: line.amount / 100,
    })),
    subtotal: invoice.subtotal / 100,
    total: invoice.total / 100,
    amount_due: invoice.amount_remaining / 100,
    hosted_invoice_url: invoice.hosted_invoice_url,
  },
});
```

## Error handling

```ts
import { DocRendersError } from "docrenders-sdk";

try {
  const pdf = await client.render({ markdown: "# Hello" });
} catch (err) {
  if (err instanceof DocRendersError) {
    console.error(err.code, err.message); // e.g. "quota_exceeded"
  }
}
```
