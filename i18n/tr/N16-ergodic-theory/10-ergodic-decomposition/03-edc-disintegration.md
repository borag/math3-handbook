---
title: "Lifler üzerinde ölçüler"
source: content/N16-ergodic-theory/10-ergodic-decomposition/03-edc-disintegration.md
source_hash: "88950ed7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pozitif ölçülü $A_1, \dots, A_r$ kümeleri, $\mathcal{Y}$'yi üreten bir bölüntü oluştursun. O zaman $\mathbb{E}[f \mid \mathcal{Y}](x)$, $x \in A_i$ olan $i$ ile, $f$'nin $\mu(\,\cdot \mid A_i)$ ölçüsü için integralidir. Böyle ölçüleri her $\mathcal{Y}$ için, parçalar sıfır ölçülü kümeler olduğunda da, istiyoruz.

::: definition def:edc-conditional-measures (Koşullu ölçüler)
$(X, \mathcal{B}, \mu)$ standart bir olasılık uzayı, $\mathcal{Y} \subseteq \mathcal{B}$ bir σ-cebir olsun. $\mathcal{B}$ üzerinde, her $x \in X$ için bir tane olmak üzere, $\mu_x$ olasılık ölçülerinden oluşan bir aileye, her sınırlı ölçülebilir $f$ için $x \mapsto \int f \, d\mu_x$ fonksiyonu $\mathcal{Y}$-ölçülebilir ise ve aşağıdaki eşitlik geçerli ise, $\mathcal{Y}$ için **bir σ-cebirin koşullu ölçüleri** (conditional measures of a σ-algebra) denir:
$$ \int f \, d\mu_x = \mathbb{E}[f \mid \mathcal{Y}](x) \qquad \text{hemen hemen her nokta için: } x . $$ {#eq:edc-conditional}
:::

@eq:edc-conditional eşitliğinin sıfır ölçülü kümesi $f$'ye bağlı olabilir. Gerçek değişkenler için P3'te böyle ölçüler (@thm:cexp-regular-exists) ve integral için formül, yani [[disintegration-of-measure|ayrıştırma]], vardır.

::: theorem thm:edc-disintegration (Koşullu ölçüler)
$(X, \mathcal{B}, \mu)$ standart bir olasılık uzayı ve $\mathcal{Y} \subseteq \mathcal{B}$ bir σ-cebir olsun.

1. $\mathcal{Y}$'nin $\mu_x$ koşullu ölçüleri vardır. $\mu'_x$ de $\mathcal{Y}$'nin koşullu ölçüleri ise hemen hemen her $x$ için $\mu'_x = \mu_x$'tir.
2. $f$, $\mu$ için integrallenebilir ise hemen hemen her $x$ için $\mu_x$ için de integrallenebilirdir ve @eq:edc-conditional geçerlidir. Özellikle $\int f \, d\mu = \int \big( \int f \, d\mu_x \big) d\mu(x)$'tir.
3. $\pi$, standart bir uzay üzerindeki bir sisteme bir çarpan dönüşümü ve $\mathcal{Y} = \pi^{-1}\mathcal{C}$ olsun. O zaman $y \in Y$ için öyle $\mu_y$ olasılık ölçüleri vardır ki hemen hemen her $x$ için $\mu_x = \mu_{\pi(x)}$ ve $\nu$'ye göre hemen hemen her $y$ için $\mu_y(\pi^{-1}\{y\}) = 1$ olur. Her $A \in \mathcal{B}$ için $y \mapsto \mu_y(A)$ fonksiyonu ölçülebilirdir.
4. $T$ tersinir ve $\mathcal{Y}$ değişmez olsun. O zaman hemen hemen her $x$ için $T_* \mu_x = \mu_{Tx}$'tir. 3. maddenin ölçüleri ve tersinir bir çarpan için bu, $\nu$'ye göre hemen hemen her $y$ için $T_* \mu_y = \mu_{Sy}$ olduğunu söyler.
:::

Sayılabilir çoklukta $f$ için sıfır ölçülü bir tek küme yeter. Onun dışında $\mathbb{E}[f \mid \mathcal{Y}](x)$ sayıları pozitif bir fonksiyonel belirler ve ölçüyü Riesz teoremi verir.

::: proof
*Varlık.* $X$, $K$ kompakt metrik uzayının bir Borel alt kümesi olsun. Gerçek sürekli fonksiyonların $C(K)$ uzayı ayrılabilirdir (@cor:sw-separable). Demek ki $1$'i içeren ve $\mathbb{Q}$ üzerinde bir vektör uzayı olan sayılabilir yoğun bir $D$ alt kümesi vardır. $f \in D$ için, $f$'nin $X$'e kısıtlanmış hâliyle, $\mathbb{E}[f \mid \mathcal{Y}]$'nin $\mathcal{Y}$-ölçülebilir bir sürümünü seçin ve değerlerine $L_x(f)$ deyin. @thm:cexp-properties gereğince öyle bir $N \in \mathcal{Y}$ sıfır ölçülü kümesi vardır ki $x \notin N$ için
$$ L_x(1) = 1 , \qquad L_x(pf + qg) = p L_x(f) + q L_x(g) , \qquad \lvert L_x(f) \rvert \le \max_K \lvert f \rvert $$ {#eq:edc-functional}
bütün $f, g \in D$ ve $p, q \in \mathbb{Q}$ için geçerlidir, çünkü bunlar sayılabilir çoklukta koşuldur. $x \notin N$ için $L_x$ dönüşümü $D$ üzerinde düzgün süreklidir. Demek ki $C(K)$ üzerinde, sınırı aynı olan doğrusal bir fonksiyonele genişler. Bu fonksiyonel pozitiftir: $0 \le f \le 2c$ ise $\lvert f - c \rvert \le c$'dir, dolayısıyla $\lvert L_x(f) - c \rvert \le c$ ve $L_x(f) \ge 0$'dır. @thm:rmk-riesz gereğince $K$ üzerinde $L_x(f) = \int f \, d\mu_x$ olan bir $\mu_x$ ölçüsü vardır ve $\mu_x(K) = L_x(1) = 1$'dir. $x \in N$ için $\mu_x = \mu$ olsun.

*Sınırlı fonksiyonlar.* $\mathcal{H}$, $K$ üzerindeki, $x \mapsto \int f \, d\mu_x$ fonksiyonu $\mathcal{Y}$-ölçülebilir olan ve hemen her yerde $\mathbb{E}[f \mid \mathcal{Y}]$'ye eşit olan sınırlı $f$ Borel fonksiyonlarının sınıfı olsun. $\mathcal{H}$, $D$'yi içerir ve doğrusal bileşimler altında kapalıdır. $f_n \in \mathcal{H}$ düzgün sınırlı ise ve her noktada $f$'ye yakınsıyorsa baskın yakınsaklık (@prop:cexp-convergence) gereğince $f \in \mathcal{H}$'dir. Demek ki $\mathcal{H}$, $C(K)$'yi içerir. $1_F = \lim_n \max(0, 1 - n \, d(\cdot, F))$ olduğundan, kapalı $F$ için $1_F$'yi de içerir. Kapalı kümeler Borel kümelerini üreten bir π-sistemi, $1_B \in \mathcal{H}$ olan $B$ kümeleri ise bir Dynkin sistemi oluşturur. Demek ki $\mathcal{H}$ bütün gösterge fonksiyonlarını (@thm:salg-pi-lambda), dolayısıyla bütün sınırlı Borel fonksiyonlarını içerir. $f = 1_{K \setminus X}$ için hemen hemen her $x$ için $\mu_x(K \setminus X) = 0$ elde ederiz. Öbür $x$'ler için yine $\mu_x = \mu$ koyarız. Demek ki $\mu_x$'ler $X$ üzerinde ölçülerdir.

*Teklik.* Hemen hemen her $x$ için, bütün $f \in D$ için $\int f \, d\mu'_x = \int f \, d\mu_x$'tir. Yoğunluk gereğince bu bütün $f \in C(K)$ için geçerlidir, dolayısıyla @thm:rmk-riesz içindeki teklik gereğince $\mu'_x = \mu_x$'tir.

*2. madde.* $f \ge 0$ için $f_n = \min(f, n)$ olsun. O zaman $\int f_n \, d\mu_x$ artarak $\int f \, d\mu_x$'e, $\mathbb{E}[f_n \mid \mathcal{Y}]$ de artarak, hemen her yerde sonlu olan $\mathbb{E}[f \mid \mathcal{Y}]$'ye yakınsar. Demek ki @eq:edc-conditional $f$ için, doğrusallıkla da her integrallenebilir fonksiyon için geçerlidir. $x$ üzerinden integral alın.

*3. madde.* $f \in D$ için $L_x(f)$ sürümü @thm:pspace-doob-dynkin gereğince $\pi(x)$'in bir fonksiyonudur; buna, $Y$ üzerinde ölçülebilir bir $\varphi_f$ ile, $\varphi_f(\pi(x))$ diyelim. Şimdi $L_x(f)$'nin yerine $\varphi_f(y)$ ile kuruluşu tekrarlayın. Bu, $\mu_y(A)$, $y$'ye göre ölçülebilir olacak biçimde $\mu_y$ ölçüleri verir ve $\mu_{\pi(x)}$ ölçüleri $\mathcal{Y}$'nin koşullu ölçüleridir. 1. madde gereğince bunlar hemen her yerde $\mu_x$'e eşittir. Lifler hakkındaki iddia aşağıdaki @lem:edc-constant lemmasından çıkar: $Y$ kompakt bir metrik uzayın bir alt kümesidir, dolayısıyla $Y$ üzerinde, $Y$'nin noktalarını ayıran, sayılabilir çoklukta sürekli $h_1, h_2, \dots$ fonksiyonu vardır. Her $h_k \circ \pi$, $\mathcal{Y}$-ölçülebilirdir. Demek ki hemen hemen her $x$ için $h_k(\pi(z)) = h_k(\pi(x))$ eşitliği bütün $k$'ler için ve $\mu_x$'e göre hemen hemen her $z$ için geçerlidir, yani $\pi(z) = \pi(x)$'tir. $\mu_y(\pi^{-1}\{y\}) = 1$ olan $y$'lerin kümesi ölçülebilirdir ve $\nu = \pi_*\mu$'dür. Demek ki ölçüsü $1$'dir.

*4. madde.* $f \in D$ olsun. @prop:edc-equivariance ve @eq:edc-conditional gereğince hemen hemen her $x$ için
$$ \int f \, d(T_* \mu_x) = \int f \circ T \, d\mu_x = \mathbb{E}[f \circ T \mid \mathcal{Y}](x) = \mathbb{E}[f \mid \mathcal{Y}](Tx) = \int f \, d\mu_{Tx} . $$ {#eq:edc-move}
$D$ sayılabilir olduğundan bütün $f \in D$ için sıfır ölçülü bir tek küme yeter. Demek ki hemen hemen her $x$ için $T_* \mu_x = \mu_{Tx}$'tir.
:::

::: lemma lem:edc-constant ($\mathcal{Y}$'nin fonksiyonları parçalar üzerinde sabittir)
$\mu_x$, standart bir uzayda $\mathcal{Y}$'nin koşullu ölçüleri olsun.

1. $N$, $\mu$ için sıfır ölçülü bir küme ise hemen hemen her $x$ için $\mu_x(N) = 0$'dır.
2. $g$, hemen her yerde $\mathcal{Y}$-ölçülebilir bir fonksiyona eşit olsun. O zaman hemen hemen her $x$ için, $\mu_x$'e göre hemen hemen her $z$ için $g(z) = g(x)$'tir.
3. Hemen hemen her $x$ için, $\mu_x$'e göre hemen hemen her $z$ için $\mu_z = \mu_x$'tir.
:::

::: proof
1\. madde, $f = 1_N$ için @eq:edc-conditional eşitliğidir. 2. madde için, 1. madde gereğince ve $g$'nin yerine $\arctan g$ koyabildiğimiz için, $g$'nin gerçek, sınırlı ve $\mathcal{Y}$-ölçülebilir olduğunu varsayabiliriz. O zaman $\mathbb{E}[g \mid \mathcal{Y}] = g$ ve $\mathbb{E}[g^2 \mid \mathcal{Y}] = g^2$'dir. Demek ki hemen hemen her $x$ için $\int ( g(z) - g(x) )^2 \, d\mu_x(z) = g(x)^2 - 2 g(x)^2 + g(x)^2 = 0$'dır. 3. madde için 2. maddeyi $f \in D$ olmak üzere $x \mapsto \int f \, d\mu_x$ fonksiyonları için kullanın.
:::

İspat, teoremin yalnızca 1. ve 2. maddelerini kullanır.

::: example ex:edc-density (Kare üzerinde bir yoğunluk)
$\mu$'nün birim kare üzerindeki yoğunluğu $x + y$ olsun ve $\mathcal{Y}$ birinci koordinatın σ-cebiri olsun. $x$ üzerindeki doğruya $\int_0^1 (x + t) \, dt = x + \frac12$ yoğunluğu düşer. Sınırlı $f$ ve $A = C \times [0, 1]$ için Fubini teoremi şunu verir:
$$ \int_A f \, d\mu = \int_C \Big( \int_0^1 f(x, t) \, \frac{x + t}{x + \frac12} \, dt \Big) \big( x + \tfrac12 \big) \, dx . $$
Demek ki $\mu_x$, $x$ üzerindeki doğruda yoğunluğu $\frac{x + t}{x + 1/2}$ olan ölçüdür. @fig:edc-fibers bunlardan beşini gösterir. $y$'nin doğru üzerindeki ortalaması $\frac{3x + 2}{6x + 3}$'tür. Bu ortalama, $x = 0$'daki $\frac23$'ten $x = 1$'deki $\frac59$'a düşer.
:::

::: figure fig:edc-fibers {fig=n16-edc-fibers width=0.95 panels=2}
Sol: kare üzerinde yoğunluğu $x + y$ olan ölçü, koyuluk olarak, ve beş düşey doğru. Sağ: beş doğru üzerindeki koşullu ölçülerin yoğunlukları. Her birinin integrali $1$'dir.
:::

@sec:edc-opening kısmındaki dönüşüm ve $\mathcal{Y} = \mathcal{I}$ için koşullu ölçüler, @eq:edc-circles gereğince, $\delta_x \times m$'dir. Bölüm 11 tek bir lif üzerindeki fonksiyonları $L^2(\mu_x)$ normunda karşılaştırır. Teoremin 4. maddesi bu normu yörünge boyunca taşır:
$$ \int \lvert f \circ T \rvert^2 \, d\mu_x = \int \lvert f \rvert^2 \, d\mu_{Tx} \qquad \text{hemen hemen her nokta için: } x . $$ {#eq:edc-fiber-norm}

::: pitfall pit:edc-atoms (Aynı cevapları veren bütün $x$'lerin kümesi)
$\mathcal{Y} = \pi^{-1}\mathcal{C}$ için $\mu_x$ ölçüsü $x$'in lifi üzerinde yaşar. Genel bir $\mathcal{Y}$ için, $\mathcal{Y}$'nin $x$'i içeren bütün kümelerinin kesişimi üzerinde yaşamayabilir. $T$ irrasyonel bir dönme ve $\mathcal{Y} = \mathcal{I}$ olsun. $x$'in iki yönlü yörüngesi $\mathcal{I}$'nin bir kümesidir ve ölçüsü $0$'dır. Ama sistem ergodiktir, dolayısıyla hemen hemen her $x$ için $\mu_x = m$'dir.
:::

::: check chk:edc-disintegration
1. $\mu$, $[0, 1)$ üzerinde bir olasılık ölçüsü ve $\mathcal{Y} = \{\emptyset, [0, 1)\}$ olsun. $\mu_x$ nedir? $\mathcal{Y} = \mathcal{B}$ için nedir?
2. İspatta $D$ kümesi sayılabilirdir. $D = C(K)$ için ispat nerede bozulur?
3. Birim kare üzerinde yoğunluğu $4xy$ olan ölçü için birinci koordinatın koşullu ölçülerini hesaplayın. Sonuç $x$ ve $y$ hakkında ne söyler?
:::
