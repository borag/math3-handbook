---
title: "Hemen hemen her nokta geri döner"
source: content/N16-ergodic-theory/02-recurrence/02-prc-poincare.md
source_hash: "83626e46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(X, \mathcal{B}, \mu, T)$ bir sistem olsun (@def:mps-system), dolayısıyla $\mu(X) = 1$ ve $A \in \mathcal{B}$ için $\mu(T^{-1}A) = \mu(A)$'dır. $T^n x \in A$ ise bir $x \in A$ noktası $n \ge 1$ anında $A$'ya geri döner.

## Poincaré teoremi

$B$, $A$'nın, $A$'ya hiçbir zaman geri gelmeyen noktalarının kümesi olsun. Bir yörünge iki farklı anda $B$'de olamaz. Demek ki $B, T^{-1}B, T^{-2}B, \dots$ kümeleri, @fig:prc-poincare içindeki gibi ayrıktır ve hepsinin ölçüsü $B$'nin ölçüsüdür.

::: figure fig:prc-poincare {fig=n16-prc-poincare width=0.9}
İspatın dışladığı durum: $A$'ya hiçbir zaman geri dönmeyen $B \subseteq A$ noktaları. $B$'nin ters görüntüleri, ölçüleri aynı olan ayrık kümelerdir. $A$ ile kesişebilirler, ama $B$ ile kesişemezler.
:::

::: theorem thm:prc-poincare (Poincaré tekrarlama teoremi)
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $A \in \mathcal{B}$ olsun. $A$'nın hemen hemen her noktası $A$'ya sonsuz kez geri döner: öyle bir sıfır ölçülü $Z$ kümesi vardır ki her $x \in A \setminus Z$ için sonsuz çoklukta $n \ge 1$ ile $T^n x \in A$'dır.
:::

::: proof
$B = A \setminus \bigcup_{n \ge 1} T^{-n}A$ kümesi ölçülebilirdir ve $A$'nın hiçbir zaman geri dönmeyen noktalarından oluşur. $0 \le m < n$ olsun ve $x \in T^{-m}B \cap T^{-n}B$ olduğunu varsayın. O zaman $y = T^m x$, $B$'dedir ve $T^{n-m} y = T^n x$, $B \subseteq A$'dadır. Demek ki $y$, $A$'ya geri döner ve bu olanaksızdır. Bu yüzden $n \ge 0$ olan $T^{-n}B$ kümeleri ikişer ikişer ayrıktır. Her birinin ölçüsü $\mu(B)$'dir, dolayısıyla her $N$ için $N \mu(B) \le 1$ ve $\mu(B) = 0$'dır.

Şimdi $x \in A$ yalnızca sonlu kez geri dönsün. $n \ge 0$, $T^n x \in A$ olan son an olsun. O zaman $T^n x \in B$'dir. Demek ki $x$, sıfır ölçülü bir küme olan $Z = \bigcup_{n \ge 0} T^{-n}B$'dedir.
:::

$T$ dönüşümünün tersinir olması, sistemin ergodik olması ve uzayın standart olması gerekmez. N10'da, bir düzlem bölgesinin alanı koruyan dönüşümleri için bir ilk biçim vardır (@thm:apm-recurrence).

Sıfır ölçülü küme atılamaz. $x \mapsto 2x \bmod 1$ ikiye katlama dönüşümü altında $A = [\frac14, \frac34]$'ün $\frac12$ noktası $0$'a gider ve orada kalır, dolayısıyla hiçbir zaman geri dönmez.

## Tekrarlayan noktalar

Her $A$ kümesinin kendi sıfır ölçülü $Z$ kümesi vardır. Bütün küçük yuvarlar için birlikte sıfır ölçülü tek bir küme istiyoruz, bu yüzden sayılabilir bir taban kullanırız.

::: corollary cor:prc-recurrent-points (Hemen hemen her nokta tekrarlayan bir noktadır)
$X$ kompakt bir metrik uzay, $\mu$ onun Borel kümeleri üzerinde bir olasılık ölçüsü ve $T \colon X \to X$, $\mu$'yü koruyan bir Borel dönüşümü olsun. Hemen hemen her $x$ için $T^{n_i} x \to x$ olan $n_1 < n_2 < \cdots$ anları vardır.
:::

::: proof
Uzay ayrılabilirdir (@prop:cpt-separable), dolayısıyla açık kümelerin sayılabilir bir $U_1, U_2, \dots$ tabanı vardır (@thm:sax-second-countable). @thm:prc-poincare gereğince öyle bir sıfır ölçülü $Z_j$ kümesi vardır ki $U_j \setminus Z_j$'nin her noktası $U_j$'ye sonsuz kez geri döner. $x$, sıfır ölçülü $\bigcup_j Z_j$ kümesinin dışında olsun. $i \ge 1$ için, $x$'i içeren ve $x$ merkezli $\frac1i$ yarıçaplı yuvarın içinde kalan bir $U_j$ seçin. Sonsuz çoklukta $n$ için $T^n x \in U_j$'dir, dolayısıyla $d(T^{n_i} x, x) < \frac1i$ olan bir $n_i > n_{i-1}$ alabiliriz.
:::

İspat her ayrılabilir metrik uzayda işler ve $T$'nin sürekli olması gerekmez. N10, kompakt bir uzayın sürekli bir dönüşümünün tekrarlayan bir noktası olduğunu ispatlar (@thm:erg-birkhoff-recurrence). @thm:prc-poincare, @sec:prc-opening kısmının sorusunu cevaplar.

::: pitfall pit:prc-poincare (Teoremin söylemediği)
$A$'nın noktaları farklı anlarda geri döner, dolayısıyla $A$'nın küçük bir parçasından fazlasının yeniden $A$'da olduğu tek bir $n$ bile bulunmayabilir. Teorem ayrıca sonlu bir ölçü gerektirir: doğru üzerindeki $x \mapsto x + 1$ için hiçbir nokta $[0, 1)$'e geri dönmez. @sec:prc-infinite bu durumu ele alır.
:::

## Bir kutudaki gaz

$x$, kapalı bir kutudaki bir gazın bütün moleküllerinin konumlarını ve hızlarını betimlesin. Hareket yasaları, enerjisi verilen durumlar üzerinde sonlu bir ölçüyü korur. Demek ki bütün molekülleri kutunun sol yarısında olarak başlayan hemen hemen her gaz yeniden orada olacaktır. 1896'da Zermelo bunu, Boltzmann'ın, bir gazın dengeye gittiği ısı teorisine karşı bir itiraz olarak kullandı [@zermelo1896]. Boltzmann'ın cevabı sürenin uzunluğuydu [@boltzmann1896]. Sonraki kısım bu cevabı kesinleştirir.

::: check chk:prc-poincare
1. İspatta $\mu(X)$'in sonlu olması nerede kullanılır?
2. $T$ birim dönüşüm olsun. Teorem ne söyler ve $B$ kümesi nedir?
3. $[0, \frac12)$'nin, ikiye katlama dönüşümü altındaki yörüngesi $[0, \frac12)$'ye hiçbir zaman geri dönmeyen bir noktasını verin ya da böyle bir nokta olmadığını gösterin.
:::
