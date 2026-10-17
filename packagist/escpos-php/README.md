```
https://packagist.org/packages/mike42/escpos-php
```

Using `mike42/escpos-php` to solve the garbled text issue in your PHP code, the key is to correctly use `NetworkPrintConnector` to establish a direct TCP connection to the printer, and ensure the code file itself is saved in UTF-8 format. Below is a complete PHP example code that covers the printing scenarios in your original code.

### 📦 Installation and Preparation

First, install the library via Composer:
```bash
composer require mike42/escpos-php
```

### 💻 Complete PHP Code Example

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use Mike42\Escpos\Printer;
use Mike42\Escpos\PrintConnectors\NetworkPrintConnector;
use Mike42\Escpos\EscposImage;

// Printer IP and port (port is usually 9100)
$printerIp = '192.168.1.10';
$printerPort = 9100;

try {
    // 1. Establish a network connection
    $connector = new NetworkPrintConnector($printerIp, $printerPort, 5); // 5-second timeout
    $printer = new Printer($connector);

    // 2. Initialize the printer (clear buffer and reset formatting)
    $printer->initialize();

    // 3. Print test text (ensure the PHP file itself is saved in UTF-8 encoding)
    $printer->setJustification(Printer::JUSTIFY_CENTER);
    $printer->setEmphasis(true);
    $printer->text("Print Test Successful\n");
    $printer->setEmphasis(false);
    
    // Print Chinese (if the printer supports it)
    // Note: The default profile may not support Chinese; you need to load the corresponding CapabilityProfile
    // For example: $profile = CapabilityProfile::load("simple"); $printer = new Printer($connector, $profile);
    $printer->text("Test Chinese: Hello\n");

    $printer->setJustification(Printer::JUSTIFY_LEFT);
    $printer->text("--------------------------------\n");
    $printer->text("Date: " . date('Y-m-d H:i:s') . "\n");
    $printer->text("--------------------------------\n");

    // 4. Print image (if needed)
    // $img = EscposImage::load("path/to/logo.png");
    // $printer->graphics($img);

    // 5. Feed paper and cut
    $printer->feed(3);
    $printer->cut(Printer::CUT_PARTIAL);

    // 6. Open cash drawer (optional, default parameters apply to most Epson drawers)
    // $printer->pulse();

    // 7. Close connection (important)
    $printer->close();
    
    echo "Print command sent.\n";

} catch (Exception $e) {
    echo "Print failed: " . $e->getMessage() . "\n";
}
```

### 🔑 Key Points to Resolve Garbled Text

1.  **Use `NetworkPrintConnector`**: Your original code uses the `Twf\Pps\Escpos` library, and its network connection implementation may be incomplete. `mike42/escpos-php`'s `NetworkPrintConnector` directly establishes a TCP Socket connection to the printer (default port 9100), avoiding potential encoding interference from Windows printer drivers .
2.  **Ensure file encoding**: Your PHP code file itself **must be saved in UTF-8 format without BOM**. If the file is GBK encoded, the Chinese characters will become garbled before being sent to the printer.
3.  **Chinese support**: By default, `mike42/escpos-php` uses an Epson-compatible profile. If your printer is not an Epson or does not support Chinese, you need to load the corresponding `CapabilityProfile` (such as `"simple"`) or switch to `ImagePrintBuffer` to render text as images .
4.  **Handle configuration file bugs**: The `read_databsae` function in your original PHP code has undefined variable bugs (`$printer_configs`), which will cause the printer configuration to fail to load. Before using the new code, please ensure your `database/data.json` content is correct and modify the reading logic.

### 🖨️ Mapping to Your Original Features

- **`check-status`**: Not directly supported in this library; it usually does not provide a server status query function. You can use `fsockopen` to check if the port is open.
- **`open-cashdrawer`**: Use `$printer->pulse();` .
- **`print-img`**: Use `EscposImage::load()` combined with `$printer->graphics($img);` or `$printer->bitImage($img);` .
- **`print-data` / `print-receipt`**: Use the `text()` method combined with formatting commands (`setJustification`, `setEmphasis`, etc.) to manually construct the receipt content.
