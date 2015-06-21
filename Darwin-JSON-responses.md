The Darwin API returns replacement bus data and other messages. These things aren't yet read by trntxt. I'm putting some example JSON responses here so that I can make trntxt handle them in the near future:

2 messages from NRCC
``` json
{"GetStationBoardResult":{"generatedAt":"2015-06-21T12:36:17.188Z","locationName":"Didcot Parkway","crs":"DID","filterLocationName":"Bath Spa","filtercrs":"BTH","nrccMessages":{"message":["Trains between Bristol Temple Meads / Westbury and Swindon are being disrupted. More details can be found in <A href=\"http://nationalrail.co.uk/service_disruptions/100675.aspx \">latest travel news</A>.","Buses replace trains between Oxford and Worcester Shrub Hill. More details can be found in <A href=\"http://nationalrail.co.uk/service_disruptions/100683.aspx\">Latest Travel News.</A>"]},"platformAvailable":true}}
```

A couple of buses
``` json
{"GetStationBoardResult":{"generatedAt":"2015-06-21T13:57:17.800Z","locationName":"Swindon","crs":"SWI","filterLocationName":"Bath Spa","filtercrs":"BTH","nrccMessages":{"message":["Buses replace trains between Bristol Temple Meads / Westbury and Swindon. More details can be found in <A href=\"http://nationalrail.co.uk/service_disruptions/100675.aspx\">latest travel news</A>."]},"platformAvailable":true,"busServices":{"service":[{"origin":{"location":[{"locationName":"Swindon","crs":"SWI"}]},"destination":{"location":[{"locationName":"Bath Spa","crs":"BTH"}]},"std":"15:53","etd":"On time","platform":"BUS","operator":"First Great Western","operatorCode":"GW","serviceID":"LUVkvTd1nYkn9NlG5iBLdg=="},{"origin":{"location":[{"locationName":"Swindon","crs":"SWI"}]},"destination":{"location":[{"locationName":"Bath Spa","crs":"BTH"}]},"std":"16:53","etd":"On time","platform":"BUS","operator":"First Great Western","operatorCode":"GW","serviceID":"0j3Tk+POsF6wMbctomdaXw=="}]}}}
```