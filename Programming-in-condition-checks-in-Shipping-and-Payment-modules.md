# Programming condition checks in Shipping and Payment modules

Each shipping and payment module can contain a function called check() which returns a boolean true or false depending on whether it should be shown on checkout to the customer.

By default, all check() functions in modules return true. (If the function is missing, then the parent class function will return true automatically). Any other checks can be performed, such as in the USPS shipping module which contains a check to see if any envelope options have been turned on. If nothing has been turned on, the function returns false so it is not shown.

You can use this check() function in your own shipping and payment modules (or modifying existing modules) to provide additional checks. 

For example, the USPS shipping module can be modified to only display if the shipping address is in the US. This is done by modifying the existing module, as so:

The original code for the module is:

	public function check() {

		//Shop owner must turn on what envelope options are available
		//if nothing has been turned on in Admin panel, return false so option
		//doesn't show up on checkout
		$vals = $this->getConfigValues(get_class($this));
		if(!$vals || count($vals) == 0)
			return false;
		return true;
	}

We see here that we check for configuration and return false if none exists. In all other cases return true, so the USPS option is shown on checkout.

We can modify the module like so:

	public function check() {

		//Shop owner must turn on what envelope options are available
		//if nothing has been turned on in Admin panel, return false so option
		//doesn't show up on checkout
		$vals = $this->getConfigValues(get_class($this));
		if(!$vals || count($vals) == 0)
			return false;

		if ($_SESSION['XLSWS_CART']->ShipCountry=="US") return true;
			
		return false;
	}


Here we have added a condition to look at the Cart within the current session. (The Session variable contains the cart in progress, so we can test conditions with it even though the order has not been finalized.) Here we view the ShipCountry variable. All variables are identical to the xlsws_cart table, where each field is converted to CamelCase. So the ship_country field is referenced as ShipCountry.

If the Country is US, then we return true to display the USPS module to the customer. If the shipping country is any other country, we return false so this is not an option. To the customer, this is dynamic. If they change their country, shipping will recalculate and the option will appear. 

Any cart field can be used to test conditions and return a true or false. 

Remember to extend your classes properly, by making a copy of the module and placing it in custom_includes/shipping or  custom_includes/payments instead of modifying the original. This ensures continued upgrades occur correctly with Web Store.
