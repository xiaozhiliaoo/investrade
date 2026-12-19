# 88.技术交易系统新概念

平均真实波幅（ATR）、相对强弱指数（RSI）、动向指标（DMI/ADX）与抛物线转向（SAR）

ATR、RSI、DMI、ADX、ADXR、SAR、Swing Index、Volatility System、CSI

LOP:最低点
HIP:最高点
SIP:重要点
SIC:重要收盘价
SAR:多头离场，空头进场的点
ADXR:动向指标确定方向型运行

TR=MAX(H−L,|H−C|,|L−C|)
ATR= (ATRₜ₋₁ × (n − 1) + TRₜ) / n
ARC = ATR × 常数（k=3）
DM=今日区间突破昨日区间的最大部分
DI=DM/TR
DX= |+DI − −DI| / (+DI + −DI) × 100
ADXₜ = (ADXₜ₋₁ × (n − 1) + DXₜ) / n
ADXR = (当日 ADX + N 日前 ADX) / 2
DMI:+DI、−DI、DX、ADX、ADXR
RS = 平均上涨幅度 / 平均下跌幅度
RSI = 100 − 100 / (1 + RS)
X    = (H + L + C) / 3      
B1   = 2 * X - H
S1   = 2 * X - L
HBOP = 2 * X - 2 * L + H
LBOP = 2 * X - 2 * H + L
SI = 50 × (N / R) × (K / T)
N =  (Cₜ − Cₜ₋₁) + 0.5 × (Cₜ − Oₜ) + 0.25 × (Cₜ₋₁ − Oₜ₋₁)
K = max(|Hₜ − Cₜ₋₁|, |Lₜ − Cₜ₋₁|)
CSI = K × ADXR × ATR （越高，趋势越明显，排序工具）

六大系统：

1. 抛物线时间/价格系统 - SAR（CSI较高系统）
2. 波动交易系统 - ATR/ARC（CSI较高系统）
3. 方向交易系统 - DMI/ADX（CSI较高系统）
4. 趋势平衡点交易系统 - MTM（CSI较高系统）
5. 趋势调整系统 - B1/S1/HBOP/LBOP（同时处理震荡和趋势）
6. 摆动指数系统 - SI/ASI

大部分交易系统都是趋势跟随系统，但大部分商品在30%情况下，才有趋势形态。也就是70%情况下在亏钱。

波动：TR
方向：+DM/-DM
强度：DX

对应同花顺技术指标：ATR，SAR，DMI（ADX），ASI，RSI

波动止损类：SAR，ATR
方向强度类：DMI（ADX）
动量摆动类：RSI，ASI

所有指标都是价格的函数。

# 其它

枢轴点：经典，斐波那契，Camarilla，Woodie，DeMark