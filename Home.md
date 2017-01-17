Welcome to the CBB.HelpDesk wiki!

# Przydatne adresy
 - Zbiór ustalonych tłumaczeń .NETowych
https://github.com/adamsitnik/english-polish-dotnet-dictionary

 - Przewodnik po Entity Framework
https://github.com/sulmar/ef-tutorial

- Pastebin
http://pastebin.com/

# Przydatne narzędzia

 - LinqPad
https://www.linqpad.net/

 - Przeglądarka do logów
https://sourceforge.net/projects/gamutlogviewer/

 - Sql Profiler Express
https://sourceforge.net/projects/gamutlogviewer/



# CTE (Common Table Expression)

Standardowe zapytanie SQL z podzapytaniem:

``` sql
select * from (select * from Users 
	where LastName = 'Sulecki)
where FirstName like 'M%';
```

To samo zapytanie z użyciem CTE
``` sql
with foundusers as
(select * from Users 
	where LastName = 'Sulecki)

select * from foundusers
where FirstName like 'M%'
```

Odpowiednik Linq
``` csharp
   var foundUsers = users
                .Where(user => user.LastName == "Sulecki");

     foundUsers = foundUsers
                    .Where(user => user.Imie.StartsWith("M"));
```




# Przydatne biblioteki
## Stateless - maszyna stanów

https://github.com/dotnet-state-machine/stateless

Wizualizacja grafu w formacie digraph
http://www.webgraphviz.com/

## NLog
https://github.com/nlog/nlog

## Web Api Client
```
Microsoft.AspNet.WebApi.Client
```

# Migracje
## Włączenie migracji
`Enable-Migrations`

## Dodanie migracji
`add-migration AddAgeToUser`

## Aktualizacja bazy danych
`update-database`

## Wygenerowanie skryptu
`update-database -script`
[Dodanie pliku do zasobów](https://www.screencast.com/t/13hLnljG4cmW)


## Wdrożenie (deployment)

Web Deploy
https://www.iis.net/learn/install/installing-publishing-technologies/installing-and-configuring-web-deploy-on-iis-80-or-later

## Decompiler
https://www.jetbrains.com/decompiler/

## Postman
https://www.getpostman.com/apps