---
title: Bir galeri
source: content/P8-high-dimensional-probability/02-random-vectors/04-rvd-gallery.md
source_hash: "1e953fd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beş izotrop dağılım sonraki bölümlerde yeniden karşımıza çıkar. Bunlar izdüşümlerinin kuyrukları bakımından birbirinden ayrılır. Bu kuyrukları bir sonraki kısım ölçer.

Birinci dağılım küre üzerindeki düzgün dağılımdır. $S^{n-1}$ üzerinde N6'daki yüzey ölçüsü $\sigma$ olsun (@def:cvar-surface-measure). Küre üzerindeki düzgün olasılık ölçüsü için $\sigma_{n-1} = \sigma / \sigma(S^{n-1})$, bu dağılıma sahip rastgele bir nokta için $\theta$ yazarız. @thm:cvar-polar gereğince $\sigma_{n-1}$ dönmeler altında değişmezdir: her ortogonal $Q$ matrisi için $Q\theta$, $\theta$ ile aynı dağılıma sahiptir. Sıradaki lemma bu dağılımı Gauss vektörlerinden elde eder.

::: lemma lem:rvd-direction (Bir Gauss vektörünün uzunluğu ve yönü) {lean="none: the surface measure is there, the independence is not"}
$\mathbb{R}^n$ içindeki standart bir Gauss vektörünün $g / \lvert g \rvert$ yönü $S^{n-1}$ üzerinde düzgün dağılır ve $\lvert g \rvert$ uzunluğundan bağımsızdır.
:::

::: proof
$f : S^{n-1} \to [0, \infty)$ ve $h : (0, \infty) \to [0, \infty)$ Borel fonksiyonları olsun. $g = 0$ olayının olasılığı $0$'dır. $g$'nin yoğunluğu yalnızca $\lvert x \rvert$ değerine bağlıdır, bu yüzden kutupsal koordinatlarda (@thm:cvar-polar) integral bir çarpımdır:
$$ \mathbb{E} \Big[ f\Big( \frac{g}{\lvert g \rvert} \Big) h(\lvert g \rvert) \Big] = \int_{S^{n-1}} f \, d\sigma \cdot \int_0^\infty h(r) \, \frac{r^{n-1} e^{-r^2/2}}{(2\pi)^{n/2}} \, dr = \int_{S^{n-1}} f \, d\sigma_{n-1} \cdot \int_0^\infty h(r) \, p_n(r) \, dr , $$
burada $p_n$, @eq:rvd-length-density ile verilen yoğunluktur. $h = 1$ alınınca bu eşitlik $g / \lvert g \rvert$ vektörünün dağılımını verir, çarpım da bağımsızlığı verir.
:::

::: proposition prop:rvd-gallery (İzotrop dağılımlar) {lean="none: a list of examples"}
$\mathbb{R}^n$ içindeki şu rastgele vektörler izotroptur:

1. $\sqrt n \, \theta$; burada $\theta$, $S^{n-1}$ üzerinde düzgün dağılır;
2. $\{-1, 1\}^n$ küpünün, koordinatları bağımsız rastgele işaretler olan rastgele bir noktası;
3. standart Gauss vektörü $g$;
4. $\sqrt n \, e_J$; burada $e_1, \ldots, e_n$ bir ortonormal tabandır ve $J$, $\{1, \ldots, n\}$ üzerinde düzgün dağılır;
5. $\sqrt{N/A} \, u_J$; burada $u_1, \ldots, u_N \in \mathbb{R}^n$ vektörleri $A > 0$ olmak üzere $\sum_{i=1}^N u_i u_i^{\mathsf T} = A I_n$ eşitliğini sağlar ve $J$, $\{1, \ldots, N\}$ üzerinde düzgün dağılır.
:::

::: proof
(1) Bir koordinatın işaretini değiştirmek ve iki koordinatın yerini değiştirmek ortogonal dönüşümlerdir, bu yüzden $\theta$'nın dağılımını korurlar. Birincisi $i \ne j$ için $\mathbb{E}[\theta_i \theta_j] = -\mathbb{E}[\theta_i \theta_j] = 0$ verir. İkincisi $\mathbb{E}[\theta_i^2] = \mathbb{E}[\theta_j^2]$ verir ve bu $n$ sayının toplamı $\mathbb{E} \lvert \theta \rvert^2 = 1$'dir. Demek ki her biri $\frac1n$'dir.

(2), (3) Koordinatlar bağımsızdır, beklenen değerleri $0$ ve varyansları $1$'dir.

(5) $\mathbb{E}[u_J u_J^{\mathsf T}] = \frac1N \sum u_i u_i^{\mathsf T} = \frac AN I_n$.

(4) Bu, $N = n$ ve $A = 1$ ile (5) maddesidir, çünkü $\sum e_i e_i^{\mathsf T} = I_n$.
:::

@fig:rvd-gallery beş dağılımı düzlemde gösteriyor. $n$ boyutta küpün $2^n$ noktası vardır, tabanın ise yalnızca $n$ noktası vardır.

::: figure fig:rvd-gallery {fig=p8-rvd-gallery width=1.0 panels=5}
Düzlemde beş izotrop dağılım. Kesikli çizgili her çemberin yarıçapı $\sqrt2$'dir. (a) Yarıçapı $\sqrt2$ olan çember. (b) İşaretler küpü. (c) Bir Gauss örneklemi ve yoğunluğun iki seviye eğrisi. (d) Tabanın $\sqrt2$ katı. (e) Aralarındaki açılar $120$ derece olan üç vektör.
:::

(5) maddesinde $N > n$ ise ve hiçbir $u_i$ $0$ değilse, $u_i$ vektörleri ikişer ikişer ortogonal değildir. Ama $\sum u_i u_i^{\mathsf T} = A I_n$ özdeşliği $x$'e uygulanınca şunu verir:
$$ \sum_{i=1}^N \langle x, u_i \rangle \, u_i = A x , \qquad \sum_{i=1}^N \langle x, u_i \rangle^2 = A \lvert x \rvert^2 , $$ {#eq:rvd-frame}
yani $u_i$ vektörleriyle çarpımlar, bir tabandaki koordinatlar gibi, $x$'i belirler. Sinyal işlemede böyle bir aileye sıkı çatı denir. $N > n$ olduğunda çarpımlardaki hatalar birbirini kısmen götürür ve kaybolan bir çarpım sık sık geri kazanılabilir (@exr:rvd-frame).

::: example ex:rvd-triangle (Bir eşkenar üçgen)
$k = 0, 1, 2$ için $u_k = (\cos \frac{2\pi k}{3}, \sin \frac{2\pi k}{3})$ olsun; bunlar @fig:rvd-frame içindeki birim vektörlerdir. O zaman
$$ \sum_{k=0}^{2} u_k u_k^{\mathsf T} = \begin{pmatrix} 1 + \frac14 + \frac14 & 0 \\ 0 & 0 + \frac34 + \frac34 \end{pmatrix} = \frac32 \, I_2 . $$
Burada $N = 3$ ve $A = \frac32$'dir, bu yüzden $\sqrt2 \, u_J$ izotroptur. Genel olarak iz, $n A = \sum \lvert u_i \rvert^2$ eşitliğini verir.
:::

::: figure fig:rvd-frame {fig=p8-rvd-frame width=0.9 panels=2}
(a) Aralarındaki açılar eşit olan üç birim vektör. (b) Üç çarpımından elde edilen $x = (1.2, 0.9)$ vektörü: art arda eklenen $\frac23 \langle x, u_k \rangle u_k$ okları $x$'te biter.
:::

::: check chk:rvd-gallery
1. Beş dağılımdan hangisinin koordinatları her boyutta bağımsızdır?
2. Düzlemdeki dört $\pm e_1, \pm e_2$ vektörü (5) maddesindeki özdeşliği sağlar mı? Hangi $A$ ile?
3. $n = 1$ için $\theta$'nın dağılımı nedir?
:::
