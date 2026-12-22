---
title: "Ampul değiştirme"
source: content/P4-stochastic-processes/07-renewal-theory/01-renw-opening.md
source_hash: "c6e81f8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir lamba gece gündüz yanar. Ampulü bozulduğunda hemen yenisi takılır. Ampullerin ömürleri bağımsızdır ve hepsinin dağılımı aynıdır; ortalamaları 2 bin saattir. Lamba on yılda, yani $87.6$ bin saatte kaç ampule ihtiyaç duyar? Ve bir gün lambaya bakarsanız, orada yanan ampul kaç yaşındadır ve daha ne kadar yanacaktır?

Zamanı bin saat olarak ölçeriz ve ömürlere, şekli $2$ ve hızı $1$ olan [[gamma-distribution|gama dağılımını]] veririz (@def:gamma-law). Yoğunluğu $x e^{-x}$, ortalaması $2$'dir. @fig:renw-opening simüle edilmiş bir lambayı gösterir. Bir program böyle 200000 lambayı, 1 tohumuyla, on yıl boyunca çalıştırdı ve ortalamaları aldı:

| $87.6$ anında | lambalar üzerinden ortalama |
| --- | --- |
| bozulmaların sayısı | $43.56$ |
| yanan ampulün yaşı | $1.494$ |
| bozulmasına kadar geçen süre | $1.501$ |

Birinci sayı $87.6 / 2 = 43.8$'e yakındır, ama ona eşit değildir. Öteki ikisi yanlış görünür. Bulduğumuz ampulün bütün ömrünün ortalaması yaklaşık $3$'tür, oysa ampullerin ortalama ömrü $2$'dir.

Uzun bir ömür, zaman ekseninin kısa bir ömürden daha çoğunu kaplar, dolayısıyla sabit tutulan bir anda bakmak daha sık uzun bir ömür bulur. P3 bu denetim paradoksuyla, ömürlerin üstel olduğu Poisson süreci için karşılaştı (@prop:mkv-inspection). Bu bölüm, ömürlerin her dağılımı için sayıları bulur.

## Yenilemeler olarak depremler

Bağımsız ve aynı dağılımlı boşluklarla geri gelen her olay aynı matematiği verir. Bir Markov zincirinin bir duruma dönüşleri böyle olaylardır (@prop:cmc-excursions-iid).

USGS kataloğunda, 1990'dan 2019'a kadar dünyada büyüklüğü 7 ya da daha fazla olan 457 deprem vardır [@usgs2026]. 456 boşluğun ortalaması $23.79$ gündür. Boşluklar üstel olsaydı standart sapmaları ortalamaya eşit olurdu, ama standart sapma $25.73$ gündür. Ayrıca $36$ boşluk bir günden kısadır; bu ortalamalı üstel dağılım ise $18.8$ boşluk bekler. Demek ki bir Poisson süreci bu zamanların kesin bir modeli değildir: bazı güçlü depremler birbirine yakın çiftler hâlinde gelir.

Genel bir dağılımdan gelen, bağımsız ve aynı dağılımlı boşlukları olan bir süreç daha geniş bir modeldir. Boşluklar üstel değilse, son olaydan beri geçen süre gelecek için önemlidir.

P3, ortalaması $\mu$ olan boşluklar için, $t$'ye kadarki olay sayısının $t$'ye oranının $1/\mu$'ye yakınsadığını ispatladı (@prop:slaw-renewal). Şimdi bu sayının ortalamasını, yaşı ve bir sonraki olaya kadar geçen süreyi ve her boşluğun bir maliyeti varsa birim zaman başına maliyeti soruyoruz.

::: check chk:renw-opening
1. Bir otobüs tam 10 dakikada bir gelir. Düzgün dağılımlı bir anda gelirsiniz. Denk geldiğiniz boşluğun ortalaması nedir ve ortalama bekleme süreniz nedir?
2. İkinci bir hattın boşlukları sırayla 5 ve 15 dakikadır. 20 dakikalık bir periyotta düzgün dağılımlı bir anda gelirsiniz. Denk geldiğiniz ortalama boşluğu ve ortalama bekleme sürenizi bulun.
3. Tablo ortalama $43.56$ bozulma verir. Bu sayıyı ortalama ömürle çarpın. Sonuç neden $87.6$'dan küçüktür?
:::
