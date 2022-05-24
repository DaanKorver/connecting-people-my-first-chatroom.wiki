Voordat we begonnen met deze sprint had ik al eerder een chat gemaakt met Socket.io. Maar ik wou alsnog vanaf scratch beginnen omdat ik het leuk vind om te maken. 

Een feature die mij niet eerder was gelukt is om aan te geven wie er op disconnect was geleaved. Daarom heb ik gewerkt met een username systeem. Deze username word toegevoegd aan het socket object op het moment dat er een gebruiker joined.

```js
socket.nickname = nickname
```

Daarnaast hield ik ook een Object bij die alle sockets bevat incl. naam. Zo kan ik makkelijk een lijst van online users bijhouden.