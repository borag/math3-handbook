---
title: "Bağlantı: çözülebilir gruplar"
source: content/D14-computational-complexity/06-circuits/10-ckts-link-solvable.md
source_hash: "db859aa9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım A3 Gruplar cildinin okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Neden beş nokta {#sec:ckts-link-five-points link=A3}

Barrington'ın kuruluşu beş noktanın permütasyonlarıyla işler. Dört nokta yeter miydi? İspat, $e$'yi içermeyen ve her $\sigma$ elemanı $X$'in iki elemanının bir komütatörü olan bir $X$ permütasyon kümesi ister. 5-devirler böyle bir kümedir.

::: proposition prop:ckts-solvable (Çözülebilir bir grupta böyle bir küme yoktur) {lean="none: a short argument with the derived series; Mathlib has IsSolvable"}
$G$ çözülebilir bir grup olsun (@def:solv-solvable). Her $\sigma \in X$ elemanı, $p, q \in X$ olmak üzere $p \, q \, p^{-1} q^{-1}$ biçiminde olacak şekilde boş olmayan bir $X \subseteq G \setminus \{e\}$ kümesi yoktur.
:::

::: proof
$G = G^{(0)} \supseteq G^{(1)} \supseteq \cdots$ türetilmiş seri olsun (@def:solv-derived-series). $X$, her elemanı $X$'in iki elemanının bir komütatörü olan bir küme olsun. $i$ üzerinden tümevarımla $X \subseteq G^{(i)}$ olduğunu gösteririz. Bu, $i = 0$ için açıktır. $X \subseteq G^{(i)}$ ise her $\sigma \in X$, $G^{(i)}$'nin iki elemanının bir komütatörüdür, dolayısıyla $G^{(i+1)}$ içindedir. $G$ çözülebilir olduğundan en az bir $m$ için $G^{(m)} = \{e\}$ olur (@prop:solv-derived-criterion). Demek ki $X \subseteq \{e\}$ olur ve $X$, $e$'yi içermiyorsa boştur.
:::

En çok dört nokta üzerindeki bütün permütasyon grupları çözülebilirdir (@thm:solv-sn), dolayısıyla kuruluş beş nokta ister. Öbür yönde, $S_5$ çözülebilir değildir. Türetilmiş serisi, her elemanı komütatörlerin bir çarpımı olan basit bir grupta, $A_5$'te (@thm:alt-a5-simple) durur. A3, permütasyonları sağdan sola çarpar. Bu, $p \, q \, p^{-1} q^{-1}$ ile $q^{-1}$ ve $p^{-1}$'in komütatörünün yerlerini değiştirir ve akıl yürütmede hiçbir şeyi değiştirmez.

Eşlenik almanın küçük bir tuzağı vardır. $S_5$'te $24$ 5-devrin hepsi eşleniktir (@thm:alt-conjugacy). $A_5$'te ise $12$'şer elemanlı iki sınıfa ayrılırlar (@ex:alt-classes-a5). Demek ki @lem:ckts-commutator içindeki $\theta$ her zaman $A_5$ içinde seçilemez. Listelerin bütün permütasyonları yine de $A_5$ içindedir.

Demek ki ispat dört durumla işleyemez. Bu yalnızca ispat hakkında bir önermedir: genişliği $4$ olan bir dallanma programı, permütasyon olmayan fonksiyonlar da kullanabilir.

::: check chk:ckts-link-solvable
1. $S_4$'ün türetilmiş serisindeki aşikâr olmayan son grup hangisidir? Orada neden hiçbir komütatör yardımcı olmaz?
2. $X$, $A_5$ içindeki bütün 3-devirlerin kümesi olsun. Her 3-devir, iki 3-devrin bir komütatörü müdür?
:::
