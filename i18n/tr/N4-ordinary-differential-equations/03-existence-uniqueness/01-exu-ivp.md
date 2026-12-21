---
title: Sistemler için başlangıç değer problemi
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/01-exu-ivp.md
source_hash: "8d4bca7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1 ve N3, Picard ve Lindelöf teoremini iki biçimde ispatladı. N1 onu tek bir denklem için kısa bir aralıkta ispatladı (@thm:picard-lindelof), N3 ise sağ tarafın sınırlı ve Lipschitz olduğu bir kutuda bir sistem için ispatladı (@thm:cmap-picard-local). Her iki biçim de verinin başlangıç noktası çevresindeki bir kutuda verilmesini ister. Bu kitabın denklemleri başka kümelerde verilir: sarkaç bütün $\mathbb{R}^2$ üzerinde, bir popülasyon modeli bir kadranda, karekök içeren bir denklem bir yarı düzlemde. Bu kısım, bölümün tamamı için ortamı belirler.

## Açık bir küme üzerinde sistemler

$U$, $\mathbb{R} \times \mathbb{R}^n$ içinde açık bir küme olsun ve $\mathbf{f} \colon U \to \mathbb{R}^n$ sürekli olsun. Şu sistemi inceliriz:
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) . $$ {#eq:exu-system}
Bir çözüm, birden fazla noktası olan bir $J$ aralığında tanımlı, türevlenebilir bir $\mathbf{x} \colon J \to \mathbb{R}^n$ dönüşümüdür ve her $t \in J$ için $(t, \mathbf{x}(t)) \in U$ ve $\mathbf{x}'(t) = \mathbf{f}(t, \mathbf{x}(t))$ sağlanır. $J$'nin $J$ içinde bulunan bir uç noktasında türev tek yönlüdür. $(t, \mathbf{x}(t))$ noktalarının kümesi çözümün grafiğidir ve $U$ içinde yer alır. Bir $(t_0, \mathbf{x}_0) \in U$ noktası için başlangıç değer problemi, $t_0 \in J$ olan ve şu koşulu sağlayan bir çözüm arar:
$$ \mathbf{x}(t_0) = \mathbf{x}_0 . $$ {#eq:exu-initial}
Bir çözüm süreklidir, bu yüzden $t \mapsto \mathbf{f}(t, \mathbf{x}(t))$ süreklidir ve $\mathbf{x}'$ de süreklidir. Her çözüm $C^1$ sınıfındandır.

$\mathbb{R}^n$ üzerinde bir $\lVert \cdot \rVert$ normu alırız. $\mathbb{R}^n$ üzerindeki bütün normlar denktir (@prop:nsp-norms-equivalent), bu yüzden bölümde norm kullanan her ifade, başka sabitlerle de olsa, bütün normlar için geçerlidir. N3 maksimum normunu kullandı, düzlemde ise Öklid normu çoğu zaman daha doğaldır. Sürekli bir $\mathbf{v} \colon [a, b] \to \mathbb{R}^n$ dönüşümünün integrali, koordinatlarının integrallerinden oluşan vektördür ve her norm için $\lVert \int_a^b \mathbf{v} \rVert \le \int_a^b \lVert \mathbf{v} \rVert$ geçerlidir, çünkü eşitsizlik Riemann toplamları için doğrudur ve limite geçer.

N1 ve N3'te olduğu gibi, sistem bir integral denklemine denktir. $\mathbf{x} \colon J \to \mathbb{R}^n$ sürekli olsun, grafiği $U$ içinde bulunsun ve $t_0 \in J$ olsun. O zaman $\mathbf{x}$, ancak ve ancak şu eşitlik sağlanıyorsa @eq:exu-system ve @eq:exu-initial denklemlerini çözer:
$$ \mathbf{x}(t) = \mathbf{x}_0 + \int_{t_0}^{t} \mathbf{f}(s, \mathbf{x}(s)) \, ds \qquad (t \in J) . $$ {#eq:exu-integral}
Bu, her koordinata uygulanan @lem:ode-integral-equation lemmasıdır. İspatlarda integral biçimini kullanırız: yalnızca sürekliliği ister ve $\mathbf{f}$ için yapılan tahminleri $\mathbf{x}$ için tahminlere çevirir.

Bölüm 2'de olduğu gibi, $n$. mertebeden bir denklem @eq:exu-system biçiminde bir sistemdir. $\theta'' = -\sin \theta$ sarkacı için $x_1 = \theta$ ve $x_2 = \theta'$ koordinatları şunu verir:
$$ x_1' = x_2 , \qquad x_2' = -\sin x_1 , $$ {#eq:exu-pendulum}
burada $U = \mathbb{R} \times \mathbb{R}^2$ alınır. Sağ taraf $t$'ye bağlı değildir. Bu tür sistemler, Bölüm 1'de olduğu gibi, otonomdur ve @sec:exu-flow bunları inceler.

## Lipschitz koşulları

N3, bütün $[a, b] \times \mathbb{R}^n$ şeridinde (@eq:cmap-lipschitz) ya da bir kutuda $\mathbf{x}$'e göre bir Lipschitz koşulu istedi. Doğrusal olmayan çok az sistem birincisini sağlar ve ikincisi kutuya bağlıdır. Doğal koşul yereldir.

::: definition def:exu-locally-lipschitz (Yerel Lipschitz)
$U$'nun her noktasının bir $V \subseteq U$ komşuluğu ve şu koşulu sağlayan bir $L \ge 0$ sayısı varsa, $\mathbf{f} \colon U \to \mathbb{R}^n$ dönüşümüne $\mathbf{x}$'e göre **yerel Lipschitz** (locally Lipschitz) denir:
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \, \lVert \mathbf{x} - \mathbf{y} \rVert \qquad \text{şu noktaların her biri için: } (t, \mathbf{x}), (t, \mathbf{y}) \in V . $$
:::

::: lean def:exu-locally-lipschitz
:::

$L$ sabiti noktadan noktaya değişebilir. $\mathbb{R}^2$ üzerinde $f(t, x) = x^2$ fonksiyonu yerel Lipschitz'tir, çünkü $|x|, |y| \le R$ için $|x^2 - y^2| = |x + y| \, |x - y| \le 2R |x - y|$ olur. Ancak hiçbir $[a, b] \times \mathbb{R}$ şeridinde Lipschitz koşulunu sağlamaz. $f(t, x) = |x|^{2/3}$ fonksiyonu yerel Lipschitz değildir: bir $(t, 0)$ noktasının yakınında $|x|^{2/3}/|x| = |x|^{-1/3}$ oranı sınırsızdır. @sec:exu-peano bu fonksiyon için neyin ters gittiğini gösterir.

Koşul bütün pürüzsüz sağ taraflar için geçerlidir. $U$ üzerinde bir $\mathbf{f}$ dönüşümü için, $(t, \mathbf{x})$ noktasında $\partial f_i/\partial x_j$ kısmi türevlerinden oluşan $n \times n$ matrisi $D_{\mathbf{x}}\mathbf{f}(t, \mathbf{x})$ ile gösteririz.

::: proposition prop:exu-c1-lipschitz (Pürüzsüz alanlar yerel Lipschitz'tir)
$\partial f_i / \partial x_j$ kısmi türevleri $U$ üzerinde var ve sürekli olsun. O zaman $\mathbf{f}$, $\mathbf{x}$'e göre yerel Lipschitz'tir.
:::

::: proof
$(t_0, \mathbf{x}_0) \in U$ olsun. $U$ açık olduğu için, $V = [t_0 - a, t_0 + a] \times \bar B$ kümesinin $U$ içinde kaldığı $a, r > 0$ sayıları vardır; burada $\bar B$, $\mathbf{x}_0$ merkezli $r$ yarıçaplı kapalı yuvardır. $V$ kapalı ve sınırlıdır, bu yüzden kompakttır (@thm:cpt-heine-borel). $(t, \mathbf{x}) \mapsto \lVert D_{\mathbf{x}}\mathbf{f}(t, \mathbf{x}) \rVert$ fonksiyonu süreklidir, bu yüzden $V$ üzerinde bir $L$ maksimumu vardır (@thm:mcont-extreme-value). $|t - t_0| \le a$ olan bir $t$ sabitleyelim. Kısmi türevleri sürekli olduğu için $\mathbf{x} \mapsto \mathbf{f}(t, \mathbf{x})$ dönüşümü $\bar B$ yuvarının bir komşuluğunda türevlenebilirdir ve yuvar dışbükeydir. @cor:chain-convex-lipschitz, $r$ yarıçaplı açık yuvara uygulanıp süreklilikle kapanışına genişletilince, $\mathbf{x}, \mathbf{y} \in \bar B$ için $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ verir. $V$'nin içi, bu sabitle $(t_0, \mathbf{x}_0)$ noktasının bir komşuluğudur.
:::

::: lean prop:exu-c1-lipschitz
:::

@eq:exu-pendulum sarkacında $D_{\mathbf{x}}\mathbf{f} = \begin{bmatrix} 0 & 1 \\ -\cos x_1 & 0 \end{bmatrix}$ olur ve Öklid normu için operatör normu en çok $1$'dir. Bu üst sınır, dışbükey olan bütün $\mathbb{R}^2$ üzerinde geçerlidir, bu yüzden sarkaç bütün düzlemde $L = 1$ ile bir Lipschitz koşulunu sağlar. Sürekli katsayılı bir $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ doğrusal sisteminde $D_{\mathbf{x}}\mathbf{f} = A(t)$ olur, bu yüzden her $[a, b] \times \mathbb{R}^n$ şeridinde bir Lipschitz koşulunu sağlar.

Komşuluk yerel bir nesnedir. Sonraki kısımların ispatları daha büyük kümeler üzerinde bir sabite ihtiyaç duyar: yerel teoremin kutusunda ve bir çözümün terk edebileceği bir kompakt kümede.

::: lemma lem:exu-compact-lipschitz (Her kompakt küme üzerinde bir sabit)
$\mathbf{f}$, $U$ üzerinde sürekli ve $\mathbf{x}$'e göre yerel Lipschitz olsun ve $K \subseteq U$ kompakt olsun. O zaman, $K$'deki her $(t, \mathbf{x}), (t, \mathbf{y})$ için $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ olacak şekilde bir $L$ sayısı vardır.
:::

::: proof
Böyle bir $L$ olmadığını varsayalım. O zaman her $k$ için $K$'nin şu eşitsizliği sağlayan $(t_k, \mathbf{x}_k)$ ve $(t_k, \mathbf{y}_k)$ noktaları vardır:
$$ \lVert \mathbf{f}(t_k, \mathbf{x}_k) - \mathbf{f}(t_k, \mathbf{y}_k) \rVert > k \lVert \mathbf{x}_k - \mathbf{y}_k \rVert . $$
Sürekli $\lVert \mathbf{f} \rVert$ dönüşümünün $K$ üzerinde bir $M$ maksimumu vardır, bu yüzden sol taraf en çok $2M$'dir ve $\lVert \mathbf{x}_k - \mathbf{y}_k \rVert < 2M/k$ olur. $K$ kompakt olduğundan, $(t_k, \mathbf{x}_k)$ dizisinin bir alt dizisi $K$ içinde bir $(t^*, \mathbf{x}^*)$ noktasına yakınsar (@thm:cpt-sequential-equivalence). Bu alt dizi boyunca $(t_k, \mathbf{y}_k)$ de aynı noktaya yakınsar. $V$ ve $L_V$, @def:exu-locally-lipschitz tanımındaki gibi $(t^*, \mathbf{x}^*)$ için bir komşuluk ve bir sabit olsun. Alt dizide yeterince büyük $k$ için iki nokta da $V$ içinde yer alır ve o zaman sol taraf en çok $L_V \lVert \mathbf{x}_k - \mathbf{y}_k \rVert$ olur. Bu, $k > L_V$ için eşitsizlikle çelişir.
:::

İki koşul yalnızca sabitin nerede yaşadığı bakımından farklıdır. Yerel Lipschitz olan her dönüşüm, $U$'nun her kompakt kümesinde bir Lipschitz koşulunu sağlar; tersine, her noktanın bir komşuluğunda bir Lipschitz koşulu ise tanımın kendisidir. $|x|$ gibi bir dönüşüm yerel Lipschitz'tir ama $0$'da türevlenebilir değildir, bu yüzden @prop:exu-c1-lipschitz gerekli değil, yeterli bir koşul verir.

::: check chk:exu-ivp
1. $y'' = t y - (y')^3$ denklemini @eq:exu-system biçiminde bir sistem olarak yazın ve $D_{\mathbf{x}}\mathbf{f}$ matrisini hesaplayın.
2. $f(t, x) = t\sqrt{|x|}$ fonksiyonu $\mathbb{R}^2$ üzerinde $x$'e göre yerel Lipschitz midir? $x > 0$ kümesinde midir?
3. $f(t, x) = \sin(tx)$ için $[-2, 2] \times \mathbb{R}$ şeridinde bir Lipschitz sabiti bulun.
:::
