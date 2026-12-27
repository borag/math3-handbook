---
title: Hangi kardinaller ayakta kalır?
source: content/F9-forcing/07-chain-conditions/01-pcar-opening.md
source_hash: "2cf5c7d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$, ZFC'nin sayılabilir geçişken bir modeli olsun. $M$'nin, $M$ içinde kardinal olan bir ordinali bu özelliği bir $M[G]$ genişlemesinde yitirebilir, çünkü $M[G]$ içinde daha küçük bir ordinalden onun üzerine yeni bir örten fonksiyon bulunabilir. Bu özelliği hiçbir zaman kazanamaz: $M$ içindeki bir fonksiyon $M[G]$ içinde de bir fonksiyondur. Demek ki $M[G]$'nin kardinalleri, $M$'nin kardinallerinden bazılarıdır. Hangileri? Her ikisi de $\omega_1^M$ ile çalışan iki kısmi sıralı kümeye bakalım.

*$\omega_1$ üzerine örten bir fonksiyon.* $\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)^M$ olsun. Bir koşul, $\omega$'dan $\omega_1^M$'ye sonlu bir kısmi fonksiyondur. Her zamanki gibi $p \le q$, $p$'nin *daha güçlü* koşul olduğunu, burada $p \supseteq q$ olduğunu söyler. @prop:fpos-generic-function gereğince $g = \bigcup G$ birleşimi, $\omega$'dan $\omega_1^M$ üzerine örten bir fonksiyondur. Demek ki $\omega_1^M$, $M[G]$ içinde sayılabilir bir ordinaldir. Orada bir kardinal değildir.

*$\omega_1$'in yeni bir alt kümesi.* $\mathbb{Q} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$ olsun. Bir koşul, $\omega_1^M$'den $2$'ye sayılabilir bir kısmi fonksiyondur. Yine $g = \bigcup G$ yenidir ve $\{\alpha : g(\alpha) = 1\}$ kümesi $\omega_1^M$'nin yeni bir alt kümesidir. Ama @thm:cnch-force-ch gereğince $\omega$'dan $M$'nin bir kümesine yeni bir fonksiyon yoktur. Demek ki $M[G]$ içinde yeni bir gerçek sayı yoktur ve $\omega_1^M$ hâlâ sayılamazdır.

@fig:pcar-opening içindeki iki kısmi sıralı küme iki büyüklük bakımından farklıdır.

*Antizincirlerin büyüklüğü.* Bir antizincir, ikişer ikişer bağdaşmayan koşulların bir kümesidir. Bir soruya verilebilecek olası cevapların bir listesidir. $\mathbb{P}$ içinde “$g(0)$ nedir?” sorusunun $\aleph_1$ olası cevabı vardır ve $\alpha < \omega_1$ olmak üzere $\{(0, \alpha)\}$ koşulları bir antizincir oluşturur. Her sorunun yalnızca sayılabilir çoklukta olası cevabı olsaydı, $M$, $g(0)$'ı içeren sayılabilir bir küme, $g(1)$'i içeren sayılabilir bir küme tahmin edebilir ve böyle devam edebilirdi. O zaman $g$, $\omega_1^M$ üzerine örten olmazdı. Sayılabilir zincir koşulu Bölüm 6'da böyle işler.

*Alt sınırı olan azalan dizilerin uzunluğu.* $\mathbb{Q}$ içinde, $M$'deki her $p_0 \ge p_1 \ge p_2 \ge \dots$ dizisinin $\bigcup_n p_n$ alt sınırı vardır. Demek ki bir koşul sayılabilir çoklukta soruyu cevaplayabilir. $\mathbb{P}$ içinde bu yanlıştır: sonsuz çoklukta koşulun birleşimi sonsuz olabilir.

Bir büyüklük her şeyi söylemez. $\mathbb{Q}$, $\omega_1$'i alt sınırlarıyla korur ve $2^{\aleph_0}$ büyüklüğünde antizincirleri vardır. $\omega_2$'yi korur mu? Bu, $2^{\aleph_0}$'ın $M$ içindeki değerine bağlıdır ve cevabı Kısım 7.4 verir.

| | $\operatorname{Fn}(\omega, \omega_1)$ | $\operatorname{Fn}(\omega_1, 2, \omega_1)$ |
| --- | --- | --- |
| büyük antizincirler | büyüklük $\aleph_1$ | büyüklük $2^{\aleph_0}$ |
| alt sınırı olan diziler | sonlu olanlar | sayılabilir olanlar |
| yeni gerçek sayılar | evet | hayır |
| $M[G]$ içinde $\omega_1^M$ | sayılabilir bir ordinal | ilk sayılamaz kardinal |

Bu bölüm her iki büyüklüğü bütün kardinaller için inceler. Birincisi bir noktadan *itibaren* olan kardinalleri, ikincisi bir noktaya kadar olan kardinalleri korur. İki parça buluşursa bütün kardinaller ayakta kalır. Buluşmazlarsa aralarındaki kardinaller tehlikededir ve kısmi sıralı kümeyi, bu kardinaller yok olacak şekilde seçebiliriz. Her ikisi de yararlıdır. Bölüm 8'de parçaların aynı anda birçok yerde buluşması gerekir. Kısım 7.7'de bilerek bir boşluk bırakırız.

Kardinaller, büyüklükler ve antizincirler hakkındaki bütün önermeler modele bağlıdır. Önemli olduğunda “$M$ içinde” deriz. $M$ içinde $\omega_\alpha$ olan ordinal için $\omega_\alpha^M$ yazarız. $M$ ile $M[G]$ aynı $\omega_\alpha$'ya sahipse $M$'yi yazmayız.

::: check chk:pcar-opening
1. $\operatorname{Fn}(\omega, \omega_1)^M$ kümesinin, $\dot{g}(3) > \dot{g}(5)$ önermesini zorlayan bir koşulunu verin; burada $\dot{g}$, $\bigcup G$ için bir addır.
2. Büyüklüğü $2^{\aleph_0}$ olan bir antizinciri $\operatorname{Fn}(\omega_1, 2, \omega_1)$ içinde bulun.
3. $M$ içinde kardinal olmayan bir ordinal neden $M[G]$ içinde kardinal hâline gelemez?
:::
