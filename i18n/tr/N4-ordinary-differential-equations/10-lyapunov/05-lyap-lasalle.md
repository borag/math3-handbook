---
title: LaSalle değişmezlik ilkesi
source: content/N4-ordinary-differential-equations/10-lyapunov/05-lyap-lasalle.md
source_hash: "07563e40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sönümlü sarkaç $x_1' = x_2$, $x_2' = -\sin x_1 - b x_2$ için enerji $\dot E = -b x_2^2$ koşulunu sağlar ve bu ifade bütün $x_1$ ekseni üzerinde sıfır olur. Bu yüzden $E$ kesin bir Lyapunov fonksiyonu değildir ve @thm:lyap-asymptotic uygulanamaz. @fig:lyap-opening yine de ne olduğunu gösteriyor: enerji, çözüm $x_1$ eksenini kestiği anlarda düz basamaklarla azalır. Bir çözüm eksen üzerinde kalamaz, çünkü alan, denge noktaları dışında ekseni keser. Böylece enerji düşmeye devam eder ve çözüm $\mathbf{0}$'a yakınsar. LaSalle değişmezlik ilkesi bu düşünceyi bir teoreme çevirir: bir çözüm, $\dot V = 0$ kümesinin içinde tam bir yörüngenin kalabildiği kısmına yakınsar.

## Bir çözümün limit noktaları

$\boldsymbol{\xi} \in W$, çözümü her $t \ge 0$ için var olan bir nokta olsun. $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$ olacak şekilde $t_k \to \infty$ anları varsa, $\mathbf{q}$ noktası bu çözümün bir limit noktasıdır. Bu noktaların kümesini $\omega(\boldsymbol{\xi})$ ile yazarız. Bölüm 12 buna $\omega$-limit kümesi der ve onu düzlemde inceler. Burada özelliklerinden dördüne ihtiyacımız var.

::: lemma lem:lyap-limit-set (Sınırlı bir çözümün limit noktaları)
$\boldsymbol{\xi} \in W$ olsun ve $\varphi_t(\boldsymbol{\xi})$ çözümünün her $t \ge 0$ için var olduğunu ve $K \subseteq W$ kompakt kümesi içinde kaldığını varsayalım. O zaman $\omega(\boldsymbol{\xi})$ boş olmayan, kompakt ve $K$ içinde bulunan bir kümedir. Küme değişmezdir ve noktalarının her birinin çözümü her $t \in \mathbb{R}$ için vardır. $\varphi_t(\boldsymbol{\xi})$'den $\omega(\boldsymbol{\xi})$'ye olan uzaklık $t \to \infty$ iken $0$'a yakınsar.
:::

::: proof
$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ yazalım. $k = 1, 2, \dots$ için $\mathbf{x}(k)$ dizisi $K$ içindedir, bu yüzden bir alt dizisi $K$'nın bir noktasına yakınsar ve bu nokta $\omega(\boldsymbol{\xi})$ içindedir. $\omega(\boldsymbol{\xi})$'nin her noktası $K$ noktalarının bir limitidir, bu yüzden $\omega(\boldsymbol{\xi}) \subseteq K$.

Küme kapalıdır. $\mathbf{q}_j \in \omega(\boldsymbol{\xi})$, $\mathbf{q}$'ya yakınsasın. Her $j$ için $\lVert \mathbf{x}(s_j) - \mathbf{q}_j \rVert < 1/j$ olacak şekilde bir $s_j > j$ anı seçin. O zaman $\mathbf{x}(s_j) \to \mathbf{q}$, yani $\mathbf{q} \in \omega(\boldsymbol{\xi})$. Kompakt $K$ kümesinin kapalı bir alt kümesi kompakttır.

Küme değişmezdir. $\mathbf{q} \in \omega(\boldsymbol{\xi})$ ve $\mathbf{x}(t_k) \to \mathbf{q}$ olsun. $s$, $\mathbf{q}$'dan geçen maksimal çözümün $J(\mathbf{q})$ aralığında olsun. Akışın tanım kümesi açıktır ve akış bu küme üzerinde süreklidir (@prop:dep-flow-continuous). Bu yüzden büyük $k$ için $\varphi_s(\mathbf{x}(t_k))$ noktası tanımlıdır ve $\varphi_s(\mathbf{q})$'ya yakınsar. Akış özelliğiyle (@thm:exu-flow), $\varphi_s(\mathbf{x}(t_k)) = \mathbf{x}(s + t_k)$ ve $s + t_k \to \infty$ olur. Demek ki $\varphi_s(\mathbf{q}) \in \omega(\boldsymbol{\xi}) \subseteq K$. $\mathbf{q}$'dan geçen çözüm böylece bütün $J(\mathbf{q})$ üzerinde kompakt $K$ kümesinde kalır ve @thm:exu-blowup, $J(\mathbf{q}) = \mathbb{R}$ sonucunu verir.

Uzaklık $0$'a yakınsar. Yakınsamasaydı, bir $\varepsilon > 0$ ve $\mathbf{x}(t_k)$'nın $\omega(\boldsymbol{\xi})$'ye uzaklığının en az $\varepsilon$ olduğu $t_k \to \infty$ anları bulunurdu. $\mathbf{x}(t_k)$'nın bir alt dizisi yakınsar ve limiti hem $\omega(\boldsymbol{\xi})$ içinde hem de ona en az $\varepsilon$ uzaklıkta olur. Bu bir çelişkidir.
:::

## Değişmezlik ilkesi

Değişmez kümelerin birleşimi değişmezdir. Bu yüzden her $E \subseteq W$ kümesi en büyük değişmez alt kümeyi içerir: $E$'nin bütün değişmez alt kümelerinin birleşimi. Bu küme boş olabilir.

::: theorem thm:lyap-lasalle (LaSalle değişmezlik ilkesi)
$V \colon U \to \mathbb{R}$, açık bir $U \subseteq W$ kümesinde $C^1$ sınıfından olsun. $\Omega \subseteq U$ kompakt ve pozitif değişmez olsun ve her $\mathbf{x} \in \Omega$ için $\dot V(\mathbf{x}) \le 0$ olsun. $E = \{ \mathbf{x} \in \Omega : \dot V(\mathbf{x}) = 0 \}$ olsun ve $M$, $E$'nin en büyük değişmez alt kümesi olsun. O zaman her $\boldsymbol{\xi} \in \Omega$ için $\varphi_t(\boldsymbol{\xi})$'den $M$'ye olan uzaklık $t \to \infty$ iken $0$'a yakınsar.
:::

::: proof
Plan: $V$ limit noktalarında sabittir, bu yüzden türevi orada sıfırdır ve limit noktaları değişmez bir küme oluşturur.

$\boldsymbol{\xi} \in \Omega$ ve $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ olsun. Çözüm kompakt $\Omega$ kümesinde kalır, bu yüzden @thm:exu-blowup gereğince her $t \ge 0$ için vardır. @eq:lyap-chain ve $\Omega$ üzerinde $\dot V \le 0$ olması nedeniyle $v(t) = V(\mathbf{x}(t))$ fonksiyonu artmaz. $V$'nin $\Omega$ üzerindeki minimumu ile alttan sınırlıdır, bu yüzden bir $L$ limitine yakınsar.

$\mathbf{q} \in \omega(\boldsymbol{\xi})$ olsun ve $\mathbf{x}(t_k) \to \mathbf{q}$ olsun. $\Omega$ kapalı olduğundan $\mathbf{q} \in \Omega$ olur ve süreklilikten $V(\mathbf{q}) = \lim v(t_k) = L$ elde edilir. Yani $\omega(\boldsymbol{\xi})$ üzerinde $V = L$ olur. @lem:lyap-limit-set gereğince her $s$ için $\varphi_s(\mathbf{q}) \in \omega(\boldsymbol{\xi})$, bu yüzden her $s$ için $V(\varphi_s(\mathbf{q})) = L$. Bu sabitin $s = 0$'daki türevi @eq:lyap-chain gereğince $\dot V(\mathbf{q}) = 0$'dır, yani $\mathbf{q} \in E$. Böylece $\omega(\boldsymbol{\xi})$, $E$'nin değişmez bir alt kümesidir ve $\omega(\boldsymbol{\xi}) \subseteq M$. @lem:lyap-limit-set gereğince $\mathbf{x}(t)$'den $\omega(\boldsymbol{\xi})$'ye olan uzaklık $0$'a yakınsar, daha büyük olan $M$ kümesine olan uzaklık da öyle.
:::

Teorem $V$'nin işaretinden hiçbir şey istemez ve $V$'nin herhangi bir yerde minimumu olması gerekmez. $\Omega$ kümesi çoğu zaman bir $\{ V \le c \}$ alt düzey kümesidir. Kompakt olduğunda bu küme, @prop:lyap-sublevel ispatının ilk kısmı gereğince pozitif değişmezdir. Kararlılık için teoremi bu biçimde kullanırız.

::: corollary cor:lyap-lasalle-asymptotic (Kesin fonksiyon olmadan asimptotik kararlılık)
$\mathbf{p}$ bir denge noktası olsun ve $V \colon U \to \mathbb{R}$, $\mathbf{p}$ noktasında bir Lyapunov fonksiyonu olsun. $Z = \{ \mathbf{x} \in U : \dot V(\mathbf{x}) = 0 \}$ kümesinde $\{ \mathbf{p} \}$ dışında hiçbir yörünge bulunmasın. O zaman $\mathbf{p}$ asimptotik kararlıdır.
:::

::: proof
$\mathbf{p}$ noktası @thm:lyap-stability gereğince kararlıdır. $\overline{B}_\varepsilon \subseteq U$ olacak şekilde bir $\varepsilon > 0$ seçin, $m > 0$, $V$'nin $S_\varepsilon$ küresi üzerindeki minimumu olsun ve $c \in (0, m)$ sabitleyin. $\Omega = \{ \mathbf{x} \in \overline{B}_\varepsilon : V(\mathbf{x}) \le c \}$ olsun, bu kompakt bir kümedir. $\Omega$'da başlayan bir çözüm $S_\varepsilon$'a ulaşamaz: $S_\varepsilon$ üzerindeki ilk anında $V \le c < m$ olurdu, tıpkı @thm:lyap-stability ispatındaki gibi. Bu yüzden çözüm $V \le c$ ile $B_\varepsilon$ içinde kalır ve $\Omega$ pozitif değişmezdir. $Z \cap \Omega$'nın her değişmez alt kümesi, her noktasıyla birlikte o noktanın bütün yörüngesini içerir, bu yüzden $\emptyset$ ya da $\{ \mathbf{p} \}$'dir. @thm:lyap-lasalle gereğince $\Omega$'da başlayan her çözüm $\mathbf{p}$'ye yakınsar. $\Omega$ kümesi, $\mathbf{p}$'yi içeren $\{ \mathbf{x} \in B_\varepsilon : V(\mathbf{x}) < c \}$ açık kümesini ve dolayısıyla bir $B_\eta$ yuvarını içerir.
:::

## Örnekler

::: example ex:lyap-damped-pendulum (Sönümlü sarkaç)
$b > 0$ olsun ve $U = \{ \mathbf{x} : |x_1| < \pi \}$ üzerinde $x_1' = x_2$, $x_2' = -\sin x_1 - b x_2$ sistemini alın. $E = \frac12 x_2^2 + 1 - \cos x_1$ enerjisi, $U$ üzerinde $\mathbf{0}$ noktasında bir Lyapunov fonksiyonudur ve $\dot E = -b x_2^2$. Dolayısıyla $Z$, $x_2 = 0$, $|x_1| < \pi$ doğru parçasıdır. $Z$ içindeki bir yörüngede her $t$ için $x_2 = 0$ olur, bu yüzden $x_2' = -\sin x_1 = 0$ ve $x_1 = 0$. Yani $Z$ içindeki tek yörünge denge noktasıdır ve @cor:lyap-lasalle-asymptotic, $\mathbf{0}$'ın asimptotik kararlı olduğunu gösterir.

Teorem havzanın içinde bir bölge de verir. $c < 2$ için $\Omega = \{ \mathbf{x} \in U : E(\mathbf{x}) \le c \}$ kümesi kompakttır, çünkü $|x_1| = \pi$ olan yerde $E \ge 2$. Bu küme pozitif değişmezdir, çünkü $E$ çözümler boyunca artmaz ve $\Omega$ içindeki bir çözüm $|x_1| = \pi$ doğrularına ulaşamaz. $\{ x_2 = 0 \}$ içindeki tek değişmez alt kümesi $\{ \mathbf{0} \}$'dır. Bu yüzden $U$ içinde $E < 2$ ile başlayan her çözüm $\mathbf{0}$'a yakınsar. Bu, sürtünmesiz sarkacın iki ayırıcı eğrisinin içinde kalan bölgedir.
:::

::: example ex:lyap-lasalle-circle (Bir çözüm kapalı bir yörüngeye yakınsayabilir)
Şu sistemi alın:
$$ x_1' = x_2 , \qquad x_2' = -x_1 + x_2 (1 - x_1^2 - x_2^2) , $$ {#eq:lyap-lasalle-system}
ve $r^2 = x_1^2 + x_2^2$ yazın. O zaman $\frac{d}{dt} r^2 = 2 x_2^2 (1 - r^2)$ olur. Dolayısıyla birim çember değişmez bir kümedir: üzerinde alan $(x_2, -x_1)$'dir ve $(\cos t, -\sin t)$ çözümü onun etrafında dolanır. $V = (r^2 - 1)^2$ için bütün $\mathbb{R}^2$ üzerinde $\dot V = -4 x_2^2 (1 - r^2)^2 \le 0$ bulunur. Bu $V$ hiçbir denge noktasında Lyapunov fonksiyonu değildir ve @thm:lyap-lasalle buna ihtiyaç duymaz.

$0 < c < 1$ olsun ve $\Omega$, $1 - \sqrt c \le r^2 \le 1 + \sqrt c$ olan $V \le c$ kapalı dairesel halkası olsun. Bu küme kompakttır ve pozitif değişmezdir, çünkü $V$ hiçbir çözüm boyunca artmaz. $E$ kümesi, $\Omega$'nın $x_1$ ekseni üzerindeki noktalarından ve birim çemberden oluşur. $x_1 \ne 0$ olan bir $(x_1, 0)$ noktasında alan $(0, -x_1)$'dir, bu yüzden çözüm ekseni hemen terk eder. Dolayısıyla $M$ birim çemberdir ve $\Omega$'da başlayan her çözüm ona yakınsar. $0 < r^2 < 2$ olan her nokta böyle bir halkada bulunur ve @exr:lyap-circle-outside, $r^2 \ge 2$ olan noktaları ele alır. @fig:lyap-lasalle yörüngeleri gösteriyor. Bölüm 12 böyle bir çembere limit çevrim der.
:::

::: figure fig:lyap-lasalle {fig=n4-lyap-lasalle width=0.7}
$V = (x_1^2 + x_2^2 - 1)^2$ ve $\dot V = -4 x_2^2 (1 - r^2)^2$ ile @eq:lyap-lasalle-system sistemi. $\dot V = 0$ kümesi, $x_1$ ekseni (kesikli) ile birim çemberdir. Bu kümenin en büyük değişmez alt kümesi çember (vurgu renginde) ile orijindir. Çemberin içinden ve dışından başlayan yörüngeler ona yakınsar ve $x_1$ eksenini orada durmadan keser.
:::

::: pitfall pit:lyap-lasalle-set ($E$ kümesi limit değildir)
@thm:lyap-lasalle, çözümlerin $M$'ye yakınsadığını söyler; $E$'ye ya da tek bir noktaya yakınsadığını söylemez. Sönümlü sarkaçta $E$, $x_1$ ekseninin bütün bir doğru parçasıdır ama $M$ tek bir noktadır. @ex:lyap-lasalle-circle içinde $M$ bir çemberdir ve çözüm limiti olmadan onun etrafında sonsuza dek dolanır. Ayrıca teorem kompakt ve pozitif değişmez $\Omega$ kümesine ihtiyaç duyar. Onsuz, $V$ azalırken bir çözüm sonsuza kaçabilir.
:::

::: check chk:lyap-lasalle
1. $x_1' = x_2$, $x_2' = -x_1$ ve $V = x_1^2 + x_2^2$ için $V \le 1$ dairesinde $E$ ve $M$ kümelerini bulun. @thm:lyap-lasalle ne söylüyor?
2. $x_1' = -x_1$, $x_2' = -2 x_2$ sisteminin herhangi bir $\boldsymbol{\xi}$ noktasından geçen çözümü için $\omega(\boldsymbol{\xi})$ kümesini bulun.
3. Sönümlü yay $x_1' = x_2$, $x_2' = -x_1 - x_2$ ve $V = x_1^2 + x_2^2$ için $Z$ kümesini bulun ve @cor:lyap-lasalle-asymptotic koşulunu kontrol edin.
:::
