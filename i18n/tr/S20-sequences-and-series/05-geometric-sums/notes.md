---
title: Notlar
source: content/S20-sequences-and-series/05-geometric-sums/notes.md
source_hash: "a285bdf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Rhind Matematik Papirüsü'nün 79 numaralı problemi, yani @sec:gsm-formula kısmındaki toplam, yazman Ahmose tarafından yaklaşık MÖ 1650 yılında kopyalandı [@chace1927, s. 1 ve 112]. Chace bu problemi şöyle okur: 7 ev var, her evde 7 kedi var, her kedi 7 fare yiyor ve böyle sürüyor. Problemi “As I was going to St Ives” tekerlemesiyle karşılaştırır. Ayrıca Rodet'nin, Pisalı Leonardo'nun Liber Abaci kitabında oranı 7 olan, aynı türden bir problem bulduğunu bildirir [@chace1927, s. 112].

Öklid, *Elemanlar*'ın IX. kitabının 35. önermesinde bir geometrik seriyi toplamak için genel bir yöntem verir. Sözle ifade edilirse, bu önerme iki oranı karşılaştırır. Son terim ile ilk terimin farkının sondan önceki bütün terimlerin toplamına oranı, ikinci terim ile ilk terimin farkının ilk terime oranına eşittir. $a_1 = a$ ve oran $r$ olduğunda bu, @thm:gsm-sum teoremidir. Heath bu önermeyi *Elemanlar*'daki sayılarla ilgili önermelerin “belki de en ilginç” olanı diye niteler, “çünkü geometrik dizi oluşturan herhangi bir terimler serisini toplamak için bir yöntem verir” [@heath1908, Cilt 2, s. 420 ve 421]. Sonraki önerme olan IX.36, @exr:gsm-perfect alıştırmasındaki gibi mükemmel sayılar elde etmek için $1 + 2 + 4 + \dots + 2^{n-1}$ toplamını kullanır [@heath1908, Cilt 2, s. 421].

Bir anüite, bir kişi yaşadığı sürece de ödenebilir. 1693'te Edmond Halley, Breslau kentindeki doğum ve cenaze tablolarını kullanarak her yaştaki ölüm oranını tahmin etti. Bundan yola çıkarak bu tür anüitelerin fiyatını bulmaya çalıştı [@halley1693]. Bu türden bir fiyat, @def:gsm-present-value tanımındaki gibi gelecekteki ödemelerin bugünkü değerlerini toplar ve her ödeme yalnızca kişi hâlâ hayattaysa hesaba katılır.

Daha fazla problem için ücretsiz OpenStax kitabında [@abramson2021, Kısım 11.4] pek çok çözümlü örnekle geometrik seriler ve anüiteler yer alır. Rusczyk ve Crawford [@rusczyk2008] ise yarışmalardan problemler sunar.

## Buradan nereye

Bölüm 6, bu bölümdeki toplamları $\sum_{k=0}^{n-1} ar^k$ kısa biçiminde yazar ve Bölüm 8, @thm:gsm-sum teoremini tümevarımla yeniden ispatlar. Bölüm 11'de terim sayısı sınırsız büyür: $-1 < r < 1$ olduğunda $a + ar + ar^2 + \dots$ toplamı $\frac{a}{1 - r}$ değerine istediğimiz kadar yaklaşır. Bununla, her dönem sonsuza kadar ödenen bir $P$ ödemesinin bugünkü değeri $\frac{P}{i}$ olur. S21 Sayma ve Olasılık, bir oyunun belirli bir turda bitme olasılığını bulmak için geometrik serileri kullanır. T1 Sözlerle Sayılar Kuramı, $2^n - 1$ sayılarına ve mükemmel sayılara geri döner.
