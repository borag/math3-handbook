---
title: "Çözümler"
source: content/A9-lie-algebras/01-lie-algebras/solutions.md
source_hash: "2c83bcf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lalg-opening
1. $\mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1$ ve $\mathbf{e}_2 \times \mathbf{e}_1 = -\mathbf{e}_3$'tür, dolayısıyla birinci çarpım $-\mathbf{e}_3$'tür. İkincisi $\mathbf{0} \times \mathbf{e}_3 = \mathbf{0}$'dır. Demek ki vektörel çarpım birleşmeli değildir.
2. $hf = -f$ ve $fh = f$'dir, dolayısıyla $[h, f] = -2f$'dir.
3. Hayır. $XY + YX$ çarpımı değişmelidir, ters değişmeli değildir. $X = Y = I$ için $2I$ verir, oysa ters değişmelilik $XX + XX = 0$ olmasını gerektirirdi. Bu iki söz yalnızca karakteristik $2$'de aynı anlama gelir.
:::

::: answer chk:lalg-definition
1. $y = x$ ile ters değişmelilik $[x, x] = -[x, x]$ verir, dolayısıyla $2[x, x] = 0$'dır. $k$'de $2 \ne 0$ olduğundan $[x, x] = 0$'dır.
2. @prop:lalg-jacobi-basis gereğince, $\{1, 2, 3, 4\}$ kümesinden $i < j < k$ üçlülerini, yani $\binom{4}{3} = 4$ üçlüyü.
3. $[2x + y, x - y] = -2[x, y] + [y, x] = -2y - y = -3y$.
:::

::: answer chk:lalg-classical
1. $1 \le a < b \le 4$ olan altı $M_{ab} = E_{ba} - E_{ab}$ matrisi. Çarpık simetrik bir matrisi köşegenin üstündeki elemanları belirler, dolayısıyla bunlar bir taban oluşturur ve $6 = 4 \cdot 3/2$'dir.
2. $[E_{13}, E_{32}] = E_{12} - \delta_{21} E_{33} = E_{12}$ ve $[E_{13}, E_{31}] = E_{11} - E_{33}$'tür.
3. $\hat{\mathbf{v}}$'nin satırları $(0, -3, 2)$, $(3, 0, -1)$ ve $(-2, 1, 0)$'dır. O zaman $\hat{\mathbf{v}} \mathbf{v} = (-6 + 6, 3 - 3, -2 + 2) = \mathbf{0}$ olur; $\mathbf{v} \times \mathbf{v} = \mathbf{0}$ olduğundan böyle olması gerekir.
:::

::: answer chk:lalg-ideals
1. Hayır. $[E_{11}, E_{12} - E_{21}] = E_{12} + E_{21}$ simetriktir ve sıfırdan farklıdır, dolayısıyla $\mathfrak{so}_2$ içinde değildir.
2. $z = ax + by$ ve $[x, z] = 0$ ise $by = 0$'dır, dolayısıyla $b = 0$ ve $z = ax$'tir. O zaman $[z, y] = ay$'dir, dolayısıyla $z$ yalnızca $a = 0$ için merkezîdir. O hâlde $Z(L) = 0$'dır.
3. Evet. $n$'yi içerir ve $n$'yi içeren her alt uzay bir idealdir, çünkü $\mathfrak{b}_2$'nin her parantezi $kn$ içindedir.
:::

::: answer chk:lalg-homomorphisms
1. Hayır. Determinant doğrusal değildir, çünkü $\det(2I) = 4 \ne 2 \det I$'dır.
2. Dönüşüm doğrusaldır ve parantezleri korur, çünkü $\mathfrak{b}_2$'deki parantezlerin köşegeni sıfırdır ve $k \times k$ değişmelidir. Çekirdeği $kn = \mathfrak{n}_2$ doğrusudur.
3. $[L_3, L_2] = -[L_2, L_3] = -L_1$.
:::

::: answer chk:lalg-derivations
1. $z \in Z(L)$ ve $x \in L$ olsun. O zaman $[x, Dz] = D[x, z] - [Dx, z] = 0 - 0 = 0$'dır, dolayısıyla $Dz \in Z(L)$'dir.
2. $D[x, y] = [Dx, y] + [x, Dy]$ parantezlerin bir toplamıdır, dolayısıyla $[L, L]$ içindedir. $[L, L]$'yi parantezler gerdiğinden ve $D$ doğrusal olduğundan $D[L, L] \subseteq [L, L]$'dir.
3. Her parantez $0$'dır, dolayısıyla her doğrusal dönüşüm bir türetmedir ve $\operatorname{Der} L = \mathfrak{gl}(L)$'nin boyutu $n^2$'dir. Her $\operatorname{ad} x$, $0$'dır, dolayısıyla iç türetme yalnızca $0$'dır.
:::

::: answer chk:lalg-representations
1. $\operatorname{ad} x$, $x \mapsto 0$ ve $y \mapsto y$ olarak gönderir, dolayısıyla matrisinin satırları $(0, 0)$ ve $(0, 1)$'dir. $\operatorname{ad} y$, $x \mapsto -y$ ve $y \mapsto 0$ olarak gönderir, dolayısıyla matrisinin satırları $(0, 0)$ ve $(-1, 0)$'dır.
2. Hayır. Her eleman $0$ ile etki eder, dolayısıyla her doğru bir alt modüldür.
3. Dönüşüm $x$'e göre doğrusal değildir, çünkü $2x$, $x$'in etkisinin $4$ katıyla etki eder. Parantez kuralı da bozulur. Karakteristik $2$ dışında $\mathfrak{sl}_2$, $V = W = k^2$ üzerinde etki etsin. $\mathbf{e}_2 \otimes \mathbf{e}_2$ üzerinde $f$'yi, sonra $e$'yi uygulamak $\mathbf{0}$ verir; $e$'yi, sonra $f$'yi uygulamak $\mathbf{e}_2 \otimes \mathbf{e}_2$ verir. Demek ki fark $-\mathbf{e}_2 \otimes \mathbf{e}_2$'dir, oysa $h = [e, f]$, $(-\mathbf{e}_2) \otimes (-\mathbf{e}_2) = \mathbf{e}_2 \otimes \mathbf{e}_2$ verir.
:::

::: answer chk:lalg-matrix-groups
1. $e^{tL_3}$'ün satırları $(\cos t, -\sin t, 0)$, $(\sin t, \cos t, 0)$ ve $(0, 0, 1)$'dir; bu, $z$ ekseni etrafında $t$ açılı dönmedir. Sütunları ortonormaldir ve determinantı $\cos^2 t + \sin^2 t = 1$'dir.
2. $\det e^{X} = e^{\operatorname{tr} X} \ne 0$'dır, çünkü üstel fonksiyonun sıfırı yoktur.
3. $t^2 [e, f] = t^2 h$.
:::

## Alıştırmalar

::: solution exr:lalg-cross-basis
$(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ için üç terim $\mathbf{e}_1 \times (\mathbf{e}_2 \times \mathbf{e}_3) = \mathbf{e}_1 \times \mathbf{e}_1 = \mathbf{0}$, $\mathbf{e}_2 \times (\mathbf{e}_3 \times \mathbf{e}_1) = \mathbf{e}_2 \times \mathbf{e}_2 = \mathbf{0}$ ve $\mathbf{e}_3 \times (\mathbf{e}_1 \times \mathbf{e}_2) = \mathbf{e}_3 \times \mathbf{e}_3 = \mathbf{0}$'dır. Toplam $\mathbf{0}$'dır.

$(\mathbf{e}_1, \mathbf{e}_1, \mathbf{e}_2)$ için terimler $\mathbf{e}_1 \times \mathbf{e}_3 = -\mathbf{e}_2$, $\mathbf{e}_1 \times (\mathbf{e}_2 \times \mathbf{e}_1) = \mathbf{e}_1 \times (-\mathbf{e}_3) = \mathbf{e}_2$ ve $\mathbf{e}_2 \times \mathbf{0} = \mathbf{0}$'dır. Toplam yine $\mathbf{0}$'dır.

Vektörel çarpım çift doğrusaldır ve $\mathbf{u} \times \mathbf{u} = \mathbf{0}$'dır (@prop:cross-rules). Demek ki @prop:lalg-jacobi-basis $n = 3$ ile uygulanır. $i < j < k$ olan üçlü yalnızca $(1, 2, 3)$'tür ve birinci test onu kapsar.
:::

::: solution exr:lalg-b2-table
1. @eq:lalg-matrix-units gereğince $[a, n] = n$, $[a, d] = 0$ ve $[n, d] = E_{12} E_{22} - E_{22} E_{12} = n$'dir. $[u, u] = 0$ ve ters değişmelilikle birlikte tablo şudur: $[a, a] = 0$, $[a, n] = n$, $[a, d] = 0$; $[n, a] = -n$, $[n, n] = 0$, $[n, d] = n$; $[d, a] = 0$, $[d, n] = -n$, $[d, d] = 0$.
2. $c_{12}^{2} = 1$, $c_{21}^{2} = -1$, $c_{23}^{2} = 1$ ve $c_{32}^{2} = -1$'dir. Öteki bütün sabitler $0$'dır.
3. Her parantez $n$'nin bir katıdır ve $[a, n] = n$'dir, dolayısıyla $[\mathfrak{b}_2, \mathfrak{b}_2] = kn = \mathfrak{n}_2$'dir. $u = \alpha a + \beta n + \gamma d$ için $[a, u] = \beta n$ ve $[n, u] = (\gamma - \alpha) n$'dir. Demek ki $u$ ancak ve ancak $\beta = 0$ ve $\alpha = \gamma$ ise merkezîdir ve $Z(\mathfrak{b}_2) = kI$'dır.
:::

::: solution exr:lalg-dimensions
$n(n - 1)/2$ gereğince $\dim \mathfrak{so}_2 = 1$, $\dim \mathfrak{so}_3 = 3$ ve $\dim \mathfrak{so}_4 = 6$'dır. $n(2n + 1)$ gereğince $\dim \mathfrak{sp}_4 = 10$, $\dim \mathfrak{sp}_6 = 21$ ve $\dim \mathfrak{sp}_8 = 36$'dır. Sonra, $\dim \mathfrak{so}_5 = 5 \cdot 4/2 = 10 = \dim \mathfrak{sp}_4$ ve $\dim \mathfrak{so}_6 = 6 \cdot 5/2 = 15 = 4^2 - 1 = \dim \mathfrak{sl}_4$'tür. $\mathfrak{so}$ için yapılan sayımlar karakteristiğin $2$ olmadığını varsayar.
:::

::: solution exr:lalg-dual-module
1. $\mathbf{e}_1, \dots, \mathbf{e}_n$ standart taban olsun, dolayısıyla $\varphi_j(\mathbf{e}_i) = \delta_{ij}$'dir. O zaman $(x\varphi_j)(\mathbf{e}_i) = -\varphi_j(x\mathbf{e}_i) = -x_{ji}$ olur. Demek ki $x\varphi_j = \sum_i (-x_{ji}) \varphi_i$'dir ve matrisin $(i, j)$ elemanı $-x_{ji}$'dir. Bu, $-x^{\mathsf T}$ matrisidir.
2. Dönüşüm doğrusaldır. Ayrıca $[-x^{\mathsf T}, -y^{\mathsf T}] = x^{\mathsf T} y^{\mathsf T} - y^{\mathsf T} x^{\mathsf T} = (yx - xy)^{\mathsf T} = -[x, y]^{\mathsf T}$'dir; bu, $[x, y]$'nin görüntüsüdür. Aynı hesap $[x^{\mathsf T}, y^{\mathsf T}] = -[x, y]^{\mathsf T}$ verir. $x = e$ ve $y = f$ için $[e, f]^{\mathsf T} = h$'dir, buna karşılık $[e^{\mathsf T}, f^{\mathsf T}] = [f, e] = -h$'dir. Karakteristik $2$ olmadığında bunlar farklıdır, dolayısıyla $x \mapsto x^{\mathsf T}$ bir homomorfizma değildir.
:::

::: solution exr:lalg-dim-two
1. $u, v$ bir taban olsun. @prop:lalg-dim-two önermesinin ispatındaki gibi her parantez $[u, v]$'nin bir katıdır ve $L$ değişmeli olmadığından $[u, v] \ne 0$'dır. Demek ki $[L, L] = k[u, v]$ bir doğrudur. $y = [u, v]$ olsun.
2. $[x, y] \in [L, L] = ky$ olduğundan $[x, y] = cy$'dir. $c = 0$ ise $[x, y] = 0$'dır ve $[x, y]$'nin bir katı olan her parantez $0$'dır. Bu, varsayımla çelişir, dolayısıyla $c \ne 0$'dır.
3. $x' = c^{-1} x$ koyun. O zaman $x', y$ bir tabandır ve $[x', y] = y$'dir.
4. Bir $\phi$ izomorfizması için $\phi[x, y] = [\phi x, \phi y]$'dir, dolayısıyla $\phi$, $[L, L]$'yi $[L', L']$ üzerine gönderir. Değişmeli cebirde $[L, L] = 0$'dır, ötekinde ise $[L, L]$'nin boyutu $1$'dir.
:::

::: solution exr:lalg-so3-cross
Her $\mathbf{u}$ için
$$ [\hat{\mathbf{v}}, \hat{\mathbf{w}}] \mathbf{u} = \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) - \mathbf{w} \times (\mathbf{v} \times \mathbf{u}) = \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) . $$
$\mathbf{v}$, $\mathbf{w}$, $\mathbf{u}$ harfleriyle @eq:lalg-cross-jacobi gereğince sağ taraf $-\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{v} \times \mathbf{w}) \times \mathbf{u}$'dur. Bu, $\widehat{\mathbf{v} \times \mathbf{w}}\, \mathbf{u}$'dur. Her vektör üzerinde aynı sonucu veren iki matris eşittir.
:::

::: solution exr:lalg-derived-gl
1. Her zaman $[\mathfrak{sl}_n, \mathfrak{sl}_n] \subseteq \mathfrak{sl}_n$'dir. $i \ne l$ olsun. $n \ge 3$ için $i$ ve $l$'den farklı bir $j$ seçin. O zaman $E_{ij}$ ve $E_{jl}$'nin izi $0$'dır ve $[E_{ij}, E_{jl}] = E_{il} - \delta_{li} E_{jj} = E_{il}$'dir. Ayrıca $[E_{ij}, E_{ji}] = E_{ii} - E_{jj}$'dir. @prop:lalg-derived-gl önermesinin ispatındaki sayım gereğince bu matrisler $\mathfrak{sl}_n$'yi gerer.
2. @eq:lalg-sl2-table gereğince taban vektörlerinin parantezleri $2e$, $-2f$ ve $h$'nin katlarıdır. $2 \ne 0$ ise $e$, $f$, $h$, $[\mathfrak{sl}_2, \mathfrak{sl}_2]$ içindedir. $2 = 0$ ise her parantez $h$'nin bir katıdır ve $[e, f] = h \ne 0$'dır, dolayısıyla türetilmiş cebir $kh$'dir.
3. $n \ge 2$ olsun. @prop:lalg-derived-gl önermesindeki merkezin ispatı yalnızca, $\mathfrak{sl}_n$ içinde olan, $i \ne j$ olan $E_{ij}$ birimlerini kullanır. Demek ki $\mathfrak{sl}_n$'nin $\mathfrak{sl}_n$ ile değişmeli olan bir elemanı, $\operatorname{tr}(cI) = nc = 0$ olan bir $cI$ skaler matrisidir. Karakteristik $n$'yi bölmüyorsa bu, $c = 0$ olmasını zorunlu kılar. Karakteristik $n$'yi bölüyorsa her $cI$'nın izi $0$'dır ve merkezîdir, dolayısıyla $Z(\mathfrak{sl}_n) = kI$'dır.
:::

::: solution exr:lalg-heisenberg-center
1. $u = \alpha x + \beta y + \gamma z$ için $[x, u] = \beta z$ ve $[y, u] = -\alpha z$'dir. Demek ki $u$ ancak ve ancak $\alpha = \beta = 0$ ise merkezîdir ve $Z(L) = kz$'dir. Her parantez $z$'nin bir katıdır ve $[x, y] = z$'dir, dolayısıyla $[L, L] = kz$'dir.
2. $L$'de $[L, L] \subseteq Z(L)$'dir. $\mathfrak{b}_2$'de @exr:lalg-b2-table gereğince $[\mathfrak{b}_2, \mathfrak{b}_2] = kn$ ve $Z(\mathfrak{b}_2) = kI$'dır ve $n \notin kI$'dır. Bir $\phi$ izomorfizması türetilmiş cebiri türetilmiş cebirin üzerine gönderir. Merkezi de merkezin üzerine gönderir, çünkü $[\phi u, \phi w] = \phi[u, w]$'dir ve $\phi$ örtendir. Demek ki $[L, L] \subseteq Z(L)$ özelliğini korur ve $L \not\cong \mathfrak{b}_2$'dir.
:::

::: solution exr:lalg-der-two
$D$, $Dx = ax + by$ ve $Dy = cx + dy$ olan bir doğrusal dönüşüm olsun. $(x, x)$ ve $(y, y)$ ikilileri için kural geçerlidir, çünkü her iki taraf da $0$'dır; $(y, x)$ ikilisi ise ters değişmelilik gereğince $(x, y)$'den çıkar. $(x, y)$ için $D[x, y] = Dy = cx + dy$'dir ve
$$ [Dx, y] + [x, Dy] = a[x, y] + d[x, y] = (a + d) y . $$
Demek ki $c = 0$ ve $a = 0$'dır. Türetmeler, $b$ ve $d$ serbest olmak üzere $Dx = by$, $Dy = dy$ dönüşümleridir; bu, boyutu $2$ olan bir uzaydır.

Şimdi $\operatorname{ad} x$, $x \mapsto 0$ ve $y \mapsto y$ olarak gönderir; bu $b = 0$, $d = 1$'dir. $\operatorname{ad} y$ ise $x \mapsto -y$ ve $y \mapsto 0$ olarak gönderir; bu $b = -1$, $d = 0$'dır. Demek ki parametreleri $b, d$ olan türetme $d \operatorname{ad} x - b \operatorname{ad} y$'dir ve her türetme bir iç türetmedir.
:::

::: solution exr:lalg-gl-split
1. $\pi(x) = x - \tfrac{1}{n}(\operatorname{tr} x) I$ yazın; bunun izi $0$'dır. $\Phi(x) = (\pi(x), \operatorname{tr} x)$ dönüşümü doğrusaldır ve $(y, c) \mapsto y + \tfrac{c}{n} I$ bir tersidir. $I$ merkezî olduğundan $[\pi(x), \pi(x')] = [x, x']$'dür. $[x, x']$'nün izi $0$ olduğundan $\pi[x, x'] = [x, x']$ ve $\operatorname{tr}[x, x'] = 0$'dır. Demek ki $\Phi[x, x'] = ([x, x'], 0) = ([\pi x, \pi x'], [\operatorname{tr} x, \operatorname{tr} x'])$'dür; bu, $\mathfrak{sl}_n \times k$'deki parantezdir.
2. Her cisim üzerinde geçerli olan @prop:lalg-derived-gl gereğince $[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$'nin boyutu $3$'tür. $\mathfrak{sl}_2 \times k$'de parantez $([y, y'], 0)$'dır, dolayısıyla türetilmiş cebir @exr:lalg-derived-gl gereğince $[\mathfrak{sl}_2, \mathfrak{sl}_2] \times 0 = kh \times 0$'dır. Boyutu $1$'dir. Bir izomorfizma türetilmiş cebirin boyutunu korur, dolayısıyla cebirler izomorf değildir. 1. maddedeki dönüşüm burada tanımlı değildir, çünkü $k$'de $n = 2 = 0$'dır.
:::

::: solution exr:lalg-sl2-simple
1. @eq:lalg-sl2-table gereğince $[h, e] = 2e$, $[h, h] = 0$ ve $[h, f] = -2f$'dir. $2 \ne 0$ olduğunda $2$, $0$, $-2$ değerleri farklıdır, çünkü $2 - (-2) = 4$'tür.
2. $[h, x] = 2ae - 2cf$ ve $[h, [h, x]] = 4ae + 4cf$'dir. İkisi de $I$ içindedir. O zaman $[h, [h, x]] + 2[h, x] = 8ae$ ve $[h, [h, x]] - 2[h, x] = 8cf$, $I$ içindedir. $8 \ne 0$ olduğundan $ae \in I$ ve $cf \in I$'dır, dolayısıyla $bh = x - ae - cf \in I$ olur.
3. $x \ne 0$ ise $a$, $b$, $c$'den biri $0$ değildir, dolayısıyla $e$, $h$, $f$'den biri $I$ içindedir. $e \in I$ ise $h = [e, f] \in I$ ve $f = -\tfrac12 [h, f] \in I$ olur. $f \in I$ ise $h = [e, f] \in I$ ve $e = \tfrac12 [h, e] \in I$ olur. $h \in I$ ise $e = \tfrac12 [h, e]$ ve $f = -\tfrac12 [h, f]$, $I$ içindedir. Her durumda $I = \mathfrak{sl}_2$'dir. $\mathfrak{sl}_2$ değişmeli olmadığından basittir.
4. Karakteristik $2$'de $[e, f] = h$, $[e, h] = -[h, e] = -2e = 0$ ve $[f, h] = 2f = 0$'dır. Bunlar @def:lalg-heisenberg tanımındaki $[x, y] = z$, $[x, z] = 0$, $[y, z] = 0$ parantezleridir.
:::

::: solution exr:lalg-so4
1. $(a, b, M) \mapsto aM - Mb$ dönüşümü $(a, b)$'ye göre ve $M$'ye göre doğrusaldır. $(a, b)$ ve $(a', b')$ için
$$ \rho(a, b)\rho(a', b')M - \rho(a', b')\rho(a, b)M = (aa' - a'a)M - M(bb' - b'b) , $$
çünkü $aMb'$ ve $a'Mb$ terimleri birbirini götürür. Bu, $\rho([a, a'], [b, b'])M$'dir ve $([a, a'], [b, b'])$, $\mathfrak{sl}_2 \times \mathfrak{sl}_2$'deki parantezdir.
2. $\beta$ çift doğrusaldır ve $\operatorname{tr}(MN) = \operatorname{tr}(NM)$ olduğundan simetriktir. $M$'nin özdeğerleri $\lambda$ ve $\mu$ ise $\beta(M, M) = (\lambda + \mu)^2 - \lambda^2 - \mu^2 = 2\lambda\mu = 2 \det M$'dir. $E_{11}, E_{12}, E_{21}, E_{22}$ tabanında, taban ikilileri üzerinde sıfırdan farklı değerler yalnızca $\beta(E_{11}, E_{22}) = \beta(E_{22}, E_{11}) = 1$ ve $\beta(E_{12}, E_{21}) = \beta(E_{21}, E_{12}) = -1$'dir. Bu matrisin determinantı $1$'dir, dolayısıyla $\beta$ dejenere değildir.
3. $\operatorname{tr}(M \operatorname{adj} N) = \operatorname{tr} M \operatorname{tr} N - \operatorname{tr}(MN) = \beta(M, N)$'dir. Demek ki
$$ \beta(aM - Mb, M) = \operatorname{tr}(aM \operatorname{adj} M) - \operatorname{tr}(b (\operatorname{adj} M) M) = (\det M)(\operatorname{tr} a - \operatorname{tr} b) = 0 . $$
4. $x = \rho(a, b)$ koyun ve $\beta(x(M + N), M + N) = 0$'ı 3. maddeyle açın. Yalnızca $M$ ya da yalnızca $N$ içeren terimler sıfırdır, dolayısıyla $\beta(xM, N) + \beta(xN, M) = 0$'dır. Simetri gereğince bu, @def:lalg-classical tanımındaki koşuldur, dolayısıyla $x \in \mathfrak{so}(W, \beta)$'dır. $\rho(a, b) = 0$ ise $M = I$, $a = b$ verir; o zaman bütün $M$ için $aM = Ma$'dır. @prop:lalg-derived-gl gereğince $a$ bir skaler matristir ve $\operatorname{tr} a = 0$, $a = 0$ verir. Demek ki $\rho$ birebirdir. @prop:lalg-classical-dimensions gereğince her iki cebirin de boyutu $6$'dır, dolayısıyla $\rho$ bir izomorfizmadır. $\mathbb{C}$ üzerinde, boyutu $4$ olan bir uzay üzerindeki dejenere olmayan simetrik bir formun cebiri, Kısım 1.3'teki kongrüent matrisler hakkındaki açıklama gereğince $\mathfrak{so}_4$'ün bir kopyasıdır.
:::

::: solution exr:lalg-heisenberg-der
$Dx = a_1 x + a_2 y + a_3 z$, $Dy = b_1 x + b_2 y + b_3 z$ ve $Dz = c_1 x + c_2 y + c_3 z$ yazın. $(x, y)$ ikilisi için, $z$ merkezî olduğundan, $Dz = [Dx, y] + [x, Dy] = a_1 z + b_2 z$'dir. Demek ki $Dz = (a_1 + b_2) z$'dir. $(x, z)$ ve $(y, z)$ ikilileri için her iki taraf da $0$'dır, çünkü $[x, z] = [y, z] = 0$ ve $Dz \in kz$'dir. Demek ki türetmeler, $a_1, a_2, a_3, b_1, b_2, b_3$ serbest ve $Dz = (a_1 + b_2) z$ olan dönüşümlerdir. Bu, boyutu $6$ olan bir uzaydır ve @alg:lalg-derivations algoritmasının çıktısıyla uyuşur.

$u = \alpha x + \beta y + \gamma z$ için $\operatorname{ad} u$, $x \mapsto -\beta z$, $y \mapsto \alpha z$ ve $z \mapsto 0$ olarak gönderir. Demek ki iç türetmeler $a_1 = a_2 = b_1 = b_2 = 0$ olan dönüşümlerdir; bu, boyutu $2$ olan bir uzaydır.

Her türetme $kz$'yi kendi içine gönderir, dolayısıyla $L/kz$'nin bir $\bar D$ doğrusal dönüşümünü indükler; $\bar D \bar x = a_1 \bar x + a_2 \bar y$ ve $\bar D \bar y = b_1 \bar x + b_2 \bar y$'dir. Dört eleman $a_1, a_2, b_1, b_2$ serbesttir, dolayısıyla $\mathfrak{gl}_2$'deki her matris elde edilir. Çekirdek, $a_1 = a_2 = b_1 = b_2 = 0$ olan türetmelerin kümesidir; bu da iç türetmelerin uzayıdır.
:::

::: solution exr:lalg-so3-sl2r
1. $y \in L$ için $\operatorname{ad} \phi(x)(\phi y) = [\phi x, \phi y] = \phi[x, y]$'dir. Demek ki $\operatorname{ad} \phi(x) = \phi \circ \operatorname{ad} x \circ \phi^{-1}$'dir. Benzer dönüşümlerin karakteristik polinomları aynıdır ve özdeğerleri aynıdır.
2. $e \ne 0$ olmak üzere $[h, e] = 2e$'dir.
3. @prop:lalg-so3-cross ve 1. madde gereğince, $\operatorname{ad} \mathbf{v}$'nin $\mathbf{w} \mapsto \mathbf{v} \times \mathbf{w}$ olduğu, vektörel çarpımla birlikte $\mathbb{R}^3$ içinde çalışmak yeter. $\lambda$ gerçek ve $\mathbf{w} \ne \mathbf{0}$ olmak üzere $\mathbf{v} \times \mathbf{w} = \lambda \mathbf{w}$ olduğunu varsayalım. $\mathbf{w}$ ile iç çarpımı alın: $\lambda\, \mathbf{w} \cdot \mathbf{w} = (\mathbf{v} \times \mathbf{w}) \cdot \mathbf{w} = 0$. $\mathbf{w} \cdot \mathbf{w} > 0$ olduğundan $\lambda = 0$'dır.

Bir $\phi : \mathfrak{sl}_2(\mathbb{R}) \to \mathfrak{so}_3$ izomorfizması, 1. ve 2. maddeler gereğince, $\operatorname{ad}$'ının $2$ gerçek özdeğeri olan bir $\phi(h)$ elemanı verirdi. 3. madde bunu olanaksız kılar.
:::

::: solution exr:lalg-dim-three
Önce, listede tekrar yoktur. Türetilmiş cebirlerin boyutları 1. madde için $0$, 2. ve 3. maddeler için $1$, 4. ve 5. maddeler için $2$, 6. madde için $3$'tür. 2. maddede $kz$ türetilmiş cebiri merkezîdir, 3. maddede ise türetilmiş cebir, $[x, y] = y \ne 0$ olan $ky$'dir. 4. ve 5. maddeler $\dim L' = 2$ durumunun sonunda karşılaştırılır. Her madde, $x, y, z$ üzerinde tek bir testle, @prop:lalg-jacobi-basis gereğince bir Lie cebiridir. 4. madde için bu test $[x, 0] + [y, -y - z] + [z, y] = 0$'dır; 5. madde, $y + z$'nin yerinde $az$ olmak üzere aynıdır.

$\dim L' = 0$ durumu. O zaman $L$ değişmelidir.

$L' = \mathbb{C} w$ olmak üzere $\dim L' = 1$ durumu. Her parantez $w$'nin bir katıdır. Önce $w$'nin merkezî olduğunu varsayalım. $[u, v] = w$ olan $u, v$ seçin. $w = \alpha u + \beta v$ ise $0 = [u, w] = \beta w$ ve $0 = [v, w] = -\alpha w$ olur, dolayısıyla $w = 0$'dır ve bu yanlıştır. Demek ki $u, v, w$, Heisenberg cebirinin parantezlerini taşıyan bir tabandır. Şimdi $w$'nin merkezî olmadığını varsayalım ve $[x, w] \ne 0$ olan bir $x$ seçin. O zaman $c \ne 0$ olmak üzere $[x, w] = cw$'dir ve $x$ ölçeklendikten sonra $[x, w] = w$ olur. $\operatorname{ad} x$ dönüşümünün görüntüsü $\mathbb{C} w$'dir, dolayısıyla çekirdeği $x$'ten geçen bir düzlemdir. Onun içinde, $x, z_0$ bağımsız olacak biçimde $z_0$ seçin ve $[w, z_0] = \gamma w$ yazın. O zaman $z = z_0 + \gamma x$ için $[x, z] = 0$ ve $[w, z] = \gamma w - \gamma w = 0$'dır. $w$, $\operatorname{ad} x$'in çekirdeğinde olmadığından $x, w, z$ vektörleri bir taban oluşturur. Demek ki $z$ merkezîdir ve $x, w, z$, $L_2 \times \mathbb{C}$'nin parantezlerini taşır.

$\dim L' = 2$ durumu. Önce, $L'$ değişmelidir. $L'$'nün her elemanı parantezlerin bir toplamıdır ve $\operatorname{tr} \operatorname{ad}[u, v] = \operatorname{tr}[\operatorname{ad} u, \operatorname{ad} v] = 0$'dır, dolayısıyla $u \in L'$ için $\operatorname{ad} u$'nun izi $0$'dır. $L'$ değişmeli olmasaydı, @prop:lalg-dim-two gereğince $[y, z] = z$ olan bir $y, z$ tabanı olurdu. $\operatorname{ad} y$ dönüşümü $L$'yi $L'$ içine gönderir, dolayısıyla izi, $L'$'ye kısıtlamasının izidir; bu kısıtlama $y \mapsto 0$ ve $z \mapsto z$ olarak gönderir. Bu iz $1 \ne 0$'dır; çelişki.

Şimdi $x \notin L'$ seçin, dolayısıyla $L = \mathbb{C} x \oplus L'$'dür. $L'$ değişmeli olduğundan $L' = [L, L] = [x, L']$'dür. Demek ki $\operatorname{ad} x$'in $L'$'ye $A$ kısıtlaması $L'$'yü $L'$ üzerine gönderir ve tersinirdir. $A$ köşegenleştirilebilir değilse, $\lambda \ne 0$ olmak üzere $Ay = \lambda y$ ve $Az = y + \lambda z$ olan bir $y, z$ Jordan tabanı vardır. $x$'in yerine $\lambda^{-1} x$, $y$'nin yerine $\lambda^{-1} y$ koyun. Bu, 4. maddeyi verir. $A$ köşegenleştirilebilirse ve özdeğerleri, ikisi de sıfırdan farklı olan $\lambda$ ve $\mu$ ise, $x$'in yerine $\lambda^{-1} x$ koyun. Bu, $a = \mu/\lambda$ ile 5. maddeyi verir. $\lambda$ ile $\mu$'nün rollerini değiştirmek $1/a$ verir.

Karşılaştırmak için, $\phi : L \to M$ böyle iki cebirin bir izomorfizması olsun. $\phi$, $L'$'yü $M'$ üzerine gönderir ve $c \ne 0$ ve $m \in M'$ olmak üzere $\phi(x) = cx_M + m$'dir. $M'$ değişmeli olduğundan, $\operatorname{ad} \phi(x)$'in $M'$'ye kısıtlaması $\operatorname{ad} x_M$'nin kısıtlamasının $c$ katıdır. Demek ki $A_L$, $c A_M$'ye benzerdir. Bir Jordan bloğu köşegen bir matrise benzer değildir, dolayısıyla 4. madde her $L_a$'dan farklıdır. Ve $\operatorname{diag}(1, a)$, ancak ve ancak $\{1, a\} = \{c, cb\}$ ise, yani $b = a$ ya da $b = 1/a$ ise $c \operatorname{diag}(1, b)$'ye benzerdir.

$\dim L' = 3$ durumu, dolayısıyla $L' = L$'dir. $z \ne 0$ merkezî olsaydı, $L/\mathbb{C} z$ boyutu $2$ olan ve kendi türetilmiş cebirine eşit olan bir Lie cebiri olurdu. Bu olanaksızdır, çünkü boyut $2$'de her parantez tek bir parantezin katıdır. Demek ki $Z(L) = 0$'dır ve $x \ne 0$ olan her $\operatorname{ad} x$ sıfırdan farklıdır. Önceki durumdaki gibi her $\operatorname{ad} x$'in izi $0$'dır ve $\operatorname{ad} x(x) = 0$'dır. Demek ki bir $\lambda \in \mathbb{C}$ için özdeğerleri $0$, $\lambda$, $-\lambda$'dır.

Bir $x$ için $\lambda \ne 0$ olduğunu varsayalım. Ölçekledikten sonra $\lambda = 2$'dir. $y$ ve $z$, $2$ ve $-2$ için özvektörler olsun. O zaman $x, y, z$ bir tabandır ve $\operatorname{ad} x$'in çekirdeği $\mathbb{C} x$'tir. @eq:lalg-jacobi-leibniz gereğince $[x, [y, z]] = [2y, z] + [y, -2z] = 0$'dır, dolayısıyla $[y, z] = cx$'tir. $c = 0$ ise $L' = \mathbb{C} y + \mathbb{C} z$ olur ve bu yanlıştır. $e = c^{-1} y$, $h = x$ ve $f = z$ koyun. O zaman $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$'dir, dolayısıyla $L \cong \mathfrak{sl}_2$'dir.

Bunun yerine her $x$ için $\lambda = 0$ olduğunu varsayalım. O zaman her $\operatorname{ad} x$ nilpotenttir. $x \ne 0$ alın. $\operatorname{ad} x$'in rankı $2$ ise çekirdeği $\mathbb{C} x$'tir ve $\operatorname{ad} x$, büyüklüğü $3$ olan tek bir Jordan bloğudur. O zaman $(\operatorname{ad} x)^2$'nin görüntüsü $\mathbb{C} x$ çekirdeğidir. Demek ki bir $v$ için $[x, [x, v]] = x$'tir. $w = [x, v]$ koyun: o zaman $[w, x] = -x$'tir ve $\operatorname{ad} w$'nin $-1$ özdeğeri vardır; çelişki. $\operatorname{ad} x$'in rankı $1$ ise görüntüsü, $u = [x, v]$ olan bir $\mathbb{C} u$ doğrusudur. $u = dx$ ise $\operatorname{ad} v$'nin $x$ üzerinde $-d \ne 0$ özdeğeri vardır; çelişki. Aksi hâlde $[x, u] = 0$'dır, çünkü rankı $1$ olan nilpotent bir dönüşüm kendi görüntüsünü sıfırlar. O zaman $x, u, v$ bir tabandır. $[u, v] = \alpha x + \beta u + \gamma v$ yazın. $\operatorname{ad} u$ dönüşümü $x$ ve $u$'yu sıfırlar ve $v$'yi $[u, v]$'ye gönderir, dolayısıyla izi $\gamma$'dır ve $\gamma = 0$'dır. Şimdi her parantez $u$ ve $x$'in germesindedir, dolayısıyla $\dim L' \le 2$'dir; çelişki.
:::

::: solution exr:lalg-su2
1. @def:matrix-exponential tanımındaki seriden $(e^{tx})^{*} = e^{tx^{*}} = e^{-tx} = (e^{tx})^{-1}$ çıkar. @prop:lalg-det-exp gereğince $\det e^{tx} = e^{t \operatorname{tr} x} = 1$'dir. Demek ki $e^{tx} \in SU(2)$'dir. Koşullar gerçek sayılar üzerinde doğrusaldır, dolayısıyla $\mathfrak{su}_2$ bir gerçek uzaydır. Parantez altında kapalıdır: $[x, y]^{*} = [y^{*}, x^{*}] = [-y, -x] = -[x, y]$ ve $\operatorname{tr}[x, y] = 0$'dır. $\mathfrak{su}_2$'deki bir matrisin satırları, $a, b, c$ gerçek olmak üzere $(ia, b + ic)$ ve $(-b + ic, -ia)$'dır, dolayısıyla boyut $3$'tür.
2. $\sigma_1 \sigma_2 = i\sigma_3$ ve $\sigma_2 \sigma_1 = -i\sigma_3$'tür, dolayısıyla $[\sigma_1, \sigma_2] = 2i\sigma_3$'tür. Aynı biçimde $[\sigma_2, \sigma_3] = 2i\sigma_1$ ve $[\sigma_3, \sigma_1] = 2i\sigma_2$'dir. O zaman $[u_1, u_2] = (-\tfrac{i}{2})^2 \cdot 2i\sigma_3 = -\tfrac{i}{2}\sigma_3 = u_3$ olur ve öteki iki kural aynı biçimde çıkar.
3. $u_1$'in satırları $(0, -\tfrac{i}{2})$ ve $(-\tfrac{i}{2}, 0)$'dır. $u_2$'nin satırları $(0, -\tfrac12)$ ve $(\tfrac12, 0)$'dır. $u_3 = \operatorname{diag}(-\tfrac{i}{2}, \tfrac{i}{2})$'dir. Bunlar 1. maddenin $c = -\tfrac12$, $b = -\tfrac12$ ve $a = -\tfrac12$ durumlarıdır, dolayısıyla bir taban oluştururlar. $u_k \mapsto L_k$ olan doğrusal dönüşüm $[L_1, L_2] = L_3$, $[L_2, L_3] = L_1$ ve $[L_3, L_1] = L_2$ parantezlerini korur, dolayısıyla $\mathfrak{so}_3$ üzerine bir izomorfizmadır.
4. $-I$ üniterdir, $\det(-I) = 1$'dir ve her şeyle değişmelidir. $g \in SO(3)$ merkezî olsun. $g$, $R_1 = \operatorname{diag}(1, -1, -1)$ ile değişmelidir, dolayısıyla $R_1$'in $\mathbb{R} \mathbf{e}_1$ özuzayını kendi içine gönderir. $\operatorname{diag}(-1, 1, -1)$ ve $\operatorname{diag}(-1, -1, 1)$ ile aynısı $\mathbf{e}_2$ ve $\mathbf{e}_3$ için geçerlidir. Demek ki $d_i = \pm 1$ olmak üzere $g = \operatorname{diag}(d_1, d_2, d_3)$'tür. $P\mathbf{e}_1 = \mathbf{e}_2$, $P\mathbf{e}_2 = \mathbf{e}_3$, $P\mathbf{e}_3 = \mathbf{e}_1$ olan $P$ matrisi $SO(3)$ içindedir. O zaman $gP\mathbf{e}_1 = d_2 \mathbf{e}_2$ ve $Pg\mathbf{e}_1 = d_1 \mathbf{e}_2$'dir, dolayısıyla $d_1 = d_2$'dir ve aynı biçimde $d_2 = d_3$'tür. $3 \times 3$ matrisler için $\det(-I) = -1$ olduğundan $g = I$'dır. Grupların bir izomorfizması merkezi merkezin üzerine gönderir, ama $SU(2)$'nin merkezinin en az iki elemanı, $\pm I$, vardır, $SO(3)$'ünkinin ise yalnızca bir elemanı vardır.
:::

::: solution exr:lalg-sl3-compute
$64$ sıralı ikilinin $42$'sinin parantezi sıfırdan farklıdır. Ötekiler $8$ tane $(u, u)$ ikilisi, $(h_1, h_2)$ ve $(h_2, h_1)$ ikilileri ve $[E_{12}, E_{13}] = 0$ gibi, birimlerden oluşan $12$ sıralı ikilidir. Sıfırdan farklı $44$ sabit vardır. Sıfırdan farklı her parantezin sıfırdan farklı yalnız bir sabiti vardır; yalnızca $[E_{13}, E_{31}] = h_1 + h_2$ ve $[E_{31}, E_{13}] = -h_1 - h_2$'nin ikişer sabiti vardır. Sıfırdan farklı değerler $1$, $-1$, $2$ ve $-2$'dir. Örneğin $[h_1, E_{12}] = 2E_{12}$, $[h_1, E_{13}] = E_{13}$ ve $[E_{12}, E_{21}] = h_1$'dir. Sonra @alg:lalg-jacobi $512$ sıralı üçlünün hepsini test eder ve hiçbir başarısızlık bulmaz. `examples/A9/brackets` içindeki `TestSL3Jacobi` testi bu sayımları kontrol eder.
:::

::: solution exr:lalg-cross-lean
```lean
import Mathlib

open Matrix

example (u v w : Fin 3 → ℝ) :
    u ⨯₃ (v ⨯₃ w) + v ⨯₃ (w ⨯₃ u) + w ⨯₃ (u ⨯₃ v) = 0 := by
  exact jacobi_cross u v w
```

`jacobi_cross u v w` terimi, Mathlib'deki @eq:lalg-cross-jacobi özdeşliğidir.
:::
