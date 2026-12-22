---
title: "Rastgele çizgelerde ve küme ailelerinde kullanımlar"
source: content/D4-probabilistic-method/08-correlation-inequalities/05-corr-random-graphs.md
source_hash: "eee3b53b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölümün başındaki sorunun artık bir yanıtı vardır. $Q$ ve $R$, $[n]$ üzerindeki çizgelerin artan özellikleri ve $\mathbb{P}_p(R) > 0$ olsun. İkisi de ayrıt kümelerinden oluşan yukarı kümelerdir ve $G(n, p)$ bir çarpım ölçüsüdür, dolayısıyla @thm:corr-harris şunu verir:
$$ \mathbb{P}_p(Q \mid R) = \frac{\mathbb{P}_p(Q \cap R)}{\mathbb{P}_p(R)} \ge \mathbb{P}_p(Q) . $$
Çizgenin bağlantılı olduğunu bilmek, @ex:corr-g6 örneğinin $n = 6$ için bulduğu gibi, her $n$ ve her $p > 0$ için bir üçgeni en az eskisi kadar olası kılar.

## Azalan özellikler

Üçgen içermemek ve [[planar-graph|düzlemsel]] olmak (@def:plane-graph) azalan özelliklerdir: bir ayrıtı çıkarmak düzlemsel bir çizimi düzlemsel bırakır ve üçgen oluşturmaz. İki aşağı küme için @thm:corr-harris gereğince, çizgenin hem üçgensiz hem düzlemsel olması olasılığı en az $\mathbb{P}_p(\text{üçgen yok}) \, \mathbb{P}_p(\text{düzlemsel})$'dir. @ex:corr-no-triangle örneğindeki gibi, $\binom{n}{3}$ üçgen olayı için @cor:corr-harris-product ile sağ taraf en az $(1 - p^3)^{\binom{n}{3}} \, \mathbb{P}_p(\text{düzlemsel})$'dir.

## Kesişen aileler

$[n]$'nin alt kümelerinden oluşan bir $\mathcal{A}$ ailesi, $S = T$ de olabilmek üzere bütün $S, T \in \mathcal{A}$ için $S \cap T \ne \emptyset$ olduğunda *kesişendir*; dolayısıyla $\emptyset \notin \mathcal{A}$'dır. $1$ noktasını içeren kümelerin ailesi, $2^{n-1}$ kümeli, kesişen bir ailedir. Kesişen bir aile bir kümeyi ve onun tümleyenini birlikte içeremez, dolayısıyla kesişen bir ailede en çok $2^{n-1}$ küme vardır. $k$ kesişen ailenin birleşimi ne kadar büyük olabilir?

::: proposition prop:corr-kleitman-union (Kesişen aileler için Kleitman sınırı)
$n \ge 1$ ve $k \ge 1$ olsun ve $\mathcal{A}_1, \dots, \mathcal{A}_k$, $[n]$'nin alt kümelerinden oluşan kesişen aileler olsun. O zaman
$$ \Big| \bigcup_{i=1}^{k} \mathcal{A}_i \Big| \le 2^n - 2^{n-k} . $$ {#eq:corr-kleitman-union}
:::

::: proof
Plan: her aileyi maksimal bir kesişen aileye genişletmek, böyle bir ailenin $2^{n-1}$ kümeli bir yukarı küme olduğunu göstermek ve @cor:corr-harris-product sonucunu tümleyenlere uygulamak.

$\mathcal{M}$ maksimal bir kesişen aile olsun: ona hiçbir küme eklenemez. $[n]$ boş olmayan her kümeyle kesiştiğinden $\mathcal{M}$ boş değildir. $\mathcal{M}$ bir yukarı kümedir. $S \in \mathcal{M}$ ve $S \subseteq T$ ise $T$, $S$'nin kesiştiği her kümeyle kesişir ve $T \ne \emptyset$'dir, dolayısıyla $\mathcal{M} \cup \{T\}$ kesişendir ve $T \in \mathcal{M}$ olur. $\mathcal{M}$, her $\{S, [n] \setminus S\}$ çiftinden tam olarak bir küme içerir. Ayrık olduklarından ikisini birden içeremez. $S \notin \mathcal{M}$ ise ya $S = \emptyset$'dir ya da $S$ ile kesişmeyen bir $A \in \mathcal{M}$ vardır. Birinci durumda $[n] \setminus S = [n] \in \mathcal{M}$'dir. İkincisinde $A \subseteq [n] \setminus S$'dir ve $\mathcal{M}$ bir yukarı küme olduğundan $[n] \setminus S \in \mathcal{M}$ olur. $n \ge 1$ olduğundan $2^n$ küme böyle $2^{n-1}$ çift oluşturur, dolayısıyla $|\mathcal{M}| = 2^{n-1}$.

Her $\mathcal{A}_i$ maksimal bir $\mathcal{M}_i$ kesişen ailesinin içindedir ve aileleri genişletmek birleşimi yalnızca genişletebilir. $\mathcal{M}_i^c = \mathcal{P}([n]) \setminus \mathcal{M}_i$ tümleyenleri, her biri $2^{n-1}$ kümeli aşağı kümelerdir. Düzgün ölçü için @cor:corr-harris-product gereğince
$$ \frac{1}{2^n} \Big| \bigcap_{i=1}^{k} \mathcal{M}_i^c \Big| \ge \Big( \frac{1}{2} \Big)^k . $$
$\mathcal{M}_i$'lerin birleşimi bu kesişimin tümleyenidir, dolayısıyla en çok $2^n - 2^{n-k}$ kümesi vardır.
:::

::: lean prop:corr-kleitman-union
:::

$k \le n$ için sınır keskindir: $i = 1, \dots, k$ için $\{S : i \in S\}$ ailelerinin birleşimi, $[k]$ ile kesişen kümelerin ailesidir ve $2^n - 2^{n-k}$ kümesi vardır. $k > n$ için sınır bir tam sayı değildir ve @exr:corr-kleitman-sharp gerçek maksimumu bulur.

## Varsayımlar sağlanmadığında

Pozitif korelasyon, ölçü üzerinde bir varsayım gerektirir. İki ayrıtlı en küçük düzgün rastgele çizge, pozitif korelasyonun nasıl bozulduğunu gösterir.

::: example ex:corr-counterexample (Log-süpermodüler olmayan bir ölçü)
Taban kümesi, bir üçgenin $1, 2, 3$ ayrıtları olsun ve $\mu$, iki ayrıtlı üç çizge üzerinde düzgün olsun: $\mu(\{1, 2\}) = \mu(\{1, 3\}) = \mu(\{2, 3\}) = 1/3$ ve öteki kümeler için $\mu(S) = 0$. Bu, $G(3, 2)$'dir (@fig:corr-counterexample). $\mathcal{A} = \{S : 1 \in S\}$ ve $\mathcal{B} = \{S : 2 \in S\}$ olayları artandır ve $\mu(\mathcal{A}) = \mu(\mathcal{B}) = 2/3$'tür. Ama $\mu(\mathcal{A} \cap \mathcal{B}) = \mu(\{1, 2\}) = 1/3 < 4/9$. Ölçü log-süpermodüler değildir: $S = \{1, 2\}$ ve $T = \{1, 3\}$ için $\mu(S) \, \mu(T) = 1/9$'dur, ama $\mu(S \cup T) \, \mu(S \cap T) = 0$'dır.
:::

::: figure fig:corr-counterexample {fig=d4-corr-counterexample width=1}
(a) @ex:corr-counterexample örneğindeki ölçünün, üç ayrıtın alt kümelerinin küpü üzerindeki ağırlıkları: $12$, $13$ ve $23$ üzerinde $1/3$, başka yerde $0$. (b) İki ayrıtlı üç çizge; her birinin eksik ayrıtı kesikli çizilmiştir. Üç çizgenin ikisi $1$ ayrıtını, ikisi $2$ ayrıtını içerir, ama yalnızca biri ikisini de içerir: $1/3 < (2/3)^2$.
:::

Paketin testi @ex:corr-counterexample örneğindeki $1/3 - 4/9 = -1/9$ farkını hesaplar ve ölçünün @eq:corr-lsm eşitsizliğini sağlamadığını kontrol eder. Her ayrıtın olasılığı $2/3$'tür, ama ayrıtların sayısı sabittir ve negatif korelasyonu bu yaratır.

::: check chk:corr-random-graphs
1. “$G(n, p)$ bağlantılıdır” ve “$G(n, p)$ düzlemseldir” olayları pozitif mi, negatif mi korelasyonludur?
2. $[4]$'ün en az $3$ elemanlı alt kümelerinin ailesinin kesişen olduğunu gösterin. Bu aile maksimal midir?
3. @ex:corr-counterexample örneğindeki ölçüyü, $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ ve $[3]$'ün her birine $1/4$ ağırlığını verecek biçimde değiştirin. $S = \{1, 2\}$, $T = \{1, 3\}$ çifti @eq:corr-lsm eşitsizliğini yine bozar mı?
:::
