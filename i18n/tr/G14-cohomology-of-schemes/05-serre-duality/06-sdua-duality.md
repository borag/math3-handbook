---
title: "Dualite teoremi"
source: content/G14-cohomology-of-schemes/05-serre-duality/06-sdua-duality.md
source_hash: "f06ab265"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün derecelerde dualite

$X$, bir $k$ cismi üzerinde, boyutu $n$, dualleyici demeti $\omega^\circ_X$ ve izi $\operatorname{tr}$ olan boş olmayan bir projektif şema olsun. $X$ üzerindeki bir $\mathcal{F}$ koherent demeti ve $i \geq 0$ için @eq:sdua-action etkisi şu doğrusal dönüşümü verir:
$$ \theta^i_{\mathcal{F}} : \operatorname{Ext}^i_X(\mathcal{F}, \omega^\circ_X) \to H^{n-i}(X, \mathcal{F})^\vee , \qquad \theta^i_{\mathcal{F}}(\alpha)(\beta) = \operatorname{tr}(\alpha_\ast(\beta)) . $$ {#eq:sdua-theta}
Dualleyici demetin tanımı gereğince $\theta^0_{\mathcal{F}}$ birebir örtendir. Bütün $\theta^i_{\mathcal{F}}$'ler ne zaman birebir örtendir?

::: theorem thm:sdua-duality (Projektif şemalar üzerinde dualite) {lean="none: not in Mathlib at the pinned version"}
$k$ bir cisim ve $X$, $P = \mathbb{P}^N_k$'nin, boyutu $n$ olan boş olmayan bir kapalı alt şeması olsun; $\mathcal{O}_X(1) = \mathcal{O}_P(1)|_X$ olsun. Aşağıdaki koşullar denktir.

1. Bütün $i \geq 0$'lar ve $X$ üzerindeki bütün $\mathcal{F}$ koherent demetleri için $\theta^i_{\mathcal{F}}$ dönüşümleri birebir örtendir.
2. Her $i < n$ ve bütün büyük $q$'lar için $H^i(X, \mathcal{O}_X(-q)) = 0$'dır.
3. $X$ şeması Cohen-Macaulay'dir ve bütün indirgenemez bileşenlerinin boyutu $n$'dir.
:::

Koşullar geçerli ise **projektif şemalar için Serre dualitesi** (Serre duality for projective schemes) elde ederiz: $\operatorname{Ext}^i_X(\mathcal{F}, \omega^\circ_X) \cong H^{n-i}(X, \mathcal{F})^\vee$ doğal izomorfizmaları. Sonlu ranklı yerel serbest bir $\mathcal{E}$ demeti için bunlar şu biçimi alır:
$$ H^i(X, \mathcal{E}^\vee \otimes \omega^\circ_X) \cong H^{n-i}(X, \mathcal{E})^\vee , $$ {#eq:sdua-serre}
Bunu @prop:sdua-ext-rules önermesinin 3. maddesi verir.

::: proof
Planın dört satırı vardır.

- 1'den 2'ye: $H^i(X, \mathcal{O}_X(-q))$'yu $\omega^\circ_X(q)$'nun bir kohomoloji grubunun duali olarak yazın ve sıfırlanmayı kullanın.
- 2 ile 3 arasında: $P$ üzerinde aynı grup, burgulanmış bir $\mathcal{E}xt^{N-i}(\mathcal{O}_X, \omega_P)$ demetinin kesitlerinin dualidir. Demek ki 2. koşul bu demetlerin $0$ olduğunu söyler.
- Bunların kapalı noktalardaki sapları, @thm:sdua-cm-ext testindeki modüllerdir.
- 3'ten 1'e: dereceyi $\mathbb{P}^n$ üzerindeki gibi kaydırın.

*1'den 2'ye.* $i < n$ olsun. $H^i(X, \mathcal{O}_X(-q))$ uzayı $\operatorname{Ext}^{n-i}_X(\mathcal{O}_X(-q), \omega^\circ_X) = H^{n-i}(X, \omega^\circ_X(q))$'nun dualidir. $n - i > 0$ olduğundan bu, @thm:sfin-serre gereğince büyük $q$ için $0$'dır.

*2. koşul $P$ üzerinde ne söyler?* $r = N - n$ olsun. $i < n$ ve bütün büyük $q$'lar için @thm:sdua-projective-space ve @prop:sdua-ext-twist şunu verir:
$$ H^i(X, \mathcal{O}_X(-q))^\vee \cong \operatorname{Ext}^{N-i}_P(\mathcal{O}_X(-q), \omega_P) \cong H^0\bigl(P, \mathcal{E}xt^{N-i}(\mathcal{O}_X, \omega_P)(q)\bigr) . $$ {#eq:sdua-dual-ext}
Büyük $q$ için sağdaki demet global üreteçlidir. Demek ki 2. koşul ancak ve ancak $r < j \leq N$ için $\mathcal{E}xt^j(\mathcal{O}_X, \omega_P) = 0$ ise geçerlidir. Bir koherent demetin desteği kapalıdır ve $P$'nin boş olmayan kapalı bir alt kümesi kapalı bir nokta içerir (@prop:mph-closed-points). Demek ki testi $X$'in kapalı $x$ noktalarında yapabiliriz. $A = \mathcal{O}_{P, x}$, boyutu $N$ olan bir düzenli yerel halka, $B = \mathcal{O}_{X, x}$ olsun. $\omega_P$ demeti tersinirdir, dolayısıyla @cor:sdua-ext-coherent gereğince $x$'teki sap $\operatorname{Ext}^j_A(B, A)$'dır. $j > N$ için bu, $s = 0$ ile @thm:sdua-cm-ext gereğince zaten $0$'dır. Demek ki 2. koşul ancak ve ancak $X$'in her kapalı $x$ noktasında şu geçerli ise geçerlidir:
$$ \operatorname{Ext}^j_A(B, A) = 0 \quad \text{şunların hepsi için: } j > N - n . $$ {#eq:sdua-local-test}

*2'den 3'e.* @thm:sdua-cm-ext gereğince @eq:sdua-local-test koşulu $B$ üzerinde uzunluğu $n$ olan bir düzenli dizi verir. $\dim B \leq n$ olduğundan $B$ halkası, boyutu $n$ olan bir Cohen-Macaulay halkasıdır. Demek ki @prop:sdua-cm-rules önermesinin 5. maddesi gereğince $X$ Cohen-Macaulay'dir. $Z$, $X$'in bir bileşeni, $x$ de $Z$'nin kapalı bir noktası olsun. $\mathcal{O}_{Z, x}$ halkası, $B$'nin bir minimal asala göre bölüm halkasıdır ve boyutu @prop:sdua-cm-rules önermesinin 2. maddesi gereğince $n$'dir. Demek ki $\dim Z = n$'dir.

*3'ten 1'e.* $x$, $X$'in bir $Z$ bileşeni üzerindeki kapalı bir noktası olsun. O zaman @prop:nlst-catenary gereğince $\dim\mathcal{O}_{Z, x} = \dim Z = n$'dir. Demek ki $\dim B = n$'dir ve @thm:sdua-cm-ext, @eq:sdua-local-test koşulunu verir. Dolayısıyla 2. koşul geçerlidir. Şimdi $i$ üzerinde tümevarımla, bütün $\mathcal{F}$'ler için $\theta^i_{\mathcal{F}}$'nin birebir örten olduğunu gösteririz. $i = 0$ durumunu biliyoruz. $i \geq 1$ olsun. @thm:qcoh-serre gereğince her büyük $q$ için örten bir $\mathcal{E} = \mathcal{O}_X(-q)^s \to \mathcal{F}$ morfizması vardır. $\mathcal{K}$ bunun çekirdeği olsun. Büyük $q$ için @thm:sfin-serre gereğince $\operatorname{Ext}^i_X(\mathcal{E}, \omega^\circ_X) = H^i(X, \omega^\circ_X(q))^s = 0$ ve 2. koşul gereğince $H^{n-i}(X, \mathcal{E}) = 0$'dır. Demek ki
$$ \begin{array}{ccccccc} \operatorname{Ext}^{i-1}(\mathcal{E}, \omega^\circ_X) & \to & \operatorname{Ext}^{i-1}(\mathcal{K}, \omega^\circ_X) & \to & \operatorname{Ext}^i(\mathcal{F}, \omega^\circ_X) & \to & 0 \\ H^{n-i+1}(\mathcal{E})^\vee & \to & H^{n-i+1}(\mathcal{K})^\vee & \to & H^{n-i}(\mathcal{F})^\vee & \to & 0 \end{array} $$
diyagramının satırları tamdır. Soldaki karesi değişmelidir, sağdaki karesi ise @lem:sdua-product gereğince işaret farkıyla değişmelidir. $\theta^{i-1}_{\mathcal{E}}$ ve $\theta^{i-1}_{\mathcal{K}}$ dönüşümleri tümevarım gereğince birebir örtendir. Demek ki $\theta^i_{\mathcal{F}}$ birebir örtendir.
:::

İspat, $X$'in geometrisinin işe nasıl karıştığını gösterir. $j < r$ olan $\mathcal{E}xt^j(\mathcal{O}_X, \omega_P)$ demetleri, boyutu $n$ olan her $X$ için $0$'dır (@lem:sdua-low-ext). $j > r$ olanlar ancak ve ancak 3. koşul geçerli ise $0$'dır ve o zaman geriye bir demet kalır (@fig:sdua-embedding).

::: figure fig:sdua-embedding {fig=g14-sdua-embedding width=0.95}
Boyutu $n$ olan bir $X \subseteq \mathbb{P}^N$ şeması ve $\mathcal{E}xt^j(\mathcal{O}_X, \omega_P)$ demetleri. İçi dolu bir nokta, $0$ olmayan bir demettir. Saf boyutlu bir Cohen-Macaulay şeması için yalnızca $j = r$ yeri doludur. $\mathbb{P}^4$'teki iki düzlem için bir yer daha, $j = 3$ doludur.
:::

::: example ex:sdua-planes-again (İki düzlem, son kez)
Kısım 5.1'in iki $X \subset \mathbb{P}^4_k$ düzlemi için 2. koşul @eq:sdua-planes-numbers gereğince geçerli değildir. Demek ki $X$'in Cohen-Macaulay olmadığını daha $h^1(\mathcal{O}_X(-q))$ sayıları bile gösterir. $\mathbb{P}^3$'teki iki düzlem bir hiperyüzey oluşturur ve orada dualite geçerlidir.
:::

## Birinci derecede sıfırlanma

Cohen-Macaulay olmayan bir şemada da dualitenin bir parçası vardır. Yerel halkalar uzunluğu $2$ olan düzenli diziler içeriyorsa $H^0$ ve $H^1$ grupları iyi davranır. Normal şemalar için durum böyledir.

::: corollary cor:sdua-enriques-severi (Enriques-Severi-Zariski lemması) {lean="none: not in Mathlib at the pinned version"}
$X$, $\mathbb{P}^N_k$'nin, her kapalı $x$ noktasında $\mathcal{O}_{X, x}$'in maksimal ideali uzunluğu $2$ olan bir düzenli dizi içerecek biçimde bir kapalı alt şeması olsun. Örneğin $X$ normal ve bütün bileşenlerinin boyutu en az $2$ olsun. $\mathcal{E}$, $X$ üzerinde sonlu ranklı yerel serbest bir demet olsun. O zaman bütün büyük $q$'lar için $H^0(X, \mathcal{E}(-q)) = H^1(X, \mathcal{E}(-q)) = 0$'dır.
:::

::: proof
Örnek, @prop:sdua-cm-rules önermesinin 4. maddesidir. $P = \mathbb{P}^N_k$ ve $i \in \{0, 1\}$ olsun. @eq:sdua-dual-ext içindeki gibi, büyük $q$ için $H^i(X, \mathcal{E}(-q))$ grubu $H^0(P, \mathcal{E}xt^{N-i}(\mathcal{E}, \omega_P)(q))$'nun dualidir. Kapalı bir $x \in X$ noktasında bu $\operatorname{Ext}$ demetinin sapı, $A = \mathcal{O}_{P, x}$ ve $B = \mathcal{O}_{X, x}$ ile $\operatorname{Ext}^{N-i}_A(B, A)$'nın sonlu bir kuvvetidir. $N - i > N - 2$ olduğundan $s = 2$ ile @thm:sdua-cm-ext gereğince $0$'dır. Demek ki demet $0$'dır.
:::

Bu, **Enriques-Severi-Zariski lemması**dır (lemma of Enriques, Severi and Zariski). Geometrik bir soruyu cevaplar: bir yüzeyin bir düzlem kesiti iki parçaya ayrılabilir mi (@fig:sdua-connected)?

::: corollary cor:sdua-connected (Bol bölenler bağlantılıdır) {lean="none: not in Mathlib at the pinned version"}
$X$, bir $k$ cismi üzerinde, boyutu en az $2$ olan bağlantılı ve normal bir projektif şema olsun. $D$, $X$ üzerinde, $\mathcal{O}_X(D)$ bol olacak biçimde boş olmayan bir efektif Cartier böleni olsun. O zaman $D$ bağlantılıdır.
:::

::: proof
$X$ şeması Noether ve bağlantılıdır. Birden çok bileşeni olsaydı bunlardan ikisi bir noktada kesişirdi ve oradaki yerel halkanın iki minimal asalı olurdu. Ama yerel halkalar tamlık bölgeleridir. Demek ki $X$ bir tamlık şemasıdır. @cor:sfin-functions gereğince $K = H^0(X, \mathcal{O}_X)$ bir cisimdir. @thm:lbd-ample gereğince $a \geq 1$ olan bir $\mathcal{O}_X(aD)$ kuvveti çok boldur: $X$'in bir $\mathbb{P}^N_k$'ye bir daldırması için $\mathcal{O}_X(1)$'dir ve $X$, $k$ üzerinde has olduğundan bu daldırma kapalıdır (@prop:vlc-image). @cor:sdua-enriques-severi sonucunda, $\mathcal{E} = \mathcal{O}_X$ ile, bu daldırmayı kullanırız. Demek ki bir $q \geq 1$ için $H^1(X, \mathcal{O}_X(-qaD)) = 0$'dır. $D' = qaD$ olsun; bu, noktaları $D$'ninkilerle aynı olan bir kapalı alt şemadır. $0 \to \mathcal{O}_X(-D') \to \mathcal{O}_X \to \mathcal{O}_{D'} \to 0$ dizisi, $K \to H^0(D', \mathcal{O}_{D'})$'nün örten olduğunu gösterir. $H^0(D', \mathcal{O}_{D'})$ halkası $0$ değildir, dolayısıyla $K$ cismine izomorftur. $D'$, boş olmayan, açık ve kapalı iki parçanın ayrık birleşimi olsaydı bu halka $0$'dan ve $1$'den farklı bir idempotent içerirdi (@prop:lrs-idempotents).
:::

::: figure fig:sdua-connected {fig=g14-sdua-connected width=0.95}
Solda: bir yüzeyin bir düzlemle kesiti bol bir bölendir, dolayısıyla bağlantılıdır. Sağda: $\mathbb{P}^1 \times \mathbb{P}^1$'in birinci çarpan üzerindeki iki lifi, iki parçalı bir bölen oluşturur. Bu bölen bol değildir.
:::

::: example ex:sdua-two-fibres (Bolluk neden gereklidir?)
$X = \mathbb{P}^1_k \times \mathbb{P}^1_k$ üzerinde $D$, birinci çarpanın iki rasyonel noktası üzerindeki liflerin toplamı olsun (@fig:sdua-connected, sağ). İki parçası vardır. Burada $\mathcal{O}_X(-qD)$, $\mathcal{O}(-2q)$'nun birinci çarpandan geri çekmesidir. @thm:cech-kunneth gereğince $h^1(\mathcal{O}_X(-qD)) = h^1(\mathcal{O}(-2q)) = 2q - 1$'dir. Bu sayılar büyür ve sıfır olmaz. Demek ki $\mathcal{O}_X(D)$ bol değildir.
:::

Eğriler için ifade basit bir nedenle yanlıştır: bir eğri üzerindeki bol bir bölenin birçok noktası olabilir. Lemmadaki birinci koşul, yani uzunluğu $2$ olan bir düzenli dizi, eğrileri dışarıda bırakır.

::: check chk:sdua-duality

1. $X$, $\mathbb{P}^3_k$'de bir doğru ile bir noktanın ayrık birleşimi olsun. 3. koşulun hangi parçası bozulur? 2. koşuldaki hangi grup $0$ değildir?
2. $X$, $k$ üzerinde pürüzsüz bir projektif yüzey ve $\mathcal{L}$, $X$ üzerinde tersinir bir demet olsun. $\omega^\circ_X$ cinsinden, hangi gruplar $H^0(X, \mathcal{L})$, $H^1(X, \mathcal{L})$ ve $H^2(X, \mathcal{L})$'nin dualidir?
3. $\mathbb{P}^2_k$'de farklı iki doğru her zaman kesişir. Bunu @cor:sdua-connected sonucundan çıkarın.
:::
