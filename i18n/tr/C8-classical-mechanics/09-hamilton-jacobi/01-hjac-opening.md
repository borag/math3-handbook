---
title: "Üreteç fonksiyonlar"
source: content/C8-classical-mechanics/09-hamilton-jacobi/01-hjac-opening.md
source_hash: "a8680551"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^{2n}$'nin bir kanonik dönüşümünün, birçok koşulu olan $2n$ bileşen fonksiyonu vardır. Bu kısım böyle dönüşümleri bir fonksiyondan yapar [@arnold1989, §48].

## Bir fonksiyon bir dönüşüm yapar

Bu bölümde $q = (q^1, \dots, q^n)$ ve $p = (p_1, \dots, p_n)$ eski kanonik koordinatlar, $Q = (Q^1, \dots, Q^n)$ ve $P = (P_1, \dots, P_n)$ ise yeni kanonik koordinatlardır. Demek ki burada $Q$ konfigürasyon manifoldu değildir. $p\,dq = \sum_i p_i\,dq^i$ ve $Q\,dP = \sum_i Q^i\,dP_i$ yazarız. Bütün fonksiyonlar pürüzsüzdür.

$q$ eski konumlarını ve $P$ yeni momentumlarını bağımsız değişkenler olarak alın.

::: definition def:hjac-generating-function (Üreteç fonksiyon)
$D \subseteq \mathbb{R}^n \times \mathbb{R}^n$ açık olsun ve $S(q, P)$, $D$ üzerinde şu koşulu sağlayan pürüzsüz bir fonksiyon olsun:
$$ \det\Bigl( \frac{\partial^2S}{\partial q^i\,\partial P_j} \Bigr) \ne 0 \quad \text{şurada: } D . $$ {#eq:hjac-mixed}
O zaman $S$'ye bir **kanonik dönüşümün üreteç fonksiyonu** (generating function of a canonical transformation) denir. $(q, p)$ ile $(Q, P)$ arasında ürettiği bağıntı şudur:
$$ p_i = \frac{\partial S}{\partial q^i}(q, P) , \qquad Q^i = \frac{\partial S}{\partial P_i}(q, P) . $$ {#eq:hjac-generating}
:::

::: lean def:hjac-generating-function
:::

Birinci formül $p$'yi $q$ ve $P$'den verir. Dönüşümü bulmak için onu $P$'ye göre çözer ve sonucu ikinci formülde yerine koyarız. Genel olarak bu, ancak bir noktanın yakınında mümkündür.

::: proposition prop:hjac-generating (Üreteç fonksiyonlar ve kanonik dönüşümler)
1. $S$, @def:hjac-generating-function tanımındaki gibi olsun, $(q_0, P_0) \in D$ olsun ve $p_0$ ile $Q_0$, @eq:hjac-generating ile verilsin. O zaman @eq:hjac-generating, $(q_0, p_0)$'ın bir komşuluğundan $(Q_0, P_0)$'ın bir komşuluğu üzerine bir $\Phi(q, p) = (Q, P)$ kanonik difeomorfizması tanımlar. $(q, P)$ değişkenlerinde
$$ p\,dq + Q\,dP = dS . $$ {#eq:hjac-ds}
2. $q$ ve $p = \partial S/\partial q$ değerleri, $D$'nin bütün noktaları için $P$'yi belirliyorsa $\Phi$, $\{(q, \partial S/\partial q)\}$ açık kümesinin tamamı üzerinde bir kanonik dönüşümdür.
3. Tersine, $\Phi(q, p) = (Q, P)$, $(q_0, p_0)$'ın yakınında kanonik olsun ve $\partial P/\partial p$ matrisi orada tersinir olsun. O zaman $\Phi$'nin, $(q_0, P_0)$'ın yakınında bir $S(q, P)$ üreteç fonksiyonu vardır. Bu fonksiyon bir yuvar üzerinde, eklenen bir sabit farkıyla, biriciktir.
:::

::: lean prop:hjac-generating
:::

Bunu @exr:hjac-generating alıştırmasında ispatlarsınız. Ana adım kısadır. @eq:hjac-ds denklemi yalnızca @eq:hjac-generating formüllerini yineler ve $d(dS) = 0$ olduğundan sol tarafının $d$'si $0$'dır. Demek ki $\sum_i dp_i \wedge dq^i + \sum_i dQ^i \wedge dP_i = 0$, yani $\sum_i dq^i \wedge dp_i = \sum_i dQ^i \wedge dP_i$'dir.

::: example ex:hjac-first-maps (Üç fonksiyon)
- $S = \sum_i q^iP_i$, $p = P$ ve $Q = q$'yu, yani birim dönüşümü verir.
- Bir $h$ difeomorfizmasıyla $S = \sum_i h^i(q)P_i$, $Q = h(q)$ ve $p_i = \sum_j P_j\,\partial h^j/\partial q^i$ verir. Bu, $h$'nin kotanjant yükseltmesidir (@def:cano-cotangent-lift). Demek ki konumların her değişiminin bir üreteç fonksiyonu vardır.
- $n = 1$ için $S = qP + \frac13P^3$, $p = P$ ve $Q = q + P^2$ verir. Dönüşüm $(q, p) \mapsto (q + p^2, p)$'dir; bu, @ex:cano-shears örneğindeki gibi bir sürüklenmedir. Bütün düzlem üzerinde tanımlıdır. @fig:hjac-generating onun ne yaptığını gösteriyor.
:::

::: figure fig:hjac-generating {fig=c8-hjac-generating width=0.95}
$S = qP + \frac13P^3$'ün ürettiği kanonik dönüşüm. (a) $q$ ve $p$ düzleminde karelerden oluşan bir ızgara. (b) Izgaranın görüntüsü. Her nokta $p^2$ kadar sağa gider. Boyalı hücre ile görüntüsünün alanı aynıdır: $\frac14$.
:::

## Zaman devreye girer

$S(q, P, t)$ zamana da bağlı olsun ve her $t$'de @eq:hjac-mixed geçerli olsun. O zaman @eq:hjac-generating her $t$ için bir $\Phi_t$ kanonik dönüşümü verir.

::: proposition prop:hjac-time (Yeni Hamilton fonksiyonu)
$S(q, P, t)$, $\Phi_t$'yi üretsin ve $H(q, p, t)$ bir Hamilton fonksiyonu olsun. O zaman $\Phi_t$, $H$ için Hamilton denklemlerinin çözümlerini şu fonksiyon için olan çözümlere götürür:
$$ K = H + \frac{\partial S}{\partial t} , $$ {#eq:hjac-k}
burada sağ taraf $(q, P, t)$'de alınır, sonra $(Q, P, t)$ cinsinden yazılır.
:::

::: lean prop:hjac-time
:::

Bunu @exr:hjac-time alıştırmasında ispatlarsınız.

$S$, $t$'ye bağlı değilse $K$, @prop:cano-fields önermesindeki gibi, $H$'nin yeni koordinatlardaki hâlidir.

## Dört tip

$(q, P)$ değişkenleri seçeneklerden biridir. $q$, $p$'den birini ve $Q$, $P$'den birini öteki üç yolla da alabiliriz.

::: proposition prop:hjac-types (Dört tip)
$\Phi(q, p) = (Q, P)$, $(q_0, p_0)$'ın yakınında kanonik olsun. İkinci sütundaki matris bu noktada tersinirse, bu noktanın yakınında, verilen değişkenlerin, son sütundaki formülleri sağlayan bir fonksiyonu vardır.

| Fonksiyon | Koşul | Formüller |
| --- | --- | --- |
| $S_1(q, Q)$ | $\partial Q/\partial p$ | $p = \partial S_1/\partial q$, $\;P = -\partial S_1/\partial Q$ |
| $S_2(q, P)$ | $\partial P/\partial p$ | $p = \partial S_2/\partial q$, $\;Q = \partial S_2/\partial P$ |
| $S_3(p, Q)$ | $\partial Q/\partial q$ | $q = -\partial S_3/\partial p$, $\;P = -\partial S_3/\partial Q$ |
| $S_4(p, P)$ | $\partial P/\partial q$ | $q = -\partial S_4/\partial p$, $\;Q = \partial S_4/\partial P$ |
:::

::: proof
Birinci satırı alın. $(q, p) \mapsto (q, Q)$'nun türevinin determinantı $\det(\partial Q/\partial p) \ne 0$'dır. Demek ki $(q, Q)$, noktanın yakınında koordinatlardır (@thm:inverse-function). $\Phi$ kanonik olduğundan $p\,dq - P\,dQ$ formunun türevi $-\sum dq^i \wedge dp_i + \sum dQ^i \wedge dP_i = 0$'dır. @thm:drc-poincare-lemma gereğince bu form, $(q, Q)$ koordinatlarındaki bir yuvar üzerinde, bir $S_1$ fonksiyonu için $dS_1$'dir. Öteki satırlar aynı yolla $p\,dq + Q\,dP$, $-q\,dp - P\,dQ$ ve $-q\,dp + Q\,dP$ kapalı formlarından çıkar. Bunların $p\,dq - P\,dQ$'dan farkları $d(QP)$, $-d(qp)$ ve $d(QP - qp)$'dir.
:::

::: lean prop:hjac-types
:::

- Birim dönüşümün $S_2 = qP$ ve $S_3 = -pQ$ tipleri vardır. Bir $S_1(q, Q)$ fonksiyonu yoktur, çünkü $Q = q$'dur ve $(q, Q)$ ikilisi koordinat vermez.
- $\Phi$'nin türevi birim matrise yakınsa $\partial P/\partial p$, $I$'ya yakındır ve tersinirdir. Demek ki böyle bir dönüşüm her noktanın yakınında $S(q, P)$ tipindendir. Bu yüzden $S(q, P)$ standart tipimizdir.
- $(q, p) \mapsto (p, -q)$ dönmesinin $S_1$ ve $S_4$ tipleri vardır, ama $S_2$ tipi de $S_3$ tipi de yoktur (@exr:hjac-swap).

::: pitfall pit:hjac-types (Bazı dönüşümlerin dört tipten hiçbiri yoktur)
$\mathbb{R}^4$ üzerinde birinci $(q^1, p_1)$ çiftini olduğu gibi bırakın ve ikinci çifti döndürün: $Q^2 = p_2$, $P_2 = -q^2$. Dört matristen her birinin sıfırlardan oluşan bir satırı vardır, dolayısıyla hiçbiri tersinir değildir. Yine de karma bir fonksiyon vardır; burada bu, $(q^1, q^2, P_1, Q^2)$ değişkenlerinde $q^1P_1 + q^2Q^2$'dir.
:::

Dönüşümden sonra $H$'nin yalnızca $P$'ye bağlı olduğu bir $S(q, P)$ arıyoruz. O zaman $P$ sabittir ve $Q$ sabit bir hızla artar.

::: check chk:hjac-opening
1. $n = 1$ için $S = 2qP$ hangi dönüşümü üretir?
2. $n = 1$ ve $q > 0$ üzerinde $S = \frac12P\,q^2$ olsun. Dönüşümü bulun ve kanonik olduğunu kontrol edin.
3. Küçük bir $\varepsilon$ sayısıyla $S = \sum_i q^iP_i + \varepsilon G(q, P)$ olsun. $Q - q$ ve $P - p$'yi $\varepsilon$'a göre birinci mertebeden bulun. Bu formülleri nerede gördünüz?
:::
