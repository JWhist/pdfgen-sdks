# docrenders-sdk (Python)

Official Python SDK for the [DocRenders API](https://www.docrenders.com). No dependencies — uses the standard library only.

## Installation

```bash
pip install docrenders-sdk
```

## Usage

```python
import os
from docrenders import DocRendersClient, RenderRequest, RenderFileRequest, RenderOptions

client = DocRendersClient(os.environ["PDFGEN_API_KEY"])

# Render to raw bytes
pdf = client.render(RenderRequest(
    markdown="# Invoice\n\nDue: **$1,200**",
    template="invoice",
    options=RenderOptions(format="A4"),
))

# Render and get a signed download URL (expires in 15 min)
result = client.render_signed_url(RenderRequest(markdown="# Report"))
print(result.url)

# Upload a file
with open("invoice.md", "rb") as f:
    pdf = client.render_file(RenderFileRequest(
        filename="invoice.md",
        content=f.read(),
    ))

# Check usage
usage = client.usage()
print(f"{usage.renders_used} / {usage.renders_limit} renders used")
```

## Built-in templates

Pass `template` and `data` instead of `markdown`/`html` to use a named built-in template — the template owns the layout, `data` fills in the variables. See the [template reference](https://docrenders.com/docs#built-in-templates) for the full field list per template.

```python
# Render a Stripe invoice object (API v86+) with the stripe-invoice template.
# Field names mirror Stripe's own Invoice object; amounts are in major
# currency units (Stripe's minor-unit amount / 100).
from datetime import datetime, timezone

pdf = client.render(RenderRequest(
    template="stripe-invoice",
    data={
        "account_name": "Acme Software Inc.",
        "invoice_number": invoice.number,
        "status": invoice.status,
        "invoice_date": datetime.fromtimestamp(invoice.created, tz=timezone.utc).strftime("%Y-%m-%d"),
        "billing_name": invoice.customer_name,
        "billing_email": invoice.customer_email,
        "items": [
            {
                "description": line.description,
                "quantity": line.quantity,
                "unit_amount": (line.pricing.price_details.unit_amount_decimal or line.amount) / 100,
                "amount": line.amount / 100,
            }
            for line in invoice.lines.data
        ],
        "subtotal": invoice.subtotal / 100,
        "total": invoice.total / 100,
        "amount_due": invoice.amount_remaining / 100,
        "hosted_invoice_url": invoice.hosted_invoice_url,
    },
))
```

## Error handling

```python
from docrenders import DocRendersClient, DocRendersError, RenderRequest

try:
    pdf = client.render(RenderRequest(markdown="# Hello"))
except DocRendersError as e:
    print(e.code, str(e))  # e.g. "quota_exceeded"
```
