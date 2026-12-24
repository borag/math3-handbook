---
title: İki kritik noktalı bir fonksiyon
source: content/G9-differential-topology/10-exotic-spheres/03-exot-reeb.md
source_hash: "9f5c2567"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$h + j = 1$ koşulunu sağlayan $M_{h,j}$, boyutu $7$ olan bir homotopi küresidir. O hâlde @thm:hcob-poincare, onun $S^7$'ye homeomorf olduğunu söyler. O ispat, önceki bölümün bütün gücünü gerektirir. Milnor'ın ispatı daha kısadır ve daha fazlasını gösterir: Milnor bir fonksiyon yazdı.

## Fonksiyon

$S^7 \subset \mathbb{H}^2$ üzerinde iyi bir Morse fonksiyonu, bir koordinatın gerçek kısmıdır: $(a, b) \mapsto \operatorname{Re}(b)$. @ex:exot-hopf içindeki koordinatlarda bu fonksiyon $\operatorname{Re}(v)/\sqrt{1 + |u|^2}$ olur. Aynı formülü $h + j = 1$ koşulunu sağlayan bütün $M_{h,j}$ üzerinde kullanırız:
$$ f(u, v) = \frac{\operatorname{Re}(v)}{\sqrt{1 + |u|^2}} . $$ {#eq:exot-function}
Bu formül birinci haritada yaşar. Soru, $f$'nin $u' = 0$ üzerindeki life genişleyip genişlemediği ve orada ne yaptığıdır. $(u', v')$ koordinatlarında cevabı görmek zordur, çünkü $\operatorname{Re}(v)$; $u'$'ye, $v'$'ye ve $u'$'nün kuvvetlerine bağlıdır. Doğru adım, $u'$ yerine şunu koymaktır:
$$ u'' = u'(v')^{-1} . $$ {#eq:exot-second-coordinate}
$(u', v') \mapsto (u'', v')$ dönüşümü $\mathbb{H} \times S^3$'ün bir difeomorfizmasıdır ve tersi $(u'', v') \mapsto (u''v', v')$ dönüşümüdür. O hâlde $(u'', v')$, ikinci yarı üzerinde koordinatlardır.

::: theorem thm:exot-topological-sphere (Milnor demetleri topolojik kürelerdir) {lean="none: Mathlib has no theorem of Reeb and no bundles over the 4-sphere"}
$h + j = \pm 1$ olsun. O zaman $M_{h,j}$ üzerinde tam olarak iki kritik noktası olan bir Morse fonksiyonu vardır ve $M_{h,j}$, $S^7$'ye homeomorftur.
:::

::: proof
@exr:exot-mirror-bundle gereğince $M_{h,j}$ ve $M_{-h,-j}$ manifoldları difeomorftur. O hâlde $h + j = 1$ olsun.

*İkinci harita.* $u \neq 0$ olsun. @eq:exot-gluing gereğince $v' = u^hvu^{1-h}/|u|$ olur, dolayısıyla $(v')^{-1} = |u|\, u^{h-1}v^{-1}u^{-h}$. $u' = u/|u|^2$ ile şunu elde ederiz:
$$ u'' = \frac{u}{|u|^2} \cdot |u| \, u^{h-1}v^{-1}u^{-h} = \frac{u^h v^{-1} u^{-h}}{|u|} . $$ {#eq:exot-overlap}
Burada $h + j = 1$ gerekliydi: soldaki kuvvet $h$, sağdaki kuvvet $-h$'dir, dolayısıyla bu bir eşlemedir. Gerçek kısım bir eşleme altında değişmez ve $\operatorname{Re}(v^{-1}) = \operatorname{Re}(\bar{v}) = \operatorname{Re}(v)$ olur. O hâlde şunlar geçerlidir:
$$ \operatorname{Re}(u'') = \frac{\operatorname{Re}(v)}{|u|} , \qquad |u''| = \frac{1}{|u|} , \qquad \frac{\operatorname{Re}(u'')}{\sqrt{1 + |u''|^2}} = \frac{\operatorname{Re}(v)}{\sqrt{|u|^2 + 1}} = f . $$ {#eq:exot-function-second}
Son eşitliğin sol tarafı bütün $(u'', v')$ için pürüzsüzdür. O hâlde $f$, $M_{h,j}$ üzerinde pürüzsüz bir fonksiyondur.

*İkinci haritada kritik nokta yoktur.* $v'$'yü ve $u''$'nün sanal kısmını sabit tutalım, $u''$'nün gerçek kısmı $t$ ise değişsin. $c^2 = 1 + |\operatorname{Im} u''|^2$ ile şunu elde ederiz:
$$ \frac{\partial}{\partial t} \, \frac{t}{\sqrt{c^2 + t^2}} = \frac{c^2}{(c^2 + t^2)^{3/2}} > 0 . $$ {#eq:exot-no-critical}
O hâlde bu haritanın her noktasında $df \neq 0$ olur.

*Birinci haritadaki kritik noktalar.* $u$'yu sabit tutalım. O zaman $f$, $S^3$ üzerinde $\operatorname{Re}(v)$'nin pozitif bir katıdır. Yalnızca $v = 1$ ve $v = -1$ kritik noktaları vardır. Sabit $v = \pm 1$ için $\pm (1 + |u|^2)^{-1/2}$ fonksiyonunun yalnızca $u = 0$ kritik noktası vardır. O hâlde $df = 0$ eşitliği yalnızca $(0, 1)$ ve $(0, -1)$ noktalarında sağlanır.

*Bunlar yozlaşmamıştır.* $(0, 1)$ yakınında, $w$ küçük bir sanal kuaterniyon olmak üzere $v = \sqrt{1 - |w|^2} + w$ olsun. O zaman $(u, w) \in \mathbb{R}^4 \times \mathbb{R}^3$ koordinatlardır ve şu geçerlidir:
$$ f = \sqrt{\frac{1 - |w|^2}{1 + |u|^2}} = 1 - \tfrac12 |w|^2 - \tfrac12 |u|^2 + \text{terimler, mertebe en az } 4 . $$ {#eq:exot-hessian}
O hâlde $(0, 1)$ yozlaşmamıştır ve indeksi $7$'dir. Aynı şekilde $(0, -1)$ yakınında $f = -1 + \frac12|w|^2 + \frac12|u|^2 + \dots$ olur ve indeks $0$'dır.

Şimdi @thm:mrse-reeb, $M_{h,j}$'nin $S^7$'ye homeomorf olduğunu söyler.
:::

@fig:exot-levels, $f$ için iki formülü gösterir. Birinci haritada seviyeler iki kritik noktanın çevresinde kapanır. İkinci haritada $f$'nin kritik noktası yoktur ve $f$, $u'' = 0$ lifinin tamamında $0$'dır.

::: figure fig:exot-levels {fig=g9-exot-levels width=1.0}
$f$'nin her iki haritadaki $0, \pm 0.2, \pm 0.4, \pm 0.6, \pm 0.8$ seviyeleri. (a) Birinci haritada $f$ yalnızca $|u|$'ya ve $\operatorname{Re}(v)$'ye bağlıdır. İki kritik nokta $u = 0$ ve $v = \pm 1$'de bulunur. (b) İkinci haritada $f$ yalnızca $u''$'nün gerçek kısmına ve sanal kısmının normuna bağlıdır ve her yerde sağa doğru artar.
:::

## Fonksiyonun görmediği şey

@eq:exot-function formülüne yeniden bakın. $h$ ve $j$ sayıları onda geçmez, @eq:exot-function-second formülünde de geçmez. Bu sayılar iki haritanın yapıştırılmasında gizlidir. O hâlde bütün tek $k$ için $f$ fonksiyonunun seviyeleri aynı, kritik noktaları aynı ve Hesse formları aynıdır.

::: example ex:exot-two-discs (Fark nerede)
$M_{h,j}$'yi $f = 0$ seviyesi boyunca kesin. @thm:mrse-regular-interval ve Morse lemması gereğince her iki parça, $f \leq 0$ ve $f \geq 0$, $D^7$'ye difeomorftur. Seviyenin kendisi bir 6-küredir. O hâlde $M_{h,j}$, iki standart diskten ve $S^6$'nın bir yapıştırma difeomorfizması olan $\varphi_{h}$'den oluşur. $h = 0$ ve $h = 1$ için $S^7$'yi elde ederiz. $h$'nin diğer değerleri için bilginin tamamını $\varphi_h$ dönüşümü içerir. $M_{h,j}$ egzotik ise $\varphi_h$, $D^7$'nin bir difeomorfizmasına genişlemez. @prop:exot-twisted içinde bunu ve karşıtını ispatlarız.
:::

O hâlde $h + j = 1$ koşulunu sağlayan bütün $M_{h,j}$ birbirine homeomorftur. Eksik olan, $k$'yi gören bir sayıdır.

::: check chk:exot-reeb
1. $h + j = 1$ ve $u = 2$, $v = \mathbf{i}$ olsun. $u'$, $v'$, $u''$ değerlerini ve $f$ için her iki formülü hesaplayın.
2. @eq:exot-function formülünü $h + j = 2$ için neden kullanamayız? İkinci haritada ne bozulur?
3. $f$'nin hangi seviyesi, birinci haritanın $\operatorname{Re}(v) = 0$ kümesinin tamamını içerir?
:::
