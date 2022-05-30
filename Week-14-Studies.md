* [The yildizmus/swe573_2022_repo is cloned and dockerized under https://github.com/yildizmus/bounSWE573-2022.](https://github.com/yildizmus/bounSWE573-2022/commit/c6c982f6f6e021991d1c017b333a828fc0701760)
### While dockerized project files, the following problems were encountered and fixed.
* Django container built, bu it did'nt run, it was checked with docker logs and corrected.
* In django-compose.yml file building django container, volumes was tried to created by . :/code, but it wont' created opt/services/djangoapp/src folder under django container image, so full path - .:/opt/services/djangoapp/src was added into the volumes function of django container.
* In local docker, csrf not trusted 403 error was taken while adding new user, CSRF_TRUSTED_ORIGINS = ["http://0.0.0.0:8000", "https://0.0.0.0:8000"] environment variable was added to the settings.py file.
