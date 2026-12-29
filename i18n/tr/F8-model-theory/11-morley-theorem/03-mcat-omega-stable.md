---
title: "Bir sayılamaz büyüklükte kategorik"
source: content/F8-model-theory/11-morley-theorem/03-mcat-omega-stable.md
source_hash: "aff0e779"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Planın birinci adımı, sayılamaz büyüklükleri aynı olan iki modeli karşılaştırır. Son kısım gereğince bunlardan birinin az tipi vardır. $T$ ω-kararlı değilse öbürünün çok tipi vardır.

::: theorem thm:mcat-omega-stable (Kategorik ise ω-kararlıdır)
$T$, sayılabilir bir dilde sonsuz modelleri olan tam bir teori olsun. $T$ en az bir sayılamaz $\kappa$ kardinali için $\kappa$-kategorik ise $T$ ω-kararlıdır.
:::

::: proof
$T$'nin ω-kararlı olmadığını varsayalım. @def:morr-omega-stable gereğince $T$'nin bir $\mathfrak{M}$ modeli ve $S_1(A)$ sayılamaz olacak biçimde sayılabilir bir $A \subseteq M$ kümesi vardır. $\xi < \omega_1$ için $\aleph_1$ tane farklı $p_\xi \in S_1(A)$ tipi seçin.

*Çok tipi olan bir model.* @prop:mtyp-realize önermesinin 2. maddesi gereğince $\mathfrak{M}$'nin bir elemanter genişlemesi, her $\xi < \omega_1$ için $p_\xi$'nin bir $c_\xi$ gerçekleyenini içerir. Bunun, büyüklüğü en az $\kappa$ olan bir elemanter genişlemesi vardır (@thm:lsk-upward). Bu genişlemede $A \cup \{c_\xi : \xi < \omega_1\}$ kümesinin büyüklüğü $\aleph_1 \leq \kappa$'dır. @thm:mstr-downward gereğince bu küme, büyüklüğü tam olarak $\kappa$ olan bir $\mathfrak{N}_1$ elemanter alt yapısının içindedir. Tipler değişmez (@rem:mtyp-extension-types), dolayısıyla $N_1$'in elemanlarının sayılabilir $A$ kümesi üzerinde en az $\aleph_1$ farklı tipi vardır.

*Az tipi olan bir model.* $\kappa$ kardinali bir iyi sıralamadır. @thm:mcat-ehrenfeucht-mostowski gereğince $T$'nin $\kappa$ üzerinde bir $\mathfrak{N}_2$ Ehrenfeucht-Mostowski modeli vardır ve $\lvert N_2 \rvert = \kappa$ olur. @thm:mcat-few-types gereğince $N_2$'nin elemanlarının, $N_2$'nin her sayılabilir alt kümesi üzerinde yalnızca sayılabilir sayıda farklı tipi vardır.

*İzomorf değildirler.* Bir $h \colon \mathfrak{N}_1 \to \mathfrak{N}_2$ izomorfizması $A$'yı sayılabilir bir $h(A)$ kümesine götürür. $A$ üzerindeki tipleri farklı olan elemanlar, $h(A)$ üzerindeki tipleri farklı olan elemanlara gider. Demek ki $N_2$, $h(A)$ üzerinde $\aleph_1$ tip içerirdi. Bu yanlıştır, dolayısıyla $T$'nin $\kappa$ büyüklüğünde izomorf olmayan iki modeli vardır.
:::

İspat $\kappa$'nın sayılamaz olduğunu bir noktada kullanır: $c_\xi$ gerçekleyenlerinin kümesi $\kappa$ büyüklüğünde bir modele sığmalıdır. $\kappa = \aleph_0$ için ifade yanlıştır. Yoğun sıralamaların teorisi $\aleph_0$-kategoriktir ve ω-kararlı değildir.

::: example ex:mcat-not-stable (Tipleri çok fazla olan iki teori)

1. *Yoğun sıralamalar.* $\mathbb{Q}$ üzerinde $2^{\aleph_0}$ tip vardır (@ex:morr-stable-examples). Demek ki $\operatorname{DLO}$ hiçbir sayılamaz $\kappa$ için $\kappa$-kategorik değildir. Bu, @fig:mcat-opening tablosunun son satırıyla uyuşur ve bu kez elle iki sıralama kurmak gerekmedi.
2. *$(\mathbb{Z}, +)$ grubu.* Asal sayıların bir $P$ kümesi için, $p \in P$ olan $\exists y \, (x = p y)$ formüllerini ve $p \notin P$ asalları için $\neg \exists y \, (x = p y)$ formüllerini alın. Burada $p y$, $p$ terimli $y + \dots + y$ toplamıdır. Bunlardan herhangi sonlu sayıda tanesinin $\mathbb{Z}$ içinde ortak bir çözümü vardır: geçen sonlu sayıda $p \in P$'nin çarpımı. Demek ki her $P$ için $S_1(\emptyset)$ içinde bu formülleri içeren bir tip vardır ve $\lvert S_1(\emptyset) \rvert = 2^{\aleph_0}$ olur. Dolayısıyla $\operatorname{Th}(\mathbb{Z}, +)$ hiçbir sayılamaz $\kappa$ için $\kappa$-kategorik değildir.
:::

Teoremin karşıtı yanlıştır. Sıradaki teori ω-kararlıdır ve tablodaki sayılamaz değerleri $1$'den büyüktür.

::: example ex:mcat-two-classes (İki sonsuz sınıf)
$T$, ikisi de sonsuz olan tam olarak iki sınıflı bir $E$ denklik bağıntısının teorisi olsun. $A$ bir modelin sayılabilir bir alt kümesi, $\mathfrak{N}$ de $S_1(A)$ içindeki bütün tipleri gerçekleyen bir elemanter genişleme olsun (@prop:mtyp-realize). $c, c' \in N \setminus A$ aynı sınıfta olsun. $c$ ile $c'$'nün transpozisyonu, $\mathfrak{N}$'nin $A$'nın her elemanını sabit bırakan bir otomorfizmasıdır, dolayısıyla $c$ ile $c'$'nün $A$ üzerindeki tipleri aynıdır. Dolayısıyla $\lvert S_1(A) \rvert \leq \lvert A \rvert + 2$ olur ve $T$ ω-kararlıdır. Ama $T$'nin, @ex:mcat-size-table örneğinin betimlediği, $\aleph_1$ büyüklüğünde iki modeli vardır.
:::

Bu örnekte bir sınıf büyürken öbür sınıf sayılabilir kalabilir. Kısım 11.5 ve 11.6 bunu genel olarak inceler. Önce ω-kararlı bir teorinin bize ne verdiğini toplayalım.

**Şimdi elimizde olanlar.** $T$ ω-kararlı olsun. @thm:morr-totally-transcendental gereğince parametreli her formülün Morley rankı bir ordinaldir ve $T$ her sonsuz $\kappa$ için $\kappa$-kararlıdır. Demek ki $\kappa$ büyüklüğünde bir küme üzerinde en çok $\kappa$ tip vardır.

::: check chk:mcat-omega-stable

1. İspat neden $S_1(A)$ içindeki tiplerin hepsini değil de tam olarak $\aleph_1$ tanesini alır?
2. $(\mathbb{N}, +, \cdot)$'nın teorisi herhangi bir sayılamaz büyüklükte kategorik midir?
3. İki sonsuz sınıfın teorisi ω-kararlıdır. Planın hangi adımı onun için bozulmak zorundadır?
:::
