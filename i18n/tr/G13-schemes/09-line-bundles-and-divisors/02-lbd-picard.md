---
title: "Tersinir demetler"
source: content/G13-schemes/09-line-bundles-and-divisors/02-lbd-picard.md
source_hash: "65812459"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tersi olan demetler

::: definition def:lbd-invertible (Tersinir demet) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $X$ şeması üzerinde bir **tersinir demet** (invertible sheaf), rankı $1$ olan yerel serbest bir $\mathcal{O}_X$-modülüdür (@def:qcoh-locally-free). Ona [[algebraic-line-bundle|doğru demeti]] de deriz.
:::

Adın bir nedeni vardır. Bir $\mathcal{L}$ $\mathcal{O}_X$-modülünün [[sheaf-hom|duali]] için $\mathcal{L}^\vee = \mathcal{H}om(\mathcal{L}, \mathcal{O}_X)$ yazarız.

::: proposition prop:lbd-inverse (Tersinir, rankı bir olan yerel serbest demektir) {lean="none: the statement uses invertible sheaves, which this library has not stated yet"}
$X$ bir şema olsun.

1. $\mathcal{L}$, rankı $1$ olan yerel serbest demet ise $\mathcal{L}^\vee$ de öyledir ve $\mathcal{L}^\vee \otimes \mathcal{L} \to \mathcal{O}_X$, $\lambda \otimes s \mapsto \lambda(s)$, bir izomorfizmadır.
2. $\mathcal{F}$ ve $\mathcal{G}$, $\mathcal{F} \otimes \mathcal{G} \cong \mathcal{O}_X$ olan $\mathcal{O}_X$-modülleri ise $\mathcal{F}$, rankı $1$ olan yerel serbest demettir.
:::

::: proof
1. İddia yereldir, dolayısıyla $\mathcal{L} = \mathcal{O}_X e$ olsun. O zaman $\lambda(e) = 1$ ile $\mathcal{L}^\vee = \mathcal{O}_X\lambda$'dır ve $\lambda \otimes e \mapsto 1$'dir.
2. $\varphi : \mathcal{F} \otimes \mathcal{G} \to \mathcal{O}_X$ izomorfizma ve $x \in X$ olsun. $x$'in bir $U$ afin açık komşuluğu üzerinde, $\mathcal{F}$'nin $f_i$ ve $\mathcal{G}$'nin $g_i$ kesitleriyle, $1 = \varphi(\sum_{i = 1}^r f_i \otimes g_i)$'dir. $\alpha : \mathcal{F}|_U \to \mathcal{O}_U^r$, $f \mapsto (\varphi(f \otimes g_i))_i$, ve $\beta : \mathcal{O}_U^r \to \mathcal{F}|_U$, $(a_i) \mapsto \sum a_if_i$, dönüşümlerini ele alın. $\beta\alpha$ bileşkesi $f$'yi $\sum_i \varphi(f \otimes g_i)f_i$'ye gönderir. Bu,
$$ \mathcal{F} \to \mathcal{F} \otimes \mathcal{G} \otimes \mathcal{F}, \qquad f \mapsto \textstyle\sum_i f \otimes g_i \otimes f_i , $$
izomorfizması ile $\varphi \otimes 1$ izomorfizmasının bileşkesidir. Birinci dönüşüm bir izomorfizmadır, çünkü $1 \mapsto \sum g_i \otimes f_i$, $\mathcal{G} \otimes \mathcal{F} \to \mathcal{O}_X$, $g \otimes f \mapsto \varphi(f \otimes g)$, dönüşümünün tersidir. Demek ki $\beta\alpha$, $\mathcal{F}|_U$'nun bir otomorfizmasıdır ve $\mathcal{F}|_U$, $\mathcal{O}_U^r$'nin bir direkt toplam terimine izomorftur. Bu yüzden kuazi koherenttir ve $\mathcal{O}_X(U)$ üzerinde sonlu üreteçli bir projektif modülden gelir. Bu modülün bir sonlu sunumu vardır ve her asaldaki yerelleştirmesi serbesttir (@thm:flt-local-free). Demek ki @prop:qcoh-free-modules gereğince $\mathcal{F}|_U$ yerel serbesttir. Aynısı $\mathcal{G}$ için de geçerlidir. Rankların çarpımı $1$'dir, dolayısıyla $\mathcal{F}$'nin rankı $1$'dir.
:::

İki tersinir demetin tensör çarpımı tersinirdir. Bu çarpım, izomorfizma farkıyla, birleşmeli ve değişmelidir ve $\mathcal{O}_X$ etkisiz elemandır. Demek ki bir grup elde ederiz.

::: definition def:lbd-picard (Picard grubu) {lean="none: Mathlib has no the Picard group of a scheme"}
$X$ için **şemanın Picard grubu** (Picard group of a scheme), $X$ üzerindeki tersinir demetlerin izomorfizma sınıflarının, tensör çarpımıyla, $\operatorname{Pic}(X)$ grubudur. $\mathcal{L}$'nin sınıfının tersi $\mathcal{L}^\vee$'nin sınıfıdır.
:::

$n \geq 1$ için $\mathcal{L}^{-n} = (\mathcal{L}^\vee)^n$ ve $\mathcal{L}^0 = \mathcal{O}_X$ yazarız. Bir $f : X \to Y$ morfizması boyunca geri çekme, tensör çarpımlarını ve yerel serbestliği korur (@prop:qcoh-pullback-rules). Demek ki bir $f^\ast : \operatorname{Pic}(Y) \to \operatorname{Pic}(X)$ homomorfizması verir. Pürüzsüz bir projektif eğri için bu, G7'nin Picard grubudur.

## Ortak kısımlar üzerindeki tersinir elemanlar

$\mathcal{L}$, $X$ üzerinde tersinir ve $X = \bigcup_i U_i$, $\mathcal{L}|_{U_i}$'nin $e_i$ tabanlarıyla bir açık örtü olsun. $U_i \cap U_j$ üzerinde $e_j = g_{ij}e_i$ olan yalnız bir $g_{ij}$ tersinir elemanı vardır. Bunlar *geçiş fonksiyonlarıdır*. Bir $s = s_ie_i$ kesiti $s_i = g_{ij}s_j$'yi sağlar ve şu geçerlidir:
$$ g_{ij}g_{jl} = g_{il} \quad \text{, şunun üzerinde: } U_i \cap U_j \cap U_l . $$ {#eq:lbd-cocycle}

::: proposition prop:lbd-transition (Tersinir elemanlardan doğru demetleri) {lean="none: the statement uses invertible sheaves, which this library has not stated yet"}
$X = \bigcup_i U_i$ bir açık örtü olsun.

1. @eq:lbd-cocycle koşulunu sağlayan her $g_{ij} \in \mathcal{O}_X(U_i \cap U_j)^\times$ tersinir elemanları ailesi, her $U_i$ üzerinde serbest olan bir tersinir demetin geçiş fonksiyonları ailesidir.
2. İki $(g_{ij})$ ve $(g_{ij}')$ ailesi, ancak ve ancak $g_{ij}' = g_{ij}u_j/u_i$ olan $u_i \in \mathcal{O}_X(U_i)^\times$ elemanları varsa izomorf demetler verir.
3. $g_{ij}g_{ij}'$ çarpımları tensör çarpımının, $g_{ij}^{-1}$'ler ise dualin geçiş fonksiyonlarıdır.
:::

::: proof
1. $\mathcal{O}_{U_i}e_i$ demetlerini $e_j \mapsto g_{ij}e_i$ ile yapıştırın (@thm:lrs-glue-sheaves). Oradaki koşul @eq:lbd-cocycle koşuludur. Bu dönüşümler doğrusaldır, dolayısıyla yapıştırılmış demet bir $\mathcal{O}_X$-modülüdür.
2. Bir izomorfizma $e_i'$ tabanını birinci demetin bir $u_ie_i$ tabanına gönderir ve o zaman $u_je_j = g_{ij}'u_ie_i$'dir. Tersine, böyle $u_i$'ler her $U_i$ üzerinde bir izomorfizma tanımlar ve bunlar ortak kısımlarda uyuşur.
3. $e_j \otimes e_j' = g_{ij}g_{ij}'\,e_i \otimes e_i'$'dür. Dual tabanlar için $e_j^\vee = g_{ij}^{-1}e_i^\vee$'dir.
:::

::: example ex:lbd-p1 (Bir cisim üzerindeki projektif doğru)
$k$ bir cisim ve $\mathcal{L}$, $\mathbb{P}^1_k = U_0 \cup U_1$ üzerinde tersinir olsun. $k[x_1/x_0]$ esas ideal bölgesi üzerinde, rankı $1$ olan yerel serbest bir modül, aşağıdaki @prop:lbd-dedekind gereğince serbesttir. Demek ki $\mathcal{L}$, $U_0$ üzerinde ve $U_1$ üzerinde serbesttir ve $t = x_1/x_0$ olmak üzere $k[t, t^{-1}]$'in tek bir $g_{01}$ tersinir elemanıyla verilir. Tersinir elemanlar, $c \in k^\times$ ve $d \in \mathbb{Z}$ olan $ct^d$'lerdir. $U_0$ ve $U_1$ üzerindeki tersinir elemanlar sabitlerdir. Demek ki $\operatorname{Pic}(\mathbb{P}^1_k) \cong \mathbb{Z}$'dir ve $d$, tabanları $x_0^d$ ve $x_1^d$ olan $\mathcal{O}(d)$'ye aittir.
:::

İki doğru $u = t^{-1}$ ile değil de $u = t$ ile yapıştırılırsa aynı hesap, iki orijinli doğru için $\mathbb{Z}$'yi verir (@exr:lbd-two-origins).

## İdeal sınıfları

::: proposition prop:lbd-dedekind (Kesirli idealler ve Picard grubu)
$A$, kesirler cismi $K$ olan bir tamlık bölgesi olsun. $I \mapsto \widetilde{I}$ kuralı, tersinir kesirli ideallerin esas olanlar modülündeki grubundan $\operatorname{Pic}(\operatorname{Spec} A)$ üzerine bir izomorfizma verir. Bir $A$ Dedekind bölgesi için bu,
$$ \operatorname{Cl}(A) \cong \operatorname{Pic}(\operatorname{Spec} A) $$ {#eq:lbd-dedekind}
biçiminde, A7'nin sınıf grubundan (@def:dede-class-group) bir izomorfizmadır.
:::

::: proof
*Demet tersinirdir.* $I$ bir tersinir kesirli ideal olsun. @lem:dede-invertible gereğince sonlu üreteçli bir projektif modüldür. Demek ki sonlu sunumludur ve her $\mathfrak{p}$ asalı için $I_{\mathfrak{p}}$ serbesttir (@thm:flt-local-free). $I \otimes_A K = K$ olduğundan rankı $1$'dir. @prop:qcoh-free-modules gereğince $\widetilde{I}$ demeti tersinirdir.

*Bir homomorfizmadır.* $I \otimes_A J \to IJ$ dönüşümü örtendir. Bir $\mathfrak{p}$ asalında, $a \neq 0$ ile $I_{\mathfrak{p}} = aA_{\mathfrak{p}}$'dir ve dönüşüm, birebir olan $a \otimes b \mapsto ab$ olur. Demek ki bir izomorfizmadır ve $\widetilde{I} \otimes \widetilde{J} \cong \widetilde{IJ}$'dir.

*Çekirdek.* $\widetilde{I}$ demeti, ancak ve ancak modüllerin bir $A \to I$ izomorfizması varsa serbesttir. Bu, $\alpha$, $1$'in görüntüsü olmak üzere $I = \alpha A$ demektir.

*Örtendir.* $\mathcal{L}$ tersinir, $\mathcal{L} = \widetilde{M}$ olsun. $M$ modülü sonlu üreteçlidir (@prop:qcoh-finite-type). Örten bir $A^n \to M$ dönüşümünün çekirdeği yerel olarak $A^n$'nin bir direkt toplam terimidir, dolayısıyla aynı nedenle sonlu üreteçlidir. Demek ki $M$ sonlu sunumlu ve yerel serbesttir, bu yüzden projektiftir (@prop:flt-projective). Burulması yoktur, çünkü bu her asalda geçerlidir. Demek ki $M$, $M \otimes_A K \cong K$'nin bir alt modülüdür ve böyle olduğundan sıfırdan farklı, sonlu üreteçli bir kesirli idealdir. Projektif bir kesirli ideal, A7'de @lem:dede-invertible lemmasından sonra gördüğümüz gibi, tersinirdir.

$A$ bir Dedekind bölgesi ise sıfırdan farklı her kesirli ideal tersinirdir (@thm:dede-invertible).
:::

::: lean prop:lbd-dedekind
:::

Bir esas ideal bölgesi için iki grup da $0$'dır. $A = \mathbb{Z}[\sqrt{-5}]$ için sınıf grubunun iki elemanı vardır (@prop:dede-class-z-sqrt-5). Demek ki $\operatorname{Spec}\mathbb{Z}[\sqrt{-5}]$ üzerinde, izomorfizma farkıyla, iki doğru demeti vardır: yapı demeti ve $\widetilde{P}$.

Bir yerel halkanın spektrumu üzerinde her tersinir demet serbesttir, çünkü kapalı noktayı içeren biricik açık küme bütün uzaydır. Demek ki $\operatorname{Pic}$, yerel parçaların birbirine nasıl uyduğunu görür, başka bir şey görmez.

::: check chk:lbd-picard
1. $\mathcal{L}$, $X$ üzerinde tersinir ve $s \in \Gamma(X, \mathcal{L})$ her sapı üreten bir kesit olsun. $\mathcal{L} \cong \mathcal{O}_X$ olduğunu gösterin.
2. $\mathcal{L}$ demetinin $\mathbb{P}^1_{\mathbb{Q}}$ üzerindeki geçiş fonksiyonu $g_{01} = -t^2$'dir. Hangi $\mathcal{O}(d)$'dir? Kesitlerini bulun.
3. $\operatorname{Spec}\mathbb{Z}/12$ ve $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$ için $\operatorname{Pic}$'i hesaplayın.
4. $f : \mathbb{P}^1_k \to \mathbb{P}^1_k$, $(x_0 : x_1) \mapsto (x_0^3 : x_1^3)$ olsun. $f^\ast$'ı $\operatorname{Pic}(\mathbb{P}^1_k) = \mathbb{Z}$ üzerinde betimleyin.
:::
