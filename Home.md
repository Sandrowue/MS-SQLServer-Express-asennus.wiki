# Asennus 
**SQL Server Express** asennus tehdään lataamalla asennusmediat osoitteesta
https://www.microsoft.com/en-us/sql-server/sql-server-downloads ja valitsemalla vaihtoehdoksi
SQL Server Express kohdasta Specialized Editions.

Asennushakemisto: `C:\Program Files\Microsoft SQL Server\`

Asennuskerran (instance) nimi: `SQLExpress`, ID: `SQLEXPRESS`

Tietokantapalvelimen komponentit käyttävät oletuspalvelutilejä (service account).

Aakkostusasetus on `Finnish_Swedish_CI_AS`

SQL Server Administrator tunnus `sa` aktivoitu, salasana `helenium`

| Hakemisto | Polku |
| --- | --- |
Data | `D:\ms sql server express\database_directory`
Transaktiologi | `D:\ms sql server express\database_directory_log`
Varmuuskopio | `D:\ms sql server express\backup_directory`

Asennuksen jälkeen tehdään palomuurisääntö, joka sallii liikenteen TCP-portiin 1433 kaikista verkoista (toimialue, yksityiset ja julkiset verkot).