---
title: Lieb teoremi
source: content/P8-high-dimensional-probability/07-matrix-concentration/05-mci-lieb.md
source_hash: "4ac88471"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:mci-wish ifadesini ispatlamak için, öteki toplananlar sabit kalırken $e^{X_1}$ yerine onun beklenen değerini koymalıyız. $Y = e^{X_1}$ yazalım ve geri kalanları simetrik bir $H$ matrisinde toplayalım. İstediğimiz şudur: $\mathbb{E} \operatorname{tr} e^{H + \log Y} \le \operatorname{tr} e^{H + \log \mathbb{E} Y}$. Bu, $A \mapsto \operatorname{tr} e^{H + \log A}$ fonksiyonu için Jensen eşitsizliğidir, dolayısıyla bu fonksiyonun içbükey olmasına ihtiyacımız var. Sayılar için bu, $e^H A$ doğrusal fonksiyonudur. Matrisler için içbükeylik, Elliott Lieb'in bir teoremidir.

Fonksiyonu bir maksimum olarak yazarız. Pozitif tanımlı $n \times n$ matrisler $A$ ve $B$ için şöyle tanımlayalım:
$$ D(A \Vert B) = \operatorname{tr}\big( A \log A - A \log B - A + B \big) . $$ {#eq:mci-relative-entropy}
Bu, matrislerin göreli entropisidir. Elemanları iki dağılımın olasılıkları olan köşegen matrisler için bu, Bölüm 5'teki göreli entropidir.

::: theorem thm:mci-joint-convexity (Ortak dışbükeylik) {lean="none: not in Mathlib"}
$D(A \Vert B) \ge 0$ olur ve eşitlik yalnızca $A = B$ için geçerlidir. $D$ fonksiyonu, pozitif tanımlı matris ikilileri üzerinde dışbükeydir. Daha genel olarak, $(T, Y)$, elemanları integrallenebilir olan pozitif tanımlı matrislerden oluşan rastgele bir ikili olsun. O zaman şu geçerlidir:
$$ D(\mathbb{E} T \Vert \mathbb{E} Y) \le \mathbb{E} D(T \Vert Y) . $$ {#eq:mci-joint-convexity}
:::

Fikir, $D$'yi, ikiliye göre doğrusal olan fonksiyonların maksimumlarının bir integrali olarak yazmaktır. Böyle bir fonksiyonda beklenen değer içeri geçer ve beklenen değerlerin maksimumu en çok maksimumun beklenen değeri kadardır.

::: proof
*Adım 1: sayılar.* $a, b > 0$ için
$$ a \log \frac ab - a + b = \int_0^\infty \frac{(a - b)^2}{b + sa} \cdot \frac{ds}{(1 + s)^2} . $$ {#eq:mci-scalar-entropy}
$u = 1 + s$ ve $d = b - a$ koyalım. O zaman $b + sa = d + au$ ve $\frac{d^2}{(d + au) u^2} = \frac{d}{u^2} - \frac au + \frac{a^2}{d + au}$ olur. $u \ge 1$ üzerindeki integral $d - a \big[ \log \frac{u}{d + au} \big]_1^\infty = d - a \log \frac ba$ değerindedir.

*Adım 2: matrisler.* $u_1, \ldots, u_n$, $A u_i = a_i u_i$ olan bir ortonormal taban, $v_1, \ldots, v_n$ de $B v_j = b_j v_j$ olan bir ortonormal taban olsun. $\langle u_i, v_j \rangle^2$ karelerinin toplamı hem $i$ üzerinden hem $j$ üzerinden $1$'dir ve $\operatorname{tr}(A \log B) = \sum_{i,j} a_i \log(b_j) \langle u_i, v_j \rangle^2$ olur. Böylece $D(A \Vert B) = \sum_{i,j} \langle u_i, v_j \rangle^2 \big( a_i \log \frac{a_i}{b_j} - a_i + b_j \big)$ elde edilir. $\langle u_i, (A - B) v_j \rangle = (a_i - b_j) \langle u_i, v_j \rangle$ olduğundan, Adım 1 şunu verir:
$$ D(A \Vert B) = \int_0^\infty \sum_{i,j} \frac{\langle u_i, (A - B) v_j \rangle^2}{b_j + s a_i} \, \frac{ds}{(1 + s)^2} . $$ {#eq:mci-entropy-integral}
Dolayısıyla $D(A \Vert B) \ge 0$ olur. $D(A \Vert B) = 0$ ise bütün $\langle u_i, (A - B) v_j \rangle$ sayıları $0$'dır ve $A = B$ olur.

*Adım 3: bir maksimum.* $k$ ve $c > 0$ sayıları için $k^2/c = \max_y (2ky - cy^2)$ olur. Koordinatları $y_{ij} = \langle u_i, R v_j \rangle$ olan gerçek bir $n \times n$ matris $R$ alalım. O zaman $\sum_{i,j} a_i y_{ij}^2 = \operatorname{tr}(R^{\mathsf T} A R)$ ve $\sum_{i,j} b_j y_{ij}^2 = \operatorname{tr}(R B R^{\mathsf T})$ olur. Böylece @eq:mci-entropy-integral içindeki toplam şudur:
$$ q_s(A, B) = \max_R \, \ell_{s,R}(A, B) , \qquad \ell_{s,R}(A, B) = 2 \operatorname{tr}\big( R^{\mathsf T} (A - B) \big) - s \operatorname{tr}(R^{\mathsf T} A R) - \operatorname{tr}(R B R^{\mathsf T}) . $$
$s$ ve $R$ sabit tutulduğunda $\ell_{s,R}$ fonksiyonu $(A, B)$'ye göre doğrusaldır.

*Adım 4: beklenen değer.* $\mathbb{E} Y$ matrisi pozitif tanımlıdır, çünkü $\langle x, (\mathbb{E} Y) x \rangle = \mathbb{E} \langle x, Yx \rangle > 0$ eşitsizliği $x \ne 0$ için geçerlidir. Aynısı $\mathbb{E} T$ için de geçerlidir. Doğrusallıktan, $\ell_{s,R}(\mathbb{E} T, \mathbb{E} Y) = \mathbb{E} \, \ell_{s,R}(T, Y) \le \mathbb{E} \, q_s(T, Y)$ eşitsizliği her $R$ için geçerlidir. Solda $R$ üzerinden maksimumu, sonra da $s$ üzerinden integrali alalım. Bütün fonksiyonlar en az $0$'dır, dolayısıyla Tonelli teoremi (@thm:fub-tonelli) @eq:mci-joint-convexity eşitsizliğini verir. $q_s(T, Y)$ fonksiyonu $s$ ile sonucun ikisine birlikte göre ölçülebilirdir, çünkü elemanları rasyonel olan $R$'ler üzerinden supremum aynı değerdedir. Olasılıkları $\theta$ ve $1 - \theta$ olan iki değerli bir ikili, dışbükeyliği verir.
:::

::: lemma lem:mci-variational (Varyasyonel formül) {lean="none: not in Mathlib"}
$H$ simetrik ve $A$ pozitif tanımlı olsun. O zaman şu geçerlidir:
$$ \operatorname{tr} e^{H + \log A} = \max_T \big( \operatorname{tr}(TH) + \operatorname{tr} A - D(T \Vert A) \big) , $$ {#eq:mci-variational}
burada $T$, pozitif tanımlı matrisler üzerinde değişir. Maksimum $T = e^{H + \log A}$ noktasındadır ve başka hiçbir $T$'de değildir.
:::

Bu, @thm:lsi-variational teoreminin matrisler için olanıdır ve $D \ge 0$ olmasından çıkar (@exr:mci-variational).

::: theorem thm:mci-lieb (Lieb içbükeylik teoremi) {lean="none: not in Mathlib"}
$H$ simetrik bir $n \times n$ matris olsun. $f(A) = \operatorname{tr} e^{H + \log A}$ fonksiyonu, pozitif tanımlı $n \times n$ matrisler üzerinde içbükeydir. Elemanları integrallenebilir olan rastgele bir pozitif tanımlı $Y$ matrisi için
$$ \mathbb{E} \operatorname{tr} e^{H + \log Y} \le \operatorname{tr} e^{H + \log \mathbb{E} Y} . $$ {#eq:mci-lieb}
:::

Bu, ihtiyacımız olan biçimiyle **Lieb içbükeylik teoremi**dir (Lieb's concavity theorem).

::: proof
@thm:mci-joint-convexity ispatındaki gibi, $\mathbb{E} Y$ pozitif tanımlıdır. $T = e^{H + \log Y}$, @eq:mci-variational içindeki maksimumun $A = Y$ için alındığı nokta olsun. Logaritma, matrisler için @eq:mci-log-integral ve baskın yakınsaklık (@thm:mct-dominated) gereğince pozitif tanımlı matrisler üzerinde süreklidir, dolayısıyla $T$ rastgele bir matristir. @thm:mci-golden-thompson ve @eq:mci-trace-norm gereğince $\operatorname{tr} T \le \operatorname{tr}(e^H Y) \le \lVert e^H \rVert \operatorname{tr} Y$ olur. Böylece $T$'nin elemanları integrallenebilirdir ve şu geçerlidir:
$$ \mathbb{E} f(Y) = \operatorname{tr}\big( (\mathbb{E} T) H \big) + \operatorname{tr} \mathbb{E} Y - \mathbb{E} D(T \Vert Y) \le \operatorname{tr}\big( (\mathbb{E} T) H \big) + \operatorname{tr} \mathbb{E} Y - D(\mathbb{E} T \Vert \mathbb{E} Y) \le f(\mathbb{E} Y) . $$
Birinci eşitsizlik @thm:mci-joint-convexity teoremidir. İkincisi, $A = \mathbb{E} Y$ için @eq:mci-variational formülüdür; burada $\mathbb{E} T$, maksimumdaki matrislerden biridir. İki değerli bir $Y$ matrisi içbükeyliği verir.
:::

@fig:mci-lieb, $f$'yi matrislerden oluşan bir doğru parçası üzerinde gösteriyor.

::: figure fig:mci-lieb {fig=p8-mci-lieb width=0.85}
@thm:mci-lieb içindeki $f$ fonksiyonu, $(1 - s) A_0 + s A_1$ doğru parçası üzerinde, düz çizgiyle; kirişi ise kesikli çizgiyle. Burada $A_0 = \operatorname{diag}(4, \frac1{10})$, $A_1 = \operatorname{diag}(\frac1{10}, 4)$ ve $H$'nin satırları $(0, 1)$ ve $(1, 0)$'dır. Düşey eksen $4$'ten başlar.
:::

::: theorem thm:mci-master (Ana eşitsizlik) {lean="none: rests on Lieb's concavity theorem"}
$X_1, \ldots, X_N$, her bir $e^{X_i}$'nin elemanları integrallenebilir olacak şekilde bağımsız rastgele simetrik $n \times n$ matrisler olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \operatorname{tr} \exp\Big( \sum_{i=1}^N X_i \Big) \le \operatorname{tr} \exp\Big( \sum_{i=1}^N \log \mathbb{E} e^{X_i} \Big) . $$ {#eq:mci-master}
:::

::: proof
$L_i = \log \mathbb{E} e^{X_i}$ ve $H_k = \sum_{i < k} X_i + \sum_{i > k} L_i$ olsun. $H_k$ ve $X_k$ matrisleri bağımsızdır. $H_k$'nin değerini sabit tutup önce $X_k$ üzerinden beklenen değer alalım. Buna Tonelli teoremi izin verir. O zaman $H = H_k$ ve $Y = e^{X_k}$ ile @eq:mci-lieb şunu verir:
$$ \mathbb{E} \operatorname{tr} e^{H_k + X_k} \le \mathbb{E} \operatorname{tr} e^{H_k + L_k} . $$
$k = N$ için sol taraf, @eq:mci-master eşitsizliğinin sol tarafıdır. $H_k + L_k = H_{k-1} + X_{k-1}$ olduğundan $k - 1$ ile devam ederiz. $k = 1$ adımından sonra geriye hiçbir rastgele matris kalmaz.
:::

Burada toplananlar sınırlı değildir ve aynı $X_i$ içindeki elemanlar birbirine herhangi bir biçimde bağımlı olabilir. @prop:mci-laplace ile birlikte teorem, $e^{\lambda X_i}$'leri integrallenebilir kılan bütün $\lambda > 0$ için şunu verir:
$$ \mathbb{P}\Big( \lambda_{\max}\Big( \sum_i X_i \Big) \ge t \Big) \le e^{-\lambda t} \operatorname{tr} \exp\Big( \sum_i \log \mathbb{E} e^{\lambda X_i} \Big) . $$ {#eq:mci-master-tail}

::: check chk:mci-lieb
1. $D(A \Vert B)$'yi $n = 1$ için hesaplayın ve @eq:mci-variational formülünü bu durumda kontrol edin.
2. @thm:mci-lieb içindeki $f$, $H = 0$ için nedir?
3. $A \mapsto \operatorname{tr} e^{H + A}$, simetrik matrisler üzerinde içbükey midir? $n = 1$ alın.
:::
