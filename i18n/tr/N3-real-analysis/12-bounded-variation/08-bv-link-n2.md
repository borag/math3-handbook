---
title: "Bağlantı: değişim olarak yay uzunluğu"
source: content/N3-real-analysis/12-bounded-variation/08-bv-link-n2.md
source_hash: "ac9a36ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, toplam değişimi N2'deki eğrilerin yay uzunluğuyla karşılaştırır. Sonraki bölümler ona dayanmaz.

## Yay uzunluğu ve değişim {#sec:bv-arc-length link=N2}

N2, bir $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ eğrisinin [[arc-length]] değerini, içine çizilen çokgenlerin $\ell(\boldsymbol{\gamma}, P) = \sum_i \lVert \boldsymbol{\gamma}(x_i) - \boldsymbol{\gamma}(x_{i-1}) \rVert$ uzunluklarının supremumu olarak tanımlar. Bu supremum sonluysa eğriye [[rectifiable-curve]] der (@def:arc-length, @eq:cur-polygon-length, @fig:cur-inscribed-polygons). $n = 1$ için bir çokgenin uzunluğu @eq:bv-variation-sum ile verilen toplamdır. Bu yüzden gerçek değerli bir fonksiyonun yay uzunluğu, onun toplam değişimidir. $\mathbb{R}^n$ içinde bir kenarın uzunluğu, bir koordinatın en büyük değişimi ile koordinat değişimlerinin toplamı arasında kalır (@fig:bv-arc-length):
$$ \max_j |\Delta \gamma_{j, i}| \le \lVert \Delta \boldsymbol{\gamma}_i \rVert \le \sum_{j = 1}^{n} |\Delta \gamma_{j, i}| . $$
$i$ üzerinden toplayın ve $P$ üzerinden supremum alın. Bu şunu verir:
$$ \max_j V_a^b(\gamma_j) \le L(\boldsymbol{\gamma}) \le \sum_{j = 1}^{n} V_a^b(\gamma_j) . $$ {#eq:bv-arc-length}
Demek ki bir eğri, ancak ve ancak her koordinatı sınırlı değişimliyse doğrultulabilirdir.

::: figure fig:bv-arc-length {fig=n3-bv-arc-length width=0.8}
Düzlemde, içine bir çokgen çizilmiş bir eğri. Çokgenin bir kenarı, yatay değişimi $|\Delta \gamma_1|$ ve dikey değişimi $|\Delta \gamma_2|$ ile birlikte çizilmiştir. Kenar, bu iki değişimin her birinden en az onun kadar uzundur ve toplamlarından uzun değildir.
:::

N2'deki yay uzunluğu sonuçları, bu bölümdeki sonuçların eğriler için yazılmış hâlidir. Uzunluğun toplamsallığı (@prop:cur-length-additive), @prop:bv-additive ile aynıdır. Bir $C^1$ eğrisi için hızın integrali (@thm:arc-length-integral), @eq:bv-variation-integral eşitliğine karşılık gelir; bu eşitlik teoremin $n = 1$ durumudur. $t \mapsto L(\boldsymbol{\gamma}|_{[a, t]})$ yay uzunluğu fonksiyonu, @def:bv-variation-function içindeki değişim fonksiyonudur. @prop:bv-variation-continuous önermesindeki gibi, bu fonksiyon $\boldsymbol{\gamma}$'nın sürekli olduğu yerde süreklidir.

Bir $f$ fonksiyonunun grafiği, $t \mapsto (t, f(t))$ eğrisidir. Birinci koordinatı artandır. Bu yüzden @eq:bv-arc-length gereğince grafiğin uzunluğu, ancak ve ancak $f$ sınırlı değişimliyse sonludur. @ex:bv-xsin içindeki $x \sin(1/x)$ fonksiyonunun $[0, 1]$ üzerindeki grafiği, uzunluğu sonsuz olan sürekli bir eğridir.
