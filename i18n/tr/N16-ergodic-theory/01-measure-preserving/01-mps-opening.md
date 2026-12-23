---
title: "Bir bilgisayarın yanlış hesapladığı bir yörünge"
source: content/N16-ergodic-theory/01-measure-preserving/01-mps-opening.md
source_hash: "8681e6ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

[[doubling-map|İkiye katlama dönüşümü]], $[0, 1)$ üzerinde $Tx = 2x \bmod 1$'dir: $x$'i iki katına çıkarır ve tam kısmı atar.

::: example ex:mps-tenth (0.1'in iki yörüngesi)
Kesirler $\frac{1}{10}$'un kesin yörüngesini verir. Bu yörünge $\frac{1}{10}, \frac15, \frac25, \frac45, \frac35$'tir ve $T \frac35 = \frac15$'tir. İkinci noktadan itibaren periyodu $4$'tür.

Bir bilgisayar $0.1$'i, mantisi $53$ bit olan en yakın sayı olarak saklar. Bu sayı, $a = 3602879701896397$ tek sayısıyla $a / 2^{55}$'tir. Programın adımları hiç hata yapmaz: ikiye katlama üssü değiştirir ve $1$'in çıkarılması kesindir. Demek ki program $a / 2^{55}$'in kesin yörüngesini hesaplar. $n$ adım sonra nokta $(2^n a \bmod 2^{55}) / 2^{55}$'tir ve bu, ancak ve ancak $n \ge 55$ ise $0$'dır.
:::

$[0, 1)$'deki her kayan noktalı sayı $a / 2^k$ biçimindedir. Demek ki bu programın her yörüngesi $0$'da biter ve yörüngenin bir resmi yalnızca başlangıcı gösterir.

Bu iki yörüngenin hiçbiri, çoğu noktanın ne yaptığını göstermez. Yörüngesi $0$'a ulaşan bir nokta $a / 2^k$ biçimindedir. Yörüngesi periyodik hâle gelen bir nokta rasyoneldir, çünkü bir $n$ ve bir $p \ge 1$ için $2^{n+p} x - 2^n x$ tam sayıdır. Bu noktalar sayılabilir bir küme oluşturur ve bu kümenin ölçüsü $0$'dır. Bölüm 3, hemen hemen her noktanın yörüngesinin her aralığa, aralığın uzunluğuna eşit bir sıklıkla uğradığını ispatlar.

## Aynı kalan nedir

$[0, 1)$ üzerine eşit biçimde yayılmış çok sayıda nokta alın ve hepsine $T$'yi uygulayın. Hangi noktalar $[a, b)$'ye varır? Bunlar, uzunluğu yarısı kadar olan iki aralıktan gelir (@fig:mps-preimage):
$$ T^{-1}[a, b) = \left[\tfrac{a}{2}, \tfrac{b}{2}\right) \cup \left[\tfrac{a + 1}{2}, \tfrac{b + 1}{2}\right) , \qquad m(T^{-1}[a, b)) = 2 \cdot \tfrac{b - a}{2} = b - a . $$ {#eq:mps-preimage}
Demek ki $[a, b)$'deki noktaların oranı her adımdan sonra aynıdır. Tek tek noktalar görünür bir kural olmadan hareket eder, ama bir nokta bulutunun dağılımı aynı kalır.

::: figure fig:mps-preimage {fig=n16-mps-preimage width=0.8}
İkiye katlama dönüşümü ve düşey eksen üzerindeki $J = [0.3, 0.7)$ aralığı. Ters görüntüsü $[0.15, 0.35)$ ile $[0.65, 0.85)$'in birleşimidir. Her parçanın uzunluğu $J$'ninkinin yarısıdır.
:::

::: pitfall pit:mps-images (Görüntüler değil, ters görüntüler)
Görüntüyü değil, ters görüntüyü test edin. $[0, \frac12)$'nin $T$ altındaki görüntüsü $[0, 1)$'dir, dolayısıyla $T$ görüntülerin uzunluğunu korumaz. Ters görüntüler iki nedenle doğru kümelerdir. Varan noktaları sayarlar ve tümleyenler ile birleşimlere saygı gösterirler. $T$ birebirse ve tersi ölçülebilirse iki test uyuşur.
:::

::: check chk:mps-opening
1. $\frac17$'nin ve $\frac{1}{12}$'nin ikiye katlama dönüşümü altındaki yörüngelerini bulun.
2. $a$ tek sayı ve $0 < a < 2^k$ olmak üzere $x = a / 2^k$ olsun. Yörünge kaç adım sonra $0$'dadır?
3. $J = [\frac14, \frac12)$ olsun. $T^{-1}J$ ile $TJ$ kümelerini ve bunların uzunluklarını bulun.
:::
