---
title: "Dört doğruyu kesen doğrular"
source: content/G7-algebraic-varieties/10-grassmannians/01-grsm-opening.md
source_hash: "49634b08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koordinatlarda dört doğru

Uzayda, birbirini kesmeyen üç doğrunun birçok ortak transversali, yani üçünü de kesen birçok doğru vardır. Bunların kaçı dördüncü bir doğruyu da keser?

Bir örneği hesaplayalım. $\mathbb{P}^3$'ün noktalarını $[u_0 : u_1 : v_0 : v_1]$ olarak ya da, $u, v \in k^2$ ikisi birden $0$ olmayan iki vektör olmak üzere, $[u : v]$ olarak yazın. $A$, $k$ üzerinde $2 \times 2$ bir matris olsun. Dört doğru şunlardır:
$$ L_1 : u = 0 , \qquad L_2 : v = 0 , \qquad L_3 : u = v , \qquad L_4 : u = Av . $$ {#eq:grsm-model}
Her biri iki doğrusal denklemle verilir.

::: example ex:grsm-golden (İki transversal ve altın oran)
$L$; $L_1$, $L_2$ ve $L_3$'ü kesen bir doğru olsun. $a, b \ne 0$ olmak üzere, $L_1$ üzerinde bir $[0 : b]$ noktası ve $L_2$ üzerinde bir $[a : 0]$ noktası vardır. Bu iki nokta farklıdır, dolayısıyla $L$, $[sa : tb]$ noktalarından oluşur. Bunlardan biri $L_3$ üzerindedir, dolayısıyla bir $(s, t) \ne (0, 0)$ için $sa = tb$ olur. Demek ki $a$ ile $b$ orantılıdır ve $b = a$ alabiliriz. Öyleyse
$$ L = T_a = \{ [sa : ta] : [s : t] \in \mathbb{P}^1 \} , \qquad a \in k^2 , \ a \ne 0 . $$ {#eq:grsm-transversal}
Tersine, her $T_a$; $L_1$, $L_2$ ve $L_3$'ü, sırasıyla $s = 0$, $t = 0$ ve $s = t$ olan noktalarda keser.

$T_a$ doğrusu $L_4$'ü ancak ve ancak bir $(s, t) \ne (0, 0)$ için $sa = tAa$ ise keser. $t = 0$ için bu, $s = 0$ da verir, dolayısıyla $t \ne 0$'dır. Demek ki koşul, $a$'nın $A$'nın $s/t$ özdeğerine ait bir [[eigenvector|özvektörü]] olduğunu söyler. Öyleyse dört doğrunun transversalleri $A$'nın özdoğrularına aittir.

Şunu alın:
$$ A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} . $$
Karakteristik polinomu $x^2 - x - 1$'dir. $\mathbb{R}$ üzerinde bunun iki kökü, altın oran olan $\varphi = (1 + \sqrt 5)/2$ ile $1 - \varphi = -1/\varphi$'dir. Özvektörler $(\varphi, 1)$ ve $(1 - \varphi, 1)$'dir. Demek ki dört doğruyu tam iki doğru keser (@fig:grsm-opening) ve bunların koordinatları $\sqrt 5$'i gerektirir; oysa dört doğrunun denklemlerinde yalnızca $0$, $1$ ve $-1$ katsayıları vardır.
:::

Başka matrisler başka yanıtlar verir. Şu matris için
$$ A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} $$
karakteristik polinom $x^2 + 1$'dir. $\mathbb{R}$ üzerinde transversal yoktur. $\mathbb{C}$ üzerinde, özdeğerleri $i$ ve $-i$ olan iki transversal vardır. Demek ki gerçek uzaydaki bir resim, iki doğrunun bulunduğu yerde hiç doğru göstermeyebilir. Bir $A$ skaler matrisi için sıfırdan farklı her vektör bir özvektördür ve sonsuz çoklukta transversal vardır.

## Doğruların bir uzayı

Sayı neden sonlu olsun ve neden iki olsun? Uzaydaki bir doğrunun dört parametresi vardır: genel olarak doğru, sabit tutulan iki düzlemi kestiği noktalarla verilir ve bunların her birinin iki koordinatı vardır. Verilen bir doğruyu kesmek bir koşuldur. Öyleyse dört koşul geriye sonlu sayıda doğru bırakmalıdır. Bu yalnızca bir tahmindir ve skaler matrislerin gösterdiği gibi geçersiz olabilir.

Bunu bir ispata dönüştürmek için, noktaları $\mathbb{P}^3$'ün doğruları olan bir varyete gerekir. Bu, sonraki iki kısmın Grassmann varyetesidir ve $\mathbb{P}^5$ içinde $2$ dereceli bir hiperyüzeydir. Verilen bir doğruyu kesmek, bunun üzerinde bir doğrusal denklemdir. $\mathbb{P}^5$ içinde dört doğrusal denklem genel olarak geriye bir doğru bırakır ve bir doğru, $2$ dereceli bir hiperyüzeyi genellikle iki noktada keser. @sec:grsm-four-lines bunu bir teoreme dönüştürür.

::: check chk:grsm-opening
1. $A$, elemanları $2$ ve $3$ olan köşegen matris ve $\operatorname{char} k = 0$ olsun. @eq:grsm-model ile verilen doğruların iki transversalini ve bunların $L_4$'ü kestiği noktaları bulun.
2. Hangi $A$'lar için $L_3$ ile $L_4$ doğruları kesişir? Hangi $A$'lar için $L_1$ ile $L_4$ kesişir?
3. $\operatorname{char} k = 5$ ve $A$, @ex:grsm-golden örneğindeki matris olsun. Dört doğrunun hepsini kaç doğru keser?
:::
