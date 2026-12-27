---
title: "Ergodik ayrışım"
source: content/N16-ergodic-theory/10-ergodic-decomposition/04-edc-ergodic.md
source_hash: "82a4e843"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\mathcal{Y} = \mathcal{I}$, yani [[invariant-sigma-algebra|değişmez kümelerin σ-cebiri]] olsun. Noktasal ergodik teorem $\mathbb{E}[f \mid \mathcal{I}]$'yi ortalamaların bir limiti olarak verir ve parçaları ergodik yapan budur.

::: theorem thm:edc-ergodic-decomposition (Ergodik ayrışım)
$(X, \mathcal{B}, \mu, T)$, tersinir olsun ya da olmasın, standart bir sistem ve $\mu_x$, $\mathcal{I}$'nin koşullu ölçüleri olsun.

1. Hemen hemen her $x$ için $T$ dönüşümü $\mu_x$'i korur ve $(X, \mathcal{B}, \mu_x, T)$ ergodiktir.
2. Her integrallenebilir $f$ ve hemen hemen her $x$ için $A_N f(z)$ ortalamaları, $\mu_x$'e göre hemen hemen her $z$ için $\int f \, d\mu_x$'e yakınsar.
3. Her $A \in \mathcal{B}$ için
$$ \mu(A) = \int_X \mu_x(A) \, d\mu(x) . $$ {#eq:edc-decomposition}
:::

@eq:edc-decomposition eşitliğine $\mu$'nün **ergodik ayrışım**ı (ergodic decomposition), $\mu_x$ ölçülerine de $\mu$'nün ergodik parçaları deriz.

::: proof
3\. madde, $f = 1_A$ için @thm:edc-disintegration teoreminin 2. maddesidir. $X$'in, kompakt bir $K$ metrik uzayının bir Borel alt kümesi olduğunu varsayabiliriz. $D$, $C(K)$'nin, o teoremin ispatındaki sayılabilir yoğun alt kümesi olsun.

*Parçalar değişmezdir.* $f \in D$ olsun. $f \circ T$ fonksiyonu sürekli olmayabilir, ama sınırlı ve ölçülebilirdir. @lem:bkh-invariant lemmasının 3. maddesi gereğince hemen hemen her $x$ için
$$ \int f \circ T \, d\mu_x = \mathbb{E}[f \circ T \mid \mathcal{I}](x) = \mathbb{E}[f \mid \mathcal{I}](x) = \int f \, d\mu_x . $$
Bütün $f \in D$ için sıfır ölçülü bir tek küme yeter. Demek ki $T_* \mu_x$ ve $\mu_x$ her $f \in D$'ye, dolayısıyla her $f \in C(K)$'ye aynı integrali verir ve $T_* \mu_x = \mu_x$'tir.

*2. madde.* @thm:bkh-birkhoff gereğince, $A_N f(z)$'nin $\mathbb{E}[f \mid \mathcal{I}](z)$'ye yakınsamadığı $z$'lerin $Z$ kümesinin ölçüsü $0$'dır. @lem:edc-constant lemmasının 1. maddesi gereğince hemen hemen her $x$ için $\mu_x(Z) = 0$'dır. $\mathbb{E}[f \mid \mathcal{I}]$ fonksiyonu $\mathcal{I}$-ölçülebilirdir. Demek ki lemmanın 2. maddesi gereğince, $\mu_x$'e göre hemen hemen her $z$'deki değeri $x$'teki değeridir; bu da $\int f \, d\mu_x$'tir.

*Parçalar ergodiktir.* $T$, $\mu_x$'i koruyacak ve 2. madde bütün $f \in D$ için geçerli olacak biçimde $x$ alın. Bu $f$'ler için ortalamalar sınırlıdır, dolayısıyla baskın yakınsaklık gereğince $L^2(\mu_x)$ içinde $A_N f \to \int f \, d\mu_x$'tir. $D$ kümesi @thm:rmk-cc-dense gereğince $L^2(\mu_x)$ içinde yoğundur ve $T$, $\mu_x$'i koruduğundan $A_N$ orada bir büzülmedir. Demek ki her $f \in L^2(\mu_x)$ için $L^2(\mu_x)$ içinde $A_N f \to \int f \, d\mu_x$'tir. $A = T^{-1}A$ olsun. O zaman $A_N 1_A = 1_A$'dır, dolayısıyla $\mu_x$'e göre hemen her yerde $1_A = \mu_x(A)$'dır ve $\mu_x(A)$, $0$ ya da $1$'dir.
:::

Sistem ergodik ise hemen hemen her $x$ için $\mu_x = \mu$'dür.

::: example ex:edc-third ($\frac13$ kadar dönme)
Çember üzerinde $T x = x + \frac13$ olsun. Bir $A$ kümesi, ancak ve ancak $x$ ile birlikte $x + \frac13$ ve $x + \frac23$'ü de içeriyorsa değişmezdir. Demek ki $\mathbb{E}[f \mid \mathcal{I}](x)$, $f$'nin bu üç nokta üzerindeki ortalamasıdır ve
$$ \mu_x = \tfrac13 \big( \delta_x + \delta_{x + 1/3} + \delta_{x + 2/3} \big) . $$
$T$, üç noktası üzerinde bir döngüdür ve bu ergodiktir. Her $x \in [0, \frac13)$ için bir parça vardır.
:::

::: example ex:edc-markov (İki kapalı sınıflı bir Markov kaydırması)
$P$ stokastik matrisinin iki bloğu
$$ \begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix} \ \text{durumlar: } 0, 1 , \qquad \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \ \text{durumlar: } 2, 3 , $$
ve öbür yerlerinde sıfırlar olsun. Blokların durağan dağılımları $(\frac56, \frac16)$ ve $(\frac12, \frac12)$'dir. Bunların ortalaması olan $p = (\frac5{12}, \frac1{12}, \frac14, \frac14)$, $P$'nin bir durağan dağılımıdır. $\{ x_0 \in \{0, 1\} \}$ ve $\{ x_0 \in \{2, 3\} \}$ kümeleri, sıfır ölçülü kümeler farkıyla, değişmezdir ve her birinin ölçüsü $\frac12$'dir. Her birinin üzerinde Markov kaydırması ergodiktir (@thm:wmx-markov). Demek ki $\mu$'nün iki ergodik parçası vardır: iki bloğun Markov kaydırmaları. $0$ sembolünün olasılığı $\frac5{12}$'dir. Ama tipik bir dizide sıfırların oranı birinci parçada $\frac56$, ikincide $0$'dır.
:::

::: pitfall pit:edc-mean (Birçok çalıştırma üzerinden ortalama)
Birden çok ergodik parçası olan bir sistemi birçok kez başlatın ve $f$'nin bütün çalıştırmalar üzerinden ortalamasını alın. Sonuç $\int f \, d\mu$'ye yakındır. Uzun bir tek çalıştırma ise başlangıcının parçası için $\int f \, d\mu_x$'i verir. İki sayının hemen hemen her başlangıç için uyuşması, ancak hemen hemen bütün parçalar üzerindeki integraller eşitse olur.
:::

::: check chk:edc-ergodic
1. Çember üzerinde $Tx = x + \frac25$'in ergodik parçalarını bulun.
2. $T$, Lebesgue ölçüsüyle $[0, 1)$ üzerinde birim dönüşüm olsun. $\mu_x$ nedir?
3. Markov kaydırmalı örnekte, $x_0 = x_1$ ise $1$, değilse $0$ olan $f$ fonksiyonu için $\lim A_N f(x)$'i hesaplayın.
:::
