---
title: Gauss genişliği ve rastgele alt uzaylar
source: content/P8-high-dimensional-probability/08-gaussian-comparison/08-gcp-width.md
source_hash: "c09e1cd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{E} \sup_{t \in T} \langle g, t \rangle$ beklenen değeri, çap ya da hacim gibi, bir $T$ kümesinin bir büyüklüğüdür. Kendi adı ve kendi kuralları vardır.

::: definition def:gcp-width (Gauss genişliği) {lean="none: not in Mathlib"}
$T \subseteq \mathbb{R}^n$ boş olmayan bir küme ve $g$, $\mathbb{R}^n$'de standart bir Gauss vektörü olsun.
$$ w(T) = \mathbb{E} \sup_{t \in T} \langle g, t \rangle \in [0, \infty] $$ {#eq:gcp-width}
sayısına $T$'nin **Gauss genişliği** (Gaussian width) denir.
:::

Bir $\nu$ birim vektörü için $\sup_{s, t \in T} \langle \nu, s - t \rangle$ sayısı, @fig:gcp-width içindeki gibi, $T$'nin normal yönü $\nu$ olan iki destek düzleminin uzaklığıdır. Aşağıdaki kural 3 gereğince $w(T)$, bu uzaklığın $\nu = g/\lvert g \rvert$ için $\lvert g \rvert$ ağırlığıyla alınan ortalamasının yarısıdır.

::: figure fig:gcp-width {fig=p8-gcp-width width=0.7}
Dışbükey bir küme ve $\nu$ yönündeki genişliği, yani çift yönlü okun uzunluğu. Kesikli doğrular $\nu$'ye ortogonaldir. Kümeye, $\langle \nu, t \rangle$ değeri en büyük olan bir $t$ noktasında ve $\langle \nu, s \rangle$ değeri en küçük olan bir $s$ noktasında değerler.
:::

::: proposition prop:gcp-width (Genişlik için kurallar) {lean="none: not in Mathlib"}
$S, T \subseteq \mathbb{R}^n$ boş olmayan kümeler ve $\Delta(T)$, $T$'nin çapı olsun.

1. $S \subseteq T$ ise $w(S) \le w(T)$ olur. $T$'nin kapanışının ve dışbükey örtüsünün genişliği $w(T)$'dir.
2. Her $U$ ortogonal matrisi ve her $y \in \mathbb{R}^n$ için $w(UT + y) = w(T)$ olur. Ayrıca $w(S + T) = w(S) + w(T)$ ve $a \in \mathbb{R}$ için $w(aT) = \lvert a \rvert w(T)$ olur.
3. $w(T) = \frac12 \mathbb{E} \sup_{s, t \in T} \langle g, s - t \rangle$.
4. $\frac1{\sqrt{2\pi}} \Delta(T) \le w(T) \le \frac{\sqrt n}2 \Delta(T)$. Dolayısıyla $w(T)$ ancak ve ancak $T$ sınırlı ise sonludur.
5. $\psi : T \to \mathbb{R}^k$ dönüşümü bütün $s, t \in T$ için $\lvert \psi(s) - \psi(t) \rvert \le \lvert s - t \rvert$ koşulunu sağlıyorsa $w(\psi(T)) \le w(T)$ olur.
:::

İspat @exr:gcp-width-rules alıştırmasıdır. Kural 5, Sudakov ve Fernique'in eşitsizliğidir.

::: proposition prop:gcp-width-table (Bazı kümelerin genişlikleri) {lean="none: not in Mathlib"}
1. $\mathbb{R}^n$'nin birim küresinin ve birim yuvarının genişliği $a_n = \mathbb{E} \lvert g \rvert$ sayısıdır ve $\sqrt{n - 1} \le a_n \le \sqrt n$ olur.
2. $[-1, 1]^n$ küpünün genişliği $n \sqrt{2/\pi}$ sayısıdır.
3. $\ell^1$'in $\{ x : \sum_i \lvert x_i \rvert \le 1 \}$ yuvarının genişliği $\mathbb{E} \max_i \lvert g_i \rvert \le \sqrt{2 \log(2n)}$ olur. Bu yuvarın $2n$ köşesinin kümesi aynı genişliğe sahiptir.
4. $1 \le s \le n$ olmak üzere, sıfır olmayan koordinatlarının sayısı en çok $s$ olan birim vektörlerin kümesinin genişliği en çok $\sqrt s + \sqrt{2 s \log(en/s)}$ olur.
5. Yarıçapı $r$ olan bir yuvardaki $N$ noktadan oluşan bir kümenin genişliği en çok $r \sqrt{2 \log N}$ olur.
:::

::: proof
1. Supremum $\lvert g \rvert$ değeridir. Alt sınır için @exr:gcp-mean-length alıştırmasına bakın.
2. Supremum $\sum_i \lvert g_i \rvert$ toplamıdır ve $\mathbb{E} \lvert g_i \rvert = \sqrt{2/\pi}$ olur.
3. $\sum_i \lvert x_i \rvert \le 1$ için $\langle g, x \rangle \le \max_i \lvert g_i \rvert$ olur ve bir $\pm e_i$ köşesinde eşitlik vardır. Sınır, $\sigma = 1$ ile @prop:sgv-maximum önermesidir.
4. Bu, @exr:gcp-sparse alıştırmasıdır.
5. Kural 2 gereğince yuvarın merkezini $0$ alabiliriz. O zaman $\lvert t \rvert \le r$ olmak üzere $\langle g, t \rangle \sim N(0, \lvert t \rvert^2)$ olur ve @prop:sgv-maximum uygulanır.
:::

Genişlik açısından $\ell^1$ yuvarı küçüktür. Çapı $2$ olduğu hâlde genişliği $\sqrt{\log n}$ mertebesindedir.

## Bir kümeyi ıskalayan rastgele alt uzaylar {#sec:gcp-escape}

$E$, $\mathbb{R}^n$'nin rastgele bir alt uzayı ve $T$, $S^{n-1}$ küresi üzerinde bir küme olsun. $E$ ne zaman $T$'yi ıskalar? $m \le n$ olmak üzere $m \times n$ boyutlu bir $G$ Gauss matrisinin çekirdeği böyle bir alt uzay verir. Boyutu hemen hemen kesin olarak $n - m$'dir, çünkü $G$'nin her satırı hemen hemen kesin olarak üstündeki satırların germesinin dışındadır. Bir $Q$ ortogonal matrisi için $GQ$ matrisinin dağılımı $G$'nin dağılımıdır ve çekirdeği $Q^{\mathsf T} \ker G$ olur. Dolayısıyla $\ker G$'nin dağılımı, Kısım 3.7'deki gibi, dönmeler altında değişmezdir.

::: theorem thm:gcp-escape (Gordon kaçış teoremi) {lean="none: not in Mathlib"}
$T \subseteq S^{n-1}$ kapalı ve boş olmayan bir küme, $G$ elemanları bağımsız ve $N(0, 1)$ dağılımlı olan $m \times n$ boyutlu bir matris ve $a_m = \mathbb{E} \lvert g^{(m)} \rvert$ olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \min_{x \in T} \lvert Gx \rvert \ge a_m - w(T) . $$ {#eq:gcp-escape-mean}
$w(T) < a_m$ ise şu geçerlidir:
$$ \mathbb{P}( \ker G \cap T \ne \emptyset ) \le \exp\Big( - \frac{(a_m - w(T))^2}2 \Big) . $$ {#eq:gcp-escape}
:::

Bu teoreme **Gordon kaçış teoremi** (Gordon's escape theorem) denir. Koşul $m$ koboyutu üzerinedir, çünkü $a_m$ yaklaşık olarak $\sqrt m$ kadardır. @fig:gcp-escape en küçük durumu gösteriyor.

::: figure fig:gcp-escape {fig=p8-gcp-escape width=0.55}
$\mathbb{R}^3$'ün birim küresi üzerinde kapalı bir $T$ kümesi ve $0$'dan geçip onu ıskalayan bir doğru. Burada $m = 2$'dir. Doğrunun kesikli parçası kürenin içinde ya da arkasındadır, noktalı eğri ise ekvatorun arka tarafıdır.
:::

::: proof
@eq:gcp-gordon-finite eşitsizliği her sonlu $E \subseteq T$ kümesi ve her sonlu $F \subseteq S^{m-1}$ kümesi için geçerlidir. $E$ ve $F$, $T$'nin ve $S^{m-1}$'in sayılabilir yoğun alt kümelerine doğru büyüsün. @thm:gcp-gaussian-matrix teoreminin ispatındaki gibi şunu elde ederiz:
$$ \mathbb{E} \min_{x \in T} \langle g, x \rangle + a_m \le \mathbb{E} \min_{x \in T} \lvert Gx \rvert . $$
İlk terim $-w(T)$'dir, çünkü $-g$'nin dağılımı $g$'nin dağılımıdır.

$\Psi(G) = \min_{x \in T} \lvert Gx \rvert$ fonksiyonu $\lvert \Psi(G) - \Psi(G') \rvert \le \lVert G - G' \rVert \le \lVert G - G' \rVert_F$ koşulunu sağlar. $T$ kümesi kompakttır, bu yüzden $\ker G$ ancak ve ancak $\Psi(G) = 0$ ise $T$ ile kesişir. Bu olay $\{ \Psi - \mathbb{E} \Psi \le -(a_m - w(T)) \}$ olayının içindedir ve @thm:lsi-herbst teoremi @eq:gcp-escape eşitsizliğini verir.
:::

$T$ kapalı değilse teoremi, aynı genişliğe sahip olan kapanışı için kullanın. Boyutu $k$ olan bir $L$ alt uzayındaki $T = S^{n-1} \cap L$ küresi için koşul neredeyse gereklidir. Burada $w(T) = a_k$ olur ve $a_k < a_m$, $k < m$ demektir. $k > m$ için boyutu $n - m$ olan her alt uzay $T$ ile kesişir.

::: example ex:gcp-cap ($\mathbb{R}^{100}$ içinde bir takkeyi ıskalayan bir düzlem)
$T$, $e_1$ ile açısı en çok $45^\circ$ olan bütün $x \in S^{99}$ noktalarının takkesi olsun. $T$'nin bir noktası, $x_1 \in [\frac{1}{\sqrt2}, 1]$ ve $\lvert x' \rvert \le \frac1{\sqrt2}$ olmak üzere $x = x_1 e_1 + x'$ biçimindedir. Dolayısıyla $g = g_1 e_1 + g'$ ile şunu buluruz:
$$ w(T) \le \mathbb{E} \max\big( g_1, \tfrac{1}{\sqrt2} g_1 \big) + \tfrac1{\sqrt2} \, \mathbb{E} \lvert g' \rvert = \Big( 1 - \frac1{\sqrt2} \Big) \frac1{\sqrt{2\pi}} + \frac{a_{99}}{\sqrt2} = 7.13 . $$
Rastgele bir düzlem $98 \times 100$ boyutlu bir matrisin çekirdeğidir ve $a_{98} = 9.87$ olur. Dolayısıyla takkeyle en çok $e^{-2.73^2/2} \le 0.025$ olasılıkla kesişir. Gerçek olasılık $2^{-49}$'dur. Nitekim $e_1$'in düzleme izdüşümünün uzunluğunun karesi, beklenen değeri $1$ olan bağımsız $E_k$ üstel değişkenleriyle $E_1/(E_1 + \cdots + E_{50})$ ifadesinin dağılımına sahiptir. Bu kare, $\mathbb{P}(E_1 > E_2 + \cdots + E_{50}) = (\mathbb{E} e^{-E_2})^{49} = 2^{-49}$ olasılıkla $\frac12$'den büyüktür.
:::

::: check chk:gcp-width
1. $\mathbb{E} \sup_T \lvert \langle g, t \rangle \rvert$ bir ötelemeyle değiştiği hâlde $w(T)$ neden değişmez?
2. Kapalı bir $T \subseteq S^{n-1}$ kümesi için $w(T) \le 5$ olsun. @eq:gcp-escape eşitsizliği hangi $m$ değerleri için $\ker G$'nin $T$'yi en az $0.99$ olasılıkla ıskaladığını gösterir?
:::
