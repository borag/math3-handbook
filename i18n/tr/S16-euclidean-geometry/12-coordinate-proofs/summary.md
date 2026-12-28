---
title: Özet
source: content/S16-euclidean-geometry/12-coordinate-proofs/summary.md
source_hash: "71ffa97a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Eksen olarak birbirine dik iki doğru seçin ve her birine bir cetvel yerleştirin. Bir $P$ noktasından eksenlere indirilen dikmelerin ayakları, noktanın $(x, y)$ koordinatlarını verir. Her noktanın tek bir sıralı ikilisi vardır ve her sıralı ikili tek bir noktaya aittir.
2. $(x_1, y_1)$ ve $(x_2, y_2)$ noktalarının arasındaki uzaklık $\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$ ifadesidir. Bir doğru parçasını $m : n$ oranında bölen nokta bölen nokta formülüyle verilir. Orta nokta, iki uç noktanın ortalamasıdır.
3. Bir doğru ya $x = a$ biçiminde düşeydir ya da denklemi $y = mx + k$ biçimindedir ve eğimi $m$'dir. Düşey olmayan iki doğru ancak ve ancak eğimleri eşitse paraleldir, ancak ve ancak eğimlerinin çarpımı $-1$ ise birbirine diktir. İkinci koşulun ispatı Pisagor bağıntısını ve onun karşıtını kullanır.
4. Bir analitik ispatta eksenleri biz seçebiliriz. Orijini birçok doğrunun kesiştiği yere koyun, bir ekseni şeklin bir doğrusu boyunca alın, harf kullanın ve orta noktalar gereken yerde $2a$ yazın. Serbest $n$ noktalı genel bir şekil için $2n - 3$ harf gerekir. Daha az harf yalnızca özel bir durumu ispatlar.
5. Koordinatlar şunları yeniden ispatlar: paralelkenarın köşegenlerinin birbirini ortaladığını, orta taban teoremini, her dörtgen için Varignon teoremini ve kenarortay üzerine Apollonius teoremini, yani $AB^2 + AC^2 = 2\,AD^2 + 2\,BD^2$ eşitliğini. Bölüm 10'daki alan kavramıyla bir üçgenin alanı $\frac12 |pv - qu|$ olur. Burada $(p, q)$ ve $(u, v)$, bir köşeden öbür iki köşeye giden adımlardır.
6. Ağırlık merkezi, üç köşenin ortalamasıdır. $A = (0, a)$, $B = (b, 0)$, $C = (c, 0)$ için diklik merkezi $\left( 0, -\frac{bc}{a} \right)$, çevrel çemberin merkezi $\left( \frac{b + c}{2}, \frac{a^2 + bc}{2a} \right)$ olur. Ağırlık merkezi $HO$ doğru parçasını $2 : 1$ oranında bölen noktadır: bu, Euler doğrusudur.
7. Merkezi $(a, b)$ ve yarıçapı $r$ olan çemberin denklemi $(x - a)^2 + (y - b)^2 = r^2$ biçimindedir. Merkez ve yarıçap tam kareye tamamlanarak bulunur. Bir doğru bir çemberi, diskriminant pozitif, sıfır ya da negatif olduğunda sırasıyla 2, 1 ya da 0 noktada keser. $x^2 + y^2 = r^2$ çemberinin $(p, q)$ noktasındaki teğeti $px + qy = r^2$ doğrusudur.
8. Orta noktalar, oranlar, paralel ve dik doğrular ve uzunluklar için koordinatlar daha iyi bir araçtır ve durum ayrımlarını ortadan kaldırır. Sentetik ispatlar açılar için daha iyidir ve çoğu zaman bir teoremin neden doğru olduğunu gösterir. Koordinat düzlemi, bu kitabın aksiyomlarının bir modelidir.

## Bölümün sonuçları

| Sonuç | Etiket | Kısım |
| --- | --- | --- |
| her sayı ikilisi bir noktaya aittir | @thm:cop-coordinates | @sec:cop-axes |
| bölen nokta formülü | @prop:cop-section | @sec:cop-axes |
| bir doğrunun denklemi | @prop:cop-line | @sec:cop-lines |
| paralel doğruların eğimleri eşittir | @thm:cop-parallel | @sec:cop-lines |
| dik doğruların eğimlerinin çarpımı $-1$'dir | @thm:cop-perpendicular | @sec:cop-lines |
| koordinatlarla büyütme | @prop:cop-enlargement | @sec:cop-lines |
| eşit adımlar bir paralelkenar verir | @lem:cop-same-steps | @sec:cop-choosing |
| her dörtgen için Varignon teoremi | @thm:cop-varignon | @sec:cop-choosing |
| kenarortay üzerine Apollonius teoremi | @thm:cop-apollonius | @sec:cop-choosing |
| köşelerinden bir üçgenin alanı | @prop:cop-triangle-area | @sec:cop-choosing |
| ağırlık merkezi köşelerin ortalamasıdır | @thm:cop-centroid | @sec:cop-centres |
| koordinatlarla diklik merkezi | @thm:cop-orthocentre | @sec:cop-centres |
| koordinatlarla çevrel çemberin merkezi | @thm:cop-circumcentre | @sec:cop-centres |
| koordinatlarla Euler doğrusu | @thm:cop-euler-line | @sec:cop-centres |
| bir çemberin bir noktasındaki teğet | @prop:cop-tangent | @sec:cop-circles |
