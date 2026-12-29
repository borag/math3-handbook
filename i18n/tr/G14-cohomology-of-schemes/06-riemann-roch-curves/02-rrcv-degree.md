---
title: "Derece"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/02-rrcv-degree.md
source_hash: "034f20c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eğriler ve dereceler

Bu bölümde bir $k$ cismi üzerindeki bir *eğri*, $k$ üzerinde, bütün indirgenemez bileşenlerinin boyutu $1$ olan boş olmayan bir projektif şemadır. İndirgenebilir ya da tekil olabilir, indirgenmiş olmayabilir ve gömülü noktaları olabilir. Her ifade, hangi başka özelliklere ihtiyacı olduğunu söyler. Başka bir şey söylemezsek bir eğrinin bir $P$ *noktası* kapalı bir noktadır ve $\deg P = [\kappa(P) : k]$ onun derecesidir. Bu sayı sonludur (@prop:mph-closed-points).

Kısım 6.1'de $n$ sayısı, izin verdiğimiz kutbun mertebesiydi. @eq:rrcv-opening-euler gereğince aynı zamanda $\chi(\mathcal{O}_C(nP)) - \chi(\mathcal{O}_C)$'dir. Bu fark, her eğri üzerindeki her doğru demeti için anlamlıdır.

::: definition def:rrcv-degree (Derece) {lean="none: Mathlib has no Euler characteristic of a coherent sheaf"}
$C$, bir $k$ cismi üzerinde bir eğri olsun.

1. $C$ üzerindeki bir $\mathcal{L}$ tersinir demetinin derecesi, yani **eğri üzerindeki tersinir demetin derecesi** (degree of an invertible sheaf), $\deg\mathcal{L} = \chi(\mathcal{L}) - \chi(\mathcal{O}_C)$ tam sayısıdır.
2. $C$ üzerindeki bir $\mathcal{E}$ vektör demeti, yani rankı $r$ olan yerel serbest bir demet için **vektör demetinin derecesi** (degree of a vector bundle), $\deg\mathcal{E} = \chi(\mathcal{E}) - r\chi(\mathcal{O}_C)$'dir.
:::

$\mathbb{P}^1_k$ üzerinde $\deg\mathcal{O}(m) = (m + 1) - 1 = m$ elde ederiz (@cor:cpsp-numbers). Demek ki tanım, $\mathbb{P}^1$ için @def:cpsp-splitting-type tanımındakiyle uyuşur. Derecesi $d$ olan bir $X$ düzlem eğrisi için, denkleminin dizisi gereğince, $m$'ye göre polinomlar olarak $\chi(\mathcal{O}_X(m)) = \binom{m+2}{2} - \binom{m+2-d}{2}$'dir. Demek ki
$$ \deg\mathcal{O}_X(1) = 2 - (2 - d) = d . $$ {#eq:rrcv-plane-degree}
Bir $K/k$ cisim genişlemesi dereceyi değiştirmez, çünkü $\chi$'yi değiştirmez (@prop:sfin-euler). Ama derece $k$'ye bağlıdır: $\mathbb{C}$ üzerindeki bir eğriyi $\mathbb{R}$ üzerinde bir eğri olarak görürsek onun üzerindeki bütün dereceler iki katına çıkar. Tanım gereğince
$$ \chi(\mathcal{E}) = \deg\mathcal{E} + r\chi(\mathcal{O}_C) . $$ {#eq:rrcv-euler}
Bu, Riemann-Roch teoreminin bir yarısıdır. İçerik, dereceyi kohomoloji olmadan hesaplayan kurallardadır.

Birinci kural için $C_1, \dots, C_s$, @fig:rrcv-degree resmindeki gibi, indirgenmiş yapılarıyla, $C$'nin indirgenemez bileşenleri ve $\eta_j$, $C_j$'nin jenerik noktası olsun. $\mathcal{O}_{C, \eta_j}$ yerel halkasının boyutu $0$'dır, dolayısıyla sonlu üreteçli bütün modüllerinin uzunluğu sonludur.

::: figure fig:rrcv-degree {fig=g14-rrcv-degree width=0.9}
İki noktada kesişen iki bileşeni olan bir eğri. Üzerindeki bir doğru demetinin her bileşen üzerinde bir derecesi vardır ve derecesi bunların toplamıdır. Noktalar, bir kesitin katlılıklarıyla birlikte sıfırlarıdır.
:::

::: theorem thm:rrcv-degree (Derece için kurallar) {lean="none: Mathlib has no Euler characteristic of a coherent sheaf"}
$C$, bir $k$ cismi üzerinde bir eğri, $\mathcal{E}$ ve $\mathcal{E}'$ de $C$ üzerinde rankları $r$ ve $r'$ olan yerel serbest demetler olsun.

1. $C$ üzerindeki her $\mathcal{G}$ koherent demeti için
$$ \chi(\mathcal{G} \otimes \mathcal{E}) = r\chi(\mathcal{G}) + \sum_{j=1}^s \ell(\mathcal{G}_{\eta_j})\deg(\mathcal{E}|_{C_j}) . $$ {#eq:rrcv-twist}

2. $m_j = \ell(\mathcal{O}_{C, \eta_j})$ katlılıklarıyla $\deg\mathcal{E} = \sum_{j=1}^s m_j\deg(\mathcal{E}|_{C_j})$'dir.
3. $\deg(\mathcal{E}' \otimes \mathcal{E}) = r\deg\mathcal{E}' + r'\deg\mathcal{E}$'dir. Özel olarak $\deg : \operatorname{Pic} C \to \mathbb{Z}$ bir grup homomorfizmasıdır.
4. Derece toplamsaldır: yerel serbest demetlerin bir $0 \to \mathcal{E}_1 \to \mathcal{E}_2 \to \mathcal{E}_3 \to 0$ tam dizisi $\deg\mathcal{E}_2 = \deg\mathcal{E}_1 + \deg\mathcal{E}_3$'ü verir.
5. $C$ üzerindeki bir $D$ efektif Cartier böleninin desteği, kapalı noktaların sonlu bir kümesidir ve
$$ \deg\mathcal{O}_C(D) = \dim_k\Gamma(D, \mathcal{O}_D) = \sum_{P \in D} \ell(\mathcal{O}_{D, P})\deg P . $$ {#eq:rrcv-degree-divisor}
:::

::: proof

1. Dévissage kullanırız. $\mathcal{C}$, @eq:rrcv-twist eşitliğinin geçerli olduğu $\mathcal{G}$ koherent demetlerinin sınıfı olsun. $\mathcal{E}$ ile tensörlemek tamdır; $\chi$ ve uzunluk toplamsaldır (@prop:sfin-euler, @thm:flen-length-additive). Demek ki iki taraf da kısa tam dizilerde toplamsaldır ve $\mathcal{C}$, @lem:sfin-devissage lemmasının (a) koşulunu sağlar. (b) koşulu için $Z$, $C$'nin, tamlık şeması olan bir kapalı alt şeması olsun. Ya kapalı bir $P$ noktasıdır ya da $C_j$'lerden biridir.

   $Z = P$ için $\kappa(P)$ gökdelen demetini alın. $\kappa(P) \otimes \mathcal{E} \cong \kappa(P)^r$'dir ve $\eta_j$'lerdeki bütün saplar $0$'dır. Demek ki iki taraf da $r\deg P$'dir.

   $Z = C_j$ için $\mathcal{G} = \mathcal{O}_{C_j}$ alın. $\eta_j$'deki sapının uzunluğu $1$'dir ve öteki jenerik noktalardaki sapları $0$'dır. @prop:sfin-euler önermesinin 4. maddesi gereğince sol taraf $\chi(C_j, \mathcal{E}|_{C_j})$'dir. $C_j$ üzerindeki derecenin tanımı gereğince bu, sağ taraftır.

   Demek ki $\mathcal{C}$ bütün koherent demetleri içerir.
2. Bu, $\mathcal{G} = \mathcal{O}_C$ için 1. maddedir.
3. Madde 1'de $\mathcal{G} = \mathcal{E}'$ olsun. $\mathcal{E}'_{\eta_j}$ sapının uzunluğu $r'm_j$'dir. 2. maddeyle $\chi(\mathcal{E}' \otimes \mathcal{E}) = r\chi(\mathcal{E}') + r'\deg\mathcal{E}$ elde ederiz. $rr'\chi(\mathcal{O}_C)$'yi çıkarın.
4. Hem $\chi$ hem rank toplamsaldır.
5. $D$'nin bir noktasının yakınında $f = 0$, $D$'nin denklemi olsun. Bir Noether halkasının minimal asalları ilişkili asallardır, dolayısıyla $f$ bunların hiçbirinde değildir (@thm:pdec-zero-divisors). Demek ki $D$ hiçbir $\eta_j$'yi içermez ve kapalı noktaların sonlu bir kümesidir. Sonlu $D$ şeması üzerindeki bir tersinir demet aşikârdır. Demek ki $D$'nin, $\mathcal{O}_C(D)$ ile burgulanmış tam dizisi
$$ 0 \to \mathcal{O}_C \to \mathcal{O}_C(D) \to \mathcal{O}_D \to 0 , $$ {#eq:rrcv-divisor-sequence}
   dizisidir ve $\deg\mathcal{O}_C(D) = \chi(\mathcal{O}_D) = \dim_k\Gamma(D, \mathcal{O}_D)$'yi verir. $\mathcal{O}_{D, P}$ üzerinde uzunluğu $m$ olan bir modülün $k$ üzerindeki boyutu $m\deg P$'dir.
:::

$C$, düzenli bir tamlık şeması olsun. O zaman kapalı noktalardaki yerel halkalar ayrık değerleme halkalarıdır, bir bölen sonlu bir $D = \sum_P n_PP$ toplamıdır ve her doğru demeti bir $\mathcal{O}_C(D)$'dir (@thm:lbd-factorial, @thm:lbd-cartier-pic). 3. ve 5. maddeler $\deg\mathcal{O}_C(D) = \sum_P n_P\deg P$'yi verir. Cebirsel kapalı $k$ için bu, G7'deki derecedir. Sıfırdan farklı bir $f$ rasyonel fonksiyonu $\mathcal{O}_C(\operatorname{div} f) \cong \mathcal{O}_C$'yi verir, dolayısıyla $\operatorname{div} f$'nin derecesi $0$'dır.

::: corollary cor:rrcv-sections (Kesitler derece gerektirir) {lean="none: Mathlib has no Euler characteristic of a coherent sheaf"}
$C$, bir $k$ cismi üzerinde, tamlık şeması olan bir eğri ve $\mathcal{L}$, $C$ üzerinde $H^0(C, \mathcal{L}) \neq 0$ olan bir tersinir demet olsun. O zaman $\deg\mathcal{L} \geq 0$'dır. $\deg\mathcal{L} = 0$ ise $\mathcal{L} \cong \mathcal{O}_C$'dir.
:::

::: proof
$s \neq 0$ bir kesit olsun. Bir tamlık şeması üzerinde bu kesit düzenlidir, dolayısıyla @prop:lbd-zeros gereğince $\mathcal{L} \cong \mathcal{O}_C(Z(s))$'dir. Derece $\dim_k\Gamma(Z(s), \mathcal{O}_{Z(s)}) \geq 0$'dır. $0$ ise $Z(s)$ boştur ve $s$, $\mathcal{L}$'nin bir tabanıdır.
:::

İndirgenebilir bir eğri üzerinde bu yanlıştır. $C$, düzlemdeki iki doğrudan oluşsun ve $\mathcal{L}$'nin onların üzerindeki dereceleri $1$ ve $-5$ olsun. Birinci doğru üzerinde, ortak noktada sıfır olan bir kesit $0$ ile genişler. Demek ki $\mathcal{L}$'nin sıfırdan farklı bir kesiti vardır ve derecesi $-4$'tür.

## Geri çekme

$f : C \to D$, $k$ üzerindeki eğrilerin sonlu bir morfizması olsun; $D$, jenerik noktası $\eta$ olan bir tamlık şeması olsun. $f$'nin *derecesi* $\deg f$, $(f_\ast\mathcal{O}_C)_\eta$'nın $K(D)$ fonksiyon cismi üzerindeki boyutudur. $C$ bir tamlık şeması ise bu, cisim genişlemesinin $[K(C) : K(D)]$ derecesidir.

::: proposition prop:rrcv-pullback (Bir geri çekmenin derecesi) {lean="none: Mathlib has no Euler characteristic of a coherent sheaf"}
$f : C \to D$, bir $k$ cismi üzerindeki eğrilerin sonlu bir morfizması ve $D$ bir tamlık şeması olsun. $D$ üzerindeki her $\mathcal{E}$ yerel serbest demeti için $\deg f^\ast\mathcal{E} = \deg f \cdot \deg\mathcal{E}$'dir.
:::

::: proof
$\mathcal{G} = f_\ast\mathcal{O}_C$ ve $r$, $\mathcal{E}$'nin rankı olsun. İzdüşüm formülü (@prop:cech-projection) $f_\ast f^\ast\mathcal{E} \cong \mathcal{G} \otimes \mathcal{E}$'yi verir. Sonlu bir morfizma Euler karakteristiğini korur. Demek ki $D$ üzerinde @eq:rrcv-twist şunu verir:
$$ \chi(C, f^\ast\mathcal{E}) = \chi(D, \mathcal{G} \otimes \mathcal{E}) = r\chi(D, \mathcal{G}) + \ell(\mathcal{G}_\eta)\deg\mathcal{E} = r\chi(C, \mathcal{O}_C) + \deg f \cdot \deg\mathcal{E} . $$
:::

$C$ ve $D$ düzenli tamlık şemaları, $Q \in D$ ve $t$, $\mathcal{O}_{D, Q}$'nun maksimal idealinin bir üreteci olsun. $f$'nin, $Q$'nun üstündeki bir $P$ noktasındaki *dallanma indeksi* $e_P$, $t$'nin $\mathcal{O}_{C, P}$'deki mertebesidir. $Q$ böleninin geri çekmesi $\sum_{f(P) = Q} e_PP$'dir. Demek ki önerme $\mathcal{O}_D(Q)$ için şunu söyler:
$$ \sum_{f(P) = Q} e_P\,[\kappa(P) : \kappa(Q)] = \deg f . $$ {#eq:rrcv-fibre}
Bu, @thm:cdiv-degree teoremini bütün cisimlere genişletir.

## Bol, pozitif demektir

::: proposition prop:rrcv-ample (Bir eğri üzerinde bol doğru demetleri) {lean="none: Mathlib has no Euler characteristic of a coherent sheaf"}
$C$, bir $k$ cismi üzerinde, indirgenemez bileşenleri, indirgenmiş yapılarıyla, $C_1, \dots, C_s$ olan bir eğri olsun. $C$ üzerindeki bir $\mathcal{L}$ tersinir demeti ancak ve ancak her $j$ için $\deg(\mathcal{L}|_{C_j}) > 0$ ise boldur.
:::

::: proof
@cor:sfin-ample-reduced gereğince $\mathcal{L}$ ancak ve ancak bütün $\mathcal{L}|_{C_j}$'ler bol ise boldur. Demek ki $C$'nin bir tamlık şeması olduğunu varsayabiliriz.

$\deg\mathcal{L} > 0$ ve $\mathcal{H}$, $C$ üzerinde bol bir tersinir demet olsun. @thm:rrcv-degree gereğince $\chi(\mathcal{L}^m \otimes \mathcal{H}^{-1}) = m\deg\mathcal{L} - \deg\mathcal{H} + \chi(\mathcal{O}_C)$ sayısı bir $m \geq 1$ için pozitiftir. Demek ki bu demetin sıfırdan farklı bir kesiti vardır. $D$ onun sıfırlarının böleni olsun. O zaman $\mathcal{L}^m \cong \mathcal{H}(D)$'dir ve @thm:sfin-ample ile $\mathcal{H}(D)$'nin bol olduğunu gösteririz. $\mathcal{F}$, $C$ üzerinde koherent bir demet ve $n \geq 0$ olsun. $\mathcal{F} \otimes \mathcal{H}^n \to \mathcal{F} \otimes \mathcal{H}^n(nD)$ dönüşümü $D$ dışında bir izomorfizmadır. Demek ki çekirdeğinin ve koçekirdeğinin desteği sonludur ve bir eğri üzerinde $H^2 = 0$ olduğundan
$$ H^1(C, \mathcal{F} \otimes \mathcal{H}^n) \to H^1(C, \mathcal{F} \otimes \mathcal{H}(D)^n) $$ {#eq:rrcv-ample-onto}
dönüşümü örtendir. Bütün büyük $n$'ler için soldaki grup $0$'dır, o zaman sağdaki grup da $0$'dır. Demek ki $\mathcal{L}^m$ boldur ve $\mathcal{L}$ boldur (@lem:lbd-ample-rules).

Tersine, $\mathcal{L}$ bol olsun. $m \geq 1$ olan bir $\mathcal{L}^m$ kuvveti global üreteçlidir. @cor:rrcv-sections gereğince derecesi en az $0$'dır ve $0$ ise $\mathcal{L}^m \cong \mathcal{O}_C$'dir. Bu durumda $\mathcal{O}_C$ boldur, dolayısıyla bir $P$ noktasının $\mathcal{I}_P$ ideal demeti global üreteçlidir. Ama @cor:sfin-functions gereğince $H^0(C, \mathcal{O}_C)$ bir cisimdir. $P$'de sıfır olan bir eleman $0$'dır, dolayısıyla $H^0(C, \mathcal{I}_P) = 0$ ve $\mathcal{I}_P = 0$'dır. Bu yanlıştır. Demek ki $\deg\mathcal{L} > 0$'dır.
:::

::: check chk:rrcv-degree

1. $X$, $\mathbb{P}^2_k$'deki $x_0^2 = 0$ çift doğrusu ve $L$, $x_0 = 0$ doğrusu olsun. $\deg\mathcal{O}_X(1)$ ve $\deg\mathcal{O}_L(1)$'i bulun ve teoremin 2. maddesini kontrol edin.
2. $C$, $H^0(C, \mathcal{O}_C) = k$ olan bir tamlık şeması, $\mathcal{L}$'nin derecesi $0$ ve $\mathcal{L} \not\cong \mathcal{O}_C$ olsun. $h^0(\mathcal{L})$ ve $h^1(\mathcal{L})$'yi bulun.
3. $\mathbb{R}$ üzerindeki $x^2 + y^2 + z^2 = 0$ koniği üzerindeki doğru demetlerinin dereceleri nelerdir? $\chi(\mathcal{O}) = 1$ olduğunu ve koniğin gerçek noktası olmadığını kullanın.
:::
