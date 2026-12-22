---
title: Özet
source: content/A1-linear-algebra/06-linear-maps/summary.md
source_hash: "f9ab2da5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $T \colon V \to W$ doğrusal dönüşümü toplamları ve katları korur. $\mathbf{0}$ vektörünü $\mathbf{0}$ vektörüne, her doğrusal bileşimi de görüntülerin aynı bileşimine gönderir. Matrisler, türev, integral, değerlendirme, devrik, iz ve dizilerin kaydırmaları doğrusal dönüşümdür.
- Bir doğrusal dönüşüm bir tabandaki değerleriyle belirlenir ve bu değerler serbestçe seçilebilir (@prop:map-from-basis).
- $\ker T$ çekirdeği ve $\operatorname{im} T$ görüntüsü alt uzaydır. Dönüşüm ancak ve ancak $\ker T = \{\mathbf{0}\}$ ise birebirdir. $T\mathbf{v} = \mathbf{w}$ denkleminin çözümleri, bir çözümle çekirdeğin toplamıdır.
- Rank-sıfırlık teoremi: sonlu boyutlu $V$ için $\dim V = \dim \ker T + \dim \operatorname{im} T$. Birebir bir dönüşüm boyutu düşüremez, örten bir dönüşüm boyutu artıramaz ve boyutları sonlu ve eşit olan uzaylar arasında birebir olmak ile örten olmak aynı şeydir.
- $\mathbb{R}^n$ uzayından $\mathbb{R}^m$ uzayına her doğrusal dönüşüm, sütunları $T\mathbf{e}_j$ olan bir matristir. $\mathcal{B}$ ve $\mathcal{C}$ tabanlarında $[T]_{\mathcal{C}\mathcal{B}}$ matrisinin sütunları $[T\mathbf{v}_j]_{\mathcal{C}}$ olur ve $[T\mathbf{v}]_{\mathcal{C}} = [T]_{\mathcal{C}\mathcal{B}}[\mathbf{v}]_{\mathcal{B}}$ eşitliği geçerlidir. Bir bileşkenin matrisi, matrislerin çarpımıdır.
- Taban değiştirme matrisi $P$'nin sütunları, eski koordinatlarda yazılmış yeni taban vektörleridir. Yeni koordinatları eskilere çevirir ve bir operatörün yeni tabandaki matrisi $P^{-1}AP$ olur.
- Bir operatörün farklı tabanlardaki matrisleri benzerdir. Benzer matrislerin izi ve rankı aynıdır, ama iz ve rankın eşit olması matrisleri benzer yapmaz.
- İzomorfizma, birebir örten bir doğrusal dönüşümdür ve tersi doğrusaldır. Sonlu boyutlu iki uzay ancak ve ancak boyutları aynıysa izomorftur.
- Bir kare $A$ matrisi için yedi önerme aynı özelliktir: $A$ tersinirdir, $A\mathbf{x} = \mathbf{0}$ denkleminin tek çözümü $\mathbf{0}$'dır, sütunlar doğrusal bağımsızdır, sütunlar uzayı gerer, rank tamdır, indirgenmiş biçim $I$'dır ve $A$ elemanter matrislerin çarpımıdır.
- Homojen koordinatlar son eleman olarak 1 ekler. Ötelemeler, herhangi bir nokta etrafındaki dönmeler ve bir kameranın perspektifi o zaman matris olur ve adımların bütün zinciri tek bir çarpım olur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ker T$ | bir doğrusal dönüşümün çekirdeği, dönüşümün 0'a gönderdiği vektörler | @sec:kernel-and-image |
| $\operatorname{im} T$ | bir doğrusal dönüşümün görüntüsü, dönüşümün ulaştığı $T\mathbf{v}$ vektörleri | @sec:kernel-and-image |
| $[T]_{\mathcal{C}\mathcal{B}}$ | $T$ dönüşümünün, tanım kümesinin $\mathcal{B}$ tabanında ve değer kümesinin $\mathcal{C}$ tabanında matrisi | @sec:matrix-of-a-map |
| $V \cong W$ | $V$ ve $W$ vektör uzayları izomorftur | @sec:isomorphisms |
