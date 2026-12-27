---
title: Eğriler, grafikler ve altmanifoldlar
source: content/N20-geometric-measure-theory/03-area-coarea/04-arco-surfaces.md
source_hash: "81bca9f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki ciltlerde uzunluk ve alanın dört tanımı vardır: eğriler için çokgenlerle, grafikler için bir integralle, küre için konilerle ve altmanifoldlar için bir hacim formuyla. Dördü de Hausdorff ölçüsüdür.

::: proposition prop:arco-surfaces (Eğriler ve yüzeyler için aynı ölçü)

1. $a < b$ olsun ve $\gamma \colon [a, b] \to \mathbb{R}^N$ Lipschitz olsun. $\gamma$'nın uzunluğu $\int_a^b |\gamma'(t)| \, dt$'dir. $\gamma$ birebir ise bu, $\mathcal{H}^1(\gamma([a, b]))$'dir.
2. $U \subset \mathbb{R}^m$ açık olsun ve $u \colon U \to \mathbb{R}$, $U$'nun her kompakt alt kümesi üzerinde Lipschitz olsun. Her ölçülebilir $A \subset U$ için şu geçerlidir:
$$ \mathcal{H}^m \big( \{ (x, u(x)) : x \in A \} \big) = \int_A \sqrt{1 + |Du|^2} \, dx . $$ {#eq:arco-graph}
3. $S^{n-1}$'in, $n \ge 1$, yüzey ölçüsü $\sigma$, her $A \subset S^{n-1}$ Borel kümesi için $\sigma(A) = \mathcal{H}^{n-1}(A)$ eşitliğini sağlar. Özel olarak $\mathcal{H}^{n-1}(S^{n-1}) = n \omega_n$.
4. $M \subset \mathbb{R}^N$, $\mathbb{R}^N$'nin metriğiyle, boyutu $m \ge 1$ olan yönlendirilmiş bir gömülü altmanifold olsun. O zaman $M$ üzerindeki kompakt destekli her sürekli $h$ fonksiyonu için $\int_M h \, dV_g = \int_M h \, d\mathcal{H}^m$ olur.
:::

::: proof
*Madde 1.* $\gamma$'nın koordinatları Lipschitz'dir, dolayısıyla mutlak süreklidir. Bu yüzden @thm:ldiff-ftc gereğince $\gamma(t) - \gamma(s) = \int_s^t \gamma'$ ve $|\gamma(t) - \gamma(s)| \le \int_s^t |\gamma'|$ olur. Bir bölüntü üzerindeki toplam, uzunluğun en çok $\int_a^b |\gamma'|$ olduğunu gösterir. Diğer yön için $[a, b]$'yi $j$ eşit parçaya bölün ve $g_j$, her parça üzerinde sabit $\frac{\gamma(t_i) - \gamma(t_{i-1})}{t_i - t_{i-1}}$ eğimine eşit olan fonksiyon olsun. O zaman $\int_a^b |g_j|$ çokgenin uzunluğudur, dolayısıyla en çok $\gamma$'nın uzunluğu kadardır. $\gamma$, $t$'de türevlenebilir ise $t$'nin bölüntünün bir noktası olmadığı $j$'ler boyunca $g_j(t) \to \gamma'(t)$ olur. Hemen her $t$'de bu, bütün $j$'ler için geçerlidir. Bütün $|g_j|$'ler en çok $\gamma$'nın sabiti kadardır, bu yüzden baskın yakınsaklık gereğince (@thm:mct-dominated) $\int |g_j| \to \int |\gamma'|$ olur. Son önerme, $m = 1$ için alan formülüdür; burada $J\gamma = |\gamma'|$'dir.

*Madde 2.* $f(x) = (x, u(x))$ dönüşümü birebirdir ve $Jf = \sqrt{1 + |Du|^2}$'dir. Bu, $U$ açık kümesi üzerinde @thm:arco-area ile verilen teoremdir.

*Madde 3.* $n = 1$ için her iki ölçü de $1$ ve $-1$ noktalarının her birine $1$ değerini verir. $n \ge 2$ olsun ve $B$, $\mathbb{R}^{n-1}$'in açık birim yuvarı olsun. $\Phi(p) = (p, \sqrt{1 - |p|^2})$ dönüşümü $B$'yi kürenin açık üst yarısı üzerine birebir örten olarak gönderir. $A$ bu yarım kürenin bir Borel alt kümesi ve $P = \Phi^{-1}(A)$ olsun. $C_A$ konisi, ölçüsü $0$ olan bir küme farkıyla, $(0, 1) \times P$'nin birebir $F(r, p) = r \Phi(p)$ dönüşümü altındaki görüntüsüdür. $|\Phi|^2 = 1$ olduğundan $\Phi$ vektörü bütün $\partial_i \Phi$'lere ortogonal bir birim vektördür. $DF$'nin sütunları $\Phi$ ve $r \, \partial_i \Phi$'dir. Bu yüzden $JF = r^{n-1} J\Phi$ olur ve
$$ \sigma(A) = n |C_A| = n \int_0^1 r^{n-1} \, dr \int_P J\Phi \, dp = \mathcal{H}^{n-1}(A) $$ {#eq:arco-cone}
eşitliği, $F$ ve $\Phi$ için alan formülünden ve Tonelli teoreminden çıkar. Alt yarı bir ayna görüntüsüdür. Ekvatorun $\sigma$ için ölçüsü $0$'dır, çünkü konisi bir hiperdüzlemin içindedir. Ekvator $\mathbb{R}^{n-1}$'in birim küresidir ve orada Lebesgue ölçüsü $0$ olan bir kümedir, dolayısıyla $\mathcal{H}^{n-1}$ ölçüsü de $0$'dır. Toplam, @prop:cvar-sphere-area gereğince $n \omega_n$'dir.

*Madde 4.* $\varphi$, açık bir $V \subset M$ kümesi üzerinde yönlendirmeye uyan bir harita ve $\psi = \varphi^{-1} \colon \varphi(V) \to \mathbb{R}^N$ olsun. Metriğin haritadaki elemanları $g_{ij} = \partial_i \psi \cdot \partial_j \psi$'dir, bu yüzden $\sqrt{\det(g_{ij})} = J\psi$ olur. $h$'nin desteği $V$'nin içindeyse @eq:stk-volume-chart ve @eq:arco-change-injective şunu verir:
$$ \int_M h \, dV_g = \int_{\varphi(V)} h(\psi(x)) \, J\psi(x) \, dx = \int_V h \, d\mathcal{H}^m , $$
önce $h \ge 0$ için, sonra $h = h^+ - h^-$ için. Genel bir $h$, birimin ayrışımı sayesinde (@thm:pou-partition-exists) bu türden fonksiyonların sonlu bir toplamıdır.
:::

Madde 2 gereğince, bir Lipschitz bölgesinin sınırı üzerinde N11'deki yüzey ölçüsü de $\mathcal{H}^{n-1}$'dir: her haritada $\sqrt{1 + |\nabla \psi|^2}$'nin integralidir (@eq:esb-surface) ve eksenlerin döndürülmesi hiçbir Hausdorff ölçüsünü değiştirmez. Madde 3 gereğince, kutupsal koordinatlardaki $\sigma$ ölçüsü (@thm:cvar-polar) küre üzerinde $\mathcal{H}^{n-1}$'dir.

@fig:arco-graph fenerle olan karşıtlığı gösteriyor. Düz parçalar grafiğe teğettir. Bu yüzden doğru eğime sahiptirler ve alanlarının toplamı @eq:arco-graph ile verilen integrale yakınsar.

::: figure fig:arco-graph {fig=n20-arco-graph width=0.75}
$u(x, y) = \frac14 (2 + x^2 - y^2)$ fonksiyonunun birim kare üzerindeki grafiği ve $16$ hücrenin merkezlerindeki teğet paralelkenarlar. Merkezi $c$ olan bir $Q$ hücresinin üzerindeki paralelkenarın alanı $\sqrt{1 + |Du(c)|^2} \, |Q|$'dur. Bu alanların toplamı $1.0779$, grafiğin alanı ise $1.0790$'dır (ikisi de yuvarlanmıştır).
:::

::: example ex:arco-torus (Simit)
$0 < a < R$ olsun. Yarıçapı $a$ olan ve merkezi $x_3$ ekseninden $R$ uzaklığında bulunan çember bu eksenin çevresinde döner. Yüzeyin dönüşümü şudur:
$$ f(s, t) = \big( (R + a \cos s) \cos t , \, (R + a \cos s) \sin t , \, a \sin s \big) , \qquad s, t \in [0, 2\pi) . $$
Bu dönüşüm birebirdir. $\partial_s f$ ve $\partial_t f$ vektörleri ortogonaldir, uzunlukları $a$ ve $R + a \cos s$'dir. Bu yüzden şu elde edilir:
$$ \mathcal{H}^2(\text{simit}) = \int_0^{2\pi} \! \int_0^{2\pi} a (R + a \cos s) \, ds \, dt = 4 \pi^2 a R . $$ {#eq:arco-torus}
$R = 2$ ve $a = 1$ için bu, $8\pi^2 = 78.96$'dır (yuvarlanmış).
:::

::: example ex:arco-archimedes (Silindirden küre)
$x_1^2 + x_2^2 = 1$, $|x_3| < 1$ silindirinin her noktasını, birim küreye rastlayana kadar eksene doğru yatay olarak hareket ettirin. Koordinatlarla şu yazılır:
$$ f(\theta, z) = \big( \sqrt{1 - z^2} \cos \theta , \, \sqrt{1 - z^2} \sin \theta , \, z \big) , \qquad 0 \le \theta < 2\pi , \ |z| < 1 . $$
Burada $\partial_\theta f$'nin uzunluğu $\sqrt{1 - z^2}$'dir. $\partial_z f$ vektörü ona ortogonaldir ve uzunluğu $\sqrt{ \frac{z^2}{1 - z^2} + 1 } = \frac{1}{\sqrt{1 - z^2}}$'dir. Bu yüzden $Jf = 1$ olur ve dönüşüm bütün alanları korur. İki kutbu çıkarılmış kürenin alanı $2\pi \cdot 2 = 4\pi$'dir. Kürenin iki paralel düzlem arasındaki bir diliminin alanı yalnızca düzlemlerin uzaklığına bağlıdır: bu uzaklığın $2\pi$ katıdır.

$\sqrt{1 - z^2}$ fonksiyonu $(-1, 1)$ üzerinde Lipschitz değildir ama kompakt alt kümeler üzerinde Lipschitz'dir. Bize gereken yalnızca budur.
:::

::: check chk:arco-surfaces
1. $[0, 4\pi]$ üzerinde $\gamma(t) = (\cos t, \sin t)$ olsun. $\gamma$'nın uzunluğu nedir ve görüntüsünün $\mathcal{H}^1$ ölçüsü nedir?
2. Bir $A \subset \mathbb{R}^2$ kümesi üzerindeki düzlemsel $u(x) = c \cdot x$ grafiğinin alanı $5|A|$'dır. $|c|$ nedir?
3. Birim kürenin, aralarındaki uzaklık $\frac12$ olan paralel düzlemler arasındaki dilimlerinden hangisinin alanı en büyüktür?
:::
