---
title: Sonlu basit grupların sınıflandırılması
source: content/A15-finite-group-theory/11-cfsg-classification/index.md
source_hash: "217f69a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 1 000 000'dan küçük olan, değişmeli olmayan 56 basit grup vardır. @fig:cfsg-opening bunların mertebelerini bir doğru üzerinde gösterir. Elli biri alterne gruplar ya da Bölüm 8 ve 9'dakiler gibi matris gruplarıdır. Öbür beşinin mertebeleri 7920, 95 040, 175 560, 443 520 ve 604 800'dür ve bunlar hiçbir aileye ait değildir. Bunlardan biriyle daha önce karşılaştık. 95 040 permütasyondan oluşan grup, Kısım 1.1'deki iki karıştırmanın grubudur.

::: figure fig:cfsg-opening {fig=a15-cfsg-opening width=0.95}
Mertebesi 1 000 000'dan küçük olan, değişmeli olmayan 56 basit grup, logaritmik bir ölçekte. Üst sıra: beş alterne grup, $A_5, \dots, A_9$. Orta sıra: 46 matris grubu. Alt sıra: öbür beş grup, mertebeleriyle. $A_8$ ve $\mathrm{PSL}_3(4)$ gruplarının mertebesi aynıdır, 20 160'tır, ve ikisi aynı düşey doğru üzerinde durur.
:::

Sınıflandırma, bu resmin hiçbir zaman çok daha karmaşık hâle gelmediğini söyler. Her sonlu basit grup ya asal mertebeli devirli bir gruptur ya alterne bir gruptur ya Lie tipi bir gruptur ya da bunların dışında kalan yalnızca 26 gruptan biridir. İspat binlerce dergi sayfasını doldurur ve bu kitap onu içermez. Bu yüzden bu bölümde iki tür sonuç vardır. Bazılarının burada tam bir ispatı vardır. Öbürleri yalnızca bir kaynakla birlikte ifade edilir ve bunların her birini işaretleriz. Okurun yardım almadan neyi kontrol edebileceğini ve neye inanmak zorunda olduğunu da söyleriz.

Kısım 11.1 küçük mertebeli basit grupları arar. Kısım 11.2 sınıflandırmayı ifade eder ve sözcüklerini açıklar. Kısım 11.3 Mathieu'nün beş grubunu nokta nokta kurar ve basit olduklarını ispatlar. Kısım 11.4'te Brauer ve Fowler'ın, mertebesi 2 olan elemanlar üzerine bir teoremi vardır; ispatın planı bu teoremden çıkmıştır. Kısım 11.5 ispatın hikâyesini, yazıldığı gündeki durumuyla anlatır. Kısım 11.6'da 26 istisnai grubun bir tablosu vardır. Kısım 11.7 sınıflandırmadan çıkan bazı teoremleri listeler, Kısım 11.8 ise onunla çözülmüş problemleri anlatır. Kısım 11.9'da bir program, bir basit grubun adını bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sınıflandırmayı ifade etmek ve aileleri arasındaki çakışmaları adlarıyla söylemek;
- çok kat geçişli bir gruba bir nokta eklemek ve beş Mathieu grubunun basit olduğunu ispatlamak;
- bir basit grubun mertebesini tek bir involüsyonun merkezleyeniyle sınırlamak;
- ispatın ana durumlarını açıklamak ve hangi parçalarının yayımlandığını söylemek;
- bir teoremin sınıflandırmayı gerektirip gerektirmediğini kaynağından bulmak;
- basit bir permütasyon grubunun adını mertebesinin yardımıyla söylemek.

## Ön koşullar

Bölüm 1'den çok kat geçişli gruplar (@lem:prim-one-point-more, @prop:prim-pgl2) ile 2 kat geçişli bir grubun ilkel olduğu ve böyle bir grubun aşikâr olmayan normal alt gruplarının geçişli olduğu olguları (@prop:prim-two-transitive, @thm:prim-normal-transitive) gerekir. Merkezleyenler ve düzenli normal alt gruplar (@thm:prim-centralizer, @thm:prim-regular-normal, @prop:prim-simple-stabilizer) ile @alg:prim-giant algoritmasındaki arama da gerekir. Bölüm 8 ve 9'dan $\mathrm{PSL}_n(q)$ grupları (@lem:pslq-points, @thm:pslq-orders, @thm:pslq-simple, @prop:pslq-20160), küçük grupların izomorfizmaları (@thm:pslq-168, @thm:pslq-isomorphisms, @thm:liet-a8) ve ailelerin tablosu, @thm:liet-table, gelir.

Bazı yerler başka bir bölümden bir olgu kullanır. Bunlar bir tek involüsyonu olan 2-gruplar (@thm:pgrp-unique-subgroup), küçük mertebeler ve devirli Sylow alt grupları üzerine üç sonuç (@cor:tnsf-smallest-prime, @cor:tnsf-eight-or-twelve, @eq:tnsf-survivors) ve $M_{10}$ grubudur (@ex:gfit-a6). Kısım 11.7, @thm:onan-scott ve @exr:onan-two-transitive sonuçlarına gönderme yapar. Bileşen, Schreier sanısı ve füzyon sistemi sözcükleri Kısım 7.5, 7.7 ve 5.8'dendir; Kısım 6.8 ise tek mertebeli gruplar teoremini ifade eder.

A3'ten etkiler (@prop:act-coset-action, @prop:act-class-size), Sylow teoremleri (@thm:syl-third, @prop:syl-frattini) ve sabitleyen zincirleri (@prop:alt-chain-order, @alg:alt-schreier-sims) gerekir. Çözülebilir gruplar (@thm:solv-closure) ve dihedral gruplar (@prop:grp-dihedral-relations) da gerekir. A8'den Kısım 11.4, kareköklerin sayısını ve derecelerin karelerinin toplamını kullanır (@thm:fsi-square-roots, @cor:chor-sum-squares). Bir alıştırma Burnside teoremini (@thm:bpq-burnside) kullanır, Kısım 11.8 ise blokları (@def:modr-block) hatırlatır.
