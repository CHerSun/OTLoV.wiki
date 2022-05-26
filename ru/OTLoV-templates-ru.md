## Названия шаблонов

Шаблоны обычно называются по типу логов, которые они обрабатывают, и по вендору, если относятся к одному вендору.

После имени шаблона (не файла) указывается **число в квадратных скобках**. Это число показывает уровень проработанности шаблона. Примерные значения:

Уровень | Звёзды | Описание
------|-------|---------------
`1`   | ⭐    | шаблон только начат. Задел на будущее / альфа версия. Не стоит использовать в бою.
`2`   | ⭐⭐ | шаблон уже немного проработан. Бета версия.
`3`   | ⭐⭐⭐ | шаблон более или менее готов к использованию. Большая часть деталей уже присутствует.
`4`   | ⭐⭐⭐⭐ | шаблон почти полон.
`5`   | ⭐⭐⭐⭐⭐ | шаблон можно считать законченным (он активно используется и давно не было каких-то активных правок). Маловероятно, что данный статус будет использован.

Пожалуйста, имейте ввиду, что логи - не статичны. Они меняются разработчиками от версии к версии софта / прошивок. В реальности вряд ли когда-то можно сказать, что шаблон полностью закончен. Всегда могут появится изменения в форматировании, в статусах, переменных, и даже в наборе данных. Помните, что OTLoV призван помогать вам, а не заменять. Руководствуйтесь здравым смыслом.

## Текущие шаблоны

Лог                  | Уровень | Вендор / оборудование / софт | Чем собирается
---------------------|---------|------------------------------|-------------------------------------
Brocade supportsave  | ⭐     | Brocade FC SAN switches      | `supportsave`
Cisco show tech      | ⭐⭐   | Cisco switches               | `show tech-support details`
ddump                | ⭐⭐   | Seagate enclosures           | GEM CLI `ddump`
EMC spcollect        | ⭐⭐   | EMC storages                 | `spcollect` - распаковать `*_sus*` архивы
EMC Service data     | ⭐     | EMC storages                  | Несколько способов сбора. Один из них - командой `svc_dc`. Распаковать архивы SP в отдельные папки.
Fortinet             | ⭐⭐   | Fortinet switches            |
HPE 3par eventlog    | ⭐     | HPE 3Par storage             | Insplore
HPE ACU / ADU report | ⭐⭐⭐ | HPE SmartArrays / enclosures | `acureport` or `adureport`
HPE EVA config       | ⭐⭐   | HPE EVA storage (legacy)     | get_config SSSU script
HPE GSP              | ⭐     | HPE legacy BCS servers with GSP | HPE GSP logs collection instructions. Logs in keyword mode.
HPE MP               | ⭐     | HPE BCS servers with MP       | HPE MP logs collection instructions. Logs in keyword mode.
HPE Nickel           | ⭐⭐⭐⭐ | HPE servers running HP-UX OS | IBM nickel script or old HP nickel script
HPE OA               | ⭐⭐⭐ | HPE blade servers            | Onboard Administrator show all script
Lenovo DE            | ⭐⭐   | Lenovo DE storages           |
Netapp FAS           | ⭐      | Netapp FAS storages          |
Riverbed Sysdump     | ⭐⭐   | Riverbed appliances          | System dump
Store.logs (TXT)     | ⭐⭐⭐ | Multiple vendors' storages (legacy) | standard logs collection
Store.logs v1 (XML)  | ⭐⭐⭐⭐ | DotHill, HPE MSAs, Dell PowerVault ME, Lenovo DS and other storages | standard logs collection
Store.logs v2 (XML)  | ⭐⭐⭐ | Seagate, HPE MSA, Dell PowerVault ME, Lenovo DS and other storages | standard logs collection

> ВАЖНО: Шаблоны никогда не могут быть полностью завершены. Отклик знающих людей очень нужен. Если вы хотите правок в шаблоны или готовы поделиться своими знаниями по конкретным логам - пожалуйста, свяжитесь со мной или создайте Issue в репозитории.

> ВАЖНО: Вы можете добавить ваши наработки по шаблонам в базовый пакет, если вы согласны с тем, что ваши наработки будут использованы в пакете.
