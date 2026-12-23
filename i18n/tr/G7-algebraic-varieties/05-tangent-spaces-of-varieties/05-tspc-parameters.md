---
title: "Yerel parametreler ve kuvvet serileri"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/05-tspc-parameters.md
source_hash: "e5cd3268"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pürüzsüz bir noktanın yakınında koordinatlar

Pürüzsüz bir noktada bir varyetenin boyutu kadar koordinatı olmalıdır. $x^2 + y^2 = 1$ çemberi üzerinde, $(0, 1)$'in yakınında $x$ fonksiyonu yeter, çünkü $y$, $x$'ten bulunabilir. $\operatorname{char} k \ne 2$ ise $x$'in hiçbir polinomu $y$'yi vermez, ama bir kuvvet serisi verir.

::: definition def:tspc-parameters (Yerel parametreler)
$p$, $X$'in pürüzsüz bir noktası ve $r = \dim_p X$ olsun. $u_1, \dots, u_r \in \mathfrak{m}_p$ fonksiyonlarının sınıfları $\mathfrak{m}_p/\mathfrak{m}_p^2$'nin bir tabanını oluşturuyorsa bunlara $p$ için **bir noktadaki yerel parametreler** (local parameters at a point) denir.
:::

::: lean def:tspc-parameters
:::

Bu, $\mathcal{O}_{X,p}$ halkasının bir [[regular-system-of-parameters|düzenli parametre sistemidir]] (A7, @def:rlr-regular-parameters). @thm:tspc-cotangent gereğince, $d_pu_1, \dots, d_pu_r$ diferansiyellerinin $(T_pX)^*$'ın bir tabanı olduğunu söylemek aynı şeydir. Demek ki $X \subseteq \mathbb{A}^n$ için her zaman $x_i - p_i$ fonksiyonlarından $r$ tanesini seçebiliriz. Nakayama lemması gereğince yerel parametreler $\mathfrak{m}_p$ idealini üretir.

Çember üzerinde $\operatorname{char} k \ne 2$ olsun. $p = (0, 1)$'de teğet doğru $2v_2 = 0$'dır, dolayısıyla $x$ bir yerel parametredir, $y - 1$ ise değildir. Gerçekten de $(y - 1)(y + 1) = -x^2$'dir ve $y + 1$, $\mathcal{O}_{X,p}$ içinde bir tersinir elemandır, dolayısıyla $y - 1 \in \mathfrak{m}_p^2$ olur.

Şimdi $f \in \mathcal{O}_{X,p}$ olsun. $f - f(p)$ farkı $\mathfrak{m}_p$'nin içindedir, dolayısıyla $c_i \in k$ olmak üzere, $\mathfrak{m}_p^2$'nin bir elemanı farkıyla $\sum_i c_iu_i$'dir. O eleman, $\mathfrak{m}_p^3$'ün bir elemanı farkıyla, $u_i$'lerin sabit katsayılı bir kuadratik formudur. Bu biçimde sürdürürüz.

::: proposition prop:tspc-power-series (Pürüzsüz bir noktada Taylor serisi) {lean="none: Mathlib has no local ring of a variety at a smooth point, so the Taylor series in local parameters has no statement there"}
$u_1, \dots, u_r$, $X$'in $p$ pürüzsüz noktasında yerel parametreler olsun. Her $f \in \mathcal{O}_{X,p}$ için şu koşulu sağlayan biricik bir $T(f) \in k[[U_1, \dots, U_r]]$ formal kuvvet serisi vardır:
$$ f - T_m(f)(u_1, \dots, u_r) \in \mathfrak{m}_p^{m + 1} \qquad \text{şu değerlerin her biri için: } m \ge 0 , $$ {#eq:tspc-taylor}
burada $T_m(f)$, $T(f)$'nin derecesi en çok $m$ olan terimlerinin toplamıdır. $f \mapsto T(f)$ dönüşümü $k$-cebirlerinin birebir bir homomorfizmasıdır.
:::

::: proof
*Varlık.* $u_i$'lerden $m$ tanesinin çarpımları $\mathfrak{m}_p^m$ idealini üretir. $a - a(p) \in \mathfrak{m}_p$ olduğundan böyle bir çarpımın bir $a \in \mathcal{O}_{X,p}$ katsayısının yerine $a(p)$ konabilir. Demek ki $\mathfrak{m}_p^m$'nin her elemanı, katsayıları $k$ içinde olan, $u_i$'lerin derecesi $m$ olan bir formu ile $\mathfrak{m}_p^{m + 1}$'in bir elemanının toplamıdır. $f(p)$ ile başlarız ve her derece için bir form ekleriz.

*Biriciklik.* İki serinin uyduğunu ve farklarının, derecesi $m$ olan bir $G \ne 0$ formuyla başladığını varsayın. O zaman $G(u_1, \dots, u_r) \in \mathfrak{m}_p^{m + 1}$ olur. Bu, bir düzenli yerel halkada olanaksızdır: $u_i$'lerin derecesi $m$ olan tek terimlileri $\mathfrak{m}_p^m/\mathfrak{m}_p^{m + 1}$'in bir tabanıdır (A7, @thm:rlr-graded).

*Homomorfizma.* $T(f) + T(g)$ serisi $f + g$'ye, $T(f)T(g)$ ise $fg$'ye uyar. Biriciklik gereğince bunlar $T(f + g)$ ve $T(fg)$'dir. $T(f) = 0$ ise her $m$ için $f \in \mathfrak{m}_p^m$ olur. Demek ki Krull kesişim teoremi gereğince (A7, @thm:acmp-krull-intersection) $f = 0$'dır.
:::

::: example ex:tspc-circle-series (Bir seri olarak çember)
Parametre $u = x$ ve $\operatorname{char} k \ne 2$ olmak üzere $(0, 1)$'de çember için $T(y)$ serisi $T(y)^2 = 1 - u^2$ eşitliğini sağlar ve $1$ ile başlar. Katsayıları karşılaştırırız. Karakteristik $0$'da bu şunu verir (@fig:tspc-power-series):
$$ T(y) = 1 - \frac{u^2}{2} - \frac{u^4}{8} - \frac{u^6}{16} - \dots . $$
Her adımda yalnızca $2$'ye böleriz. Demek ki formül $2$ dışındaki her karakteristikte geçerlidir. Karakteristik $2$'de denklem $(x + y + 1)^2 = 0$'dır ve “çember” bir doğrudur.
:::

::: figure fig:tspc-power-series {fig=g7-tspc-power-series width=0.62}
$(0, 1)$'in yakınında $x^2 + y^2 = 1$ çemberi ve $y$'nin $x$ parametresine göre serisinin ilk kısmi toplamları. $\mathbb{R}$ ve $\mathbb{C}$ üzerinde bunlar $\lvert x \rvert < 1$ için yakınsar. @eq:tspc-taylor kongrüansları limit gerektirmez.
:::

A7, @exr:rlr-completion gereğince $k[[U_1, \dots, U_r]]$ halkası $\mathcal{O}_{X,p}$'nin tamlamasıdır. Demek ki boyutu $r$ olan varyetelerin bütün pürüzsüz noktalarının tamlanmış yerel halkası aynıdır.

## Transversal kesişimler

::: definition def:tspc-transversal (Transversal kesişim)
$X$ ve $Y$, $\mathbb{A}^n$'nin ya da $\mathbb{P}^n$'nin açık alt kümelerinin kapalı alt kümeleri ve $p \in X \cap Y$ olsun. $p$ hem $X$'in hem $Y$'nin pürüzsüz bir noktasıysa ve $T_pX + T_pY$, $T_p\mathbb{A}^n$ ya da $T_p\mathbb{P}^n$ teğet uzayının tamamıysa $X$ ve $Y$ varyeteleri $p$'de *transversal* kesişir. Her ortak noktada transversal olan bir kesişime **varyetelerin transversal kesişimi** (transversal intersection of varieties) denir.
:::

::: lean def:tspc-transversal
:::

::: proposition prop:tspc-transversal (Transversal kesişimler pürüzsüzdür) {lean="none: Mathlib has no dimension of a variety at a point that would bound the tangent space of an intersection from below"}
$r = \dim_p X$ ve $s = \dim_p Y$ olmak üzere $X$ ve $Y$, $p$'de transversal kesişsin. O zaman $p$, $X \cap Y$'nin pürüzsüz bir noktasıdır, $\dim_p(X \cap Y) = r + s - n$ ve $T_p(X \cap Y) = T_pX \cap T_pY$ olur.
:::

::: proof
Soru yereldir, dolayısıyla $p \in \mathbb{A}^n$ olsun. $X \cap Y$ hem $X$'in hem $Y$'nin içinde olduğundan $T_p(X \cap Y) \subseteq T_pX \cap T_pY$ olur. Doğrusal cebirin boyut formülü $\dim(T_pX \cap T_pY) = r + s - n$ verir. @prop:tspc-one-component gereğince $X$'in $p$'den geçen yalnızca bir bileşeni vardır ve boyutu $r$'dir. Aynısı $Y$ ve $s$ için geçerlidir. $X$ ve $Y$'nin yerine bu iki bileşenin kapanışlarını koyarız; bu, onları $p$'nin yakınında değiştirmez. @thm:vdim-intersection gereğince $X \cap Y$'nin $p$'den geçen her bileşeninin boyutu en az $r + s - n$'dir. @eq:tspc-dim-bound ile birlikte şunu elde ederiz:
$$ r + s - n \le \dim_p(X \cap Y) \le \dim T_p(X \cap Y) \le \dim(T_pX \cap T_pY) = r + s - n . $$
Demek ki bütün bu sayılar eşittir.
:::

İspat $I(X \cap Y)$ idealinin üreteçlerini gerektirmez.

Koşul yeterlidir, ama gerekli değildir. $y = x^2$ parabolü ile $y = 0$ doğrusu tek bir noktada kesişir ve bu nokta, boyutu $0 = 1 + 1 - 2$ olan pürüzsüz bir varyetedir. Ama iki teğet doğru eşittir, dolayısıyla transversal kesişmezler. Bölüm 7'de böyle bir nokta iki kez sayılır.

::: check chk:tspc-parameters
1. $\operatorname{char} k \ne 2$ ise $x - p_1$, $x^2 + y^2 = 1$ çemberinin hangi $p$ noktalarında bir yerel parametredir?
2. Orijinde $y = x + y^3$ kübiği üzerinde $u = x$ olsun. $y$'nin serisini $5$. dereceye kadar bulun.
3. $\mathbb{A}^3$ içindeki iki pürüzsüz yüzey $p$'de transversal kesişir. Kesişimin $p$'deki boyutu ve teğet uzayı nedir?
:::
