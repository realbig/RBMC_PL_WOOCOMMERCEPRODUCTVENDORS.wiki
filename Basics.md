# Welcome to the wiki!

## URL's to know
_(see information about `vendors_slug` and `vendor_slug` below in [MLM Settings](#user-content-mlm-settings))_
- /shop/`vendor_slug`/ : This is your vendor's shop page. Anything purchased through here will be accredited to the vendor
- /`vendors_slug`/`vendor_slug`/ : This is the vendor's report page. Viewable by the applicable vendor, admins, or any vendors that are ancestors
- /`vendors_slug`/`vendor_slug`/modify/ : This is how the admin, ancestor vendors, and vendors themselves can modify their vendor-related settings (name, email, phone, slug, tier, parent)

## Sales Leader / Site Admin Information

### MLM Settings
By visiting (from the admin bar on left) Settings->MLM Settings, you have access to various, global plugin settings. This page primarily houses verbage related settings (note that `vendor_verbage` is used in this wiki; by default it is "Vendors", but can be changed). You can also change the Vendor's slug here (note that `vendor_slug` is used in this wiki; by default it is "vendor", but can be changed). 

### Global Report
By visiting (from the admin bar on left) WooCommerce->Reports->`vendor_verbage`, you can view a global report of all the vendors. This is helpful for calculating site-wide totals. Each column is sortable by clicking the column headings (click again to reverse the sort order). The total cost of sales is displayed below the table.

NOTE: If you're looking for more specific reports, visit the individual vendor report pages (`/{vendors_slug}/{vendor_slug}/`)

### Vendor Updates / Modifications
This page is accessible via (from the admin bar on settings) WooCommerce->Distributor Updates. This page shows all pending vendor changes. Whenever a vendor attempts to change something about one of his descendants (parent, commission tier, or deletion), the change is not made, but is shown in this list. You can see the current change count next to the menu item for quick reference. The pending change is also viewable to the vendor who is having the change made to them and to the vendor who made it.

You may either hit the green check mark to approve and push the change, or hit the red "x" to dismiss the change.

Much information about each change is provided (date, type, instigator, victim, old value, new value), and each column is fully sortable.

Any user that has the vendor role, but has not yet been manually approved here will also display as a change. The type will say "`vendor_verbage` not approved". When a vendor is not yet approved, their shop page will not be viewable, and so no one will be able to make purchases from them. You must first hit the green check mark. You cannot ignore these changes. The user should manually be removed, or changed to a different role. Once you do this, you may then chose to ignore the change, and it will disappear.

## Vendor Information

### Vendor Report Page
Each vendor has a report page they can view. These pages are only viewable by the vendor himself, the site admin / sales leader, and any ancestor of that vendor. This page shows some basic report information about the sales history.

#### Date Picker
First you can see the date-picker. This is a per-literal-month basis. You can select an individual month, or a range of months. Hit "GO" to refresh the page with the new date range. Hit the "+" or "-" next to "GO" to add or remove the amount of months viewable. ALL figures listed on the page will only pertain to the selected date range. The default is the current month.

#### Totals
Next is the totals. You have "Sales" and "Commission". The "Sales" figure shows total net sales for the date period. If the current vendor is a level 1, they also can see a "Sales Bonus" below the total figure. This is calculated by the following parameters:

- Must have a least 10 child vendors.
- Each child vendor must have at least $100 in sales for the month period.
- Date range must be only one month.

The "Commission" figure shows the total commission, as well as the pending commission. Any commission that is attached to an order that is not at least 30 days old **from today** is considered pending. Any commission that is attached to an order that is at least 30 days old **from today** is considered final, and is added to the total.

#### Sold Products
This next section displays every item sold in the given date range. Provided is the product name and link, the price it was sold at (not necessarily the current price), and the commission of that product.

#### Your Vendors
Last on the page is a list of the vendor's descendants. Displayed is the vendor avatar and vendor name / link. The indentation shows the depth of the vendor.

### Vendor Modify Page
This page can be accessed by either entering the proper url `/{vendors_slug}/{vendor_slug}/modify` or by clicking on "Modify `vendor_verbage`" on the report page.

This page is fairly dynamic. There are 4 situations possible when viewing this page:

1. You are a site admin / sales leader: You can view and edit all vendor information immediately (including deletion of the vendor)
2. You are an ancestor vendor of the page being viewed: You can edit only the parent and commission tier. Personal information is not editable / viewable. All changes will not be immediate, but rather be pending approval from the sales leader / site admin (explained above).
3. You are the vendor of the page being viewed: You can edit your personal information (email, phone, slug, name), but you cannot edit your parent or your commission tier. Only personal information is viewable. All changes are immediate.
4. You are a vendor, but not the current vendor being viewed, or an ancestor OR you are not logged in: The page simply shows an error saying "Cannot view this `vendor_verbage`".