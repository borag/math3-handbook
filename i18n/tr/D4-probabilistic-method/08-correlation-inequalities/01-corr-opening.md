---
title: "Artan olaylar birbirine yardım eder mi?"
source: content/D4-probabilistic-method/08-correlation-inequalities/01-corr-opening.md
source_hash: "e175b9eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük durumla başlayın. $G(3, p)$'de $12$, $13$ ve $23$ ikililerinin her biri, birbirinden bağımsız olarak $p$ olasılıkla ayrıttır. $C$ çizgenin bağlantılı olması, $E$ ise $12$'nin bir ayrıt olması olayı olsun. Çizge, en az iki ayrıtı olduğunda bağlantılıdır, dolayısıyla
$$ \mathbb{P}_p(C) = 3p^2(1 - p) + p^3 = 3p^2 - 2p^3 . $$
$C \cap E$ olayı $12$ ayrıtını ve öteki ikisinden en az birini ister, dolayısıyla $\mathbb{P}_p(C \cap E) = p\big(1 - (1 - p)^2\big) = 2p^2 - p^3$. O zaman
$$ \mathbb{P}_p(C \cap E) - \mathbb{P}_p(C) \, \mathbb{P}_p(E) = 2p^2 - p^3 - 3p^3 + 2p^4 = 2p^2(1 - p)^2 \ge 0 . $$ {#eq:corr-g3}
Demek ki iki olay her $p$ için pozitif korelasyonludur. İki olay da ayrıt eklendiğinde doğru kalır. Bu kısım böyle olaylara bir ad verir.

## Sonlu bir kümenin alt kümeleri

$n \ge 0$ ve $[0] = \emptyset$ olmak üzere $[n] = \{1, \dots, n\}$ olsun. $\mathcal{P}([n])$ kuvvet kümesinin (@def:power-set) $2^n$ elemanı vardır ve kapsama, onun üzerinde bir kısmi sıralamadır (@def:partial-order). $\mathcal{P}([n])$'nin bir alt kümesine *aile* deriz.

Bu bölümde $\mathcal{P}([n])$ üzerinde bir *ölçü*, bir $\mu \colon \mathcal{P}([n]) \to [0, \infty)$ fonksiyonudur; bir olasılık ölçüsü, toplam kütlesi $1$ olan bir ölçüdür. Bir $\mathcal{A}$ ailesi ve bir $f$ fonksiyonu için
$$ \mu(\mathcal{A}) = \sum_{S \in \mathcal{A}} \mu(S) , \qquad \mathbb{E}[f] = \sum_{S \subseteq [n]} \mu(S) \, f(S) , $$
yazarız; burada $\mu$ ölçüsü bağlamdan bellidir. Demek ki bir olasılık ölçüsü, $[n]$'nin rastgele bir $R$ alt kümesinin dağılımıdır ve $\mu(\mathcal{A}) = \mathbb{P}(R \in \mathcal{A})$'dır.

Başlıca örnek, noktaları bağımsız olarak seçilen rastgele bir alt kümenin dağılımıdır. Her $p_i$, $[0, 1]$'de olmak üzere $p = (p_1, \dots, p_n)$ olsun ve her $i$'yi, birbirinden bağımsız olarak, $p_i$ olasılıkla $R$'ye koyun. O zaman $R = S$ olmasının olasılığı şudur:
$$ \mu_p(S) = \prod_{i \in S} p_i \prod_{i \notin S} (1 - p_i) . $$ {#eq:corr-product}
Bu, parametreleri $p_i$ olan Bernoulli dağılımları için N6'nın $\{0, 1\}^n$ üzerindeki [[product-measure|çarpım ölçüsüdür]] (@def:fub-product-measure), kümeler üzerinde okunmuş olarak. Her $p_i = 1/2$ olduğunda bu, $\mu(S) = 2^{-n}$ *düzgün ölçüsüdür* ve o zaman $\mu(\mathcal{A}) = |\mathcal{A}|/2^n$ olur. Bütün $p_i$'ler bir $p$ sayısına eşit olduğunda yine $\mu_p$ yazarız.

$G(n, p)$ rastgele çizgesi (@def:gnp-model) bu uzaydır. Taban kümesi $N = \binom{n}{2}$ köşe ikilisinin kümesidir ve bir çizge, ayrıtlarının kümesidir. Demek ki $G(n, p)$, büyüklüğü $N$ olan bir kümenin alt kümeleri üzerindeki $\mu_p$'dir ve bir çizge özelliği bir ailedir.

## Yukarı kümeler ve aşağı kümeler

::: definition def:corr-up-set (Yukarı küme ve aşağı küme)
$n \ge 0$ olsun ve $\mathcal{A}$, $[n]$'nin alt kümelerinden oluşan bir aile olsun. $S \in \mathcal{A}$ ve $S \subseteq T \subseteq [n]$ olması $T \in \mathcal{A}$ olmasını gerektiriyorsa $\mathcal{A}$'ya **yukarı küme** (up-set) denir. $S \in \mathcal{A}$ ve $T \subseteq S$ olması $T \in \mathcal{A}$ olmasını gerektiriyorsa ona **aşağı küme** (down-set) denir. Bir $f \colon \mathcal{P}([n]) \to \mathbb{R}$ fonksiyonu, $S \subseteq T$ olması $f(S) \le f(T)$ olmasını gerektirdiğinde *artan*, $S \subseteq T$ olması $f(S) \ge f(T)$ olmasını gerektirdiğinde *azalandır*.
:::

::: lean def:corr-up-set
:::

Olasılık dilinde bir yukarı küme bir *artan olay*, bir aşağı küme bir *azalan olaydır*. Bir aile ancak ve ancak göstergesi $\mathbf{1}_{\mathcal{A}}$ artan bir fonksiyonsa bir yukarı kümedir. Bir yukarı kümenin $\mathcal{P}([n]) \setminus \mathcal{A}$ tümleyeni bir aşağı kümedir, çünkü $\mathcal{A}$'nın dışındaki bir kümenin altındaki bir küme yine $\mathcal{A}$'nın dışındadır. Yukarı kümelerin birleşimleri ve kesişimleri yukarı kümedir. Bir $f$ fonksiyonu ancak ve ancak $-f$ artansa azalandır.

::: example ex:corr-upsets (Küpün yukarı kümeleri)
@fig:corr-opening, $\mathcal{P}([3])$'ü bir küp olarak çiziyor. $1$'i içeren ya da hem $2$'yi hem $3$'ü içeren kümelerin $\mathcal{U}$ ailesi bir yukarı kümedir. $\{1\}$'i ve $\{2, 3\}$'ü içeren en küçük yukarı küme, yani bu iki kümenin *ürettiği yukarı küme* odur. En çok bir elemanı olan kümelerin $\mathcal{D}$ ailesi bir aşağı kümedir. Boş aile ve $\mathcal{P}([n])$ ailesinin tamamı hem yukarı küme hem aşağı kümedir. Her $i$ için $\{S : i \in S\}$ ailesi, her $k$ için de $\{S : |S| \ge k\}$ ailesi bir yukarı kümedir.
:::

$n \ge 2$ için $\{S : |S| = 1\}$ ailesi ne yukarı küme ne de aşağı kümedir, çünkü $\{1\}$'i içerir, ama $\emptyset$'yi de $\{1, 2\}$'yi de içermez.

Çizgeler için, ayrıt kümelerinden oluşan bir yukarı küme, köşelerin yeniden adlandırılması altındaki değişmezlik dışında, Bölüm 4'ün artan bir [[monotone-graph-property|monoton çizge özelliğidir]] (@def:gnp-monotone). Bağlantılı olmak, bir üçgen içermek ve bir mükemmel eşlemesi olmak artan özelliklerdir. Üçgen içermemek, düzlemsel olmak ve kromatik sayısı en çok $3$ olmak azalan özelliklerdir. $n \ge 4$ için tam olarak bir üçgen içermek ikisi de değildir.

@fig:corr-opening içindeki yukarı küme ile aşağı küme negatif korelasyonludur: $\mu(\mathcal{U} \cap \mathcal{D}) = 1/8$, $\mu(\mathcal{U}) \, \mu(\mathcal{D}) = 5/16$'dan küçüktür.

## Bağlantılılık ve üçgenler

$\mathcal{A}$ ve $\mathcal{B}$ olayları $\mu(\mathcal{A} \cap \mathcal{B}) \ge \mu(\mathcal{A}) \, \mu(\mathcal{B})$ olduğunda *pozitif korelasyonlu*, ters yöndeki eşitsizlik geçerli olduğunda *negatif korelasyonludur*. Fonksiyonlar için $\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g]$ farkı, $f$ ile $g$'nin [[covariance|kovaryansıdır]] (@def:covariance). $0 < \mu(\mathcal{B})$ olduğunda pozitif korelasyon $\mu(\mathcal{A} \cap \mathcal{B})/\mu(\mathcal{B}) \ge \mu(\mathcal{A})$ der: $\mathcal{B}$'nin gerçekleştiğini bilmek $\mathcal{A}$'yı en az eskisi kadar olası kılar.

::: example ex:corr-g6 (G(6, p)'de bağlantılılık ve bir üçgen)
$C$, $G(6, p)$'nin bağlantılı olması, $T$ ise bir üçgen içermesi olayı olsun. Bir program $6$ etiketli köşe üzerindeki $2^{15} = 32\,768$ çizgenin hepsini dolaşır ve her $m$ ayrıt sayısı için $C$'deki, $T$'deki ve ikisindeki çizgeleri sayar. Bu sayımlarla her olasılık, @eq:gnp-polynomial eşitliğindeki gibi, $p$'nin bir polinomudur. $p = 1/2$'de $\mathbb{P}_{1/2}(C) = 1669/2048 \approx 0.815$, $\mathbb{P}_{1/2}(T) = 26\,979/32\,768 \approx 0.823$ ve $\mathbb{P}_{1/2}(C \cap T) = 23\,133/32\,768 \approx 0.706$'dır. $\mathbb{P}_{1/2}(C) \, \mathbb{P}_{1/2}(T)$ çarpımı yaklaşık $0.671$'dir, dolayısıyla fark yaklaşık $0.035$'tir. $C$ verildiğinde çizge $23\,133/26\,704 \approx 0.866$ olasılıkla bir üçgen içerir. @fig:corr-graph-events eğrileri bütün $p$'ler için çiziyor.
:::

::: figure fig:corr-graph-events {fig=d4-corr-graph-events width=1}
$G(6, p)$'nin bağlantılı olması ($C$) ve bir üçgen içermesi ($T$) olasılıkları (ince eğriler), ikisinin birlikte gerçekleşmesi olasılığı (düz eğri) ve $\mathbb{P}_p(C) \, \mathbb{P}_p(T)$ çarpımı (kesikli eğri). Eğriler, $32\,768$ çizgenin hepsi üzerinden kesin sayımlardan gelir. Düz eğri bütün $p$'ler için kesikli eğrinin üstündedir; fark en büyük değerini, yaklaşık $0.07$'yi, $p = 0.36$ yakınında alır.
:::

Resim genel bir olguyu düşündürüyor: $G(n, p)$'de iki artan özellik pozitif korelasyonludur. @sec:corr-harris kısmı bunu her çarpım ölçüsü için ispatlar.

Her doğal ölçünün böyle davrandığı doğru değildir. $N = \binom{n}{2}$ ve $1 \le m < N$ olsun. $G(n, m)$ düzgün rastgele çizgesinde (@def:gnp-model), $e \ne f$ olan iki ikilinin ikisi birden $\binom{N - 2}{m - 2}/\binom{N}{m} = m(m - 1)/(N(N - 1))$ olasılıkla ayrıttır. $(m - 1) N < m (N - 1)$ olduğundan bu, $(m/N)^2$'den küçüktür. Demek ki “$e$ bir ayrıttır” ve “$f$ bir ayrıttır” artan olayları negatif korelasyonludur ve pozitif korelasyon, ölçü üzerinde bir varsayım gerektirir. Çarpım ölçüleri için bunu @sec:corr-harris kısmı yapar, @sec:corr-fkg kısmı da daha zayıf bir varsayım bulur.

::: check chk:corr-opening
1. $[4]$'ün, $1, 2, 3$ noktalarından en az ikisini içeren alt kümelerinin ailesi bir yukarı küme midir? $4$'ü içermeyen kümelerin ailesi bir aşağı küme midir?
2. Bir yukarı küme ile bir aşağı kümenin kesişiminin bunların hiçbiri olmayabileceğini gösterin.
3. $G(3, p)$'de $A$, çizgenin en az bir ayrıtı olması, $B$ ise $13$ ayrıtının olmaması olayı olsun. $A$ ile $B$ pozitif mi, negatif mi korelasyonludur?
:::
