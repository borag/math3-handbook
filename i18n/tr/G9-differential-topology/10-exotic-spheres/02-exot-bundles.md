---
title: 4-küre üzerindeki demetler
source: content/G9-differential-topology/10-exotic-spheres/02-exot-bundles.md
source_hash: "29cbd48a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{(e^{i\theta}z_1, e^{i\theta}z_2)\}$ biçimindeki büyük çemberler $S^3$'ü doldurur ve bu çemberlerin uzayı $S^2$'dir. Bu, $S^3 \to S^2$ Hopf dönüşümüdür. Karmaşık sayıların yerine kuaterniyonları koyunca, lifleri 3-küreler olan bir $S^7 \to S^4$ dönüşümü elde ederiz. Milnor'un manifoldları, aynı life ve aynı tabana sahip başka demetlerdir.

## Yapıştırma dönüşümleri olarak kuaterniyonlar

@eq:lgp-hamilton ile verilen kuaterniyonlar için $\mathbb{H}$, [[unit-quaternion-group|birim kuaterniyonlar]] grubu için $S^3$, $x$'in eşleniği için $\bar{x}$ yazarız. Çarpım birleşmelidir ve değişmeli değildir; ayrıca $|xy| = |x||y|$ olur. $x \neq 0$ için ters $x^{-1} = \bar{x}/|x|^2$'dir. Gerçek kısım $\operatorname{Re}(xy) = \operatorname{Re}(yx)$ eşitliğini sağlar. Bu yüzden $\operatorname{Re}(xyx^{-1}) = \operatorname{Re}(y)$ olur.

$S^4$ küresi, $u$ ve $u'$ koordinatlarıyla, $\mathbb{H} = \mathbb{R}^4$'ün iki kopyasından oluşur. $u \neq 0$ için bunlar $u' = u/|u|^2$ ile yapıştırılır. $h$ ve $j$ tam sayıları için şöyle olsun:
$$ (u, v) \sim (u', v') = \left( \frac{u}{|u|^2} , \ \frac{u^h v u^j}{|u|^{h+j}} \right) \qquad (u \neq 0) . $$ {#eq:exot-gluing}
$u$'nun kuvvetleri $v$'nin her iki yanında durur. Bütün örneklerin kaynağı budur: sıra önemlidir.

::: definition def:exot-milnor-bundle (Milnor küre demetleri) {lean="none: Mathlib has fibre bundles from cocycles but not these bundles over the 4-sphere"}
$h$ ve $j$ tam sayılar olsun. $\mathbb{H} \times \mathbb{H}$'nin iki kopyasını @eq:exot-gluing ile yapıştırın. Sonuç, rankı $4$ olan bir $E_{h,j} \to S^4$ vektör demetidir. Bunun *disk demeti* $W_{h,j}$, $|v| \leq 1$ olan bütün vektörlerin kümesidir. Şu sınır
$$ M_{h,j} = \partial W_{h,j} = \{ |v| = 1 \} $$ {#eq:exot-milnor-manifold}
$h$ ve $j$ sayılı **Milnor küre demeti** (Milnor's sphere bundle) olarak adlandırılır.
:::

Dört şeyi kontrol etmemiz gerekir.

*Bu bir vektör demetidir.* $u \neq 0$ için $v \mapsto u^hvu^j/|u|^{h+j}$ dönüşümü doğrusaldır, tersinirdir ve $u$'ya pürüzsüz biçimde bağlıdır. Yalnızca iki harita vardır, bu yüzden koçevrim koşulu boştur ve @thm:vbd-cocycle demeti verir. Özel olarak $E_{h,j}$ bir Hausdorff uzayıdır.

*Norm iyi tanımlıdır.* $|v'| = |v|$ olduğundan $|v|^2$ fonksiyonu $E_{h,j}$ üzerinde pürüzsüzdür. $1$ sayısı bir regüler değerdir. Bu yüzden $W_{h,j}$, sınırı $M_{h,j}$ olan bir 8-manifolddur.

*Kompakttır.* $W_{h,j}$, $|u| \leq 1$ ve $|u'| \leq 1$ ile verilen iki kompakt kümenin birleşimidir.

*Yönlendirilebilirdir.* $a$ ve $b$ birim kuaterniyonları için $\mathbb{R}^4$'ün $v \mapsto avb$ dönüşümünün determinantı $\pm 1$'dir. Bu işaret, bağlantılı $S^3 \times S^3$ uzayı üzerinde sürekli bir fonksiyondur ve $a = b = 1$ için $1$'dir. Bu yüzden liflerin her iki haritada aynı olan bir yönlendirmesi vardır. $S^4$ tabanı yönlendirilebilirdir, $E_{h,j}$ manifoldu da öyledir.

@fig:exot-bundle, $M_{h,j}$'nin iki yarısını gösteriyor. $h + j = 0$ için bu manifoldla Kısım 6.7'de karşılaştık. Bu bölümde önemli durum $h + j = 1$'dir.

::: figure fig:exot-bundle {fig=g9-exot-bundle width=1.0}
İki $D^4 \times S^3$ parçasından oluşan $M_{h,j}$ manifoldu. Her $D^4$ diski $S^4$'ün bir yarısıdır. Ortak sınırın $u$ noktası üzerinde, birinci yarının lifi ikinci yarının lifine $v \mapsto u^hvu^j$ ile yapıştırılır. Resimde tabanın ve lifin her ikisinin boyutu, $4$ ve $3$ yerine $1$'dir.
:::

*Yönlendirmeler.* Şimdilik $M_{h,j}$'nin bir yönlendirmesini sabitlemiyoruz. $M$, yönlendirilmiş bir $W$ manifoldunun sınırıysa $M$ sınır yönlendirmesini taşır ve $-W$'nin sınırı $-M$'dir. @sec:exot-invariant kısmında $W_{h,j}$'nin yönlendirmesini imzasına göre seçeriz.

## Hopf'un adını taşıyan örnek

::: example ex:exot-hopf ($M_{1,0}$, $S^7$'dir)
$S^7$, $|a|^2 + |b|^2 = 1$ olan bütün $(a, b) \in \mathbb{H}^2$ ikililerinin kümesi olsun. $b \neq 0$ olan yerde $u = ab^{-1}$ ve $v = b/|b|$ olsun. $a \neq 0$ olan yerde $u' = \overline{ba^{-1}}$ ve $v' = a/|a|$ olsun. Her ikisi de $0$'dan farklıysa $u^{-1} = ba^{-1}$ olur. Buradan şunu buluruz:
$$ u' = \overline{u^{-1}} = \frac{u}{|u|^2} , \qquad v' = \frac{a}{|a|} = \frac{ab^{-1}}{|ab^{-1}|} \cdot \frac{b}{|b|} = \frac{uv}{|u|} . $$
Bu, $h = 1$ ve $j = 0$ için @eq:exot-gluing eşitliğidir. Böylece bir $S^7 \to M_{1,0}$ dönüşümümüz olur. Bu bir difeomorfizmadır, çünkü her iki parçanın pürüzsüz bir tersi vardır:
$$ (u, v) \mapsto \frac{(uv, \, v)}{\sqrt{1 + |u|^2}} , \qquad (u', v') \mapsto \frac{(v', \, \overline{u'}v')}{\sqrt{1 + |u'|^2}} . $$ {#eq:exot-hopf-inverse}
$(a, b) \mapsto ab^{-1}$ ile verilen, $S^4 = \mathbb{H} \cup \{\infty\}$ üzerine izdüşüm, kuaterniyonların Hopf dönüşümüdür. İki noktanın görüntüsü ancak ve ancak bu noktalar sağdan bir çarpanla, yani $q \in S^3$ olmak üzere $(aq, bq)$ biçiminde, farklılaşıyorsa aynıdır. Bu yüzden her lif bir 3-küredir.

*Vektör demeti.* $\lambda \in \mathbb{H}$ olmak üzere bütün $(a\lambda, b\lambda)$ ikililerinin kümesi, $\mathbb{H}^2$'de bir kuaterniyonik doğrudur. Böyle her doğru, boyutu $4$ olan bir gerçek vektör uzayıdır ve $S^4$ bütün doğruların uzayıdır. Aynı formüller, $v = |(a, b)|\, b/|b|$ ve $v' = |(a, b)|\, a/|a|$ ile, $E_{1,0}$'ın totolojik demet olduğunu gösterir: bir nokta üzerindeki lif, doğrunun kendisidir.
:::

## Homoloji

$M_{h,j}$ manifoldlarından hangileri $S^7$'nin homolojisine sahiptir? Bunun için bir kuvvet dönüşümünün derecesine ihtiyacımız var.

::: lemma lem:exot-degree (Çarpımların dereceleri) {lean="none: Mathlib has no degree of maps between spheres"}
$f, g \colon S^3 \to S^3$ sürekli olsun ve $fg$, birim kuaterniyonların $u \mapsto f(u)g(u)$ çarpımı olsun. O zaman $\deg(fg) = \deg f + \deg g$ olur. Her $m$ tam sayısı için $u \mapsto u^m$ dönüşümünün derecesi $m$'dir.
:::

::: proof
@thm:cup-kunneth ve @thm:coh-uct gereğince $H_3(S^3 \times S^3)$ grubu $\mathbb{Z}^2$'dir. $S^3$ üzerine iki izdüşüm, $\mathrm{pr}_1$ ve $\mathrm{pr}_2$, bir sınıfın koordinatlarını verir. $\alpha$ ve $\beta$, $S^3 \times 1$ ve $1 \times S^3$'ün sınıfları olsun. O zaman $\alpha$'nın koordinatları $(1, 0)$, $\beta$'nın koordinatları $(0, 1)$'dir, bu yüzden bunlar bir tabandır. $(f, g) \colon S^3 \to S^3 \times S^3$ dönüşümü $[S^3]$'ü $\deg f \cdot \alpha + \deg g \cdot \beta$'ya gönderir. $S^3 \times S^3 \to S^3$ çarpma işlemi, $S^3 \times 1$ üzerinde ve $1 \times S^3$ üzerinde özdeşliktir. Bu yüzden $\alpha$ ve $\beta$'yı $[S^3]$'e gönderir. $fg$ çarpımı bu iki dönüşümün bileşkesidir ve bu, formülü ispatlar.

Özdeşliğin derecesi $1$'dir. Tümevarımla, $m \geq 1$ için $u^m$'nin derecesi $m$'dir. $m = 0$ için dönüşüm sabittir. Negatif üsler için $u^m \cdot u^{-m} = 1$ eşitliğini kullanın. Sağ tarafın derecesi $0$'dır, bu yüzden $u^{-m}$'nin derecesi $-m$'dir.
:::

::: proposition prop:exot-homology-sphere ($M_{h,j}$'nin homolojisi) {lean="none: Mathlib has no computation of the homology of a sphere bundle"}
$M_{h,j}$ kapalı, basit bağlantılı bir 7-manifolddur ve homolojisi şöyledir:
$$ H_3(M_{h,j}) \cong \mathbb{Z}/(h + j) , \qquad H_4(M_{h,j}) \cong \begin{cases} \mathbb{Z} & \text{eğer } h + j = 0 , \\ 0 & \text{diğer durumlarda} , \end{cases} $$ {#eq:exot-homology}
ayrıca $H_0 \cong H_7 \cong \mathbb{Z}$'dir ve başka homoloji yoktur. Bu yüzden $M_{h,j}$ ancak ve ancak $h + j = \pm 1$ ise bir [[homotopy-sphere|homotopi küresi]]dir.
:::

::: proof
$A$, $M = M_{h,j}$'nin $|u| \leq 1$ olan parçası, $A'$ ise $|u'| \leq 1$ olan parçası olsun. Her ikisi de $D^4 \times S^3$'tür ve $A \cap A'$, $(u, v)$ koordinatlarıyla $S^3 \times S^3$'tür. Biraz daha büyük açık kümeler içinde bu üçü deformasyon retraktıdır.

*Temel grup.* $A$ ve $A'$ basit bağlantılıdır ve $A \cap A'$ yol bağlantılıdır. @thm:svk-van-kampen gereğince $M$ basit bağlantılıdır.

*3 ve 4 dereceleri.* @thm:exc-mayer-vietoris içindeki diziyi kullanın. Bu dizi şunu içerir:
$$ 0 \to H_4(M) \to H_3(A \cap A') \xrightarrow{\ \Phi\ } H_3(A) \oplus H_3(A') \to H_3(M) \to 0 . $$
$H_3(S^3 \times S^3)$'ün yukarıdaki $\alpha$, $\beta$ tabanını alın. $v$ koordinatı $H_3(A) \cong \mathbb{Z}$ izomorfizmasını verir ve $\alpha$'yı $0$'a, $\beta$'yı $1$'e gönderir. $v' = u^hvu^j$ koordinatı $H_3(A') \cong \mathbb{Z}$ izomorfizmasını verir. $S^3 \times 1$ üzerinde bu, $u \mapsto u^{h+j}$ dönüşümüdür ve @lem:exot-degree gereğince derecesi $h + j$'dir. $1 \times S^3$ üzerinde özdeşliktir. Böylece bir satırın işareti farkıyla şunu buluruz:
$$ \Phi = \begin{pmatrix} 0 & 1 \\ h + j & 1 \end{pmatrix} , \qquad \det \Phi = -(h + j) . $$ {#eq:exot-mv-matrix}
Koçekirdek $\mathbb{Z}/(h+j)$'dir. Çekirdek $h + j \neq 0$ için $0$'dır, diğer durumda ise $\alpha$ tarafından üretilir.

*Diğer dereceler.* $A \cap A'$'nın grupları $1$, $2$, $4$ ve $5$ derecelerinde $0$'dır; $A$ ve $A'$'nın grupları ise $0$ ve $3$ dışındaki bütün derecelerde $0$'dır. Bu yüzden $k = 1, 2, 5, 6$ için $H_k(M) = 0$ ve $H_7(M) \cong H_6(S^3 \times S^3) \cong \mathbb{Z}$ olur.
:::

$h + j$ sayısı, işaret farkıyla, $E_{h,j}$'nin [[euler-number-of-bundle|Euler sayısı]]dır. Bunu @exr:exot-euler-number alıştırmasında, yalnızca yalıtılmış sıfırları olan bir kesitle ispatlarsınız. Homoloji için buna ihtiyacımız yok.

Bundan sonra $h + j = 1$'dir ve şöyle yazarız:
$$ k = h - j = 2h - 1 , \qquad h = \frac{1 + k}{2} , \qquad j = \frac{1 - k}{2} . $$ {#eq:exot-k}
Buna göre $k$ bir tek tam sayıdır ve her tek tam sayı ortaya çıkar. @exr:exot-mirror-bundle gereğince $h + j = -1$ durumu yeni manifold vermez.

::: check chk:exot-bundles
1. @eq:exot-gluing eşitliğini $M_{0,1}$ için yazın ve $M_{0,1}$'den $S^7$'ye bir difeomorfizma bulun.
2. Hangi $h$ ve $j$ için $H_3(M_{h,j})$ iki elemanlı bir gruptur?
3. @prop:exot-homology-sphere ispatı, $u$ ve $v$'nin normunun $1$ olduğunu nerede kullanır?
4. Kuaterniyonların değişmeli olduğunu varsayın. Neden $h + j$'nin her değeri için yalnız bir demet olurdu?
:::
