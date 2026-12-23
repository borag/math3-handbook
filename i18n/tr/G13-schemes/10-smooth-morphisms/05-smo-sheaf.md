---
title: "Diferansiyeller demeti"
source: content/G13-schemes/10-smooth-morphisms/05-smo-sheaf.md
source_hash: "07c17686"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Konormal demet

Bir şema üzerinde ikinci kuruluşu, köşegenle yapılanı kullanırız. Yapıştırma gerektirmez. Önce $J/J^2$ bölüm modülüne bir ad veriyoruz.

::: definition def:smo-conormal (Konormal demet) {lean="none: the definition is left to a later pass, with the results that use it"}
$i : Y \to X$ şemaların bir daldırması olsun. Demek ki $i$, $X$'in bir $O$ açık alt şemasına bir kapalı daldırmadır. $\mathcal{I} \subseteq \mathcal{O}_O$ onun kuazi koherent ideal demeti olsun (@thm:qcoh-closed). $Y$'nin $X$ içindeki **konormal demet**i (conormal sheaf), $Y$ üzerindeki $i^\ast\mathcal{I}$ kuazi koherent demetidir. Onu $\mathcal{I}/\mathcal{I}^2$ olarak yazarız, çünkü $\operatorname{Spec} B/J \subseteq \operatorname{Spec} B$ üzerinde $J/J^2$ modülüdür.
:::

$i(Y) \subseteq O'$ olan daha küçük bir $O'$ açık kümesi aynı demeti verir, çünkü geri çekme yalnızca $Y$'nin noktalarındaki sapları kullanır. Demek ki $O$'nun iki seçimi için kesişimleri üzerinde karşılaştırırız. Bir $X \to S$ morfizması için $\Delta : X \to X \times_S X$ köşegeni bir daldırmadır (@prop:vlc-diagonal).

::: definition def:smo-sheaf (Diferansiyeller demeti) {lean="none: Mathlib has no the sheaf of differentials of a morphism of schemes"}
$X \to S$ şemaların bir morfizması olsun. $\Omega_{X/S}$ **diferansiyeller demeti** (sheaf of differentials), $\Delta : X \to X \times_S X$ köşegeninin konormal demetidir. Bir $b \in \mathcal{O}_X(U)$ fonksiyonu için $db \in \Omega_{X/S}(U)$, $q^\flat(b) - p^\flat(b)$'nin sınıfı olsun; burada $p$ ve $q$, $X \times_S X$'in iki izdüşümüdür.
:::

$S = \operatorname{Spec} A$ için $\Omega_{X/A}$ yazarız. Bir sonraki önerme, demetin Kısım 10.2'nin modüllerinden yapıştırıldığını söyler. Demek ki yapıştırmayla yapılan bir tanım aynı demeti verir.

::: proposition prop:smo-affine-sheaf (Afin kümeler üzerinde diferansiyeller) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$f : X \to S$ bir morfizma, $U = \operatorname{Spec} B \subseteq X$ ve $V = \operatorname{Spec} A \subseteq S$, $f(U) \subseteq V$ olan afin açık kümeler olsun. O zaman $\Omega_{X/S}|_U$, $\Omega_{B/A}$ $B$-modülünün demetidir ve $d$ evrensel türetmedir. $f(U') \subseteq V'$ olan daha küçük $U' \subseteq U$ ve $V' \subseteq V$ afin kümeleri için $\Omega_{B/A} \to \Omega_{B'/A'}$ kısıtlaması $db$'yi $d(b|_{U'})$'ne gönderir.
:::

::: proof
$U \times_V U = \operatorname{Spec}(B \otimes_A B)$ lif çarpımı $X \times_S X$'in bir açık alt şemasıdır (@lem:fpr-open) ve $\Delta^{-1}(U \times_V U) = U$'dur (@prop:vlc-diagonal). Onun üzerinde $\Delta$, $B \otimes_A B \to B$ çarpmasının kapalı daldırmasıdır. Demek ki $\Omega_{X/S}|_U$, $I/I^2$'nin demetidir. Şimdi @prop:smo-diagonal önermesini kullanın. $q^\flat(b) - p^\flat(b)$'nin sınıfı, $1 \otimes b - b \otimes 1$'in sınıfıdır. $db$'nin bu betimlemesi $U$ ve $V$'ye bağlı değildir; bu da son iddiayı verir.
:::

::: proposition prop:smo-sheaf-rules (Diferansiyeller demeti için kurallar) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$f : X \to Y$, $S$ üzerindeki şemaların bir morfizması olsun.

1. $f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to \Omega_{X/Y} \to 0$ dizisi tamdır; burada birinci dönüşümde $db \mapsto d(f^\flat(b))$'dir.
2. $f$, ideali $\mathcal{I}$ olan bir kapalı daldırma olsun. O zaman $\mathcal{I}/\mathcal{I}^2 \to f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to 0$ dizisi tamdır; burada birinci dönüşümde $b \mapsto db$'dir.
3. $S' \to S$ bir morfizma ve $g : X \times_S S' \to X$ izdüşüm olsun. O zaman $g^\ast\Omega_{X/S} \cong \Omega_{X \times_S S'/S'}$'dür.
4. $X \to S$ yerel olarak sonlu tipli ise $\Omega_{X/S}$ sonlu tiplidir. $X \to S$ yerel olarak sonlu sunumlu ise $\Omega_{X/S}$ yerel olarak bir $\mathcal{O}^m \to \mathcal{O}^n$ dönüşümünün koçekirdeğidir.
:::

::: proof
1\. madde için $X$'i, $Y$'nin ve $S$'nin afin açık kümeleri üzerinde bulunan $U$ afin açık kümeleriyle örtün. 2\. madde için, $V$, $Y$'de, $S$'nin bir afin açık kümesi üzerinde bulunan bir afin açık küme olmak üzere, $U = f^{-1}(V)$ alın. 3\. madde için $U$, $S$'deki $V$'nin üzerinde bulunsun ve $V'$, $S'$'de $V$ üzerinde bulunan bir afin açık küme olmak üzere $U \times_V V'$ çarpımlarını alın. Bu kümeler üzerinde dönüşümler @thm:smo-sequences ve @prop:smo-base-change dönüşümleridir. $db$ elemanları üzerindeki formüllerle verilirler. Demek ki böyle iki küme üzerindeki dönüşümler, kesişimlerindeki böyle her küme üzerinde uyuşur ve demetlerin morfizmalarına yapışırlar (@lem:lrs-glue-maps). Tamlık ve “izomorfizma” yereldir. 4\. madde @prop:smo-jacobian önermesidir.
:::

## Projektif uzay

$A$ bir halka ve $U_0$ üzerinde $t = x_1/x_0$, $U_1$ üzerinde $s = 1/t$ ile $P = \mathbb{P}^1_A$ olsun. $\Omega_{P/A}$ demeti $U_0$ üzerinde $dt$ tabanıyla, $U_1$ üzerinde $ds$ tabanıyla serbesttir. Kesişim üzerinde $ds = -t^{-2}dt$'dir. $\mathcal{O}(-2)$ demetinin tabanları $x_0^{-2}$ ve $x_1^{-2} = t^{-2}x_0^{-2}$'dir (@eq:qcoh-twist-basis). Demek ki $dt \mapsto x_0^{-2}$ ve $ds \mapsto -x_1^{-2}$ bir $\Omega_{P/A} \cong \mathcal{O}(-2)$ izomorfizması verir. Projektif doğru üzerinde kutbu olmayan bir diferansiyel $0$'dır.

Daha yüksek boyutta böyle tek bir koordinat kuvveti yoktur. $\mathbb{P}^n$ üzerindeki bir fonksiyonu $x_0, \dots, x_n$ koordinatlarının uzayına kaldırın. Orada diferansiyeli $\sum_j (\partial g/\partial x_j)\,dx_j$'dir. Orijinden geçen her doğru boyunca $0$ verir, çünkü $g$ böyle bir doğru üzerinde sabittir (@fig:smo-euler).

::: figure fig:smo-euler {fig=g13-smo-euler width=0.8}
Projektif doğru üzerinde, orijini çıkarılmış düzlem. Orijinden geçen doğrular liflerdir. Bir noktadaki $(x_0, x_1)$ vektörü lif boyunca olan yöndür ve $\mathbb{P}^1$'den gelen bir diferansiyel onun üzerinde $0$'dır.
:::

::: theorem thm:smo-euler (Euler dizisi) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$A$ bir halka, $n \ge 0$ ve $P = \mathbb{P}^n_A$ olsun. $\mathcal{O}_P$-modüllerinin şu tam dizisi vardır:
$$ 0 \to \Omega_{P/A} \xrightarrow{\ \theta\ } \mathcal{O}(-1)^{n + 1} \xrightarrow{\ \varphi\ } \mathcal{O} \to 0, \qquad \varphi(g_0, \dots, g_n) = \sum_j x_jg_j, \qquad \theta(dg) = \Bigl(\frac{\partial g}{\partial x_0}, \dots, \frac{\partial g}{\partial x_n}\Bigr) , $$ {#eq:smo-euler}
Bu, **Euler dizisi**dir (Euler sequence). Her $U_i = D_+(x_i)$ üzerinde üç terimin hepsi serbesttir ve dizi parçalanır.
:::

::: proof
$A_i = A[x_0/x_i, \dots, x_n/x_i]$ ile $U_i = \operatorname{Spec} A_i$ olsun. $\mathcal{O}(-1)$'in $U_i$ üzerindeki kesitleri $x_i^{-1}A_i$, yani $A[x_0, \dots, x_n]_{x_i}$'nin derecesi $-1$ olan elemanlarıdır. $e_0, \dots, e_n$ standart taban olsun.

*$\varphi$'nin çekirdeği.* $x_i^{-1}e_i$ kesitinin görüntüsü $1$'dir. Demek ki $\varphi$, $U_i$ üzerinde örtendir ve parçalanır. $\sum_j x_jg_j = 0$ ise $g_i = -\sum_{j \neq i} (x_j/x_i)g_j$'dir. Demek ki $(g_j) = \sum_{j \neq i} (x_ig_j)v_j$'dir; burada
$$ v_j = \frac{1}{x_i}\,e_j - \frac{x_j}{x_i^2}\,e_i . $$ {#eq:smo-euler-basis}
Tersine $\varphi(v_j) = 0$'dır. Bu yüzden $j \neq i$ olan $v_j$'ler, $(\ker\varphi)(U_i)$'nin $A_i$ üzerinde bir tabanıdır.

*$\theta$ dönüşümü.* $g \in A_i$ için $A[x_0, \dots, x_n]_{x_i}$'deki $\partial g/\partial x_j$ türevlerinin derecesi $-1$'dir. Tam sayı üslü bir $x_0^{m_0} \cdots x_n^{m_n}$ tek terimlisi $\sum_j x_j\,\partial/\partial x_j(x_0^{m_0} \cdots x_n^{m_n}) = (m_0 + \dots + m_n)\,x_0^{m_0} \cdots x_n^{m_n}$'yi sağlar. Bu, Euler formülüdür. $g \in A_i$ için $\sum_j x_j\,\partial g/\partial x_j = 0$'ı verir. Demek ki $g \mapsto (\partial g/\partial x_j)_j$ bir $A_i \to (\ker\varphi)(U_i)$ $A$-türetmesidir. $\Omega_{A_i/A}$ üzerinde $\theta_i(d(x_j/x_i)) = v_j$ olan bir $\theta_i$ doğrusal dönüşümü verir. $j \neq i$ olan $d(x_j/x_i)$'ler $\Omega_{A_i/A}$'nın bir tabanıdır, dolayısıyla $\theta_i$, $(\ker\varphi)(U_i)$ üzerine bir izomorfizmadır.

*Yapıştırma.* $U_i \cap U_l$ üzerinde $\theta_i$ ve $\theta_l$'nin ikisi de $dg$'yi $g$'nin türevlerinin vektörüne gönderir. Demek ki uyuşurlar ve $\theta$'ya yapışırlar.
:::

$n = 0$ için $P = \operatorname{Spec} A$ ve $\Omega_{P/A} = 0$'dır; $\varphi$ ise $g \mapsto x_0g$ izomorfizmasıdır. $n \ge 1$ için $\mathcal{O}(-1)$ demetinin $0$ dışında kesiti yoktur (@thm:qcoh-sections). Demek ki bütün $n$'ler için $\Gamma(\mathbb{P}^n_A, \Omega_{P/A}) = 0$'dır: projektif uzayın tamamı üzerinde $0$ dışında diferansiyel yoktur.

::: check chk:smo-sheaf
1. $X \to S$ bir açık daldırma ya da bir kapalı daldırma olsun. $\Omega_{X/S}$ nedir?
2. $n = 1$ için $U_0$ üzerinde $\theta$'yı yazın ve onu $\Omega_{P/A} \cong \mathcal{O}(-2)$ ile karşılaştırın.
3. $p$ ve $q$ izdüşümleriyle $X = Y \times_S Z$ olsun. Hangi $p^\ast\Omega_{Y/S} \to \Omega_{X/S}$ dönüşümü vardır? Koçekirdeğini hesaplayın.
4. $\mathbb{A}^2_k$'deki $(0, 0)$ kapalı noktasının konormal demetini ve boyutunu bulun.
:::
