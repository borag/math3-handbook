---
title: Üç çarpım
source: content/F14-monoidal-categories/01-monoidal-categories/01-mnct-opening.md
source_hash: "988b4688"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümeler, vektör uzayları ve funktörler çarpılabilir. Bu çarpımlardan biri için verilen bir ispatın hepsi için bir ispat olması için bu çarpımlar hakkında ne söylemek gerekir?

## Kümeler

$X = Y = Z = \{0, 1\}$ olsun. $(X \times Y) \times Z$ kümesinin, ilk bileşeni bir ikili olan $((0, 1), 1)$ elemanı vardır. $X \times (Y \times Z)$ kümesinin, ilk bileşeni bir sayı olan $(0, (1, 1))$ elemanı vardır. Demek ki bu iki küme eşit değildir. Şu dönüşüm
$$ \alpha \colon (X \times Y) \times Z \to X \times (Y \times Z) , \qquad ((x, y), z) \mapsto (x, (y, z)) , $$ {#eq:mnct-alpha-sets}
birebir örtendir. Bir $1 = \{\ast\}$ noktasıyla $1 \times X \to X$, $(\ast, x) \mapsto x$ ve $X \times 1 \to X$, $(x, \ast) \mapsto x$ birebir örten dönüşümlerini de elde ederiz.

$p_n$, $n$ çarpanı parantezlemenin yollarının sayısı olsun. Oluşturduğumuz son çarpım, çarpanları ilk $k$ çarpan ve son $n - k$ çarpan olarak ayırır. Buna göre $p_1 = 1$ ve
$$ p_n = p_1 p_{n-1} + p_2 p_{n-2} + \dots + p_{n-1} p_1 . $$
Bu, $p_2 = 1$, $p_3 = 1 + 1 = 2$, $p_4 = 2 + 1 + 2 = 5$ ve $p_5 = 5 + 2 + 2 + 5 = 14$ verir. Demek ki beş kümenin 14 çarpımı vardır ve $\alpha$ dönüşümlerinden oluşan birçok yol birinden diğerine götürür. Bütün yollar aynı sonucu verir mi?

## Vektör uzayları

$U$, $V$ ve $W$ bir $K$ cismi üzerinde vektör uzayları olsun. $(U \otimes V) \otimes W$ ve $U \otimes (V \otimes W)$ uzayları da farklıdır. Şu dönüşüm
$$ \alpha \colon (u \otimes v) \otimes w \mapsto u \otimes (v \otimes w) $$
bir izomorfizmadır. A2 bunu sonlu boyutlu uzaylar için ispatlar (@thm:tp-isomorphisms) ve @sec:mnct-examples kısmında çift modüller için verilen argüman bütün uzayları kapsar. Bunu seçmek için bir neden var mı? $(u \otimes v) \otimes w \mapsto -u \otimes (v \otimes w)$ ile verilen $-\alpha$ dönüşümü de bir izomorfizmadır. O da taban seçimi gerektirmez.

Dört çarpan farkı gösterir. $((U \otimes V) \otimes W) \otimes X$ uzayından $U \otimes (V \otimes (W \otimes X))$ uzayına iki adımda ya da üç adımda gidebiliriz (@fig:mcc-pentagon). $\alpha$ ile her iki yol aynı dönüşümü verir. $-\alpha$ ile kısa yolun işareti $(-1)^2 = 1$, uzun yolun işareti $(-1)^3 = -1$ olur. $K$ içinde $1 \neq -1$ ise ve hiçbir uzay sıfır değilse iki sonuç farklıdır. Demek ki doğal bir izomorfizma yeterli değildir. Dört çarpan üzerinde bir eşitlik de istemeliyiz.

## Funktörler

$F$, $G$ ve $H$, bir $\mathcal{C}$ kategorisinden kendisine funktörler olsun. Bunların çarpımı bileşkedir. $(F \circ G) \circ H$ ve $F \circ (G \circ H)$ funktörlerinin her ikisi de bir $X$ nesnesini $F(G(H(X)))$ nesnesine gönderir ve morfizmalar üzerinde de aynıdırlar. Demek ki iki funktör eşittir ve parantezlerin bir anlamı yoktur. Birim, birim funktördür ve $1 \circ F = F = F \circ 1$ kesin olarak sağlanır.

## Üç yerde bir önerme

Üç durumun hepsinde geçerli olan bir olgu şudur. Noktadan kendisine giden iki dönüşüm değişmelidir, çünkü böyle yalnız bir dönüşüm vardır. İki $K \to K$ doğrusal dönüşümü değişmelidir, çünkü bunlar skalerlerle çarpmalardır. Birim funktörden kendisine giden iki doğal dönüşüm de değişmelidir: $\sigma, \tau \colon 1_{\mathcal{C}} \Rightarrow 1_{\mathcal{C}}$ için, $\sigma$'nın $\tau_X \colon X \to X$ morfizmasına ait doğallık karesi $\sigma_X \circ \tau_X = \tau_X \circ \sigma_X$ olduğunu söyler.

Her seferinde önerme, çarpımın biriminin endomorfizmaları hakkındadır. Ortak bir ispat için, her örnekte geçerli olan ve yeterince güçlü olan kısa bir aksiyom listesine ihtiyacımız vardır.

::: check chk:mnct-opening
1. Dört çarpanı, $a$, $b$, $c$, $d$'yi, parantezlemenin beş yolunu yazın. Bunlardan hangilerine $((ab)c)d$'den, bir parantez çiftini sağa taşıyan tek bir adımda ulaşabilirsiniz?
2. $p_6$'yı hesaplayın.
3. $\alpha$ yerine $c \alpha$ konduğunda beşgenin her iki yolu hangi $c \in K$ sayıları için aynı sonucu verir?
:::
