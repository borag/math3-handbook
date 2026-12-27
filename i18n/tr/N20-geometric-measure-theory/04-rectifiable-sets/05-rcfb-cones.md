---
title: Teğet düzlemler doğrultulabilirliği gerektirir
source: content/N20-geometric-measure-theory/04-rectifiable-sets/05-rcfb-cones.md
source_hash: "5d3b7ad7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrultulabilir bir kümenin teğet düzlemleri vardır. Bu kısım bunun karşıtını ispatlar: hemen her noktasında, noktaya bağlı ölçeklerde düz görünen bir küme, sayılabilir çoklukta Lipschitz grafiğinin üzerinde bulunur. Farklı noktalar arasında hiçbir denetim istemiyoruz.

$T \in \mathbf{G}(n, m)$ için $P_T$, $T$ üzerine ortogonal izdüşüm olsun. $a > 0$ için şu kümeyi tanımlayalım:
$$ X(x, T, a) = \{ y \in \mathbb{R}^n : |P_{T^\perp}(y - x)| \le a \, |P_T(y - x)| \} , $$ {#eq:rcfb-cone}
bu, $x + T$ düzleminin çevresinde, açıklığı $a$ olan kapalı bir konidir. $E$, Lipschitz sabiti $a$ olan bir $\varphi \colon T \to T^\perp$ fonksiyonunun grafiği ise her $x \in E$ için $E \subset X(x, T, a)$ olur. Şimdi ters yönde ilerliyoruz.

::: lemma lem:rcfb-cone (Koniler ve grafikler)
$E \subset \mathbb{R}^n$ herhangi bir küme olsun. Her $x \in E$ için, şu koşulu sağlayan $T_x \in \mathbf{G}(n, m)$, $a_x > 0$ ve $r_x > 0$ bulunduğunu varsayalım:
$$ E \cap B(x, r_x) \subset X(x, T_x, a_x) . $$
O zaman $E$, $S_i \in \mathbf{G}(n, m)$ olmak üzere, $\varphi_i \colon S_i \to S_i^\perp$ Lipschitz fonksiyonlarının sayılabilir çokluktaki grafiğinin birleşiminin içindedir.
:::

::: proof
Bir $k \ge 1$ tam sayısını sabit tutalım ve $\delta = \frac{1}{2(1 + k)}$ olsun. Bütün $P_T$ izdüşümlerinin kümesi, matrisler uzayında sınırlıdır. Bu yüzden öyle sonlu sayıda $S_1, \dots, S_N$ düzlemi vardır ki her $T$, en az bir $j$ için $\|P_T - P_{S_j}\| \le \delta$ koşulunu sağlar. Sabit bir $j$ için $a_x \le k$, $r_x \ge \frac1k$ ve $\|P_{T_x} - P_{S_j}\| \le \delta$ olan $x \in E$ noktalarını ele alalım. Bu noktaların kümesini, çapı $\frac1k$'den küçük olan sayılabilir çoklukta parçaya ayıralım. Bütün $k$ ve $j$ değerleri için birlikte bu, sayılabilir çoklukta parça verir ve bu parçalar $E$'yi örter.

$x, y$ aynı $A$ parçasının iki noktası ve $w = y - x$ olsun. O zaman $y \in E \cap B(x, r_x)$ olur. Dolayısıyla $w$, koninin eşitsizliğini sağlar ve şu elde edilir:
$$ |w| \le |P_{T_x} w| + |P_{T_x^\perp} w| \le (1 + k) |P_{T_x} w| \le (1 + k) \big( |P_{S_j} w| + \delta |w| \big) = (1 + k) |P_{S_j} w| + \tfrac12 |w| . $$
Buna göre $|w| \le 2(1 + k) |P_{S_j} w|$ olur. Demek ki $P_{S_j}$, $A$ üzerinde birebirdir ve tersi olan $P_{S_j}(A) \to A$ Lipschitz'dir. Tersin $S_j^\perp$ içindeki kısmı, @thm:lipf-kirszbraun gereğince bir $\varphi \colon S_j \to S_j^\perp$ Lipschitz fonksiyonuna genişler. Bu fonksiyonun grafiği $A$'yı içerir.
:::

İspat, $E$'yi her birinde bir düzlem, bir açıklık ve bir yarıçap olan parçalara ayırır. Bir parçanın grafiğinin öbür parçalara yakın olması gerekmez; bunu @fig:rcfb-cone gösteriyor.

::: figure fig:rcfb-cone {fig=n20-rcfb-cone width=0.85}
Düzlemde bir $E$ kümesi ve bir $x$ noktasındaki $X(x, T, a)$ konisi. $B(x, r_x)$ diskinin içinde küme konide kalır. Bir Lipschitz grafiği, $E$'nin diskteki kısmını içerir ve başka bir kısmını kaçırır.
:::

::: theorem thm:rcfb-measure (Büyütmeleri düz olan ölçüler)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü olsun. $\mu$-hemen her $x$ için, şu koşulu sağlayan $T_x \in \mathbf{G}(n, m)$ ve $\Theta(x) \in (0, \infty)$ bulunduğunu varsayalım:
$$ \lim_{r \to 0} \ r^{-m} \int \varphi \Big( \frac{y - x}{r} \Big) d\mu(y) = \Theta(x) \int_{T_x} \varphi \, d\mathcal{H}^m \qquad \text{her fonksiyon için: } \varphi \in C_c(\mathbb{R}^n) . $$ {#eq:rcfb-flat-blow-up}
O zaman $\mu = \theta \, \mathcal{H}^m \llcorner E$ olacak şekilde $m$-doğrultulabilir bir $E$ Borel kümesi ve bir $\theta \colon E \to (0, \infty)$ Borel fonksiyonu vardır. Ayrıca $\mathcal{H}^m$-hemen her $x \in E$ için $\theta(x) = \Theta(x) = \Theta^m(\mu, x)$ olur.
:::

::: proof
*Adım 1: yoğunluk.* Varsayımdaki gibi bir $x$ noktasında @prop:hcov-weak-limits, $r^{-m} \mu(\overline{B}(x, r)) \to \Theta(x) \omega_m$ yakınsamasını verir, çünkü küre $\mathcal{H}^m \llcorner T_x$ için bir sıfır kümesidir. Dolayısıyla $\Theta^m(\mu, x) = \Theta(x)$ olur. $E$, $\Theta^m(\mu, x)$ yoğunluğunun var olduğu ve $(0, \infty)$ içinde bulunduğu bütün $x$ noktalarının kümesi olsun. Bu bir Borel kümesidir ve $\mu(\mathbb{R}^n \setminus E) = 0$ olur. $j \in \mathbb{Z}$ için $E_j = \{ x \in E : 2^j \le \Theta^m(\mu, x) < 2^{j+1} \}$ olsun. @thm:hcov-density-comparison gereğince her $A \subset E_j$ Borel kümesi şunu sağlar:
$$ 2^j \mathcal{H}^m(A) \le \mu(A) \le 2^m 2^{j+1} \mathcal{H}^m(A) . $$ {#eq:rcfb-same-null-sets}
Buna göre her $E_j$'nin $\mathcal{H}^m$ ölçüsü kompakt kümeler üzerinde sonludur ve $E$ üzerinde $\mu$ ile $\mathcal{H}^m$ ölçülerinin sıfır kümeleri aynıdır.

*Adım 2: koniler.* $E' \subset E$, varsayımı sağlayan noktaların kümesi olsun. $E \setminus E'$ kümesi $\mu$ için, dolayısıyla $\mathcal{H}^m$ için de bir sıfır kümesidir. $j \ge 1$ için şu kümeyi tanımlayalım:
$$ C_j = \big\{ x \in E' : \mu(\overline{B}(x, r)) \ge \tfrac1j r^m \text{ her yarıçap için: } r \in (0, \tfrac1j] \big\} . $$
Her $x \in E'$, en az bir $C_j$ içindedir. İddiamız şudur: her $x \in C_j$ için, $C_j \cap B(x, r_x) \subset X(x, T_x, 1)$ olacak şekilde bir $r_x$ yarıçapı vardır.

Bunun doğru olmadığını varsayalım. O zaman $y_i \to x$ olan ve koninin dışında bulunan $y_i \in C_j$ noktaları vardır. $\rho_i = |y_i - x|$ ve $w_i = (y_i - x)/\rho_i$ olsun. $w_i$ birim vektörü için $|P_{T_x^\perp} w_i| \ge \frac{1}{\sqrt2}$ olur. Dolayısıyla $\overline{B}(w_i, \frac14)$ yuvarı şu kompakt kümenin içindedir:
$$ K = \big\{ w : |w| \le \tfrac54, \ |P_{T_x^\perp} w| \ge 0.45 \big\} , $$
çünkü $\frac{1}{\sqrt2} - \frac14 > 0.457$ olur. Büyük $i$ için şunu elde ederiz:
$$ \rho_i^{-m} \mu(x + \rho_i K) \ge \rho_i^{-m} \mu \big( \overline{B}(y_i, \tfrac{\rho_i}{4}) \big) \ge \frac{1}{4^m j} . $$
Ama $K$ kompakttır ve $T_x$ ile kesişmez. Bu yüzden @prop:hcov-weak-limits gereğince sol tarafın üst limiti en çok $\Theta(x) \mathcal{H}^m(T_x \cap K) = 0$ olur. Bu çelişki iddiayı ispatlar.

@lem:rcfb-cone gereğince her $C_j$, sayılabilir çoklukta Lipschitz grafiğinin üzerinde bulunur. Dolayısıyla $E'$ de böyledir ve $E$, $m$-doğrultulabilirdir.

*Adım 3: fonksiyon.* Adım 1 gereğince $\mu$ ölçüsü, σ-sonlu $\mathcal{H}^m \llcorner E$ ölçüsüne göre mutlak süreklidir. Radon ve Nikodym teoremi (@thm:radn-radon-nikodym), $\mu = \theta \mathcal{H}^m \llcorner E$ olacak şekilde bir $\theta \ge 0$ Borel fonksiyonu verir. Ölçülerin sıfır kümeleri aynıdır ve $\mu$ kompakt kümeler üzerinde sonludur. Bu yüzden hemen her yerde $0 < \theta < \infty$ olur ve $\theta$'yı bir sıfır kümesi üzerinde değiştirebiliriz. @thm:hcov-differentiation gereğince hemen her $x \in E_j$ için şu geçerlidir:
$$ \theta(x) = \lim_{r \to 0} \frac{\mu(\overline{B}(x, r))}{\mathcal{H}^m(E_j \cap \overline{B}(x, r))} . $$
Kesrin iki kısmını da $\omega_m r^m$ ile bölelim. Üst kısım $\Theta^m(\mu, x)$'e yakınsar. Alt kısım @thm:rcfb-tangent gereğince $1$'e yakınsar, çünkü $E_j$ doğrultulabilirdir ve kompakt kümeler üzerinde ölçüsü sonludur.
:::

::: corollary cor:rcfb-tangent-converse (Doğrultulabilir, hemen her yerde teğet düzlem demektir)
$E \subset \mathbb{R}^n$ ölçülebilir olsun ve her kompakt $K$ için $\mathcal{H}^m(E \cap K) < \infty$ olsun. O zaman $E$, ancak ve ancak $\mathcal{H}^m$-hemen her $x \in E$ noktasında bir yaklaşık teğet düzlemi varsa $m$-doğrultulabilirdir.
:::

::: proof
Yönlerden biri @thm:rcfb-tangent ile verilir. Öbürü için @thm:rcfb-measure teoremini $\mu = \mathcal{H}^m \llcorner E$ Radon ölçüsüne $\Theta = 1$ ile uygulayalım. Teorem, $\mathcal{H}^m(E \setminus E_0) = \mu(\mathbb{R}^n \setminus E_0) = 0$ olan $m$-doğrultulabilir bir $E_0$ kümesi verir. Dolayısıyla $E$ doğrultulabilirdir.
:::

::: pitfall pit:rcfb-factor ($r^{-m}$ çarpanı varsayımın bir parçasıdır)
@eq:rcfb-flat-blow-up koşulunda bir yuvarın ölçüsü $r^m$ ile karşılaştırılır. Daha zayıf bir varsayım, $r^{-m}$ yerine herhangi $c(r) > 0$ çarpanlarına izin verir ve yalnızca $\mathcal{H}^m \llcorner T_x$'in bir katı olan bir limit isterdi. O zaman teorem yanlış olur, hem de daha $m = n = 1$ için: $[0, 1]$ üzerinde öyle bir tekil $\mu$ ölçüsü vardır ki serbest çarpanlı büyütmeleri hemen her noktada Lebesgue ölçüsüne yakınsar. Kısım 5.3 serbest çarpanlı limitleri inceler.

$\mu$ için, $x$'in ikili tabandaki $x_k$ basamaklarını bağımsız olarak, $x_k = 1$ olasılığı $\frac12 + \varepsilon_k$ olacak şekilde seçin; burada $\varepsilon_k = \frac{1}{4 \sqrt k}$ olsun. Böyle basamaklar bir olasılık uzayı üzerinde vardır (@prop:fub-independent-sequences) ve $\mu$, $\sum_k x_k 2^{-k}$ toplamının dağılımıdır. Yalnızca sayılabilir çoklukta sayının iki açılımı vardır ve bunların her birinin ölçüsü hem $\mu$ için hem de Lebesgue ölçüsü için $0$'dır. Dolayısıyla $x_k$'ler neredeyse kesin olarak sayının basamaklarıdır. $s_N = \sum_{k \le N} \varepsilon_k^2$ olsun; bu, $\infty$'a ıraksar. $\sum_{k \le N} \varepsilon_k (2x_k - 1)$ toplamının beklenen değeri $\mu$ için $2 s_N$, Lebesgue ölçüsü için $0$'dır. Bağımsız terimlerin varyansları toplanır, bu yüzden toplamın varyansı her iki ölçü için de en çok $s_N$'dir. Markov eşitsizliğini (@prop:lint-markov) beklenen değerden farkın karesine uygulayın. Toplam, en çok $\frac{1}{s_N}$ olasılıkla $s_N$'nin yanlış tarafındadır. $s_{N_j} \ge j^2$ olan $N_j$ için bu sayıların toplamı sonludur. @prop:mct-borel-cantelli gereğince hemen her nokta yalnızca sonlu sayıda $j$ için yanlış taraftadır. Dolayısıyla $\mu$ ile Lebesgue ölçüsü ayrık kümeler üzerinde yaşar.

$\mu$-hemen her $x$ ve bütün büyük $k$ için, $x$'in $k - 5 \log k$ ile $k$ arasındaki numaralı basamaklarının hepsi birbirine eşit değildir; bu da yine @prop:mct-borel-cantelli gereğincedir, çünkü olasılıkların toplamı sonludur. Bu yüzden $x$'in çevresindeki $k$ düzeyli dyadik aralık ile iki komşusu yalnızca bu basamaklarda farklıdır. Ölçülerinin oranı $1$'e yakınsar, çünkü $\varepsilon_k \log k \to 0$ olur. Aynısı, her sabit $i$ için, bu aralıkların $k + i$ düzeyli parçaları için de geçerlidir. Demek ki $x$ noktasındaki büyütmeler düzgün dağılımlı hâle gelir.
:::

::: check chk:rcfb-cones
1. $m = n$ için $X(x, T, a)$ hangi kümedir ve @lem:rcfb-cone o zaman ne söyler?
2. Bir $E \subset \mathbb{R}^2$ kümesi, bütün $x$ noktaları için aynı olan bir $T$ doğrusuyla, her $x \in E$ için $X(x, T, 1)$ içinde bulunuyor. Bu küme kaç grafiğin üzerinde bulunur?
3. Adım 2, $y_i$'nin yalnızca $E'$ kümesinin değil, $C_j$ kümesinin de bir noktası olduğunu nerede kullanır?
:::
