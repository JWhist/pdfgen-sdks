# pdfgen-go

Official Go SDK for the [DocRenders API](https://www.docrenders.com).

## Installation

```bash
go get github.com/JWhist/docrenders-sdks/go
```

## Usage

```go
import (
    "context"
    "os"

    pdfgen "github.com/JWhist/docrenders-sdks/go"
)

client := docrenders.NewClient(os.Getenv("DOCRENDERS_API_KEY"))
ctx := context.Background()

// Render to raw bytes
pdf, err := client.Render(ctx, docrenders.RenderRequest{
    Markdown: "# Invoice\n\nDue: **$1,200**",
    Template: "invoice",
    Options:  docrenders.RenderOptions{Format: "A4"},
})

// Render and get a signed download URL (expires in 15 min)
result, err := client.RenderSignedURL(ctx, docrenders.RenderRequest{
    Markdown: "# Report",
})
fmt.Println(result.URL)

// Upload a file
content, _ := os.ReadFile("invoice.md")
pdf, err = client.RenderFile(ctx, pdfgen.RenderFileRequest{
    Filename: "invoice.md",
    Content:  content,
})

// Check usage
usage, err := client.Usage(ctx)
fmt.Printf("%d / %d renders used\n", usage.RendersUsed, usage.RendersLimit)
```

## Built-in templates

Pass `Template` and `Data` instead of `Markdown`/`HTML` to use a named built-in template — the template owns the layout, `Data` fills in the variables. See the [template reference](https://docrenders.com/docs#built-in-templates) for the full field list per template.

```go
// Render a Stripe invoice object (API v86+) with the stripe-invoice template.
// Field names mirror Stripe's own Invoice object; amounts are in major
// currency units (Stripe's minor-unit amount / 100).
pdf, err := client.Render(ctx, docrenders.RenderRequest{
    Template: "stripe-invoice",
    Data: map[string]any{
        "account_name":   "Acme Software Inc.",
        "invoice_number": invoice.Number,
        "status":         string(invoice.Status),
        "invoice_date":   time.Unix(invoice.Created, 0).Format("2006-01-02"),
        "billing_name":   invoice.CustomerName,
        "billing_email":  invoice.CustomerEmail,
        "items": []map[string]any{
            {"description": "Pro Plan — Monthly", "quantity": 1, "unit_amount": 49.0, "amount": 49.0},
        },
        "subtotal":           49.0,
        "total":               49.0,
        "amount_due":          49.0,
        "hosted_invoice_url": invoice.HostedInvoiceURL,
    },
})
```
