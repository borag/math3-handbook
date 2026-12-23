---
title: "Çözümler"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/solutions.md
source_hash: "37593c96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mrat-opening
1. Nokta $(\tfrac{7}{25}, \tfrac{24}{25})$, üçlü $(7, 24, 25)$'tir.
2. Birinci ifadeyle $\varphi(1, 0) = [2 : 0] = [1 : 0]$ olur, ikincisi ise $[0 : 0]$'dır. İkisiyle de $\varphi(0, 1) = [1 : 1]$ olur.
3. $t = \pm i$ için. O zaman $1 + t^2 = 0$ olur ve ikinci çarpan $-(1 - t^2) = -2$ sabitidir.
:::

::: answer chk:mrat-regular
1. @eq:mrat-two-formulas gereğince ikisinin de tanımlı olduğu yerde $f = y/(x + 1)$'dir. Payda $(1, 0)$'da $2 \ne 0$'dır ve $f(1, 0) = 0$'dır.
2. Küme $D(t(t - 1))$'dir. @thm:mrat-affine-regular gereğince fonksiyonlar, $g \in k[t]$ ve $m \ge 0$ olmak üzere $g(t)/(t(t - 1))^m$'dir.
3. $D(x)$ kümesi $p$'nin $X$ içindeki bir açık komşuluğudur. Onun üzerinde $xy = 0$, $y = 0$ verir.
:::

::: answer chk:mrat-morphisms
1. Hayır, $[0 : 1]$'de iki form da $0$'dır. $x \ne 0$ için dönüşüm $[x^2 : xy] = [x : y]$, yani $\mathbb{P}^1$'in birim dönüşümünün kısıtlamasıdır.
2. $y$ ve $x$ formlarının derecesi aynıdır ve tek ortak sıfırları $[0 : 0 : 1]$'dir. @prop:mrat-forms önermesinin 1. maddesini kullanın.
3. $t \mapsto (t, 1/t)$ dönüşümü. Tersi, bir morfizma olan $(x, y) \mapsto x$ izdüşümüdür.
:::

::: answer chk:mrat-products
1. $\mathbb{P}^5$'in içindedir. $3 \times 2$ matrisin üç $2 \times 2$ minörü vardır, dolayısıyla üç denklem vardır.
2. Nokta $\sigma([1 : 1], [1 : 1])$'dir. Doğrular $z = x$, $w = y$ ve $y = x$, $w = z$'dir.
3. Evet, çünkü $x_0y_0^2 - x_1y_1^2$ polinomu $(1, 2)$ dereceli bihomojendir. $y_1 = 0$ için $y_0 \ne 0$ ve $x_0 = 0$ elde ederiz, dolayısıyla tek nokta $([0 : 1], [1 : 0])$'dır.
:::

::: answer chk:mrat-complete
1. $\mathbb{A}^1$'in tamamı, çünkü her $y$ için $([y : 1], y)$ kümenin içindedir.
2. $ae - bc = 0$ için. $A_1$ matrisinin satırları $(a, b)$ ve $(c, e)$'dir ve determinantı $ae - bc$'dir. Burada $d = 1$ derecesi yeter.
3. $[1 : 0]$'daki değeri $0$ ve $[0 : 1]$'deki değeri $1$ olan fonksiyon. İki noktanın her biri küme içinde açıktır ve fonksiyon her noktanın yakınında sabittir. Varyete bağlantılı değildir.
:::

::: answer chk:mrat-veronese
1. $N = \binom{5}{2} - 1 = 9$'dur ve derecesi $3$ olan eğriler hiperdüzlem kesitlerine dönüşür.
2. $x^2$'nin koordinatının $0$ olduğu hiperdüzlem, çünkü $x^2 = 0$ ile $x = 0$'ın noktaları aynıdır.
3. Üç, çünkü $s^3 = t^3$'ün üç $[s : t]$ çözümü vardır.
:::

::: answer chk:mrat-rational
1. $x/y$'nin tanım bölgesi $D(y)$'dir. $a \ne 0$ olmak üzere $(a, 0)$'da $y/x$ fonksiyonu $0$ değeriyle regülerdir, dolayısıyla $x/y$ regüler değildir. Orijin bu noktaların kapanışındadır. $[x : y]$'nin tanım bölgesi $\mathbb{A}^2 \setminus \{ (0, 0) \}$'dır. Orijinden geçen her doğru üzerinde dönüşüm sabittir ve farklı doğrular farklı değerler verir, dolayısıyla orijinde hiçbir değer olanaklı değildir.
2. $t \mapsto t + 1/t$ dönüşümü.
3. Görüntü $y = 0$ doğrusudur ve bu, $x/y$'nin $D(y)$ tanım bölgesinin dışındadır. Dönüşüm baskın değildir.
:::

::: answer chk:mrat-rational-varieties
1. $[x : y : z : w] \mapsto [y : z : w]$; tersi $[u : v : w] \mapsto [u^2 : uv : v^2 : vw]$'dir. $z \ne 0$ ve $v \ne 0$ olan yerde birbirlerinin tersidirler.
2. $\kappa([1 : 2 : 3]) = [6 : 3 : 2]$ ve $\kappa([0 : 1 : 1]) = [1 : 0 : 0]$'dır.
3. @eq:mrat-descent denklemi $r^2q^3 = s^2p^2(p + q)$ olur. Bu, $q$ ile $p + q$'nun kare olduğunu verir, ama $p$ ve $p - q$ hakkında hiçbir şey vermez. Lemma dört kare gerektirir.
:::

## Alıştırmalar

::: solution exr:mrat-conic
$s^2, st, t^2$ formlarının üçünün birden ortak sıfırı yoktur, dolayısıyla $\psi$ dönüşümü bir morfizmadır ve $s^2 \cdot t^2 = (st)^2$'dir. Ters dönüşüm şudur:
$$ \varphi([x : y : z]) = [x : y] = [y : z] . $$
Konik üzerinde $xz = y^2$'dir, dolayısıyla iki ifade, ikisinin de anlamlı olduğu yerde çakışır. $x = y = 0$ ve $y = z = 0$ ise geriye nokta kalmaz. Demek ki $\varphi$ bir morfizmadır. $\varphi(\psi([s : t])) = [s^2 : st] = [st : t^2] = [s : t]$ olur. $x \ne 0$ ise $\psi([x : y]) = [x^2 : xy : y^2] = [x^2 : xy : xz] = [x : y : z]$ olur, $z \ne 0$ için de aynı biçimdedir. $x = z = 0$ ise $y = 0$ olur, dolayısıyla durumların hepsi bunlardır.

Birinci ifade $[0 : 0 : 1]$'de, ikincisi $[1 : 0 : 0]$'da bozulur. Demek ki ikisinden hiçbiri tersi koniğin tamamı üzerinde tanımlamaz.
:::

::: solution exr:mrat-cusp-domain
$x \ne 0$ olan yerde fonksiyon regülerdir. $Y$'nin öteki tek noktası $(0, 0)$'dır. @ex:avar-cusp gereğince $k[Y]$ halkası, $x = t^2$, $y = t^3$ ve $y/x = t$ olmak üzere, $t$'nin, derecesi $1$ olan terimi bulunmayan polinomlarının $k[t^2, t^3]$ halkasıdır. $y/x$'in $(0, 0)$'da regüler olduğunu varsayın. O zaman $g, h \in k[t^2, t^3]$ ve $h(0) \ne 0$ olmak üzere $t = g/h$ olur (@prop:mrat-local-ring). $g = th$ içinde $t$'nin katsayısı $h(0) \ne 0$'dır, bu bir çelişkidir. Demek ki tanım bölgesi $Y \setminus \{ (0, 0) \}$'dır.

$(y/x)^2 = x^3/x^2 = x$ fonksiyonu $Y$'nin tamamında tanımlıdır.
:::

::: solution exr:mrat-segre-image
$a = [a_0 : a_1]$ ve $b = [b_0 : b_1]$ ile koordinatlar $x = a_0b_0$, $y = a_0b_1$, $z = a_1b_0$ ve $w = a_1b_1$'dir. $a = [1 : 2]$ için $z = 2x$ ve $w = 2y$, yani bir doğru elde ederiz. $b = [1 : 2]$ için $y = 2x$ ve $w = 2z$, yani bir doğru elde ederiz. $a = b$ için $y = z$ ve $[a_0^2 : a_0a_1 : a_0a_1 : a_1^2]$ noktalarını elde ederiz. Bu, @exr:mrat-conic gereğince, $y = z$ düzlemindeki $xw = y^2$ koniğidir. $[1 : 0 : 0 : 0]$, $[0 : 0 : 0 : 1]$ ve $[1 : 1 : 1 : 1]$ noktalarını içerdiğinden bir doğru değildir.
:::

::: solution exr:mrat-node-inverse
Ters dönüşüm $f = y/x$ rasyonel fonksiyonudur. $t \ne \pm 1$ için $f(\varphi(t)) = (t^3 - t)/(t^2 - 1) = t$ olur. $C$'nin $x \ne 0$ olan bir noktası ve $t = y/x$ için denklem $t^2 = x + 1$ verir. Demek ki $\varphi(t) = (x, tx) = (x, y)$ olur.

$f$'nin $(0, 0)$'ın bir $U$ komşuluğu üzerinde regüler olduğunu varsayın. O zaman $f \circ \varphi$, $1$ ve $-1$'i içeren $\varphi^{-1}(U)$ açık kümesi üzerinde regülerdir. Belki $\pm 1$ dışında $t$'ye eşittir, dolayısıyla her yerde $t$'ye eşittir (@lem:mrat-continuous). Bu nedenle $f(0, 0) = f(\varphi(1)) = 1$ ve $f(0, 0) = f(\varphi(-1)) = -1$ olur. Bu olanaksızdır, çünkü $k$ içinde $1 \ne -1$'dir.
:::

::: solution exr:mrat-line-minus-point
Küme $D(t)$'dir, dolayısıyla @prop:mrat-affine-basis gereğince afindir ve halkası $k[t, t^{-1}]$'dir. Bu halkanın $t$ tersinir elemanı sabit değildir. $k[t]$'nin tersinir elemanları sıfırdan farklı sabitlerdir. Demek ki halkalar $k$-cebiri olarak izomorf değildir ve varyeteler izomorf değildir.

İzomorfizmalar, $k[t, t^{-1}]$ $k$-cebirinin $\alpha$ otomorfizmalarına karşılık gelir. Böyle bir $\alpha$, $t$'yi bir tersinir elemana gönderir. $fg = 1$ olsun ve $0$'da $0$ olmayan $f_0, g_0$ polinomlarıyla $f = t^if_0$ ve $g = t^jg_0$ yazın. O zaman $f_0g_0 = t^{-i - j}$ olur. Sol taraf $0$'da $0$ olmayan bir polinomdur, dolayısıyla $1$'dir ve $f_0$ sabittir. Demek ki $c \ne 0$ olmak üzere $\alpha(t) = ct^i$ olur. $\alpha$'nın görüntüsü $k[t^i, t^{-i}]$'dir. Bu, $t$'yi yalnızca $i = \pm 1$ için içerir. Bu nedenle izomorfizmalar, $c \ne 0$ olmak üzere $t \mapsto ct$ ve $t \mapsto c/t$'dir.
:::

::: solution exr:mrat-line-to-affine
1. $f$, $\mathbb{P}^1$ üzerinde regüler ve $t = x_1/x_0$ olsun. @thm:mrat-affine-regular gereğince $f$, $x_0 \ne 0$ üzerinde bir $g(t)$ polinomu, $x_1 \ne 0$ üzerinde bir $h(1/t)$ polinomudur. Bütün $t \ne 0$ için $g(t) = h(1/t)$ olur. $m = \deg h$ olmak üzere $t^m$ ile çarpın. O zaman $t^mg(t) = t^mh(1/t)$ olur; burada sağ taraf derecesi en çok $m$ olan bir polinomdur. Demek ki $\deg g = 0$ ya da $g = 0$'dır ve $f$, yoğun bir küme üzerinde, dolayısıyla $\mathbb{P}^1$ üzerinde sabittir.
2. Hedefin $\mathbb{A}^m$'nin kapalı bir alt kümesi olduğunu varsayabiliriz. @prop:mrat-to-affine gereğince morfizmanın koordinatları $\mathbb{P}^1$ üzerinde regüler fonksiyonlardır, dolayısıyla sabittir.
3. $p \ne q$, $\mathbb{P}^n$'nin noktaları olsun. Bunlardan geçen doğru, $p = [a]$ ve $q = [b]$ olmak üzere $\mathbb{P}^1 \to \mathbb{P}^n$, $[s : t] \mapsto [sa + tb]$ morfizmasının görüntüsüdür. 2\. madde gereğince verilen morfizma bu doğru üzerinde sabittir, dolayısıyla $p$ ve $q$'daki değerleri aynıdır.
:::

::: solution exr:mrat-graph
1. $Y \subseteq \mathbb{P}^m$ olsun. $\mathbb{P}^m \times \mathbb{P}^m$'nin, bütün $i, j$ için $a_ib_j = a_jb_i$ olan $([a], [b])$ noktaları, $a$ ile $b$'nin doğrusal bağımlı olduğu, yani $[a] = [b]$ olan noktalardır. Bu denklemler bihomojendir. Demek ki $\mathbb{P}^m$'nin köşegeni kapalıdır ve $\Delta_Y$ bunun $Y \times Y$ ile kesişimidir.
2. $X \times Y \to Y \times Y$, $(p, q) \mapsto (\varphi(p), q)$ dönüşümü, bileşenleri morfizma olduğundan @prop:mrat-product önermesinin 3. maddesi gereğince bir morfizmadır. Demek ki süreklidir ve $\Gamma_\varphi$, $\Delta_Y$'nin ters görüntüsüdür. $X \to \Gamma_\varphi$, $p \mapsto (p, \varphi(p))$ dönüşümü aynı önerme gereğince bir morfizmadır ve $X$'e izdüşüm bunun tersidir.
3. $X \to Y \times Y$, $p \mapsto (\varphi(p), \psi(p))$ dönüşümü bir morfizmadır ve $\Delta_Y$'nin ters görüntüsü $\varphi = \psi$ olan noktaların kümesidir. Demek ki bu küme kapalıdır. Yoğun bir küme içeriyorsa $X$'tir.
:::

::: solution exr:mrat-cremona-line
*$a, b, c$'nin hepsi sıfırdan farklıdır.* O zaman $L$ hiçbir köşeyi içermez ve tanım bölgesinin içindedir. $xyz \ne 0$ için $\kappa([x : y : z]) = [u : v : w]$ noktası $x : y : z = vw : uw : uv$ koşulunu sağlar. Demek ki $\kappa$, $L$'nin $xyz \ne 0$ olan noktalarından, denklemi $avw + buw + cuv = 0$ olan $\Gamma$ koniğinin $uvw \ne 0$ olan noktalarına bir birebir eşleme verir. $L$'nin öteki noktaları $[0 : c : -b]$, $[c : 0 : -a]$ ve $[b : -a : 0]$'dır. Bunlar üç köşeye gider. $\Gamma$ koniği üçgenin kenarlarıyla yalnızca köşelerde kesişir: $u = 0$ için $vw = 0$ elde ederiz. Demek ki $\kappa(L) = \Gamma$'dır ve bu kapalıdır. Bir doğru değildir, çünkü üç köşe aynı doğru üzerinde bulunmaz.

*Yalnız biri sıfırdır*, diyelim ki $a = 0$. O zaman $L$, $[1 : 0 : 0]$ köşesinden geçer ve noktaları $[u : cr : -br]$'dir. $r \ne 0$ için görüntü $[-bcr^2 : -bur : cur] = [-bcr : -bu : cu]$'dur. Bunlar $cy + bz = 0$ doğrusunun $[0 : -b : c]$ dışındaki noktalarıdır. Kapanış, aynı köşeden geçen bu doğrudur.

*Yalnız ikisi sıfırdır*, diyelim ki $b = c = 0$. O zaman $L$, $x = 0$ kenarıdır ve tanım bölgesindeki noktalarında $yz \ne 0$'dır. Hepsi $[1 : 0 : 0]$'a gider. Görüntü tek bir noktadır ve kapalıdır.

Demek ki görüntünün kapanışı, ancak ve ancak yalnız bir köşeden geçen doğrular için bir doğrudur.
:::

::: solution exr:mrat-complement
1. $\mathbb{P}^5$'in koordinatlarını tek terimlileriyle adlandırın. $H_F$ hiperdüzlemi $z_{xy} - z_{zz} = 0$'dır. Onun dışında $z_{xy} - z_{zz}$'ye böleriz ve $\mathbb{A}^5$'in, $X$ üzerinde şu fonksiyonlar olan $a, b, c, u, v$ koordinatlarını alırız:
$$ a = \frac{x^2}{F} , \quad b = \frac{y^2}{F} , \quad c = \frac{z^2}{F} , \quad u = \frac{xz}{F} , \quad v = \frac{yz}{F} . $$
$xy = F + z^2$ olduğundan altıncı oran $xy/F = c + 1$'dir. @eq:mrat-veronese-equations denklemleri, satırları $(a, c + 1, u)$, $(c + 1, b, v)$ ve $(u, v, c)$ olan simetrik matrisin bütün $2 \times 2$ minörlerinin $0$ olduğunu söyler:
$$ ab = (c + 1)^2 , \quad ac = u^2 , \quad bc = v^2 , \quad av = (c + 1)u , \quad bu = (c + 1)v , \quad uv = c(c + 1) . $$
Bu altı denklem $\mathbb{A}^5$'in kapalı alt kümesini tanımlar ve @prop:mrat-veronese gereğince bu küme $X$'e izomorftur. Örneğin $[1 : 1 : 0]$, $(1, 1, 0, 0, 0)$'a gider.
2. $F$'nin orada sıfırı olmadığından, bu biçimdeki bir $G/F^m$ oranı $X$ üzerinde regülerdir. Tersine, $\ell = \sum c_\alpha z_\alpha$, $H_F$'nin doğrusal formu olsun. $\mathbb{P}^N \setminus H_F \cong \mathbb{A}^N$'nin koordinat fonksiyonları $z_\alpha/\ell$ fonksiyonlarının doğrusal bileşimleridir. @thm:mrat-affine-regular gereğince $\nu_d(X)$ üzerindeki her regüler fonksiyon bunların bir polinomudur. $z_\alpha/\ell$'nin geri çekmesi $x^\alpha/F$'dir. Demek ki $X$ üzerindeki her regüler fonksiyon, $|\alpha| = d$ olmak üzere $x^\alpha/F$ fonksiyonlarının bir polinomudur. Ortak bir $F^m$ paydasıyla $G/F^m$'dir; burada $G$, derecesi $md$ olan bir formdur.
3. $x_0/x_1 = x_0^2/F$ fonksiyonu $X$ üzerinde regülerdir, tersi $x_1/x_0 = x_1^2/F$ de öyledir. Sabit değildir, çünkü $\lambda \ne 0$ için $[1 : \lambda : 0 : \dots : 0]$'daki değeri $1/\lambda$'dır. Demek ki $\mathcal{O}_X(X)$'in sabit olmayan bir tersinir elemanı vardır. $k[x_1, \dots, x_n]$'nin bütün tersinir elemanları sabittir. Demek ki regüler fonksiyonların halkaları $k$-cebiri olarak izomorf değildir ve $X$, $\mathbb{A}^n$'ye izomorf değildir.
:::

::: solution exr:mrat-quadric-plane
1. $V(F, G) = \emptyset$ olduğunu varsayın. @thm:pvar-nullstellensatz gereğince, $S = k[x, y, z]$ olmak üzere, $(F, G)$ ideali bütün büyük $d$'ler için $S_d$'yi içerir. $e \ge 0$ için $D(e) = \dim S_e = \binom{e + 2}{2}$ olsun ve $d \ge m + n$ alın. İdealin $d$ dereceli kısmı şu dönüşümün görüntüsüdür:
$$ S_{d - m} \times S_{d - n} \to S_d , \qquad (A, B) \mapsto AF + BG . $$
Çekirdek, $C \in S_{d - m - n}$ olmak üzere $(GC, -FC)$ ikililerini içerir. $S$ bir tamlık bölgesi olduğundan bunlar boyutu $D(d - m - n)$ olan bir uzay oluşturur. Demek ki görüntünün boyutu en çok şudur:
$$ D(d - m) + D(d - n) - D(d - m - n) = D(d) - mn . $$
Son eşitliği görmek için $D(e) = \tfrac12(e + 1)(e + 2)$'yi yerine koyun. $D(d) - D(d - m) - D(d - n) + D(d - m - n)$ içinde sabit ve doğrusal terimler birbirini götürür ve $\tfrac12\bigl( d^2 - (d - m)^2 - (d - n)^2 + (d - m - n)^2 \bigr) = mn$ kalır. $mn > 0$ olduğundan görüntü $S_d$ değildir, bu bir çelişkidir.
2. $\mathbb{P}^1 \times \mathbb{P}^1$'in $U_0 \times U_0$ açık kümesi, @prop:mrat-product gereğince, $\mathbb{A}^2$'ye izomorftur, $\mathbb{P}^2$'nin bir açık kümesi de öyledir. Ayrıca $\mathbb{P}^1 \times \mathbb{P}^1$ indirgenemezdir: dört $U_i \times U_j$ kümesi indirgenemezdir ve her biri $U_0 \times U_0$ ile kesişir. Demek ki $U_0 \times U_0$ yoğundur ve indirgenemezdir. Şimdi @cor:mrat-birational kullanın.
3. $\varphi : \mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^2$ bir izomorfizma olsun. $A = \{ [1 : 0] \} \times \mathbb{P}^1$ ve $B = \{ [0 : 1] \} \times \mathbb{P}^1$ kümeleri kapalı, sonsuz ve ayrıktır. Demek ki $\varphi(A)$ ve $\varphi(B)$ kapalı, sonsuz ve ayrıktır ve hiçbiri $\mathbb{P}^2$ değildir. Kapalı ve sonsuz bir $Z \ne \mathbb{P}^2$ kümesinin, pozitif dereceli bir $F$ formuyla bir $V(F)$ eğrisi içerdiğini iddia ediyoruz. Parçalardan biri, diyelim ki $U_0 \cong \mathbb{A}^2$, $Z$'nin sonsuz sayıda noktasını içerir. Bu parça yoğun olduğundan $Z$'nin içinde değildir. @prop:avar-plane-closed gereğince $\mathbb{A}^2$'nin kapalı bir has alt kümesi, sonlu bir küme ile bir $V(f)$ kümesinin birleşimidir ve burada $f$ sabit değildir. Demek ki $Z$, $V(f)$'nin $\mathbb{P}^2$ içindeki kapanışını içerir. @cor:pvar-hypersurface-closure gereğince bu, $f$'nin $F$ homojenleştirmesi için $V(F)$'dir. Bu nedenle $\varphi(A)$ ve $\varphi(B)$, $V(F)$ ve $V(G)$ eğrilerini içerir. 1\. madde gereğince bunların bir ortak noktası vardır, bu bir çelişkidir.
:::

::: solution exr:mrat-to-affine
$y_1, \dots, y_m$, $Y$ üzerindeki koordinat fonksiyonları olsun; böylece $\varphi_i = y_i \circ \varphi$ olur.

1. $y_i$'ler $Y$ üzerinde regülerdir. Demek ki $\varphi$ bir morfizma ise $\varphi_i$'ler regülerdir. Tersine, bütün $\varphi_i$'ler regüler olsun. $m$ değişkenli bir $g$ polinomu için $g \circ \varphi = g(\varphi_1, \dots, \varphi_m)$ fonksiyonu regüler fonksiyonların çarpımlarının bir toplamıdır, dolayısıyla regülerdir. $V(g) \cap Y$'nin ters görüntüsü bunun sıfır kümesidir ve bu, @lem:mrat-continuous gereğince kapalıdır. $Y$'nin her kapalı alt kümesi böyle kümelerin bir kesişimidir, dolayısıyla $\varphi$ süreklidir. Şimdi $V \subseteq Y$ açık, $f \in \mathcal{O}_Y(V)$ ve $p \in \varphi^{-1}(V)$ olsun. $\varphi(p)$'nin bir $V'$ komşuluğu üzerinde $g, h$ polinomlarıyla $f = g/h$'dir ve $h$'nin $V'$ içinde sıfırı yoktur. O zaman $\varphi^{-1}(V')$ açık kümesi üzerinde $f \circ \varphi = (g \circ \varphi)/(h \circ \varphi)$, regüler fonksiyonların bir oranıdır ve paydanın sıfırı yoktur. Demek ki $f \circ \varphi$, $p$'nin yakınında regülerdir.
2. $\varphi^* : k[Y] \to \mathcal{O}_X(X)$ geri çekmesi $\varphi_i = \varphi^*y_i$ koordinatlarını, dolayısıyla $\varphi$'yi belirler. $\alpha : k[Y] \to \mathcal{O}_X(X)$, $k$-cebirlerinin bir homomorfizması olsun. $\varphi_i = \alpha(y_i)$ koyun ve $\varphi : X \to \mathbb{A}^m$, koordinatları bunlar olan dönüşüm olsun. $G \in I(Y)$ için $G(\varphi_1, \dots, \varphi_m) = \alpha(G(y_1, \dots, y_m)) = 0$ olur. Demek ki $\varphi(X) \subseteq V(I(Y)) = Y$'dir. 1\. madde gereğince $\varphi$, $Y$'ye giden bir morfizmadır. $\varphi^*$ ve $\alpha$ homomorfizmaları $k[Y]$'nin $y_i$ üreteçleri üzerinde çakışır, dolayısıyla eşittir.
:::

::: solution exr:mrat-curve-extend
1. @prop:mrat-forms gereğince $\varphi$ dönüşümü, boş olmayan bir $U \subseteq \mathbb{P}^1$ açık kümesi üzerinde aynı dereceden $F_0, \dots, F_m$ ikili formlarıyla verilir. Bunların hepsi birden $0$ değildir. Onları en büyük ortak bölenlerine bölün. $U$ üzerindeki ya da boş olmayan daha küçük bir açık küme üzerindeki dönüşüm değişmez. Yeni formların bir $[a : b]$ ortak sıfırı $bs - at$ ortak çarpanını verirdi. Demek ki ortak sıfırları yoktur ve bir $\psi : \mathbb{P}^1 \to \mathbb{P}^m$ morfizması tanımlarlar. $\psi^{-1}(X)$ ters görüntüsü kapalıdır ve boş olmayan bir açık küme içerir, dolayısıyla $\mathbb{P}^1$'dir. Böylece $\psi$, $X$'e giden ve $\varphi$'yi temsil eden bir morfizmadır.
2. $\mathbb{P}^2 \dashrightarrow \mathbb{P}^2$ kuadratik Cremona dönüşümü üç noktada tanımlı değildir (@prop:mrat-cremona). $x_1/x_0 : \mathbb{P}^1 \dashrightarrow \mathbb{A}^1$ rasyonel fonksiyonu sabit değildir. @cor:mrat-constant gereğince $\mathbb{P}^1$ üzerinde regüler değildir.
:::

::: solution exr:mrat-pgl2
$\varphi$, $\mathbb{P}^1$'in bir izomorfizması ve $\infty = [1 : 0]$ olsun. @prop:pvar-frames gereğince $\alpha(\varphi(\infty)) = \infty$ olan bir $\alpha$ projektif dönüşümü vardır. O zaman $\alpha \circ \varphi$, $\infty$'u $\infty$'a gönderen bir izomorfizmadır. Demek ki $s/t$ koordinatlı $\mathbb{P}^1 \setminus \{ \infty \} = \mathbb{A}^1$'in bir izomorfizmasına kısıtlanır. Kısıtlama bir $g$ polinomudur ve tersi, $h(g(x)) = x$ olan bir $h$ polinomudur. Demek ki $\deg g \cdot \deg h = 1$'dir ve $\lambda \ne 0$ olmak üzere $g(x) = \lambda x + \mu$ olur. Bu nedenle $\alpha \circ \varphi$, $\mathbb{A}^1$ üzerinde $\beta : [s : t] \mapsto [\lambda s + \mu t : t]$ projektif dönüşümüyle çakışır ve $\infty$'da da çakışır. Demek ki $\varphi = \alpha^{-1} \circ \beta$, tersinir bir matrisle verilen bir projektif dönüşümdür.
:::

::: solution exr:mrat-resultant
1. $\mathbb{P}^1 \times \mathbb{A}^{m + n + 2}$ içindeki $Z = \{ (p, F, G) : F(p) = G(p) = 0 \}$ kümesi, @prop:mrat-product önermesinin 4. maddesi gereğince kapalıdır: iki denklemi $s, t$'ye göre homojendir ve katsayıları $a_i, b_j$ koordinatlarının polinomlarıdır. $R$ kümesi $Z$'nin $\mathbb{A}^{m + n + 2}$ içindeki görüntüsüdür. @thm:mrat-complete gereğince kapalıdır.
2. Kaynağın boyutu $n + m$'dir, $S_{m + n - 1}$'in boyutu da öyledir. $(F, G) \in R$ ve $p$ bir ortak sıfır olsun. O zaman bütün $AF + BG$'ler $p$'de $0$'dır. Derecesi $m + n - 1$ olan bir tek terimli $p$'de $0$ değildir. Demek ki dönüşüm örten değildir ve determinantı $0$'dır. Şimdi $(F, G) \notin R$ olsun. O zaman $F \ne 0$ ve $G \ne 0$'dır, çünkü pozitif dereceli her ikili formun bir sıfırı vardır. $AF + BG = 0$ olduğunu varsayın. $F$ formu doğrusal formların bir çarpımıdır ve ortak sıfır olmadığından bunların hiçbiri $G$'yi bölmez. Demek ki $F$, $B$'yi böler. $\deg B = m - 1 < m$ olduğundan $B = 0$, sonra da $A = 0$ elde ederiz. Dönüşüm birebirdir ve determinantı $0$ değildir.
3. $f(x) = F(x, 1) = a_0x^m + \dots + a_m$ ve $g(x) = G(x, 1) = b_0x^n + \dots + b_n$ koyun. Sylvester matrisinin satırları, $i < n$ için $x^if$ ve $j < m$ için $x^jg$ çarpımlarının katsayılarıdır. Demek ki $a_0b_0 \ne 0$ ise $\operatorname{Res}(F, G)$ Sylvester determinantıdır ve A5 gereğince $f$ ile $g$'nin resültantıdır. İşaretler tabanların sırasına bağlıdır. Bu durumda $[1 : 0]$, $F$'nin bir sıfırı değildir. $a_0, b_0$'dan yalnızca biri $0$ ise $[1 : 0]$ bir ortak sıfır değildir. Sıfırdan farklı $f$ ve $g$ için $\operatorname{Res}(F, G)$ o zaman, işaret farkıyla, $f$ ile $g$'nin resültantının, $a_0, b_0$'dan öbürünün bir kuvvetiyle çarpımıdır. Demek ki hiçbir şey kaçırılmaz. $a_0 = b_0 = 0$ ise $[1 : 0]$, $F$ ile $G$'nin bir ortak sıfırıdır, ama $f$ ile $g$'nin dereceleri $m$ ve $n$'den küçüktür ve bunların ortak sıfırı olmayabilir. Örneğin $F = st$ ile $G = (s + t)t$'nin $[1 : 0]$ ortak sıfırı vardır, oysa $f = x$ ile $g = x + 1$'in resültantı $1$'dir. $f$ ile $g$'nin resültantı sonsuzdaki noktayı kaçırır.
:::

::: solution exr:mrat-pgln
1. *Varlık.* @prop:mrat-forms gereğince $\varphi$, boş olmayan bir açık küme üzerinde aynı dereceden formlarla verilir. Onları, bir form olan en büyük ortak bölenlerine bölün. Bu, bölenin $0$ olmadığı yerde hiçbir şeyi değiştirmez.

*Bir bölme.* $F_0, \dots, F_m$, ortak çarpanı olmayan böyle formlar ve $G_0, \dots, G_m$, $\varphi$'yi boş olmayan bir açık küme üzerinde veren, aynı dereceden herhangi formlar olsun. $G_i = HF_i$ eşitliğini bütün $i$'ler için sağlayan bir $H$ formunun bulunduğunu gösterelim. Boş olmayan bir açık küme üzerinde $F(p)$ ve $G(p)$ vektörleri orantılıdır, dolayısıyla orada, o zaman da formlar olarak, $F_iG_j = F_jG_i$ olur. $F_j \ne 0$ olduğunu varsayın ve $\pi$, $F_j$'nin katlılığı $e$ olan bir asal çarpanı olsun. $\pi$'nin $F_i$'yi bölmediği bir $i$ vardır. $F_iG_j = F_jG_i$'den $\pi^e$'nin $G_j$'yi böldüğünü görürüz. Demek ki $F_j$, $G_j$'yi böler ve $G_j = H_jF_j$ olur. $F_j = 0$ ise bütün $i$'ler için $F_iG_j = 0$, dolayısıyla $G_j = 0$ olur. $F_i$ ile $F_j$'nin ikisi de sıfırdan farklıysa $F_iH_jF_j = F_jH_iF_i$, dolayısıyla $H_i = H_j$ olur. $H$ budur.

*Biriciklik.* $G_i$'lerin de ortak çarpanı yoksa $H$ bir sabittir.

*Tanım bölgesi.* $F_i$'lerin hepsinin birden $0$ olmadığı yerde bunlar $\varphi$'yi tanımlar. Tersine, $p \in \operatorname{dom} \varphi$ olsun. @prop:mrat-forms gereğince $\varphi$, $p$'nin yakınında, $p$'de hepsi birden $0$ olmayan $G_i$ formlarıyla verilir. $G_i = HF_i$ olduğundan $F_i$'lerin hepsi birden $p$'de $0$ değildir.

2. $n = 0$ için ispatlanacak bir şey yoktur. $n \ge 1$ olsun. $\varphi$, $\mathbb{P}^n$'nin bir izomorfizması ve $F = (F_0, \dots, F_n)$ ile $G = (G_0, \dots, G_n)$, $\varphi$ ve $\varphi^{-1}$ için 1. maddedeki, dereceleri $d$ ve $e$ olan formlar olsun. İki dönüşüm de her yerde tanımlıdır, dolayısıyla 1. madde gereğince $F_i$'lerin ortak sıfırı yoktur, $G_i$'lerin de yoktur. Derecesi $de$ olan $G_i(F_0, \dots, F_n)$ formları birim dönüşümü verir; bu dönüşüm $x_0, \dots, x_n$ ile de verilir. 1\. maddedeki bölme gereğince şu olur:
$$ G_i(F_0, \dots, F_n) = H\,x_i , \qquad i = 0, \dots, n , $$
burada $H$, derecesi $de - 1$ olan bir formdur. $H$ sabit değilse $\mathbb{P}^n$ içinde bir $p$ sıfırı vardır. O zaman $F(p)$ sıfırdan farklı bir vektördür ve bütün $G_i$'lerin bir ortak sıfırıdır, bu olanaksızdır. Demek ki $H$ bir sabittir, $de = 1$ ve $d = 1$'dir. $F_i$'ler doğrusal formlardır. Ortak sıfırları yoktur, dolayısıyla matrisleri tersinirdir. 1\. maddedeki biriciklik gereğince iki matris, ancak ve ancak biri öbürünün bir katı ise aynı dönüşümü verir. Bu, $\mathrm{PGL}_{n + 1}(k)$ grubudur.
:::

::: solution exr:mrat-cubic-threefold
İki olgu kullanırız. @exr:mrat-quadric-plane gereğince bir düzlem üzerinde pozitif dereceli iki formun bir ortak sıfırı vardır. Bu, bunlardan biri ya da ikisi sıfır formu olduğunda da geçerlidir. Ayrıca bir form bir $G_1H_1 + G_2H_2$ toplamı ise, çarpım kuralı gereğince, form ve bütün kısmi türevleri $G_1, H_1, G_2, H_2$'nin her ortak sıfırında sıfırdır.

*Adım 1.* $\deg G, \deg H > 0$ olmak üzere $F = GH$ olduğunu varsayın. $G$ ile $H$'nin $\mathbb{P}^4$ içindeki bir düzleme kısıtlamalarının bir ortak sıfırı vardır. $G_2 = H_2 = 0$ ile ikinci olgu gereğince bu, $F$'nin ve türevlerinin bir ortak sıfırıdır. Bu, pürüzsüzlükle çelişir. Demek ki $F$ indirgenemezdir ve $X$ indirgenemezdir. $X$'in, iki doğrusal formla $\ell = m = 0$ olarak verilen bir düzlem içerdiğini varsayın. O zaman derecesi $2$ olan $A, B$ formlarıyla $F = \ell A + mB$ olur. Bunların düzlem üzerinde bir ortak sıfırı vardır ve orada $\ell = m = A = B = 0$'dır. Bu yine bir çelişkidir.

*Adım 2.* $F$, $L$ üzerinde sıfır olduğundan tek terimlilerinin her biri bir $y_j$ içerir. $s$ ve $t$'nin kuvvetlerine göre sıralamak @eq:mrat-threefold eşitliğini verir. $p = [s : t : 0]$'da $F$ formu ve $s$ ile $t$'ye göre türevler $0$'dır. $y_j$'ye göre türev, $y_j$'nin $\ell_p$ içindeki katsayısıdır, çünkü öteki bütün terimler iki $y_i$ çarpanı içerir. $X$ pürüzsüz olduğundan bu katsayılardan biri $0$ değildir.

*Adım 3.* Vektör olarak $p = (s, t, 0)$ ve $q = (u, v, y)$ yazın. $F(\lambda p + \mu q)$'da $\lambda$ ve $\mu$'nün kuvvetlerine göre sıralayın:
$$ F(\lambda p + \mu q) = \lambda^2\mu\,\ell_p(y) + \lambda\mu^2 D + \mu^3 F(q) , $$
$$ D = 2su\,a(y) + (sv + tu)\,b(y) + 2tv\,c(y) + s\,d(y) + t\,e(y) . $$
$\ell_p(y) = 0$ ise bu $\mu^2(\lambda D + \mu F(q))$'dur. Demek ki $\mu = 0$ olan $p$ iki kez sayılır ve üçüncü nokta $Dq - F(q)p$'dir. Bu nokta, $D$ ile $F(q)$'nun ikisi birden $0$ değilse, yani doğru $X$'in içinde değilse tanımlıdır.

$p = [1 : t]$ için $\alpha_j \in k[t]$ polinomlarıyla $\ell_p(y) = \alpha_1(t)y_1 + \alpha_2(t)y_2 + \alpha_3(t)y_3$ yazın. Bunların hepsi birden $0$ değildir ve $\alpha_3 \ne 0$ olduğunu varsayabiliriz. $(t, v, \eta_1, \eta_2) \in \mathbb{A}^4$ için şunları koyun:
$$ p = (1, t, 0) , \qquad q = (0, v, y) , \qquad y = (\alpha_3(t)\eta_1, \ \alpha_3(t)\eta_2, \ -\alpha_1(t)\eta_1 - \alpha_2(t)\eta_2) . $$
O zaman $\ell_p(y) = 0$'dır ve $(t, v, \eta_1, \eta_2) \mapsto [Dq - F(q)p]$ polinomlarla verilir. Polinomların hepsi birden $0$ değilse bu bir $\Phi : \mathbb{A}^4 \dashrightarrow X$ rasyonel dönüşümüdür. Adım 5 bunun böyle olduğunu gösterir.

*Adım 4.* $y \in k^3 \setminus \{ 0 \}$ için $P_y$, koordinatları $s, t, \mu$ olmak üzere $[s : t : \mu y]$ noktalarının düzlemi olsun. Onun üzerinde $F = \mu Q_y$'dir ve şu geçerlidir:
$$ Q_y = a(y)s^2 + b(y)st + c(y)t^2 + \mu\bigl( d(y)s + e(y)t \bigr) + \mu^2f(y) . $$
Burada $\mu = 0$, $L$'dir ve adım 1 gereğince $Q_y \ne 0$'dır. $Q_y$'nin her $y$ için iki doğrusal formun çarpımı olduğunu varsayın. Bir çelişki türeteceğiz.

*$L$'nin her noktasından geçen birçok doğru.* $p \in L$ olsun. $\ell_p(y) = 0$ denklemi, boyutu $2$ olan bir $K \subseteq k^3$ alt uzayı tanımlar. $y \in K \setminus \{ 0 \}$ için $Q_y(p) = \ell_p(y) = 0$ olur. Demek ki $Q_y$'nin iki doğrusal çarpanından biri $p$'de sıfırdır. Bu çarpan, $p$'den geçen bir $M_y \subseteq X \cap P_y$ doğrusu tanımlar. $M_y = L$ ise $\mu$, $Q_y$'yi böler ve $a(y) = b(y) = c(y) = 0$ olur. Bu yalnızca sonlu sayıda $[y] \in \mathbb{P}(K)$ için olabilir. Aksi hâlde $a, b, c$ doğrusal formları $K$ üzerinde $0$ olurdu, dolayısıyla $\ell_p$'nin $a_0\ell_p$, $b_0\ell_p$, $c_0\ell_p$ katları olurlardı. $a_0s^2 + b_0st + c_0t^2$ ikili formunun bir $p'$ sıfırı vardır ve o zaman adım 2'ye aykırı olarak $\ell_{p'} = 0$ olur. Farklı $[y]$'ler için iki $P_y$ düzlemi yalnızca $L$'de kesişir. Demek ki $X$'in sonsuz sayıda doğrusu $p$'den geçer.

*$p$'deki denklem.* $\mathbb{P}^4$'ün $x_0, \dots, x_4$ koordinatlarını $p = [1 : 0 : \dots : 0]$ olacak biçimde seçin ve şunu yazın:
$$ F = x_0^2\,\ell + x_0\,q + g $$
burada $\ell, q, g$, $x_1, \dots, x_4$ değişkenli, dereceleri $1, 2, 3$ olan formlardır. O zaman, adım 2'deki gibi, $\ell \ne 0$'dır. $p$ ve $[0 : x_1 : \dots : x_4]$'ten geçen doğru, ancak ve ancak bu noktada $\ell = q = g = 0$ ise $X$'in içindedir. Demek ki koordinatları $x_1, \dots, x_4$ olan $\mathbb{P}^3$ içindeki $\ell = 0$ düzlemi üzerinde $\bar q$ ve $\bar g$ kısıtlamalarının sonsuz sayıda ortak sıfırı vardır. İki değişkenli, ortak çarpanı olmayan iki polinomun yalnızca sonlu sayıda ortak sıfırı vardır (@prop:avar-plane-closed). Bunu düzlemin üç afin parçasında uygularız. Bundan şu çıkar: ya $\bar q = 0$'dır ya da $\bar q \ne 0$'dır ve $\bar g$ ile bir ortak çarpanı vardır.

- $m$, $x_1, \dots, x_4$'ün bir doğrusal formu olmak üzere, bunların $\bar m$ ortak doğrusal çarpanı olduğunu varsayın. O zaman $\ell$, $q$ ve $g$, $\ell = m = 0$ olan yerde sıfırdır, $F$ de öyledir. Böylece $X$, adım 1'e aykırı olarak, bir düzlem içerir.
- $\bar q$'nun indirgenemez olduğunu ve $\bar g$'yi böldüğünü varsayın. O zaman derecesi $2$ olan $r$ ve derecesi $1$ olan $m$ formlarıyla $g = \ell r + qm$ olur ve şu elde edilir:
$$ F = \ell\,(x_0^2 + r) + q\,(x_0 + m) . $$
$\ell$ ve $x_0 + m$ doğrusal formları bağımsızdır, dolayısıyla $\mathbb{P}^4$ içinde bir düzlem tanımlarlar. Onun üzerinde $x_0^2 + r$ ve $q$ formlarının bir ortak sıfırı vardır. İkinci olgu gereğince bu, pürüzsüzlükle çelişir.
- Demek ki $\bar q = 0$'dır, yani $\ell$, $q$'yu böler. Bu, $L$'nin her $p$ noktası için geçerlidir.

*$L$'nin üç noktası.* $\ell$ ve $q$'yu @eq:mrat-threefold eşitliğinden hesaplarız. $p = [1 : 0]$ için $x_0 = s$ alın. O zaman $\ell = a$ ve $q = bt + d$ olur. Demek ki $a$, $b$'yi böler. Aynı biçimde $[0 : 1]$ noktası $c$'nin $b$'yi böldüğünü gösterir. $[1 : 1]$ noktası için $t$'nin yerine $t + s$ koyun. O zaman $\ell = a + b + c$'dir ve $q$'nun $t$ içeren terimleri $(b + 2c)t$'dir. Demek ki $a + b + c$, $b + 2c$'yi böler. $a$ ile $c$ orantılıysa $a, b, c$ aynı doğrusal formun katlarıdır ve bunun olanaksız olduğunu yukarıda gördük. Demek ki $a$ ile $c$ bağımsızdır ve ikisi de $b$ doğrusal formunu böler. Bu nedenle $b = 0$'dır ve $a + c$, $2c$'yi böler. $\operatorname{char} k \ne 2$ olduğundan bu, bağımsızlıkla çelişir.

*Adım 5.* *$X$'in, $L$ ile kesişen hiçbir doğrusu üzerinde olmayan bir nokta.* Adım 4'ten, $Q_y$ indirgenemez olacak biçimde bir $y$ alın. Onun $P_y$ içindeki sıfır kümesi sonsuzdur, hiçbir doğru içermez ve $L$ ile en çok iki noktada kesişir. Demek ki bir $x \notin L$ noktası vardır. $x$'ten geçen ve $L$ ile kesişen bir $M \subseteq X$ doğrusu bulunduğunu varsayın. O zaman $M \subseteq P_y$ ve $M \ne L$'dir, dolayısıyla $M$ üzerinde $\mu Q_y = 0$ olması $M$ üzerinde $Q_y = 0$ olmasını gerektirir, bu bir çelişkidir.

*Böyle noktalardan oluşan bir açık küme.* $x = [q]$ ve $q = (u, v, y)$ olmak üzere, $\ell_p(y) = 0$ ve $D = 0$ olan $(p, x) \in L \times X$ noktalarını ele alın. Bu denklemler $p$ ve $q$'ya göre bihomojendir, dolayısıyla kapalı bir $T$ kümesi tanımlarlar. Adım 3'teki formül gereğince, $x \notin L$ için ikili, ancak ve ancak $p$ ve $x$'ten geçen doğru $X$'in içindeyse $T$'nin içindedir. @thm:mrat-complete gereğince $T$'nin $X$ içindeki görüntüsü kapalıdır ve bu adımın birinci kısmı gereğince $X$ değildir. Demek ki görüntünün $X_1$ tümleyeni açıktır ve boş değildir. $x \in L$ için $y = 0$'dır, dolayısıyla $(p, x) \in T$ olur. Bu nedenle $X_1$, $L$'nin hiçbir noktasını içermez.

*Bitiş.* $p_1, \dots, p_r$, $[0 : 1]$ noktası ve $L$'nin $\alpha_3(t) = 0$ olan $[1 : t]$ noktaları olsun. $X_2$, bütün $i$'ler için $\ell_{p_i}(y) \ne 0$ olan $x \in X_1$ noktalarının kümesi olsun. İndirgenemez $X$ kübiği bir hiperdüzlemin içinde değildir, dolayısıyla $X_2$ açıktır ve boş değildir. $x = [u : v : y] \in X_2$ olsun. $a(y)s^2 + b(y)st + c(y)t^2$ ikili formunun bir $p$ sıfırı vardır. Demek ki $\ell_p(y) = 0$'dır ve $p$, $p_i$'lerden hiçbiri değildir. Bu nedenle $\alpha_3(t) \ne 0$ olmak üzere $p = [1 : t]$'dir. $p$ ve $x$'ten geçen doğru $X$'in içinde değildir ve $[0 : v - ut : y]$ noktasını içerir. $\ell_p(y) = 0$ ve $\alpha_3(t) \ne 0$ olduğundan $y$ vektörü, $j = 1, 2$ için $\eta_j = y_j/\alpha_3(t)$ olmak üzere, adım 3'teki biçimdedir. Demek ki $\Phi(t, v - ut, \eta_1, \eta_2)$ tanımlıdır ve bu doğrunun üçüncü noktası, yani $x$'tir.

Böylece $\Phi$'nin görüntüsü, indirgenemez $X$ varyetesinin boş olmayan $X_2$ açık kümesini içerir. Demek ki $\Phi$ baskındır. $\mathbb{A}^4$, $\mathbb{P}^4$ içinde açık olduğundan $X$ varyetesi ünirasyoneldir.
:::

::: solution exr:mrat-quadric-f7
Program iki listeyi de hesaplar. `normal` fonksiyonu $\mathbb{F}_7$ üzerindeki bir noktayı, sıfırdan farklı ilk koordinatı $1$ olacak biçimde ölçekler, `Second` ise @alg:mrat-param algoritmasıdır.

```go file=examples/G7/maps/maps.go region=census
q := X(0).Mul(X(3)).Sub(X(1).Mul(X(2)))
p := []int{1, 0, 0, 0}
for _, a := range points(3, m) {
    if q.At(a)%m == 0 {
        if u := normal(a[1:], m); u != nil {
            over[[3]int(u)] = append(over[[3]int(u)], a)
        }
    }
}
for _, u := range points(2, m) {
    back[[3]int(u)] = Second(q, p, append([]int{0}, u...), m)
}
```

$m = 7$ için şunları bulur.

| düzlemin $[y : z : w]$ noktaları | sayı | her birinin üzerindeki kuadrik noktaları | $\rho$ altındaki görüntü |
|---|---|---|---|
| $w \ne 0$ | $49$ | $1$ | kuadriğin onun üzerindeki tek noktası |
| $[1 : 0 : 0]$ ve $[0 : 1 : 0]$ | $2$ | $7$ | tanımlı değil |
| $w = 0$ olan ötekiler | $6$ | $0$ | $p$ |

Elle: $w \ne 0$ için denklemin biricik çözümü $x = yz/w$'dir. $w = 0$ için denklem $yz = 0$'dır ve $x$ serbesttir. Demek ki $[1 : 0 : 0]$ ve $[0 : 1 : 0]$ üzerinde $7$'şer nokta, $[x : 1 : 0 : 0]$ ve $[x : 0 : 1 : 0]$, vardır, $w = 0$ doğrusunun öteki $6$ noktası üzerinde ise hiç nokta yoktur. $p$ noktasının görüntüsü yoktur. Kuadriğin, @ex:mrat-quadric içindeki gibi, $49 + 2 \cdot 7 + 1 = 64 = 8^2$ noktası, düzlemin ise $49 + 2 + 6 = 57$ noktası vardır. Birebir eşleme, kuadriğin $p$'den geçen iki doğrusu üzerinde ve düzlemin $w = 0$ doğrusu üzerinde bozulur.
:::

::: solution exr:mrat-segre-lean
$b' \ne 0$ olduğundan $b'_j \ne 0$ olan bir $j$ indisi vardır. $r = c\,b_j/b'_j$ koyun. O zaman bütün $i$'ler için $a'_i = c\,a_ib_j/b'_j = r\,a_i$ olur. $r$, $0$ olsaydı $a'$ de $0$ olurdu. Demek ki $r \ne 0$'dır. Simetri gereğince $b'$, $b$'nin sıfırdan farklı bir katıdır ve iki ikili aynı noktaları verir. Lean'deki ispat bunu izler. $c \ne 0$ varsayımı gerekmez, çünkü $a' \ne 0$ ve $b' \ne 0$'dan çıkar.

```lean
import Mathlib.Algebra.Field.Basic
import Mathlib.Tactic

example {k : Type*} [Field k] {a a' b b' : Fin 2 → k} (ha' : a' ≠ 0) (hb' : b' ≠ 0)
    {c : k} (h : ∀ i j, a' i * b' j = c * (a i * b j)) :
    ∃ r : k, r ≠ 0 ∧ ∀ i, a' i = r * a i := by
  obtain ⟨j, hj⟩ := Function.ne_iff.mp hb'
  have hj' : b' j ≠ 0 := by simpa using hj
  have key : ∀ i, a' i = c * b j / b' j * a i := fun i => by
    field_simp
    linear_combination h i j
  refine ⟨c * b j / b' j, fun hr => ha' ?_, key⟩
  funext i
  simp [key i, hr]
```
:::
