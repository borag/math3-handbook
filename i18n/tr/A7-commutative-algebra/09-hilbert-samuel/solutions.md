---
title: "Çözümler"
source: content/A7-commutative-algebra/09-hilbert-samuel/solutions.md
source_hash: "6a3fc4b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hsam-opening
1. $x^2, xz, z^2, xy, yz$; görüntüleri $u^4, u^2v^2, v^4, u^3v, uv^3$'tür. Bunlar $u, v$'nin derecesi $4$ olan beş tek terimlisidir.
2. Düzlemin halkası $k[x, y]$'dir ve $n + 1$ formu vardır. Doğrunun halkası $k[x]$'tir ve her derecede tek bir formu vardır.
3. $(xy)$'nin dışındaki tek terimliler $x^n$ ve $y^n$'dir. Demek ki $n = 0$ için $1$ form, her $n \ge 1$ için $2$ form vardır.
:::

::: answer chk:hsam-graded
1. Birincisi için evet, çünkü $(x + y^2, y^2) = (x, y^2)$ olur. İkincisi için hayır. Bu ideal $x + y^2$'yi içerir, ama bunun $1$ dereceli $x$ parçası $x + y^2$'nin bir katı değildir.
2. $p^n\mathbb{Z}/p^{n + 1}\mathbb{Z}$ katmanı, $p$'nin $T$ sınıfının $n$. kuvvetiyle üretilir ve $p$ elemanı vardır. Demek ki halka $\mathbb{F}_p[T]$'dir.
3. $y - x^2$'nin en düşük dereceli formu $y$'dir, dolayısıyla teğet koni $y = 0$ doğrusu, yani teğettir. $x^2y - x^4 - y^4$'ün en düşük dereceli formu $x^2y$'dir. Teğet koni, iki kez sayılan $x = 0$ doğrusu ile $y = 0$ doğrusudur.
:::

::: answer chk:hsam-hilbert
1. @eq:hsam-hypersurface-series gereğince seri $(1 + t + t^2)/(1 - t)^2$'dir. Demek ki $n \ge 1$ için $H(n) = (n + 1) + n + (n - 1) = 3n$ ve $P = 3n$ olur. $n = 0$'da fonksiyon $1$'dir.
2. $(x^2)$ için pay $1 - t^2$'dir. $m = xy$ için $(x^2 : xy) = (x)$'tir ve payı $1 - t$'dir. Demek ki $N = 1 - t^2 - t^2(1 - t) = 1 - 2t^2 + t^3 = (1 - t)(1 + t - t^2)$ olur. $(1 - t)^2$'ye bölününce bu, üçüncü örneğin serisidir.
3. Geriye $1, x, y, xy$ tek terimlileri kalır, dolayısıyla $H_S = 1, 2, 1, 0, 0, \dots$ ve $P_S = 0$ olur. Seri $(1 + t)^2$'dir, dolayısıyla $c = 0$'dır.
:::

::: answer chk:hsam-samuel
1. $A/(x^n)$ halkasının tabanı, $i < n$ olmak üzere $x^i, x^iy$'dir, dolayısıyla uzunluğu $2n$'dir. Derece, $2n - 1$ için olduğu gibi $1$'dir.
2. $\mathbb{Z}_{(p)}$ için $\mathbb{Z}/p^n$'nin uzunluğu $n$'dir. $k[x]/(x^3)$ için $\min(n, 3)$'tür.
3. Mertebe $s = 3$'tür. Katmanlar $1, 2, 3, 3, \dots$'dir, dolayısıyla uzunluklar $0, 1, 3, 6, 9, \dots$'dir. Bu, $n \ge 2$ için $3n - 3$'tür.
:::

::: answer chk:hsam-three
1. $k[x, y]_{(x, y)}$ için üçü de $2$'dir. $0 \subset (x) \subset (x, y)$ zinciri $\dim \ge 2$ verir ve $x, y$, $\mathfrak{m}$'yi üretir, dolayısıyla $\delta \le 2$ olur. $k[x]/(x^3)$ için üçü de $0$'dır.
2. $n \ge 1$ için $\ell(M/p^nM) = n + 1$ olur, dolayısıyla $d(M) = 1$'dir.
3. Burada $\chi_{\mathfrak{q}, M} = \chi_{\mathfrak{q}, N} = n$'dir ve $L = k$ için $\chi_{\mathfrak{q}, L} = 1$'dir. Demek ki $\rho = 1$ olur ve derecesi $0 < 1$'dir. $n \ge 1$ için $N \cap \mathfrak{q}^n = (x^n)$, buna karşılık $\mathfrak{q}^nN = (x^{n + 1})$ olur. Demek ki $c = 0$ geçersizdir, $c = 1$ ise işe yarar.
:::

::: answer chk:hsam-dimension
1. Halkanın minimal asalları $(x)$ ve $(y, z)$'dir ve bunlara göre bölüm halkalarının boyutları $2$ ve $1$'dir, dolayısıyla halkanın boyutu $2$'dir. $x$ modülünde $k[y, z]$'dir ve boyutu $2$'dir, çünkü $x$, $(x)$ asalının içindedir. $y$ modülünde $k[x, z]/(xz)$'dir ve boyutu $1$'dir. $x - y$ modülünde $k[x, z]/(x^2, xz)$'dir ve boyutu $1$'dir.
2. $k[x, y, z]$'nin orijindeki yerel halkasının boyutu $3$'tür. @prop:hsam-hypersurface önermesinin 1. maddesini iki kez kullanın.
3. $\mathfrak{m}/\mathfrak{m}^2$'nin tabanı $x, y$'dir, dolayısıyla $\dim A \le 2$ verir. Bu bir eşitlik değildir, çünkü $\dim A = 1$'dir.
:::

::: answer chk:hsam-parameters
1. Hepsi için. $A/(x^a, z^b)$ içinde $x$ ve $z$'nin sınıfları nilpotenttir ve $y^2 = xz$'dir, dolayısıyla $y$ de nilpotenttir.
2. Üçü de, her biri tek başına, çünkü $\dim A = 1$'dir. Bölüm halkaları $x$'e göre $k[y]/(y^2)$, $y$'ye göre $k[x]/(x^2)$ ve $y - x$'e göre $k[x]/(x^3)$'tür. $y$ için $1 + x$'in tersinir olduğuna dikkat edin.
3. $x + y, z$ çifti. Bölüm halkası $k[x]/(x^2)$'dir ve boyut $2$'dir.
:::

::: answer chk:hsam-multiplicity
1. Mertebeler $2$, $3$ ve $1$'dir.
2. $e((x), A) = \ell(k[y]/(y^2)) = 2$ ve $e((y), A) = \ell(k[x]/(x^3)) = 3$ olur. $x = 0$ doğrusu geneldir, $y = 0$ ise teğet konidir.
3. $\sum_{i < n}(3i + 1) = (3n^2 - n)/2$ olur. Baş katsayı $3/2$'dir, dolayısıyla $e(A) = 2! \cdot 3/2 = 3$ olur.
:::

## Alıştırmalar

::: solution exr:hsam-plane
$a + b = n$ olan $x^ay^b$ tek terimlileri $a = 0, \dots, n$ ile verilir. Demek ki her $n \ge 0$ için $H(n) = n + 1$'dir, $P = n + 1$'dir ve seri $1/(1 - t)^2$'dir. $(x, y)$ modülünün parçaları, sıfır olduğu $0$. derece dışında aynıdır. Demek ki fonksiyonu $0, 2, 3, 4, \dots$, polinomu yine $n + 1$ ve serisi $1/(1 - t)^2 - 1 = (2t - t^2)/(1 - t)^2$'dir.
:::

::: solution exr:hsam-two-lines
Fonksiyon $1, 2, 2, \dots$'dir ve $1 + 2t/(1 - t) = (1 + t)/(1 - t)$ olur. Hilbert polinomu $2$'dir. İkisi yalnızca $n = 0$'da farklıdır.
:::

::: solution exr:hsam-extra-point
Bir $x^ay^b$ tek terimlisi, $a = 0$ olduğunda ya da $a = 1$ ve $b = 0$ olduğunda $(x^2, xy)$'nin dışındadır. Demek ki $1$. derecede $x$ ve $y$, öteki her $n$ derecesinde $y^n$ vardır. İkinci fonksiyon için $xy$'yi de tutun. $(x^2, xy^2)$'nin dışındaki tek terimliler $y^n$'ler, $x$ ve $xy$'dir. Bu, $1, 2, 2, 1, 1, \dots$ verir.
:::

::: solution exr:hsam-cone
$k[x, y, z]$ üzerinde $f = xz - y^2$ ile çarpma birebirdir ve dereceleri $2$ artırır. Demek ki $H(n) = \binom{n + 2}{2} - \binom{n}{2} = 2n + 1$ olur.

$(y^2)$ için özyineleme, sıfır idealinin $1$ payıyla başlar ve $(0 : y^2) = 0$'dır. Demek ki $N = 1 - t^2$ olur ve seri, katsayıları $(n + 1) + n$ olan $(1 - t^2)/(1 - t)^3 = (1 + t)/(1 - t)^2$'dir. $y$'nin önce geldiği sözlük sırası gibi, $y^2 > xz$ olan bir tek terimli sıralamasında $gf$'nin baş tek terimlisi, $g$'ninki çarpı $y^2$'dir. Demek ki $(f)$'nin baş tek terimlileri $(y^2)$'yi üretir. @alg:hsam-monomial sonrasındaki argüman gereğince $(y^2)$'nin dışındaki tek terimliler iki bölüm halkasının her ikisinin de bir tabanını verir.
:::

::: solution exr:hsam-node-cusp
1. Düğüm üzerinde $y^2 = x^2(1 + x)$, sivri nokta üzerinde ise $y^2 = x \cdot x^2$ olur. Her iki durumda da $y^2 \in (x^2)$'dir. Demek ki $j \ge 2$ olan bir $x^{n - j}y^j$ tek terimlisi $(x^{n - j + 2}y^{j - 2})$ içindedir. Bunu, $y$'nin üssü $0$ ya da $1$ olana kadar yineleyin.
2. $B = k[x]_{(x)}$ olsun. $g = x^2 + x^3$ ya da $g = x^3$ ile $C = B[y]/(y^2 - g(x))$ halkası, $B$ üzerinde $1, y$ tabanıyla serbesttir. $B$ üzerinde tamdır, dolayısıyla maksimal ideallerinin her biri $B$'nin maksimal idealinin üstünde bulunur (@prop:intx-field) ve $x$'i içerir. $C/xC = k[y]/(y^2)$ olduğundan bunlardan yalnızca bir tane vardır. Demek ki $C$ yereldir ve $C = A$ olur. 1. madde gereğince $n \ge 1$ için $\mathfrak{m}^n = x^nB \oplus x^{n - 1}yB$ olur. O hâlde $\mathfrak{m}^n/\mathfrak{m}^{n + 1} \cong B/xB \oplus B/xB$ olur ve uzunluğu $2$'dir. $\ell(A/\mathfrak{m}) = 1$ ile toplam $1 + 2(n - 1) = 2n - 1$'dir.
:::

::: solution exr:hsam-independent
1. $\deg F > \deg G$ ise $F(n)/G(n) \to \infty$ olur; bu, büyük $n$ için $F(n) \le G(n)$ olmasıyla çelişir. $M \ne 0$ olsun. $\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$ için uzunluklar, büyük $n$ için $\chi_{\mathfrak{m}, M}(n) \le \chi_{\mathfrak{q}, M}(n) \le \chi_{\mathfrak{m}, M}(Nn)$ verir. Nakayama lemması gereğince bu polinomlar büyük $n$ için pozitiftir, dolayısıyla baş katsayıları pozitiftir. $Nn$ koymak dereceyi korur, dolayısıyla üç derece de aynıdır. $M = 0$ için üç polinom da $0$'dır.
2. $\mathfrak{m}^3 = (x^3, x^2y, xy^2, y^3) \subseteq \mathfrak{q}$ ve $xy \notin \mathfrak{q}$ olur. Demek ki $N = 3$'tür.
3. $k[x, y]$ halkası, $k[x^2, y^2]$ üzerinde $1, x, y, xy$ tabanıyla serbesttir. Demek ki $\ell(A/\mathfrak{q}^n) = 4\binom{n + 1}{2} = 2n(n + 1)$ olur. Burada $\chi_{\mathfrak{m}, A} = \binom{n + 1}{2}$'dir. Baş katsayılar $2$ ve $1/2$'dir; dereceler aynı olduğu hâlde bunlar farklıdır.
:::

::: solution exr:hsam-d-le-delta
$r$ üretecin $i$'li çarpımları $\mathfrak{q}^i$'yi üretir. $r \ge 1$ ise bunlardan $\binom{i + r - 1}{r - 1}$ tane vardır, dolayısıyla $\mathfrak{q}^i/\mathfrak{q}^{i + 1}$, $A/\mathfrak{q}$'nun bu sayıda kopyasının toplamının bir bölüm modülüdür. $i < n$ üzerinden toplamak $\ell(A/\mathfrak{q}^n) \le \ell(A/\mathfrak{q})\binom{n + r - 1}{r}$ verir. Sağ tarafın $n$'ye göre derecesi $r$'dir, dolayısıyla $d(A) \le r$ olur. $r = 0$ ise $\mathfrak{q} = 0$'dır ve uzunluk her $n \ge 1$ için $\ell(A)$'dır, dolayısıyla $d(A) = 0$ olur. $r = \delta(A)$ ile bu, iddiadır. $\chi_{\mathfrak{q}, A}$'nın bir polinom olduğu yine @thm:hsam-samuel teoreminden gelir.
:::

::: solution exr:hsam-cone-parameters
1. $\dim A = 2$'dir ve $A/(x, z) = k[y]/(y^2)$'nin uzunluğu $2$'dir. Demek ki $(x, z)$, iki üreteci olan bir tanım idealidir. Ama $A/(x, y) = k[z]_{(z)}$'nin uzunluğu sonsuzdur.
2. $\mathfrak{m}^2$, $x, y, z$'nin ikili çarpımlarıyla üretilir. $y^2$ dışında hepsinin $\{x, z\}$ içinde bir çarpanı vardır ve $y^2 = xz \in \mathfrak{q}\mathfrak{m}$'dir. Demek ki $\mathfrak{m}^2 = \mathfrak{q}\mathfrak{m}$ olur ve $\mathfrak{m}^{n - 1}$ ile çarpmak $\mathfrak{m}^{n + 1} = \mathfrak{q}\mathfrak{m}^n$ verir. O hâlde $\mathfrak{m}^{n + 1} = \mathfrak{q}^n\mathfrak{m} \subseteq \mathfrak{q}^n \subseteq \mathfrak{m}^n$ olur. Uzunluklar büyük $n$ için $n^2 \le \chi_{\mathfrak{q}, A}(n) \le (n + 1)^2$ verir, dolayısıyla baş katsayı $1$'dir ve $e(\mathfrak{q}, A) = 2 = e(A)$ olur.
:::

::: solution exr:hsam-powers
Büyük $n$ için $\chi_{\mathfrak{q}^a, M}(n) = \ell(M/\mathfrak{q}^{an}M) = \chi_{\mathfrak{q}, M}(an)$ olur. Sağda $n^d$'nin katsayısı, $\chi_{\mathfrak{q}, M}$'ninkinin $a^d$ katıdır. $\mathfrak{m}^N \subseteq \mathfrak{q}$ ise @prop:hsam-multiplicity-rules önermesinin 3. maddesi $e(\mathfrak{q}, A) \le e(\mathfrak{m}^N, A) = N^d e(A)$ verir.
:::

::: solution exr:hsam-hilbert
$r = 0$ için fonksiyon büyük $n$ için $0$'dır. $r \ge 1$, $x$ son üreteç, $K$ ve $L$ de $x$'in $M$ üzerindeki çekirdeği ve koçekirdeği olsun. Bunlar, $r - 1$ elemanın ürettiği $S/xS$ üzerinde sonlu üreteçli dereceli modüllerdir. Tümevarım gereğince $H_K$ ve $H_L$ büyük $n$ için derecesi en çok $r - 2$ olan polinomlardır ya da sıfırdır. @eq:hsam-difference gereğince $H_M(n + 1) - H_M(n)$ de öyledir. Şimdi @lem:hsam-difference, $H_M$'nin büyük $n$ için derecesi en çok $r - 1$ olan bir polinom olduğunu gösterir.

$x$'in derecesinin $1$ olması, sol tarafı komşuların bir farkı yapar. $x$'in derecesi $s$ ise yalnızca $H_M(n + s) - H_M(n)$'yi denetleriz. Dereceleri $1$ ve $2$ olan $k[x, y]$ için $x^{n - 2b}y^b$ tek terimlileri $H(n) = \lfloor n/2 \rfloor + 1$ verir. Bu, $n$ çift sayı iken $(n + 2)/2$, $n$ tek sayı iken $(n + 1)/2$'dir; $2$ modülündeki her sınıf üzerinde farklı bir polinomdur.
:::

::: solution exr:hsam-dim-le-d
$\mathfrak{p}$, $d(A) = 1$ olan $A$ tamlık bölgesinin sıfırdan farklı bir asalı ve $0 \ne x \in \mathfrak{p}$ olsun. @cor:hsam-drop gereğince $d(A/xA) \le 0$ olur. Demek ki $\ell(A/(\mathfrak{m}^n + xA))$ büyük $n$ için sabittir. O zaman $A/xA$'nın maksimal idealinin komşu iki kuvveti çakışır ve Nakayama lemması gereğince bunlar $0$'dır. Demek ki bir $n$ için $\mathfrak{m}^n \subseteq xA \subseteq \mathfrak{p}$ ve $\mathfrak{p} = \mathfrak{m}$ olur.

Genel adım metindekidir: $A$'nın bir $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_l$ zinciri, $x \in \mathfrak{p}_1 \setminus \mathfrak{p}_0$ ile $C = A/(\mathfrak{p}_0 + xA)$ içinde uzunluğu $l - 1$ olan bir zincir verir ve $d(C) \le d(A) - 1$ olur.

$A$'nın kendisinde $x$ bir sıfır bölen olabilir ve o zaman büyüme düşmeyebilir. $A$, $k[x, y, z]/(xy, xz)$'nin orijindeki yerel halkası, $\mathfrak{p}_0 = (y, z)$ ve $\mathfrak{p}_1 = \mathfrak{m}$ olsun. $x$ elemanı $\mathfrak{p}_1$'in içindedir, $\mathfrak{p}_0$'ın içinde değildir. Ama $d(A) = 2$'dir ve $A/xA = k[y, z]_{(y, z)}$ için de $d = 2$'dir. $A/\mathfrak{p}_0 = k[x]_{(x)}$ içinde ise büyüme $1$'den $0$'a düşer.
:::

::: solution exr:hsam-dimension
İki önerme $\dim A \le d(A) \le \delta(A)$ verir. $d = \dim A = \operatorname{ht}(\mathfrak{m})$ olsun. @thm:kpit-converse gereğince $\mathfrak{m}$, $d$ üreteci olan bir $\mathfrak{q}$ ideali üzerinde minimaldir. O zaman $\mathfrak{q}$'yu içeren biricik asaldır, dolayısıyla $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$ ve $\delta(A) \le d$ olur. Buna karşılık @thm:kpit-height yine $\dim A \le \delta(A)$ verir; bu, eksik olan eşitsizlik değildir.

İkinci iddia için $\mathfrak{p}$, $B$ içinde $I = (a_1, \dots, a_n)$ üzerinde minimal olsun. $B_{\mathfrak{p}}$ yerel Noether halkasında $IB_{\mathfrak{p}}$'yi içeren asallar, $B$'nin $I$ ile $\mathfrak{p}$ arasındaki asallarına karşılık gelir (@thm:lclz-prime-correspondence). Geriye yalnızca $\mathfrak{p}$ kalır, dolayısıyla $IB_{\mathfrak{p}}$ bir tanım idealidir. O hâlde $\operatorname{ht}(\mathfrak{p}) = \dim B_{\mathfrak{p}} \le \delta(B_{\mathfrak{p}}) \le n$ olur; eşitlik için @prop:lclz-height kullanılır. Bu, @thm:kpit-converse teoremini değil, yalnızca @sec:hsam-three kısmındaki $\dim \le d \le \delta$'yı kullanır. Demek ki bu, yükseklik teoreminin yeni bir ispatıdır ve döngü yoktur.
:::

::: solution exr:hsam-order
$f \colon R \to R/\mathfrak{M}^n$'nin koçekirdeği $R/(fR + \mathfrak{M}^n) = A/\mathfrak{m}^n$'dir. Çekirdek, $fg \in \mathfrak{M}^n$ olan $g$'lerden oluşur. Mertebeler toplanır, dolayısıyla bu, $\operatorname{ord}(g) \ge n - s$ ya da $g = 0$, yani $g \in \mathfrak{M}^{n - s}$ demektir. Tam dizi budur. Şimdi $R/\mathfrak{M}^n$'nin bir tabanı, derecesi $n$'den küçük olan tek terimlilerdir, dolayısıyla uzunluğu $\binom{n + 1}{2}$'dir. Toplamsallık gereğince $n \ge s$ için $\ell(A/\mathfrak{m}^n) = \binom{n + 1}{2} - \binom{n - s + 1}{2} = sn - \binom{s}{2}$ olur. Derece $1 = \dim A$'dır ve $e(A) = 1! \cdot s$ olur.
:::

::: solution exr:hsam-associativity
$M_i/M_{i - 1} \cong A/\mathfrak{p}_i$ olmak üzere $0 = M_0 \subsetneq \dots \subsetneq M_s = M$ olsun. @prop:hsam-multiplicity-rules önermesinin 2. maddesi gereğince $e(\mathfrak{q}, M) = \sum_i e(\mathfrak{q}, A/\mathfrak{p}_i)$ olur. 1. madde ve @cor:hsam-module-dimension gereğince yalnızca $\dim A/\mathfrak{p}_i = d$ olan $i$'ler katkı yapar.

$\mathfrak{p}$, $\dim A/\mathfrak{p} = d$ olan bir asal olsun. Bu bir minimal asaldır ve bunlardan sonlu sayıda vardır. Zinciri $\mathfrak{p}$'de yerelleştirin. $(A/\mathfrak{p}_i)_{\mathfrak{p}}$ çarpanı, $\mathfrak{p}_i \subseteq \mathfrak{p}$, yani $\mathfrak{p}_i = \mathfrak{p}$ olmadıkça sıfırdır. O durumda $A_{\mathfrak{p}}$'nin kalan sınıfı cismidir ve uzunluğu $1$'dir. Demek ki $\ell_{A_{\mathfrak{p}}}(M_{\mathfrak{p}})$, $\mathfrak{p}_i = \mathfrak{p}$ olan $i$'lerin sayısıdır ve formül çıkar.

$k[x, y]/(x^2y)$ için asallar $(x)$ ve $(y)$, uzunluklar $2$ ve $1$'dir ve iki bölüm halkasının da katlılığı $1$'dir. Toplam $3$'tür; bu, $x^2y$'nin mertebesidir.
:::

::: solution exr:hsam-samuel-theory
Bir kılavuz. Bir örnek, düğüm üzerinde $e((x), A) = \ell(k[y]/(y^2)) = 2$ olan $x$ parametresidir. Sonsuz bir cisim üzerinde mertebesi $s$ olan bir $f = 0$ düzlem eğrisi için $f_s(1, a) \ne 0$ olan bir $a \in k$ seçin. Bu olanaklıdır: $f_s$ sıfırdan farklı bir form olduğundan $f_s(1, T)$ sıfırdan farklı bir polinomdur, dolayısıyla sonlu sayıda kökü vardır. $u = y - ax$ ile $A/(u)$ bölüm halkasının uzunluğu $s$'dir. Özel olarak $u$, $R$ içinde $f$'yi bölmez ve $u$, $R$'nin bir asalını üretir. $uh \in fR$ ise $uh = fg$ yazın. O zaman $u$, $g$'yi böler ve $h \in fR$ olur. Demek ki $u$, $A$ üzerinde sıfır bölen değildir ve @eq:hsam-one-parameter, $e((u), A) = s = e(A)$ verir. Samuel'in, kalan sınıfı cismi sonsuz olan genel bir yerel Noether halkası için sonucu, katlılığı $\mathfrak{m}$'ninkiyle aynı olan bir ideal üreten bir parametre sistemi verir.
:::

::: solution exr:hsam-serre
$d = 1$ için bir kılavuz. $x$'in $M$ üzerindeki Koszul kompleksi $x \colon M \to M$'dir, dolayısıyla $H_0 = M/xM$ ve $H_1 = \{u \in M : xu = 0\}$ olur. $x^n \colon M \to M$ çarpmalarının çekirdekleri $K_n$'lerdir; bunlar artar ve bu yüzden sabitleşir: $n \ge N$ için $K_n = K$ olur. $M' = M/K$ üzerinde $x$ elemanı sıfır bölen değildir, dolayısıyla $\ell(M'/x^nM') = n\,\ell(M'/xM')$ ve $e((x), M') = \ell(M'/xM')$ olur. Bu, $M' = 0$ için de geçerlidir. $K$ modülünü $x^N$ sıfırlar, dolayısıyla $K$ sonlu uzunlukludur ve $e((x), K) = 0$'dır. $0 \to H_1 \to K \to K \to K/xK \to 0$ dizisi $\ell(K/xK) = \ell(H_1)$ verir. $xu \in K$ ise $u \in K$ olur, dolayısıyla $K \cap xM = xK$'dir ve $0 \to K/xK \to M/xM \to M'/xM' \to 0$ tamdır. Böylece $\ell(H_0) - \ell(H_1) = \ell(M'/xM') = e((x), M)$ olur. Genel ispatta Artin-Rees lemması, Koszul kompleksi $\mathfrak{q}$'nun kuvvetleriyle süzülüp büyük $n$ için uzunluklar karşılaştırıldığında devreye girer.
:::

::: solution exr:hsam-compute
Değerler $n = 0, \dots, 6$ için $1, 4, 7, 10, 13, 16, 19$'dur. Örneğin $n = 2$ için $10$ tek terimli vardır ve üç minör bağımsızdır, dolayısıyla geriye $7$ kalır. $n = 3$ için $20$ tek terimli ve rankı $10$ olan $12$ çarpım vardır. Çarpımlar arasındaki iki bağıntı, matrisin yinelenen bir satırına göre açılımdan gelir. `examples/A7/hilbert` içindeki `TestTwistedCubic` testi, doğrusal cebiri $101$ elemanlı cisim üzerinde yapar, `TestFunctionAndSeries` ise iki algoritmayı da $(y^2, yz, z^2)$ üzerinde çalıştırır.
:::

::: solution exr:hsam-lean
İddia, `Polynomial.hilbertPoly p d` polinomu için kütüphanede vardır.

```lean
import Mathlib

example (F : Type*) [Field F] [CharZero F] (p : Polynomial F) (d : ℕ) :
    ∃! h : Polynomial F, ∃ N : ℕ, ∀ n > N,
      PowerSeries.coeff n (p * PowerSeries.invOneSubPow F d : PowerSeries F)
        = h.eval (n : F) := by
  exact Polynomial.existsUnique_hilbertPoly p d
```
:::
