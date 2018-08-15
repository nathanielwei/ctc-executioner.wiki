# Data
## "orderbook_bitfinex_btcusd_view.tsv"
The would-be data framework is
* col 1 [A]: index of the data vector
  * > e.g. 43
* col 2 [B]: bid1
  * > e.g. **11081**
* col 3 [C]: ask1
  * > e.g. **11082**
* col 4 [D]: not sure yet
  * > maybe: bid1 volume
  * > e.g. 139.92304329
* col 5 [E]: not sure yet
  * > maybe: ask1 volume
  * > e.g. 62.21447676
* col 6 [F]: not sure yet
  * > maybe: volume
  * > e.g. 202.13752005
* col 7 [G]: limit order book for buy side
  * > in one cell, it is a **list** contains several "**dictionary**"(s):   
[{"price": "**11081**", "amount": "1.27504112", "timestamp": "1516985025.0"},    
{"price": "11079", "amount": "0.16891004", "timestamp": "1516985025.0"},    
{"price": "11078", "amount": "7.28", "timestamp": "1516985025.0"},  
{"price": "11075", "amount": "0.38", "timestamp": "1516985025.0"},  
{"price": "11074", "amount": "0.76050554", "timestamp": "1516985025.0"},  
{"price": "11073", "amount": "1.4", "timestamp": "1516985025.0"},  
{"price": "11072", "amount": "19.01", "timestamp": "1516985025.0"},  
{"price": "11071", "amount": "8.85", "timestamp": "1516985025.0"},  
{"price": "11070", "amount": "0.5", "timestamp": "1516985025.0"},  
{"price": "11068", "amount": "12.1", "timestamp": "1516985025.0"},  
{"price": "11067", "amount": "14.9", "timestamp": "1516985025.0"},  
{"price": "11066", "amount": "12.66212722", "timestamp": "1516985025.0"},  
{"price": "11065", "amount": "2.65", "timestamp": "1516985025.0"},  
{"price": "11063", "amount": "8.39192897", "timestamp": "1516985025.0"},  
{"price": "11062", "amount": "1", "timestamp": "1516985025.0"},  
{"price": "11061", "amount": "2.19805508", "timestamp": "1516985025.0"},  
{"price": "11060", "amount": "1.33825785", "timestamp": "1516985025.0"},  
{"price": "11059", "amount": "0.02", "timestamp": "1516985025.0"},  
{"price": "11058", "amount": "0.4", "timestamp": "1516985025.0"},  
{"price": "11056", "amount": "7.7", "timestamp": "1516985025.0"},  
{"price": "11052", "amount": "19.39554747", "timestamp": "1516985025.0"},  
{"price": "11051", "amount": "8.04207", "timestamp": "1516985025.0"},  
{"price": "11049", "amount": "7.6", "timestamp": "1516985025.0"},  
{"price": "11047", "amount": "1", "timestamp": "1516985025.0"},  
{"price": "11045", "amount": "0.9006", "timestamp": "1516985025.0"}]
* col 7 [H]: limit order book for sell side
  * > in one cell, it is a **list** contains several "**dictionary**"(s):  
[{"price": "**11082**", "amount": "1.32741135", "timestamp": "1516985025.0"},  
{"price": "11083", "amount": "0.9076885", "timestamp": "1516985025.0"},  
{"price": "11085", "amount": "2.8", "timestamp": "1516985025.0"},  
{"price": "11086", "amount": "0.97313899", "timestamp": "1516985025.0"},  
{"price": "11087", "amount": "0.1", "timestamp": "1516985025.0"},  
{"price": "11090", "amount": "0.00901713", "timestamp": "1516985025.0"},  
{"price": "11091", "amount": "0.1", "timestamp": "1516985025.0"},  
{"price": "11097", "amount": "0.9018", "timestamp": "1516985025.0"},  
{"price": "11100", "amount": "6.71017774", "timestamp": "1516985025.0"},  
{"price": "11104", "amount": "0.2", "timestamp": "1516985025.0"},  
{"price": "11105", "amount": "0.2", "timestamp": "1516985025.0"},  
{"price": "11106", "amount": "0.4", "timestamp": "1516985025.0"},  
{"price": "11107", "amount": "0.02", "timestamp": "1516985025.0"},  
{"price": "11108", "amount": "1.5", "timestamp": "1516985025.0"},  
{"price": "11110", "amount": "2.8", "timestamp": "1516985025.0"},  
{"price": "11111", "amount": "2.5", "timestamp": "1516985025.0"},  
{"price": "11113", "amount": "0.005", "timestamp": "1516985025.0"},  
{"price": "11114", "amount": "8.95", "timestamp": "1516985025.0"},  
{"price": "11116", "amount": "1.00163202", "timestamp": "1516985025.0"},  
{"price": "11117", "amount": "1.4", "timestamp": "1516985025.0"},  
{"price": "11120", "amount": "17.06861103", "timestamp": "1516985025.0"},  
{"price": "11121", "amount": "2", "timestamp": "1516985025.0"},  
{"price": "11122", "amount": "7.45", "timestamp": "1516985025.0"},  
{"price": "11123", "amount": "1.127", "timestamp": "1516985025.0"},  
{"price": "11124", "amount": "1.763", "timestamp": "1516985025.0"}]
* col 6 [F]: time stamp
  * > e.g. 2018-01-26 17:43:45
  * > be careful: the items are not fully in chronological order  
    > * e.g. Row 3, 4, and 5 is not in chronological order