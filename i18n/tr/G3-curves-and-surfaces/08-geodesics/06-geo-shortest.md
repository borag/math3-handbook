---
title: Jeodezikler ve en kısa eğriler
source: content/G3-curves-and-surfaces/08-geodesics/06-geo-shortest.md
source_hash: "f26c9cfc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğru parçası, uç noktaları arasındaki en kısa eğridir. Bir yüzeyde bu rolü jeodezikler üstlenir, ama yalnızca yerel olarak: büyük bir çemberin uzun yayı bir jeodeziktir ve en kısa eğri değildir. Bu kısımda önermenin iki yarısını ispatlayacağız. Normal bir komşulukta radyal bir jeodezik, aynı uçlara sahip her başka eğriden daha kısadır ve sabit hızla izlenen en kısa eğri bir jeodeziktir.

Köşeli eğrilere izin veriyoruz. Bir $\boldsymbol{\alpha} \colon [a, b] \to S$ eğrisi, sürekliyse ve $a = t_0 < t_1 < \dots < t_k = b$ olacak biçimde noktalar varsa ve $\boldsymbol{\alpha}$ her $[t_{i-1}, t_i]$ üzerinde pürüzsüzse parçalı pürüzsüzdür. Uzunluğu, @def:ffm-length içindeki gibi, parçaların uzunluklarının toplamıdır.

## Bir yüzeyde uzaklık

::: definition def:geo-distance (İçsel uzaklık)
$S$ bağlantılı bir yüzey olsun. $S$'nin iki noktası $\mathbf{p}$ ve $\mathbf{q}$ arasındaki **içsel uzaklık** (intrinsic distance) $d(\mathbf{p}, \mathbf{q})$, $S$ üzerinde $\mathbf{p}$'den $\mathbf{q}$'ya giden parçalı pürüzsüz eğrilerin uzunluklarının en büyük alt sınırıdır.
:::

::: lean def:geo-distance
:::

$S$ üzerindeki her eğri uzayda da bir eğridir, bu yüzden $d(\mathbf{p}, \mathbf{q}) \ge \lVert \mathbf{p} - \mathbf{q} \rVert$. Uzaklık yalnızca birinci temel forma bağlıdır, bu yüzden bir yerel izometri onu artırmaz ve bir izometri onu korur. En büyük alt sınıra ulaşılmayabilir. Orijini çıkarılmış düzlemde $(-1, 0)$ ve $(1, 0)$ noktalarının uzaklığı $2$'dir ve bu yüzey üzerinde aralarındaki her eğri $2$'den uzundur.

::: theorem thm:geo-locally-shortest (Radyal jeodezikler en kısa eğrilerdir)
$V$, $\mathbf{p}$ noktasının yarıçapı $\varepsilon$ olan bir normal komşuluğu olsun ve $0 < \lVert \mathbf{w} \rVert = r < \varepsilon$ için $\mathbf{q} = \exp_{\mathbf{p}}(\mathbf{w})$ olsun. $\mathbf{p}$'den $\mathbf{q}$'ya giden $\boldsymbol{\gamma}(t) = \exp_{\mathbf{p}}(t\mathbf{w}/r)$, $0 \le t \le r$, radyal jeodeziğinin uzunluğu $r$'dir. $S$ üzerinde $\mathbf{p}$'den $\mathbf{q}$'ya giden her parçalı pürüzsüz eğrinin uzunluğu en az $r$'dir. Uzunluk $r$ ise eğri $\boldsymbol{\gamma}$ boyunca ilerler ve parametresi, $\boldsymbol{\gamma}$'nın parametresinin monoton bir fonksiyonudur. Özel olarak $d(\mathbf{p}, \mathbf{q}) = r$.
:::

::: proof
$V$ üzerinde $\rho(\mathbf{y}) = \lVert \exp_{\mathbf{p}}^{-1}(\mathbf{y}) \rVert$ olsun. $\rho$, $V$ üzerinde süreklidir ve $V \setminus \{\mathbf{p}\}$ üzerinde pürüzsüzdür. Orada jeodezik kutupsal koordinatların her haritasının $\rho$ koordinatıdır. $\boldsymbol{\alpha} \colon [a, b] \to S$, $\boldsymbol{\alpha}(a) = \mathbf{p}$ ve $\boldsymbol{\alpha}(b) = \mathbf{q}$ olan parçalı pürüzsüz bir eğri olsun.

Önce $\boldsymbol{\alpha}$ eğrisi $V$ içinde kalsın. $a_0$, $\boldsymbol{\alpha}(a_0) = \mathbf{p}$ olan son an olsun. $(a_0, b]$ üzerinde $\boldsymbol{\alpha}(t)$ noktası bir kutupsal koordinat haritasının görüntüsünde yer alır ve her parçada $\boldsymbol{\alpha}' = \rho'\,\mathbf{x}_\rho + \theta'\,\mathbf{x}_\theta$ olur; burada $\rho' = (\rho \circ \boldsymbol{\alpha})'$. @thm:geo-gauss-lemma gereğince $\mathbf{x}_\rho$ ve $\mathbf{x}_\theta$ vektörleri ortogonaldir ve $\lVert \mathbf{x}_\rho \rVert = 1$'dir, dolayısıyla
$$ \lVert \boldsymbol{\alpha}' \rVert = \sqrt{\rho'^2 + G\,\theta'^2} \ge \lvert \rho' \rvert \ge \rho' . $$ {#eq:geo-radial-bound}
$a_0 < c < b$ için $\boldsymbol{\alpha}$'nın $[c, b]$ üzerindeki uzunluğu en az $\int_c^b \rho'\,dt = r - \rho(\boldsymbol{\alpha}(c))$'dir. $c \to a_0$ iken $\rho(\boldsymbol{\alpha}(c)) \to 0$ olur, bu yüzden $\boldsymbol{\alpha}$'nın uzunluğu en az $r$'dir.

Uzunluk $r$ ise bütün eşitsizlikler eşitliktir. Eğrinin $[a, a_0]$ üzerindeki uzunluğu $0$'dır, yani orada $\mathbf{p}$'de kalır. $(a_0, b]$ üzerinde $G > 0$ olduğundan $\theta' = 0$ ve $\rho' \ge 0$'dır. Böylece $\theta$ sabittir ve eğri, $\rho$ artarak tek bir radyal jeodezik boyunca dışarı doğru ilerler. Bu jeodezik, $\mathbf{q}$'da biten jeodezik olmalıdır.

Şimdi $\boldsymbol{\alpha}$ eğrisi $V$'den çıksın ve $r < r' < \varepsilon$ olsun. $\exp_{\mathbf{p}}(\overline{B}_{r'}(\mathbf{0}))$ kümesi kompakttır, bu yüzden $S$ içinde kapalıdır ve $\exp_{\mathbf{p}}(B_{r'}(\mathbf{0}))$ açık kümesini içerir. $t_1$, $\boldsymbol{\alpha}(t_1) \notin \exp_{\mathbf{p}}(B_{r'}(\mathbf{0}))$ olan ilk an olsun. O zaman $\boldsymbol{\alpha}(t_1)$ noktası yarıçapı $r'$ olan jeodezik çember üzerindedir ve ilk duruma göre $\boldsymbol{\alpha}$'nın $[a, t_1]$ üzerindeki kısmının uzunluğu en az $r' > r$'dir.
:::

Demek ki bir jeodezik, yeterince yakın olan herhangi iki noktası arasında en kısa eğridir. Küre üzerinde her $\varepsilon \le \pi$ bir normal komşuluk verir. Bu yüzden $r < \pi$ uzaklığındaki iki nokta arasında büyük çemberin kısa yayı, parametre farkıyla, aralarındaki tek en kısa eğridir. @exr:geo-sphere-shortest bunu başka bir yolla ispatlar.

## Birinci varyasyon

Karşıtını ispatlamak için bir eğriyi deforme eder ve uzunluğunun nasıl değiştiğini hesaplarız. $\boldsymbol{\alpha} \colon [a, b] \to S$, her $[t_{i-1}, t_i]$ üzerinde pürüzsüz olan parçalı pürüzsüz bir eğri olsun ve $\boldsymbol{\alpha}(a) = \mathbf{p}$, $\boldsymbol{\alpha}(b) = \mathbf{q}$ olsun. $\boldsymbol{\alpha}$'nın uçları sabit bir varyasyonu, her $[t_{i-1}, t_i] \times (-\delta, \delta)$ üzerinde pürüzsüz olan, $\mathbf{H}(t, 0) = \boldsymbol{\alpha}(t)$, $\mathbf{H}(a, s) = \mathbf{p}$ ve $\mathbf{H}(b, s) = \mathbf{q}$ koşullarını sağlayan sürekli bir $\mathbf{H} \colon [a, b] \times (-\delta, \delta) \to S$ dönüşümüdür. Varyasyon alanı $\mathbf{W}(t) = \mathbf{H}_s(t, 0)$'dır; bu, $\boldsymbol{\alpha}$ boyunca $\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$ olan parçalı pürüzsüz bir teğet alandır. $L(s)$, $t \mapsto \mathbf{H}(t, s)$ eğrisinin uzunluğu olsun. Bir $t_i$ köşesinde hızın sıçramasını $\Delta\boldsymbol{\alpha}'(t_i) = \boldsymbol{\alpha}'(t_i^+) - \boldsymbol{\alpha}'(t_i^-)$ olarak yazarız.

::: definition def:geo-energy (Bir eğrinin enerjisi)
Parçalı pürüzsüz bir $\boldsymbol{\alpha} \colon [a, b] \to S$ eğrisi için şu sayıya **eğrinin enerjisi** (energy) denir:
$$ \mathcal{E}(\boldsymbol{\alpha}) = \frac12 \int_a^b \lVert \boldsymbol{\alpha}'(t) \rVert^2\,dt . $$ {#eq:geo-energy}
:::

::: lean def:geo-energy
:::

Cauchy-Schwarz eşitsizliğine göre $L(\boldsymbol{\alpha})^2 \le 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha})$ olur ve eşitlik ancak ve ancak hız sabitse sağlanır (@exr:geo-energy-length). Enerji, uzunluğun aksine parametreye bağlıdır ve integrandında kök bulunmaması avantajına sahiptir. Onu alıştırmalarda kullanıyoruz. Burada uzunluğun kendisinin birinci varyasyonunu hesaplıyoruz.

::: theorem thm:geo-first-variation (Uzunluğun birinci varyasyonu)
$\boldsymbol{\alpha}$ eğrisinin her parçada sabit hızı $c > 0$ olsun ve $\mathbf{H}$, varyasyon alanı $\mathbf{W}$ olan, uçları sabit bir varyasyon olsun. O zaman $L$, $0$'da türevlenebilirdir ve şu eşitlik geçerlidir:
$$ L'(0) = -\frac{1}{c} \Big( \int_a^b \Big\langle \frac{D\boldsymbol{\alpha}'}{dt}, \mathbf{W} \Big\rangle\,dt + \sum_{i=1}^{k-1} \big\langle \mathbf{W}(t_i), \Delta\boldsymbol{\alpha}'(t_i) \big\rangle \Big) . $$ {#eq:geo-first-variation}
Bu formüle **uzunluğun birinci varyasyonu** (first variation of length) denir.
:::

::: proof
Her $[t_{i-1}, t_i] \times (-\delta, \delta)$ dikdörtgeni üzerinde $\mathbf{H}$ pürüzsüzdür ve $\lVert \mathbf{H}_t(t, 0) \rVert = c > 0$'dır. Kompaktlık gereğince $\lvert s \rvert$ küçükken $\mathbf{H}_t \ne \mathbf{0}$ olur, bu yüzden orada $\lVert \mathbf{H}_t \rVert$ pürüzsüzdür ve integral işareti altında türev alabiliriz. $\mathbf{H}_{ts} = \mathbf{H}_{st}$ olduğundan ve $\mathbf{H}_t$ teğet olduğundan şu eşitlik geçerlidir:
$$ \frac{\partial}{\partial s} \lVert \mathbf{H}_t \rVert = \frac{\langle \mathbf{H}_{st}, \mathbf{H}_t \rangle}{\lVert \mathbf{H}_t \rVert} = \frac{1}{\lVert \mathbf{H}_t \rVert} \Big\langle \frac{D\mathbf{H}_s}{\partial t}, \mathbf{H}_t \Big\rangle , $$
Burada $D/\partial t$, $s = \text{sabit}$ eğrileri boyunca kovaryant türevdir. $s = 0$ için bu ifade $\frac1c \langle D\mathbf{W}/dt, \boldsymbol{\alpha}' \rangle$ olur ve @eq:geo-covariant-rules gereğince şu eşitlik geçerlidir:
$$ \Big\langle \frac{D\mathbf{W}}{dt}, \boldsymbol{\alpha}' \Big\rangle = \frac{d}{dt} \langle \mathbf{W}, \boldsymbol{\alpha}' \rangle - \Big\langle \mathbf{W}, \frac{D\boldsymbol{\alpha}'}{dt} \Big\rangle . $$
Her parça üzerinde integral alın ve toplayın. Birinci terim $\sum_{i=1}^{k} \big( \langle \mathbf{W}(t_i), \boldsymbol{\alpha}'(t_i^-) \rangle - \langle \mathbf{W}(t_{i-1}), \boldsymbol{\alpha}'(t_{i-1}^+) \rangle \big)$ verir. $\mathbf{W}(t_0) = \mathbf{W}(t_k) = \mathbf{0}$ olduğundan bu toplam $-\sum_{i=1}^{k-1} \langle \mathbf{W}(t_i), \Delta\boldsymbol{\alpha}'(t_i) \rangle$ olur.
:::

Her teğet alan bir varyasyonun varyasyon alanıdır. $\mathbf{W}$, $\boldsymbol{\alpha}$ boyunca $\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$ olan parçalı pürüzsüz bir teğet alan olsun ve şunu alın:
$$ \mathbf{H}(t, s) = \exp_{\boldsymbol{\alpha}(t)}\big(s\,\mathbf{W}(t)\big) . $$ {#eq:geo-variation-exp}
Kompakt $\boldsymbol{\alpha}([a, b])$ kümesi, @thm:geo-existence teoreminin 3. maddesindeki $V$ kümelerinin sonlu tanesiyle örtülür. Bu yüzden $\mathbf{H}$'nin her dikdörtgen üzerinde tanımlı ve pürüzsüz olduğu bir $\delta > 0$ vardır. Bu dönüşüm $\mathbf{H}(t, 0) = \boldsymbol{\alpha}(t)$ koşulunu sağlar, uçları sabittir ve @thm:geo-exp-diffeo gereğince $\mathbf{H}_s(t, 0) = \mathbf{W}(t)$'dir.

::: proposition prop:geo-shortest-is-geodesic (En kısa eğriler jeodeziktir)
$\boldsymbol{\alpha} \colon [a, b] \to S$, $\mathbf{p}$'den $\mathbf{q}$'ya giden, sabit hızlı ve uzunluğu $d(\mathbf{p}, \mathbf{q})$ olan parçalı pürüzsüz bir eğri olsun. O zaman $\boldsymbol{\alpha}$ pürüzsüzdür ve bir jeodeziktir.
:::

::: proof
$\mathbf{p} = \mathbf{q}$ ise $\boldsymbol{\alpha}$'nın uzunluğu $0$'dır ve eğri sabittir. Aksi hâlde $c$ hızı pozitiftir. Uçları sabit her varyasyon için $L(s) \ge d(\mathbf{p}, \mathbf{q}) = L(0)$'dır, yani $L$'nin $0$'da bir minimumu vardır ve $L'(0) = 0$ olur.

$f \colon [a, b] \to \mathbb{R}$ pürüzsüz olsun, her $(t_{i-1}, t_i)$ üzerinde pozitif olsun ve her $t_i$'de sıfır olsun; örneğin $f(t) = \prod_i (t - t_i)^2$. @eq:geo-variation-exp varyasyonunu $\mathbf{W} = f\,D\boldsymbol{\alpha}'/dt$ ile alın. Bu alan bütün $t_i$'lerde sıfırdır ve @eq:geo-first-variation, $\int_a^b f\,\lVert D\boldsymbol{\alpha}'/dt \rVert^2\,dt = 0$ verir. Dolayısıyla her parça üzerinde $D\boldsymbol{\alpha}'/dt = \mathbf{0}$ olur ve her parça bir jeodeziktir.

Şimdi bir $t_j$ köşesi seçin. $\mathbf{P}$, $t_j$ yakınında $\boldsymbol{\alpha}$ boyunca $\mathbf{P}(t_j) = \Delta\boldsymbol{\alpha}'(t_j)$ olan paralel alan olsun ve $g$, $g(t_j) = 1$ olan, $t_j$ çevresinde başka hiçbir $t_i$ içermeyen küçük bir aralığın dışında sıfır olan pürüzsüz bir fonksiyon olsun. $\mathbf{W} = g\,\mathbf{P}$ ile @eq:geo-first-variation içindeki integral ilk adım gereğince $0$'dır ve toplam $\lVert \Delta\boldsymbol{\alpha}'(t_j) \rVert^2$ olur. Demek ki $\boldsymbol{\alpha}'$ için $t_j$'de sıçrama yoktur. $t_j$'deki iki parça, $t_j$'de aynı noktaya ve aynı hıza sahip jeodeziklerdir, bu yüzden @thm:geo-existence gereğince tek bir jeodeziğin parçalarıdır.
:::

Sabit hız koşulu hiçbir şeye mal olmaz: en kısa uzunluktaki bir eğri, uzunluğunu değiştirmeyen yay uzunluğu parametresiyle yeniden parametrize edilebilir. Dolayısıyla her en kısa eğri bir jeodezik boyunca ilerler. Bir en kısa eğri, bir noktası çıkarılmış düzlemin gösterdiği gibi var olmak zorunda değildir ve kürenin iki zıt noktasının gösterdiği gibi tek olmak zorunda değildir. G8'deki Hopf-Rinow teoremi varlık için bir koşul verir: her jeodezik bütün $t$ değerleri için tanımlıysa herhangi iki nokta en kısa bir jeodezikle birleştirilir.

::: check chk:geo-shortest
1. Birim küre üzerinde $d(\mathbf{p}, -\mathbf{p})$ kaçtır? $\mathbf{p}$ ile $-\mathbf{p}$ noktalarını kaç en kısa eğri birleştirir?
2. Düzlemde bir eğrinin hızı $[0, 1]$ üzerinde $1$, $[1, 2]$ üzerinde $2$'dir. Uzunluğunu ve enerjisini hesaplayın ve $L^2$ ile $2(b - a)\mathcal{E}$ değerlerini karşılaştırın.
3. @thm:geo-first-variation için varyasyonun uçlarının sabit olması neden gerekir?
:::
