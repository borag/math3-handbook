---
title: Bir etki boyunca yapıştırma
source: content/F14-monoidal-categories/08-coends-day-convolution/01-cody-opening.md
source_hash: "3d4aca78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G = \{1, g\}$ iki elemanlı grup olsun. $X = \{1, 2, 3\}$ kümesi üzerinde sağdan etki eder; $g$, $1$ ile $2$'nin yerini değiştirir ve $3$'ü sabit bırakır. $Y = \{a, b\}$ üzerinde soldan etki eder; $g$, $a$ ile $b$'nin yerini değiştirir. $G$'nin bir çarpandan öbürüne geçebilmesi için $X$ ile $Y$'yi nasıl çarpabiliriz?

## Altı ikili ve üç sınıf

$X \times Y$ kümesinin altı ikilisi vardır. Şu özdeşleştirmeyi yaparız:
$$ (x h, y) \sim (x, h y) \qquad \text{şunlar için: } h \in G . $$ {#eq:cody-gluing}
$h = g$, $x = 1$ ve $y = b$ için bu, $(2, b) \sim (1, a)$ olduğunu söyler, çünkü $1 g = 2$ ve $g b = a$'dır. Aynı biçimde $(2, a) \sim (1, b)$ olur. $x = 3$ için $(3, a) \sim (3, b)$ elde ederiz, çünkü $3 g = 3$'tür. Geriye üç sınıf kalır (@fig:cody-gluing).

::: figure fig:cody-gluing {fig=f14-cody-gluing width=0.8}
Üç noktalı bir küme ile iki noktalı bir kümenin altı $(x, y)$ ikilisi. Bir çizgi, $g$'nin etkisinin özdeşleştirdiği iki ikiliyi birleştirir. Sayılar sınıfları sayar.
:::

Bölüm kümesi, F6'daki $X \times_G Y$ kümesidir (@sec:kan-coends). Ondan $Z$'ye bir dönüşüm, $v(xh, y) = v(x, hy)$ olan bir $v \colon X \times Y \to Z$ dönüşümüyle aynı şeydir. Bir $R$ halkası üzerinde bir $M$ sağ modülü ve bir $N$ sol modülü için $M \otimes_R N$ tensör çarpımı, $m r \otimes n = m \otimes r n$ olan evrensel değişmeli gruptur (@def:tnsm-tensor-product, @thm:tnsm-universal).

## Etki olarak funktörler

Bir sol $G$-kümesi bir $\mathsf{B}G \to \mathsf{Set}$ funktörüdür, bir sağ $G$-kümesi ise bir $\mathsf{B}G^{\mathrm{op}} \to \mathsf{Set}$ funktörüdür. Şimdi $\mathsf{B}G$'nin yerine herhangi bir küçük $\mathcal{C}$ kategorisi koyun. Bir $F \colon \mathcal{C} \to \mathsf{Set}$ funktörünü bir etki olarak ele alırız. $f \colon c \to c'$ ve $x \in F(c)$ için $f x = F(f)(x) \in F(c')$ yazarız. O zaman $1 x = x$ ve $(g f) x = g (f x)$ olur. Bir $W \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ ön demeti ve $w \in W(c')$ için $w f = W(f)(w) \in W(c)$ yazarız. O zaman $w 1 = w$ ve $w (g f) = (w g) f$ olur. Bu iki gösterimi bütün bölümde kullanırız.

$W$ ile $F$'yi yapıştırmak için, aynı $c$ nesnesi için $w \in W(c)$ ve $x \in F(c)$ olan bütün $(w, x)$ ikililerini alın ve şu özdeşleştirmeyi yapın:
$$ (w f, x) \sim (w, f x) \qquad \text{şunlar için: } f \colon c \to c' , \; w \in W(c') , \; x \in F(c) . $$ {#eq:cody-functor-gluing}
Birinci ikili $c$'de, ikincisi $c'$'de yaşar. Bu küme, @eq:kan-coend-formula içindeki gibi bir kouçtur. Hangi kurallar böyle bölüm kümelerini hesaplamayı kolaylaştırır? $\mathcal{C}$'nin bir $\otimes$ çarpımı varsa neyi yapıştırabiliriz?

::: check chk:cody-opening
1. $g$, $Y = \{a, b\}$'nin her iki noktasını sabit bıraksın ve $G$, $X = \{1, 2, 3\}$ üzerinde yukarıdaki gibi etki etsin. $X \times Y$'nin kaç sınıfı vardır?
2. $Y = G$ olsun ve etki soldan çarpma olsun. $X \times G$'nin her sınıfının tam olarak bir $(x, 1)$ ikilisi içerdiğini gösterin.
3. $\mathcal{C}$'nin yalnızca birim morfizmaları varsa @eq:cody-functor-gluing hangi elemanları özdeşleştirir?
:::
