---
title: Fonksiyonların yaklaşımı
source: content/A1-linear-algebra/11-least-squares/05-approximation.md
source_hash: "95c51a50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sensör, periyodik bir sinyali her periyotta 32 kez kaydediyor. Sinyali birkaç dalga ile, yani bir sabit ve bazı $\cos jt$ ile $\sin jt$ terimleriyle betimlemek istiyorsunuz ve 32 okumaya en yakın betimlemeyi arıyorsunuz. Bu, $2n + 1$ bilinmeyen katsayılı bir en küçük kareler problemidir. Matrisinin özel bir özelliği vardır: sütunları ortogonaldir, bu yüzden normal denklemler köşegendir ve her katsayı tek bir iç çarpımdır.

## Vektör olarak örnekler

$N \ge 3$ bir doğal sayı alın ve bir periyot $[0, 2\pi)$ içinde $k = 0, 1, \dots, N - 1$ için eşit aralıklı $N$ tane $t_k = 2\pi k/N$ zamanını sabitleyin. Periyodu $2\pi$ olan bir $f$ fonksiyonu, örneklerinin vektörünü verir:
$$ \mathbf{f} = (f(t_0), f(t_1), \dots, f(t_{N-1})) \quad\text{uzay: } \mathbb{R}^N . $$
$\cos jt$ ve $\sin jt$ fonksiyonlarının örnek vektörlerine $\mathbf{c}_j$ ve $\mathbf{s}_j$ deyin. O zaman $\mathbf{c}_0 = \mathbf{1}$, birlerden oluşan vektördür. Bir trigonometrik polinom
$$ p(t) = A_0 + \sum_{j=1}^{n} (A_j \cos jt + B_j \sin jt) $$
için örnek vektörü $A_0\mathbf{c}_0 + \sum_j (A_j\mathbf{c}_j + B_j\mathbf{s}_j)$ olur. Yani en küçük kareler anlamında en iyi $p$, $\mathbf{f}$'nin $\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \dots, \mathbf{c}_n, \mathbf{s}_n$ vektörlerinin gerdiği alt uzay üzerindeki izdüşümüyle verilir. Bölüm 10'da $1, \cos x, \sin x, \dots$ fonksiyonları, bir integralle verilen iç çarpıma göre ortogonaldi (@ex:orth-orthonormal-lists). Örnekleri de $\mathbb{R}^N$'nin standart iç çarpımına göre ortogonaldir.

İspat, bir çember üzerinde eşit aralıklı noktalarla ilgili tek bir olguya dayanır.

::: lemma lem:lsq-sum-zero (Tam bir dönüş üzerindeki toplamlar)
$m$, $0 < m < N$ olan bir doğal sayı olsun. O zaman
$$ \sum_{k=0}^{N-1} \cos(m t_k) = 0 \qquad\text{ve}\qquad \sum_{k=0}^{N-1} \sin(m t_k) = 0 . $$
:::

::: proof
$\mathbf{z}_k = (\cos m t_k, \sin m t_k)$ olsun. Bu, birim çemberin $m t_k = 2\pi mk/N$ açısındaki bir noktasıdır. $\mathbf{S} = \mathbf{z}_0 + \dots + \mathbf{z}_{N-1}$ olsun. $\theta = 2\pi m/N$ açısıyla yapılan $R$ dönmesi $\mathbf{z}_k$ noktasını $\mathbf{z}_{k+1}$ noktasına götürür. $\mathbf{z}_{N-1}$ noktasını da $2\pi m$ açısındaki noktaya götürür ve bu nokta $\mathbf{z}_0$'dır. Böylece $R$ noktaları kendi aralarında permüte eder ve $R\mathbf{S} = \mathbf{S}$ olur, yani $(R - I)\mathbf{S} = \mathbf{0}$. $R - I$ matrisinin determinantı $(\cos\theta - 1)^2 + \sin^2\theta = 2 - 2\cos\theta$ olur. $0 < \theta < 2\pi$ olduğundan bu sayı 0 değildir. Demek ki $R - I$ tersinirdir ve $\mathbf{S} = \mathbf{0}$ olur. $\mathbf{S}$'nin iki elemanı, iki toplamdır.
:::

::: lean lem:lsq-sum-zero
:::

Sinüs toplamı $m = 0$ için de 0'dır. $-N < m < 0$ için de $\sin(-x) = -\sin x$ ve $\cos(-x) = \cos x$ olduğundan sinüs toplamı 0'dır ve kosinüs toplamı da 0'dır.

::: proposition prop:discrete-fourier (Örneklenmiş sinüsler ve kosinüsler ortogonaldir)
$N \ge 3$ olsun ve $j$ ile $l$, $0 \le j, l < N/2$ olan doğal sayılar olsun. O zaman indisi $N/2$'nin altında olan $\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \mathbf{c}_2, \mathbf{s}_2, \dots$ vektörleri ortogonaldir ve
$$ \mathbf{c}_0 \cdot \mathbf{c}_0 = N, \qquad \mathbf{c}_j \cdot \mathbf{c}_j = \mathbf{s}_j \cdot \mathbf{s}_j = \frac{N}{2} \quad (1 \le j < N/2) . $$
:::

::: proof
Trigonometrinin çarpım formülleri şunu verir:
$$ \begin{aligned} \mathbf{c}_j \cdot \mathbf{c}_l &= \tfrac12 \sum_k \bigl(\cos((j - l)t_k) + \cos((j + l)t_k)\bigr), \\ \mathbf{s}_j \cdot \mathbf{s}_l &= \tfrac12 \sum_k \bigl(\cos((j - l)t_k) - \cos((j + l)t_k)\bigr), \\ \mathbf{s}_j \cdot \mathbf{c}_l &= \tfrac12 \sum_k \bigl(\sin((j + l)t_k) + \sin((j - l)t_k)\bigr). \end{aligned} $$
$j$ ve $l$, $N/2$'nin altında olduğundan $j + l$ ve $j - l$ sayıları $-N$'den büyük ve $N$'den küçüktür. @lem:lsq-sum-zero ve ondan sonraki açıklama gereğince her sinüs toplamı 0'dır, bu yüzden $\mathbf{s}_j \cdot \mathbf{c}_l = 0$. Her kosinüs toplamı, $t_k$'nin önündeki çarpan 0 olmadıkça 0'dır. Bu çarpan 0 olduğunda toplam $N$'dir. $j \neq l$ için $j - l$ de $j + l$ de 0 değildir, bu yüzden $\mathbf{c}_j \cdot \mathbf{c}_l = \mathbf{s}_j \cdot \mathbf{s}_l = 0$. $j = l \ge 1$ için yalnızca $j - l$ sıfırdır ve bu $N/2$ verir. $j = l = 0$ için ikisi de sıfırdır ve $\mathbf{c}_0 \cdot \mathbf{c}_0 = N$ olur.
:::

::: lean prop:discrete-fourier
:::

## Fourier katsayıları

::: definition def:fourier-coefficient (Fourier katsayısı)
$\mathbf{f}$, $f$'nin $N$ tane $t_k$ zamanındaki örneklerinin vektörü olsun. Aşağıdaki sayıların her birine $\mathbf{f}$'nin bir ayrık **Fourier katsayısı** (Fourier coefficient) denir:
$$ a_0 = \frac{1}{N}\,\mathbf{f} \cdot \mathbf{c}_0, \qquad a_j = \frac{2}{N}\,\mathbf{f} \cdot \mathbf{c}_j, \qquad b_j = \frac{2}{N}\,\mathbf{f} \cdot \mathbf{s}_j \qquad (1 \le j < N/2) . $$
:::

::: lean def:fourier-coefficient
:::

Demek ki $a_0$, örneklerin ortalamasıdır. Her katsayı, $\mathbf{f}$'nin ortogonal $\mathbf{v}$ vektörlerinden birinden geçen doğru üzerindeki izdüşümünün $(\mathbf{f} \cdot \mathbf{v})/(\mathbf{v} \cdot \mathbf{v})$ katsayısıdır.

::: theorem thm:lsq-best-trigonometric (En iyi trigonometrik polinom)
$1 \le n < N/2$ olsun. Derecesi en çok $n$ olan bütün $p$ trigonometrik polinomları arasında $\sum_k (f(t_k) - p(t_k))^2$ kareler toplamı şu polinom için en küçüktür:
$$ p(t) = a_0 + \sum_{j=1}^{n} (a_j \cos jt + b_j \sin jt) , $$
burada katsayılar $\mathbf{f}$'nin Fourier katsayılarıdır. En küçük toplam şudur:
$$ \lVert \mathbf{f} \rVert^2 - N a_0^2 - \frac{N}{2}\sum_{j=1}^{n} (a_j^2 + b_j^2) . $$
:::

::: proof
$p$'nin örnek vektörü, $\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \dots, \mathbf{c}_n, \mathbf{s}_n$ olan $2n + 1$ vektörün gerdiği $W$ alt uzayında dolaşır. @prop:discrete-fourier gereğince bu vektörler ortogonaldir ve sıfırdan farklıdır. @prop:orth-projection-formula bu vektörlerin uzunluklarına bölünmüş hâline uygulanırsa, $\mathbf{f}$'nin $W$ üzerindeki izdüşümü $\frac{\mathbf{f} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,\mathbf{v}$ terimlerinin toplamıdır ve bu katsayılar $a_0$, $a_j$ ve $b_j$'dir. @thm:best-approximation gereğince $\mathbf{p}$ izdüşümü, $W$'nin en yakın noktasıdır. $\mathbf{f} - \mathbf{p}$, $\mathbf{p}$'ye ortogonal olduğundan $\lVert \mathbf{f} - \mathbf{p} \rVert^2 = \lVert \mathbf{f} \rVert^2 - \lVert \mathbf{p} \rVert^2$ olur. $\lVert \mathbf{p} \rVert^2$ ise ortogonal terimlerin uzunluklarının karelerinin toplamıdır: $N a_0^2 + \frac{N}{2}\sum (a_j^2 + b_j^2)$.
:::

::: lean thm:lsq-best-trigonometric
:::

En küçük kareler matrisinin sütunları ortogonaldir, bu yüzden $A^{\mathsf T}A$ köşegendir ve normal denklemleri çözmek, her bilinmeyen için bir bölme yapmak demektir. İkinci bir kazanç daha var. $n + 1$ dereceli terimleri eklediğinizde $n$'ye kadar olan derecelerin katsayıları aynı kalır. Sütunları ortogonal olmayan durumlarda, örneğin @sec:fitting kısmındaki $1, t, t^2, \dots$ kuvvetlerinde, her yeni sütun bütün eski katsayıları değiştirir.

::: example ex:lsq-square-wave (Bir kare dalga)
$f$, $(0, \pi)$ üzerinde $1$, $(\pi, 2\pi)$ üzerinde $-1$, $0$ ve $\pi$ noktalarında $0$ değerini alan kare dalga olsun ve $N = 32$ alın. İki örnek 0 olduğundan $\lVert \mathbf{f} \rVert^2 = 30$ olur. Kare dalga tek fonksiyondur, $f(-t) = -f(t)$, ve örnekler öyle eşleşir ki her $a_j$ sıfırdır. Fonksiyon ayrıca $f(t + \pi) = -f(t)$ koşulunu sağlar. Bu, çift $j$ için her $b_j$'yi sıfır yapar. Diğerleri şunlardır:
$$ b_1 = 1.269, \qquad b_3 = 0.412, \qquad b_5 = 0.234, \qquad b_7 = 0.152 . $$
@thm:lsq-best-trigonometric gereğince, $\sin t$'ye kadar, $\sin 3t$'ye kadar ve $\sin 7t$'ye kadar olan terimlerle hata karelerinin toplamları $30 - 16 b_1^2 = 4.23$, sonra $1.51$, sonra $0.27$ olur. @fig:fourier-square-wave üç trigonometrik polinomu çizer.
:::

::: figure fig:fourier-square-wave {fig=a1-fourier-square-wave width=1}
Bir kare dalganın 32 örneği için, $\sin t$'ye kadar, $\sin 3t$'ye kadar ve $\sin 7t$'ye kadar olan terimlerle en iyi trigonometrik polinomlar. Noktalar örneklerdir. Örneklerdeki hata karelerinin toplamları $4.23$, $1.51$ ve $0.27$'dir.
:::

Hesabın ardındaki resim, bu bölümün girişindeki resimdir. Yalnızca $\mathbb{R}^3$ yerine $\mathbb{R}^{32}$ içindedir. $\mathbf{s}_1/4$ ve $\mathbf{s}_3/4$ vektörleri ortonormaldir ve bir düzlem gerer. $\mathbf{f}$'nin bu düzlem üzerindeki izdüşümünün koordinatları $\mathbf{f} \cdot \mathbf{s}_1/4 = 4b_1 = 5.08$ ve $4b_3 = 1.65$ olur. Artığın uzunluğu $\sqrt{1.51} \approx 1.23$ olur. Bu üç sayı, @fig:fourier-projection içinde görüldüğü gibi, $\mathbf{f}$'yi 3 boyutlu bir uzaya yerleştirir.

::: figure fig:fourier-projection {fig=a1-fourier-projection width=0.7}
$\mathbb{R}^{32}$ içindeki örneklenmiş kare dalga $\mathbf{f}$; $\mathbf{s}_1/4$, $\mathbf{s}_3/4$ ve artık olmak üzere üç yönde çizilmiştir. Örneklenmiş $\sin t$ ve $\sin 3t$ düzlemi üzerindeki izdüşümü $5.08\,\mathbf{s}_1/4 + 1.65\,\mathbf{s}_3/4$'tür ve artık bu düzleme ortogonaldir.
:::

$N$ büyüdükçe katsayılardaki toplamlar integrale dönüşür. $\frac{2}{N}\sum_k f(t_k)\sin(j t_k)$ toplamı, $f(t)\sin jt$ için $2\pi/N$ adımlı bir Riemann toplamının $\frac{1}{\pi}$ katıdır. Bu yüzden az sıçramalı bir fonksiyon için $\frac{1}{\pi}\int_0^{2\pi} f(t)\sin jt\,dt$ değerine yaklaşır. Kare dalga için bu limit $4/(\pi j)$ olur ve $j = 1, 3, 5, 7$ için $1.273$, $0.424$, $0.255$ ve $0.182$'dir. Örnekteki katsayılar biraz daha küçüktür. Bu limitler klasik Fourier katsayılarıdır; yani @ex:orth-orthonormal-lists içindeki iç çarpımla donatılmış fonksiyon uzayında izdüşümün katsayılarıdır. Analiz, sonsuz toplamları sonraki ciltlerde inceler.

::: pitfall pit:lsq-aliasing
Örnekler, hızlı bir dalgayı yavaş bir dalgadan ayıramaz. $N = 4$ için $\sin 3t$'nin $0, \tfrac{\pi}{2}, \pi, \tfrac{3\pi}{2}$ noktalarındaki örnekleri $(0, -1, 0, 1)$ olur; bunlar $-\sin t$'nin örnekleridir. Genel olarak $\cos((N - j)t)$ ile $\cos jt$ fonksiyonlarının örnekleri aynıdır. @prop:discrete-fourier bu yüzden $j = N/2$'nin altında durur. Çift $N$ için $j = N/2$'de $\mathbf{s}_{N/2}$ vektörü $\mathbf{0}$'dır ve $\mathbf{c}_{N/2} = (1, -1, 1, \dots)$ vektörünün uzunluğunun karesi $N/2$ değil, $N$'dir.
:::

::: check chk:approximation
1. $N = 4$ için $\mathbf{c}_0$, $\mathbf{c}_1$ ve $\mathbf{s}_1$ vektörlerini yazın ve ortogonal olduklarını kontrol edin.
2. $N = 4$ ile $\mathbf{f} = (1, 2, 3, 2)$ örneklerinin ayrık Fourier katsayıları $a_0$, $a_1$ ve $b_1$'i bulun.
3. $\cos(n + 1)t$ terimini eklediğinizde eski katsayılar neden aynı kalır?
:::
