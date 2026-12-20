---
title: Derece saymanın bittiği yer
source: content/A5-galois-theory/03-ruler-compass/07-rcc-converse.md
source_hash: "5eb60043"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:rcc-wantzel gerekli bir koşul verir: çizilebilir bir sayının derecesi 2'nin bir kuvvetidir. Derecesi 1 ya da 2 olan her sayı, kök formülüyle çizilebilir. Derece 4, koşulun yetmediği ilk durumdur.

## İkinci dereceden adımları olmayan bir dördüncü dereceden polinom

::: example ex:rcc-quartic (İndirgenemez bir dördüncü dereceden polinom)
$f = x^4 - x - 1$ olsun. $f(1) = -1 < 0 < 13 = f(2)$ olduğundan $f$'nin gerçek bir $\alpha \approx 1.2207$ kökü vardır. $f$'nin $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterelim.

Rasyonel bir kök $\pm 1$ olurdu ve $f(1) = -1$, $f(-1) = 1$ değerlerini buluruz. Demek ki $f$'nin birinci dereceden çarpanı yoktur. İkinci dereceden bir çarpan olsaydı, Gauss lemması (@thm:pring-gauss-lemma) gereğince $a, b, c \in \mathbb{Z}$ için $f = (x^2 + ax + b)(x^2 - ax + c)$ biçiminde bir çarpanlara ayırma elde ederdik; $f$'de $x^3$ terimi olmadığından iki çarpandaki $x$ katsayılarının toplamı 0'dır. Öbür katsayıları karşılaştırınca şunu buluruz:
$$ bc = -1, \qquad a(c - b) = -1, \qquad b + c - a^2 = 0 . $$
$bc = -1$ olduğundan $\{b, c\} = \{1, -1\}$ ve $b + c = 0$ olur. O zaman $a^2 = 0$ ve $a(c - b) = 0 \neq -1$ bulunur. Böyle bir çarpanlara ayırma yoktur, dolayısıyla $f$ indirgenemezdir. $\alpha$ kökünün $\mathbb{Q}$ üzerindeki derecesi 4'tür, yani 2'nin bir kuvvetidir.
:::

Yine de $\alpha$ çizilebilir değildir. Nedeni $f$'nin dört kökünün simetrilerinde yatar. Bölüm 6, $f$'ye kökleri üzerindeki permütasyonlardan oluşan bir grubu, yani Galois grubunu bağlar. Bir sayının, ancak ve ancak minimal polinomunun Galois grubunun mertebesi 2'nin bir kuvveti ise çizilebilir olduğunu da ispatlar. Bölüm 10, $x^4 - x - 1$ polinomunun Galois grubunun, diskriminantı $-283$ ile bir kübik rezolventten yararlanarak, mertebesi 24 olan $S_4$'ün tamamı olduğunu hesaplar. 24, 2'nin bir kuvveti olmadığından $\alpha$ çizilebilir değildir.

::: remark rem:rcc-why-degree-fails (Derece bunu neden göremez)
$\alpha$'nın $\mathbb{Q} = K_0 \subset \dots \subset K_n$ kulesinde yer aldığını varsayın. Kule yasası $[\mathbb{Q}(\alpha) : \mathbb{Q}] \mid 2^n$ verir, daha fazlasını vermez. Kulenin $\mathbb{Q}(\alpha)$'dan geçmesi gerekmez ve $\mathbb{Q}(\alpha)$'nın $K_1$'i içermesi gerekmez. Böyle bir kulenin olmadığını gösteren bir ispat, kulenin geçebileceği bütün cisimlere bakmalıdır. Bunlar $f$'nin parçalanma cisminin alt cisimleridir ve Bölüm 6'daki temel teorem onları Galois grubunun alt gruplarıyla listeler.
:::

## Tam ölçüt

Bilgi olarak, teorinin vardığı yer şudur. Bunun için Bölüm 6 ve 7 gerekir.

1. $\mathbb{Q}$ üzerinde cebirsel bir $z$ sayısı, ancak ve ancak minimal polinomunun parçalanma cisminin $\mathbb{Q}$ üzerindeki derecesi 2'nin bir kuvveti ise çizilebilirdir.
2. Düzgün $n$-gen, ancak ve ancak $p_i$ birbirinden farklı Fermat asalları olmak üzere $n = 2^k p_1 \cdots p_r$ ise çizilebilir. Bu da ancak ve ancak $\varphi(n)$ 2'nin bir kuvveti ise doğrudur.

Madde 1'den @thm:rcc-wantzel elde edilir, çünkü $z$'nin derecesi parçalanma cisminin derecesini böler. $\sqrt 2 + \sqrt 3$ için parçalanma cismi, derecesi 4 olan $\mathbb{Q}(\sqrt 2, \sqrt 3)$'tür ve madde 1, @prop:rcc-field ile uyuşur. $x^4 - x - 1$ için parçalanma cisminin derecesi 24'tür.

::: pitfall pit:rcc-degree-four (Derecenin 4 olması yetmez)
“Derece 4, öyleyse sayı çizilebilir” sık yapılan bir hatadır. Derece 2'nin bir kuvveti olmalıdır, parçalanma cisminin derecesi de öyle. Dördüncü dereceden bir polinomda parçalanma cisminin derecesi 4, 8, 12 ya da 24 olabilir. Yalnızca 4 ve 8 dereceleri bir çizime izin verir.
:::

::: check chk:rcc-converse
1. $x^4 - x - 1$ polinomunun tam olarak iki gerçek kökü olduğunu gösterin.
2. $x^4 - 4x^2 + 2$ polinomunun gerçek bir kökü çizilebilir mi? ($x^2$ cinsinden ikinci dereceden bir denklem olarak çözün.)
3. $\mathbb{Q}$ üzerinde derecesi 2 olan her sayı çizilebilir mi? Derecesi 8 olan her sayı?
:::
