| MyCommand Wiki von darklolly0312 |
====================================

1. = Variablen, Placeholder und Scripts
2. = 
3. = 
4. = 
5. = Beispiele

====================================

1. Variablen, Placeholder und Script:

In Variablen können Werte eingespeichert werden, und jederzeit geändert und/oder abgerufen werden. Um beispielsweise einen /home, /sethome Befehl zu machen, muss man die Position, wo man den /sethome befehl eingegeben hat, in Variablen speichern. Hier ein Beispiel:

sethome:
  command: /sethome
  type: RUN_COMMAND
  runcmd:
  - '$Script$%PlayerData%home.x=$locX'
  - '$Script$%PlayerData%home.y=$locY'
  - '$Script$%PlayerData%home.z=$locZ'
  - '$text$&aZuhause erfolgreich gesetzt.'

Hier werden 3 Variablen gespeichert, die X-Position, Y-Position und die Z-Position. Also der genaue Standort.
Jetzt brauch man aber noch einen Befehl um zu dem Homepunkt zu teleportieren. 
Dafür hier ein weiteres Beispiel:

home:
  command: /home
  type: RUN_CONSOLE
  runcmd:
  - '/tp $player $PlayerData%home.x% $PlayerData%home.y% $PlayerData%home.z%'

Hier wird einfach der Vanillabefehl "/tp" benutzt, es kann aber auch "%PlayerOptions%teleport:" benutzt werden.
Mit dem "$PlayerData%VARIABLE%" kann man Variablen abrufen. Hier werden die gespeicherten Koordinaten zu dem "/tp" befehl hinzugefügt, also z.B. "/tp -361 68 121"

====================================


====================================


====================================


====================================

5. Beispiele: