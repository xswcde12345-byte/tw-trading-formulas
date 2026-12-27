# 永豐 e-Leader & 富途牛牛 (FTNN) 全部自編程式彙整

> 最後同步時間：`2026-12-27 12:43:57`（e-Leader 共 `25` 支，富途共 `21` 支）

## 一、永豐 e-Leader 系統交易與選股（XML）

### [e-Leader] `DMIIII` (strategy)
- 檔案：`eleader/strategy/DMIIII.xml` | 停損停利：最大損失=50.00pt
- **買進 (`PYTHONBUY`)**：
```python
n = 11
mm = 11
tr1 = ema(max3(h-l, abs(h-c[1]), abs(l-c[1])), n)
hd = h - h[1]
ld = l[1] - l
pdi = ema(iff(hd>ld, iff(hd>0, hd, 0), 0), n)*100/tr1
mdi = ema(iff(ld>hd, iff(ld>0, ld, 0), 0), n)*100/tr1
a1 = ema(abs(mdi-pdi)/(mdi+pdi+0.0001)*100, mm)
a2 = ema(a1, mm)
(cross(a1, a2)) & (pdi > mdi) & (c > ma(c, 36))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
n = 11
mm = 11
tr1 = ema(max3(h-l, abs(h-c[1]), abs(l-c[1])), n)
hd = h - h[1]
ld = l[1] - l
pdi = ema(iff(hd>ld, iff(hd>0, hd, 0), 0), n)*100/tr1
mdi = ema(iff(ld>hd, iff(ld>0, ld, 0), 0), n)*100/tr1
a1 = ema(abs(mdi-pdi)/(mdi+pdi+0.0001)*100, mm)
a2 = ema(a1, mm)
cross(a2, a1)
```
- **賣出 (`PYTHONSELL`)**：
```python
n = 11
mm = 11
tr1 = ema(max3(h-l, abs(h-c[1]), abs(l-c[1])), n)
hd = h - h[1]
ld = l[1] - l
pdi = ema(iff(hd>ld, iff(hd>0, hd, 0), 0), n)*100/tr1
mdi = ema(iff(ld>hd, iff(ld>0, ld, 0), 0), n)*100/tr1
a1 = ema(abs(mdi-pdi)/(mdi+pdi+0.0001)*100, mm)
a2 = ema(a1, mm)
(cross(a1, a2)) & (pdi < mdi) & (c < ma(c, 36))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
n = 11
mm = 11
tr1 = ema(max3(h-l, abs(h-c[1]), abs(l-c[1])), n)
hd = h - h[1]
ld = l[1] - l
pdi = ema(iff(hd>ld, iff(hd>0, hd, 0), 0), n)*100/tr1
mdi = ema(iff(ld>hd, iff(ld>0, ld, 0), 0), n)*100/tr1
a1 = ema(abs(mdi-pdi)/(mdi+pdi+0.0001)*100, mm)
a2 = ema(a1, mm)
cross(a2, a1)
```

### [e-Leader] `DMII_FKD_3M` (strategy)
- 檔案：`eleader/strategy/DMII_FKD_3M.xml` | 停損停利：最大損失=1.00%、目標獲利=2.50%
- 備註：DMII(11,11) A1>A2 up + FastKD(5,3) 30/70 cross, 3m all-session, SL 1.0% TP 2.5%
- **買進 (`PYTHONBUY`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
a2 = ema(a1, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi >= mdi) & (a1 > a2) & (a1 > a1[1]) & (cross(fk, fd)) & (fk[1] <= 30)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
a2 = ema(a1, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi < mdi) & (a1 > a2) & (a1 > a1[1]) & (cross(fd, fk)) & (fk[1] >= 70)
```
- **賣出 (`PYTHONSELL`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
a2 = ema(a1, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi < mdi) & (a1 > a2) & (a1 > a1[1]) & (cross(fd, fk)) & (fk[1] >= 70)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
a2 = ema(a1, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi >= mdi) & (a1 > a2) & (a1 > a1[1]) & (cross(fk, fd)) & (fk[1] <= 30)
```

### [e-Leader] `DMII_FKD_5M` (strategy)
- 檔案：`eleader/strategy/DMII_FKD_5M.xml` | 停損停利：最大損失=0.80%、目標獲利=2.00%
- 備註：DMII(11,11) A1 up + FastKD(5,3) 20/80 cross, 5m all-session, SL 0.8% TP 2.0%
- **買進 (`PYTHONBUY`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi >= mdi) & (a1 > a1[1]) & (cross(fk, fd)) & (fk[1] <= 20)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi < mdi) & (a1 > a1[1]) & (cross(fd, fk)) & (fk[1] >= 80)
```
- **賣出 (`PYTHONSELL`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi < mdi) & (a1 > a1[1]) & (cross(fd, fk)) & (fk[1] >= 80)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
adiff = iff(mdi >= pdi, mdi - pdi, pdi - mdi)
a1 = ema(adiff / (mdi + pdi) * 100, 11)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(pdi >= mdi) & (a1 > a1[1]) & (cross(fk, fd)) & (fk[1] <= 20)
```

### [e-Leader] `FVG嚴格` (strategy)
- 檔案：`eleader/strategy/FVG嚴格.xml` | 停損停利：最大損失=50.00pt
- 備註：FVG嚴格 2026-12-18: strict FVG + 36MA trend filter + 50pt max stoploss
- **買進 (`PYTHONBUY`)**：
```python
rng = h - l
avgr = ma(rng, 10)[2]
midr = rng[1]
midbody = abs(c[1] - o[1])
midok = (midr > 0) & (avgr > 0) & (midbody >= midr * 0.5) & (midr >= avgr)
(l > h[2]) & ((l - h[2]) >= avgr * 0.1) & (c[1] > o[1]) & (midok) & (c > ma(c, 36))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c, 10)
```
- **賣出 (`PYTHONSELL`)**：
```python
rng = h - l
avgr = ma(rng, 10)[2]
midr = rng[1]
midbody = abs(c[1] - o[1])
midok = (midr > 0) & (avgr > 0) & (midbody >= midr * 0.5) & (midr >= avgr)
(h < l[2]) & ((l[2] - h) >= avgr * 0.1) & (c[1] < o[1]) & (midok) & (c < ma(c, 36))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c, 10)
```

### [e-Leader] `FVG量` (strategy)
- 檔案：`eleader/strategy/FVG量.xml` | 停損停利：最大損失=50.00pt
- 備註：SuperTrend approx ATR10 x3, 20 bars, 1min, day session
- **買進 (`PYTHONBUY`)**：
```python
(c > hhv(h,30)[1]) & (v > ma(v,20)*3) & (c > o) & (c-l > (h-l)*0.8) & (c > ma(c,20)) & (l > h[2])
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c,10)
```
- **賣出 (`PYTHONSELL`)**：
```python
(c < o) & (h-c > (h-l)*0.8) & (c < ma(c,20)) & (h < l[2])
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c,10)
```

### [e-Leader] `GROK的3分` (strategy)
- 檔案：`eleader/strategy/GROK的3分.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
cross(ma(c,5), ma(c,20)) and c > ma(c,20)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
cross(ma(c,20), ma(c,5))
```
- **賣出 (`PYTHONSELL`)**：
```python
cross(ma(c,20), ma(c,5)) and c < ma(c,20)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
cross(ma(c,5), ma(c,20))
```

### [e-Leader] `N字買點3` (strategy)
- 檔案：`eleader/strategy/N字買點3.xml` | 停損停利：無停損停利設定
- 備註：N pattern point 5 + MA20 filter (v3d, plain and syntax like N5), TX 3min, long+short, max loss 100pt
- **買進 (`PYTHONBUY`)**：
```python
(ref(hhv(h,10),1) > ref(hhv(h,30),11)) & (ref(llv(l,5),1) > ref(llv(l,40),1)) & (ref(llv(l,5),1) < ref(hhv(h,10),1) - (ref(hhv(h,10),1) - ref(llv(l,40),1)) * 0.382) & (c < ref(hhv(h,10),1)) & (c > ref(h,1)) & (c > o) & (c > ma(c,60)) & (ma(c,60) > ref(ma(c,60),5)) & (c > ma(c,20))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
(c < ref(llv(l,5),1)) | (c > ref(hhv(h,10),1) + (ref(hhv(h,10),1) - ref(llv(l,5),1)))
```
- **賣出 (`PYTHONSELL`)**：
```python
(ref(llv(l,10),1) < ref(llv(l,30),11)) & (ref(hhv(h,5),1) < ref(hhv(h,40),1)) & (ref(hhv(h,5),1) > ref(llv(l,10),1) + (ref(hhv(h,40),1) - ref(llv(l,10),1)) * 0.382) & (c > ref(llv(l,10),1)) & (c < ref(l,1)) & (c < o) & (c < ma(c,60)) & (ma(c,60) < ref(ma(c,60),5)) & (c < ma(c,20))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
(c > ref(hhv(h,5),1)) | (c < ref(llv(l,10),1) - (ref(hhv(h,5),1) - ref(llv(l,10),1)))
```

### [e-Leader] `N字買點5` (strategy)
- 檔案：`eleader/strategy/N字買點5.xml` | 停損停利：無停損停利設定
- 備註：N pattern point 5, TX 3min, long+short, MA60 trend filter (no signal in range), max loss 100pt, flat before close
- **買進 (`PYTHONBUY`)**：
```python
(ref(hhv(h,10),1) > ref(hhv(h,30),11)) & (ref(llv(l,5),1) > ref(llv(l,40),1)) & (ref(llv(l,5),1) < ref(hhv(h,10),1) - (ref(hhv(h,10),1) - ref(llv(l,40),1)) * 0.382) & (c < ref(hhv(h,10),1)) & (c > ref(h,1)) & (c > o) & (c > ma(c,60)) & (ma(c,60) > ref(ma(c,60),5))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
(c < ref(llv(l,5),1)) | (c > ref(hhv(h,10),1) + (ref(hhv(h,10),1) - ref(llv(l,5),1)))
```
- **賣出 (`PYTHONSELL`)**：
```python
(ref(llv(l,10),1) < ref(llv(l,30),11)) & (ref(hhv(h,5),1) < ref(hhv(h,40),1)) & (ref(hhv(h,5),1) > ref(llv(l,10),1) + (ref(hhv(h,40),1) - ref(llv(l,10),1)) * 0.382) & (c > ref(llv(l,10),1)) & (c < ref(l,1)) & (c < o) & (c < ma(c,60)) & (ma(c,60) < ref(ma(c,60),5))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
(c > ref(hhv(h,5),1)) | (c < ref(llv(l,10),1) - (ref(hhv(h,5),1) - ref(llv(l,10),1)))
```

### [e-Leader] `SQZ15` (strategy)
- 檔案：`eleader/strategy/SQZ15.xml` | 停損停利：無停損停利設定
- 備註：SQZ15 BB squeeze breakout, 15min, TX day session. Stop 130pt, flat by 13:25 manually
- **買進 (`PYTHONBUY`)**：
```python
cross(c,bollbandtop(20,2)) and llv((bollbandtop(20,2)-bollbandbot(20,2))/ma(c,20),8) <= llv((bollbandtop(20,2)-bollbandbot(20,2))/ma(c,20),100)[8]*1.15
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c,20)
```
- **賣出 (`PYTHONSELL`)**：
```python
cross(bollbandbot(20,2),c) and llv((bollbandtop(20,2)-bollbandbot(20,2))/ma(c,20),8) <= llv((bollbandtop(20,2)-bollbandbot(20,2))/ma(c,20),100)[8]*1.15
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c,20)
```

### [e-Leader] `ma_cross` (strategy)
- 檔案：`eleader/strategy/ma_cross.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
cross(ma(c,5), ma(c,20))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
cross(ma(c,20), ma(c,5))
```

### [e-Leader] `大量支撐回測` (strategy)
- 檔案：`eleader/strategy/大量支撐回測.xml` | 停損停利：無停損停利設定
- 備註：3分K 只做多 大量K低點支撐回測。停損請手動設：最大損失50點、獲利了結100點；開當沖收盤前平倉。研究用，回測不穩定
- **買進 (`PYTHONBUY`)**：
```python
(iff(ref(v,1)>ref(ma(v,20),2)*2,ref(l,1),iff(ref(v,2)>ref(ma(v,20),3)*2,ref(l,2),iff(ref(v,3)>ref(ma(v,20),4)*2,ref(l,3),iff(ref(v,4)>ref(ma(v,20),5)*2,ref(l,4),iff(ref(v,5)>ref(ma(v,20),6)*2,ref(l,5),iff(ref(v,6)>ref(ma(v,20),7)*2,ref(l,6),iff(ref(v,7)>ref(ma(v,20),8)*2,ref(l,7),iff(ref(v,8)>ref(ma(v,20),9)*2,ref(l,8),iff(ref(v,9)>ref(ma(v,20),10)*2,ref(l,9),iff(ref(v,10)>ref(ma(v,20),11)*2,ref(l,10),0))))))))))>0) & (llv(l,5)<=iff(ref(v,1)>ref(ma(v,20),2)*2,ref(l,1),iff(ref(v,2)>ref(ma(v,20),3)*2,ref(l,2),iff(ref(v,3)>ref(ma(v,20),4)*2,ref(l,3),iff(ref(v,4)>ref(ma(v,20),5)*2,ref(l,4),iff(ref(v,5)>ref(ma(v,20),6)*2,ref(l,5),iff(ref(v,6)>ref(ma(v,20),7)*2,ref(l,6),iff(ref(v,7)>ref(ma(v,20),8)*2,ref(l,7),iff(ref(v,8)>ref(ma(v,20),9)*2,ref(l,8),iff(ref(v,9)>ref(ma(v,20),10)*2,ref(l,9),iff(ref(v,10)>ref(ma(v,20),11)*2,ref(l,10),0))))))))))+15) & (llv(c,5)>=iff(ref(v,1)>ref(ma(v,20),2)*2,ref(l,1),iff(ref(v,2)>ref(ma(v,20),3)*2,ref(l,2),iff(ref(v,3)>ref(ma(v,20),4)*2,ref(l,3),iff(ref(v,4)>ref(ma(v,20),5)*2,ref(l,4),iff(ref(v,5)>ref(ma(v,20),6)*2,ref(l,5),iff(ref(v,6)>ref(ma(v,20),7)*2,ref(l,6),iff(ref(v,7)>ref(ma(v,20),8)*2,ref(l,7),iff(ref(v,8)>ref(ma(v,20),9)*2,ref(l,8),iff(ref(v,9)>ref(ma(v,20),10)*2,ref(l,9),iff(ref(v,10)>ref(ma(v,20),11)*2,ref(l,10),0))))))))))) & (c>o) & (c>ref(h,1))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
(iff(ref(v,1)>ref(ma(v,20),2)*2,ref(l,1),iff(ref(v,2)>ref(ma(v,20),3)*2,ref(l,2),iff(ref(v,3)>ref(ma(v,20),4)*2,ref(l,3),iff(ref(v,4)>ref(ma(v,20),5)*2,ref(l,4),iff(ref(v,5)>ref(ma(v,20),6)*2,ref(l,5),iff(ref(v,6)>ref(ma(v,20),7)*2,ref(l,6),iff(ref(v,7)>ref(ma(v,20),8)*2,ref(l,7),iff(ref(v,8)>ref(ma(v,20),9)*2,ref(l,8),iff(ref(v,9)>ref(ma(v,20),10)*2,ref(l,9),iff(ref(v,10)>ref(ma(v,20),11)*2,ref(l,10),0))))))))))>0) & (c<iff(ref(v,1)>ref(ma(v,20),2)*2,ref(l,1),iff(ref(v,2)>ref(ma(v,20),3)*2,ref(l,2),iff(ref(v,3)>ref(ma(v,20),4)*2,ref(l,3),iff(ref(v,4)>ref(ma(v,20),5)*2,ref(l,4),iff(ref(v,5)>ref(ma(v,20),6)*2,ref(l,5),iff(ref(v,6)>ref(ma(v,20),7)*2,ref(l,6),iff(ref(v,7)>ref(ma(v,20),8)*2,ref(l,7),iff(ref(v,8)>ref(ma(v,20),9)*2,ref(l,8),iff(ref(v,9)>ref(ma(v,20),10)*2,ref(l,9),iff(ref(v,10)>ref(ma(v,20),11)*2,ref(l,10),0))))))))))-10)
```

### [e-Leader] `平台突破` (strategy)
- 檔案：`eleader/strategy/平台突破.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
((ref(hhv(h,20),1)-ref(llv(l,20),1))>=ref(llv(l,20),1)*0.15) & ((ref(hhv(h,20),1)-ref(llv(l,20),1))<=ref(llv(l,20),1)*0.25) & (c>ref(hhv(h,20),1)) & (c>=ref(c,1)*1.07) & ((h-c)<=(h-l)*0.1) & (v>=ref(ma(v,20),1)*2) & (v>=1000) & (ma(c,20)>ma(c,60))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c<ma(c,20)
```

### [e-Leader] `快速KD_MAO_15M` (strategy)
- 檔案：`eleader/strategy/快速KD_MAO_15M.xml` | 停損停利：無停損停利設定
- 備註：快速KD(5,3) + MAO(5,20) 順勢策略（建議套用 15 分 K）
- **買進 (`PYTHONBUY`)**：
```python
mao = ma(c, 5) - ma(c, 20)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(mao > 0) & (cross(fk, fd))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
ma(c, 5) < ma(c, 20)
```
- **賣出 (`PYTHONSELL`)**：
```python
mao = ma(c, 5) - ma(c, 20)
fk = stochfastk(5)
fd = stochfastd(5, 3)
(mao < 0) & (cross(fd, fk))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
ma(c, 5) > ma(c, 20)
```

### [e-Leader] `期貨3分` (strategy)
- 檔案：`eleader/strategy/期貨3分.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
(cross(ma(c,8),ma(c,33))) & (ma(c,33)>ma(c,33)[3]) & (c-ma(c,33)>10)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
cross(ma(c,33), ma(c,8))
```
- **賣出 (`PYTHONSELL`)**：
```python
(cross(ma(c,33),ma(c,8))) & (ma(c,33)<ma(c,33)[3]) & (ma(c,33)-c>10)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
cross(ma(c,8),ma(c,33))
```

### [e-Leader] `期貨冠2` (strategy)
- 檔案：`eleader/strategy/期貨冠2.xml` | 停損停利：最大損失=150.00pt
- 備註：SuperTrend approx ATR10 x3, 20 bars, 1min, day session
- **買進 (`PYTHONBUY`)**：
```python
(abs(ema(c,20)-ema(c,60)) > 0.5*atr(14)) & (c > ref(llv((h+l)/2 + 4.5*atr(14), 14), 1)) & (c > ema(c,100))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ref(hhv((h+l)/2 - 4.5*atr(14), 14), 1)
```
- **賣出 (`PYTHONSELL`)**：
```python
(abs(ema(c,20)-ema(c,60)) > 0.5*atr(14)) & (c < ref(hhv((h+l)/2 - 4.5*atr(14), 14), 1)) & (c < ema(c,100))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ref(llv((h+l)/2 + 4.5*atr(14), 14), 1)
```

### [e-Leader] `期貨冠軍_雙引擎` (strategy)
- 檔案：`eleader/strategy/期貨冠軍_雙引擎.xml` | 停損停利：無停損停利設定
- 備註：期貨冠軍【雙引擎版：順勢突破 + 盤整0.382】（5分K全盤/日盤，完全使用 & / | / ~ 合規語法）。
引擎一（順勢盤：|EMA20-EMA60| > 0.5*EMA_ATR14）：突破 4.5*ATR14 通道且順 EMA100 進場，跌破/突破反向 ATR 通道出場。
引擎二（盤整盤）：創25根極值後突破 0.236 進場，破前5根極值或達 0.382 出場。
出場透過 barsince 自動辨識進場來源，避免順勢單被盤整 0.382 提早洗出；如需固定停損點數可在停損視窗勾選最大損失。
- **買進 (`PYTHONBUY`)**：
```python
ll5 = llv(l, 5)
hh5 = hhv(h, 5)
hh25 = hhv(h, 25)
ll25 = llv(l, 25)
b236 = ll5 + (hh25 - ll5) * 0.236
s236 = hh5 - (hh5 - ll25) * 0.236
e20 = ema(c, 20)
e60 = ema(c, 60)
e100 = ema(c, 100)
tr1 = max3(h - l, abs(h - ref(c, 1)), abs(l - ref(c, 1)))
atr14 = ema(tr1, 14)
mid = (h + l) / 2
up_atr = llv(mid + 4.5 * atr14, 14)
is_trend = abs(e20 - e60) > 0.5 * atr14
is_range = abs(e20 - e60) <= 0.5 * atr14
tb_raw = (is_trend) & (c > ref(up_atr, 1)) & (c > e100)
tb_prev = (abs(ref(e20, 1) - ref(e60, 1)) > 0.5 * ref(atr14, 1)) & (ref(c, 1) > ref(up_atr, 2)) & (ref(c, 1) > ref(e100, 1))
t_buy = (tb_raw) & (~(tb_prev))
rb0 = (is_range) & (ll5 < ref(llv(l, 20), 5)) & (c > b236) & (ref(c, 1) <= ref(b236, 1))
rs0 = (is_range) & (hh5 > ref(hhv(h, 20), 5)) & (c < s236) & (ref(c, 1) >= ref(s236, 1))
r_buy = (rb0) & (~(rs0))
(t_buy) | (r_buy)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
ll5 = llv(l, 5)
hh5 = hhv(h, 5)
hh25 = hhv(h, 25)
ll25 = llv(l, 25)
b236 = ll5 + (hh25 - ll5) * 0.236
b382 = ll5 + (hh25 - ll5) * 0.382
s236 = hh5 - (hh5 - ll25) * 0.236
e20 = ema(c, 20)
e60 = ema(c, 60)
e100 = ema(c, 100)
tr1 = max3(h - l, abs(h - ref(c, 1)), abs(l - ref(c, 1)))
atr14 = ema(tr1, 14)
mid = (h + l) / 2
up_atr = llv(mid + 4.5 * atr14, 14)
dn_atr = hhv(mid - 4.5 * atr14, 14)
is_trend = abs(e20 - e60) > 0.5 * atr14
is_range = abs(e20 - e60) <= 0.5 * atr14
tb_raw = (is_trend) & (c > ref(up_atr, 1)) & (c > e100)
tb_prev = (abs(ref(e20, 1) - ref(e60, 1)) > 0.5 * ref(atr14, 1)) & (ref(c, 1) > ref(up_atr, 2)) & (ref(c, 1) > ref(e100, 1))
t_buy = (tb_raw) & (~(tb_prev))
rb0 = (is_range) & (ll5 < ref(llv(l, 20), 5)) & (c > b236) & (ref(c, 1) <= ref(b236, 1))
rs0 = (is_range) & (hh5 > ref(hhv(h, 20), 5)) & (c < s236) & (ref(c, 1) >= ref(s236, 1))
r_buy = (rb0) & (~(rs0))
bt0 = barsince(t_buy)
br0 = barsince(r_buy)
tbd = iff(t_buy, 0, iff(bt0 > 0, bt0, 99999))
rbd = iff(r_buy, 0, iff(br0 > 0, br0, 99999))
from_t = (tbd <= rbd) & (tbd < 99999)
((from_t) & (c < ref(dn_atr, 1))) | ((~(from_t)) & ((c < ref(ll5, 1)) | (c > b382)))
```
- **賣出 (`PYTHONSELL`)**：
```python
ll5 = llv(l, 5)
hh5 = hhv(h, 5)
hh25 = hhv(h, 25)
ll25 = llv(l, 25)
b236 = ll5 + (hh25 - ll5) * 0.236
s236 = hh5 - (hh5 - ll25) * 0.236
e20 = ema(c, 20)
e60 = ema(c, 60)
e100 = ema(c, 100)
tr1 = max3(h - l, abs(h - ref(c, 1)), abs(l - ref(c, 1)))
atr14 = ema(tr1, 14)
mid = (h + l) / 2
dn_atr = hhv(mid - 4.5 * atr14, 14)
is_trend = abs(e20 - e60) > 0.5 * atr14
is_range = abs(e20 - e60) <= 0.5 * atr14
ts_raw = (is_trend) & (c < ref(dn_atr, 1)) & (c < e100)
ts_prev = (abs(ref(e20, 1) - ref(e60, 1)) > 0.5 * ref(atr14, 1)) & (ref(c, 1) < ref(dn_atr, 2)) & (ref(c, 1) < ref(e100, 1))
t_sell = (ts_raw) & (~(ts_prev))
rb0 = (is_range) & (ll5 < ref(llv(l, 20), 5)) & (c > b236) & (ref(c, 1) <= ref(b236, 1))
rs0 = (is_range) & (hh5 > ref(hhv(h, 20), 5)) & (c < s236) & (ref(c, 1) >= ref(s236, 1))
r_sell = (rs0) & (~(rb0))
(t_sell) | (r_sell)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
ll5 = llv(l, 5)
hh5 = hhv(h, 5)
hh25 = hhv(h, 25)
ll25 = llv(l, 25)
b236 = ll5 + (hh25 - ll5) * 0.236
s236 = hh5 - (hh5 - ll25) * 0.236
s382 = hh5 - (hh5 - ll25) * 0.382
e20 = ema(c, 20)
e60 = ema(c, 60)
e100 = ema(c, 100)
tr1 = max3(h - l, abs(h - ref(c, 1)), abs(l - ref(c, 1)))
atr14 = ema(tr1, 14)
mid = (h + l) / 2
up_atr = llv(mid + 4.5 * atr14, 14)
dn_atr = hhv(mid - 4.5 * atr14, 14)
is_trend = abs(e20 - e60) > 0.5 * atr14
is_range = abs(e20 - e60) <= 0.5 * atr14
ts_raw = (is_trend) & (c < ref(dn_atr, 1)) & (c < e100)
ts_prev = (abs(ref(e20, 1) - ref(e60, 1)) > 0.5 * ref(atr14, 1)) & (ref(c, 1) < ref(dn_atr, 2)) & (ref(c, 1) < ref(e100, 1))
t_sell = (ts_raw) & (~(ts_prev))
rb0 = (is_range) & (ll5 < ref(llv(l, 20), 5)) & (c > b236) & (ref(c, 1) <= ref(b236, 1))
rs0 = (is_range) & (hh5 > ref(hhv(h, 20), 5)) & (c < s236) & (ref(c, 1) >= ref(s236, 1))
r_sell = (rs0) & (~(rb0))
bt0 = barsince(t_sell)
br0 = barsince(r_sell)
tsd = iff(t_sell, 0, iff(bt0 > 0, bt0, 99999))
rsd = iff(r_sell, 0, iff(br0 > 0, br0, 99999))
from_t = (tsd <= rsd) & (tsd < 99999)
((from_t) & (c > ref(up_atr, 1))) | ((~(from_t)) & ((c > ref(hh5, 1)) | (c < s382)))
```

### [e-Leader] `期貨冠軍做法` (strategy)
- 檔案：`eleader/strategy/期貨冠軍做法.xml` | 停損停利：最大損失=100.00pt
- 備註：Champion (based on original): new high/low + enter on 23.6% fib break, exit at swing extreme or 38.2%, fixed and/or to &/|, removed MACD/volume filters, max loss 100pt
- **買進 (`PYTHONBUY`)**：
```python
(llv(l,5) < ref(llv(l,20),5)) & (c > llv(l,5)+(hhv(h,25)-llv(l,5))*0.236) & (ref(c,1) <= ref(llv(l,5),1)+(ref(hhv(h,25),1)-ref(llv(l,5),1))*0.236)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
(c < ref(llv(l,5),1)) | (c > llv(l,5)+(hhv(h,25)-llv(l,5))*0.382)
```
- **賣出 (`PYTHONSELL`)**：
```python
(hhv(h,5) > ref(hhv(h,20),5)) & (c < hhv(h,5)-(hhv(h,5)-llv(l,25))*0.236) & (ref(c,1) >= ref(hhv(h,5),1)-(ref(hhv(h,5),1)-ref(llv(l,25),1))*0.236)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
(c > ref(hhv(h,5),1)) | (c < hhv(h,5)-(hhv(h,5)-llv(l,25))*0.382)
```

### [e-Leader] `禿破` (strategy)
- 檔案：`eleader/strategy/禿破.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
(c > hhv(h,15)[1]) & (v > ma(v,15)*1.5) & (c > o) & ((c - l) / (h - l) > 0.7)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c,10)
```
- **賣出 (`PYTHONSELL`)**：
```python
(c < llv(l,15)[1]) & (v > ma(v,15)*1.5) & (c < o) & ((h - c) / (h - l) > 0.7)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c,10)
```

### [e-Leader] `禿破2` (strategy)
- 檔案：`eleader/strategy/禿破2.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
(c > hhv(h,30)[1]) & (v > ma(v,20)*2) & (c > o) & ((c - l) / (h - l) > 0.8) & (c > ma(c,20))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c,10)
```
- **賣出 (`PYTHONSELL`)**：
```python
(c < llv(l,30)[1]) & (v > ma(v,20)*2) & (c < o) & ((h - c) / (h - l) > 0.8) & (c < ma(c,20))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c,10)
```

### [e-Leader] `禿破2_DMII雲帶` (strategy)
- 檔案：`eleader/strategy/禿破2_DMII雲帶.xml` | 停損停利：無停損停利設定
- 備註：禿破2 + DMII 雲帶過濾（建議套用 5 分 K）
- **買進 (`PYTHONBUY`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
(c > hhv(h, 30)[1]) & (v > ma(v, 20) * 2) & (c > o) & ((c - l) / (h - l) > 0.8) & (c > ma(c, 20)) & (pdi >= mdi)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c, 10)
```
- **賣出 (`PYTHONSELL`)**：
```python
tr1 = ema(truerange(), 11)
hd = h - h[1]
ld = l[1] - l
dmp = ema(iff((hd > 0) & (hd > ld), hd, 0), 11)
dmm = ema(iff((ld > 0) & (ld > hd), ld, 0), 11)
pdi = dmp * 100 / tr1
mdi = dmm * 100 / tr1
(c < llv(l, 30)[1]) & (v > ma(v, 20) * 2) & (c < o) & ((h - c) / (h - l) > 0.8) & (c < ma(c, 20)) & (pdi < mdi)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c, 10)
```

### [e-Leader] `禿破2_改` (strategy)
- 檔案：`eleader/strategy/禿破2_改.xml` | 停損停利：無停損停利設定

### [e-Leader] `禿破2_改2` (strategy)
- 檔案：`eleader/strategy/禿破2_改2.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
(c > hhv(h,60)[1]) & (v > ma(v,20)*3) & (c > o) & ((c - l) / (h - l) > 0.8) & (c > ma(c,20))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ma(c,10)
```
- **賣出 (`PYTHONSELL`)**：
```python
(c < llv(l,60)[1]) & (v > ma(v,20)*3) & (c < o) & ((h - c) / (h - l) > 0.8) & (c < ma(c,20))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ma(c,10)
```

### [e-Leader] `超級趨勢` (strategy)
- 檔案：`eleader/strategy/超級趨勢.xml` | 停損停利：無停損停利設定
- 備註：SuperTrend approx ATR10 x3, 20 bars, 1min, day session
- **買進 (`PYTHONBUY`)**：
```python
c > ref(llv((h+l)/2+3*atr(10),20),1)
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < ref(hhv((h+l)/2-3*atr(10),20),1)
```
- **賣出 (`PYTHONSELL`)**：
```python
c < ref(hhv((h+l)/2-3*atr(10),20),1)
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > ref(llv((h+l)/2+3*atr(10),20),1)
```

### [e-Leader] `順勢` (strategy)
- 檔案：`eleader/strategy/順勢.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
(c > llv(l,14)[1] + 5*(ma(h,14)[1] - ma(l,14)[1])) & (c > ma(c,100))
```
- **買單出場 (`PYTHONBUYSETT`)**：
```python
c < hhv(h,14)[1] - 5*(ma(h,14)[1] - ma(l,14)[1])
```
- **賣出 (`PYTHONSELL`)**：
```python
(c < hhv(h,14)[1] - 5*(ma(h,14)[1] - ma(l,14)[1])) & (c < ma(c,100))
```
- **賣單出場 (`PYTHONSELLSETT`)**：
```python
c > llv(l,14)[1] + 5*(ma(h,14)[1] - ma(l,14)[1])
```

### [e-Leader] `量能突破選股` (search)
- 檔案：`eleader/search/量能突破選股.xml` | 停損停利：無停損停利設定
- **買進 (`PYTHONBUY`)**：
```python
_ret_val_ = ref(hhv(h,30),1) <= ref(llv(l,30),1) * 1.2 and c > ref(hhv(h,30),1) and v >= ref(ma(v,20),1) * 1.5 and c <= ref(hhv(h,30),1) * 1.05
```


---

## 二、富途牛牛 (FTNN) 全部自編指標公式

### [富途] `N3` (nn3)
- 檔案：`futu/N3.txt`
```text
{N字型 多空 3分 嚴格版}
HH10:=REF(HHV(H,10),1);
LL5:=REF(LLV(L,5),1);
LL40:=REF(LLV(L,40),1);
LL10:=REF(LLV(L,10),1);
HH5:=REF(HHV(H,5),1);
HH40:=REF(HHV(H,40),1);
M20:MA(C,20),COLORRED;
M60:MA(C,60),COLORBLUE;
VOK:=V>MA(V,20)*1.5;
B0:=HH10>REF(HHV(H,30),11) AND LL5>LL40 AND LL5<HH10-(HH10-LL40)*0.382 AND C<HH10 AND C>REF(H,1) AND C>O AND C>M60 AND M60>REF(M60,5) AND C>M20 AND M20>M60 AND VOK;
S0:=LL10<REF(LLV(L,30),11) AND HH5<HH40 AND HH5>LL10+(HH40-LL10)*0.382 AND C>LL10 AND C<REF(L,1) AND C<O AND C<M60 AND M60<REF(M60,5) AND C<M20 AND M20<M60 AND VOK;
BUYX:=B0 AND COUNT(B0,20)=1;
SELLX:=S0 AND COUNT(S0,20)=1;
BUYEXIT:=(C<LL5 OR C>HH10+(HH10-LL5)) AND BARSLAST(BUYX)<20 AND BARSLAST(BUYX)>0;
SELLEXIT:=(C>HH5 OR C<LL10-(HH5-LL10)) AND BARSLAST(SELLX)<20 AND BARSLAST(SELLX)>0;
DRAWTEXT(BUYX,L*0.999,'多'),COLORRED;
DRAWTEXT(SELLX,H*1.001,'空'),COLORGREEN;
DRAWTEXT(BUYEXIT AND NOT(REF(BUYEXIT,1)),H*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(SELLEXIT AND NOT(REF(SELLEXIT,1)),L*0.999,'平空'),COLORCYAN;
```

### [富途] `N5` (N55)
- 檔案：`futu/N5.txt`
```text
{N字型 多空 5分 調整版}
HH10:=REF(HHV(H,10),1);
LL5:=REF(LLV(L,5),1);
LL40:=REF(LLV(L,40),1);
LL10:=REF(LLV(L,10),1);
HH5:=REF(HHV(H,5),1);
HH40:=REF(HHV(H,40),1);
M20:MA(C,20),COLORRED;
M60:MA(C,60),COLORBLUE;
B0:=HH10>REF(HHV(H,30),11) AND LL5>LL40 AND LL5<HH10-(HH10-LL40)*0.236 AND C<HH10 AND C>REF(H,1) AND C>O AND C>M60;
S0:=LL10<REF(LLV(L,30),11) AND HH5<HH40 AND HH5>LL10+(HH40-LL10)*0.236 AND C>LL10 AND C<REF(L,1) AND C<O AND C<M60;
BUYX:=B0 AND HHV(REF(B0,1),5)<1;
SELLX:=S0 AND HHV(REF(S0,1),5)<1;
BE:=C<LL5 OR C>HH10+(HH10-LL5);
SE:=C>HH5 OR C<LL10-(HH5-LL10);
BUYEXIT:=BE AND NOT(REF(BE,1)) AND HHV(REF(BUYX,1),20)>0;
SELLEXIT:=SE AND NOT(REF(SE,1)) AND HHV(REF(SELLX,1),20)>0;
DRAWTEXT(BUYX,L*0.999,'多'),COLORRED;
DRAWTEXT(SELLX,H*1.001,'空'),COLORGREEN;
DRAWTEXT(BUYEXIT,H*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(SELLEXIT,L*0.999,'平空'),COLORCYAN;
```

### [富途] `EMA` (指數移動平均線)
- 檔案：`futu/EMA.txt`
```text
EMA1:EMA(CLOSE,P1),COLORFF8D1E;
EMA2:EMA(CLOSE,P2),COLOR0CAEE6;
EMA3:EMA(CLOSE,P3),COLORE970DC;
EMA4:EMA(CLOSE,P4),COLOR0080FF;
EMA5:EMA(CLOSE,P5),COLOR22C57E;
EMA6:EMA(CLOSE,P6),COLORFF6060;
EMA7:EMA(CLOSE,P7),COLOR13FFFF;
EMA8:EMA(CLOSE,P8),COLOR808080;
EMA9:EMA(CLOSE,P9),COLOR954FFF;
EMA10:EMA(CLOSE,P10),COLORFBCD2D;
```

### [富途] `NINE` (神奇九轉)
- 檔案：`futu/NINE.txt`
```text
A1:=C>REF(C,4);
NT:=BARSLASTCOUNT(A1);
TJ11:=NT=9;
TJ13:=ISLASTBAR AND BETWEEN(NT,5,9);
AY:=(BACKSET(TJ11>0,9) OR BACKSET(TJ13>0,NT))*NT;
DRAWNUMBER((AY > 0 AND AY < 9), H, AY, 0, N), COLORFF00FF;
DRAWNUMBER(NT = 9, H, 9, 0, N), COLORGREEN;

B1:=C<REF(C,4);
NT0:=BARSLASTCOUNT(B1);
TJ21:=NT0=9 ;
TJ23:=ISLASTBAR AND BETWEEN(NT0,5,9);
AY1:=(BACKSET(TJ21>0,9) OR BACKSET(TJ23>0,NT0))*NT0;
DRAWNUMBER((AY1 > 0 AND AY1 < 9), L, AY1, 0, -1*N), COLORGREEN;
DRAWNUMBER(NT0 = 9, L, 9, 0, -1*N), COLORFF00FF;
```

### [富途] `BOLL` (布林線)
- 檔案：`futu/BOLL.txt`
```text
DIS:=STDP(CLOSE,SD);
MID:MA(CLOSE,SD),COLORFFAEC9;
UPPER:MID+WIDTH*DIS,COLORFFC90E;
LOWER:MID-WIDTH*DIS,COLOR0CAEE6;
```

### [富途] `BBI` (多空指數)
- 檔案：`futu/BBI.txt`
```text
BBI:(MA(CLOSE,M1)+MA(CLOSE,M2)+MA(CLOSE,M3)+MA(CLOSE,M4))/4,COLORFF8D1E;
```

### [富途] `KDJ` (隨機指標)
- 檔案：`futu/KDJ.txt`
```text
RSV:=(CLOSE-LLV(LOW,P1))/(HHV(HIGH,P1)-LLV(LOW,P1))*100;
K:SMA(RSV,P2,1),COLORFF8D1E;
D:SMA(K,P3,1),COLOR0CAEE6;
J:3*K-2*D,COLORE970DC;
```

### [富途] `BRK` (BRK)
- 檔案：`futu/BRK.txt`
```text
HH10:=REF(HHV(H,10),1);
LL10:=REF(LLV(L,10),1);
M10:MA(C,10),COLORMAGENTA;
M20:MA(C,20),COLORRED;
VOK:=V>MA(V,20)*1.2;
B0:=C>HH10 AND VOK AND C>O AND C-L>(H-L)*0.5 AND C>M20;
S0:=C<LL10 AND VOK AND C<O AND H-C>(H-L)*0.5 AND C<M20;
BUYX:=B0 AND HHV(REF(B0,1),5)<1;
SELLX:=S0 AND HHV(REF(S0,1),5)<1;
BUYEXIT:=CROSS(M10,C) AND HHV(REF(BUYX,1),20)>0;
SELLEXIT:=CROSS(C,M10) AND HHV(REF(SELLX,1),20)>0;
DRAWTEXT(BUYX,L*0.999,'多'),COLORRED;
DRAWTEXT(SELLX,H*1.001,'空'),COLORGREEN;
DRAWTEXT(BUYEXIT,H*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(SELLEXIT,L*0.999,'平空'),COLORCYAN;
```

### [富途] `EMAA` (均線)
- 檔案：`futu/EMAA.txt`
```text
M20:MA(C,20),COLORWHITE;
D20:MA(C,60),COLORYELLOW;
D80:MA(C,240),COLORMAGENTA;
UPK:=C>D20;
STICKLINE(UPK,H,L,0,0),COLORRED;
STICKLINE(UPK,O,C,0.71,0),COLORRED;
STICKLINE(NOT(UPK),H,L,0,0),COLORGREEN;
STICKLINE(NOT(UPK),O,C,0.71,0),COLORGREEN;
VB:=V>MA(V,20)*1.1 AND C>O;
VS:=V>MA(V,20)*1.1 AND C<O;
B0:=C>D20 AND C>M20 AND HHV(REF(VB,1),3)>0 AND C>REF(H,1) AND C>O;
S0:=C<D20 AND C<M20 AND HHV(REF(VS,1),3)>0 AND C<REF(L,1) AND C<O;
BUYX:=B0 AND HHV(REF(B0,1),3)<1;
SELLX:=S0 AND HHV(REF(S0,1),3)<1;
BUYEXIT:=CROSS(M20,C) AND HHV(REF(BUYX,1),40)>0;
SELLEXIT:=CROSS(C,M20) AND HHV(REF(SELLX,1),40)>0;
DRAWTEXT(BUYX,L*0.999,'多'),COLORRED;
DRAWTEXT(SELLX,H*1.001,'空'),COLORGREEN;
DRAWTEXT(BUYEXIT,H*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(SELLEXIT,L*0.999,'平空'),COLORCYAN;
```

### [富途] `DMII` (DMII)
- 檔案：`futu/DMII.txt`
```text
N:=11; MM:=11;
TR1:=EMA(MAX(MAX(H-L,ABS(H-REF(C,1))),ABS(L-REF(C,1))),N);
HD:=H-REF(H,1); LD:=REF(L,1)-L;
DMP:=EMA(IF(HD>0 AND HD>LD,HD,0),N);
DMM:=EMA(IF(LD>0 AND LD>HD,LD,0),N);
PDI:=DMP*100/TR1; MDI:=DMM*100/TR1;
ADX:=EMA(ABS(MDI-PDI)/(MDI+PDI)*100,MM);
ADXR:=EMA(ADX,MM);
STICKLINE(PDI>=MDI,ADX,ADXR,2,0),COLORRED;
STICKLINE(PDI<MDI,ADX,ADXR,2,0),COLORGREEN;
A1:ADX,COLORMAGENTA,LINETHICK5;
A2:ADXR,COLORCYAN,LINETHICK5;
```

### [富途] `ARO-OSC` (ARO-OSC)
- 檔案：`futu/ARO-OSC.txt`
```text
N:=11;
AO:=(LLVBARS(LOW,N+1)-HHVBARS(HIGH,N+1))*100/N;
AROOSC:AO,NODRAW;
STICKLINE(AO>0,0,AO,4,0),COLORRED;
STICKLINE(AO<0,0,AO,4,0),COLORBLUE;
ZERO:0,COLORGRAY;
TOP:100,COLORGRAY;
BOTTOM:-100,COLORGRAY;
```

### [富途] `FVG` (fvg嚴格)
- 檔案：`futu/FVG.txt`
```text
{FVG嚴格【完整含平倉＋防洗版】- 富途主圖 (100% 對齊 E-LEADER FVG嚴格.XML)}

{1. 基礎波動與 36MA 趨勢濾網}
RNG:=H-L;
AVGR:=REF(MA(RNG,10),2);
MIDR:=REF(RNG,1);
MIDBODY:=ABS(REF(C,1)-REF(O,1));
MA10:=MA(C,10);
MA36:MA(C,36),COLORYELLOW,LINETHICK2;

{2. 原始多空進場與出場訊號}
MIDOK:=MIDR>0 AND AVGR>0 AND MIDBODY>=MIDR*0.5 AND MIDR>=AVGR;
RAW_B:=L>REF(H,2) AND (L-REF(H,2))>=AVGR*0.1 AND REF(C,1)>REF(O,1) AND MIDOK AND C>MA36;
RAW_S:=H<REF(L,2) AND (REF(L,2)-H)>=AVGR*0.1 AND REF(C,1)<REF(O,1) AND MIDOK AND C<MA36;
RAW_BE:=C<MA10;
RAW_SE:=C>MA10;

{3. 防重複洗版狀態控制}
BD:=IF(BARSLAST(RAW_B)>=0,BARSLAST(RAW_B),99999);
SD:=IF(BARSLAST(RAW_S)>=0,BARSLAST(RAW_S),99999);
BED:=IF(BARSLAST(RAW_BE)>=0,BARSLAST(RAW_BE),99999);
SED:=IF(BARSLAST(RAW_SE)>=0,BARSLAST(RAW_SE),99999);

BULLFVG:=RAW_B AND REF(BD,1)>=MIN(REF(SD,1),REF(BED,1));
BEARFVG:=RAW_S AND REF(SD,1)>=MIN(REF(BD,1),REF(SED,1));

BEV:=RAW_BE AND BD>0 AND BD<99999;
SEV:=RAW_SE AND SD>0 AND SD<99999;
TBED:=IF(BARSLAST(BEV)>=0,BARSLAST(BEV),99999);
TSED:=IF(BARSLAST(SEV)>=0,BARSLAST(SEV),99999);

BEXIT:=BEV AND REF(TBED,1)>=BD AND BD<SD;
SEXIT:=SEV AND REF(TSED,1)>=SD AND SD<BD;

{4. 主圖標記（紅多、綠空、紫平多、青平空）}
DRAWTEXT(BULLFVG,L*0.999,'多FVG'),COLORRED;
DRAWTEXT(BEARFVG,H*1.001,'空FVG'),COLORGREEN;
DRAWTEXT(BEXIT,H*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(SEXIT,L*0.999,'平空'),COLORCYAN;
```

### [富途] `DMI-1` (dmi多空)
- 檔案：`futu/DMI-1.txt`
```text
N:=11; MM:=11;
TR1:=EMA(MAX(MAX(HIGH-LOW,ABS(HIGH-REF(CLOSE,1))),ABS(LOW-REF(CLOSE,1))),N);
HD:=HIGH-REF(HIGH,1);
LD:=REF(LOW,1)-LOW;
PDI:=EMA(IF(HD>LD AND HD>0,HD,0),N)*100/TR1;
MDI:=EMA(IF(LD>HD AND LD>0,LD,0),N)*100/TR1;
A1:=EMA(ABS(MDI-PDI)/(MDI+PDI+0.0001)*100,MM);
A2:=EMA(A1,MM);
BUYX:=CROSS(A1,A2) AND PDI>MDI;
SELLX:=CROSS(A1,A2) AND PDI<MDI;
EXITX:=CROSS(A2,A1);
INL:=BARSLAST(BUYX)<BARSLAST(EXITX);
INS:=BARSLAST(SELLX)<BARSLAST(EXITX);
DRAWTEXT(BUYX,LOW*0.999,'多'),COLORRED;
DRAWTEXT(SELLX,HIGH*1.001,'空'),COLORGREEN;
DRAWTEXT(EXITX AND REF(INL,1),HIGH*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(EXITX AND REF(INS,1),LOW*0.999,'平空'),COLORCYAN;
```

### [富途] `STOK` (盤中兆多維空間)
- 檔案：`futu/STOK.txt`
```text
{仿盤中兆・多維空間（副圖指標，建議套用 5 分 K）}

{1. 基礎量價與資金流計算}
RV := IF(V > MA(V, 20) * 3, 3, V / (MA(V, 20) + 1));
CLV := (2 * C - H - L) / (H - L + 0.01);
CMF12 := SUM(CLV * V, 12) / (SUM(V, 12) + 1);

LC := REF(C, 1);
RSI5 := SMA(MAX(C - LC, 0), 5, 1) / (SMA(ABS(C - LC), 5, 1) + 0.0001) * 100;
RSI10 := SMA(MAX(C - LC, 0), 10, 1) / (SMA(ABS(C - LC), 10, 1) + 0.0001) * 100;

TP := (H + L + C) / 3;
MFPOS := SUM(IF(TP > REF(TP, 1), TP * V, 0), 10);
MFNEG := SUM(IF(TP < REF(TP, 1), TP * V, 0), 10);
MFI10 := 100 - 100 / (1 + MFPOS / (MFNEG + 1));

{2. 核心數值（紅綠柱、橘快線、紫慢線、藍階梯）}
BARVAL := EMA((C - O) / (H - L + 0.01) * RV, 5) * 500 + CMF12 * 550;
FASTVAL := EMA(CLV * RV, 2) * 280 + (RSI5 - 50) * 7;
SLOWVAL := EMA(CLV * RV, 8) * 300 + (MFI10 - 50) * 5 + (RSI10 - 50) * 4;

S1 := IF(C > EMA(C, 20), 100, -100);
S2 := IF(CMF12 > 0.12, 100, IF(CMF12 < -0.12, -100, 0));
S3 := IF(EMA(C, 5) > EMA(C, 15), IF(MFI10 > 55, 100, 0), IF(MFI10 < 45, -100, 0));
STEPVAL := S1 + S2 + S3;

{3. 水平基準線（+200 / 0 / -200）}
強勢線: 200, COLORGRAY, DOTLINE;
零軸: 0, COLORGRAY;
弱勢線: -200, COLORGRAY, DOTLINE;

{4. 繪製紅綠寬柱狀圖（主多空力道）}
STICKLINE(BARVAL >= 0, 0, BARVAL, 2.5, 0), COLORRED;
STICKLINE(BARVAL < 0, 0, BARVAL, 2.5, 0), COLORGREEN;
主多空力道: BARVAL, COLORSTICK;

{5. 繪製昨日同時段對照虛線（台指日盤 5 分 K 用 60，台股個股可改 54）}
昨日對照: REF(BARVAL, 60), COLORLIGRAY, DOTLINE;

{6. 繪製紫線、深藍階梯線、橘黃快線}
中期力道: SLOWVAL, COLORMAGENTA, LINETHICK2;
多維階梯: STEPVAL, COLORBLUE, LINETHICK2;
短線動能: FASTVAL, COLORYELLOW, LINETHICK2;

{7. 共振多空文字提示}
BUYSIG := STEPVAL >= 200 AND BARVAL > 100 AND FASTVAL > SLOWVAL AND (REF(STEPVAL, 1) < 200 OR REF(BARVAL, 1) <= 100);
SELLSIG := STEPVAL <= -200 AND BARVAL < -100 AND FASTVAL < SLOWVAL AND (REF(STEPVAL, 1) > -200 OR REF(BARVAL, 1) >= -100);
DRAWTEXT(BUYSIG, 260, '多'), COLORRED;
DRAWTEXT(SELLSIG, -280, '空'), COLORGREEN;
```

### [富途] `OPC` (期貨冠軍做法)
- 檔案：`futu/OPC.txt`
```text
{期貨冠軍做法 - 富途主圖多空進出訊號 (對應 ELEADER 修改版)}

{1. 計算波段高低點與費波納契價位}
LL5:=LLV(L,5);
HH5:=HHV(H,5);
HH25:=HHV(H,25);
LL25:=LLV(L,25);

B236:=LL5+(HH25-LL5)*0.236;
B382:=LL5+(HH25-LL5)*0.382;
S236:=HH5-(HH5-LL25)*0.236;
S382:=HH5-(HH5-LL25)*0.382;

{2. 進場條件：創25根新低/高 + 突破/跌破 0.236}
B0:=LL5<REF(LLV(L,20),5) AND C>B236 AND REF(C,1)<=REF(B236,1);
S0:=HH5>REF(HHV(H,20),5) AND C<S236 AND REF(C,1)>=REF(S236,1);
BUYX:=B0 AND NOT(S0);
SELLX:=S0 AND NOT(B0);

{3. 出場條件：破前5根低/高 或 達 0.382 目標}
BE0:=C<REF(LL5,1) OR C>B382;
SE0:=C>REF(HH5,1) OR C<S382;

{4. 進出場配對（進場當根不平倉，且每次進場只標示第一次平倉，不重複洗版）}
BD:=IF(BARSLAST(BUYX)>=0,BARSLAST(BUYX),99999);
SD:=IF(BARSLAST(SELLX)>=0,BARSLAST(SELLX),99999);

BEV:=BE0 AND BD>0 AND BD<99999;
SEV:=SE0 AND SD>0 AND SD<99999;

BED:=IF(BARSLAST(BEV)>=0,BARSLAST(BEV),99999);
SED:=IF(BARSLAST(SEV)>=0,BARSLAST(SEV),99999);

BUYEXIT:=BEV AND REF(BED,1)>=BD AND BD<SD;
SELLEXIT:=SEV AND REF(SED,1)>=SD AND SD<BD;

{5. 主圖進出訊號標記（沿用您既有的配色與位置）}
DRAWTEXT(BUYX,L*0.999,'多'),COLORRED;
DRAWTEXT(SELLX,H*1.001,'空'),COLORGREEN;
DRAWTEXT(BUYEXIT,H*1.001,'平多'),COLORMAGENTA;
DRAWTEXT(SELLEXIT,L*0.999,'平空'),COLORCYAN;
```

### [富途] `OPC2` (期貨冠2)
- 檔案：`futu/OPC2.txt`
```text
{期貨冠2【純順勢版】- 富途主圖 (100% 對齊 E-LEADER 期貨冠2.XML)}

{1. 均線與 ATR 追蹤通道（對齊 E-LEADER：ATR 採 MA 平均）}
E20:=EMA(C,20);
E60:=EMA(C,60);
E100:EMA(C,100),COLORYELLOW,LINETHICK2;

TR1:=MAX(MAX(H-L,ABS(H-REF(C,1))),ABS(L-REF(C,1)));
ATR14:=MA(TR1,14);
MID:=(H+L)/2;
UP_ATR:LLV(MID+4.5*ATR14,14),COLORGRAY;
DN_ATR:HHV(MID-4.5*ATR14,14),COLORGRAY;

{2. 順勢盤判定與原始訊號}
IS_TREND:=ABS(E20-E60)>0.5*ATR14;
RAW_B:=IS_TREND AND C>REF(UP_ATR,1) AND C>E100;
RAW_S:=IS_TREND AND C<REF(DN_ATR,1) AND C<E100;
RAW_BE:=C<REF(DN_ATR,1);
RAW_SE:=C>REF(UP_ATR,1);

{3. 防重複洗版狀態控制}
BD:=IF(BARSLAST(RAW_B)>=0,BARSLAST(RAW_B),99999);
SD:=IF(BARSLAST(RAW_S)>=0,BARSLAST(RAW_S),99999);
BED:=IF(BARSLAST(RAW_BE)>=0,BARSLAST(RAW_BE),99999);
SED:=IF(BARSLAST(RAW_SE)>=0,BARSLAST(RAW_SE),99999);

T_BUY:=RAW_B AND REF(BD,1)>=MIN(REF(SD,1),REF(BED,1));
T_SELL:=RAW_S AND REF(SD,1)>=MIN(REF(BD,1),REF(SED,1));

TBEV:=RAW_BE AND BD>0 AND BD<99999;
TSEV:=RAW_SE AND SD>0 AND SD<99999;
TBED:=IF(BARSLAST(TBEV)>=0,BARSLAST(TBEV),99999);
TSED:=IF(BARSLAST(TSEV)>=0,BARSLAST(TSEV),99999);

T_BUYEXIT:=TBEV AND REF(TBED,1)>=BD AND BD<SD;
T_SELLEXIT:=TSEV AND REF(TSED,1)>=SD AND SD<BD;

{4. 主圖標記（紅多、綠空、紫平多、青平空）}
DRAWTEXT(T_BUY,L*0.9985,'順多'),COLORRED;
DRAWTEXT(T_SELL,H*1.0015,'順空'),COLORGREEN;
DRAWTEXT(T_BUYEXIT,H*1.0015,'平順多'),COLORMAGENTA;
DRAWTEXT(T_SELLEXIT,L*0.9985,'平順空'),COLORCYAN;
```

### [富途] `FASTKD` (快速KD)
- 檔案：`futu/FASTKD.txt`
```text
FASTK : (C - LLV(L, 5)) / (HHV(H, 5) - LLV(L, 5)) * 100, COLORWHITE;
FASTD : MA(FASTK, 3), COLORRED;
100, COLORGRAY;
80, COLORGRAY, DOTLINE;
20, COLORGRAY, DOTLINE;
0, COLORGRAY;
```

### [富途] `MAO` (mao多空)
- 檔案：`futu/MAO.txt`
```text
N1:=5;
N2:=20;
MAO_V:=MA(C,N1)-MA(C,N2);
BBI:=(MA(C,3)+MA(C,6)+MA(C,12)+MA(C,24))/4;
Z0:=0;
DRAWBAND(MAO_V,RGB(155,35,45),Z0,RGB(18,115,60));
ZERO:0,COLORGRAY;
MAO:MAO_V,COLORRED,LINETHICK2;
IF(MAO_V<0,MAO_V,DRAWNULL),COLORGREEN,LINETHICK2;
M3BS:MA(C,3)-BBI,COLORYELLOW,LINETHICK3;
```

### [富途] `DMII OSC` (DMII改)
- 檔案：`futu/DMII_OSC.txt`
```text
N:=11;
MM:=11;
TH:=22;

TR1:=EMA(MAX(MAX(H-L,ABS(H-REF(C,1))),ABS(L-REF(C,1))),N);
HD:=H-REF(H,1);
LD:=REF(L,1)-L;
DMP:=EMA(IF(HD>0 AND HD>LD,HD,0),N);
DMM:=EMA(IF(LD>0 AND LD>HD,LD,0),N);
PDI:=DMP*100/TR1;
MDI:=DMM*100/TR1;
ADX:=EMA(ABS(MDI-PDI)/(MDI+PDI)*100,MM);
ADXR:=EMA(ADX,MM);

DIFF:PDI-MDI,NODRAW;
ADX值:ADX,NODRAW;
ADXR值:ADXR,NODRAW;
零軸:0,COLORGRAY;

STICKLINE(DIFF>=0 AND ADX>=TH,0,DIFF,2,0),COLORRED;
STICKLINE(DIFF<0 AND ADX>=TH,0,DIFF,2,0),COLORGREEN;
STICKLINE(ADX<TH,0,DIFF,2,0),COLORGRAY;
```

### [富途] `DMI` (趨向指標)
- 檔案：`futu/DMI.txt`
```text
TR1 := SUM(MAX(MAX(HIGH-LOW,ABS(HIGH-REF(CLOSE,1))),ABS(LOW-REF(CLOSE,1))),N);
HD := HIGH-REF(HIGH,1);
LD := REF(LOW,1)-LOW;
DMP:= SUM(IF(HD>0 AND HD>LD,HD,0),N);
DMM:= SUM(IF(LD>0 AND LD>HD,LD,0),N);
PDI: DMP*100/TR1,COLORFF7F27;
MDI: DMM*100/TR1,COLORFFAEC9;
ADX: MA(ABS(MDI-PDI)/(MDI+PDI)*100,M),COLORFFC90E;
ADXR:(ADX+REF(ADX,M))/2,COLOR0CAEE6;
```

### [富途] `DMIIOSC` (DMII)
- 檔案：`futu/DMIIOSC.txt`
```text
N:=11;
MM:=11;
TH:=22;

TR1:=EMA(MAX(MAX(H-L,ABS(H-REF(C,1))),ABS(L-REF(C,1))),N);
HD:=H-REF(H,1);
LD:=REF(L,1)-L;
DMP:=EMA(IF(HD>0 AND HD>LD,HD,0),N);
DMM:=EMA(IF(LD>0 AND LD>HD,LD,0),N);
PDI:=DMP*100/TR1;
MDI:=DMM*100/TR1;
ADX:=EMA(ABS(MDI-PDI)/(MDI+PDI)*100,MM);
ADXR:=EMA(ADX,MM);

OSC_V:=EMA(PDI-MDI,3);
SIG_V:=EMA(OSC_V,9);

零軸:0,COLORGRAY;
STICKLINE(OSC_V>=0 AND ADX>=TH AND ADX>=ADXR,0,OSC_V,1,0),COLORRED;
STICKLINE(OSC_V<0 AND ADX>=TH AND ADX>=ADXR,0,OSC_V,1,0),COLORGREEN;
STICKLINE(OSC_V>=0 AND ADX>=TH AND ADX<ADXR,0,OSC_V,1,1),COLORRED;
STICKLINE(OSC_V<0 AND ADX>=TH AND ADX<ADXR,0,OSC_V,1,1),COLORGREEN;
STICKLINE(ADX<TH,0,OSC_V,1,0),COLORGRAY;

OSC:OSC_V,COLORGREEN,LINETHICK4;
IF(OSC_V>=REF(OSC_V,1),OSC_V,DRAWNULL),COLORRED,LINETHICK4;
SIG:SIG_V,COLORBLUE,LINETHICK3;
ADX值:ADX,NODRAW;
```
