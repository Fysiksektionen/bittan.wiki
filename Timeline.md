# Timeline
Timeline that describes the general flow of a ticket purchase. Actions on the _client_ are denoted in _italics_ and the __server__ in __bold__. 

_enter fysikalen.se/biljett_ <br>
$\to$ __send React packet__ <br>
$\to$ _click on event_ <br>
$\to$ _click on book_ <br>
$\to$ __ticket reservation attempt__ <br>
$\to$ _Enter information_ <br>
$\to$ _click pay_ <br>
$\to$ __check if reservation is valid, otherwise renew or fail, start payment process and query swish for payment__ <br>
$\to$ _send to swish_ $\to$ _Pay in swish_ <br>
$\to$ _loading..._ <br>
$\to$ __confirmed from swish, send mail and set ticket to booked and paid__ <br>
$\to$ _order confirmed page_ 