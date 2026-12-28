---
title: Notlar
source: content/S18-exponentials-and-logarithms/10-half-lives/notes.md
source_hash: "d2175005"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tüccarlar, logaritmalardan çok önce ikiye katlanma sürelerini biliyordu. Luca Pacioli'nin 1494'te Venedik'te basılan Summa de arithmetica adlı kitabı, bir paranın kaç yılda ikiye katlandığını bulmak için 72'yi faiz oranına bölmeyi öğütler [@vacca1915]. Pacioli bunun için bir gerekçe vermez. Gerekçe, bir yüzyıldan uzun bir süre sonra bulunan $100 \ln 2 \approx 69.3$ sayısıdır. 1798'de Thomas Malthus, serbestçe büyüyebilen bir nüfusun yaklaşık 25 yılda ikiye katlandığını, besinin ise yalnızca eşit adımlarla arttığını yazdı [@malthus1798].

Yarı ömürler radyoaktiflikle birlikte geldi. 1900'de Ernest Rutherford, toryumdan çıkan radyoaktif bir gazın etkinliğinin yaklaşık bir dakikada yarıya indiğini buldu [@rutherford1900]. Etkinliği üstel bir yasaya göre azalır, bu yüzden sonraki her dakika kalanı yarıya indirir [@rutherford1905]. 1902'de Rutherford ile Frederick Soddy, radyoaktiflikte atomların başka elementlerin atomlarına dönüştüğünü açıkladı; buna “kimyasal değişim” dediler, bugün ise çekirdek değişimi diyoruz [@rutherford1902].

Willard Libby ve ekibi 1949'da, yaşı zaten bilinen ahşapların, örneğin Mısır krallarının mezarlarından çıkan ahşapların yaşının karbon-14 ile doğru bulunabildiğini gösterdi [@arnold1949]. Libby, 1960'ta Nobel Kimya Ödülü'nü aldı. Onun bulduğu yarı ömür değeri 5568 yıldı. 1962'de Cambridge'de yapılan bir konferans daha iyi bir değer olan 5730 yılı verdi [@godwin1962]. @fig:hlf-timeline ana tarihleri gösteriyor.

::: figure fig:hlf-timeline {fig=s18-hlf-timeline width=0.95}
72 kuralından karbon-14 ile yaş tayinine: Pacioli'nin Summa'sı (1494), Malthus'un nüfus üzerine yazısı (1798), Rutherford'un toryum gazının yarı ömrü (1900), karbon-14 ile ilk yaş tayinleri (1949) ve karbon-14'ün 5730 yıllık yarı ömrü (1962).
:::

## Buradan nereye

Bölüm 11, iki ekseni de logaritmik ölçeğe koyar ve sesi, asitliği ve depremleri ölçer. N1 Analiz cildinde üstel model $Q' = kQ$ denkleminden gelir: değişim hızı miktarla orantılıdır. Çözümleri $Q(t) = Q(0)\,e^{kt}$ olur ve ikiye katlanma süresi ile yarı ömür $\frac{\ln 2}{|k|}$ değerindedir. Analiz ayrıca, @rem:hlf-tangent açıklamasında ispatsız kabul ettiğimiz $e^x \ge 1 + x$ eşitsizliğini de ispatlar. S20 Diziler ve Seriler cildinde @prop:hlf-doses önermesindeki ve @exr:hlf-any-interval alıştırmasındaki dozlar geometrik seriye dönüşür ve bunların limiti $\frac{D}{1 - q}$, bir sonsuz serinin toplamıdır. Simmons [@simmons1981] ile Axler [@axler2012] daha fazla problem verir, Maor [@maor1994] ise $e$ sayısının hikâyesini anlatır.
