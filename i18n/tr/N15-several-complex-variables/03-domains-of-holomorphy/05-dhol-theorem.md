---
title: "Cartan ile Thullen'in teoremi"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/05-dhol-theorem.md
source_hash: "bf59aa1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:dhol-radius gereğince bir holomorfluk bölgesi örtülerini sınırdan uzak tutar. Bu kısmın teoremi bu özelliğin yeterli olduğunu ve o zaman bir tek fonksiyonun sınırın tamamında durduğunu söyler.

::: theorem thm:dhol-cartan-thullen (Cartan ve Thullen) {lean="none: not in Mathlib"}
Bir $\Omega \subseteq \mathbb{C}^n$ açık kümesi için şu ifadeler denktir.

1. $\Omega$ bir holomorfluk bölgesidir.
2. Her $K \subset \Omega$ kompakt kümesi ve bütün $r$ yarıçapları için $\delta_r(\hat K_\Omega) = \delta_r(K)$'dir.
3. $\Omega$ holomorf dışbükeydir.
4. $\Omega$'da, limiti $\Omega$'da olan hiçbir altdizisi bulunmayan her $(z_k)$ dizisi için, $f(z_k)$ sayılarının sınırlı olmadığı bir $f \in \mathcal{O}(\Omega)$ vardır.
5. $\Omega$, bir $f \in \mathcal{O}(\Omega)$'nın varlık bölgesidir.
:::

Bu, **Cartan-Thullen teoremi**dir. İspatın planında dört adım vardır:

- (1), (2)'yi gerektirir: bu @cor:dhol-radius sonucudur, yani örtüden genişletmedir.
- (2), (3)'ü gerektirir: sınırdan uzak kalan sınırlı bir kümenin $\Omega$'da kompakt bir kapanışı vardır.
- (3), (4)'ü gerektirir ve (3), (5)'i gerektirir: bir örtünün dışındaki noktalar için, orada büyük, $K$ üzerinde küçük olan bir fonksiyon vardır. Böyle fonksiyonların bir serisi (4)'ü, bir sonsuz çarpımı (5)'i verir.
- (4), (3)'ü gerektirir ve (5), (1)'i gerektirir: bunlar tanımlardan çıkar.

İspatta *örtülerle bir tüketme* kullanırız. $\Omega$ holomorf dışbükey olsun, $K_1', K_2', \ldots$, @eq:hsev-exhaustion içindeki kompakt kümeler olsun ve $K_m$, $K_m'$'nin $\Omega$ içindeki örtüsü olsun. @prop:dhol-hull gereğince şunlar geçerlidir:
$$ K_1 \subseteq K_2 \subseteq \cdots , \qquad \bigcup_m K_m = \Omega , \qquad \text{burada } K_m \text{'nin } \Omega \text{ içindeki örtüsü } K_m , $$ {#eq:dhol-exhaustion}
bütün $K_m$ kümeleri kompakttır ve $\Omega$'nın her kompakt altkümesi bir $K_m$'nin içindedir. $z \in \Omega \setminus K_m$ olsun. O zaman $\mathcal{O}(\Omega)$'daki bir fonksiyon $z$'de, $K_m$ üzerindekinden daha büyüktür. Onu $z$'deki değerine bölün ve yüksek bir kuvvetini alın. Demek ki her $\varepsilon > 0$ için şöyle bir fonksiyon vardır:
$$ h \in \mathcal{O}(\Omega) \quad \text{öyle ki} \quad h(z) = 1 \quad \text{ve} \quad \lvert h \rvert \le \varepsilon \text{, şu küme üzerinde: } K_m . $$ {#eq:dhol-peak}

::: proof
**(2), (3)'ü gerektirir.** $\Omega = \mathbb{C}^n$ için her örtü @prop:dhol-hull gereğince kapalı ve sınırlıdır, dolayısıyla kompakttır. $\Omega \ne \mathbb{C}^n$ olsun, $K \subset \Omega$ kompakt ve boş olmayan bir küme olsun ve bir $r$ sabitleyin. O zaman $t = \delta_r(K)$ pozitif ve sonludur. $K$'nin kapalı dışbükey örtüsünün, $\mathbb{C}^n \setminus \Omega$'ya $\lVert \cdot \rVert_r$ normundaki uzaklığı en az $t$ olan bütün noktalarının $L$ kümesi kapalı ve sınırlıdır ve $\Omega$'nın içindedir. (2) ve @prop:dhol-hull önermesinin 2. maddesi gereğince $\hat K_\Omega \subseteq L$'dir. Aynı önermenin 3. maddesi gereğince $\hat K_\Omega$ kompakttır.

**(3), (4)'ü gerektirir.** @eq:dhol-exhaustion içindeki $K_m$ kümelerini alın. Her $K_m$, $z_k$'yi yalnızca sonlu sayıda $k$ için içerir, çünkü aksi hâlde bir altdizinin $K_m$'de bir limiti olurdu. $(z_k)$'nin bir altdizisine geçer ve $K_m$ kümelerinden bazılarını atarız. Bundan sonra her $k \ge 1$ için $z_k \in K_{k+1} \setminus K_k$ olduğunu varsayabiliriz. $f_1, f_2, \ldots$ fonksiyonlarını birbiri ardınca seçin. $f_1, \ldots, f_{k-1}$ seçilmişse
$$ c_k = k + 1 + \sum_{i < k} \lvert f_i(z_k) \rvert , $$
olsun ve $f_k = c_k h$ olsun; burada $h$, $z_k$ noktası ve $\varepsilon = \frac{1}{2^k c_k}$ için @eq:dhol-peak içindeki fonksiyondur. O zaman $f_k(z_k) = c_k$'dir ve $K_k$ üzerinde $\lvert f_k \rvert \le 2^{-k}$'dir. $f = \sum_k f_k$ serisi her $K_m$ üzerinde düzgün yakınsar, çünkü $k \ge m$ için $K_m$ üzerinde $\lvert f_k \rvert \le 2^{-k}$'dir. Demek ki @thm:hsev-weierstrass gereğince $f \in \mathcal{O}(\Omega)$'dır. $i > k$ için $z_k \in K_{k+1} \subseteq K_i$'dir. Bu şunu verir:
$$ \lvert f(z_k) \rvert \ge c_k - \sum_{i < k} \lvert f_i(z_k) \rvert - \sum_{i > k} 2^{-i} \ge k . $$

**(4), (3)'ü gerektirir.** $K \subset \Omega$ kompakt olsun ve $\hat K_\Omega$'nın kompakt olmadığını varsayın. O zaman $\hat K_\Omega$, limiti $\hat K_\Omega$'da olan hiçbir altdizisi bulunmayan bir $(z_k)$ dizisi içerir. Örtü $\Omega$ içinde kapalıdır, dolayısıyla hiçbir altdizinin $\Omega$'da limiti yoktur. (4) gereğince bir $f \in \mathcal{O}(\Omega)$ örtü üzerinde sınırlı değildir. Ama örtü üzerinde $\lvert f \rvert \le \max_K \lvert f \rvert$'dir; bu bir çelişkidir.

**(5), (1)'i gerektirir.** Bu, @def:dhol-domain tanımında vardır.

**(3), (5)'i gerektirir: noktaların seçimi.** $\Omega = \emptyset$ ve $\Omega = \mathbb{C}^n$ için her fonksiyon iş görür. $\Omega$ bunlardan başka bir küme olsun. $r = (1, \ldots, 1)$ yarıçaplarını kullanın ve $\delta = \delta_r$ ve $\lVert z \rVert = \max_j \lvert z_j \rvert$ yazın. $a \in \Omega$ için $D_a = P(a, \delta(a) r)$, merkezi $a$ olan bu biçimdeki polidisklerin $\Omega$'daki en büyüğü olsun. Kapanışı $\Omega$'da olmayan bir nokta içerir. Demek ki $D_a$, $\Omega$'nın hiçbir kompakt altkümesinin içinde değildir, özel olarak hiçbir $K_j$'nin içinde değildir.

$\Omega$'nın, gerçek ve sanal kısımları rasyonel olan noktaları sayılabilir bir küme oluşturur. $a_1, a_2, \ldots$, bunların her birini sonsuz kez içeren bir dizi olsun. Her $j$ için bir $z_j \in D_{a_j} \setminus K_j$ noktası seçin.

**Fonksiyonlar.** @eq:dhol-peak gereğince $h_j(z_j) = 1$ olan ve $K_j$ üzerinde $\lvert h_j \rvert \le 2^{-j}$ olan bir $h_j \in \mathcal{O}(\Omega)$ vardır. $\Omega_j$, $\Omega$'nın $z_j$'yi içeren bileşeni olsun. $h_j$'yi bütün öteki bileşenlerde 0 ile değiştirin. Fonksiyon holomorf kalır ve iki özellik doğru kalır. Şimdi $\Omega_j$'nin tamamında $h_j = 1$ ise $K_j$, $\Omega_j$ ile kesişmez ve $\Omega_j$ üzerinde $h_j$'nin yerine $e^{\zeta_1 - b_1}$ koyarız; burada $\zeta_1$ birinci koordinattır ve $b_1$ onun $z_j$'deki değeridir. Demek ki $h_j$'nin $\Omega$'nın hiçbir bileşeni üzerinde 1 sabiti olmadığını varsayabiliriz. Şunu koyun:
$$ f = \prod_{j \ge 1} (1 - h_j)^j . $$ {#eq:dhol-product}

**Çarpım yakınsar.** Onu, $1 - h_j$ $j$ kez yinelenmek üzere, tek tek çarpanların çarpımı olarak yazın. $K_m$ üzerinde $j \ge m$ olan çarpanlar $\sum_{j \ge m} j \lvert h_j \rvert \le \sum_j j 2^{-j} < \infty$'u sağlar. Demek ki çarpım @thm:ent-product-convergence gereğince her noktada yakınsar. @eq:ent-product-bound gereğince kısmi çarpımlar $K_m$ üzerinde sınırlıdır ve ilk $N$ çarpandan sonraki çarpanların çarpımı, $N \to \infty$ iken $K_m$ üzerinde düzgün olarak 1'e yaklaşır. Demek ki kısmi çarpımlar $K_m$ üzerinde $f$'ye düzgün yakınsar ve @thm:hsev-weierstrass gereğince $f \in \mathcal{O}(\Omega)$'dır.

**$f$ fonksiyonu hiçbir bileşen üzerinde 0 değildir.** $\Omega'$, $\Omega$'nın bir bileşeni ve $B \subset \Omega'$ kapalı bir yuvar olsun. $B$ bir $K_m$'nin içindedir. $B$ üzerinde $j \ge m$ olan çarpanlar $\lvert h_j \rvert \le \frac12$'yi sağlar, dolayısıyla hiçbiri 0 değildir. @thm:ent-product-convergence gereğince çarpımlarının $B$ üzerinde sıfırı yoktur. $j < m$ olan sonlu sayıdaki $1 - h_j$ çarpanlarının hiçbiri $\Omega'$ üzerinde 0 fonksiyonu değildir. @thm:hsev-identity gereğince böyle bir çarpanın sıfırlarının iç noktası yoktur ve bunlar kapalı bir küme oluşturur. İç noktası olmayan kapalı kümelerin sonlu bir birleşiminin iç noktası yoktur. Demek ki $B$'nin, hiçbir çarpanın 0 olmadığı bir noktası vardır ve orada $f \ne 0$'dır.

**$f$ fonksiyonunun birçok sıfırı vardır.** $(1 - h_j)^j$ çarpanı atılmış @eq:dhol-product çarpımı aynı biçimde bir $g_j \in \mathcal{O}(\Omega)$ fonksiyonuna yakınsar ve $f = (1 - h_j)^j g_j$'dir. $1 - h_j$, $z_j$'de 0 olduğundan çarpım kuralı şunu verir:
$$ \partial^\nu f(z_j) = 0 \qquad \text{şu koşulu sağlayan her } \nu \text{ için: } \lvert \nu \rvert < j . $$ {#eq:dhol-zeros}

**Çelişki.** $\Omega$'nın $f$'nin varlık bölgesi olmadığını varsayın. O zaman @def:dhol-domain tanımındaki gibi, $W$ üzerinde $g = f$ olacak biçimde $V$, $W$ ve $g \in \mathcal{O}(V)$ vardır. $C$ ve $p$'yi @lem:dhol-boundary lemmasından alın; böylece $C$ üzerinde $g = f$, $p \in V \cap \partial C$ ve $p \notin \Omega$ olur. $\varepsilon > 0$'ı, $V$, $\lVert z - p \rVert \le 2\varepsilon$ olan bütün $z$'leri içerecek biçimde seçin. $C$ açık kümesi $p$'ye keyfî kadar yaklaşır, dolayısıyla gerçek ve sanal kısımları rasyonel olan ve $\lVert a - p \rVert < \varepsilon$'u sağlayan bir $a$ noktası içerir. $p \notin \Omega$ olduğundan $\delta(a) < \varepsilon$'dur. Demek ki $z \in D_a$ için $\lVert z - p \rVert < 2\varepsilon$'dur ve $D_a \subseteq V \cap \Omega$'dır. $D_a$ polidiski bağlantılıdır ve $a \in C$'yi içerir. Demek ki $D_a \subseteq C$'dir.

$a_j = a$ olan sonsuz çoklukta $j$ vardır. Bunlar için $z_j \in D_a \subseteq C$'dir. Bu noktaların bir altdizisinin, $\lVert z^* - p \rVert \le 2\varepsilon$ olan bir $z^*$ limiti vardır, dolayısıyla $z^* \in V$'dir. $\nu$ bir çoklu indis olsun. Bu $j$'lerden $j > \lvert \nu \rvert$ olanlar için @eq:dhol-zeros gereğince $\partial^\nu g(z_j) = \partial^\nu f(z_j) = 0$'dır. $\partial^\nu g$, $V$ üzerinde sürekli olduğundan $\partial^\nu g(z^*) = 0$ da olur. Bu her $\nu$ için doğrudur, dolayısıyla @thm:hsev-identity gereğince $V$ üzerinde $g = 0$'dır. O zaman $C$ üzerinde $f = 0$'dır ve aynı teorem gereğince $\Omega$'nın bir bileşeni üzerinde $f = 0$'dır. Bu olasılığı dışlamıştık.
:::

## Teoremi nasıl kullanırız

Teorem, $V$ ve $W$ kümeleriyle verilen, sınır üzerindeki bir koşulu içerideki kompakt kümeler üzerindeki bir koşulla karşılaştırır. İkincisini iki yönde de kontrol etmek daha kolaydır.

*$\Omega$'nın bir holomorfluk bölgesi olduğunu göstermek için* bir $K$ kompakt kümesi alın ve $\Omega$'nın, $\hat K_\Omega$'yı içeren kompakt bir altkümesini bulun. Bunun için birkaç fonksiyon yeter, çünkü her fonksiyon örtüyü küçültür. (2) ifadesinde $r$'nin bir seçimi de yeter: (2)'nin (3)'ü gerektirdiğinin ispatı yalnızca bir $r$ kullanır ve yalnızca $\delta_r(\hat K_\Omega) \ge \delta_r(K)$ eşitsizliğini kullanır.

*$\Omega$'nın bir holomorfluk bölgesi olmadığını göstermek için* örtüsü kompakt olmayan bir kompakt küme bulun. @ex:dhol-circle içinde bir çember yeter.

Teorem Kısım 3.1'in sorularını da cevaplar. $B_n$ yuvarı dışbükeydir ve bir $K \subset B_n$ kompakt kümesinin kapalı dışbükey örtüsü daha küçük bir yuvarın içindedir. Demek ki $B_n$ holomorf dışbükeydir ve üzerinde, kürenin her noktasında duran bir fonksiyon vardır. Her fonksiyonun genişlediği, ama hepsinin aynı yere genişlemediği üçüncü tür küme yoktur. Hiçbir fonksiyon sınırın tamamında durmuyorsa (5) yanlıştır, dolayısıyla (1) yanlıştır ve bütün fonksiyonlar için iş gören $V$ ve $W$ vardır.

::: remark rem:dhol-boundary (Hâlâ eksik olan)
Örtü, $\mathcal{O}(\Omega)$'daki bütün fonksiyonlarla tanımlanır. Bu yüzden teorem, $\Omega$'nın bir holomorfluk bölgesi olup olmadığını sınırın biçiminden söylemez. Levi'nin problemi budur. Bölüm 4, (3)'ten çıkan geometrik bir koşul bulur ve Bölüm 6 bunun yeterli olduğunu ispatlar.
:::

::: check chk:dhol-theorem
1. $\Omega = \Delta$ ve $z_k = 1 - \frac1k$ için (4) ifadesindeki gibi bir fonksiyon verin.
2. $a_1, a_2, \ldots$ dizisi neden her rasyonel noktayı yalnızca bir kez değil de sonsuz kez içerir?
3. $K \subset \Omega$ kompakt olsun ve $f \in \mathcal{O}(\Omega)$, $\hat K_\Omega$ üzerinde sınırlı olmasın. Bu mümkün müdür?
:::
