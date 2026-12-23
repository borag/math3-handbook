---
title: "Poincaré eşitsizlikleri"
source: content/N11-elliptic-equations/02-sobolev-embeddings/06-esm-poincare.md
source_hash: "88de4cdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gradyanı küçük olan bir fonksiyon neredeyse sabit olmalıdır. Bir sabitten ne kadar uzaktır ve hangi sabitten? Sınır değerleri sıfır olan fonksiyonlar için sabit $0$'dır ve N9'un @prop:psv-poincare önermesi $\lVert u \rVert_{L^2} \le \frac d\pi \lVert \nabla u \rVert_{L^2}$ verir. Sınır değerleri olmadan doğal aday ortalamadır.

## Ortalama sıfır

::: theorem thm:esm-poincare-wirtinger (Poincaré-Wirtinger eşitsizliği)
$U$ bağlantılı bir Lipschitz bölgesi ve $1 \le p < \infty$ olsun. Yalnızca $U$ ve $p$'ye bağlı öyle bir $C$ sabiti vardır ki bütün $u \in W^{1,p}(U)$ için **Poincaré-Wirtinger eşitsizliği** (Poincaré-Wirtinger inequality) geçerlidir:
$$ \lVert u - u_U \rVert_{L^p(U)} \le C \, \lVert \nabla u \rVert_{L^p(U)} . $$ {#eq:esm-poincare-wirtinger}
:::

::: proof
Plan: eşitsizliği bozan bir dizi, ortalaması $0$ ve normu $1$ olan sabit bir fonksiyona yakınsardı.

Böyle bir $C$ olmadığını varsayalım. O zaman her $j$ için $\lVert u_j - (u_j)_U \rVert_{L^p} > j \lVert \nabla u_j \rVert_{L^p}$ olan bir $u_j$ vardır. Ortalamayı çıkarın ve sol taraftaki norma bölün. Yeni $v_j$ fonksiyonları şunları sağlar:
$$ (v_j)_U = 0 , \qquad \lVert v_j \rVert_{L^p(U)} = 1 , \qquad \lVert \nabla v_j \rVert_{L^p(U)} < \frac1j . $$
Bunlar $W^{1,p}(U)$'da sınırlıdır. @thm:esm-rellich-kondrachov gereğince bir alt dizi $L^p(U)$'da, $v_U = 0$ ve $\lVert v \rVert_{L^p} = 1$ olan bir $v$ fonksiyonuna yakınsar. Bir $\varphi$ test fonksiyonu için $\int_U v \, \partial_i \varphi \, dx = \lim_j \int_U v_j \, \partial_i \varphi \, dx = - \lim_j \int_U \partial_i v_j \, \varphi \, dx = 0$'dır. Demek ki zayıf anlamda $\nabla v = 0$'dır. $U$ bağlantılı olduğundan $v$ sabittir (@prop:esb-constant). Ortalaması $0$'dır, dolayısıyla $v = 0$'dır, ama $\lVert v \rVert_{L^p} = 1$'dir.
:::

Bu ispatta iki varsayım da gereklidir. $U$ ayrı iki yuvarın birleşimiyse, bir yuvar üzerinde $1$, öteki üzerinde $-1$ olan fonksiyonun gradyanı $0$'dır ve fonksiyon sabit değildir. Bir genişletme operatörü olmadan da kompaktlık başarısız olabilir.

::: example ex:esm-wirtinger (Bir aralık üzerinde en iyi sabit)
$U = (0, \pi)$ ve $p = 2$ olsun. $u \in C^1([0, \pi])$ için, $|\theta| \le \pi$ iken $f(\theta) = u(|\theta|) - u_U$ olsun. Bu fonksiyon çember üzerinde süreklidir, parça parça $C^1$'dir ve ortalaması $0$'dır. Wirtinger eşitsizliği (@thm:fwrk-wirtinger) $\int_{-\pi}^\pi f^2 \le \int_{-\pi}^\pi f'^2$ olduğunu söyler. İki integral de $(0, \pi)$ üzerindeki integrallerin iki katıdır, dolayısıyla şu geçerlidir:
$$ \int_0^\pi (u - u_U)^2 \, dx \le \int_0^\pi u'^2 \, dx , $$ {#eq:esm-wirtinger}
ve yoğunluk gereğince bu, bütün $u \in H^1(0, \pi)$ için geçerlidir. $u = \cos x$ için iki taraf da $\frac\pi2$'dir. Demek ki en iyi sabit $C = 1$'dir.
:::

$p = 2$ için en iyi sabitin bir anlamı vardır. $C^{-2}$ sayısı, ortalaması $0$ olan fonksiyonlar üzerinden $\int_U |\nabla u|^2 / \int_U u^2$'nin infimumudur. Bölüm 8 bu infimumun, $\frac{\partial u}{\partial \nu} = 0$ sınır koşuluyla $-\Delta$'nın ikinci özdeğeri olduğunu gösterir; burada birinci özdeğer $0$'dır. $(0, \pi)$ üzerinde bu, $\cos x$ özfonksiyonuyla, $1$'dir.

## Sabit biçimi görür

Çelişkiyle yapılan ispat, $C$'nin sonlu olduğunu gösterir. Ne kadar büyük olduğunu söylemez ve @fig:esm-dumbbell zararsız bir bölge üzerinde büyük olabileceğini gösteriyor.

::: figure fig:esm-dumbbell {fig=n11-esm-dumbbell width=0.95}
Uzunluğu $1$ ve genişliği $w = \frac18$ olan bir koridorla birleştirilmiş iki birim kare. (a) $u$ fonksiyonu sol odada $-1$, sağ odada $1$'dir ve koridorda doğrusaldır. (b) Orta doğru boyunca $u$'nun grafiği. Burada $\int |\nabla u|^2 = 4w = 0.5$ ve $\int u^2 = 2 + \frac w3 = 2.0417$'dir, dolayısıyla oran $0.245$ ve $C \ge 2.02$'dir.
:::

::: example ex:esm-dumbbell (İki oda ve bir koridor)
$U_w$, resimdeki bölgenin, koridorunun genişliği $w$ olan hâli olsun. Simetri gereğince $u$ fonksiyonunun ortalaması $0$'dır. Koridorda eğimi $2$'dir, dolayısıyla $\int |\nabla u|^2 = 4w$'dir. Orada $\int u^2 = w \int_0^1 (2t - 1)^2 \, dt = \frac w3$'tür. Demek ki şu geçerlidir:
$$ C^2 \ge \frac{2 + w/3}{4 w} > \frac{1}{2w} . $$ {#eq:esm-dumbbell}
$U_w$'nin çapı ve alanı sınırlı kaldığı hâlde, $w \to 0$ için sabit $\infty$'a gider. Isının bir odadan ötekine geçmesi için uzun bir zaman gerekir.
:::

Demek ki bütün bölgeler için yalnızca çapa bağlı olan bir sabit olanaklı değildir. Dışbükey kümeler üzerinde olanaklıdır: @exr:esm-convex $C = 2^{n/p} d$ bulur. $p = 2$ için yalnızca $d$'ye bağlı olan en iyi sabit $\frac d\pi$'dir [@payneweinberger1960; @bebendorf2003]. Yuvarlar üzerinde $C$'nin yarıçapa nasıl bağlı olduğunu biliriz ve sol taraftaki üssü bile yükseltebiliriz.

::: corollary cor:esm-sobolev-poincare (Yuvarlar üzerinde Sobolev-Poincaré eşitsizliği)
$1 \le p < n$ olsun. Yalnızca $n$ ve $p$'ye bağlı öyle bir $C$ sabiti vardır ki her $B = B_r(x_0)$ yuvarı ve bütün $u \in W^{1,p}(B)$ için şu geçerlidir:
$$ \lVert u - u_B \rVert_{L^{p^*}(B)} \le C \, \lVert \nabla u \rVert_{L^p(B)} . $$ {#eq:esm-sobolev-poincare}
$1 \le p < \infty$ için, $\lVert u - u_B \rVert_{L^p(B)} \le C r \, \lVert \nabla u \rVert_{L^p(B)}$ olan, yalnızca $n$ ve $p$'ye bağlı bir $C$ de vardır.
:::

::: proof
Önce $B = B_1$ olsun. @thm:esm-embedding ve @thm:esm-poincare-wirtinger gereğince şu geçerlidir:
$$ \lVert u - u_B \rVert_{L^{p^*}(B)} \le C \big( \lVert u - u_B \rVert_{L^p(B)} + \lVert \nabla u \rVert_{L^p(B)} \big) \le C \lVert \nabla u \rVert_{L^p(B)} . $$
$B = B_r(x_0)$ için bunu $B_1$ üzerinde $v(y) = u(x_0 + ry)$ için kullanın. @eq:esm-scaling eşitliklerindeki gibi, sol tarafın çarpanı $r^{-n/p^*}$, sağ tarafın çarpanı $r^{1 - n/p}$'dir. İkisi eşittir. İkinci eşitsizlikte çarpanlar $r^{-n/p}$ ve $r^{1 - n/p}$'dir ve bundan $r$ kalır.
:::

Birinci sabit $r$'ye bağlı değildir. Demek ki Bölüm 9 eşitsizliği küçük yuvarlar üzerinde kullanabilir ve sonuçları bütün ölçeklerde karşılaştırabilir.

## Büyük bir küme üzerinde sıfır

::: proposition prop:esm-zero-set (Büyük bir küme üzerinde sıfır olan fonksiyonlar)
$U$ bağlantılı bir Lipschitz bölgesi, $1 \le p < \infty$ ve $C$, @eq:esm-poincare-wirtinger eşitsizliğindeki sabit olsun. $u \in W^{1,p}(U)$, $|Z| > 0$ olan ölçülebilir bir $Z \subset U$ kümesi üzerinde hemen her yerde $0$ ise şu geçerlidir:
$$ \lVert u \rVert_{L^p(U)} \le C \Big( 1 + \Big( \frac{|U|}{|Z|} \Big)^{1/p} \Big) \, \lVert \nabla u \rVert_{L^p(U)} . $$ {#eq:esm-zero-set}
:::

İspat @exr:esm-zero-set alıştırmasıdır. Fikir şudur: $Z$ üzerinde $|u - u_U| = |u_U|$ olduğunu biliriz. Demek ki $u - u_U$, $L^p$'de küçükse ortalama büyük olamaz. $(u - k)_+$ gibi kesmeler büyük kümeler üzerinde sıfırdır ve Bölüm 9 bunu, katsayıları kaba olan denklemlerin çözümleri için kullanır.

::: check chk:esm-poincare
$(0, L)$ üzerinde $p = 2$ için en iyi sabit nedir? $(0, 1) \cup (2, 3)$ üzerinde @thm:esm-poincare-wirtinger teoreminin hangi varsayımı bozulur?
:::
