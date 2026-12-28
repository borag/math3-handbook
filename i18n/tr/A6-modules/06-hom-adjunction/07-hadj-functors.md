---
title: Eşlenikliğin verdikleri
source: content/A6-modules/06-hom-adjunction/07-hadj-functors.md
source_hash: "f85ee196"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hom ile test edilen tamlık

Bölüm 5, tensör çarpımının sağdan tam olduğunu ve direkt toplamları koruduğunu üreteçler ve bağıntılar yoluyla ispatladı. Bu kısım ikisini de @thm:hadj-adjunction teoreminden yeniden ispatlar. İspat yalnızca eşlenikliği, @thm:hadj-left-exact ve @prop:hadj-sums-products sonuçlarını kullanır. Bu yüzden aynı özelliğe sahip her yapı için geçerlidir. İlk adım, tamlığı ve izomorfizmaları bütün modüllere giden dönüşümlerle test eder.

::: proposition prop:hadj-left-adjoint (Eşlenikliğin verdikleri)
$R$ ve $S$ halka, $M$ de bir $(S, R)$-çift modül olsun.

1. Sol $S$-modüllerinin $A \xrightarrow{f} B \xrightarrow{g} C \to 0$ dizisi, her sol $S$-modülü $P$ için $0 \to \operatorname{Hom}(C, P) \xrightarrow{g^*} \operatorname{Hom}(B, P) \xrightarrow{f^*} \operatorname{Hom}(A, P)$ dizisi tam ise tamdır.
2. Sol $S$-modüllerinin bir $u: X \to Y$ homomorfizması, her sol $S$-modülü $P$ için $u^*: \operatorname{Hom}(Y, P) \to \operatorname{Hom}(X, P)$ birebir ve örten ise bir izomorfizmadır.
3. Sol $R$-modüllerinin her $N' \to N \to N'' \to 0$ tam dizisi için $M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0$ dizisi tamdır.
4. Sol $R$-modüllerinin her $(N_i)_{i \in I}$ ailesi için, bileşenleri $1 \otimes \iota_i$ olan $u: \bigoplus_i (M \otimes_R N_i) \to M \otimes_R \bigoplus_i N_i$ dönüşümü bir izomorfizmadır.
:::

::: proof
1. $P = C/g(B)$ ve $\pi: C \to P$ bölüm dönüşümünü alın. O zaman $g^*(\pi) = \pi g = 0$ olur, dolayısıyla $\pi = 0$ ve $g$ örtendir. $P = C$ alın. O zaman $gf = f^*(g^*(1_C)) = 0$ olur. $P = B/f(A)$ ve $\pi: B \to P$ bölüm dönüşümünü alın. O zaman $f^*(\pi) = \pi f = 0$ olur, dolayısıyla bir $h: C \to P$ için $\pi = g^*(h) = hg$ olur. $g(b) = 0$ ise $\pi(b) = h(g(b)) = 0$ olur, yani $b \in f(A)$.

2. $P = X$ alın. $u^*(v) = vu = 1_X$ olacak şekilde bir $v: Y \to X$ vardır. O zaman $u^*(uv) = uvu = u = u^*(1_Y)$ olur. $P = Y$ için $u^*$ birebir olduğundan $uv = 1_Y$ olur.

3. Dönüşümler $a: N' \to N$ ve $b: N \to N''$ olsun, $P$ bir sol $S$-modül olsun ve $H = \operatorname{Hom}_S(M, P)$ alalım. @thm:hadj-left-exact gereğince $0 \to \operatorname{Hom}_R(N'', H) \to \operatorname{Hom}_R(N, H) \to \operatorname{Hom}_R(N', H)$ dizisi tamdır. @thm:hadj-adjunction teoremindeki $\Phi$ izomorfizmaları şu diziyi bu dizinin üzerine götürür:
$$ 0 \to \operatorname{Hom}_S(M \otimes N'', P) \xrightarrow{(1 \otimes b)^*} \operatorname{Hom}_S(M \otimes N, P) \xrightarrow{(1 \otimes a)^*} \operatorname{Hom}_S(M \otimes N', P) $$
O teoremin 3. maddesi gereğince, $v = 1_P$ ile, $(1 \otimes b)^*$ dönüşümünü $b^*$ dönüşümüne, $(1 \otimes a)^*$ dönüşümünü $a^*$ dönüşümüne çevirirler. Demek ki bu dizi de her $P$ için tamdır. 1. madde iddiayı verir.

4. $P$ bir sol $S$-modül ve $H = \operatorname{Hom}_S(M, P)$ olsun. Şu birebir ve örten dönüşümler vardır:
$$ \begin{aligned} \operatorname{Hom}_S\bigl(M \otimes \textstyle\bigoplus_i N_i, P\bigr) &\cong \operatorname{Hom}_R\bigl(\textstyle\bigoplus_i N_i, H\bigr) \cong \textstyle\prod_i \operatorname{Hom}_R(N_i, H) \\ &\cong \textstyle\prod_i \operatorname{Hom}_S(M \otimes N_i, P) \cong \operatorname{Hom}_S\bigl(\textstyle\bigoplus_i (M \otimes N_i), P\bigr) , \end{aligned} $$
Bunlar @thm:hadj-adjunction ve @prop:hadj-sums-products sonuçlarından gelir. $f$ dönüşümünü bunların içinden izleyin. @thm:hadj-adjunction teoreminin 3. maddesi gereğince $f$ önce $(\Phi(f)\iota_i)_i = (\Phi(f(1 \otimes \iota_i)))_i$ elemanına, sonra $(f(1 \otimes \iota_i))_i$ elemanına, en sonunda $fu$ dönüşümüne gider. Demek ki bileşke $u^*$ dönüşümüdür ve 2. madde iddiayı verir.
:::

::: lean prop:hadj-left-adjoint
:::

Üçüncü ve dördüncü maddeler, @thm:tnsm-right-exact ve @prop:tnsm-direct-sums sonuçlarının ikinci yarısıdır. İlk yarılar, sağ modüller için eşlenikliğin aynı biçimde uygulanmasından çıkar (@exr:hadj-right-adjunction). İspat $M \otimes_R N$'nin kurulumunu hiç kullanmadı. Bu yüzden aynı sonuçlar skalerlerin genişletilmesi ve indüklenmiş modüller için de geçerlidir: $S \otimes_R -$ ve $\operatorname{Ind}_H^G$ koçekirdekleri ve direkt toplamları korur.

## Öbür taraf

Eşleniklik daha fazlasını vermez. Tensör çarpımı birebir dönüşümleri korumak zorunda değildir: $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ dönüşümü $\mathbb{Z}/2$ ile tensörlenince $0$ olur (@sec:tnsm-right-exact). Eşlenikliğin öbür tarafında $\operatorname{Hom}_S(M, -)$ çekirdekleri (@thm:hadj-left-exact) ve çarpımları (@prop:hadj-sums-products) korur, ama koçekirdekleri korumaz ve sonsuz direkt toplamları da korumaz (@sec:hadj-hom).

::: check chk:hadj-functors
1. $\varphi: R \to S$ bir halka homomorfizması olsun. $S \otimes_R \bigl(\bigoplus_i N_i\bigr) \cong \bigoplus_i (S \otimes_R N_i)$ olduğunu gösterin.
2. @prop:hadj-left-adjoint önermesinin 2. maddesinde $P = X$ ve $P = Y$ kullanmak neden yeterlidir?
3. @prop:hadj-left-adjoint önermesinin 3. maddesini $R = S = \mathbb{Z}$ ve $M = \mathbb{Z}/4$ ile kullanarak, $\mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$ tam dizisinden $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ modülünü bulun.
:::
