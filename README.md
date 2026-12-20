<img src="custom_components/epson_receipt_printer/brand/icon.png" alt="" width="64" height="64" align="right">

# Epson ESC/POS Receipt Printer

Prints Home Assistant to-do lists, notes and automation messages as receipts on a network ESC/POS printer.

[![Add to Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=vibribbonee&repository=ha-epson-receipt-printer&category=integration)

<img src="docs/receipt.jpg" alt="A shopping list printed from a to-do list" width="640">

## What it prints

- **Shopping lists** straight from any to-do list, with checkboxes, who printed it and a loyalty barcode.
- **Text**, with sizes, bold and alignment, or blocks of text, images, QR codes and barcodes.
- An **Online** sensor shows whether the printer can be reached. It follows the printer if its IP address changes.

## Setup

1. Install with the button above and restart Home Assistant.
2. **Settings → Devices & services → Add integration → Epson ESC/POS Receipt Printer.** Enter the printer's IP address (port 9100 is standard).

## Print

```yaml
action: epson_receipt_printer.print_shopping_list
data:
  entity_id: todo.shopping_list
```

```yaml
action: epson_receipt_printer.print_text
data:
  text: "Bins out tonight"
  text_size: double
```

With more than one printer, add `config_entry_id` (pick the printer in the action editor). All options are in **Developer Tools → Actions**.

## License

[MIT](LICENSE)
