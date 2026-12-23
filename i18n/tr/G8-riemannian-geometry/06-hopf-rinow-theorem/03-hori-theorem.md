---
title: "Teorem"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/03-hori-theorem.md
source_hash: "3f889d1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $M$ bağlantılı bir Riemann manifoldudur, dolayısıyla @def:tlie-riemannian-distance içindeki $d$ uzaklığı tanımlıdır. $p$'den $q$'ya bir en kısa eğri arıyoruz. Önce onun hangi yönde başladığını buluyoruz.

::: lemma lem:hori-small-sphere (q'ya doğru ilk adım)
$p \ne q$, bağlantılı $M$ manifoldunun noktaları olsun. $0 < \delta < d(p, q)$ o kadar küçük olsun ki $\exp_p$, yarıçapı $\delta$'dan büyük olan bir açık yuvarı bir normal yuvar üzerine difeomorf olarak götürsün. O zaman şu koşulları sağlayan bir $p'$ noktası vardır:
$$ d(p, p') = \delta \qquad \text{ve} \qquad d(p', q) = d(p, q) - \delta . $$ {#eq:hori-first-step}
:::

::: proof
$S = \{\exp_p v : |v| = \delta\}$ olsun. @thm:rgeo-locally-shortest gereğince $S$, $p$'ye uzaklığı $\delta$ olan bütün noktaların kümesidir. $S$ kompakttır ve $x \mapsto d(x, q)$ süreklidir. $p'$, $S$'nin bu fonksiyonun en küçük olduğu bir noktası olsun.

$c$, $p$'den $q$'ya giden bir eğri olsun. $d(p, c(t))$ fonksiyonu süreklidir ve $0$'dan $d(p, q) > \delta$'ya gider. Dolayısıyla $c$, $S$ ile bir $x$ noktasında karşılaşır. $c$'nin $x$'ten önceki parçasının uzunluğu en az $\delta$, $x$'ten sonraki parçasının uzunluğu en az $d(x, q) \ge d(p', q)$'dur. Bütün $c$'ler üzerinden infimum $d(p, q) \ge \delta + d(p', q)$ verir. Üçgen eşitsizliği, karşı yöndeki eşitsizliktir.
:::

@fig:hori-proof (a) $p'$ noktasını gösteriyor. Teoremin ispatı, $p$'den çıkıp $p'$'den geçen jeodeziği izler.

::: figure fig:hori-proof {fig=g8-hori-proof width=1.0}
@thm:hori-hopf-rinow teoreminin ispatı. (a) $p$ çevresindeki küçük kürenin $q$'ya en yakın $p'$ noktası ve ondan geçen $\gamma$ jeodeziği. (b) $x = \gamma(s)$'deki adım. $x$ çevresindeki küçük kürenin en yakın $x'$ noktası $\gamma$ üzerinde olmasaydı, $p$'den $x$ üzerinden $x'$'ye giden en kısa yolun bir köşesi olurdu.
:::

::: theorem thm:hori-hopf-rinow (Hopf ve Rinow)
$M$, uzaklığı $d$ olan bağlantılı bir Riemann manifoldu olsun.

1. $p \in M$, $\exp_p$'nin $T_pM$'nin tamamı üzerinde tanımlı olduğu bir nokta olsun. O zaman her $q \in M$ için $p$'den $q$'ya giden, uzunluğu $d(p, q)$ olan bir jeodezik vardır.
2. Aşağıdakiler denktir.
   - (a) $\exp_p$'nin $T_pM$'nin tamamı üzerinde tanımlı olduğu bir $p \in M$ noktası vardır.
   - (b) $M$'nin her kapalı ve sınırlı alt kümesi kompakttır.
   - (c) $M$, $d$ ile bir tam metrik uzaydır.
   - (d) $M$ jeodezik olarak tamdır.
:::

Bu, **Hopf-Rinow teoremi**dir (Hopf-Rinow theorem). (a)-(d) sağlanıyorsa 1\. madde her $p$ noktası için geçerlidir. Demek ki tam ve bağlantılı bir manifold üzerinde herhangi iki noktayı bir en kısa jeodezik birleştirir.

::: proof
*1 için plan: $p'$ yönünde yola çıkın ve her $t$ anında $q$'ya uzaklığın $t$ kadar azalmış olduğunu gösterin.*

$q \ne p$ ve $r = d(p, q)$ olsun. $\delta < r$'yi ve $p'$'yü @lem:hori-small-sphere lemmasından alın. O zaman $|v| = 1$ ile $p' = \exp_p(\delta v)$'dir. $\gamma(t) = \exp_p(tv)$ jeodeziği varsayım gereğince bütün $t \ge 0$ için tanımlıdır. Şöyle olsun:
$$ A = \{ t \in [\delta, r] : d(\gamma(t), q) = r - t \} . $$ {#eq:hori-good-times}
$r \in A$ olduğunu gösteriyoruz. O zaman $d(\gamma(r), q) = 0$'dır ve $[0, r]$ üzerinde $\gamma$, $p$'den $q$'ya giden, uzunluğu $r$ olan bir jeodeziktir.

$A$ kümesi @eq:hori-first-step gereğince $\delta$'yı içerir, dolayısıyla boş değildir. Kapalıdır, çünkü denklemin iki tarafı da $t$'ye göre süreklidir. $s$ en büyük elemanı olsun ve $s < r$ olduğunu varsayalım. $x = \gamma(s)$ koyun. O zaman $d(x, q) = r - s > 0$'dır.

*$x$'teki adım.* @lem:hori-small-sphere lemmasını $x$ ve $q$'ya uyguluyoruz. Lemma, $\delta' < r - s$ olan bir $\delta' > 0$ ve $d(x, x') = \delta'$ ve $d(x', q) = r - s - \delta'$ olan bir $x'$ noktası verir. Üçgen eşitsizliği şunu verir:
$$ d(p, x') \ge d(p, q) - d(x', q) = s + \delta' . $$ {#eq:hori-no-corner}
$c$, önce $p$'den $x$'e $\gamma$'yı, sonra $x$'ten $x'$'ye birim hızlı radyal jeodeziği izleyen eğri olsun. Parçalı pürüzsüzdür, birim hızlıdır ve uzunluğu $s + \delta'$'dür. @eq:hori-no-corner gereğince $p$'den $x'$'ye bir en kısa eğridir. Dolayısıyla @cor:rgeo-shortest-is-geodesic gereğince bir jeodeziktir ve $x$'te köşesi yoktur. $\gamma$ gibi başlar, dolayısıyla $[0, s + \delta']$ üzerinde $c = \gamma$'dır ve $x' = \gamma(s + \delta')$'dür. Demek ki $d(\gamma(s + \delta'), q) = r - (s + \delta')$ ve $s + \delta' \in A$'dır. Bu, $s$'nin seçimiyle çelişir. Dolayısıyla $s = r$'dir ve 1 ispatlanmıştır.

*(a), (b)'yi gerektirir.* $K$ kapalı ve sınırlı olsun ve her $x \in K$ için $d(p, x) \le R$ olsun. 1 gereğince her $x \in K$, $|v| = d(p, x) \le R$ ile $\exp_p v$'dir. Dolayısıyla $K$, $\exp_p(\{|v| \le R\})$'nin kapalı bir alt kümesidir. Bu küme, kompakt bir kümenin sürekli görüntüsü olarak kompakttır. Demek ki $K$ kompakttır.

*(b), (c)'yi gerektirir.* Bir Cauchy dizisi sınırlıdır. Kapanışı kapalı ve sınırlıdır, dolayısıyla (b) gereğince kompakttır. Demek ki dizinin, limiti olan bir alt dizisi vardır ve böyle bir alt dizisi olan bir Cauchy dizisi yakınsar.

*(c), (d)'yi gerektirir.* $\gamma$, en büyük aralığı üzerinde birim hızlı bir jeodezik olsun ve $b$ aralığın sağ ucu olsun. $b < \infty$ olduğunu varsayalım ve $t_k < b$ ile $t_k \to b$ olsun. O zaman $d(\gamma(t_k), \gamma(t_l)) \le |t_k - t_l|$'dir, dolayısıyla $(\gamma(t_k))$ bir Cauchy dizisidir. (c) gereğince bir $x$ limiti vardır. $W \ni x$'i ve $\varepsilon$'u @lem:rgeo-uniformly-normal lemmasından alın. Büyük $k$ için $y = \gamma(t_k) \in W$ ve $b - t_k < \varepsilon$'dur. $\exp_y$, $T_yM$'deki $\varepsilon$ yarıçaplı yuvar üzerinde tanımlı olduğundan $\gamma$ jeodeziği en az $t_k + \varepsilon > b$ anına kadar sürer. Bu, $b$'nin seçimiyle çelişir. Sol uç için $\gamma(-t)$'yi kullanın. Başka hızlı bir jeodezik, parametrenin bir değişimidir ve sabit jeodezikler bütün zamanlar için tanımlıdır.

*(d), (a)'yı gerektirir.* $M$ boş olmadığından bu açıktır.
:::

1'in ispatı yalnızca $p$'den çıkan jeodezikleri kullanır, $d$'nin tamlığını kullanmaz. Yüzeyler için teorem, G3'ün ispatsız ifade ettiği @thm:ccs-hopf-rinow teoremidir.

## Yuvarlar

$r > 0$ için açık yuvar $B_r(p) = \{x : d(p, x) < r\}$, kapalı yuvar $\bar{B}_r(p) = \{x : d(p, x) \le r\}$'dir. Genel bir metrik uzayda $\bar{B}_r(p)$, $B_r(p)$'nin kapanışından büyük olabilir. Bağlantılı $M$ manifoldu üzerinde ikisi eşittir. $d(p, x) = r$ ve $0 < \varepsilon < r$ olsun. $p$'den $x$'e giden, uzunluğu $r + \varepsilon$'dan küçük olan bir eğrinin $d(p, y) = r - \varepsilon$ olan bir $y$ noktası vardır. Eğrinin geri kalanı $2\varepsilon$'dan kısadır, dolayısıyla $d(x, y) < 2\varepsilon$ ve $y \in B_r(p)$'dir.

\(b) koşulu ancak ve ancak bütün kapalı yuvarlar kompaktsa sağlanır. $M$ tam değilse küçük kapalı yuvarlar yine kompakttır, ama bazı büyük olanlar kompakt değildir (@fig:hori-balls).

::: figure fig:hori-balls {fig=g8-hori-balls width=1.0}
$p$ çevresinde $0.5$, $1$ ve $1.5$ yarıçaplı kapalı yuvarlar. (a) Düzlemde her kapalı yuvar kompakttır. (b) $p$'ye $1$ uzaklığındaki bir $o$ noktası çıkarılmış düzlemde $0.5$ yarıçaplı yuvar kompakttır. Büyük olan ikisi kompakt değildir, çünkü $o$ eksiktir. $p$'den çıkan hiçbir en kısa eğri, kesikli doğru üzerindeki noktalara ulaşmaz.
:::

::: pitfall pit:hori-converse (Teoremin söylemediği)
Bir en kısa jeodezik biricik olmak zorunda değildir: $S^2$'nin iki antipodal noktası arasında sonsuz sayıda vardır. Bütün zamanlar için tanımlı bir jeodezik uzun süre en kısa olmak zorunda değildir. 1\. maddenin karşıtı açık disk için geçersizdir.
:::

::: check chk:hori-theorem
1. 1\. maddenin ispatı, $\gamma$'nın $r$ anına kadar sürdüğünü nerede kullanır?
2. Delinmiş düzlemde $p = (-1, 0)$ ve $q = (1, 0)$ alın. $\gamma(t) = (-1 + t, 0)$ için hangi $t \ge 0$ zamanları $d(\gamma(t), q) = 2 - t$ eşitliğini sağlar?
3. İki bileşeni olan tam bir manifold, 1\. madde için bir karşı örnek midir?
:::
