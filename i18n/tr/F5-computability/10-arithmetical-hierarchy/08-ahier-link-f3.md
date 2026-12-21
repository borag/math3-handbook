---
title: "Bağlantı: ordinaller boyunca sıçramalar"
source: content/F5-computability/10-arithmetical-hierarchy/08-ahier-link-f3.md
source_hash: "7c13e52f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\emptyset, \emptyset', \emptyset'', \dots$ sıçramaları, sonlu düzeylerin ötesinde, F3'ün ordinalleri boyunca sürer. Bu cildin sonraki bölümleri bu kısma bağlı değildir.

## Aritmetik kümelerin ötesinde {#sec:ahier-link-ordinals link=F3}

Sonlu sıçramaları tek bir kümede toplayın:
$$ \emptyset^{(\omega)} = \{ \pi(n, x) : x \in \emptyset^{(n)} \} . $$
$x \mapsto \pi(n, x)$ fonksiyonu $\emptyset^{(n)}$ kümesini ona indirgediği için $\emptyset^{(\omega)}$ aritmetik değildir (@thm:ahier-proper, @thm:ahier-closure). Onun sıçraması $\emptyset^{(\omega + 1)}$ kümesidir ve bir ordinalle indislenir (@def:wo-ordinal). Devam etmek için bir programın daha büyük ordinaller için adlara ihtiyacı vardır.

Hesaplanabilir bir iyi sıralama, alanı ve bağıntısı karar verilebilir olan bir iyi sıralamadır (@def:wo-well-order). $\mathbb{N} \times \mathbb{N}$ üzerindeki sözlük sıralaması, @prop:wo-lex-product gereğince bir iyi sıralamadır ve sıra tipi (@def:wo-order-type) $\omega^2$'dir: $(0, b)$ ikilileri $\omega$'nın bir kopyasını oluşturur, sonra $(1, b)$ ikilileri gelir ve böyle sürer. Eşleme fonksiyonu (@alg:rgm-pair) aracılığıyla bu sıralama hesaplanabilirdir (@fig:ahier-ordinals).

::: figure fig:ahier-ordinals {fig=f5-ahier-ordinals width=1.0}
$\mathbb{N} \times \mathbb{N}$ üzerindeki sözlük sıralaması. Her sütun $\omega$'nın bir kopyasıdır ve sütunlar birbirini izler, bu yüzden tip $\omega^2$'dir. Her nokta $\pi(a, b)$ koduyla etiketlenmiştir.
:::

Hesaplanabilir bir iyi sıralama boyunca sıçrama yinelenir, limit adımlarında yukarıdaki gibi bir toplam alınır. Kleene'nin $\mathcal{O}$ kümesi bu tür sıralamaların ordinallerini adlandırır [@kleene1938] ve özyineleme teoremi (@thm:cenum-recursion) bir ad boyunca sıçramayı tanımlar. Böyle yinelenmiş sıçramalara göre hesaplanabilen kümeler hiperaritmetik kümelerdir. Kleene bunların, niceleyicileri kümeler üzerinde de dolaşan analitik hiyerarşinin $\Delta^1_1$ kümeleri olduğunu ispatladı [@kleene1955]. F13, teorileri hesaplanabilir ordinallerle ölçer.

::: check chk:ahier-link-ordinals
1. $\emptyset^{(\omega)}$ kümesi, bir $n$ için $\emptyset^{(n)}$ kümesine göre hesaplanabilir mi?
2. @fig:ahier-ordinals içindeki sıralamada, tüm $(0, b)$ ikililerinin üstündeki en küçük eleman hangi ikilidir?
3. $\mathbb{N}$ üzerinde $\omega + 1$ tipinde hesaplanabilir bir iyi sıralama verin.
:::
