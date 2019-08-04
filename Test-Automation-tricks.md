### To automate uninstalling application in widows using Window management interface command 
1. open command prompt and enter $ "wmic" to wmic shell ->
  $ wmic

1. To list out installed applications (Command prompt)-
   $ product get name
2. to uninstall any application silently or with no interaction ->
    product name="application_name_to_uninstall" call uninstall /nointeractive
============================================
