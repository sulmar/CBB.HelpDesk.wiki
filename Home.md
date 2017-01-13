Welcome to the CBB.HelpDesk wiki!

# Przydatne adresy
## Zbiór ustalonych tłumaczeń .NETowych
- https://github.com/adamsitnik/english-polish-dotnet-dictionary


# CTE (Common Table Expression)

`select * from (select * from Users `
	`where LastName = 'Sulecki)`
`where FirstName like 'M%'`


`with foundusers as`
`select * from Users `
	`where LastName = 'Sulecki`


`select * from foundusers`
`where FirstName like 'M%'`



