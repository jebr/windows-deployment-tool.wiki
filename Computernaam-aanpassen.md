De computernaam (hostname) van de computer moet aangepast worden voordat hij in productie wordt geplaatst. Het is belangrijk om een duidelijke naam te kiezen die beschrijft waar de Pc voor bedoeld is. De naam van de Pc moet aan een aantal voorwaarden voldoen. De voorwaarden zijn:
- De computernaam mag niet langer zijn dan 15 karakters
- De computernaam mag niet korter zijn dan 3 karakters
- In de computernaam mag alleen het teken **-** voorkomen
- De computernaam mag niet beginnen of eindigen met een **-**
- Er mogen zowel hoofd- als kleine letters gebruikt worden
- De volgende karakters mogen worden gebruikt
  - **a b c d e f g h i j k l m n o p q r s t u v w x y z 1 2 3 4 5 6 7 8 9 0**

De huidige computernaam is zichtbaar in de applicatie op de de hoofdpagina onder **Computernaam**. Ook is de computernaam op te vragen via de tab **Systeem informatie**

Voor het toepassen van de computernaam is het noodzakelijk dat de Pc herstart wordt. Het beste is om heel de Windows Deployment Tool te doorlopen en vervolgens de computer te herstarten om alle instellingen toe te passen.

___

**Technische beschrijving aanpassen computernaam**<br>
Windows Deployment Tool controleert de ingevoerde computernaam op bovenstaande voorwaarden, als hier niet aan wordt voldaan zal er een melding worden weergegeven.<br>

Voor het wijzigen van de computernaam wordt onderstaande syntax gebruikt:<br>
``Rename-Computer -NewName {nieuwe computernaam}``