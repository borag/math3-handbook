---
title: "Çözümler"
source: content/N16-ergodic-theory/04-mixing/solutions.md
source_hash: "15e0931d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wmx-opening
1. @eq:wmx-translation için kullanılan akıl yürütmeyle ölçü $\frac12 - \lVert \frac n3 \rVert_{\mathbb{Z}}$'dir. Bu, $n = 1, 2, 3$ için $\frac16$, $\frac16$ ve $\frac12$'dir.
2. Her $n \ge 0$ için $\frac14$'tür. $1_B$ fonksiyonunda yalnızca $e_{(0, l)}$ dalgaları vardır. $M^n$ formülü gereğince $1_B \circ T^n$ fonksiyonunda, $F_{-1} = 1$ olmak üzere, $k = (l F_{2n}, l F_{2n-1})$ olan $e_k$ dalgaları vardır. $l \ne 0$ için ikinci koordinat $0$ değildir, ama $1_A$'da yalnızca ikinci koordinatı $0$ olan dalgalar vardır. Demek ki yalnızca sabit dalga ortaktır.
:::

::: answer chk:wmx-averages
1. Evet. Son durum için $\pi_2 = \frac12 \pi_2$ denklemi $\pi_2 = 0$, sonra da $\pi = (\frac25, \frac35, 0)$ verir. $P_S$ kısmının satırları, pozitif olan $(\frac12, \frac12)$ ve $(\frac13, \frac23)$'tür, dolayısıyla $P_S$ indirgenemezdir. Matrisin kendisi indirgenemez değildir.
2. $\lvert a \rvert \ge 2$ olan bütün $a$'lar için. $1 \times 1$ matrisin özdeğeri $a$'dır ve ancak ve ancak $a = \pm 1$ ise bir birim köktür.
3. $A = [0, \frac12)$ için terimler $\frac12, 0, \frac12, 0, \dots$'dır, dolayısıyla limit $\frac14 = m(A)^2$'dir. $A = [0, \frac14)$ için terimler $\frac14, 0, \frac14, 0, \dots$'dır, dolayısıyla limit $\frac18$'dir, $\frac1{16}$ değildir. Birinci değer hiçbir şey göstermez: @prop:wmx-cesaro bütün küme çiftlerini ister ve ikinci değer $R$'nin ergodik olmadığını gösterir.
:::

::: answer chk:wmx-mixing
1. $\mu(A) = 0$ ise iki taraf da $0$'dır. $\mu(A) = 1$ ise $\mu(A \cap T^{-n}B) = \mu(T^{-n}B) = \mu(B)$ olur.
2. Yalnızca aşikâr bir durumda. $B = A$ için koşul $\mu(A) = \mu(A)^2$'dir, dolayısıyla her ölçülebilir kümenin ölçüsü $0$ ya da $1$'dir. Tek noktalı sistem bir örnektir.
3. @ex:wmx-markov gereğince $\frac56 (P^n)_{01} = \frac56 \cdot \frac16 (1 - 0.4^n)$'dir. Limit $\frac{5}{36} = \mu[0]\mu[1]$'dir.
:::

::: answer chk:wmx-weak
1. $2$'nin kuvvetlerinin yoğunluğu $0$'dır, çünkü bunların en çok $1 + \log_2 N$ tanesi en çok $N$'dir. Öbür kümenin yoğunluğu $0$ değildir. $N = 2 \cdot 10^m$ için o küme, $10^m \le n < N$ olan bütün $n$'leri içerir; bu, $N$'den küçük sayıların yarısıdır.
2. Evet. İki istisna kümesinin yoğunluğu $0$'dır, birleşimlerininki de öyle. Birleşimin dışında iki dizi de yakınsar.
3. Evet. $T^{-1}A = A$ ise $A \times Y$, $T \times S$ altında değişmezdir ve ölçüsü $\mu(A)$'dır. Demek ki bu, $0$ ya da $1$'dir. Aynısı $S$ için de geçerlidir.
:::

::: answer chk:wmx-eigenfunctions
1. $f = \sum_k c_k e_k$ olsun. O zaman $f \circ T = \sum_k c_k e_{2k}$ olur. $\lambda \ne 0$ olmak üzere $\lambda f$ ile karşılaştırın: $k$ tek sayı ise $c_k = 0$, her $k$ için ise $c_k = \lambda c_{2k}$ elde ederiz. Demek ki tek sayı olan her $k$ ve $s \ge 0$ için $c_{2^s k} = \lambda^{-s} c_k = 0$'dır. $0$ dışındaki her tam sayı bu biçimdedir, dolayısıyla $f = c_0$'dır.
2. Fonksiyon sınırlıdır, dolayısıyla bir özfonksiyondur ve sabittir. Değeri $0$ değildir, dolayısıyla $\lambda = 1$'dir.
3. $q$. dereceden birim kökler. $f(x + 1) = \lambda f(x)$'ten $f(x) = f(x + q) = \lambda^q f(x)$, dolayısıyla $\lambda^q = 1$ elde ederiz. Böyle her $\lambda$ için $f(x) = \lambda^x$ fonksiyonu bir özfonksiyondur.
:::

::: answer chk:wmx-orders
1. $u_{n+h} \overline{u_n} = e^{2 \pi i h^2 \alpha} e^{2 \pi i n \cdot 2h\alpha}$'dır. $h \ge 1$ için $2h\alpha$ sayısı bir tam sayı değildir, dolayısıyla bu geometrik dizinin $n$ üzerinden ortalamaları $0$'a yakınsar ve $\gamma_h = 0$'dır. Geriye yalnızca $\gamma_0 = 1$ kalır, dolayısıyla lemma $\frac1N \sum_{n<N} e^{2 \pi i n^2 \alpha} \to 0$ verir. Aynısı her $k \ne 0$ tam sayısı ile $k\alpha$ için geçerlidir. Demek ki her trigonometrik polinomun $n^2 \alpha \bmod 1$ noktalarındaki ortalamaları onun integraline yakınsar ve düzgün yaklaşımla aynısı çember üzerindeki her sürekli fonksiyon için geçerlidir.
2. $k = 2$ için eşitlik, $F_1 = (f_1 \circ T^h) \overline{f_1}$ ve $F_2 = (f_2 \circ T^{2h}) \overline{f_2}$ olmak üzere $\langle u_{n+h}, u_n \rangle = \int F_1 (F_2 \circ T^n) \, d\mu$'dür. Sol taraf, $f_1(T^{n+h}x) f_2(T^{2n+2h}x) \overline{f_1(T^n x)} \, \overline{f_2(T^{2n}x)}$'in integralidir. Bu, $F_1(T^n x) F_2(T^{2n}x)$'tir, yani $F_1 (F_2 \circ T^n)$ fonksiyonunun $T^n x$ noktasındaki değeridir. $T^n$ dönüşümü $\mu$'yü korur.
:::

::: answer chk:wmx-chacon
1. $B_2 = 0010\,0010\,1\,0010$; $9$ sıfırı ve $4$ biri vardır.
2. Tam olarak, bir $n \ge 0$ için $\lambda^{3^n} = 1$ olan $\lambda$ sayıları. Kulelerin yükseklikleri $3^n$'dir ve kuleler ilk aralığı doldurur; $n$ kulesinin en üst katı en alt katının içine gider. Demek ki $\lambda^{3^n} = 1$ ise, $n$ kulesinin $i$ katı üzerinde değeri $\lambda^i$ olan fonksiyon bir özfonksiyondur. Tersine, dönüşüm aynı ispatla ergodiktir ve @lem:wmx-full-level her büyük kulede bir kat verdiğinden, zayıf karıştırmanın ispatı $\lambda^{3^n} \to 1$ verir. $\lvert t_n \rvert \le \frac12$ ve $t_n \to 0$ olmak üzere $\lambda^{3^n} = e^{2 \pi i t_n}$ olsun. Büyük $n$ için $t_{n+1} = 3 t_n$'dir. Böyle bir dizinin $0$'a yakınsaması için büyük $n$'lerde $t_n = 0$ olması gerekir.
3. Tek bir yerde: ortadaki üçte birin geri gelmesi için $h + 1$, soldaki üçte birin geri gelmesi için $h$ adım gerekir. Demek ki $\lambda^h$ ve $\lambda^{h+1}$'in ikisi de $1$'e yakındır, $\lambda$ da öyle.
:::

::: answer chk:wmx-generic
1. Evet. Bir $A$ aralığı için $R_{\alpha_j}A$ ve $R_\alpha A$ kümeleri, ölçüsü en çok $2 \lVert \alpha_j - \alpha \rVert_{\mathbb{Z}}$ olan bir kümede farklıdır. Demek ki yakınsama aralıkların sonlu birleşimleri için geçerlidir. Her $A$ Borel kümesi ve $\varepsilon > 0$ için $m(A \mathbin{\triangle} D) < \varepsilon$ olan, aralıkların sonlu bir $D$ birleşimi vardır (@lem:indep-approximation) ve bütün dönüşümler $m$'yi korur. Demek ki $m(R_{\alpha_j}A \mathbin{\triangle} R_\alpha A)$'nın üst limiti en çok $2 \varepsilon$'dur.
2. Hayır. @thm:baire-category gereğince iki kümenin kesişimi $G$ içinde yoğun olurdu, ama bu kesişim boştur.
:::

::: answer chk:wmx-computing
1. $B_1 = 0010$ ve $h_1 = 4$'tür. $0$ yeri $2$'ye, bir ara kata gider. $1$ yeri $3$'e, bir sıfıra gider ve $2$ ekler. $3$ yeri $5$'e, dışarıya gider. $5 - 4 = 1$ ve $0$ yerlerinde sıfır vardır ve her biri $1$ ekler. Demek ki $p = 4$'tür ve ölçü $\frac49$'dur.
2. $2.5 \cdot 10^7$ nokta. $\hat p (1 - \hat p) \le \frac14$ olduğundan hata en çok $\frac{1}{2 \sqrt N}$'dir ve bu, $\sqrt N \ge 5000$ için en çok $10^{-4}$'tür.
:::

## Çözümler

::: solution exr:wmx-doubling
$n = 0$ için ölçü $\frac12$'dir. $n \ge 1$ için $A \cap T^{-n}A$ kümesi, $1$ numaralı ve $n + 1$ numaralı ikili basamaklarının ikisi de $0$ olan $x$'lerin kümesidir. @prop:mps-digits gereğince ölçü $\frac14$'tür.
:::

::: solution exr:wmx-rotation-sets
$A = B = [0, \frac14)$ alın. Çemberin $0, \alpha, \dots, j\alpha$ noktaları birbirinden farklıdır ve aralarında, birbirine uzaklığı en çok $\frac1j$ olan iki nokta vardır. Demek ki $\lVert n_j \alpha \rVert_{\mathbb{Z}} \le \frac1j$ olan $n_j \ge 1$ sayıları vardır ve hiçbir $n\alpha$ bir tam sayı olmadığından bu sayılar sonsuz çoklukta değer alır. $\lVert n\alpha \rVert_{\mathbb{Z}} \le \frac14$ ise $m(A \cap R_\alpha^{-n}A) = \frac14 - \lVert n\alpha \rVert_{\mathbb{Z}}$'dir. $n_j$'ler boyunca bu, $\frac14$'e yakınsar, $\frac{1}{16}$'ya yakınsamaz.
:::

::: solution exr:wmx-order-four
Hayır. Özdeğerler $\pm i$'dir ve $i^4 = 1$'dir, dolayısıyla @thm:wmx-toral uygulanır. Dönüşüm $(x, y) \mapsto (-y, x)$'tir. $\cos 2 \pi x + \cos 2 \pi y$ fonksiyonu değişmezdir ve sabit değildir.
:::

::: solution exr:wmx-three-states
Durumlar dolaşsın: $P_{01} = P_{12} = P_{20} = 1$, diğer bütün elemanlar $0$ ve $\pi = (\frac13, \frac13, \frac13)$ olsun. Matris indirgenemezdir, dolayısıyla @thm:wmx-markov gereğince kaydırma ergodiktir. $P$'nin her kuvveti bir permütasyon matrisidir, dolayısıyla $0$ olan elemanları vardır. Buradan $P$'nin ilkel olmadığı ve @thm:wmx-mixing-examples gereğince kaydırmanın karıştırıcı olmadığı çıkar.
:::

::: solution exr:wmx-factor
$\varphi : X' \to Y$, $(Y, \mathcal{C}, \nu, S)$'ye bir çarpan dönüşümü ve $A, B \in \mathcal{C}$ olsun. $A' = \varphi^{-1}A$ ve $B' = \varphi^{-1}B$ olsun; bunlar $X'$'nin iki alt kümesidir. $x \in X'$ için $\varphi(T^n x) = S^n \varphi(x)$'tir, dolayısıyla $X'$'nin dışındaki noktalar farkıyla $\varphi^{-1}(A \cap S^{-n}B) = A' \cap T^{-n}B'$ olur. $X'$ kümesinin ölçüsü tamdır, dolayısıyla
$$ \nu(A \cap S^{-n}B) = \mu(A' \cap T^{-n}B') \to \mu(A')\mu(B') = \nu(A)\nu(B) . $$
Aynı biçimde zayıf karıştırıcı bir sistemin bir çarpanı zayıf karıştırıcıdır.
:::

::: solution exr:wmx-power-mixing
$n = 1, 2, \dots$ olmak üzere $\mu(A \cap T^{-kn}B)$ sayıları, $\mu(A \cap T^{-n}B)$ sayılarının bir alt dizisidir, dolayısıyla limitleri aynı $\mu(A)\mu(B)$'dir.
:::

::: solution exr:wmx-power-weak
$T$ zayıf karıştırıcı ve $b_m = \lvert \mu(A \cap T^{-m}B) - \mu(A)\mu(B) \rvert$ olsun. $n < N$ olan $kn$ sayıları $m < kN$ sayıları arasındadır, dolayısıyla
$$ \frac1N \sum_{n<N} b_{kn} \le k \cdot \frac{1}{kN} \sum_{m<kN} b_m \to 0 , $$
ve $T^k$ zayıf karıştırıcıdır.

$T^k$ zayıf karıştırıcı ve $f \circ T = \lambda f$ olsun. O zaman $f \circ T^k = \lambda^k f$'dir, dolayısıyla $f$, $T^k$'nin bir özfonksiyonudur ve @thm:wmx-eigenfunctions gereğince sabittir. Aynı teorem $T$'nin zayıf karıştırıcı olduğunu gösterir.

“Ergodik” için yalnızca bir yön doğrudur. $T^k$ ergodik ise $T$ de öyledir, çünkü $T$ altında değişmez bir küme $T^k$ altında da değişmezdir. Ama @ex:wmx-swap örneğindeki sistem ergodiktir ve karesi, bir sıfır ölçülü küme farkıyla, ölçüleri $\frac12$ olan iki nokta üzerindeki birim dönüşümdür.
:::

::: solution exr:wmx-dense-family
*1'den 3'e.* Gösterge fonksiyonlarının ailesini alın. Germesi yoğundur ve $\langle U^n 1_B, 1_A \rangle = \mu(A \cap T^{-n}B)$'dir.

*3'ten 2'ye.* $b_n(f, g) = \langle U^n f, g \rangle - \int f \, d\mu \int \overline{g} \, d\mu$ olsun. Bu, $f$'ye göre doğrusal, $g$'ye göre eşlenik doğrusaldır ve $\lvert b_n(f, g) \rvert \le 2 \lVert f \rVert \lVert g \rVert$'dir. Demek ki germedeki bütün $f, g$ için $b_n(f, g) \to 0$ olur. $f, g \in L^2$ ve $0 < \varepsilon < 1$ olsun ve germede $\lVert f - f' \rVert < \varepsilon$ ve $\lVert g - g' \rVert < \varepsilon$ olan $f', g'$ alın. O zaman
$$ \lvert b_n(f, g) \rvert \le \lvert b_n(f', g') \rvert + \lvert b_n(f - f', g) \rvert + \lvert b_n(f', g - g') \rvert \le \lvert b_n(f', g') \rvert + 2 \varepsilon \lVert g \rVert + 2 (\lVert f \rVert + 1) \varepsilon . $$
Sol tarafın üst limiti, her $\varepsilon$ için, $\varepsilon$'un sabit bir katından büyük değildir.

*2'den 1'e.* $f = 1_B$ ve $g = 1_A$ alın.
:::

::: solution exr:wmx-simple
$f \circ T = \lambda f$ olsun. $\lvert \lambda \rvert = 1$ olduğundan $\lvert f \rvert$ fonksiyonu değişmezdir. Demek ki @thm:mps-ergodic-forms gereğince hemen her yerde sabittir ve bu sabit $0$ değildir.

Ayrıca $g \circ T = \lambda g$ olsun ve $g$, hemen her yerde $0$'a eşit bir fonksiyon olmasın. O zaman hemen her yerde $\lvert g \rvert = r > 0$'dır. $f \overline{g}$ fonksiyonu $(f \overline{g}) \circ T = \lambda \overline{\lambda} f \overline{g} = f \overline{g}$ eşitliğini sağlar, dolayısıyla bir $c$ sabitidir. $g$ ile çarpın: $r^2 f = c g$.
:::

::: solution exr:wmx-rotation-test
$T$ zayıf karıştırıcı ise @thm:wmx-forms teoreminin 4. biçimi gereğince bütün bu çarpımlar ergodiktir.

$T$ ergodik olsun ve zayıf karıştırıcı olmasın. @thm:wmx-eigenfunctions gereğince, sabit olmayan ve özdeğeri bir $\lambda$ olan bir $f$ özfonksiyonu vardır. Burada $\lambda \ne 1$'dir, çünkü ergodik bir sistemin değişmez fonksiyonları sabittir. @exr:wmx-simple gereğince $\lvert f \rvert = 1$ olduğunu varsayabiliriz. $\lambda = e^{2 \pi i \alpha}$ yazın.

$\alpha$ irrasyonel ise, ergodik olan $S = R_\alpha$'yı ve $F(x, y) = f(x) e^{-2 \pi i y}$'yi alın. O zaman $F(Tx, Sy) = \lambda f(x) e^{-2 \pi i \alpha} e^{-2 \pi i y} = F(x, y)$ olur. $F$ fonksiyonunun modülü $1$'dir ve $y$ üzerinden integrali $0$ olduğundan integrali $0$'dır. Demek ki değişmezdir ve sabit değildir, $T \times S$ de ergodik değildir.

$\alpha = p/q$ en sade biçimde ise, $\lambda \ne 1$ olduğundan $q \ge 2$'dir. $S$, $q$ noktalı devirli sistem ve $F(x, y) = f(x) e^{-2 \pi i p y / q}$ olsun. Bu, $q$ modülünde iyi tanımlıdır ve $T \times S$ altında değişmezdir. Modülü $1$'dir ve $y$ üzerinden toplamı $0$'dır. Demek ki $T \times S$ ergodik değildir.
:::

::: solution exr:wmx-doubling-orders
$T$ ikiye katlama dönüşümü olsun. Önce her $A_i$, aynı $s$ için, uzunluğu $2^{-s}$ olan dyadik aralıkların bir birleşimi olsun. O zaman $x \in T^{-n}A_i$ olması yalnızca $x$'in $n + 1, \dots, n + s$ numaralı ikili basamaklarına bağlıdır. $n_1 = 0$ olsun. Bütün $n_{i+1} - n_i$ boşlukları en az $s$ ise $T^{-n_i}A_i$ kümeleri farklı basamaklara bağlıdır. @prop:mps-digits gereğince basamaklar bağımsızdır, dolayısıyla
$$ m(A_1 \cap T^{-n_2}A_2 \cap \dots \cap T^{-n_k}A_k) = m(A_1) m(A_2) \cdots m(A_k) . $$
Şimdi $A_i$'ler Borel kümeleri ve $\varepsilon > 0$ olsun. @lem:indep-approximation gereğince bir $s$ ve uzunluğu $2^{-s}$ olan dyadik aralıkların, $m(A_i \mathbin{\triangle} A_i') < \varepsilon$ olan $A_i'$ birleşimleri vardır. Kümeleri birbiri ardınca değiştirin. $T$, $m$'yi koruduğundan sol taraf en çok $k \varepsilon$ kadar değişir ve sağ taraftaki çarpım da en çok $k \varepsilon$ kadar değişir. Demek ki en az $s$ olan bütün boşluklar için iki taraf arasındaki fark en çok $2k\varepsilon$'dur.

Tek yönlü bir Bernoulli kaydırması için aynı ispatı, basamakların yerine $x_n, \dots, x_{n+s-1}$ sembolleriyle kullanın. İki yönlü olan için $x_{-s}, \dots, x_s$'ye bağlı $A_i'$ kümelerini ve en az $2s + 1$ olan boşlukları alın.
:::

::: solution exr:wmx-blum-hanson
$\int f \, d\mu = 0$ olması için $\int f \, d\mu$ sabitini çıkarın. $b_m = \lvert \langle U^m f, f \rangle \rvert$ olsun. @prop:wmx-dense-family gereğince $b_m \to 0$ olur ve $b_m \le \lVert f \rVert^2$'dir. $U$ iç çarpımları koruduğundan $i \ge j$ için $\langle U^{n_i} f, U^{n_j} f \rangle = \langle U^{n_i - n_j} f, f \rangle$'dir. Demek ki
$$ \Big\lVert \frac1N \sum_{i=1}^{N} f \circ T^{n_i} \Big\rVert^2 \le \frac{1}{N^2} \sum_{i, j = 1}^{N} b_{\lvert n_i - n_j \rvert} . $$
$\varepsilon > 0$ olsun ve $m \ge K$ için $b_m < \varepsilon$ olan bir $K$ seçin. $n_i$ sayıları artan sırada farklı tam sayılardır, dolayısıyla $\lvert n_i - n_j \rvert \ge \lvert i - j \rvert$'dir. $\lvert i - j \rvert < K$ olan en çok $2KN$ çift vardır. Sağ taraf en çok $\frac{2K}{N} \lVert f \rVert^2 + \varepsilon$'dur ve üst limiti en çok $\varepsilon$'dur.
:::

::: solution exr:wmx-isometry
$T$ zayıf karıştırıcı olsun. $d : X \times X \to \mathbb{R}$ uzaklığı süreklidir ve $d(Tx, Ty) = d(x, y)$'dir. Demek ki $T \times T$'nin değişmez bir fonksiyonudur. @thm:wmx-forms gereğince bu çarpım ergodiktir, dolayısıyla $d$ hemen her yerde bir $c$ sabitine eşittir. $\{ (x, y) : d(x, y) \ne c \}$ kümesi açıktır. Boş değilse, boş olmayan açık kümelerin bir $V \times W$ çarpımını içerir ve bunun ölçüsü $\mu(V)\mu(W) > 0$'dır. Demek ki boştur ve her yerde $d = c$'dir. Köşegen üzerinde $d = 0$'dır, dolayısıyla $c = 0$'dır ve $X$ tek noktalıdır.
:::

::: solution exr:wmx-chacon-measure
1. $h_0 = 1 = \frac12 (3 - 1)$'dir. $h_n = \frac12 (3^{n+1} - 1)$ ise $3h_n + 1 = \frac12 (3^{n+2} - 3 + 2) = \frac12 (3^{n+2} - 1) = h_{n+1}$ olur. $a$, birinci aralığın uzunluğu olsun. $n$ kulesinden $n + 1$ kulesine adım, uzunluğu $3^{-n-1} a$ olan bir ara kat ekler. $n \ge 0$ üzerinden toplam $a (\frac13 + \frac19 + \cdots) = \frac{a}{2}$'dir. $a = \frac23$ için bütün uzayın ölçüsü $\frac23 + \frac13 = 1$'dir.
2. $n$ adımında ara katların uzunluğu $3^{-n-1}$'dir. Demek ki bütün uzayın ölçüsü $1 + \sum_{n \ge 0} s_n 3^{-n-1}$'dir ve ancak ve ancak $\sum_n s_n 3^{-n} < \infty$ ise sonludur. $s_n = h_n$ ise $h_{n+1} = 4 h_n$ ve $s_n = 4^n$ olur. $(\frac43)^n$ terimleri $0$'a bile yakınsamaz, dolayısıyla ölçü sonsuzdur. O zaman dönüşüm, sonsuz bir değişmez ölçüsü olan bir dönüşümdür.
:::

::: solution exr:wmx-halmos
Bütün ifadeler sıfır ölçülü kümeler farkıyladır. $G$ içinde $T_j \to T$ ise $m(T_j^{-1}A \mathbin{\triangle} T^{-1}A) = m(A \mathbin{\triangle} T_jT^{-1}A) = m(T(T^{-1}A) \mathbin{\triangle} T_j(T^{-1}A)) \to 0$ olur. Tümevarımla her $n \ge 1$ için $m(T_j^{-n}A \mathbin{\triangle} T^{-n}A) \to 0$ olur, çünkü $T_j^{-n}A$ ile $T_j^{-1}(T^{-(n-1)}A)$, ölçüsü $m(T_j^{-(n-1)}A \mathbin{\triangle} T^{-(n-1)}A)$ olan bir küme kadar farklıdır. Demek ki bütün $C, D$ Borel kümeleri ve her $n$ için $T \mapsto m(C \cap T^{-n}D)$, $G$ üzerinde süreklidir. Topoloji bir metrikten gelir, dolayısıyla diziler yeter.

*Madde 1.* $C_1, C_2, \dots$, uçları rasyonel olan $[a, b)$ aralıklarının sonlu birleşimleri olsun. $r \ge 1$ için $O_r$, şu koşulu sağlayan bir $n \ge 1$'in bulunduğu $T \in G$'lerin kümesi olsun:
$$ \lvert m(C_i \cap T^{-n}C_j) - m(C_i)m(C_j) \rvert < \tfrac1r \qquad \text{şunların her biri için: } i, j \le r . $$
$O_r$, açık kümelerin $n$ üzerinden bir birleşimidir, dolayısıyla açıktır. $\bigcap_r O_r$'nin zayıf karıştırıcı dönüşümlerin kümesi olduğunu gösteririz.

$T$ zayıf karıştırıcı olsun. @thm:wmx-forms teoreminin 2. biçimi gereğince $r^2$ eşitsizliğin her biri, yoğunluğu $0$ olan bir kümenin dışındaki bütün $n$ için sağlanır. Demek ki bir $n$ hepsini birden sağlar ve $T \in O_r$'dir.

$n_r$ sayılarıyla her $r$ için $T \in O_r$ olsun. O zaman listedeki bütün $C, D$ kümeleri için $\langle U^{n_r} 1_D, 1_C \rangle \to m(C)m(D)$ olur. Uçları rasyonel olan aralıklar $\emptyset$ ile birlikte bir π-sistemi oluşturur, dolayısıyla @lem:wmx-pi-dense gereğince $1_C$ fonksiyonları yoğun bir alt uzay gerer ve @exr:wmx-dense-family çözümündeki gibi bütün $f, g \in L^2$ için $\langle U^{n_r} f, g \rangle \to \int f \, dm \int \overline{g} \, dm$ olur. $f$, özdeğeri $\lambda$ olan bir özfonksiyon olsun. O zaman $\lvert \langle U^{n_r} f, f \rangle \rvert = \lvert \lambda^{n_r} \rvert \lVert f \rVert^2 = \lVert f \rVert^2$'dir, dolayısıyla $\lvert \int f \, dm \rvert^2 = \lVert f \rVert^2$ olur. Bu, $f$ ve $1$ için Cauchy-Schwarz eşitsizliğinde eşitliktir, dolayısıyla $f$ sabittir. @thm:wmx-eigenfunctions gereğince $T$ zayıf karıştırıcıdır.

*Madde 2.* $T \in G$, $A_1, \dots, A_l$ Borel kümeleri ve $\varepsilon > 0$ olsun. Bütün $i$ için $m(SA_i \mathbin{\triangle} TA_i) < \varepsilon$ olan zayıf karıştırıcı bir $S \in G$ ararız. @lem:indep-approximation gereğince, $\varepsilon$'un küçük bir parçası pahasına, $A_i$'lerin yerine dyadik aralıkların birleşimlerini koyabiliriz. Demek ki, $\varepsilon$ yerine $\varepsilon / q$ ile, aynı $2^{-s}$ uzunluğundaki $q = 2^s$ dyadik aralığı, yani $I_1, \dots, I_q$'yu ele almak yeter. Yine $\varepsilon$ yazarız.

*Aralıkların bir permütasyonu.* $0 < \delta < 1$ olsun. $TI_i$ kümeleri $[0, 1)$'i ölçüsü $\frac1q$ olan parçalara böler. Büyük $t$ için, birleşimi $[0, 1)$ olan, her biri uzunluğu $2^{-t}$ olan dyadik aralıkların bir birleşimi olan ve $m(E_i \mathbin{\triangle} TI_i) < \delta$ koşulunu sağlayan ayrık $E_1, \dots, E_q$ kümeleri vardır. Bunları elde etmek için $TI_i$ kümelerine yaklaşın. Birkaç yaklaşımda birden bulunan her aralığı bunların ilkine, hiçbirinde bulunmayan aralıkları $E_1$'e verin. $E_i$'nin ölçüsü ile $\frac1q$ arasındaki fark $\delta$'dan küçüktür. Her birinin ölçüsü $\frac1q$ olana kadar, uzunluğu $2^{-t}$ olan aralıkları fazla büyük kümelerden fazla küçük kümelere taşıyın. Taşınan aralıkların toplam ölçüsü en çok $q\delta$'dır, dolayısıyla artık $m(E_i \mathbin{\triangle} TI_i) < (q + 1)\delta$'dır. $p = 2^t$ olsun. Her $I_i$ ve her $E_i$, $p/q$ küçük aralıktan oluşur. Demek ki $p$ küçük aralığın, ötelemelerle, her $i$ için $QI_i = E_i$ olan bir $Q$ permütasyonu vardır.

*Tek bir döngü.* İki küçük $J, J'$ aralığı $Q$'nun farklı döngülerinde ise ve $QJ$ ile $QJ'$ görüntülerinin yerlerini değiştirirsek iki döngü bir olur. $J$ ve $J'$ aynı $I_i$'de ise $QI_i$ değişmez. Olanaklı olduğu sürece bunu yapın. Sonunda her $I_i$ yalnızca bir döngüyle kesişir, dolayısıyla en çok $q$ döngü vardır. Bunları en çok $q - 1$ yer değiştirmeyle daha birleştirin. Her yer değiştirme $Q$'yu ölçüsü $2/p$ olan bir küme üzerinde değiştirir, dolayısıyla $m(QI_i \mathbin{\triangle} E_i) \le 4q/p$'dir. Küçük $\delta$ ve büyük $t$ için, tek döngüsü olan ve $m(QI_i \mathbin{\triangle} TI_i) < \varepsilon / 2$ olan bir $Q$ elde ederiz. Küçük aralıkları, $0 \le j < p - 1$ için $QJ_j = J_{j+1}$ ve $QJ_{p-1} = J_0$ olacak biçimde numaralayın.

*Bir kule.* $S_0$ Chacon dönüşümü olsun. $G$'dedir, zayıf karıştırıcıdır, dolayısıyla ergodiktir ve $m$'nin atomu yoktur. $\eta > 0$ olsun. @thm:prc-rokhlin gereğince, $D, S_0D, \dots, S_0^{p-1}D$ ayrık ve birleşimlerinin ölçüsü $1 - \eta$'nın üstünde olacak biçimde bir $D$ kümesi vardır. O zaman $\frac{1 - \eta}{p} < b \le \frac1p$ olmak üzere $m(D) = b$'dir. Şu olguyu kullanırız: $m(E) = m(F) > 0$ olan $E, F$ Borel kümeleri için, sıfır ölçülü kümeler farkıyla $E$'nin $F$ üzerine, $m$'yi koruyan ve tersiyle birlikte ölçülebilir olan birebir bir dönüşümü vardır. İspat için $F = [0, m(E))$ almak yeter. $g(x) = m(E \cap [0, x))$ olsun. Bu fonksiyon süreklidir ve zayıf anlamda artandır ve $0 \le u \le m(E)$ için $m(E \cap \{g < u\}) = u$'dur, dolayısıyla $g$, $E$ üzerindeki $m$'yi $F$ üzerindeki $m$'ye taşır. $g$'nin sabit olduğu aralıklar sayılabilir çokluktadır ve $E$ ile kesişimleri sıfır ölçülü kümelerdir. $E$'nin geri kalanında $g$ fonksiyonu birebirdir. @lem:mps-inverse gereğince bir sıfır ölçülü kümeyi daha dışarıda bırakabiliriz ve o zaman görüntü bir Borel kümesidir ve ters dönüşüm ölçülebilirdir.

$J' \subseteq J_0$, uzunluğu $b$ olan bir aralık ve $\varphi : D \to J'$ böyle bir dönüşüm olsun. $x \in D$ ve $0 \le j < p$ için $\varphi(S_0^j x) = Q^j \varphi(x)$ koyun. Bu, kuleyi $Q^jJ' \subseteq J_j$ kümelerinin birleşimi üzerine taşır. $[0, 1)$'in geri kalanının ölçüsü iki yanda aynıdır ve orada $\varphi$'yi aynı türden bir dönüşümle genişletiriz. Demek ki $\varphi \in G$'dir. $S = \varphi S_0 \varphi^{-1}$ olsun. $\varphi$ dönüşümü, $S_0$'ın sisteminden $S$'nin sistemine bir çarpan dönüşümüdür, dolayısıyla $S$ zayıf karıştırıcıdır (@exr:wmx-factor). $j < p - 1$ olan $Q^jJ'$ üzerinde $S = Q$'dur. Demek ki $S$ ve $Q$, ölçüsü en çok $\eta + \frac1p$ olan bir küme üzerinde farklıdır ve $m(SI_i \mathbin{\triangle} QI_i) \le 2 (\eta + \frac1p)$'dir. Küçük $\eta$ ve büyük $t$ için bu $\varepsilon / 2$'den küçüktür ve $m(SI_i \mathbin{\triangle} TI_i) < \varepsilon$ olur.
:::

::: solution exr:wmx-chacon-centralizer
$n$ kulesinin en alt katı için $b_n = [0, w_n)$ yazın. Bu, $b_n^1, b_n^2, b_n^3$ üçte birlerinin ayrık birleşimidir ve $b_n^1 = b_{n+1}$'dir. Hemen hemen her $x$ noktasının bütün $t \in \mathbb{Z}$ için bir $(T^t x)$ yörüngesi vardır ve yalnızca böyle noktaları kullanırız. Adı, $T^t x \in B = [0, \frac23)$ olan $t$ anlarında $0$, diğer anlarda $1$ olan dizidir. $x$, $n$ kulesinden en alttan en üste geçerken $B_n$ kelimesini okur. Böyle iki geçiş arasında kulenin dışında $0$ ya da $1$ adım geçirir, çünkü her $B_{m+1} = B_mB_m1B_m$, aralarında $0$ ya da $1$ tane $1$ sembolü olan $B_n$ kelimelerinin bir listesidir. Demek ki bir noktanın $b_n$'ye iki farklı uğraması arasında en az $h_n$ adım vardır.

*Kelimedeki değişiklikler.* $n \ge 1$ için $B_n$ kelimesi, aralarında $0$ ya da $1$ tane $1$ sembolü olan $0010$ kelimelerinden oluşur. Demek ki ardışık herhangi dört sembol bir $1$ içerir ve hiçbir iki $1$ komşu olmadığından bir $0$ içerir. Buradan, $B_n$'nin ardışık $l$ sembolü arasında, sembolleri farklı olan en az $\frac l4 - 1$ komşu çifti vardır.

*Adım 1: kaydırılmış kelimeler hiçbir zaman uymaz.* $c = \inf_{j \ge 1} m(B \mathbin{\triangle} T^{-j}B)$'nin pozitif olduğunu ileri sürüyoruz. Tek bir $j$ için ölçü pozitiftir. Yoksa $B$, bir sıfır ölçülü küme farkıyla $T^j$ altında değişmez olurdu; ama $T^j$, @exr:wmx-power-weak gereğince zayıf karıştırıcıdır, dolayısıyla ergodiktir ve $m(B) = \frac23$'tür. Geriye, büyük $j$ için ölçüyü alttan sınırlamak kalır. $k$, $h_k \ge j$ olan en küçük sayı olsun. O zaman $j \ge h_{k-1} + 1 > \frac13 h_k$'dir. $1 \le r \le j - 1$ olan ve $B_k$'nin $r - 1$ ve $r$ yerlerindeki sembolleri farklı olan bir $r$ alın. @ex:wmx-chacon gereğince $T^j$ dönüşümü, $k$ kulesinin $h_k - j + r$ katının bir yarısını $r$ katına, öbür yarısını $r - 1$ katına gönderir. İkisinden biri $B$'dedir, öbürü değildir. Demek ki $h_k - j + r$ katının bir yarısı, kendi sembolü ne olursa olsun, $B \mathbin{\triangle} T^{-j}B$'dedir. Böyle en az $\frac j4 - 1$ tane $r$ vardır, dolayısıyla
$$ m(B \mathbin{\triangle} T^{-j}B) \ge \tfrac12 w_k \left( \tfrac j4 - 1 \right) \ge \tfrac{1}{24} h_k w_k - \tfrac12 w_k \ge \tfrac{1}{36} - \tfrac12 w_k . $$
Son sınır $h_kw_k = 1 - 3^{-k-1} \ge \frac23$ olduğunu kullanır. $j \to \infty$ için $w_k \to 0$ olur. Demek ki infimum pozitiftir.

*Adım 2: üç pencere.* $n \ge 1$ ile $h = h_n$ olsun, $y$ bir nokta ve $M \ge 0$ olsun. $y$'nin adından $[0, h)$, $[h, 2h)$ ve $[2h + 1, 3h + 1)$ anlarındaki kelimeleri kesip alın. Birinci ile ikincinin en çok $M$ yerde farklı olduğunu, ikinci ile üçüncünün de öyle olduğunu varsayalım. $\lvert k \rvert \le 4M + 5$ olan bir $k$ için $y \in T^k b_n$ olduğunu ileri sürüyoruz.

$t_1$, $T^t y \in b_n$ olan ilk $t \ge 0$ anı olsun. O zaman $t_1 \le h$'dir. $t_0 < t_1 < t_2$, $b_n$'ye ardışık uğrama anları olsun; $s_0, s_1 \in \{0, 1\}$ olmak üzere $t_1 - t_0 = h + s_0$ ve $t_2 - t_1 = h + s_1$ olsun.

$s_1 = 1$ olsun. $0 \le u < h - t_1$ olan $t_1 + u$ anında nokta, $n$ kulesinin $u$ yerindedir. $h$ adım daha sonra, $u \ge 1$ ise, $u - 1$ yerindedir. Demek ki ilk iki pencere en azından $B_n(u) \ne B_n(u - 1)$ olan her $u$'da farklıdır ve bunlardan en az $\frac14 (h - t_1) - 1$ tane vardır. Buradan $h - t_1 \le 4M + 4$ çıkar. $y = T^{-t_0}(T^{t_0}y)$ noktası, $k = -t_0 = h + s_0 - t_1 \le 4M + 5$ ile $T^kb_n$'dedir.

$s_1 = 0$ olsun. $h - t_1 \le u \le h - 2$ olan ve ikinci pencerede bulunan $t_1 + u$ anında nokta $u$ yerindedir. $h + 1$ adım daha sonra $u + 1$ yerindedir. Demek ki son iki pencere en azından $B_n(u) \ne B_n(u + 1)$ olan böyle her $u$'da farklıdır ve bunlardan en az $\frac14 t_1 - 1$ tane vardır. Buradan $t_1 \le 4M + 4$ çıkar ve $k = -t_1$'dir.

*Adım 3: $S$, $b_n^1$'i yörünge boyunca taşır.* Bir $t \in \mathbb{Z}$ için $ST^t = T^tS$'nin bozulduğu sıfır ölçülü kümeyi çıkarın. $D = S^{-1}B$ olsun. @lem:wmx-full-level ispatındaki gibi, $n$ kulesinin katlarının $\varepsilon_n = m(D \mathbin{\triangle} D_n) \to 0$ olan $D_n$ birleşimleri vardır. $C_n$, $D_n$'deki katların yerlerinde $0$, diğer yerlerde $1$ olan, $h_n$ uzunluğundaki kelime olsun. $x \in b_n$ için $e(x)$, $T^t x \in D$ ve $T^t x \in D_n$'den yalnız birinin sağlandığı $t \in [0, h_n)$'lerin sayısı olsun. $T^t x \in D$, $T^t Sx \in B$ demek olduğundan bu, $Sx$'in $[0, h_n)$ üzerindeki adının $C_n$'den farklı olduğu yerlerin sayısıdır. $e$'nin $b_n$ üzerindeki integrali en çok $\varepsilon_n$'dir. Demek ki $e(x) > \sqrt{\varepsilon_n} \, h_n$ yalnızca ölçüsü en çok $\sqrt{\varepsilon_n} / h_n \le 2 \sqrt{\varepsilon_n} \, w_n$ olan bir küme üzerinde sağlanır.

Bir $x \in b_n^1$ noktası $0$, $h_n$ ve $2h_n + 1$ anlarında $b_n$'dedir. $G_n$, üç $x' = x, T^{h_n}x, T^{2h_n + 1}x$ noktasının hepsinin $e(x') \le \sqrt{\varepsilon_n} \, h_n$ eşitsizliğini sağladığı $x \in b_n^1$'lerin kümesi olsun. O zaman
$$ m(b_n^1 \setminus G_n) \le 6 \sqrt{\varepsilon_n} \, w_n . $$
$x \in G_n$ için $y = Sx$'in Adım 2'deki üç penceresinin hepsi $C_n$'ye yakındır, dolayısıyla bunlardan herhangi ikisi en çok $2 \sqrt{\varepsilon_n} \, h_n$ yerde farklıdır. Buradan $\lvert k \rvert \le r_n = 8 \sqrt{\varepsilon_n} \, h_n + 5$ ile $Sx \in T^k b_n$ çıkar. $r_n / h_n \to 0$ olur. $2r_n < h_n$ olduğundan, büyük $n$ için $k = k_n(x)$ sayısı biriciktir.

*Adım 4: sayı bütün $x \in G_n$ için aynıdır.* $x, x' \in G_n$'nin sayıları $j \ge 1$ olmak üzere $k$ ve $k + j$ olsun. $0 \le t + k < h_n$ olan bir $t \in [0, h_n)$ anında $Sx$'in adındaki sembol $B_n(t + k)$'dir. Demek ki, en çok $\sqrt{\varepsilon_n} \, h_n$ tanesi dışında, bütün bu $t$'ler için $C_n(t) = B_n(t + k)$'dir. Aynısı $k + j$ için de geçerlidir. $u = t + k$ ile, en çok $2 \sqrt{\varepsilon_n} \, h_n + r_n$ tanesi dışında, bütün $u \in [0, h_n - j)$ için $B_n(u) = B_n(u + j)$ elde ederiz. Bu istisnaların katları, en üstteki $j \le 2r_n$ kat ve geriye kalan $R_n$, $B \mathbin{\triangle} T^{-j}B$'yi örter. Demek ki
$$ c \le m(B \mathbin{\triangle} T^{-j}B) \le w_n \left( 2 \sqrt{\varepsilon_n} \, h_n + 3 r_n \right) + 3^{-n-1} . $$
Sağ taraf $0$'a yakınsar. Demek ki büyük $n$ için bu olanaksızdır ve $k_n(x) = k_n$, $G_n$ üzerinde sabittir.

*Adım 5: sayı $n$'ye bağlı değildir.* Büyük $n$ için $G_n$ ve $G_{n+1}$ kümelerinin ortak bir $x$ noktası vardır. İkisi de $b_n^1 = b_{n+1}$'dedir, $G_n$ kümesi onu $6 \sqrt{\varepsilon_n} \, w_n$ ölçüsü farkıyla doldurur ve $m(G_{n+1})$, $\frac19 w_n$'ye yakındır. O zaman $T^{-k_n}Sx \in b_n$ ve $T^{-k_{n+1}}Sx \in b_{n+1} \subseteq b_n$'dir. Demek ki $k_n - k_{n+1}$ ya $0$'dır ya da modülü en az $h_n$'dir. Ama $\lvert k_n \rvert + \lvert k_{n+1} \rvert \le r_n + r_{n+1}$'dir ve $h_{n+1} \le 4h_n$ olduğundan bu, büyük $n$ için $h_n$'den küçüktür. Demek ki $k_n = k_{n+1}$'dir ve bütün büyük $n$ için $k_n = k$ olan bir $k$ sayısı vardır.

*Adım 6: $S = T^k$.* $x \in G_n$ ve $\lvert k \rvert \le i < h_n - \lvert k \rvert$ olsun ve $z = T^ix$ olsun. O zaman $Sz = T^iSx \in T^{i+k}b_n$ ve $T^kz = T^{i+k}x \in T^{i+k}b_n$ olur. Bu küme $n$ kulesinin tek bir katıdır, dolayısıyla $\lvert Sz - T^kz \rvert < w_n$'dir. Bu türden $z$ noktaları, ölçüsü şu olan bir $E_n$ kümesi oluşturur:
$$ (h_n - 2 \lvert k \rvert) \, m(G_n) \ge (h_n - 2 \lvert k \rvert) \left( \tfrac13 - 6 \sqrt{\varepsilon_n} \right) w_n \to \tfrac13 . $$
Sonsuz çoklukta $E_n$'de bulunan noktaların kümesinin ölçüsü en az $\frac13$'tür ve onun üzerinde $Sz = T^kz$ sağlanır. $S$ ile $T$ değişmeli ve $T$ birebir olduğundan, $\{ z : Sz = T^kz \}$ kümesi bir sıfır ölçülü küme farkıyla $T$ altında değişmezdir. $T$ ergodiktir, dolayısıyla kümenin ölçüsü $1$'dir.
:::

::: solution exr:wmx-chacon-compute
@sec:wmx-computing kısmındaki `Correlation` fonksiyonunu kullanın. $1, 4, 13, 40, 121, 364, 1093$ yüksekliklerinde program $\frac13, \frac49, \frac{13}{27}, \frac{40}{81}, \frac{121}{243}, \frac{364}{729}, \frac{1093}{2187}$ verir. Bunlar @eq:wmx-peaks içindeki $\frac12 (1 - 3^{-n-1})$ değerleridir.

$1 \le n \le 2000$ için $\frac49$'a uzaklık, $n$'nin $41$ değerinde $\frac{1}{20}$'den büyüktür. $123$'e kadar bunlar $1, 9, 27, 41, 42, 54, 81, 108, 120, 121, 122, 123$'tür. $124$'ten $366$'ya kadar $162, 216, 243, 270, 324, 363, 364, 365, 366$'dır. $366$'nın üstünde $1092$, $1093$, $1094$, $1095$ ve $27$'nin $16$ katıdır. En büyük değer, $n = 729$'da $\frac{1214}{2187} = 0.5551$'dir; demek ki yüksekliklerdeki değerler $\frac49$'dan uzak kalır, ama en büyük değerler onlar değildir. $n = 1095 = h_6 + 2$'de değer $0.3890$'dır, $n = 1$'den sonraki en küçük değerdir. $1 \le n \le 2000$ için ortalama uzaklık $0.0145$'tir.
:::

::: solution exr:wmx-lean
```lean
import Mathlib.Dynamics.Ergodic.Ergodic
import Mathlib.MeasureTheory.Measure.Prod

open MeasureTheory

theorem ergodic_of_ergodic_prod {X : Type*} [MeasurableSpace X]
    {μ : Measure X} [IsProbabilityMeasure μ] {T : X → X}
    (hT : MeasurePreserving T μ μ)
    (h : Ergodic (Prod.map T T) (μ.prod μ)) : Ergodic T μ := by
  refine Ergodic.of_preimage_eq hT fun A hA hinv => ?_
  have hinv' : Prod.map T T ⁻¹' (A ×ˢ Set.univ) = A ×ˢ Set.univ := by
    rw [Set.preimage_prod_map_prod, hinv, Set.preimage_univ]
  have h01 := h.prob_eq_zero_or_one
    (hA.prod MeasurableSet.univ).nullMeasurableSet (by rw [hinv'])
  rw [Measure.prod_prod, measure_univ, mul_one] at h01
  rw [Filter.eventuallyEmptyOrUniv_iff']
  rcases h01 with h0 | h1
  · exact Or.inl (ae_eq_empty.2 h0)
  · exact Or.inr (ae_eq_univ.2 ((prob_compl_eq_zero_iff hA).2 h1))
```

İlk satır iddiayı $T^{-1}A = A$ olan ölçülebilir kümelere indirger. İspat $A \times X$ kümesini test eder. $T^{-1}A = A$ ise bu küme $T \times T$ altında değişmezdir (`hinv'`) ve ölçülebilirdir. $T \times T$'nin ergodikliği, kümenin ölçüsünün $0$ ya da $1$ olduğunu verir (`h01`). Bu ölçü $\mu(A) \mu(X) = \mu(A)$'dır. Son satırlar iki durumu çevirir: ölçüsü $0$ olan bir küme hemen her yerde $\emptyset$'ye, ölçüsü $1$ olan bir küme $X$'e eşittir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
