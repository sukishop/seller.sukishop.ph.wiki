1. Add header to get token to distinguish if request is coming from e-comm or inventory
2. Roles in master_db is either owner, staff, or customer
3. Roles in business_db (i.e. admin, secretary, encoder, etc) contains the permissions
4. Ist to test multi tenancy 
5. Create a new endpoint to check for user's business. If no business is found, redirect to register business. If multiple businesses are found, show select business modal.