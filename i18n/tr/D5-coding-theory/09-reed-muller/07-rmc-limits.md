---
title: "Reed-Muller kodları neler yapabilir"
source: content/D5-coding-theory/09-reed-muller/07-rmc-limits.md
source_hash: "0623b481"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzaklık küçüktür

$\operatorname{RM}(r, m)$'nin göreli uzaklığı $2^{-r}$'dir. Bu, pozitif bir sayının üstünde kalırsa $r$ sınırlıdır. O zaman boyut $m$'nin bir polinomudur ve oran 0'a yakınsar. Demek ki $m \to \infty$ olan hiçbir Reed-Muller kodları dizisi asimptotik olarak iyi değildir (@def:cbd-asymptotically-good). Oranı $1/2$ olan kodlar $\operatorname{RM}(r, 2r + 1)$'dir. Uzunlukları $n = 2^{2r+1}$, uzaklıkları $2^{r+1} = \sqrt{2n}$'dir.

En küçük uzaklık en kötü örüntü hakkındadır. Rastgele hataları olan bir kanalda, uzaklığı küçük bir kod yine de iyi olabilir.

## Rastgele silintiler

@def:chan-bsc içindeki ikili silinti kanalını alın; bu kanal her harfi $p$ olasılıkla siler. Kod doğrusaldır, dolayısıyla alıcı, silinen harfler için doğrusal denklemler çözer (@exr:chan-bec-linear). Çözme yalnızca denklemlerin birden çok çözümü varsa başarısız olur. @exr:chan-shannon-bec gereğince $1 - p$'nin altındaki her oran için, başarısızlık olasılığı 0'a yakınsayan kodlar vardır. Reed-Muller kodları da bunu yapar.

::: proposition prop:rmc-capacity (Silinti kanalında Reed-Muller kodları) {lean="none: the theorem of Kudekar and others uses sharp thresholds of monotone sets, which Mathlib does not have"}
$0 \le p < 1$ olsun. Her $m \ge 1$ için, $\operatorname{RM}(r_m, m)$ kodlarının oranları bir $R < 1 - p$ sayısına yakınsayacak biçimde, $0 \le r_m \le m$ olan bir $r_m$ mertebesi seçin. $\operatorname{RM}(r_m, m)$'nin bir kelimesini, silinti olasılığı $p$ olan ikili silinti kanalından gönderin. O zaman, ulaşan harflerin kelimeyi belirlememesi olasılığı $m \to \infty$ için 0'a yakınsar.
:::

Bunu S. Kudekar ve başka beş yazar ispatladı [@kudekar2017, Teorem 27]. Demek ki kodlar kanalın kapasitesine ulaşır. Bunu ispatlamıyoruz. İspat, noktaların her tersinir $x \mapsto Mx + b$ afin dönüşümünün kodu koruduğunu, dolayısıyla herhangi iki konumun başka herhangi iki konum gibi göründüğünü kullanır (@exr:rmc-cyclic). Bu kadar çok simetriyle, verilen bir harfin kaybolması olasılığı, $p$'nin kısa bir aralığında 0'a yakın bir değerden 1'e yakın bir değere sıçrar ve bu aralık $1 - R$'dedir.

$2^m$ tek terimlinin hepsinin kelimeleri bir kare matrisin satırlarıdır ve $\operatorname{RM}(r, m)$ derecesi en çok $r$ olan satırları kullanır. E. Arıkan'ın kutupsal kodları, aynı matrisin kanala göre seçilmiş başka satırlarını kullanır. Her ikili simetrik kanalın kapasitesine ulaşırlar ve kodlama ve çözme, $n$ uzunluğu için $O(n \log n)$ adım sürer [@arikan2009]. Bu ciltte yer almazlar.

## Uzaklığın yarısının ötesinde

Hadamard kodunda uzaklığın yarısı, uzunluğun dörtte biridir. Harflerin daha büyük bir kesri yanlışsa birden çok yakın kelime olabilir, ama bunların sayısı çok olamaz: @eq:rmc-parseval gereğince $\widehat{F}(a)$ sayılarının en çok $1/\varepsilon^2$ tanesinin büyüklüğü $\varepsilon 2^m$ ya da daha çoktur. Goldreich ve Levin'in bir algoritması bu $a$'ların hepsini bulur ve $y$'nin yalnızca küçük bir parçasını okur. D16 (Sözderastgelelik) böyle listeleri kullanır. Bölüm 13, Reed-Solomon kodları için listeyle çözmeyi inceler.

D25 (Olasılıksal Olarak Denetlenebilir İspatlar) bir ispatı bir kodun bir kelimesi olarak yazar; böylece birkaç sembol okuyan bir doğrulayıcı bir hatayı iyi bir olasılıkla yakalar. Bunun için Hadamard ve Reed-Muller kodlarını kullanır. Nedeni, @prop:rmc-local önermesindeki gibi yerel okumadır.

## Ele almadıklarımız

Ağırlıkları yalnızca 1 mertebesi için saydık. $(u, u + v)$ özyinelemesini kullanan çözücüler eksiktir, ikili simetrik kanalda uzaklığın yarısının ötesindeki hatalar da eksiktir.

## Mantığın fonksiyonları {#sec:rmc-link-f2 link=F2}

F2 [[boolean-function|Boole fonksiyonlarını]] mantığın bağlaçlarıyla yazar. @prop:rmc-polynomials, 1 sabitinin, 2 modülünde toplamın ve tümel evetlemenin bunların hepsini yazmaya yettiğini söyler. $a_S$ katsayıları bir normal biçim verir ve @alg:rmc-encode onu bir doğruluk tablosundan bulur.

::: check chk:rmc-limits
1. $\operatorname{RM}(4, 9)$'un oranını ve göreli uzaklığını bulun.
2. Silinti olasılığı $p = 0.4$'tür. @prop:rmc-capacity, oranların hangi $R$ limitleri için başarısızlık olasılığının 0'a yakınsadığını söyler?
3. $F$'nin yalnızca 1 ve $-1$ değerleri varsa, en çok kaç $a$ için $|\widehat{F}(a)| \ge 2^m/4$ olur?
:::
