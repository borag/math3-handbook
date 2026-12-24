---
title: Alıştırmalar
source: content/G17-geometric-group-theory/10-mapping-class-groups/exercises.md
source_hash: "f5be3266"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mcgs-slopes {level=1}
Simit üzerinde $\frac12, \frac34$ eğimleri için, $\frac25, -\frac13$ eğimleri için ve $\frac58, \frac35$ eğimleri için geometrik kesişim sayılarını hesaplayın.
:::

::: exercise exr:mcgs-diagonal-twist {level=1}
$c$, simit üzerinde eğimi $\frac11$ olan eğri olsun. $T_c$'nin matrisini @eq:mcgs-transvection ile hesaplayın, sonra $c = T_a(b)$ eşitliğinden yola çıkarak @eq:mcgs-conjugation ile yeniden hesaplayın.
:::

::: exercise exr:mcgs-finite-order {level=1}
$\begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$, $\begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ ve $\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$ matrislerinden hangilerinin mertebesi sonludur ve bu mertebe kaçtır?
:::

::: exercise exr:mcgs-regions {level=1}
$S_2$ üzerinde sıkı iki eğri $n \geq 1$ kez kesişiyor ve yüzeyi disklere ayırıyor. Kaç disk vardır? Her diskin kenar sayısının çift ve en az $4$ olduğunu ve $n \geq 3$ olduğunu gösterin. $n = 4$ için hepsinin birlikte kaç kenarı vardır?
:::

::: exercise exr:mcgs-conjugation {level=2}
$f \colon S \to S$ yönlendirmeyi ters çeviren bir homeomorfizma olsun. $fT_af^{-1} = T_{f(a)}^{-1}$ olduğunu gösterin. Simidin, bunu matrislerle kontrol edebileceğiniz bir yansımasını bulun.
:::

::: exercise exr:mcgs-conjugate-twists {level=2}
$i(a, b) = 1$ olsun. $T_a$ ile $T_b$'nin eşlenik olduğunu @prop:mcgs-change kullanmadan gösterin. Buradan @lem:mcgs-connected ile, $g \geq 1$ için ayırmayan eğriler etrafındaki bütün burguların $\operatorname{Mod}(S_g)$ içinde eşlenik olduğu sonucunu çıkarın.
:::

::: exercise exr:mcgs-orders {level=2}
$\mathrm{SL}(2, \mathbb{Z})$ grubunun elemanlarının sonlu mertebelerinin $1, 2, 3, 4$ ve $6$ olduğunu gösterin. Her mertebeden bir elemanı $T_a$ ile $T_b$'nin bir çarpımı olarak yazın.
:::

::: exercise exr:mcgs-pants {level=2}
Bir pantolon $R$, iki delikli bir disktir. $\operatorname{Mod}(R) \cong \mathbb{Z}^3$ olduğunu ve bu grubun üç sınır çemberi $d_0, d_1, d_2$ etrafındaki burgularla üretildiğini gösterin. *İpucu:* $R$ içinde $d_0$'dan $d_1$'e giden gömülü bir yayın, uçlarının çemberler boyunca kaydığı izotopiler farkıyla biricik olduğunu kullanabilirsiniz.
:::

::: exercise exr:mcgs-free {level=3}
$a, b$, $n = i(a, b) \geq 2$ olan eğriler olsun. $T_a$ ile $T_b$'nin bir serbest grubun tabanı olduğunu pinpon yöntemiyle gösterin. *İpucu:* $i(c, a) > i(c, b)$ olan $c$ eğrilerinin izotopi sınıflarını ve $i(c, a) < i(c, b)$ olanların izotopi sınıflarını kullanın.
:::

::: exercise exr:mcgs-centre {level=3}
$g \geq 3$ için $\operatorname{Mod}(S_g)$ grubunun merkezinin aşikâr olduğunu gösterin. $S_g$'yi pantolonlara ayıran ayrık eğrilerden oluşan bir kümeyi ve @exr:mcgs-pants alıştırmasını kullanın.
:::

::: exercise exr:mcgs-braids {level=3}
$D$, içinde $n$ işaretli noktadan oluşan $P$ bulunan birim disk olsun; noktalar diskin iç bölgesindedir (bu iç bölge bir açık disktir, yani bir düzlemdir). $\operatorname{Mod}(D)$ grubunun, @prop:covr-braids içindeki $B_n = \pi_1(\operatorname{UConf}_n(\operatorname{int} D), P)$ örgü grubuna izomorf olduğunu gösterin. Şu olguyu kullanabilirsiniz: $n$ noktalı kümelerin bir $P_t$ ilmeği için, $D$'nin sınırı sabit tutan öyle $h_t$ homeomorfizmaları vardır ki $h_0 = \mathrm{id}$ ve $h_t(P) = P_t$ olur. İlmeklerin sürekli bir ailesi için bunlar sürekli biçimde seçilebilir.
:::

::: exercise exr:mcgs-humphries {level=4 source=humphries1979}
$g \geq 3$ olsun. Lickorish teoremini ispatsız kabul edin: $a_1, \dots, a_g$, $b_1, \dots, b_g$, $c_1, \dots, c_{g-1}$ etrafındaki burgular $\operatorname{Mod}(S_g)$ grubunu üretir; burada $a_i, b_i$ eğrileri @fig:mcgs-curves içindeki gibi, $c_i$ eğrileri @fig:mcgs-chain içindeki gibidir. $b_i, c_i, b_{i+1}$ eğrileri birlikte bir pantolonu sınırlar. Bütün $a_i$'ler, bütün $c_i$'ler, $b_1$ ve $b_2$ etrafındaki burguların yeterli olduğunu gösterin. *İpucu:* $a_i, c_i, a_{i+1}, b_{i+1}, c_{i+1}, a_{i+2}$ etrafındaki burguların $h(b_i) = b_{i+2}$ olan bir $h$ çarpımını bulun.
:::

::: exercise exr:mcgs-growth {level=2 compute=true}
Bir işaretli noktası olan simit üzerindeki $a$ eğrisiyle başlayın. $1000$ kez, her seferinde $T_a, T_a^{-1}, T_b, T_b^{-1}$ dönüşümlerinden rastgele seçilen birini uygulayın. Eğrinin $\mathbb{Z}^2$ içindeki sınıfını izleyin ve her $100$ adımdan sonra $i(\cdot, a)$ sayısının basamak sayısını yazdırın. Büyüme üstel midir?
:::

::: exercise exr:mcgs-lean {level=2 lean=true}
@eq:mcgs-torus-twists içindeki $T_a$ ve $T_b$ matrisleri için $\mathbb{Z}$ üzerinde örgü bağıntısını ve $(T_aT_b)^6 = 1$ eşitliğini Lean'de ifade edin ve ispatlayın.
:::
