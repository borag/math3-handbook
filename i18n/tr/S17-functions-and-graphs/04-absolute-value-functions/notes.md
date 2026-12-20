---
title: Notlar
source: content/S17-functions-and-graphs/04-absolute-value-functions/notes.md
source_hash: "3724324a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$|x|$ işaretinin düşey çizgileri, okul cebirindeki işaretlerin çoğundan daha gençtir. Karl Weierstrass bunları 1841 tarihli, kuvvet serileri üzerine bir denemesinde kullandı. 1876'da, karmaşık bir $x$ büyüklüğünün mutlak değerini $|x|$ ile gösterdiğini yazdı [@miller2026fn].

Tam değer fonksiyonu, işaretinden daha eskidir. Gauss 1808'de, sayılar teorisi üzerine bir makalede onun için $[x]$ köşeli parantezini kullandı. Legendre ise $E(x)$ yazdı [@miller2026fn]. Kenneth E. Iverson $\lfloor x \rfloor$ işaretini 1962'de getirdi ve İngilizcedeki “floor function” (taban fonksiyonu) adını da o koydu [@miller2026fn]. Pek çok kitap hâlâ $[x]$ yazar ve ona tam kısım der. Bu kitap $\lfloor x \rfloor$ yazar, çünkü $[\,]$ köşeli parantezlerinin başka kullanımları vardır.

## Buradan nereye

Üçgen eşitsizliği S23'te vektörlerin uzunlukları ve karmaşık sayıların modülleri için yeniden karşımıza çıkar. Orada düzlemdeki gerçek üçgenlerle ilgili bir önermedir. N1'de ise tahminlerin başlıca aracıdır: limitlerle ilgili hemen hemen her ispat onu kullanır. $|x - a| < \delta$ gibi eşitsizlikler, $a$ yakınındaki sayıları anlatır.

$|x|$ fonksiyonunun köşesi N1'de önem taşır: grafiğin orijinde teğet doğrusu yoktur. Parçalı fonksiyonlar ve basamak fonksiyonları da N1'de, sıçramalı fonksiyonların ilk örneklerinde yer alır. Tam değer fonksiyonu sayılar teorisinde, @exr:abs-gauss içindeki gibi kafes noktalarını ve katları sayar. Bu kitabın Bölüm 12'si, eşitsizlikleri işaret tablolarıyla çözmek için bu bölümün kırılma noktalarını kullanır.

## Başka kitaplar

Gelfand, Glagoleva ve Shnol [@gelfand1990b], mutlak değerlerin toplamlarının grafiklerini Kısım 4'teki gibi parça parça çizer. Rusczyk ve Crawford [@rusczyk2008], parçalı fonksiyonlara yarışma tarzı problemlerle ayrı bir yer verir. 10. sınıf için yazılmış Japon kitabı [@kodaira1996], grafik çizmek için tepe noktasını ve simetri eksenini kullanır. Bunlar, bir V'nin köşesini yerleştiren hareketlerin aynısıdır. Graham, Knuth ve Patashnik [@graham1994], Bölüm 3'ü tam değer ve tavan fonksiyonlarına ayırır ve @exr:abs-hermite türünden pek çok özdeşlik verir.
