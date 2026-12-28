---
title: Yaklaşımın zorluğu
source: content/D14-computational-complexity/12-hardness-of-approximation/index.md
source_hash: "138d8456"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir şirket, mağazaları için $1000$ yerden $30$'unu seçmek zorunda. En iyi seçimi bulmak $\mathrm{NP}$-zordur. Şirketin en iyisine ihtiyacı yok: biri söz verebilirse, en iyi değerin $\%99$'una ulaşan bir seçim yeterince iyidir. Bazı $\mathrm{NP}$-zor problemler için hızlı bir algoritma böyle her sözü verebilir. Başkaları için yalnızca belirli bir sayıya kadar söz verebilir, bazıları için ise, $\mathrm{P} \neq \mathrm{NP}$ ise, hiçbir söz veremez. @fig:inap-scale üç türün hepsinden örnekler gösterir.

::: figure fig:inap-scale {fig=d14-inap-scale width=1}
Sekiz problem ve en iyi değerin ulaşılan oranı. Koyu çubuklar, bu bölümün ya da önceki bir kitabın bir algoritmasının ulaştığını gösterir. Taralı çubuklar, $\mathrm{P} \neq \mathrm{NP}$ ise, bu bölümün sonuçlarının dışladığını gösterir. Son üç problem için her sabit oran dışlanır. MAX-3SAT, her tümcesinde tam olarak üç literal olan formüller içindir ve MAX-CUT sınırı paralel ayrıtlı çizgeler içindir. Boş bir aralık, bu bölümün orada hiçbir şeyi dışlamadığı anlamına gelir.
:::

Bölüm 11'de PCP teoremi, $3$-CNF formülleri için bir aralık verdi: ya bütün tümceler sağlanabilir ya da sabit bir oran her zaman ihlal edilir. Bu bölüm bu aralığı yaklaşım algoritmaları için sınırlara çevirir ve onu çizgelere, oyunlara, küme sistemlerine ve kesimlere taşır. Her sınır için öbür yandan bir algoritma da ararız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yaklaşım oranlarını ve şemalarını tanımlamak ve sırt çantası problemi için bir şema vermek;
- bir aralığı, bir oranın olanaksız olduğunun ispatına çevirmek ve aralıkları indirgemelerle taşımak;
- $\mathrm{P} \neq \mathrm{NP}$ ise bağımsız küme, köşe örtüsü ve MAX-CUT problemlerinin şeması olmadığını ispatlamak;
- bir genişletici üzerindeki yürüyüşlerle, klikler için aralığı köşe sayısının bir kuvvetine genişletmek;
- etiket örtüsünü kullanarak küme örtüsü için her sabit oranı dışlamak;
- Håstad teoreminden $\frac78$, $\frac76$ ve $\frac{16}{17}$ oranlarını elde etmek;
- yarı tanımlı bir programın vektörlerini rastgele bir düzlemle yuvarlamak ve $0.878$ oranını hesaplamak;
- tek çözümlü oyunlar sanısını ifade etmek ve ondan ne çıktığını söylemek.

## Ön koşullar

@cor:pcpg-max-three-sat içindeki aralık ve onun için Bölüm 11'in sonuçları gerekir, ama ispatları gerekmez. Bölüm 5'ten genişleticiler gerekir: @cor:bppr-expander-every-size, @cor:bppr-edge-expansion ve @sec:bppr-walks kısmındaki özdeğerler. D12 Algoritmalar cildinden indirgemeler (@def:npc-reduction), sırt çantası tablosu (@thm:dyp-knapsack) ve küme örtüsü için açgözlü kural (@sec:grd-failures) gerekir. Doğrusal cebirden Rayleigh oranı (@thm:rayleigh), olasılıktan Markov eşitsizliği (@thm:markov-inequality) ve normal dağılım (@thm:normal-density-integrates) gerekir.
