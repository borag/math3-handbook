---
title: İki sembol
source: content/N24-integral-equations/11-index-theorems/03-gkrn-commute.md
source_hash: "3742b30b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:tplz-product gereğince $T(ab)$ ve $T(a) T(b)$ operatörleri genel olarak farklıdır. Bu kısım, iki sembolden biri sürekliyse farkın indeks için önemi olmadığını gösterir. Demek ki sembolleri sürekli olan Toeplitz operatörleri, kompakt operatörler farkıyla, çember üzerindeki sürekli fonksiyonlar kadar basittir.

## Hata kompakttır

$f \in H^2$ için $T(a) f = P(af)$ ve $H(a) f = P(a \cdot Jf)$ olduğunu hatırlayın; burada $P$, $L^2(\mathbb{T})$'nin $H^2$ üzerine izdüşümüdür ve $(Jf)(z) = z^{-1} f(z^{-1})$'dir. $J$ operatörü $z^k$'yi $z^{-1-k}$'ye gönderir. Demek ki $J^2 = I$ ve $I - P = JPJ$'dir. $S = 2P - I$ olsun. Bu operatör $H^2$ üzerinde $+1$, $z$'nin negatif kuvvetleri üzerinde $-1$'dir. @eq:plem-circle gereğince birim çemberin tekil Cauchy operatörüdür.

::: proposition prop:gkrn-semicommutator (Kompakt operatörler farkıyla çarpımlar) {lean="none: the library has no Toeplitz and no Hankel operators"}
$a, b \in L^\infty(\mathbb{T})$ olsun.

1. $a$ ya da $b$ sürekliyse $T(a) T(b) - T(ab)$ ve $T(a) T(b) - T(b) T(a)$, $H^2$ üzerinde kompakt operatörlerdir.
2. $a$ sürekliyse $aP - Pa$ ve $aS - Sa$, $L^2(\mathbb{T})$ üzerinde kompakt operatörlerdir.
:::

::: proof
1. Birinci fark $-H(a) H(\tilde b)$'dir. @cor:tplz-product-error gereğince kompakttır. Koşul $a$ ve $b$'ye göre simetriktir, dolayısıyla $T(b) T(a) - T(ab)$ de kompakttır. İkisini birbirinden çıkarın.

2. $aP - Pa$'yı iki parçaya ayırırız:
$$ aP - Pa = (I - P) a P - P a (I - P) . $$ {#eq:gkrn-two-corners}
$I - P = JPJ$ olduğundan $P a (I - P) = (P a J P) \, J$'dir. $PaJP$ operatörü $H^2$ üzerinde $H(a)$, tümleyen üzerinde 0'dır, dolayısıyla kompakttır (@prop:tplz-hankel-compact). Demek ki $P a (I - P)$ kompakttır. Öteki parça $(I - P) a P$, $P \overline{a} (I - P)$'nin eşlenik operatörüdür ve $\overline{a}$ süreklidir. Demek ki @thm:fred-schauder gereğince kompakttır. Son olarak $aS - Sa = 2(aP - Pa)$'dır.
:::

2\. madde, @lem:siec-commutator lemmasının çember için ifadesidir. Orada ispatı, genel bir eğri üzerinde, bir çekirdek verdi. Burada neden matristir. @eq:gkrn-two-corners içindeki iki parça, iki yanlı $(a_{j-k})$ matrisinin, bir indisi negatif olup öteki negatif olmayan köşeleridir. Trigonometrik bir polinom için bu köşelerin yalnızca sonlu sayıda elemanı 0'dan farklıdır. @fig:gkrn-corner aynısını $T(ab) - T(a)T(b)$'nin matrisi için gösterir.

::: figure fig:gkrn-corner {fig=n24-gkrn-corner width=0.85}
$T(ab) - T(a) T(b)$'nin ilk 16 satırı ve sütunu, logaritmik ölçekte. Solda: analitik bir sembol olan $a = b = \frac{1}{1.4 - \cos\theta}$. Sağda: @ex:gkrn-two-jumps örneğindeki gibi, çemberin üst yarısında $a = b = 1$, alt yarısında $-1$. Solda elemanlar bir satırdan sonrakine sabit bir çarpanla azalır. Sağda yavaş azalırlar. Beyaz hücreler solda $10^{-4}$'ün altındaki, sağda ise 0'a eşit olan elemanlardır.
:::

::: example ex:gkrn-two-jumps (Sıçraması olan iki sembol)
Çemberin üst yarısında $a = 1$, alt yarısında $a = -1$ olsun. O zaman $k$ tek sayı ise $a_k = \frac{2}{\pi i k}$, $k$ çift sayı ise $a_k = 0$'dır. $a^2 = 1$ ve $\tilde a = -a$'dır. Demek ki
$$ I - T(a)^2 = H(a) H(\tilde a) = -H(a)^2 = \frac{4}{\pi^2} R^2 , $$ {#eq:gkrn-two-jumps}
Burada $R$ matrisinin elemanı, $j + k$ çift sayı ise $\frac{1}{j+k+1}$, değilse 0'dır. 0'a zayıf yakınsayan, @ex:tplz-hilbert örneğindeki $f_n = n^{-1/2} (1 + z + \dots + z^{n-1})$ birim vektörlerini alın. $0 \le j, k < n$ olan $(j, k)$ çiftlerinin en az yarısının toplamı çift sayıdır. Demek ki $\langle f_n, R f_n \rangle \ge \frac1n \cdot \frac{n^2}{2} \cdot \frac{1}{2n} = \frac14$'tür. $R$ öz-eşlenik olduğundan $\langle f_n, R^2 f_n \rangle = \lVert R f_n \rVert^2 \ge \frac{1}{16}$'dır. Kompakt bir operatör 0 limitini verirdi (@prop:fred-weak-to-norm). Demek ki $I - T(a)^2$ kompakt değildir. Sembollerden birinin sürekli olması koşulu önermeden kaldırılamaz.
:::

## Kompakt bir operatörün gizleyemediği

Kompakt bir operatör, 0'a zayıf yakınsayan fonksiyonlar üzerinde küçüktür. Sıradaki lemma bunu, sembolü $T(a) + K$'den okumak için kullanır.

::: lemma lem:gkrn-translates (Kaydırılmış test fonksiyonları) {lean="none: the library has no Toeplitz operators on the Hardy space"}
$a \in L^\infty(\mathbb{T})$ olsun, $K$, $H^2$ üzerinde kompakt bir operatör ve $q$ trigonometrik bir polinom olsun. O zaman büyük $n$ için $z^n q \in H^2$'dir, $z^n q$ fonksiyonları 0'a zayıf yakınsar ve
$$ \lim_{n \to \infty} \lVert (T(a) + K) (z^n q) \rVert_2 = \lVert aq \rVert_2 . $$ {#eq:gkrn-translates}
Özel olarak $\lVert T(a) + K \rVert \ge \lVert a \rVert_\infty$'dur.
:::

::: proof
$g \in L^2(\mathbb{T})$ için $\langle g, z^n q \rangle = \sum_k \overline{g_{n+k}} \, q_k$ sayısı, $g$'nin büyük indisli katsayılarının sonlu bir toplamıdır, dolayısıyla 0'a yakınsar. Bu, zayıf yakınsaklıktır ve @prop:fred-weak-to-norm gereğince $\lVert K(z^n q) \rVert_2 \to 0$'dır.

$g = aq \in L^2(\mathbb{T})$ olsun. O zaman $T(a)(z^n q) = P(z^n g) = z^n g - (I - P)(z^n g)$'dir. Son terimin normu için
$$ \lVert (I - P)(z^n g) \rVert_2^2 = \sum_{k < -n} |g_k|^2 \longrightarrow 0 , $$ {#eq:gkrn-tail}
olur ve $\lVert z^n g \rVert_2 = \lVert g \rVert_2$'dir. Bu, @eq:gkrn-translates eşitliğini ispatlar. Bütün $z^n q$ fonksiyonlarının normu $\lVert q \rVert_2$'dir. Demek ki her $q$ için $\lVert aq \rVert_2 \le \lVert T(a) + K \rVert \, \lVert q \rVert_2$'dir ve @lem:tplz-multiplication lemmasının 1. maddesi $\lVert a \rVert_\infty$ için sınırı verir.
:::

$K = 0$ için bu sınır Brown ve Halmos teoremidir (@thm:tplz-brown-halmos). Lemma daha fazlasını söyler: kompakt hiçbir operatör normu küçültemez. 0'dan farklı bir Toeplitz operatörü hiçbir zaman kompakt değildir.

## Toeplitz cebiri

::: definition def:gkrn-toeplitz-algebra (Toeplitz cebiri) {lean="none: the library has no Toeplitz operators on the Hardy space"}
$B(H^2)$'nin, bütün $a \in C(\mathbb{T})$ için $T(a)$ operatörlerini içeren en küçük kapalı alt cebiri $\mathcal{T}$'ye **Toeplitz cebiri** (Toeplitz algebra) denir.
:::

::: theorem thm:gkrn-toeplitz-algebra (Toeplitz cebiri) {lean="none: rests on prop:gkrn-semicommutator"}
$\mathcal{K}$, $H^2$ üzerindeki kompakt operatörlerin kümesi olsun.

1. $\mathcal{T} = \{ T(a) + K : a \in C(\mathbb{T}), \, K \in \mathcal{K} \}$'dir ve $T(a) + K$, $a$ ile $K$'yi belirler.
2. $\mathcal{T}$ aynı zamanda $B(H^2)$'nin $T(z)$ ve $T(z^{-1})$'i içeren en küçük kapalı alt cebiridir.
3. $T(a) + K \mapsto a$ dönüşümü toplamları, çarpımları ve eşlenikleri korur. Çekirdeği $\mathcal{K}$'dir ve şu izometrik izomorfizmayı verir:
$$ \mathcal{T} / \mathcal{K} \; \cong \; C(\mathbb{T}) . $$ {#eq:gkrn-toeplitz-quotient}
:::

::: proof
*Plan.* $\mathcal{T}'$, 1. maddenin sağ tarafındaki küme olsun. Adım 1 ve 2 onun kapalı bir cebir olduğunu gösterir. Adım 3 onun, $T(z), T(z^{-1}) \in \mathcal{A}$ olan her kapalı $\mathcal{A}$ cebirinin içinde olduğunu gösterir. Adım 4 bölüm normunu hesaplar.

*Adım 1. Bir cebir.* $T(a) + K = T(b) + L$ ise $T(a - b) + (K - L) = 0$'dır ve @lem:gkrn-translates $a = b$ verir. Demek ki $K = L$'dir. @prop:gkrn-semicommutator gereğince
$$ (T(a) + K)(T(b) + L) = T(ab) + \text{kompakt bir operatör} , \qquad (T(a) + K)^* = T(\overline{a}) + K^* . $$
Demek ki $\mathcal{T}'$, elemanlarının eşleniklerini içeren bir cebirdir ve $T(a) + K \mapsto a$ işlemleri korur.

*Adım 2. Kapalıdır.* $A_n = T(a_n) + K_n$ norma göre $A$'ya yakınsasın. @lem:gkrn-translates gereğince $\lVert a_n - a_m \rVert_\infty \le \lVert A_n - A_m \rVert$'dir. Demek ki $a_n$, sürekli bir $a$ fonksiyonuna düzgün yakınsar ve $T(a_n) \to T(a)$'dır. O zaman $K_n = A_n - T(a_n)$ de yakınsar ve limiti kompakttır (@prop:fred-ideal). Demek ki $A \in \mathcal{T}'$'dür.

*Adım 3. En küçüğüdür.* $\mathcal{A}$, $T(z)$ ve $T(z^{-1})$'i içeren kapalı bir alt cebir olsun. $I = T(z^{-1}) T(z)$'yi ve sabitler üzerine izdüşüm olan $E_0 = I - T(z) T(z^{-1})$'i içerir. $j, k \ge 0$ için
$$ E_{jk} = T(z)^j \, E_0 \, T(z^{-1})^k $$ {#eq:gkrn-matrix-units}
operatörü $z^k$'yi $z^j$'ye, bütün öteki kuvvetleri 0'a gönderir. Demek ki $\mathcal{A}$, matrisinin yalnızca sonlu sayıda elemanı 0'dan farklı olan her operatörü içerir. $K$ kompakt olsun ve $P_n$, $1, z, \dots, z^{n-1}$'in gerdiği uzay üzerine izdüşüm olsun. Birim yuvarın $K$ altındaki görüntüsü kompakt bir kümenin içindedir ve kompakt kümeler üzerinde düzgün olarak $P_n f \to f$'dir. Demek ki $\lVert P_n K - K \rVert \to 0$'dır. $K^*$ için aynısı $\lVert K P_n - K \rVert \to 0$ ve böylece $\lVert P_n K P_n - K \rVert \to 0$ verir. Demek ki $K \in \mathcal{A}$'dır. Trigonometrik bir $p$ polinomu için $T(p) = \sum_k p_k T(z^k)$ operatörü $\mathcal{A}$'dadır, çünkü $k \ge 0$ için $T(z^{k}) = T(z)^k$ ve $T(z^{-k}) = T(z^{-1})^k$'dir. Her $a \in C(\mathbb{T})$ böyle $p$'lerin düzgün bir limitidir (@thm:fejr-fejer), dolayısıyla $T(a) \in \mathcal{A}$'dır. Demek ki $\mathcal{T}' \subseteq \mathcal{A}$'dır. $\mathcal{A} = \mathcal{T}$ ile ve 2. maddenin cebiriyle iki madde de çıkar, çünkü $\mathcal{T}'$'nün kendisi bütün $T(a)$'ları içeren kapalı bir cebirdir.

*Adım 4. Norm.* Dönüşümün çekirdeği $T(0) + K$ operatörlerinden oluşur. $T(a)$'nın sınıfının bölüm cebirindeki normu $\inf_K \lVert T(a) + K \rVert$'dir. Bu, @lem:gkrn-translates gereğince en az $\lVert a \rVert_\infty$, en çok da $\lVert T(a) \rVert \le \lVert a \rVert_\infty$'dur.
:::

Demek ki bir tek operatör, yani kaydırma, eşleniğiyle birlikte bütün $\mathcal{T}$'yi üretir. Kompakt operatörler farkıyla kaydırma $z$ fonksiyonudur ve her eleman onun sürekli bir fonksiyonudur. Artık $\mathcal{T}$ hakkındaki soruları fonksiyonlar hakkında sorular olarak okuyabiliriz. Örneğin sıfırı olmayan bir $a$ fonksiyonunun $C(\mathbb{T})$'de $\frac1a$ tersi vardır ve bu yüzden $T(a)$'nın, kompakt operatörler farkıyla, $T(\frac1a)$ tersi vardır. Sonraki kısım bu gözlemden başlar.

::: pitfall pit:gkrn-no-homomorphism (Tersinir operatörü olmayan tersinir bir sınıf)
$T(a)$'nın $\mathcal{T}/\mathcal{K}$'deki sınıfı $a$ fonksiyonudur. $a$'nın sıfırı yoksa sınıf tersinirdir; $a = z$ için de $a = 1$ için de böyledir. Ama $T(z)$ tersinir değildir. İndeks yalnızca sınıfa bağlıdır ve sınıfta tersinir bir operatörün bulunmasının önündeki engeldir: $\operatorname{ind} T(a) \ne 0$ ise hiçbir $T(a) + K$ operatörü tersinir değildir. Bir sınıfın tersinir olması bize indeksini söylemez. Bunun için $a$'nın dolanım sayısı gerekir; bu, @sec:gkrn-gohberg-krein kısmındadır.
:::

::: check chk:gkrn-commute
1. $T(z) T(z^{-1}) - T(z^{-1}) T(z)$'yi hesaplayın. Kompakt mıdır?
2. $\mathcal{T}$'nin $T(z)^2 T(z^{-1}) + 3 E_{00}$ operatörüne hangi sürekli fonksiyon aittir?
3. $a$ gerçek değerli ve sürekli olsun. $T(a)^2 - T(a^2)$, öz-eşlenik bir operatör olarak pozitif midir, negatif midir, yoksa ikisi de değil midir?
:::
