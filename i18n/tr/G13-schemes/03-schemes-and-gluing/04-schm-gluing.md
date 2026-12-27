---
title: "Yapıştırma"
source: content/G13-schemes/03-schemes-and-gluing/04-schm-gluing.md
source_hash: "bc08e8ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

Her parçası bir şema olan, yerel halkalı uzaylar için yapıştırma verisine **şemalar için yapıştırma verisi** (gluing data for schemes) denir (@sec:lrs-open). Bu veri $X_i$ şemalarından, $U_{ii} = X_i$ olan $U_{ij} \subseteq X_i$ açık kümelerinden ve $\varphi_{ii} = \mathrm{id}$ ve $\varphi_{ji} = \varphi_{ij}^{-1}$ olan $\varphi_{ij} : U_{ij} \to U_{ji}$ izomorfizmalarından oluşur. Bunlar bütün $i, j, l$ için şu *koçevrim koşulunu* sağlar:
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{ve} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ şurada: } U_{ij} \cap U_{il} . $$ {#eq:schm-cocycle}
Bazı $U_{ij}$'ler boş olabilir. İki parça için koşul kendiliğinden sağlanır: her üçlüde iki indis eşittir ve o zaman koşul yalnızca $\varphi_{ji} = \varphi_{ij}^{-1}$ olduğunu söyler.

::: theorem thm:schm-glue (Şemaların yapıştırılması)
Şemalar için bir $(X_i, U_{ij}, \varphi_{ij})$ yapıştırma verisi verilsin.

1. Şu özellikleri taşıyan bir $X$ şeması ve $\psi_i : X_i \to X$ morfizmaları vardır. Her $\psi_i$, $X_i$'den $X$'in bir açık alt şemasına giden bir izomorfizmadır ve $\psi_i(X_i)$ kümeleri $X$'i örter. Bütün $i, j$ için $\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$'dir ve $U_{ij}$ üzerinde $\psi_i = \psi_j \circ \varphi_{ij}$'dir. $X$ şeması, $\psi_i$'lerle birlikte, $\psi_i$'lere uyan biricik bir izomorfizma farkıyla biriciktir.
2. Her $Y$ şeması için $f \mapsto (f \circ \psi_i)_i$ dönüşümü, $X \to Y$ morfizmalarından, bütün $i, j$ için $U_{ij}$ üzerinde $f_i = f_j \circ \varphi_{ij}$ olan $f_i : X_i \to Y$ morfizma ailelerine bir birebir eşlemedir.
3. $a \mapsto (\psi_i^\flat(a))_i$ dönüşümü, $\Gamma(X, \mathcal{O}_X)$'ten, bütün $i, j$ için $a_i|_{U_{ij}} = \varphi_{ij}^\flat(a_j|_{U_{ji}})$ olan $a_i \in \Gamma(X_i, \mathcal{O}_{X_i})$ ailelerinin halkasına bir izomorfizmadır.
4. $A$ bir halka olsun ve her $X_i$'nin $\operatorname{Spec} A$'ya bir $\pi_i$ morfizması olsun. Bütün $i, j$ için $U_{ij}$ üzerinde $\pi_i = \pi_j \circ \varphi_{ij}$ ise, bütün $i$'ler için $\pi \circ \psi_i = \pi_i$ olan yalnız bir $\pi : X \to \operatorname{Spec} A$ morfizması vardır.
:::

::: proof
1. @thm:lrs-glue-spaces, $\psi_i$'lerle birlikte bir $X$ yerel halkalı uzayını ve onun biricikliğini verir. $X$'in bir şema olduğunu gösteriyoruz. $x \in X$ olsun. O zaman bir $i$ ve bir $y \in X_i$ için $x = \psi_i(y)$'dir. $X_i$ bir şema olduğundan $y$'nin bir $U \subseteq X_i$ afin açık komşuluğu vardır. Bunun $\psi_i(U)$ görüntüsü $\psi_i(X_i)$'de açıktır, dolayısıyla $X$'te açıktır. Bir yerel halkalı uzay olarak $U$'ya izomorftur, dolayısıyla $x$'in bir afin açık komşuluğudur.
2. Bu, @thm:lrs-glue-spaces teoreminin 2. maddesidir, çünkü şemaların morfizmaları, yerel halkalı uzayların bütün morfizmalarıdır.
3. Madde 2'de $Y = \operatorname{Spec}\mathbb{Z}[t]$ alın. @thm:aff-adjunction gereğince bir $X \to Y$ morfizması $\Gamma(X, \mathcal{O}_X)$'in bir elemanıdır ve $\psi_i$ ile bileşke almak fonksiyonların geri çekmesidir. $f_i = f_j \circ \varphi_{ij}$ koşulu $a_i|_{U_{ij}} = \varphi_{ij}^\flat(a_j|_{U_{ji}})$ olur. Her $\psi_i^\flat$ bir halka homomorfizması olduğundan dönüşüm de öyledir.
4. Bu, $Y = \operatorname{Spec} A$ için 2. maddedir.
:::

::: lean thm:schm-glue
:::

@thm:aff-adjunction gereğince 4. maddedeki $\pi_i$'ler $A \to \Gamma(X_i, \mathcal{O}_{X_i})$ halka homomorfizmalarıdır. Demek ki koşul, geçiş dönüşümlerinin $A$-doğrusal olduğunu söyler.

## İki doğrunun iki yapıştırılması

$k$ bir cisim olsun. $U_{12} = D(t)$ ve $U_{21} = D(u)$ ile iki doğru, $X_1 = \operatorname{Spec} k[t]$ ve $X_2 = \operatorname{Spec} k[u]$, alın. Bunları yapıştırmanın iki doğal yolu vardır: $u = t$ ile ve $u = 1/t$ ile (@fig:schm-two-gluings).

::: figure fig:schm-two-gluings {fig=g13-schm-two-gluings width=0.95}
Orijinlerinin dışında yapıştırılmış iki doğru. Solda: $u = t$ kuralı her noktayı altındaki noktanın üzerine koyar ve iki orijin aynı yerde ayrı kalır. Sağda: $u = 1/t$ kuralı ikinci doğruyu ters çevirir ve onun orijini birinci doğruyu kapatır.
:::

::: example ex:schm-two-origins (İki orijinli doğru ve iki orijinli düzlem)
1. *Doğru.* $u = t$ ile yapıştırın ve sonuca $X$ deyin. @thm:schm-glue gereğince bir global fonksiyon, $k[t, t^{-1}]$'de $a(t) = b(t)$ olan bir $a(t)$, $b(u)$ ikilisidir. Demek ki $\Gamma(X, \mathcal{O}_X) = k[t]$'dir. @cor:aff-canonical-map içindeki $u_X : X \to \operatorname{Spec} k[t]$ morfizması iki orijini de $(t)$ noktasına gönderir. Birebir değildir, dolayısıyla $X$ afin değildir. $X$'teki iki afin doğru, afin olan $D(t)$'de kesişir.
2. *Düzlem.* $\operatorname{Spec} k[x, y]$'nin iki kopyasını, orijinlerin tümleyenleri boyunca birim dönüşümle yapıştırın. İki düzlem sonucun içinde afin açık kümelerdir ve afin olmayan delinmiş düzlemde kesişirler (@prop:aff-punctured). Demek ki bir şemanın iki afin açık kümesinin bir kesişimi afin olmak zorunda değildir.
:::

@thm:schm-glue gereğince $u = 1/t$ ile yapıştırma $k$ üzerindeki projektif doğruyu verir. İki şemanın afin parçaları ve ortak kısımları aynıdır. Yalnızca ortak kısımdaki kural farklıdır. Bölüm 6, *ayrılmış* koşuluyla birinci türü dışlar.

## Projektif uzay

G7'de $\mathbb{P}^n$, $n + 1$ tane $U_i$ [[standard-affine-piece|standart afin parçayla]] örtülür ve $U_i$ üzerindeki koordinatlar $x_j/x_i$ oranlarıdır (@def:pvar-piece). Bu parçaları, katsayıları herhangi bir $A$ halkasında olmak üzere alıyoruz. Koçevrim koşulunun sağlandığını görmek için bütün halkaları tek bir büyük halkanın içine koyarız. Şunlar olsun:
$$ L = A[x_0^{\pm 1}, \dots, x_n^{\pm 1}] , \qquad A_i = A\Bigl[ \frac{x_0}{x_i}, \dots, \frac{x_n}{x_i} \Bigr] \subseteq L . $$ {#eq:schm-pieces}
$j \ne i$ olan $n$ tane $x_j/x_i$ oranı $A$ üzerinde cebirsel bağımsızdır, dolayısıyla $A_i$, $n$ değişkenli bir polinom halkasıdır. $i \ne j$ için $x_l/x_j = (x_l/x_i)(x_j/x_i)^{-1}$'dir. Demek ki
$$ A_i\Bigl[\Bigl( \frac{x_j}{x_i} \Bigr)^{-1}\Bigr] = A_j\Bigl[\Bigl( \frac{x_i}{x_j} \Bigr)^{-1}\Bigr] =: A_{ij} \qquad \text{şunun alt halkaları olarak: } L . $$ {#eq:schm-overlap}

::: definition def:schm-projective-space (Bir halka üzerinde projektif uzay) {lean="none: Mathlib has no projective space over a ring as a scheme"}
$A$ bir halka ve $n \ge 0$ olsun. $i = 0, \dots, n$ için $U_i = \operatorname{Spec} A_i$, $U_{ij} = D(x_j/x_i) = \operatorname{Spec} A_{ij} \subseteq U_i$ ve $\varphi_{ij} : U_{ij} \to U_{ji}$, $A_{ij}$'nin birim dönüşümünün morfizması olsun. Bu veriden yapıştırılan $\mathbb{P}^n_A$ şemasına, $A$ için **halka üzerinde n boyutlu projektif uzay** (projective n-space over a ring) denir. Bir $\mathbb{P}^n_A \to \operatorname{Spec} A$ morfizması vardır.
:::

*Koçevrim koşulu* şu nedenle sağlanır. $U_{ij} \cap U_{il}$ kümesi, $A_{ij}$ ve $A_{il}$ ile üretilen $A_{ijl} \subseteq L$ alt halkasının spektrumudur. Bu halka $i$, $j$ ve $l$'ye göre simetriktir ve üzerindeki üç morfizmanın hepsi $A_{ijl}$'nin birim dönüşümüyle verilir. $A_{ij}$ halkaları $A$'yı içerir ve geçiş dönüşümleri $A$-doğrusaldır, dolayısıyla @thm:schm-glue teoreminin 4. maddesi $\operatorname{Spec} A$'ya giden morfizmayı verir. @fig:schm-p2, $n = 2$ için üç parçayı gösterir.

::: figure fig:schm-p2 {fig=g13-schm-p2 width=0.95}
Üç afin düzlemden projektif düzlem. Solda: $U_0$'ın dört noktası ve onun dışındaki üç noktayla $\mathbb{P}^2(\mathbb{F}_2)$'nin noktaları. Sağda: parçaların, ortak kısımların ve üçlü ortak kısmın halkaları, hepsi $L$'nin alt halkaları olarak.
:::

$A = k$ bir cisim ise, $\operatorname{Spec} k \to \mathbb{P}^n_k$ $k$-morfizmalarının $\mathbb{P}^n_k(k)$ kümesi G7'nin projektif uzayıdır. $A = 0$ ise bütün $U_i$'ler boştur ve $\mathbb{P}^n_0 = \varnothing$'dir. $n = 0$ için yalnız bir parça, $\operatorname{Spec} A$, vardır. Bir $A \to B$ homomorfizması, $\operatorname{Spec} B_i \to \operatorname{Spec} A_i$ morfizmalarından yapıştırılan bir $\mathbb{P}^n_B \to \mathbb{P}^n_A$ morfizması verir.

::: proposition prop:schm-projective-functions (Projektif uzay üzerindeki fonksiyonlar) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$A$ bir halka ve $n \ge 0$ olsun. O zaman $\Gamma(\mathbb{P}^n_A, \mathcal{O}) = A$'dır. $n \ge 1$ ve $A \ne 0$ ise $\mathbb{P}^n_A$ afin değildir.
:::

::: proof
@thm:schm-glue teoreminin 3. maddesi gereğince bir global fonksiyon, $A_{ij} \subseteq L$'de $a_i = a_j$ olan bir $a_i \in A_i$ ailesidir. Demek ki $\bigcap_i A_i$'nin tek bir elemanıdır. $L$ halkası, tabanı $e \in \mathbb{Z}^{n+1}$ için $x^e = x_0^{e_0} \cdots x_n^{e_n}$ tek terimlileri olan bir serbest $A$-modülüdür. $A_i$ alt modülü, $e_0 + \dots + e_n = 0$ ve bütün $j \ne i$ için $e_j \ge 0$ olanlarla gerilir. $n \ge 1$ için $A_0 \cap A_1$'in bir elemanında yalnızca, bütün $e_j \ge 0$ ve toplamı $0$ olan tek terimliler, dolayısıyla yalnızca $1$ tek terimlisi bulunur. $n = 0$ için $A_0 = A$'dır.

$n \ge 1$ olsun, $\mathfrak{m}$, $A$'nın bir maksimal ideali olsun ve $\mathbb{P}^n_A$'nın afin olduğunu varsayalım. O zaman $\mathbb{P}^n_A \to \operatorname{Spec} A$ bir izomorfizmadır (@cor:aff-canonical-map). Ama $U_0 = \operatorname{Spec} A[t_1, \dots, t_n]$'nin $\mathfrak{m}$ üzerinde iki farklı noktası, $(\mathfrak{m}, t_1, t_2, \dots, t_n)$ ve $(\mathfrak{m}, t_1 - 1, t_2, \dots, t_n)$, vardır.
:::

G7, cebirsel kapalı bir cisim üzerinde, indirgenemez bir projektif varyete üzerindeki bir regüler fonksiyonun sabit olduğunu ispatladı (@cor:mrat-constant). Burada tek terimlileri karşılaştırdık ve katsayılar halkasının bir rolü olmadı. Bölüm 7, $\mathbb{P}^n_A$'yı $A[x_0, \dots, x_n]$ dereceli halkasından tek bir adımda kurar.

::: check chk:schm-gluing
1. $\operatorname{Spec} k[t]$'nin iki kopyasını $U_{12} = U_{21} = \varnothing$ boyunca yapıştırın. Ne elde edersiniz? Afin midir?
2. $A \ne 0$ olsun. $x_1/x_0$, $x_0/x_1$ ve $x_2/x_1$'den hangileri $A_{12}$'dedir ve hangileri orada tersinirdir?
3. $\Gamma(\mathbb{P}^2_{\mathbb{Z}/6}, \mathcal{O})$ nedir? $\mathbb{P}^2_{\mathbb{Z}/6}$ bağlantılı mıdır?
4. Üç $X_1 = X_2 = X_3 = \operatorname{Spec} k[t]$ parçası, her ikilide $D(t)$ boyunca, $\varphi_{12}$ ve $\varphi_{23}$, $t \mapsto t^{-1}$ ile verilmek üzere yapıştırılır. $\varphi_{13}$ ne olmalıdır?
:::
