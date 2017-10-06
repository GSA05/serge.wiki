1) Установите себе на компьютер оригинальный Serge
2) Скопируйте файл https://github.com/GSA05/serge/blob/plugin/SmartCAT/lib/Serge/Sync/Plugin/TranslationService/smartCAT.pm
в оригинальный Serge в папку lib/Serge/Sync/Plugin/TranslationService/
3) Установите CLI утилиту SmartCAT-sync (https://github.com/GSA05/SmartCAT-sync)
4) Настройте конфиг .serge для проекта примерно следующим образом:

        ts
        {
            # (STRING) TS plugin name
            plugin                      smartCAT

            # [OPTIONAL] Plugin data. Each plugin may have specific parameters
            # inside the `data` block. See the documentation for each specific
            # plugin for more information.
            data
            {
                # Unique project id (folder name) in SmartCAT
                project_id              0e811ad8-f350-475b-808f-895d85e54123

                # Path to SmartCAT-sync CLI utility that is used to sync
                # local translation files with SmartCAT project
                manage_pl_path          C:\Projects\SmartCAT-sync\bin\smartCAT-sync

                # API token information
                token_id                1458d8d4-f2cb-44ea-b033-4caff14ae123
                token                   2_w3tblx7yTPlvBplZe1f2Fv123

                # Absolute path to ts_files
                po_path                 C:\Projects\Serge\Test\po
            }
         }