# CREATING OUR FIRST APP
Since we don’t have any errors, yet. Let’s cd into our project (trial ) then create a new app called home 
cd trial 
python manage.py startapp home 

Our project (trial) doesn’t know that home exists yet so we have to let him know that we now have an app called home
We cd into our project then open the settings. py file 
You will see where it’s written Installed_apps, under that we write 
‘home.apps.HomeConfig’
Reason why we used ‘home.apps.HomeConfig’ instead of ‘home’ is because using the fully qualified app config class makes the app configuration more robust if its code changes 
#django #python