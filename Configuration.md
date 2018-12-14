As the executables are using Microsoft Configuration Extensions the settings can be
supplied using the environment variables or command line arguments as well as the
executables are looking for the '/settings/appsettings.json' and
'/secrets/appsettings.json' files so you can map a volumes in Docker at runtime.