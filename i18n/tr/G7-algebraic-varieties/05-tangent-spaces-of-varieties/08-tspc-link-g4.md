---
title: "Bağlantı: ℂ üzerinde pürüzsüz varyeteler"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/08-tspc-link-g4.md
source_hash: "ec327765"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, G4'ten manifoldları bilen okurlar içindir. Sonraki hiçbir bölüm ona bağlı değildir.

## Pürüzsüz noktalar ve haritalar {#sec:tspc-link-g4-charts link=G4}

$k = \mathbb{C}$ ve $X \subseteq \mathbb{A}^N = \mathbb{C}^N$, bir $p$ pürüzsüz noktası olan ve $n = \dim_p X < N$ olan bir afin varyete olsun. $\mathbb{C}^N = \mathbb{R}^{2N}$'nin Zariski topolojisinin yanında alışılmış topolojisi de vardır. Polinomlar sürekli olduğundan Zariski açık kümeleri alışılmış topolojide açıktır. $X$'in $p$'nin yakınında, G4 anlamında haritalarını istiyoruz.

*Yeterince denklem.* @eq:tspc-smooth-rank gereğince $p$'deki doğrusal kısımları bağımsız olan $f_1, \dots, f_{N - n} \in I(X)$ vardır. $Y = V(f_1, \dots, f_{N - n})$ olsun. O zaman $X \subseteq Y$, dolayısıyla $\dim_p Y \ge n$ olur. Doğrusal kısımlar $\dim T_pY \le n$ verir. @eq:tspc-dim-bound gereğince $Y$, $p$'de pürüzsüzdür ve boyutu $n$'dir. Demek ki $Y$'nin yalnızca bir bileşeni $p$'yi içerir ve bu bileşen $X$'in $p$'den geçen bileşenini içerir. İkisi de indirgenemezdir ve boyutları $n$'dir, dolayısıyla eşittirler. Bu nedenle $X$ ve $Y$, $p$'nin bir komşuluğunda çakışır.

*Kapalı fonksiyon teoremi.* Koordinatları, $f_1, \dots, f_{N - n}$'nin son $N - n$ koordinata göre türevlerinin $B$ matrisi $p$'de tersinir olacak biçimde sıralayın. Boyu $2(N - n)$ olan gerçek bir matris olarak da tersinirdir. N2, @thm:implicit-function gereğince $Y$ kümesi $p$'nin yakınında, $\mathbb{C}^n$'nin bir açık kümesinden $\mathbb{C}^{N - n}$'ye giden bir $g$ dönüşümünün grafiğidir. $g$'nin türevi, $A$ ve $B$ karmaşık matrisler olmak üzere $-B^{-1}A$'dır. Demek ki $\mathbb{C}$ üzerinde doğrusaldır ve $g$ her değişkene göre holomorftur.

Demek ki $p$'nin yakınında ilk $n$ koordinat $X$'in bir haritasıdır. Böyle iki harita arasındaki geçişler holomorftur, çünkü koordinat fonksiyonlarından ve $g$ dönüşümlerinden yapılmışlardır. Böylece $\mathbb{C}$ üzerinde saf boyutu $n$ olan pürüzsüz bir varyete, boyutu $n$ olan bir *karmaşık manifold* ve G4 anlamında boyutu $2n$ olan pürüzsüz bir manifolddur. Kuazi projektif varyeteler için afin açık kümeleri kullanırız.

*Teğet uzay.* $p$'nin yakınında $X$ manifoldu $F = (f_1, \dots, f_{N - n})$'nin bir regüler seviye kümesidir. G4, @thm:sie-regular-level-set gereğince teğet uzayı $\ker dF_p$'dir. Bu, boyutu $2n$ olan gerçek bir vektör uzayı olarak görülen, @def:tspc-tangent tanımındaki $T_pX$ uzayıdır. G4'te bir teğet vektör, pürüzsüz fonksiyonların filizlerinin bir türetmesidir ve @thm:tspc-cotangent aynı betimlemeyi regüler fonksiyonlarla verir.

Tekil bir noktada $X$ yine de bir topolojik manifold olabilir. $\mathbb{C}$ üzerinde $y^2 = x^3$ sivri noktalı eğrisi $\mathbb{C}$'nin $t \mapsto (t^2, t^3)$ altındaki görüntüsüdür ve bu dönüşüm, görüntüsü üzerine bir homeomorfizmadır.

::: check chk:tspc-link-g4
1. Bu kısımdaki haritaya hangi yerel parametreler aittir?
2. $X \subseteq \mathbb{C}^N$ pürüzsüz, saf boyutu $n$ ve $I(X)$ gerçek katsayılı polinomlarla üretilmiş olsun. Gerekçe, $X$'in gerçek noktalarının kümesi hakkında ne söyler? $x^2 + y^2 + 1 = 0$'a da bakın.
:::
