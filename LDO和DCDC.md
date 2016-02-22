
DCDC模式的电源效率高

我不知道他内部结构哈，不过我估计他的射频部分耗电比较大，如果LDO的话，本身LDO的regulator就耗不少电，而DCDC的话效率非常高，90%以上
所以我猜是因为这部分的原因
 
我不太清楚它这里试啥用，不过对电源来说，LDO的输出是比较稳定的，DCDC的噪声比较大

LDO 的优点：压降低，稳，成本低，外接元件少，只需要旁路电容即可。
DC-DC 优点：效率高 缺点是噪声大。
总之，升压是一定要选DC-DC的，降压，是选择DCDC还是LDO，要在成本，效率，噪声和性能上比较。
http://ic-garden.cn/?p=1088 

http://www.elecfans.com/dianyuan/300659_2.html

DC/DC有Boost，Buck，Boost/Buck，（有人把Charge Pump也归为此类）。而LDO只有降压型。
