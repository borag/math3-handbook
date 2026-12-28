---
title: Bir sözlük
source: content/F14-monoidal-categories/11-tannakian-categories/06-tnag-dictionary.md
source_hash: "82f12773"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{SL}_2$ grubunun $\mathbb{C}$ üzerinde sonsuz sayıda indirgenemez temsili vardır. Ama bütün temsiller düzlemden tensör çarpımları, toplamlar ve alt bölümlerle kurulabilir. Grubun bir özelliğini kategorisinde nasıl görürsünüz?

Bu kısımda $G$, herhangi bir $K$ cismi üzerinde bir afin grup şemasıdır, $A = \mathcal{O}(G)$'dir, bütün temsiller sonlu boyutludur ve $\langle V \rangle$, @sec:tnag-coalgebra kısmındaki gibidir. Ana araç, matris katsayılarının $C(V)$ uzayıdır.

::: lemma lem:tnag-coefficients (Alt bölümlere katsayılar karar verir)
$V$ ve $W$, $G$'nin temsilleri olsun.

1. $W$ ancak ve ancak $C(W) \subseteq C(V)$ ise $\langle V \rangle$'nin içindedir.
2. $C(V \oplus W) = C(V) + C(W)$ ve $C(V^*) = S(C(V))$ olur. $C(V \otimes W)$ uzayı, çarpımların gerdiği $C(V) \, C(W)$ uzayıdır.
3. $A$'nın her sonlu alt kümesi, bir $U$ temsili için $C(U)$'nun içindedir.
:::

::: proof
*Madde 1.* Bir $V^m$ toplamının katsayıları $V$'ninkilerdir. Bir alt komodülün bir tabanını genişleten bir tabanda, alt komodülün ve bölümün katsayıları bütün komodülün katsayıları arasındadır. Demek ki $W \in \langle V \rangle$ için $C(W) \subseteq C(V)$ olur. Tersine $D = C(V)$ için $C(W) \subseteq D$ olsun. O zaman $V$ ve $W$, sonlu boyutlu $D$ kocebiri üzerinde komodüllerdir. @prop:rphf-dual-modules gereğince bunlar, aynı alt modüllerle, $D^*$ cebiri üzerinde modüllerdir. $V$ üzerinde $0$ olarak etki eden bir $a \in D^*$ için $V$'nin bütün katsayılarında $a(c_{ij}) = 0$ olur, dolayısıyla $a = 0$'dır. Buna göre $a \mapsto (a e_1, \dots, a e_n)$ birebir bir $D^* \to V^n$ modül dönüşümüdür. $W$ modülü bir $(D^*)^m$'nin bir bölümüdür, dolayısıyla $V^{nm}$'nin bir alt bölümüdür.

*Madde 2.* Birinci iddia bir tabanda görülür. Öbür ikisi @prop:rphf-comodule-tensor içindeki formüllerdir.

*Madde 3.* @thm:rphf-finiteness gereğince küme, $A$'nın sonlu boyutlu bir $U$ alt komodülünün içindedir ve @eq:tnag-regular-coefficients gereğince $U \subseteq C(U)$ olur.
:::

::: proposition prop:tnag-finite (Sonlu gruplar)
$G$ ancak ve ancak bir $V$ temsili için $\operatorname{Rep}_K(G) = \langle V \rangle$ ise sonludur, yani $A$'nın boyutu sonludur.
:::

::: proof
$A$ sonlu boyutluysa $V = A$ düzenli temsilini alın. O zaman @eq:tnag-regular-coefficients gereğince $V \subseteq C(V)$ olur, dolayısıyla $C(V) = A$'dır ve @lem:tnag-coefficients içindeki madde 1 iddiayı verir. Tersine $\operatorname{Rep}_K(G) = \langle V \rangle$ olsun. Madde 1 ve 3 gereğince $A$'nın her elemanı $C(V)$'nin içindedir; $C(V)$ ise sonlu boyutludur.
:::

## Tensör üreteçleri

::: definition def:tnag-tensor-generator (Tensör üreteci)
$\mathcal{C}$ bir nötr Tannaka kategorisi olsun. Her nesne, $m, n \geq 0$ olmak üzere $X^{\otimes m} \otimes (X^*)^{\otimes n}$ nesnelerinin sonlu bir direkt toplamının bir alt bölümüyse bir $X$ nesnesine $\mathcal{C}$'nin bir **tensör üreteci** (tensor generator) denir.
:::

::: proposition prop:tnag-algebraic (Tensör üreteçleri sadık temsillerdir)
$G$'nin bir $V$ temsili ancak ve ancak @def:tnag-faithful anlamında sadıksa $\operatorname{Rep}_K(G)$'nin bir tensör üretecidir. Demek ki $G$ ancak ve ancak $\operatorname{Rep}_K(G)$'nin bir tensör üreteci varsa cebirseldir.
:::

::: proof
$N \geq 0$ için $E_N$, $m, n \leq N$ olan bütün $V^{\otimes m} \otimes (V^*)^{\otimes n}$'lerin direkt toplamı olsun. Bir $W$ temsili ancak ve ancak bir $N$ için $W \in \langle E_N \rangle$ ise böyle tensör çarpımlarının sonlu bir toplamının bir alt bölümüdür. @lem:tnag-coefficients gereğince bu, $C(W) \subseteq C(E_N)$ demektir ve $C(E_N) = \sum_{m, n \leq N} C(V)^m \, S(C(V))^n$ olur. Bu uzaylar $N$ ile büyür. $A$ değişmeli olduğundan birleşimleri, $C(V)$ ve $S(C(V))$'nin ürettiği alt cebirdir. @lem:tnag-faithful gereğince bu, $\mathcal{O}(\operatorname{GL}_V)$'nin görüntüsüdür.

$V$ sadıksa birleşim $A$'dır. Her $C(W)$ sonlu boyutludur, dolayısıyla bir $C(E_N)$'nin içindedir ve $V$ bir tensör üretecidir. Tersine $V$ bir tensör üreteci ve $f \in A$ olsun. @lem:tnag-coefficients içindeki madde 3 gereğince bir $W$ için $f \in C(W)$ olur, dolayısıyla $f$ birleşimin içindedir. Buna göre $\mathcal{O}(\operatorname{GL}_V) \to A$ örtendir. Son iddia, @thm:tnag-algebraic içindeki madde 1 ile çıkar.
:::

::: example ex:tnag-generators (Üç tensör üreteci)
1. $K^2$ düzlemi $\operatorname{SL}_2$ için bir tensör üretecidir, çünkü $a, b, c, d$, $\mathcal{O}(\operatorname{SL}_2)$'yi üretir. Dualin matris katsayıları işaret farkıyla aynıdır. Demek ki her temsil, $V^{\otimes m}$ kuvvetlerinin bir toplamının bir alt bölümüdür.
2. $\mathbb{G}_m$ için derecesi 1 olan doğru bir tensör üretecidir. Burada negatif dereceler için dual gereklidir.
3. @eq:tnag-unipotent içindeki düzlemin katsayıları $1$ ve $x$'tir. Her cisim üzerinde $\mathbb{G}_a$ için bir tensör üretecidir.
:::

## Homomorfizmalar

$G'$ başka bir afin grup şeması ve $A' = \mathcal{O}(G')$ olsun. Bir $f \colon G \to G'$ homomorfizması, $G'$'nün bir $V$ temsilini, $G$'nin aynı uzay üzerindeki bir $f^* V$ temsiline çevirir: $g$, $f(g)$ olarak etki eder. $\varphi \colon A' \to A$ cinsinden koetki $(1 \otimes \varphi) \circ \rho$'dur. Demek ki $C(f^* V) = \varphi(C(V))$ olur.

::: proposition prop:tnag-homomorphisms (Homomorfizmalar ve funktörler)
$\omega$ ve $\omega'$, $\operatorname{Rep}_K(G)$ ve $\operatorname{Rep}_K(G')$'nün unutkan funktörleri olsun.

1. Monoidal funktörler olarak $\omega \circ F = \omega'$ olan her $K$-doğrusal, güçlü monoidal, simetrik $F \colon \operatorname{Rep}_K(G') \to \operatorname{Rep}_K(G)$ funktörü, tam olarak bir $f \colon G \to G'$ homomorfizması için $f^*$'dır.
2. $f$ ancak ve ancak $G$'nin her temsili, $G'$'nün bir $V$ temsili için $f^* V$'nin bir alt bölümü ise bir kapalı gömmedir.
3. $\varphi$ ancak ve ancak $G'$'nün her $V$ temsili için $f^* V$'nin her alt temsili $V$'nin de bir alt temsili ise birebirdir. Bu durumda $f^*$ tamdır.
:::

::: proof
*Madde 1.* $g \in G(R)$ olsun. $g$'nin $\omega(F(V)) \otimes R = \omega'(V) \otimes R$ uzayları üzerindeki etkileri, $\omega'_R$'nin bir monoidal doğal otomorfizmasını oluşturur. @thm:tnag-recover gereğince bunlar tam olarak bir $f(g) \in G'(R)$'nin etkileridir. $f$ dönüşümü çarpımları korur ve $R$'ye göre doğaldır. Demek ki bir homomorfizmadır ve $F = f^*$ olur.

*Madde 2.* $\varphi$ örten ve $W$, $G$'nin bir temsili olsun. Sonlu boyutlu $C(W)$ uzayı, sonlu boyutlu bir $D$ alt uzayı için $\varphi(D)$'nin içindedir ve @lem:tnag-coefficients gereğince $G'$'nün bir $U$ temsili için $D \subseteq C(U)$ olur. Demek ki $C(W) \subseteq C(f^* U)$'dur ve $W$, $(f^* U)^m = f^*(U^m)$'nin bir alt bölümüdür. Tersine $A$'nın her elemanı bir $C(W)$'nin içindedir. $W$, $f^* V$'nin bir alt bölümüyse $C(W) \subseteq \varphi(C(V))$ olur. Demek ki $\varphi$ örtendir.

*Madde 3.* $\varphi$ birebir olsun ve onu bir kapsama olarak görün. $U \subseteq V$, $G$ için bir alt temsil olsun. O zaman $\rho(U) \subseteq (U \otimes A) \cap (V \otimes A') = U \otimes A'$ olur, dolayısıyla $U$, $G'$ için bir alt temsildir. $h \colon V \to W$, $G$'nin temsillerinin bir dönüşümü ise grafiği, $f^*(V \oplus W)$'nin bir alt temsilidir. Demek ki bu grafik $G'$ için de bir alt temsildir ve $h$, $G'$'nün temsillerinin bir dönüşümüdür. Buna göre $f^*$ tamdır.

Tersine alt temsiller üzerindeki koşulu varsayın ve $b \in \ker \varphi$ olsun. $D \subseteq A'$, $b \in D$ olan sonlu boyutlu bir alt komodül olsun. $\varphi \colon f^* D \to A$ dönüşümü, $G$'nin temsillerinin düzenli temsile giden bir dönüşümüdür, çünkü $\Delta \circ \varphi = (\varphi \otimes 1)(1 \otimes \varphi) \Delta$ olur. Demek ki $J$ çekirdeği $f^* D$'nin bir alt temsilidir. Koşul gereğince $\Delta(J) \subseteq J \otimes A'$ olur. $\varepsilon = \varepsilon \circ \varphi$, $J$ üzerinde $0$ olduğundan $b = (\varepsilon \otimes 1) \Delta(b) = 0$ elde ederiz.
:::

Birebir bir $\varphi$ gruplar için ne demektir? O zaman $A$, $A'$ üzerinde sadık düzdür. Sonlu üreteçli cebirler için [@milne2017] içinde bir ispat vardır; bu kitap, daha fazlası için [@waterhouse1979] ve [@takeuchi1972] kaynaklarına gönderme yapar. Demek ki $f$ bir *bölüm dönüşümü*dür: her $g' \in G'(R)$ için $R$ üzerinde sadık düz bir $R'$ cebiri ve $G(R')$'nün, $g'$'nün $G'(R')$ içindeki görüntüsüne giden bir elemanı vardır. Bunu ispatsız ifade ediyoruz ve kullanmıyoruz. $\mathbb{G}_m \to \mathbb{G}_m$, $t \mapsto t^2$ için $\varphi(x) = x^2$ dönüşümü birebirdir. $2 \in \mathbb{Q}^\times$ noktası $\mathbb{Q}$ içinde bir kare değildir, $R' = \mathbb{Q}(\sqrt{2})$ içinde ise bir karedir.

::: check chk:tnag-dictionary
1. $f \colon 1 \to G$, aşikâr gruptan gelen homomorfizma olsun. @prop:tnag-homomorphisms içindeki madde 2 ve 3 bunun hakkında ne söyler?
2. Derecesi $n$ olan doğru hangi $n$'ler için $\mu_6$'nın bir tensör üretecidir?
:::
