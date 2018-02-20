# Verkefni 1
## 1
Ubuntu Server er server útgáfa af open source stýrikerfinu Ubuntu sem er ákveðin distribution af Linux. Ubuntu Server er víð notað til þess að hýsa vefsíðum, gagnasöfnum og mikið meira vegna hversu svegjanleikt og high compatibilty stýrikerfið er. Sama á við margar aðrar Linux distributions en Ubuntu er lang vinsælast og þess begar meðal annars með eitt af stærstu samfælögum sem til er af server admins.
## 2
Apache og NginX (Engine X) eru http server-ar sem að gefa stýrikerfum aðgang að hyper text transfer protocol (http). Apache serverinn var stofnaður árið 1995 og varð hann 20 ára árið 2015, þess vegar er appeche server-in þekktari, með stærra samfélag og stundum meira stable heldur en NginX. NginX hinsvegar nýrri (2004) og hraðvirkari. Samkvæmt könnun sem var gerð Þá um lok 2017 voru 30% af top vinsælustu vefsíðunum að keyra NginX.
## 3
## Application Server
- Application server er module eða server sem að gefur ákveðnum applications aðgang að http server-um og service-um eins og Apache eða NginX til dæmis.
- ### CGI-break  CGI eða Common Gateway Interface er specification sem að býður upp á protocol fyrir server-inn að keyra forrit sem að býr til vefsíður dynamically.

# Verkefni 2
## 1
MVC er architecture sem að er vítt notaður til þess að modulize-a user interface eins, vefsíður og etc. Þetta architecture skiptir interface-inu í 3 hluti: Model, View og Controller. Í staðinn fyrir að útskýra það frekar er ég hér með [dæmi um MVC sem ég bjó til sjálfur.](https://github.com/BenediktSexyMan/Vef2/blob/master/Verk2/Modulization%20Plan.pdf)

## 2
### 2.1
AJAX er aðferð til þess að undir skilgreindum kringumstæðum kalla á upplýsingar í gegnum HTTP án þess að endurhlaða síðunna. Hér er dæmi um AJAX notkun: <https://lokaverkefni.herokuapp.com>
### 2.2
Websockets er aðferð til þess að búa til að búa til stöðuga tengingu á milli server og client. Þessi aðferð losnar einnig við að vinna í gegnum HTTP eins og AJAX þar sem að HTTP requests þurfa mikinn undirbúning og er þessi aðferð þess vegar hraðari og býr til minni traffic til servers-ins.

## 3
Þótt að MVC er víð notað og gott architecture til þess að fylgja þá getur stundum verið að controller-inn geti valdið nokkrum vandamálum þannig að margir nota öðruvísi gerð af MVC eins og MVVC, MVP og svo fleira út frá því sem passar fyrir þá. MV* er í raun bara nafn fyrir allar þessar aðferðir sem að byggja á MVC.