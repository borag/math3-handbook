---
title: "Zayıf karıştırma"
source: content/N16-ergodic-theory/04-mixing/04-wmx-weak.md
source_hash: "a9d67371"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortalamaların limiti ile bütün terimlerin limiti arasında, seyrek bir zaman kümesini dışarıda bıraktığınız bir ara durum vardır. $\frac1N \lvert J \cap [0, N) \rvert \to 0$ ise bir $J \subseteq \{0, 1, 2, \dots\}$ kümesinin yoğunluğu $0$'dır. Karelerin yoğunluğu $0$'dır, çünkü en çok $\sqrt N + 1$ tanesi $N$'den küçüktür. Yoğunluğu $0$ olan iki kümenin birleşiminin yoğunluğu $0$'dır.

::: definition def:wmx-density (Yoğunlukta yakınsama)
Karmaşık sayılardan oluşan bir $(a_n)$ dizisi verilsin. Yoğunluğu $0$ olan bir $J$ kümesi, $n \notin J$ ile $n \to \infty$ iken $a_n \to a$ olacak biçimde varsa, dizinin **yoğunlukta yakınsama** (convergence in density) anlamında limiti $a$'dır.
:::

::: lemma lem:wmx-density-one (Ortalamalar ve yoğunluk)
$(a_n)$ karmaşık sayılardan oluşan bir dizi olsun.

1. $\frac1N \sum_{n<N} \lvert a_n \rvert \to 0$ ise yoğunlukta $a_n \to 0$ olur.
2. $(a_n)$ sınırlı ise ve yoğunlukta $a_n \to 0$ ise $\frac1N \sum_{n<N} \lvert a_n \rvert \to 0$ olur.
3. $(a_n)$ sınırlı ise ikisi de $\frac1N \sum_{n<N} \lvert a_n \rvert^2 \to 0$ olmasına denktir.
:::

::: proof
1. $m \ge 1$ için $D_m = \{ n : \lvert a_n \rvert \ge \frac1m \}$ olsun. O zaman $\frac1N \lvert D_m \cap [0, N) \rvert \le m \cdot \frac1N \sum_{n<N} \lvert a_n \rvert$'dir, dolayısıyla $D_m$'nin yoğunluğu $0$'dır. Ayrıca $D_1 \subseteq D_2 \subseteq \cdots$'dir. Bütün $N \ge N_m$ için $\lvert D_m \cap [0, N) \rvert \le N/m$ olan $0 < N_1 < N_2 < \cdots$ tam sayıları seçin. $J$, $D_m \cap [N_m, N_{m+1})$ kümelerinin birleşimi olsun. $N_m \le N < N_{m+1}$ ise $J \cap [0, N) \subseteq D_m$'dir, dolayısıyla $J$'nin $N$'den küçük en çok $N/m$ elemanı vardır. Buradan $J$'nin yoğunluğunun $0$ olduğu çıkar. $n \notin J$ ve $n \ge N_m$ ise $n$, $j \ge m$ olan bir $[N_j, N_{j+1})$ içindedir ve $D_j$'de değildir, dolayısıyla $\lvert a_n \rvert < \frac1j \le \frac1m$ olur.
2. $\lvert a_n \rvert \le C$ olsun ve $J$, yoğunluğu $0$ olan küme olsun. $n \in J$ olan terimler ortalamaya en çok $\frac{C}{N} \lvert J \cap [0, N) \rvert$ ekler. Diğer terimler $0$'a yakınsar, ortalamaları da öyle.
3. Yoğunlukta $a_n \to 0$ olması ancak ve ancak yoğunlukta $\lvert a_n \rvert^2 \to 0$ ise geçerlidir. 1'i ve 2'yi iki diziye de uygulayın.
:::

@fig:wmx-density içindeki dizi $0$'a yalnızca yoğunlukta yakınsar. 2. madde bir sınır gerektirir. Karelerde $a_n = n$ ve diğer yerlerde $a_n = 0$ ise $n < N$ üzerinden ortalama yaklaşık $\frac13 \sqrt N$'dir.

::: figure fig:wmx-density {fig=n16-wmx-density width=0.9}
$n < 100$ için, karelerde $a_n = 1$ ve diğer yerlerde $a_n = 0$ olan dizi. Çizgi, dizinin $\frac1N \sum_{n<N} a_n$ ortalamalarını gösterir.
:::

::: definition def:wmx-weak (Zayıf karıştırıcı sistem)
Bir sisteme, bütün $A, B \in \mathcal{B}$ için şu koşulu sağlıyorsa **zayıf karıştırıcı sistem** (weakly mixing system) denir:
$$ \frac1N \sum_{n=0}^{N-1} \lvert \mu(A \cap T^{-n}B) - \mu(A)\mu(B) \rvert \to 0 . $$ {#eq:wmx-weak}
$T$ zayıf karıştırıcıdır da deriz.
:::

Karıştırıcı bir sistem zayıf karıştırıcıdır, çünkü $0$'a yakınsayan bir dizinin ortalamaları $0$'a yakınsar. @prop:wmx-cesaro önermesinin 4. biçimi gereğince zayıf karıştırıcı bir sistem ergodiktir.

::: theorem thm:wmx-forms (Zayıf karıştırmanın beş biçimi)
Tersinir olsun ya da olmasın, standart olsun ya da olmasın, her sistem için aşağıdakiler denktir.

1. $T$ zayıf karıştırıcıdır.
2. Bütün $A, B \in \mathcal{B}$ için yoğunlukta $\mu(A \cap T^{-n}B) \to \mu(A)\mu(B)$ olur.
3. $T \times T$, $\mu \times \mu$ için zayıf karıştırıcıdır.
4. Her ergodik $(Y, \mathcal{C}, \nu, S)$ sistemi için $T \times S$ ergodiktir.
5. $T \times T$, $\mu \times \mu$ için ergodiktir.
:::

::: proof
*1'den 2'ye.* Bu, @lem:wmx-density-one lemmasının 1. maddesidir.

*2'den 3'e.* $(A \times B) \cap (T \times T)^{-n}(C \times D)$ kümesinin ölçüsü $\mu(A \cap T^{-n}C) \, \mu(B \cap T^{-n}D)$'dir. İki çarpan da yoğunluğu $0$ olan bir kümenin dışında yakınsar. İki kümenin birleşiminin dışında çarpım $\mu(A)\mu(C)\mu(B)\mu(D)$'ye yakınsar. $V = U_{T \times T}$ olsun. Lemmanın 2. maddesi gereğince $F = 1_{C \times D}$ ve $G = 1_{A \times B}$ için, integraller $\mu \times \mu$'ye göre olmak üzere, $\lvert \langle V^n F, G \rangle - \int F \int \overline{G} \rvert$'nin ortalamaları $0$'a yakınsar. Bu, doğrusal bileşimlere geçer. Dikdörtgenler yoğun bir alt uzay gerer (@lem:wmx-pi-dense) ve @prop:wmx-cesaro ispatındaki gibi limit bütün $F, G \in L^2(\mu \times \mu)$ için geçerlidir.

*3'ten 4'e.* $A \times X$ ve $C \times X$ kümeleri için 3. biçim @eq:wmx-weak koşulunu verir, dolayısıyla $T$ zayıf karıştırıcıdır. $A, C \in \mathcal{B}$ ve $B, D \in \mathcal{C}$ için $a_n = \mu(A \cap T^{-n}C)$ ve $a = \mu(A)\mu(C)$, ayrıca $c_n = \nu(B \cap S^{-n}D)$ ve $c = \nu(B)\nu(D)$ olsun. O zaman $\frac1N \sum_{n<N} a_n c_n - ac$, $\frac1N \sum_{n<N} (a_n - a) c_n$ ile $a \big( \frac1N \sum_{n<N} c_n - c \big)$'nin toplamıdır. Birinci terim $0$'a yakınsar, çünkü $0 \le c_n \le 1$'dir ve $T$ zayıf karıştırıcıdır. İkincisi $0$'a yakınsar, çünkü $S$ ergodiktir. @lem:wmx-pi-dense ve @prop:wmx-cesaro önermesinin 3. biçimi gereğince $T \times S$ dönüşümü ergodiktir.

*4'ten 5'e.* Tek noktalı sistem ergodiktir, dolayısıyla 4 önce $T$'nin ergodik olduğunu söyler. Şimdi $S = T$ alın.

*5'ten 1'e.* $a_n = \mu(A \cap T^{-n}B)$ ve $a = \mu(A)\mu(B)$ olsun. $T \times T$ ve $A \times X, B \times X$ kümeleri için @prop:wmx-cesaro önermesinin 4. biçimi $\frac1N \sum_{n<N} a_n \to a$ verir. $A \times A, B \times B$ kümeleri için $\frac1N \sum_{n<N} a_n^2 \to a^2$ verir. Kareyi açın: $(a_n - a)^2$'nin ortalamaları $a^2 - 2a \cdot a + a^2 = 0$'a yakınsar. @lem:wmx-density-one lemmasının 3. maddesi gereğince $\lvert a_n - a \rvert$'nin ortalamaları $0$'a yakınsar.
:::

$F$ ve $G$ yalnızca birinci noktaya bağlı ise 2'den 3'e adım, zayıf karıştırıcı bir sistemde şunu söyler:
$$ \frac1N \sum_{n=0}^{N-1} \Big\lvert \langle U^n f, g \rangle - \int f \, d\mu \int \overline{g} \, d\mu \Big\rvert \to 0 \qquad \text{şu fonksiyonların her biri için: } f, g \in L^2(\mu) . $$ {#eq:wmx-weak-functions}

Adım, iki farklı zayıf karıştırıcı sistem için de aynı biçimde işler, dolayısıyla onların çarpımı zayıf karıştırıcıdır.

::: example ex:wmx-rotation-square (Bir dönme ile kendisinin çarpımı)
$\alpha$ irrasyonel olsun. $R_\alpha \times R_\alpha$ dönüşümü $x - y$ farkını korur, dolayısıyla her yörünge simidin, eğimi $1$ olan bir doğrusu üzerinde kalır (@fig:wmx-product). $\{ (x, y) : x - y \in [0, \frac12) \}$ kümesi değişmezdir ve ölçüsü $\frac12$'dir. Demek ki, @pit:mps-product uyarısının bir fonksiyonla gösterdiği gibi, $R_\alpha$ ergodiktir ve zayıf karıştırıcı değildir.
:::

::: figure fig:wmx-product {fig=n16-wmx-product width=0.95}
Simitte bir yörüngenin ilk $120$ noktası. Solda: $\alpha = \sqrt2 - 1$ ile $R_\alpha \times R_\alpha$ altında $x - y = 0.3$ doğrusu üzerinde kalırlar. Sağda: $\beta = \sqrt3 - 1$ ile $R_\alpha \times R_\beta$ altında simide yayılırlar.
:::

::: example ex:wmx-swap (Dönüşümlü iki durum)
$P$'nin satırları $(0, 1)$ ve $(1, 0)$ olsun, dolayısıyla $\pi = (\frac12, \frac12)$'dir. Ölçü, $0101\dots$ ve $1010\dots$ dizilerinin üzerindedir ve kaydırma bu iki dizinin yerlerini değiştirir. $P$ indirgenemezdir, dolayısıyla sistem ergodiktir. Ama $\mu([0] \cap \sigma^{-n}[0])$, $n$ çift sayı ise $\frac12$, tek sayı ise $0$'dır. $\frac14$'e uzaklık her zaman $\frac14$'tür, dolayısıyla sistem zayıf karıştırıcı değildir. Hemen her yerde $f(x) = (-1)^{x_0}$, $f \circ \sigma = -f$ eşitliğini sağlar.
:::

::: proposition prop:wmx-markov-weak (Zayıf karıştırıcı Markov kaydırmaları)
Bir Markov kaydırması ancak ve ancak karıştırıcı ise zayıf karıştırıcıdır.
:::

::: proof
Kaydırma zayıf karıştırıcı olsun ve $S$, $\pi_i > 0$ olan durumların kümesi olsun. $i, j \in S$ için yoğunlukta $\pi_i (P^n)_{ij} = \mu([i] \cap \sigma^{-n}[j]) \to \pi_i \pi_j > 0$ olur. Demek ki yoğunluğu $0$ olan bir kümenin dışındaki bütün $n$ için $(P^n)_{ij} > 0$'dır. Sonlu sayıda çift vardır, dolayısıyla aynı $n$ hepsi için işe yarar ve $P_S$ ilkeldir. @thm:wmx-mixing-examples karıştırmayı verir.
:::

@fig:wmx-implications içindeki üç sistemden ilki @sec:wmx-chacon kısmından gelir.

::: figure fig:wmx-implications {fig=n16-wmx-implications width=0.95}
Bir sistemin özellikleri, güçlüden zayıfa. Her okun altında, sağdaki özelliği taşıyan ve soldakini taşımayan bir sistem vardır.
:::

::: check chk:wmx-weak
1. $j \ge 0$ olmak üzere $2^j$ sayılarının kümesinin yoğunluğu $0$ mıdır? Ya onluk tabanda ilk basamağı $1$ olan $n$'lerin kümesininki?
2. Yoğunlukta $a_n \to a$ ve $b_n \to b$ olsun. Yoğunlukta $a_n + b_n \to a + b$ olur mu?
3. $T \times S$ ergodik olsun. $T$ ve $S$ ergodik midir?
:::
