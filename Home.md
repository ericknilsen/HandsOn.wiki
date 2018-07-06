## Arquitetura da solução

![](https://github.com/ericknilsen/TccInspector/blob/master/docs/Arquitetura_ABNT.png)


## Setup (back-end)


## Setup (front-end)

- Instalação

```shell
$ git clone https://github.com/ericknilsen/TccInspector
$ cd tcc-inspetor/front-end/web/
$ npm install
```

- Configuração

Crie o arquivo _tcc-inspetor/front-end/web/src/assets/files/credentials.json_ com as credenciais de acesso aos serviços da AWS:

```json
{
  "bucketName": "BUCKET-NAME",
  "folder": "BUCKET-FOLDER",
  "region": "REGION",
  "accessKeyId": "ACCESS-KEY-ID",
  "secretAccessKey": "SECRET-ACCESS-KEY",
  "apiEndPoint": "API-GATEWAY-END-POINT"
}
```

- Execução

```shell
$ cd tcc-inspetor/front-end/web/
$ ng serve
```
Acesse o endereço [http://localhost:4200](http://localhost:4200)

