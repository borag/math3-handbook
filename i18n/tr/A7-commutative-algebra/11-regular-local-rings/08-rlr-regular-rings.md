---
title: "Düzenli halkalar"
label: sec:rlr-regular-rings
source: content/A7-commutative-algebra/11-regular-local-rings/08-rlr-regular-rings.md
source_hash: "b55b7f55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün noktalar birden

::: definition def:rlr-regular-ring (Düzenli halka)
Bir $A$ Noether halkasına, $A$'nın her $\mathfrak{p}$ asal ideali için $A_{\mathfrak{p}}$ düzenli bir yerel halka ise **düzenli halka** (regular ring) denir.
:::

::: lean def:rlr-regular-ring
:::

Tanım yalnızca maksimal olanları değil, bütün asalları sorar. Boyutu $1$ olan bir halka için fark küçüktür. $A$, boyutu $1$ olan bir Noether bölgesi olsun. $0$'daki yerelleştirmesi bir cisimdir ve bu düzenlidir. @prop:rlr-dimension-one gereğince maksimal ideallerdeki yerelleştirmeler ancak ve ancak DVR iseler düzenlidir. Demek ki $A$ ancak ve ancak bu yerelleştirmelerin hepsi DVR ise düzenlidir. Kısım 10.4 böyle bir halkaya Dedekind bölgesi der (@prop:dede-local) ve bu bölümdeki hiçbir ispat bunu kullanmaz. $\mathbb{Z}[\sqrt{-5}]$ halkası, tek türlü çarpanlama geçerli olmadığı hâlde, düzenlidir. $\mathbb{Z}[\sqrt{-3}]$ halkası düzenli değildir.

::: proposition prop:rlr-polynomial (Düzenli halkalar üzerinde polinom halkaları)
$A$ düzenli bir halka ise $A[x]$ de öyledir. Özel olarak, her $k$ cismi için $k[x_1, \dots, x_n]$ ve $\mathbb{Z}[x_1, \dots, x_n]$ düzenli halkalardır.
:::

::: proof
$A[x]$ halkası Noether halkasıdır. $\mathfrak{q}$, $A[x]$'in bir asalı ve $\mathfrak{p} = \mathfrak{q} \cap A$ olsun. $A \setminus \mathfrak{p}$'nin elemanları $\mathfrak{q}$ içinde değildir, dolayısıyla $A[x]_{\mathfrak{q}}$, $A_{\mathfrak{p}}[x]$'in, $\mathfrak{q}$'nun ürettiği asaldaki bir yerelleştirmesidir. $A_{\mathfrak{p}}$ halkası varsayım gereğince düzenlidir. Demek ki $A$'nın, maksimal ideali $\mathfrak{p}$, kalan sınıfı cismi $\kappa$ ve boyutu $d$ olan düzenli bir yerel halka olduğunu varsayabiliriz. $\mathfrak{q}$'nun üreteçlerini, altındaki bir asallar zinciriyle karşılaştırırız.

$A[x]/\mathfrak{p}A[x] = \kappa[x]$ halkası bir esas ideal bölgesidir ve $\mathfrak{q}$'nun onun içindeki görüntüsü bir asal idealdir.

*Görüntü $0$'dır.* O zaman $\mathfrak{q} = \mathfrak{p}A[x]$'in $d$ üreteci vardır. $\mathfrak{p}_0 \subset \dots \subset \mathfrak{p}_d = \mathfrak{p}$, $A$'nın bir asallar zinciri olsun. $A[x]/\mathfrak{p}_iA[x] = (A/\mathfrak{p}_i)[x]$ bir tamlık bölgesi olduğundan $\mathfrak{p}_iA[x]$ idealleri asaldır. $\mathfrak{p}_iA[x] \cap A = \mathfrak{p}_i$ olduğundan bunlar birbirinden farklıdır. Demek ki $\dim A[x]_{\mathfrak{q}} \ge d$ olur.

*Görüntü, $\bar h \ne 0$ olmak üzere $(\bar h)$'dir.* O zaman $\bar h$'nin $\mathfrak{q}$ içindeki bir $h$ kaldırılmışı için $\mathfrak{q} = \mathfrak{p}A[x] + (h)$ olur ve $\mathfrak{q}$'nun $d + 1$ üreteci vardır. Yukarıdaki zincir ve $\mathfrak{p}A[x] \subset \mathfrak{q}$ adımı $\dim A[x]_{\mathfrak{q}} \ge d + 1$ verir.

İki durumda da $A[x]_{\mathfrak{q}}$'nun maksimal idealinin üreteçlerinin sayısı boyuttan büyük değildir. Demek ki bu yerel halka düzenlidir. Cisimler ve $\mathbb{Z}$ düzenli halkalardır ve $n$ üzerinden tümevarım son iddiayı verir.
:::

::: lean prop:rlr-polynomial
:::

$k[x_1, \dots, x_n]$ için bu, @prop:rlr-polynomial-local önermesindeki yerel halkaların düzenli olduğunu yeniden verir ve maksimal olmayan asalları da kapsar. İspat, her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$'nin düzenli olmasını kullanır ve bu, tanımın kendisidir.

## Homolojik cebirin iki teoremi

Düzenli bir yerel halka düzenli bir halka mıdır? Soru, daha küçük asallardaki yerelleştirmelerinin düzenli olup olmadığıdır. $A$'nın bir $\mathfrak{p}$ asalı yüksekliğinden çok daha fazla üretece ihtiyaç duyabilir ve $\mathfrak{p}A_{\mathfrak{p}}$'nin daha azına ihtiyaç duyduğu açık değildir.

- Serre teoremi: $A$ düzenli bir yerel halka ve $\mathfrak{p}$, $A$'nın bir asalı ise $A_{\mathfrak{p}}$ düzenli bir yerel halkadır.
- Auslander ve Buchsbaum teoremi: her düzenli yerel halka bir tek türlü çarpanlama bölgesidir [@auslanderbuchsbaum1959].

İkisini de ispatsız ifade ediyoruz. A16 onları ispatlar. Orada Serre, düzenli yerel halkaları, bütün sonlu üreteçli modüller için sonlu serbest çözülümlerin varlığıyla karakterize eder ve bu özellik yerelleştirmelere geçer. Serre teoremi gereğince bir Noether halkası, maksimal ideallerdeki yerelleştirmeleri düzenli olur olmaz düzenlidir. Demek ki bütün noktalarında düzenli olan bir varyetenin koordinat halkası düzenlidir. Burulmuş kübik için bunu doğrudan görürüz, çünkü $k[X] \cong k[t]$'dir. Bu bölümdeki hiçbir ispat bu iki teoremden herhangi birini kullanmaz.

Boyut $1$ iken ikinci teorem bir DVR'nin bir tek türlü çarpanlama bölgesi olduğunu söyler; bunu @lem:dede-powers gösterir. Boyut $2$ için @exr:rlr-ufd, bu kitabın yöntemleriyle bir ispat verir. @prop:kpit-ufd gereğince teorem, düzenli bir yerel halkada yüksekliği $1$ olan her asalın esas ideal olduğunu söyler. Düzenli bir varyete üzerinde her hiperyüzey, her noktanın yakınında tek bir denklemle verilir.

@fig:rlr-map bölümün sonuçlarını bir araya toplar.

::: figure fig:rlr-map {fig=a7-rlr-map width=0.95}
Bölümün sonuçları. Düzenli yerel halka, $\dim A = \operatorname{edim} A$ olan halkadır. Çift yönlü bir ok denk bir koşula, tek yönlü bir ok bir sonuca götürür. Rank koşulu, @thm:rlr-jacobian teoremindeki gibi bir varyetenin bir noktası içindir. Kesikli kutulardaki iki teorem ispatsız ifade edilmiştir.
:::

::: check chk:rlr-regular-rings
1. $\mathbb{Z}/6$ düzenli bir halka mıdır? $\mathbb{Z}/4$ öyle midir?
2. @prop:rlr-polynomial önermesinin ispatında, $x^2 + 1$, $p$ modülünde indirgenemez iken $A = \mathbb{Z}_{(p)}$ ve $\mathfrak{q} = (p, x^2 + 1)$ için hangi durum geçerlidir?
3. @exr:rlr-ufd boyutun $2$ olmasına nerede ihtiyaç duyar?
:::
