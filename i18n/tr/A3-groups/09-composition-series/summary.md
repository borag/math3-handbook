---
title: Özet
source: content/A3-groups/09-composition-series/summary.md
source_hash: "e1a26dfd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $G$ grubunun alt normal serisi, her $G_{i+1}$, $G_i$ içinde normal olmak üzere $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\}$ zinciridir (@def:jh-subnormal-series). Serinin çarpanları $G_i/G_{i+1}$ bölüm gruplarıdır (@def:jh-factors) ve sonlu bir grup için $|G|$, bunların mertebelerinin çarpımıdır.
- Bileşim serisi, bütün çarpanları basit olan bir alt normal seridir. Bu çarpanlara bileşim çarpanları denir (@def:jh-composition-series). $G$ grubunun bir $N$ normal alt grubunun $G/N$ bölüm grubu, ancak ve ancak $N$ maksimal bir normal alt grup olduğunda basittir (@lem:jh-maximal-simple). Her sonlu grubun bir bileşim serisi vardır (@prop:jh-existence) ve @alg:jh-maximal-normal bunu bulur.
- İki seri, çarpanları sıra ve izomorfizma farkıyla aynı olduğunda denktir (@def:jh-equivalent-series). Jordan-Hölder teoremi, sonlu bir grubun herhangi iki bileşim serisinin denk olduğunu söyler (@thm:jh-jordan-holder). $\mathbb{Z}/n$ için bu teorem, asal çarpanlara tek türlü ayrılmayı verir (@cor:jh-fta).
- Zassenhaus lemması dört alt grubu karşılaştırır (@lem:jh-zassenhaus). Bu lemmayla, bir grubun herhangi iki alt normal serisinin denk inceltmeleri vardır (@thm:jh-schreier). Böylece Jordan-Hölder teoremi, bileşim serisi olan her grupta geçerlidir (@cor:jh-any-group) ve $\mathbb{Z}$'nin bileşim serisi yoktur (@prop:jh-z-no-series).
- $G$ grubunun bileşim çarpanları, bir $N$ normal alt grubunun bileşim çarpanları ile $G/N$ bölüm grubunun bileşim çarpanlarının birleşimidir (@prop:jh-normal-factors). $G \times H$ grubunun bileşim çarpanları da $G$ ile $H$ gruplarının bileşim çarpanlarıdır (@cor:jh-product-factors). Mertebesi $p^n$ olan bir grubun $\mathbb{Z}/p$ biçiminde $n$ çarpanı vardır (@prop:jh-p-group-series). $n \geq 5$ için $S_n$ grubunun çarpanları $\mathbb{Z}/2$ ve $A_n$'dir.
- Farklı grupların bileşim çarpanları aynı olabilir. Sonlu basit gruplar bütün sonlu grupların yapı taşlarıdır ve sınıflandırma onları listeler.
