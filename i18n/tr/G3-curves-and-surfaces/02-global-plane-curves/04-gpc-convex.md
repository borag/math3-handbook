---
title: Dışbükey eğriler ve toplam eğrilik
source: content/G3-curves-and-surfaces/02-global-plane-curves/04-gpc-convex.md
source_hash: "a18f24b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir elips her zaman aynı yana kıvrılır. Böbrek biçimli bir eğri uzunluğunun çoğunda sola, çukurunda ise sağa kıvrılır. Bu kısım, $\kappa_s$ işaretinin basit kapalı bir eğrinin bu iki türden hangisi olduğunu söylediğini ispatlar. Sonra kapalı bir eğri boyunca mutlak eğriliği toplar. Düzlemde toplam en az $2\pi$'dir ve Fenchel teoremi aynı sınırı uzaydaki kapalı eğriler için de ispatlar.

## Dışbükey eğriler

::: definition def:gpc-convex-curve (Dışbükey eğri)
Basit kapalı regüler bir düzlem eğrisinin her noktası için eğri, o noktadaki teğet doğrunun sınırladığı iki kapalı yarı düzlemden birinde kalıyorsa bu eğriye **dışbükey eğri** (convex curve) denir.
:::

::: lean def:gpc-convex-curve
:::

Çember dışbükeydir, çünkü bütün çember her teğet doğrunun merkezin bulunduğu tarafında kalır. Yay uzunluğuyla verilen bir $\boldsymbol{\beta}$ eğrisi ve sabit bir $s$ parametresi için, $\boldsymbol{\beta}(u)$ noktasından $\boldsymbol{\beta}(s)$ noktasındaki teğet doğruya işaretli uzaklık [yükseklik fonksiyonu]{.idx} olur:
$$ h_s(u) = \big( \boldsymbol{\beta}(u) - \boldsymbol{\beta}(s) \big) \cdot J\mathbf{T}(s) . $$ {#eq:gpc-height}
Bu fonksiyon için $h_s(s) = 0$, $h_s'(u) = \mathbf{T}(u) \cdot J\mathbf{T}(s)$ olur. Dolayısıyla $h_s'(s) = 0$ ve $h_s''(s) = \mathbf{T}'(s) \cdot J\mathbf{T}(s) = \kappa_s(s)$ bulunur. Her $s$ için $h_s$ fonksiyonu ya her yerde $\ge 0$ ya da her yerde $\le 0$ ise eğri dışbükeydir.

::: theorem thm:gpc-convex (Dışbükey eğriler ve eğriliğin işareti)
$C^2$ sınıfından basit kapalı regüler bir düzlem eğrisi, ancak ve ancak her yerde $\kappa_s \ge 0$ ya da her yerde $\kappa_s \le 0$ ise dışbükeydir.
:::

::: proof
$\boldsymbol{\beta}$ birim hızlı ve $L$ periyotlu olsun.

Önce $\kappa_s \ge 0$ olsun. $\kappa_s \le 0$ için eğriyi ters çevirin. $\theta$, $\mathbb{R}$ üzerinde bir açı fonksiyonu olsun. $\theta' = \kappa_s \ge 0$ olduğundan $\theta$ azalmayandır. @thm:gpc-hopf gereğince $\theta(s + L) - \theta(s) = \pm 2\pi$ ve bu fark negatif olmadığından $2\pi$'dir. Eğrinin dışbükey olmadığını varsayalım. O zaman bir $s_0$ için $h_{s_0}$ yükseklik fonksiyonu hem pozitif hem negatif bir değer alır. Maksimumunu bir $s_1$ noktasında, minimumunu bir $s_2$ noktasında alır ve $h_{s_0}(s_1) > 0 > h_{s_0}(s_2)$ olur. Bu noktalarda $h_{s_0}' = 0$ olduğundan $\mathbf{T}(s_1)$ ve $\mathbf{T}(s_2)$ vektörleri $J\mathbf{T}(s_0)$ vektörüne diktir, yani $\pm\mathbf{T}(s_0)$'a eşittir. $\mathbf{T}(s_0), \mathbf{T}(s_1), \mathbf{T}(s_2)$ vektörlerinden ikisi eşittir. Bunların parametrelerine $a < b$ deyin, $b < a + L$ olsun. $\theta$ azalmayan ve $\theta(a + L) = \theta(a) + 2\pi$ olduğundan $\theta(b) - \theta(a)$, $[0, 2\pi]$ aralığında $2\pi$'nin bir katıdır. Bu fark $0$ ise $\theta$, $[a, b]$ üzerinde sabittir. $2\pi$ ise $\theta$, $[b, a + L]$ üzerinde sabittir. Her iki durumda da $\mathbf{T}$, iki noktadan birinden diğerine giden bir yay üzerinde sabittir. Bu yüzden iki noktanın farkı $\mathbf{T}(s_0)$'ın bir katıdır. O zaman $h_{s_0}(a) = h_{s_0}(b)$ olur. Ama $0$, $h_{s_0}(s_1)$ ve $h_{s_0}(s_2)$ değerleri birbirinden farklıdır. Bu bir çelişkidir.

Tersine, eğrinin dışbükey olduğunu varsayalım. Her $s$ için, $h_s$ her yerde $\ge 0$ ise $\sigma(s) = 1$, her yerde $\le 0$ ise $\sigma(s) = -1$ olsun. İkisi birlikte doğru olamaz. Aksi hâlde bütün eğri $\boldsymbol{\beta}(s)$ noktasındaki teğet doğru üzerinde kalır, dolayısıyla her yerde $\mathbf{T} = \pm\mathbf{T}(s)$ olur ve süreklilikten $\mathbf{T}$ sabittir. O zaman $\boldsymbol{\beta}(u) = \boldsymbol{\beta}(0) + u\mathbf{T}$ periyodik değildir. $\sigma = 1$ olan küme kapalıdır. $s_k \to s$ ve her $u$ ile $k$ için $h_{s_k}(u) \ge 0$ ise limitte $h_s(u) \ge 0$ olur. Aynı şekilde $\sigma = -1$ olan küme de kapalıdır. İki küme ayrıktır ve $\mathbb{R}$'yi örter, bu yüzden $\sigma$ süreklidir, dolayısıyla sabittir. $\sigma = 1$ olsun. O zaman her $h_s$, $u = s$ noktasında minimum alır, yani $\kappa_s(s) = h_s''(s) \ge 0$ olur. $\sigma = -1$ ise aynı şekilde $\kappa_s \le 0$ bulunur.
:::

Teorem eğrinin basit olmasını ister. $r = \frac12 + \cos t$ limaçonunda, @sec:gpc-four-vertex kısmında hesaplandığı gibi her yerde $\kappa_s > 0$ olur, ama limaçon kendini keser ve iç ilmeği bazı teğet doğrularının iki yanında da kalır. @fig:gpc-convex, dışbükey bir eğriyi dışbükey olmayan basit bir eğriyle karşılaştırıyor.

::: figure fig:gpc-convex {fig=g3-gpc-convex width=1.0}
Solda: bir noktadaki teğet doğrusuyla bir oval; bütün eğri tek yandadır. Ortada: çukuru olan basit bir eğri. $\boldsymbol{\beta}(s_0)$ noktasındaki teğet doğru eğriyi keser ve @thm:gpc-convex ispatındaki $s_1$ ve $s_2$ noktalarının teğetleri ona paraleldir. Sağda: her eğri boyunca $\kappa_s$, $s/L$ fonksiyonu olarak. İşaretini yalnızca çukurlu eğri için değiştirir.
:::

## Düzlem eğrilerinin toplam eğriliği

::: definition def:gpc-total-curvature (Toplam eğrilik)
$C^2$ sınıfından ve $L$ uzunluğunda kapalı regüler bir $\boldsymbol{\beta}$ eğrisinin, düzlemde ya da uzayda, $\int_0^L \kappa(s)\,ds$ değerine **toplam eğrilik**i (total curvature) denir. Burada $\kappa \ge 0$ eğrinin eğriliğidir.
:::

::: lean def:gpc-total-curvature
:::

Bir düzlem eğrisi için $\kappa = \lvert \kappa_s \rvert$ olur ve toplam eğrilik, teğetin, her dönüşün pozitif sayıldığı toplam dönmesidir.

::: corollary cor:gpc-plane-total (Düzlem eğrilerinin toplam eğriliği)
Dönme indeksi $n$ olan, $C^2$ sınıfından kapalı regüler bir düzlem eğrisinin toplam eğriliği en az $2\pi\lvert n \rvert$'dir. Basit kapalı bir eğrinin toplam eğriliği en az $2\pi$'dir ve eşitlik ancak ve ancak eğri dışbükey ise sağlanır.
:::

::: proof
@eq:gpc-index-integral gereğince $2\pi\lvert n \rvert = \lvert \int_0^L \kappa_s\,ds \rvert \le \int_0^L \lvert \kappa_s \rvert\,ds$ olur. Basit kapalı bir eğri için @thm:gpc-hopf gereğince $\lvert n \rvert = 1$'dir. Sürekli bir $f$ fonksiyonu için $\lvert \int f \rvert = \int \lvert f \rvert$ eşitliği ancak ve ancak her yerde $f \ge 0$ ya da her yerde $f \le 0$ ise sağlanır. $f = \kappa_s$ alınca @thm:gpc-convex ispatı tamamlar.
:::

## Teğet göstergesi ve Fenchel teoremi

Uzaydaki bir eğri için eğriliğin işareti yoktur ve dönme indeksinin bir anlamı yoktur. Toplam eğriliğin yine bir anlamı vardır ve $2\pi$ sınırı yine geçerlidir. İspat, birim teğete küre üzerinde bir eğri olarak bakar.

::: definition def:gpc-tangent-indicatrix (Teğet göstergesi)
$\mathbb{R}^3$ içindeki birim hızlı bir $\boldsymbol{\beta}$ eğrisinin **teğet göstergesi** (tangent indicatrix), birim küre $S^2$ üzerindeki $\mathbf{T} = \boldsymbol{\beta}'$ eğrisidir. @fig:gpc-indicatrix bir örnek gösteriyor.
:::

::: lean def:gpc-tangent-indicatrix
:::

$\boldsymbol{\beta}$ kapalı ve $C^2$ sınıfındansa gösterge $C^1$ sınıfından kapalı bir eğridir ve uzunluğu $\int_0^L \lVert \mathbf{T}' \rVert\,ds = \int_0^L \kappa\,ds$, yani $\boldsymbol{\beta}$'nın toplam eğriliğidir. $\kappa = 0$ olan yerlerde durabilir, bu yüzden regüler olması gerekmez. Fenchel teoreminin ispatı, küre üzerindeki eğriler hakkında iki olguya ihtiyaç duyar.

::: lemma lem:gpc-sphere-distance (Küre üzerindeki eğriler büyük çember yaylarından kısa değildir)
$\mathbf{c} : [0, t_1] \to S^2$, $C^1$ sınıfından ve $\ell$ uzunluğunda olsun. O zaman $\arccos\big(\mathbf{c}(0) \cdot \mathbf{c}(t_1)\big) \le \ell$ olur.
:::

::: proof
$\mathbf{p} = \mathbf{c}(0)$, $\phi(t) = \mathbf{p} \cdot \mathbf{c}(t)$, $f = \arccos\phi$ olsun ve $\ell(t)$, $\mathbf{c}$'nin $[0, t]$ üzerindeki uzunluğu olsun. $\lvert \phi \rvert < 1$ olan yerlerde $f$ türevlenebilirdir ve $f' = -\phi'/\sqrt{1 - \phi^2}$ olur. $\mathbf{c} \cdot \mathbf{c} = 1$ olduğundan $\mathbf{c}'$ vektörü $\mathbf{c}$'ye diktir. Böylece $\phi' = (\mathbf{p} - \phi\mathbf{c}) \cdot \mathbf{c}'$ ve $\lVert \mathbf{p} - \phi\mathbf{c} \rVert^2 = 1 - \phi^2$ olur. Cauchy-Schwarz eşitsizliğiyle bu yerlerde $\lvert f' \rvert \le \lVert \mathbf{c}' \rVert = \ell'$ bulunur.

$f(t_1) > \ell(t_1)$ olsun. $t_0$, $f(t) \le \ell(t)$ olan en büyük $t \le t_1$ olsun. $f(0) = 0 = \ell(0)$ olduğundan böyle bir nokta vardır ve süreklilikten $f(t_0) = \ell(t_0)$ olur. $(t_0, t_1]$ üzerinde $f > \ell \ge 0$ olduğundan $\phi < 1$'dir. $t_2$, $(t_0, t_1]$ içinde $\phi(t_2) = -1$ olan ilk nokta olsun; böyle bir nokta yoksa $t_2 = t_1$ olsun. $(t_0, t_2)$ üzerinde $f - \ell$ türevlenebilirdir ve türevi $\le 0$'dır. Ortalama değer teoremiyle $f(t_2) - \ell(t_2) \le f(t_0) - \ell(t_0) = 0$ olur. Bu, $(t_0, t_1]$ üzerinde $f > \ell$ olmasıyla çelişir.
:::

::: lemma lem:gpc-hemisphere (Kısa kapalı eğriler bir yarım kürede kalır)
$S^2$ üzerinde $\ell < 2\pi$ uzunluğunda, $C^1$ sınıfından kapalı bir eğri, bir $\mathbf{m}$ birim vektörü için $\{ \mathbf{x} \in S^2 : \mathbf{x} \cdot \mathbf{m} > 0 \}$ açık yarım küresinde kalır.
:::

::: proof
$\mathbf{p}$ başlangıç noktası olsun. Ara değer teoremiyle eğrinin öyle bir $\mathbf{q}$ noktası vardır ki eğriyi $\mathbf{p}$'den $\mathbf{q}$'ya giden, her biri $\ell/2 < \pi$ uzunluğunda iki yaya böler. @lem:gpc-sphere-distance gereğince $\arccos(\mathbf{p} \cdot \mathbf{q}) < \pi$ olur, yani $\mathbf{q} \ne -\mathbf{p}$'dir. $\mathbf{m} = (\mathbf{p} + \mathbf{q})/\lVert \mathbf{p} + \mathbf{q} \rVert$ olsun; bu, $\mathbf{p}$'den $\mathbf{q}$'ya giden kısa büyük çember yayının orta noktasıdır. O zaman $\mathbf{p} \cdot \mathbf{m} = (1 + \mathbf{p} \cdot \mathbf{q})/\lVert \mathbf{p} + \mathbf{q} \rVert > 0$ olur.

Eğrinin $\mathbf{m}$ etrafındaki açık yarım küreden çıktığını varsayalım. Ara değer teoremiyle eğri, iki yaydan birinde bir $\mathbf{r}$ noktasında $\mathbf{x} \cdot \mathbf{m} = 0$ büyük çemberiyle kesişir. Bu yayın $\mathbf{p}$'den $\mathbf{r}$'ye uzunluğu $a$, $\mathbf{r}$'den $\mathbf{q}$'ya uzunluğu $b$ olsun; böylece $a + b = \ell/2$ olur. $R\mathbf{x} = 2(\mathbf{x} \cdot \mathbf{m})\mathbf{m} - \mathbf{x}$, $\mathbf{m}$ ekseni etrafında $\pi$ kadar dönme olsun. $\lVert \mathbf{p} + \mathbf{q} \rVert^2 = 2(1 + \mathbf{p} \cdot \mathbf{q})$ olduğundan $R\mathbf{q} = \mathbf{p}$ ve $R\mathbf{r} = -\mathbf{r}$ bulunur. $\mathbf{r}$'den $\mathbf{q}$'ya giden yayın $R$ altındaki görüntüsü, $-\mathbf{r}$'den $\mathbf{p}$'ye gider ve uzunluğu $b$'dir. Yayı $\mathbf{r}$'den $\mathbf{p}$'ye geri doğru izleyin, sonra bu görüntüyü $\mathbf{p}$'den $-\mathbf{r}$'ye geriye doğru izleyin. Bu eğri $\mathbf{r}$'yi $-\mathbf{r}$'ye $a + b < \pi$ uzunluğuyla bağlar. Ama $\arccos(\mathbf{r} \cdot (-\mathbf{r})) = \pi$'dir ve bu @lem:gpc-sphere-distance ile çelişir.
:::

::: theorem thm:gpc-fenchel (Fenchel teoremi)
$\mathbb{R}^3$ içindeki $C^2$ sınıfından kapalı regüler bir eğrinin toplam eğriliği en az $2\pi$'dir. Düzlemdeki dışbükey bir eğrinin toplam eğriliği tam olarak $2\pi$'dir.
:::

::: proof
$\boldsymbol{\beta}$ birim hızlı ve $L$ uzunluğunda olsun. $\boldsymbol{\beta}$ kapalı olduğundan $\int_0^L \mathbf{T}\,ds = \boldsymbol{\beta}(L) - \boldsymbol{\beta}(0) = \mathbf{0}$ olur. Toplam eğriliğin, yani göstergenin uzunluğunun $2\pi$'den küçük olduğunu varsayalım. @lem:gpc-hemisphere gereğince her yerde $\mathbf{T} \cdot \mathbf{m} > 0$ olan bir $\mathbf{m}$ birim vektörü vardır. O zaman $\int_0^L \mathbf{T} \cdot \mathbf{m}\,ds > 0$ olur ve bu $\int_0^L \mathbf{T}\,ds = \mathbf{0}$ ile çelişir. İkinci iddia @cor:gpc-plane-total sonucudur.
:::

Fenchel daha fazlasını ispatladı: toplam eğrilik yalnızca düzlemdeki dışbükey eğriler için tam olarak $2\pi$'dir [@fenchel1929]. Bu kısmı ispatlamıyoruz. Yirmi yıl sonra Fáry ve Milnor düğümler için bir sonraki sınırı buldu. Uzayda kendini kesmeyen kapalı bir eğri, bu tür eğriler üzerinden yapılan hiçbir deformasyon onu bir çembere götürmüyorsa düğümlüdür. Kesin bir ifade için topoloji diline ihtiyaç vardır.

::: theorem thm:gpc-fary-milnor (Fáry-Milnor)
$\mathbb{R}^3$ içindeki düğümlü bir kapalı eğrinin toplam eğriliği $4\pi$'den büyüktür [@fary1949; @milnor1950].
:::

::: figure fig:gpc-indicatrix {fig=g3-gpc-indicatrix width=1.0}
Solda: uzayda $(\cos t, \sin t, 0.6\sin 2t)$ kapalı eğrisi. Sağda: birim küre üzerindeki teğet göstergesi; kürenin arkasında kaldığı yerde noktalıdır. Göstergenin uzunluğu $8.95 > 2\pi$'dir ve hiçbir açık yarım kürede kalmaz.
:::

::: check chk:gpc-convex
1. @thm:gpc-convex ile $(\cos t, 2\sin t)$ elipsinin dışbükey bir eğri olduğunu gösterin.
2. Bir stadyumun sınırının toplam eğriliğini bulun: uzunluğu $3$ olan iki doğru parçasıyla birleştirilmiş, yarıçapı $1$ olan iki yarım çember. Eğri yalnızca $C^1$ sınıfındandır; $\int \lvert \kappa_s \rvert\,ds$ değerini parça parça hesaplayın.
3. Kapalı bir uzay eğrisinde her yerde $\kappa \le 1$ olsun. Uzunluğunun en az $2\pi$ olduğunu gösterin.
:::
