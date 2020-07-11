1. Add header to get token to distinguish if request is coming from e-comm or inventory
2. Roles in master_db is either owner, staff, or customer
3. Roles in business_db (i.e. admin, secretary, encoder, etc) contains the permissions
4. Ist to test multi tenancy 
5. Create a new endpoint to check for user's business. If no business is found, redirect to register business. If multiple businesses are found, show select business modal.


![](https://scontent.fmnl3-2.fna.fbcdn.net/v/t1.15752-9/106382705_2671418319761797_3329272815470386381_n.png?_nc_cat=105&_nc_sid=ae9488&_nc_eui2=AeFh6VUonKzB_DK5bYkzHehembZKyGAUdQyZtkrIYBR1DGJebgvB93nfhzvH1-KRee-RoXtxxA8bV3NCz1pwte0V&_nc_ohc=x7zmhZ2Ur_oAX_7KnQB&_nc_ht=scontent.fmnl3-2.fna&oh=ab13cd29a9a10ae16213f61402c52313&oe=5F301E24)