Met de Windows Deployment Tool is het mogelijk om lokale Windows gebruikers toe te voegen aan de Pc. De gebruikers kunnen op 2 manieren toegevoegd worden aan de Pc.

1. Uploaden van een CSV bestand met daarin de gerbuikers
2. Invullen van de tabel in de Windows Deployment Tool.

Een combinatie van deze twee is ook mogelijk. Wanneer een CSV bestand is geüpload naar de Windows Deployment Tool kunnen daarna nog gebruikers aan de tabel toegevoegd worden. Er kunnen maximaal 20 gebruikers per keer worden toegevoegd.

Windows gebruikersnaam moet voldoen aan de volgende voorwaarden:
* De gebruikersnaam mag niet langer zijn dan 15 karakters
* De gebruikersnaam mag niet alleen uit spaties bestaan
* De gebruikersnaam mag niet alleen uit punten bestaan
* De volgende karakters mogen niet in een gebruikersnaam gebruikt worden
  * **" / \ [ ] : ; | = , + * ? < > @**
* De gebruikersnaam mag niet beginnen met een spatie
* De gebruikersnaam mag niet eindigen met een spatie

Alle velden zijn verplicht om in te vullen. Wanneer **Ja** wordt ingevuld in het veld **Administrator** zal de gebruiker worden toegevoegd aan de groep **Windows Administrators**. Wanneer er **Nee** wordt ingevuld in het veld **Administrator** zal de gebruiker aan de **Windows Users** groep worden toegevoegd.

Vul in het veld beschrijving een duidelijke omschrijving in van het account. 

Kolommen die gebruikt moeten worden in de CSV voor het toevoegen van de lokale Windows gebruikers zijn: `gebruikersnaam,wachtwoord,volledige naam,beschrijving,ja/nee`

**Bijvoorbeeld:**
Gebruikersnaam|Wachtwoord|Volledige naam|Beschrijving|Administrator
---|---|---|---|---|
jugio|WJ0oG-@oj8|Gio Jules|Applicatie gebruiker|Nee

**Import CSV** - Importeer gebruikers middels een CSV bestand wat voldoet aan de bovenstaande beschrijving.

**Leeg tabel** - Alle data wordt uit de tabel verwijderd. Huidige Windows gebruikers zullen niet verwijderd worden.

**Gebruikers toevoegen** - gebruikers die in de tabel staan worden toegevoegd aan Windows. Na het toevoegen zal de tabel automatisch leeggemaakt worden. 

![Screenshot Toevoegen gebruikers](https://github.com/jebr/windows-deployment-tool/blob/master/docs/wiki-docs/WDT-screenshot-add-users.png)
___

**Technische beschrijving**<br>
Windows Deployment Tool controleert op de ingevoerde gebruikersnaam en zal een melding geven bij het toevoegen van een ongeldige gebruikersnaam.