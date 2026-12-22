---
title: "Tensör çarpımları"
source: content/A9-lie-algebras/12-weyl-character-formula/09-wchf-tensor.md
source_hash: "b1abebbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Weyl teoremi gereğince $L(\lambda) \otimes L(\mu)$, $L(\tau)$ modüllerinin bir direkt toplamıdır. Hangi $\tau$'lar ortaya çıkar ve kaçar kez? $\mathfrak{sl}_2$ için bunu @eq:sltw-clebsch-gordan Clebsch-Gordan formülü yanıtlar. Şimdi genel durumu karakterlerle ele alıyoruz.

## Toplam terimlerini okumak

$V$ sonlu boyutlu bir modül olsun ve $n_\tau$, $V$'nin bir ayrışımındaki $L(\tau)$ toplam terimlerinin sayısı olsun. Karakter formülü gereğince
$$ A_\rho \cdot \operatorname{ch} V = \sum_{\tau \in \Lambda^+} n_\tau A_{\tau + \rho} . $$ {#eq:wchf-decompose}
Her $A_{\tau + \rho}$ tam olarak bir kesin baskın ağırlık içerir: $\tau + \rho$. Demek ki $n_\tau$, $A_\rho \cdot \operatorname{ch} V$'de $e^{\tau + \rho}$'nun katsayısıdır. Bir tensör çarpımı için daha fazlasını söyleyebiliriz.

::: lemma lem:wchf-tensor (Bir karakterle alterne bir toplamın çarpımı) {lean="none: needs the Weyl character formula and alternating sums, which Mathlib does not have"}
$V$ sonlu boyutlu bir modül ve $\mu \in \Lambda^+$ olsun. O zaman
$$ \operatorname{ch} V \cdot A_{\mu + \rho} = \sum_{\nu} (\dim V_\nu)\, A_{\mu + \rho + \nu} , $$
burada toplam, $V$'nin $\nu$ ağırlıkları üzerindendir.
:::

::: proof
$w$, $\operatorname{ch} V$'yi sabit bıraktığından her $w \in W$ için $\operatorname{ch} V = \sum_\nu (\dim V_\nu)e^{w\nu}$'dür. Demek ki sol taraf $\sum_w \varepsilon(w)\sum_\nu (\dim V_\nu)e^{w\nu}e^{w(\mu + \rho)}$'dur. İki toplamın yerlerini değiştirin.
:::

$V = L(\lambda)$ alın. @thm:wchf-character-formula gereğince sol taraf $A_\rho \cdot \operatorname{ch}(L(\lambda) \otimes L(\mu))$'dür. Demek ki tensör çarpımının toplam terimleri, $\nu$'nün $L(\lambda)$'nın ağırlıklarını katlılıklarıyla dolaştığı $\mu + \rho + \nu$ noktalarından gelir:

- Nokta bir aynanın üzerindeyse, yani bir $\alpha$ kökü için $(\mu + \rho + \nu, \alpha) = 0$ ise $A_{\mu + \rho + \nu} = 0$'dır ve bu nokta hiçbir şey vermez.
- Değilse, $w(\mu + \rho + \nu)$ kesin baskın olacak biçimde yalnız bir $w \in W$ vardır. Nokta, $L(w(\mu + \rho + \nu) - \rho)$'nun sayısına $\varepsilon(w)$ ekler.

Bütün $\mu + \nu$ noktaları baskınsa düzeltme gerekmez ve toplam terimleri $L(\mu + \nu)$'lerdir.

::: example ex:wchf-clebsch-gordan (Clebsch-Gordan formülü)
$\mathfrak{sl}_2$ için $m \geq n \geq 0$ olsun. $V(n)$'nin ağırlıkları $\nu = n, n - 2, \dots, -n$'dir. Bütün $m + \nu$'ler $\geq 0$'dır. Demek ki $V(n) \otimes V(m) \cong V(m + n) \oplus V(m + n - 2) \oplus \dots \oplus V(m - n)$'dir. Bu, yine @thm:sltw-clebsch-gordan teoremidir.
:::

## $\mathfrak{sl}_3$ için küçük çarpımlar

::: proposition prop:wchf-tensor-sl3 (İki tensör çarpımı) {lean="none: a computation of characters of modules of sl3; needs the Weyl character formula, which Mathlib does not have"}
$\mathfrak{sl}_3$ için
$$ \mathbb{C}^3 \otimes \mathbb{C}^3 \cong L(2, 0) \oplus L(0, 1), \qquad \mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong L(1, 1) \oplus L(0, 0) . $$
Boyutlar $9 = 6 + 3$ ve $9 = 8 + 1$'dir.
:::

::: proof
$\mathbb{C}^3 = L(1, 0)$'ın ağırlıkları, her biri bir kez olmak üzere, $(1, 0)$, $(-1, 1)$ ve $(0, -1)$'dir. Burada $(\mathbb{C}^3)^* = L(0, 1)$ ve $\rho = (1, 1)$'dir.

$\mu = (1, 0)$ için $\mu + \rho + \nu$ noktaları $(3, 1)$, $(1, 2)$ ve $(2, 0)$'dır. Sonuncusu bir aynanın üzerindedir. İlk ikisi kesin baskındır ve $\rho$ çıkarıldığında $(2, 0)$ ve $(0, 1)$ olurlar.

$\mu = (0, 1)$ için noktalar $(2, 2)$, $(0, 3)$ ve $(1, 1)$'dir. İkincisi bir aynanın üzerindedir. Ötekiler $(1, 1)$ ve $(0, 0)$'ı verir.
:::

Birinci ayrışım, tensörlerin simetrik ve çarpık simetrik tensörlere ayrılmasıdır: $\mathbb{C}^3 \otimes \mathbb{C}^3 \cong S^2\mathbb{C}^3 \oplus \Lambda^2\mathbb{C}^3$ (@fig:wchf-tensor-sl3). İkincisi, $3 \times 3$ matrislerin, izi $0$ olanlara ve birim matrisin katlarına ayrılmasıdır.

::: figure fig:wchf-tensor-sl3 {fig=a9-wchf-tensor-sl3 width=0.98}
Solda, $1$ ve $2$ katlılıklarıyla, $\mathbb{C}^3 \otimes \mathbb{C}^3$'ün ağırlıkları. $L(2, 0)$ simetrik karesinin altı ağırlığına ve $L(0, 1)$ dış karesinin üç ağırlığına ayrılırlar.
:::

::: example ex:wchf-tensor-adjoint (Düzeltmeli bir çarpım)
$\lambda = (1, 1)$ ve $\mu = (1, 0)$ olsun. $L(1, 1)$'in ağırlıkları, birer kez $\pm(2, -1)$, $\pm(-1, 2)$, $\pm(1, 1)$ olan altı kök ve iki kez $0$'dır. Bunları $\mu + \rho = (2, 1)$'e ekleriz.

- $(1, 1)$ ve $(-1, 2)$ kökleri $(3, 2)$ ve $(1, 3)$ kesin baskın noktalarını, yani $L(2, 1)$ ve $L(0, 2)$'yi verir.
- $(2, -1)$, $(-2, 1)$ ve $(-1, -1)$ kökleri, aynaların üzerinde bulunan $(4, 0)$, $(0, 2)$ ve $(1, 0)$'ı verir.
- $0$ ağırlığı iki kez $(2, 1)$'i, yani iki kez $L(1, 0)$'ı verir.
- $(1, -2)$ kökü $(3, -1)$'i verir. $s_2$ yansıması onu $(2, 1)$'e götürür. Demek ki $L(1, 0)$'ın sayısına $-1$ ekler.

Demek ki $L(1, 1) \otimes L(1, 0) \cong L(2, 1) \oplus L(0, 2) \oplus L(1, 0)$ ve $8 \cdot 3 = 15 + 6 + 3$'tür.
:::

`examples/A9/characters` içindeki `Decompose` fonksiyonu @eq:wchf-decompose eşitliğini kullanır. Örneğin $\mathfrak{sl}_3$ için $L(1, 1) \otimes L(1, 1) \cong L(2, 2) \oplus L(3, 0) \oplus L(0, 3) \oplus 2L(1, 1) \oplus L(0, 0)$ verir; burada $2L(1, 1)$ iki kopya demektir. $G_2$ için, $49 = 27 + 14 + 7 + 1$ olmak üzere, $L(1, 0) \otimes L(1, 0) \cong L(2, 0) \oplus L(0, 1) \oplus L(1, 0) \oplus L(0, 0)$ verir.

::: check chk:wchf-tensor
1. $\mathfrak{sl}_3$ için $L(2, 0) \otimes L(1, 0)$'ı, $L(1, 0)$'ın ağırlıklarıyla ayrıştırın.
2. $\lambda, \mu \in \Lambda^+$ olsun. $L(\lambda + \mu)$, $L(\lambda) \otimes L(\mu)$'de kaç kez geçer?
:::
