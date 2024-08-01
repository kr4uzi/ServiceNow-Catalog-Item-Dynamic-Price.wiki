# Installation
Use the Marketplace Client to install this application

# Configuration
1. Navigate to Service Catalog > Catalog Administration > Pricing and enable the property 'glide.sc.use_custom_pricegenerator'\
<img width="1312" alt="image" src="https://github.com/user-attachments/assets/07ab8696-5180-4f6f-aaa8-4f80f45df3de">
2. Modify the CatalogPriceCalculator (/nav_to.do?uri=sys_script_include.do?sys_id=292768ba0a0a0b4400c27a5190b1c3be) and CatalogRecurringPriceCalculator(/nav_to.do?uri=sys_script_include.do?sys_id=756351003701300054b6a3549dbe5dda) so that they look like this:
<img width="470" alt="image" src="https://github.com/user-attachments/assets/5fd7518c-fb21-413e-b8b8-e5aad0504e5e">

```javascript
initialize : function(/* GlideRecord */ gr) {
  this.cpc = new SNC.CatalogPriceCalculator(gr);
  this.util = new x_376096_scp_price.Util(this, arguments); // <-- Add this to bottom of the ootb script include's initialize
},
	
calcPrice : function() {
  return this.util.calcPrice(); // <-- Add this to top of the ootb script include's calcPrice
  return this.cpc.calcPrice();
}
```

# Uninstallation
1. Deactivate the Property you activated in install-step 1
2. Revert the changes done to the OOTB script includes in install-step 2
3. Open the Application using the Application Picker and select "Delete"
