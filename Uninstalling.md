1. First DISABLE the Taxonomy access module on page:
   "Administration >> Modules"
   (http://www.example.com/admin/modules).

2. After disabling, you can uninstall completely by choosing Taxonomy
   Access on page: 
   "Administration >> Modules >> Uninstall"
   (http://www.example.com/admin/modules/uninstall).

   This will remove all your settings of Taxonomy Access: variables and tables
   ('taxonomy_access_term' and 'taxonomy_access_default').

3. After uninstalling, if the site is experiencing problems with permissions to
   content, you can rebuild the permission cache.
   See "Troubleshooting" #8.
