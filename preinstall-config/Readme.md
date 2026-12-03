# preinstall-config: предустановленные приложения
BMS при первой загрузке устанавливает приложения из списка `preinstall-config`. Системные приложения, прежде всего `SceneBoard` (оболочка рабочего стола при `window_manager_use_sceneboard = true`), нельзя нормально поставить через `hdc install`:

* им нужен APL `system_core` и привилегии (`keepAlive`, `singleton`, привилегированные расширения), а отладочный профиль подписи их не даёт;
* приложение должно ставиться само при первом старте и не удаляться пользователем.

Всё это задаётся конфигами предустановки. BMS читает их из `/system/etc/app/` (а также из слоёв config policy: `/sys_prod/etc/app/`, `/chip_prod/etc/app/`; верхний слой перекрывает нижний) только при первой загрузке, то есть пока пуст `/data/service/el1/public/bms/bundle_manager_service/`. В рантайме эти файлы никто не создаёт: это часть продукта, они попадают в образ при сборке. В эталонных продуктах они лежат в `vendor/<vendor>/<product>/preinstall-config/`. У oneir он находится в `//oneir/preinstall-config`.

## Что внутри

| Файл | Куда ставится | Назначение |
|---|---|---|
| `install_list.json` | `/system/etc/app/` | Указывает, какие каталоги с HAP-файлами предустанавливать (`app_dir`) и можно ли удалить установленные приложения (`removable`). |
| `install_list_capability.json` | `/system/etc/app/` | Задаёт привилегии приложений, например `keepAlive`, `singleton` и `allowAppUsePrivilegeExtension`. Записи привязаны к `bundleName` и `app_signature` — SHA-256-отпечатку сертификата подписи. |
| `install_list_permissions.json` | `/system/etc/app/` | Содержит дополнительные разрешения для предустановленных приложений. Сейчас файл пуст. |
| `uninstall_list.json` | `/system/etc/app/` | Указывает, какие приложения удалить или восстановить при обновлении. Сейчас файл пуст. |

# Сборка

Для сборки используйте `./make.sh preinstall` в контейнере.
