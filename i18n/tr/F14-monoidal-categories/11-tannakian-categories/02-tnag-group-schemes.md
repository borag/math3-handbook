---
title: Bir cisim üzerinde afin grup şemaları
source: content/F14-monoidal-categories/11-tannakian-categories/02-tnag-group-schemes.md
source_hash: "c80ec83b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$R$'nin bir tersinir elemanı, bir $K[x, x^{-1}] \to R$ homomorfizmasıyla, $R$'nin bir elemanı ise bir $K[x] \to R$ homomorfizmasıyla aynı şeydir. $\operatorname{SL}_2$'de olduğu gibi, sabit bir tek cebir her $R$ için grubu verir. Bütün istediğimiz budur.

::: definition def:tnag-group-scheme (Afin grup şeması)
$K$ üzerinde bir **afin grup şeması** (affine group scheme), bir $\mathcal{O}(G)$ değişmeli cebiri ve $R$'ye göre doğal olan $G(R) \cong \operatorname{Hom}(\mathcal{O}(G), R)$ birebir eşlemeleri bulunan bir $G \colon \mathsf{CAlg}_K \to \mathsf{Grp}$ funktörüdür. $G(R)$'nin elemanları $G$'nin $R$ üzerindeki *noktaları*dır. Bir $G \to G'$ homomorfizması, $G(R) \to G'(R)$ dönüşümleri grup homomorfizmaları olan bir doğal dönüşümdür.
:::

$g \in G(R)$'yi onun $\mathcal{O}(G) \to R$ homomorfizmasıyla özdeşleştiririz ve bu homomorfizmanın $f$'deki değeri için $f(g) \in R$ yazarız. Demek ki $\mathcal{O}(G)$, $G$ üzerindeki *fonksiyonların cebiri*dir. Tek bir izomorfizma farkıyla tektir. Değişmeli cebirlerin $g, h \colon A \to R$ homomorfizmaları için $[g, h] \colon A \otimes A \to R$, $f \otimes f' \mapsto f(g) f'(h)$ homomorfizması olsun.

::: theorem thm:tnag-hopf (Afin grup şemaları değişmeli Hopf cebirleridir)
$K$ herhangi bir cisim olsun.

1. $H$ bir değişmeli Hopf cebiri ise $R \mapsto \operatorname{Hom}(H, R)$, çarpımı, birim elemanı ve tersi şunlar olan bir afin grup şemasıdır:
$$ gh = [g, h] \circ \Delta , \qquad 1 = \eta_R \circ \varepsilon , \qquad g^{-1} = g \circ S . $$ {#eq:tnag-group-law}
2. $G$ bir afin grup şeması ise $\mathcal{O}(G)$ üzerinde, @eq:tnag-group-law eşitliklerinin $G$'nin grup işlemi olduğu tam olarak bir Hopf cebiri yapısı vardır.
3. $G \to G'$ homomorfizmaları, $g \mapsto g \circ \varphi$ ile, $\mathcal{O}(G') \to \mathcal{O}(G)$ Hopf cebiri homomorfizmalarına karşılık gelir. Demek ki $K$ üzerindeki afin grup şemalarının kategorisi, değişmeli Hopf cebirlerinin kategorisinin karşıtına denktir.
:::

::: proof
*Madde 1.* $gh$ çarpımı, $g$ ile $h$'nin [[convolution-of-linear-maps|evrişimidir]]. $R$ değişmeli olduğundan bir cebir homomorfizmasıdır. @prop:hpfm-convolution gereğince birleşmelidir ve birimi $\eta_R \circ \varepsilon$'dur. $H$ değişmeli olduğundan @thm:hpfm-antipode gereğince $S$ bir cebir homomorfizmasıdır, dolayısıyla $g \circ S$ de öyledir. @prop:hpfm-convolution içindeki madde 2 gereğince $g^{-1} g = g \circ (S * 1_H) = 1$ ve $g g^{-1} = g \circ (1_H * S) = 1$ olur. Bir $u \colon R \to R'$ homomorfizması için aynı önerme $u \circ (gh) = (u \circ g)(u \circ h)$ verir.

*Madde 2.* $A = \mathcal{O}(G)$ yazın. $G(A \otimes A)$ grubunun $i_1(f) = f \otimes 1$ ve $i_2(f) = 1 \otimes f$ olan iki elemanı vardır. $\Delta$ bunların $i_1 i_2$ çarpımı olsun. $g, h \in G(R)$ için $[g, h] \circ i_1 = g$ ve $[g, h] \circ i_2 = h$ olur. $G$ gruplara giden bir funktör olduğundan $G([g, h])$, $i_1 i_2$ çarpımını $gh$'ye gönderir. Demek ki $gh = [g, h] \circ \Delta$ olur. $\varepsilon$, $G(K)$'nin birim elemanı olsun. O zaman $\eta_R \circ \varepsilon$, $G(R)$'nin birim elemanıdır. $S$, $1_A$'nın $G(A)$ grubundaki tersi olsun. $G(g) \colon G(A) \to G(R)$ homomorfizması $1_A$'yı $g$'ye gönderir, dolayısıyla $S$'yi $g^{-1}$'e gönderir. Bu, $g^{-1} = g \circ S$ demektir.

$G(A \otimes A \otimes A)$ içinde $j_1, j_2, j_3$, $A$'nın üç kapsama dönüşümü olsun. Çarpım formülü gereğince $(j_1 j_2) j_3 = (\Delta \otimes 1) \circ \Delta$ ve $j_1 (j_2 j_3) = (1 \otimes \Delta) \circ \Delta$ olur, dolayısıyla $\Delta$ kobirleşme yasasını sağlar. $G(A)$ içinde $1_A \cdot 1 = 1_A$ eşitliği $(1 \otimes \varepsilon) \circ \Delta = 1_A$ demektir, $1 \cdot 1_A = 1_A$ ise öbür kobirim yasasıdır. $G(A)$ içindeki $S \cdot 1_A = 1 = 1_A \cdot S$ eşitlikleri @eq:hpfm-antipode içindeki iki eşitliktir. Demek ki $A$ bir Hopf cebiridir. Yapı tektir, çünkü @eq:tnag-group-law, $\Delta = i_1 i_2$ olmasını zorunlu kılar ve o zaman $\varepsilon$ ile $S$ belirlenmiştir.

*Madde 3.* Yoneda lemması (@thm:yon-lemma) gereğince kümelere giden funktörlerin $G \to G'$ doğal dönüşümleri, $\varphi \colon \mathcal{O}(G') \to \mathcal{O}(G)$ cebir homomorfizmaları için $g \mapsto g \circ \varphi$ dönüşümleridir. $\varphi$, $\Delta$ ve $\varepsilon$'u koruyorsa @prop:hpfm-convolution gereğince $g \mapsto g \circ \varphi$ çarpımları korur. Tersine, çarpımları koruduğunu varsayalım. $i_1 i_2 = \Delta$ çarpımı için bu $\Delta \circ \varphi = (i_1 \circ \varphi)(i_2 \circ \varphi) = (\varphi \otimes \varphi) \circ \Delta'$ demektir. Birim elemanlar birim elemanlara gider, dolayısıyla $\varepsilon \circ \varphi = \varepsilon'$ olur. @thm:hpfm-antipode gereğince böyle bir $\varphi$ antipotları korur. Madde 1 ve 2 ile birlikte bu, denkliktir.
:::

@fig:tnag-hopf-dictionary iki tarafı gösterir.

::: figure fig:tnag-hopf-dictionary {fig=f14-tnag-hopf-dictionary width=0.95}
Solda: bir grubun dönüşümleri. Sağda: grubun fonksiyonlar cebirinin, bütün okları ters çevrilmiş dönüşümleri. Ortadaki formül bunları birbirine bağlar, son satır ise birleşme yasasıdır.
:::

## Örnekler

::: example ex:tnag-groups (Altı afin grup şeması)
Her durumda koçarpım grup işleminden gelir.

1. *Toplamsal grup* $\mathbb{G}_a$ için, toplamayla, $\mathbb{G}_a(R) = R$'dir. Burada $\mathcal{O}(\mathbb{G}_a) = K[x]$ ve $\Delta(x) = x \otimes 1 + 1 \otimes x$ olur.
2. *Çarpımsal grup* $\mathbb{G}_m$ için $\mathbb{G}_m(R) = R^\times$'tir. Burada $\mathcal{O}(\mathbb{G}_m) = K[x, x^{-1}]$ ve $\Delta(x) = x \otimes x$ olur.
3. $n \geq 1$ için *birim kökler* $\mu_n(R) = \{ r \in R : r^n = 1 \}$'dir; $\Delta(x) = x \otimes x$ ile $\mathcal{O}(\mu_n) = K[x]/(x^n - 1)$ olur.
4. $\operatorname{GL}_n(R)$ grubu için, $\Delta(x_{ij}) = \sum_k x_{ik} \otimes x_{kj}$ ile, $\mathcal{O}(\operatorname{GL}_n) = K[x_{ij}, 1/\det]$'tir. Sonlu boyutlu bir $V$ uzayı için $\operatorname{GL}_V(R)$, $V \otimes R$ $R$-modülünün otomorfizmaları grubudur.
5. $K$'nin karakteristiği $p > 0$ olsun. O zaman $\alpha_p(R) = \{ r \in R : r^p = 0 \}$ toplama altında bir gruptur, çünkü $(r + s)^p = r^p + s^p$ olur. Burada, $\Delta(x) = x \otimes 1 + 1 \otimes x$ ile, $\mathcal{O}(\alpha_p) = K[x]/(x^p)$'dir.
6. Sonlu bir $\Gamma$ grubu, $\mathcal{O} = K^\Gamma$, yani $\Gamma$ üzerindeki fonksiyonların cebiri olan *sabit grubu* verir. $R$ üzerinde bir nokta, $g \neq h$ için $e_g e_h = 0$ ve $\sum_g e_g = 1$ olan $e_g \in R$ idempotentlerinin bir seçimidir. $R \neq 0$'ın yalnızca $0$ ve $1$ idempotentleri varsa tam olarak bir $e_g$, $1$'dir ve noktaların grubu $\Gamma$'dır.
:::

::: example ex:tnag-mu-three (Görmediğiniz noktalar)
$\mathcal{O}(\mu_3) = K[x]/(x^3 - 1)$ cebirinin boyutu her cisim üzerinde 3'tür. Ama $\mu_3$'ün $\mathbb{Q}$ üzerinde bir, $\mathbb{C}$ üzerinde üç noktası vardır. Karakteristik 3'te $x^3 - 1 = (x - 1)^3$ olur, dolayısıyla her cisim üzerinde bir nokta vardır. Ama $e^2 = 0$ olan $\mathbb{F}_3[e]$ üzerinde üç nokta vardır: $1$, $1 + e$ ve $1 - e$.

Aynı biçimde $\alpha_p$'nin her cisim üzerindeki tek noktası $0$'dır ve cebirinin boyutu $p$'dir. Demek ki cisimler üzerindeki noktalar grubu belirlemez.
:::

$\mathbb{G}_m$ ve $\mu_n$'nin cebirleri $K[\mathbb{Z}]$ ve $K[\mathbb{Z}/n]$ grup cebirleridir.

::: definition def:tnag-diagonalizable (Köşegenleştirilebilir grup şeması)
$\Gamma$, çarpmayla yazılmış bir Abel grubu olsun. $\mathcal{O}(D(\Gamma)) = K[\Gamma]$ ve $\Delta(\gamma) = \gamma \otimes \gamma$ olan $D(\Gamma)$ afin grup şemasının noktaları $D(\Gamma)(R) = \operatorname{Hom}(\Gamma, R^\times)$'tir. Bir $D(\Gamma)$'ya izomorf olan bir afin grup şemasına **köşegenleştirilebilir grup şeması** (diagonalizable group scheme) denir.
:::

Demek ki $\mathbb{G}_m = D(\mathbb{Z})$ ve $\mu_n = D(\mathbb{Z}/n)$ olur. $\mathbb{G}_a$ grubu köşegenleştirilebilir değildir: grup benzeri elemanlar $K[\Gamma]$'yı gerer, $K[x]$'te ise tek grup benzeri eleman $1$'dir (@exr:tnag-ga-gm).

## Cebirsel gruplar ve kapalı alt gruplar

::: definition def:tnag-algebraic (Cebirsel ve sonlu)
$\mathcal{O}(G)$ sonlu üreteçli bir cebirse $G$ afin grup şeması *cebirsel*dir. $\mathcal{O}(G)$'nin boyutu sonluysa $G$ *sonlu*dur. $\mathcal{O}(G) \to \mathcal{O}(N)$ örten ise bir $f \colon N \to G$ homomorfizması bir *kapalı gömme*dir.
:::

@ex:tnag-groups içindeki gruplar cebirseldir; 3, 5 ve 6 numaralı olanlar sonludur. $D(\Gamma)$ grubu ancak ve ancak $\Gamma$ sonlu üreteçli ise cebirseldir. $K[\Gamma]$'nın sonlu sayıda elemanı, sonlu üreteçli bir $\Gamma'$ alt grubu için $K[\Gamma']$'nün içindedir. Tersine, $\Gamma$'nın üreteçleri ve onların tersleri $K[\Gamma]$ cebirini üretir.

Bir $A$ değişmeli Hopf cebirinin bir *Hopf ideali*, $\Delta(J) \subseteq J \otimes A + A \otimes J$, $\varepsilon(J) = 0$ ve $S(J) \subseteq J$ olan bir $J$ idealidir.

::: proposition prop:tnag-closed (Kapalı alt gruplar Hopf idealleridir)
$G$ bir afin grup şeması ve $A = \mathcal{O}(G)$ olsun. $J$, $A$'nın bir Hopf ideali ise bütün $f \in J$ için $f(g) = 0$ olan $g \in G(R)$ noktaları bir $N(R)$ alt grubu oluşturur ve $N$, $\mathcal{O}(N) = A/J$ olan bir afin grup şemasıdır. Tersine, örten bir $A \to B$ Hopf cebiri homomorfizmasının çekirdeği bir Hopf idealidir. Demek ki her kapalı gömme, bu $N$'lerden birinin üzerine bir izomorfizmadır.
:::

::: proof
$A \otimes A \to A/J \otimes A/J$'nin çekirdeği $J \otimes A + A \otimes J$'dir. Demek ki bir Hopf ideali için $\Delta$, $\varepsilon$ ve $S$ dönüşümleri $A/J$ üzerinde dönüşümler indükler ve $A/J$ bir Hopf cebiridir. Noktaları, $J$ üzerinde sıfır olan $A \to R$ homomorfizmalarıdır ve çarpımları $G(R)$'nin çarpımıdır. Tersine $\pi \colon A \to B$, çekirdeği $J$ olan örten bir homomorfizma olsun. O zaman $(\pi \otimes \pi) \Delta(J) = \Delta \pi(J) = 0$ olur, dolayısıyla $\Delta(J)$, $\pi \otimes \pi$'nin $J \otimes A + A \otimes J$ çekirdeğinin içindedir. Ayrıca $\varepsilon(J) = \varepsilon \pi(J) = 0$ ve $\pi S(J) = S \pi(J) = 0$ olur. Son iddia $B \cong A/J$'dir.
:::

Örneğin $\operatorname{SL}_n$, $\operatorname{GL}_n$'nin $(\det - 1)$ ideali için olan kapalı alt grubudur. $K[x]$'in $(x^2)$ ideali karakteristik 0'da bir Hopf ideali değildir. $\Delta(x^2) = x^2 \otimes 1 + 2 x \otimes x + 1 \otimes x^2$ olur ve $2 x \otimes x$, $K[x]/(x^2) \otimes K[x]/(x^2)$ içinde $0$ değildir.

::: check chk:tnag-group-schemes
1. $x \mapsto x^2$ olan $K[x, x^{-1}] \to K[x, x^{-1}]$ dönüşümüne hangi grup homomorfizması karşılık gelir? Bu bir kapalı gömme midir?
2. $f \colon G \to G'$ bir homomorfizma olsun. $R \mapsto \ker(G(R) \to G'(R))$ neden $G$'nin bir kapalı alt grubudur?
3. Hangi $n$ ve hangi $K$ için $K$ üzerindeki $\mu_n$, $\mathbb{Z}/n$ sabit grubuna izomorftur?
:::
