# Inventory Management System

A straightforward, user-friendly inventory management system built with Python Flask and SQLite. This system allows you to manage product inventory, track stock levels, and generate purchase orders without the complexity of real-time syncing.

## Features

https://github.com/user-attachments/assets/39ed001d-cedf-4b18-adab-42c3fccc6d91


- **Product Management**: Add, edit, and track products with SKUs, descriptions, and supplier information
- **Supplier Management**: Maintain supplier contact information and details
- **Stock Tracking**: Record receipts, issues, and adjustments with automatic stock level updates
- **Purchase Orders**: Generate purchase orders with PDF export capability
- **Reports**: View low stock alerts, stock movement reports, and inventory summaries
- **User-Friendly Interface**: Clean, intuitive web interface that's easy to navigate

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. **Create a virtual environment (recommended):**

   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install Python dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**

   ```bash
   python inventory_system.py
   ```

   **Or use the startup script:**

   ```bash
   python start_system.py
   ```

4. **Access the system:**
   - Open your web browser
   - Navigate to `http://localhost:5000`
   - The system will automatically create the database and tables on first run

## System Overview

### Database Schema

The system uses SQLite with the following main tables:

- **Products**: Product information, stock levels, reorder points
- **Suppliers**: Supplier contact and company information
- **Stock Transactions**: All inventory movements (receipts, issues, adjustments)
- **Purchase Orders**: Purchase order headers and line items

### Key Features

#### Dashboard

- Overview of low stock alerts
- Recent transaction history
- Pending purchase orders
- Quick action buttons

#### Product Management

- Add new products with SKU, description, and supplier links
- Set reorder points and quantities
- Track current stock levels
- Edit product information

#### Stock Transactions

- Record stock receipts (incoming inventory)
- Log stock issues (outgoing inventory)
- Make inventory adjustments
- Automatic stock level updates

#### Purchase Orders

- Create purchase orders with multiple line items
- Generate PDF purchase orders for printing/emailing
- Track order status and delivery dates
- Link to suppliers and products

#### Reports

- Low stock alert report
- Stock movement report (last 30 days)
- Inventory summary statistics

## Usage Guide

### Adding Your First Product

1. **Add a Supplier** (optional but recommended):

   - Go to Suppliers → Add Supplier
   - Enter company name, contact person, phone, email, and address

2. **Add a Product**:

   - Go to Products → Add Product
   - Enter product name, SKU, description
   - Set current stock level, reorder point, and reorder quantity
   - Link to a supplier if applicable
   - Save the product

3. **Record Stock Transactions**:
   - Go to Transactions → Add Transaction
   - Select the product and transaction type (receipt/issue/adjustment)
   - Enter quantity and unit cost
   - Add reference number and notes
   - Save the transaction

### Managing Stock Levels

- **Stock levels are automatically updated** when you add transactions
- **Low stock alerts** appear on the dashboard when current stock ≤ reorder point
- **Use the "Update Stock" button** to recalculate all stock levels if needed

### Creating Purchase Orders

1. Go to Purchase Orders → Create Purchase Order
2. Select a supplier
3. Add items with quantities and unit costs
4. Set expected delivery date and add notes
5. Save the purchase order
6. Generate PDF for printing/emailing

### Customizing Reorder Points

- Edit any product to adjust reorder points and quantities
- The system will automatically flag products below reorder points
- Use the Reports section to see all low stock items

## File Structure

```
inventory_system/
├── inventory_system.py      # Main application file
├── requirements.txt         # Python dependencies
├── README.md               # This documentation
├── inventory.db            # SQLite database (created automatically)
└── templates/              # HTML templates
    ├── base.html
    ├── index.html
    ├── products.html
    ├── add_product.html
    ├── edit_product.html
    ├── suppliers.html
    ├── add_supplier.html
    ├── transactions.html
    ├── add_transaction.html
    ├── purchase_orders.html
    ├── create_purchase_order.html
    └── reports.html
```

## Maintenance

### Regular Tasks

1. **Update Stock Levels**: Use the "Update Stock" button on the dashboard to recalculate all stock levels
2. **Review Low Stock Alerts**: Check the dashboard regularly for products that need reordering
3. **Generate Purchase Orders**: Create POs for low stock items
4. **Record Transactions**: Log all inventory movements promptly

### Adding New Products

1. Go to Products → Add Product
2. Fill in all required fields
3. Set appropriate reorder points based on usage patterns
4. Link to suppliers for automatic PO generation

### Modifying Existing Products

1. Go to Products → click Edit on any product
2. Update information as needed
3. Adjust reorder points based on changing usage patterns
4. Save changes

### Backup

- The entire system is contained in the `inventory.db` file
- **Regularly backup this file** to prevent data loss
- Copy the entire folder to backup the complete system

## Troubleshooting

### Common Issues

1. **Port 5000 already in use**:

   - Change the port in `inventory_system.py` (line with `app.run(port=5000)`)
   - Or stop other applications using port 5000

2. **Database errors**:

   - Delete `inventory.db` and restart the application to recreate the database
   - Ensure you have write permissions in the application directory

3. **PDF generation issues**:
   - Ensure ReportLab is properly installed: `pip install reportlab`
   - Check that you have sufficient disk space

### Getting Help

- Check the browser console for JavaScript errors
- Look at the terminal/command prompt for Python error messages
- Ensure all dependencies are installed correctly

## Customization

### Modifying Fields

- Edit the HTML templates in the `templates/` folder to add or modify form fields
- Update the database schema in `inventory_system.py` if you need new fields
- Modify the Python code to handle new fields

### Adding New Features

- The system is built with Flask, making it easy to extend
- Add new routes in `inventory_system.py`
- Create new HTML templates for additional pages
- Modify the database schema as needed

## Security Notes

- This system is designed for local use and single-user scenarios
- For multi-user environments, consider adding authentication
- The database file contains all your data - keep it secure
- Regular backups are essential

## System Requirements

- **Minimum**: Python 3.7, 100MB disk space, 512MB RAM
- **Recommended**: Python 3.9+, 500MB disk space, 1GB RAM
- **Browser**: Modern web browser (Chrome, Firefox, Safari, Edge)

---

**Note**: This system is designed to be simple and maintainable. It doesn't require constant internet connectivity or complex server setups. All data is stored locally in the SQLite database file.
# Inventory-Fun
