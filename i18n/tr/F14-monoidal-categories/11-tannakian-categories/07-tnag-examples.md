---
title: Üç kategori ve grupları
source: content/F14-monoidal-categories/11-tannakian-categories/07-tnag-examples.md
source_hash: "bedefe06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dereceli uzayların, soyut $\mathbb{Z}$ grubunun temsillerinin ve sonlu bir grubun temsillerinin unutkan funktörleri vardır. Demek ki bu kategorilerin her birinin bir grup şeması vardır. Bu hangisidir?

## Dereceli uzaylar

::: proposition prop:tnag-graded (Dereceli uzaylar)
$\Gamma$ bir Abel grubu ve $K$ herhangi bir cisim olsun. $\mathcal{C}$, $(V \otimes W)_\gamma = \bigoplus_{\alpha \beta = \gamma} V_\alpha \otimes W_\beta$ ve takasla, sonlu boyutlu, $\Gamma$-dereceli $V = \bigoplus_\gamma V_\gamma$ uzaylarının kategorisi olsun. Unutkan funktör için grubu, $D(\Gamma)$ [[diagonalizable-group-scheme|köşegenleştirilebilir grup şemasıdır]]. Bir $\chi \in \operatorname{Hom}(\Gamma, R^\times)$ noktası, $V_\gamma \otimes R$ üzerinde $\chi(\gamma)$ skaleriyle etki eder.
:::

::: proof
@ex:rphf-comodules içindeki madde 2 gereğince $K[\Gamma]$ üzerinde bir komodül, $v \in V_\gamma$ için $\rho(v) = v \otimes \gamma$ olan $\Gamma$-dereceli bir uzaydır. $V \otimes W$ üzerindeki @eq:rphf-comodule-tensor koetkisi, $v \in V_\alpha$ ve $w \in W_\beta$ için $v \otimes w$'yi $v \otimes w \otimes \alpha \beta$'ya gönderir. Demek ki aynı tensör çarpımı, takas ve unutkan funktörle $\mathcal{C} = \operatorname{Rep}_K(D(\Gamma))$ olur ve @thm:tnag-recover grubu verir. Etki, @eq:tnag-action ile verilen etkidir.
:::

$\Gamma = \mathbb{Z}$ için grup $\mathbb{G}_m$'dir ve @sec:tnag-opening kısmındaki gibi $t \in R^\times$, $V_n$ üzerinde $t^n$ ile etki eder.

## Tam sayıların temsilleri

Soyut $\mathbb{Z}$ grubunun bir temsili, bir tek tersinir $T$ dönüşümü olan bir uzaydır.

::: lemma lem:tnag-jordan (Çarpımsal Jordan ayrışımı)
$K$ cebirsel kapalı bir cisim ve $T$, $K$ üzerinde sonlu boyutlu bir $V$ uzayının tersinir bir doğrusal dönüşümü olsun. $T = T_s T_u = T_u T_s$ olan, $T_s$'nin köşegenleştirilebilir ve $T_u - 1$'in nilpotent olduğu tam olarak bir $(T_s, T_u)$ doğrusal dönüşümler ikilisi vardır. $V_\lambda = \{ v : (T - \lambda)^n v = 0 \text{, şu değerlerden biri için: } n \}$ üzerinde $T_s$ dönüşümü $\lambda$ skaleridir.
:::

$U - 1$ nilpotent ise bir $U$ doğrusal dönüşümü *unipotent*tir. Demek ki $T_u$, $T$'nin *unipotent parçası*, $T_s$ ise *yarı basit parçası*dır.

::: proof
@thm:minp-jordan-chevalley gereğince $T = D + M$, $DM = MD$, $D$ köşegenleştirilebilir ve $M$ nilpotent olan tam olarak bir $(D, M)$ ikilisi vardır. $V$ uzayı $V_\lambda$'ların direkt toplamıdır. Her $V_\lambda$ üzerinde $\lambda$ olan $D'$ dönüşümü ile $T - D'$ dönüşümü bu özellikleri taşır, dolayısıyla $D = D'$ olur. $T$ tersinir olduğundan $V_\lambda \neq 0$ olan bütün $\lambda$'lar $0$'dan farklıdır ve $D$ tersinirdir. $T_s = D$ ve $T_u = 1 + D^{-1} M$ yazın. O zaman $T_s T_u = D + M = T$ olur ve $D^{-1}$ ile $M$ değişmeli olduğundan $D^{-1} M$ nilpotenttir. Tersine $(T_s, T_u)$ lemmadaki gibi olsun. O zaman $T = T_s + T_s (T_u - 1)$ olur; ikinci terim nilpotenttir ve $T_s$ ile değişmelidir. Demek ki $T_s = D$ ve $T_u = D^{-1} T$'dir.
:::

::: example ex:tnag-jordan (Bir matris)
$T = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ olsun. Tek özdeğer 2'dir, dolayısıyla
$$ T_s = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} , \qquad T_u = \begin{pmatrix} 1 & \frac{1}{2} \\ 0 & 1 \end{pmatrix} , \qquad \log T_u = \begin{pmatrix} 0 & \frac{1}{2} \\ 0 & 0 \end{pmatrix} . $$
@fig:tnag-jordan içindeki resme bakın.
:::

::: figure fig:tnag-jordan {fig=f14-tnag-jordan width=0.95}
@ex:tnag-jordan içindeki $T$ dönüşümü, birim kare üzerinde iki adımda. Unipotent parça $T_u$ kareye bir kayma uygular ve alan 1 kalır. Yarı basit parça $T_s$ bütün vektörleri 2 ile çarpar.
:::

::: theorem thm:tnag-integers ($\mathbb{Z}$'nin temsillerinin grubu)
$K$, karakteristiği 0 olan cebirsel kapalı bir cisim ve, $K^\times$ soyut bir grup olarak alınmak üzere, $G = \mathbb{G}_a \times D(K^\times)$ olsun. $\mathcal{C}$, $\otimes$ üzerinde köşegen etki ve takasla, soyut $\mathbb{Z}$ grubunun sonlu boyutlu temsillerinin kategorisi olsun.

1. Uzayları ve doğrusal dönüşümleri değiştirmeyen bir $\operatorname{Rep}_K(G) \to \mathcal{C}$ simetrik monoidal kategori izomorfizması vardır. Demek ki $\mathcal{C}$'nin unutkan funktör için grubu $G$'dir.
2. $\mathbb{Z}$'nin üreteci, $G(K) = K \times \operatorname{Hom}(K^\times, K^\times)$'in $(1, \operatorname{id})$ noktası olarak etki eder.
:::

::: proof
*Adım 1: $G$'nin temsilleri.* $G$'nin $(r, \chi) = (r, 1)(0, \chi)$ noktaları, iki çarpanın birbiriyle değişmeli noktalarının çarpımlarıdır. Demek ki $G$'nin $V$ üzerinde bir temsili, $\mathbb{G}_a$'nın bir temsili ile $D(K^\times)$'in bir temsilidir; bu iki temsil birbiriyle değişmelidir. @prop:tnag-graded gereğince ikincisi bir $V = \bigoplus_{\lambda \in K^\times} V_\lambda$ derecelendirmesidir.

Birincisi için $K[x]$'in koetkisini $\rho(v) = \sum_i M_i(v) \otimes x^i$ olarak yazın. Her $v$ için toplam sonludur ve $V$ sonlu boyutludur, dolayısıyla büyük $i$'ler için $M_i = 0$ olur. Bir komodülün yasaları şunlardır:
$$ M_0 = 1 , \qquad M_i M_j = \tbinom{i + j}{i} M_{i + j} . $$ {#eq:tnag-additive-comodule}
Karakteristik 0'da bu, $M = M_1$ için $M_i = M^i / i!$ olduğunu söyler ve $M$ nilpotenttir. Tersine her nilpotent $M$ bir koetki verir. Demek ki $r \in R$, $\exp(rM)$ olarak etki eder. İki etki bütün $R$'ler üzerinde ancak ve ancak $M$ derecelendirmeyi koruyorsa birbiriyle değişmelidir. Bunu görmek için $R = K[x] \otimes K[K^\times]$'i, $\mathbb{G}_a$'nın $x$ noktasını ve $D(K^\times)$'in $\lambda \mapsto \lambda$ noktasını alın. $v \in V_\lambda$ ve, $w_\mu \in V_\mu$ olmak üzere, $M_i(v) = \sum_\mu w_\mu$ için $\sum_\mu w_\mu \otimes x^i \otimes \mu$ ile $\sum_\mu w_\mu \otimes x^i \otimes \lambda$'yı karşılaştırırız.

Demek ki $G$'nin bir temsili, derecesi $0$ olan bir $M$ nilpotent dönüşümüyle birlikte dereceli bir $V = \bigoplus_\lambda V_\lambda$ uzayıdır ve temsil dönüşümleri, derecelendirmeyi koruyan ve $M$ ile değişmeli olan doğrusal dönüşümlerdir.

*Adım 2: funktör.* $(V, M)$'yi, $V_\lambda$ üzerinde $T = \lambda \exp(M)$ olmak üzere, $V$'ye göndeririz. Bu, $(1, \operatorname{id})$ noktasının etkisidir; bu da ikinci iddiadır. $G(K)$'nin noktaları $V \otimes W$ üzerinde $T \otimes T$ ile etki ettiğinden funktör tensör çarpımlarını korur. Takası ve birim nesneyi değiştirmez.

*Adım 3: ters.* $T$, $V$'nin tersinir bir dönüşümü olsun. @lem:tnag-jordan gereğince $T = T_s T_u$'dur ve üzerlerinde $T_s = \lambda$ olan $V_\lambda$ uzayları bir derecelendirmedir.
$$ M = \log T_u = \sum_{i \geq 1} \frac{(-1)^{i - 1}}{i} (T_u - 1)^i $$
dönüşümü nilpotenttir, $T_u$, $T_s$ ile değişmeli olduğundan derecelendirmeyi korur ve $\exp(M) = T_u$ olur. Öbür yönde, $V_\lambda$ üzerinde $T = \lambda \exp(M)$ ise lemmadaki teklik gereğince $T_s$, $V_\lambda$ üzerinde $\lambda$'dır ve $T_u = \exp(M)$'dir; $\log \exp(M) = M$ olur. Demek ki iki kuruluş nesneler üzerinde birbirinin tersidir.

*Adım 4: morfizmalar.* $h \colon V \to W$, $hT = T'h$ olan bir doğrusal dönüşüm olsun. O zaman $(T' - \lambda)^n h = h (T - \lambda)^n$ olduğundan $h$, $V_\lambda$'yı $W_\lambda$'ya gönderir. Demek ki $h T_s = T'_s h$, dolayısıyla $h T_u = T'_u h$ olur ve $h$, $T_u$ ve $T'_u$'nun polinomları olan $M$ ve $M'$ ile değişmelidir. Tersine, derecelendirmeleri koruyan ve $M$ ve $M'$ ile değişmeli olan bir dönüşüm $hT = T'h$ eşitliğini sağlar. Demek ki funktör bir kategori izomorfizmasıdır. @thm:tnag-recover gereğince $\mathcal{C}$'nin grubu $G$'dir.
:::

$\mathbb{Z}$ grubunun bir üreteci vardır, ama $G(K)$ büyüktür: her $\chi \colon K^\times \to K^\times$ homomorfizması, $V_\lambda$ üzerinde $\chi(\lambda)$ olan bir doğal aile verir.

## Sonlu gruplar

::: example ex:tnag-finite-groups (Sonlu gruplar için Tannaka teoremi yeniden)
$\Gamma$ sonlu bir grup ve $K$ herhangi bir cisim olsun. @ex:rphf-comodules içindeki madde 1 gereğince $\Gamma$'nın temsilleri $K^\Gamma$ üzerindeki komodüllerdir. Demek ki $\operatorname{Rep}_K(\Gamma)$, $\mathcal{O}(G) = K^\Gamma$ olan sabit $G$ grup şemasının kategorisidir. @thm:tnag-recover gereğince $\omega$'nın $K$ üzerindeki tensör otomorfizmaları $G(K)$'nin elemanlarıdır ve @ex:tnag-groups gereğince $G(K) = \Gamma$ olur.
:::

::: check chk:tnag-examples
1. $T = \begin{pmatrix} 3 & 6 \\ 0 & 3 \end{pmatrix}$ için $T_s$, $T_u$ ve $\log T_u$'yu bulun.
2. @thm:tnag-integers ispatı karakteristik 0'ı nerede kullanır? Karakteristik $p$'de, $T - 1$'i nilpotent olan her $T$'nin bir $k$ için $T^{p^k} = 1$ eşitliğini sağladığını gösterin.
3. Karakteristik 2'de, takasla birlikte $\mathbb{Z}/2$-dereceli uzaylara hangi grup karşılık gelir?
:::
