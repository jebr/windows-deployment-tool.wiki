De volgende Windows instellingen kunnen uitgevoerd worden via de Windows Deployment Tool.

## Remote Desktop Activeren
Wanneer Remote Desktop wordt geactiveerd is het mogelijk om de Pc op afstand volledig over te nemen. [Uitleg over Remote Desktop _(Wikipedia)_](https://nl.wikipedia.org/wiki/Remote_desktop)

___

**Technische beschrijving RDP**<br>
Om RDP mogelijk te maken worden de volgende firewall instellingen toegepast.<br>
``Extern bureaublad - Gebruikersmodus (TCP-In)`` ``Enabled``<br>
``Extern bureaublad - Gebruikersmodus (UDP-In)`` ``Enabled``<br>
``Extern bureaublad - Schaduw (TCP-In)`` ``Enabled``

De volgende register aanpassingen zijn nodig om RDP mogelijk te maken.<br>
``HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\fDenyTSConnections`` ``0``<br>
``HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\\SecurityLayer`` ``0``<br>
``HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\\RDP-Tcp\\UserAuthentication`` ``0``
                


