# virtuoso.js
## Описание
### Каркас
Создадим простейшее представление:

SCg:

![Изображение утеряно](https://raw.githubusercontent.com/DmitryKosmich/virtuoso.js/master/wiki/example-1/1.png)

JSON:
```
{
    "sc_addr": "sc_addr_158957791",
    "name": "document",
    "inclusions": [
        {
            "sc_addr": "sc_addr_158957792",
            "name": "head"
        },
        {
            "sc_addr": "sc_addr_158957793",
            "name": "body",
            "inclusions": [
                {
                    "value": "Hello World"
                }
            ]
        }
    ]
}
```

HTML:
```
<!DOCTYPE html>
<html id="sc_addr_158957791">
    <head id="sc_addr_158957792"></head>
    <body id="sc_addr_158957793">Hello World</body>
</html>
```

Результат:

![Изображение утеряно](https://raw.githubusercontent.com/DmitryKosmich/virtuoso.js/master/wiki/example-1/result-1.png)