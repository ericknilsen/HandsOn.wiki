
## Django Setup

- back-end
```shell
$ cd django/back-end/abnt_api/
$ pip install django-cors-headers
$ python manage.py migrate
$ python manage.py runserver
```

Configure a constante _FILE_PATH_ em _/django/back-end/abnt_api/abnt/constants.py_ para o valor "$PATH/django/back-end/abnt_api", onde $PATH é o caminho absoluto da aplicação.

- front-end

```shell
$ cd django/front-end/abnt-web/
$ npm install 
$ ng serve
```

Acesse o endereço [http://localhost:4200](http://localhost:4200)