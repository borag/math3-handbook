---
title: Çemberin uzunluğu kuralı
source: content/S7-shapes-area-and-volume/08-around-a-circle/04-circum-formula.md
source_hash: "2482371d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her çember için $C \div d = \pi$ olduğunu biliyorsunuz. Bu kısımda bu eşitliği çevirip, ip ve yuvarlama olmadan çemberin uzunluğunu veren bir kurala dönüştüreceksiniz.

## Çaptan ya da yarıçaptan

$C \div d = \pi$ ise $C$, $\pi$ tane çap kadardır. Çap iki yarıçaptır, bu yüzden $C$ aynı zamanda $2 \times \pi$ tane yarıçap kadardır.

::: proposition prop:circum-formula (Çemberin uzunluğu)
Çapı $d$, yarıçapı $r$ olan bir çemberin uzunluğu şudur:
$$C = \pi \times d = 2 \times \pi \times r.$$
:::

::: proof (Neden işe yarar)
$\pi$ sayısı, çemberin uzunluğunun çapa bölümüdür. Bölme çarpmanın tersidir, bu yüzden çemberin uzunluğu, çapın $\pi$ katıdır: $C = \pi \times d$. @prop:circum-diameter gereği $d = 2 \times r$ olduğundan $C = \pi \times 2 \times r = 2 \times \pi \times r$ olur.
:::

Kuralı kullanmak için $\pi$ yerine 3.14 koyun ve S6'da yaptığınız gibi çarpın.

::: example ex:circum-r10 (Yarıçapı 10 cm olan bir çember)
Yarıçap 10 cm olduğundan çap 20 cm'dir. Çemberin uzunluğu yaklaşık $3.14 \times 20 = 62.8$ cm'dir. Kuralın öbür biçimiyle: $2 \times 3.14 \times 10 = 62.8$ cm. İki yol da aynı cevabı verir.
:::

::: example ex:circum-plate (Bir tabak)
Bir tabağın çapı 24 cm'dir. Çemberinin uzunluğu yaklaşık $3.14 \times 24 = 75.36$ cm'dir. Lan bir iple 75.5 cm ölçtü. Bu iki sonuç birbirine yakındır.
:::

::: example ex:circum-22-7 (22/7 ile)
Yuvarlak bir masanın çapı 140 cm'dir. $\pi \approx \frac{22}{7}$ alınırsa çemberin uzunluğu yaklaşık $\frac{22}{7} \times 140 = 22 \times 20 = 440$ cm, yani 4.4 m'dir. 3.14 ile $3.14 \times 140 = 439.6$ cm bulursunuz. İki cevap birbirine yakındır.
:::

::: pitfall pit:circum-radius-for-d (Çap yerine yarıçap)
Bir çemberin yarıçapı 5 cm'dir. Ben $C = 3.14 \times 5 = 15.7$ cm yazıyor. Bu yanlıştır: 3.14 çarpı yarıçap, çemberin uzunluğunun yalnızca yarısıdır. $C = \pi \times d$ kuralı çapı, yani 10 cm'yi ister ve cevap 31.4 cm olur. Yarıçaptan başlıyorsanız $2 \times \pi \times r$ kuralını kullanın.
:::

## Çemberin uzunluğundan çapa dönüş

Bir ağaç gövdesinin çevresine şerit metre dolayabilirsiniz ama içinden cetvel geçiremezsiniz. Çemberin uzunluğundan çapı bulmak için bölün. $C = \pi \times d$ ise $d = C \div \pi$ olur.

::: example ex:circum-tree (Ağaç ne kadar kalın?)
Bir ağaç gövdesinin çevresine dolanan şerit 157 cm ölçüyor. Gövdenin çapı yaklaşık $157 \div 3.14 = 50$ cm'dir. Yarıçapı yaklaşık 25 cm'dir.
:::

## Tekerlekler ve dönüşler

Bir tekerlek kaymadan bir kez döndüğünde lastiğinin her noktası yere bir kez değer. Bu yüzden tekerlek bir çemberin uzunluğu kadar ilerler. İki dönüşte iki çember uzunluğu kadar ilerler ve bu böyle sürer. @fig:circum-wheel-turns içindeki resme bakın.

::: figure fig:circum-wheel-turns {fig=s7-circum-wheel-turns width=0.85}
Çapı 50 cm olan bir tekerlek her dönüşte 157 cm gider: 1, 2 ve 3 dönüşten sonra 157 cm, 314 cm ve 471 cm.
:::

::: proposition prop:circum-turns (Yol ve dönüşler)
Kaymadan yuvarlanan bir tekerlek her dönüşte bir çember uzunluğu kadar ilerler:
$$\text{yol} = \text{dönüş sayısı} \times C.$$
:::

::: example ex:circum-bike-100 (Ben'in tekerleğinin 100 dönüşü)
Ben'in tekerleğinin çapı 50 cm'dir, bu yüzden çemberinin uzunluğu yaklaşık $3.14 \times 50 = 157$ cm'dir. 100 dönüşte $100 \times 157 = 15\,700$ cm, yani 157 m gider. Tekerlek 1 km'de kaç kez döner? Bir kilometre 100 000 cm'dir ve $100\,000 \div 157$ yaklaşık 636.9'dur. Demek ki tekerlek yaklaşık 637 kez döner.
:::

Ölçüm tekerleği, uzun uzaklıkları ölçmek için bu fikri kullanır. @fig:circum-trundle içindeki resme bakın. Tekerleğin çapı 31.8 cm olduğundan çemberinin uzunluğu yaklaşık $3.14 \times 31.8 = 99.852$ cm'dir. Bu, 1 m'den 2 mm'den daha az kısadır. Tekerlek her dönüşte bir kez tık sesi çıkarır, bu yüzden her tık 1 m eder. Bir oyun alanının uzunluğunu ölçmek için tekerleği boyunca itin ve tıkları sayın.

::: figure fig:circum-trundle {fig=s7-circum-trundle width=0.8}
Çapı 31.8 cm olan bir ölçüm tekerleği. 1 m sonra ve 2 m sonra tık sesi çıkarır. Burada iki buçuk tur atmıştır ve işareti en üsttedir.
:::

::: check chk:circum-formula
1. Çapı 6 cm olan bir çemberin ve yarıçapı 6 cm olan bir çemberin uzunluğunu bulun. 3.14 kullanın.
2. Çapı 21 cm olan bir çemberin uzunluğunu bulmak için $\frac{22}{7}$ kullanın.
3. Yuvarlak bir havuzun çemberinin uzunluğu 31.4 m'dir. Havuzun genişliği kaç metredir?
4. Bir tekerleğin çemberinin uzunluğu 2 m'dir. 1 km'de kaç kez döner?
:::
