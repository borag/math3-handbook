---
title: İç çarpımın kuralları
source: content/S23-vectors-and-complex-numbers/03-dot-product/02-rules.md
source_hash: "a8d07f00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplamlarla ve katlarla Bölüm 1'in kurallarına göre hesap yaparız. İç çarpımın kendi kuralları vardır. Bunların çoğu sayıların çarpımının kurallarına benzer, ama hepsi değil.

::: proposition prop:dot-rules (İç çarpımın kuralları)
$\mathbf{u}$, $\mathbf{v}$ ve $\mathbf{w}$ vektör, $t$ de bir sayı olsun. O zaman

(a) $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$;

(b) $\mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w}$;

(c) $(t\mathbf{u}) \cdot \mathbf{v} = t(\mathbf{u} \cdot \mathbf{v}) = \mathbf{u} \cdot (t\mathbf{v})$;

(d) $\mathbf{v} \cdot \mathbf{v} \ge 0$ olur ve $\mathbf{v} \cdot \mathbf{v} = 0$ yalnızca $\mathbf{v} = \mathbf{0}$ için geçerlidir.
:::

::: proof
Her kural @eq:dot-coordinates ve sayıların bir kuralından çıkar. (a) için $u_1 v_1 + u_2 v_2 = v_1 u_1 + v_2 u_2$. (b) için
$$ u_1(v_1 + w_1) + u_2(v_2 + w_2) = (u_1 v_1 + u_2 v_2) + (u_1 w_1 + u_2 w_2). $$
(c) için $(t u_1) v_1 + (t u_2) v_2 = t(u_1 v_1 + u_2 v_2)$ olur, $u_1 (t v_1) + u_2 (t v_2)$ için de aynısı geçerlidir. (d) için $v_1^2 + v_2^2$ iki karenin toplamıdır. Bu toplam yalnızca $v_1 = 0$ ve $v_2 = 0$ olduğunda 0'dır.
:::

::: lean prop:dot-rules
:::

\(a) ve (b) ile iki toplamın iç çarpımı, sayılardan oluşan iki parantezin çarpımı gibi açılır. Birinci parantezin her terimi, ikinci parantezin her terimiyle buluşur.

::: example ex:dot-expand
Bütün $\mathbf{u}$ ve $\mathbf{v}$ vektörleri için:
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} + \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} + \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{u} + \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-square-sum}
Aynı biçimde,
$$ \lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2, \qquad (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-square-difference}
Bunlar cebirdeki $(a + b)^2$, $(a - b)^2$ ve $(a + b)(a - b)$ formülleridir, yalnızca çarpımların yerinde iç çarpımlar vardır.
:::

Bu özdeşlikler, açıların resmine bakmadan geometrinin bazı bilgilerini verir. İşte paralelkenarla ilgili bir tanesi.

::: example ex:dot-diagonals
Kenarları $\mathbf{u}$ ve $\mathbf{v}$ olan bir paralelkenarda köşegenler $\mathbf{u} + \mathbf{v}$ ve $\mathbf{u} - \mathbf{v}$ vektörleridir (@fig:dot-diagonals). İlk iki özdeşliği toplayın:
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2. $$
Demek ki iki köşegenin kareleri toplamı, dört kenarın kareleri toplamına eşittir. Kenarları 3 ve 4 olan bir dikdörtgende iki köşegen de 5'tir ve $25 + 25 = 2 \cdot 9 + 2 \cdot 16$ olur.
:::

::: figure fig:dot-diagonals {fig=s23-dot-diagonals width=0.6}
Kenarları $\mathbf{u} = (4, 1)$ ve $\mathbf{v} = (1, 3)$ olan bir paralelkenar. Köşegenleri $\mathbf{u} + \mathbf{v} = (5, 4)$ ve $\mathbf{u} - \mathbf{v} = (3, -2)$ vektörleridir ve $41 + 13 = 2 \cdot 17 + 2 \cdot 10$.
:::

## Geçerli olmayan kurallar

Sayıların iki kuralının iç çarpımda karşılığı yoktur.

Sayılarda $a \ne 0$ iken $ab = ac$ eşitliği $b = c$ verir. Vektörlerde bu geçerli değildir. $\mathbf{u} = (2, 1)$, $\mathbf{v} = (3, 0)$ ve $\mathbf{w} = (1, 4)$ olsun. O zaman $\mathbf{u} \cdot \mathbf{v} = 6$ ve $\mathbf{u} \cdot \mathbf{w} = 2 + 4 = 6$ olur, ama $\mathbf{v} \ne \mathbf{w}$. @fig:dot-no-cancel içindeki resim bunun nedenini gösteriyor: $\mathbf{u}$ ile iç çarpım, bir vektörün yalnızca $\mathbf{u}$ yönünde ne kadar gittiğini ölçer. Kısım 4 bunu kesin hâle getirir.

::: figure fig:dot-no-cancel {fig=s23-dot-no-cancel width=0.55}
$\mathbf{v} = (3, 0)$ ve $\mathbf{w} = (1, 4)$ vektörlerinin $\mathbf{u} = (2, 1)$ ile iç çarpımı aynıdır: 6. $O$'dan çıkan okları, $\mathbf{u}$'ya dik bir doğru üzerinde biter. Bu doğru üzerinde biten her vektörün $\mathbf{u}$ ile iç çarpımı 6'dır.
:::

::: pitfall pit:dot-no-cancel (İç çarpımda sadeleştirme yapılmaz)
$\mathbf{u} \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{w}$ eşitliğinden, $\mathbf{u} \ne \mathbf{0}$ olsa bile $\mathbf{v} = \mathbf{w}$ sonucunu çıkaramazsınız. (b) kuralıyla $\mathbf{u} \cdot (\mathbf{v} - \mathbf{w}) = 0$ sonucunu çıkarabilirsiniz. Ayrıca bir vektöre bölme de yoktur: $\mathbf{u} \cdot \mathbf{v} = 6$ eşitliği $\mathbf{v} = 6 / \mathbf{u}$ vermez.
:::

Geçerli olmayan ikinci kural $(ab)c = a(bc)$ kuralıdır. Vektörlerde $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$, $\mathbf{w}$'nin bir katıdır ve $\mathbf{u}\,(\mathbf{v} \cdot \mathbf{w})$, $\mathbf{u}$'nun bir katıdır. Bunlar genel olarak farklı vektörlerdir. $\mathbf{u} = \mathbf{e}_1$, $\mathbf{v} = \mathbf{e}_1$ ve $\mathbf{w} = \mathbf{e}_2$ için birincisi $\mathbf{e}_2$, ikincisi $\mathbf{0}$'dır.

::: check chk:dot-rules
1. $\lVert \mathbf{u} \rVert = 2$, $\lVert \mathbf{v} \rVert = 5$ ve $\mathbf{u} \cdot \mathbf{v} = 3$ olsun. $\lVert \mathbf{u} + \mathbf{v} \rVert^2$ ve $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v})$ değerlerini bulun.
2. $(2\mathbf{u} - \mathbf{v}) \cdot \mathbf{w}$ ifadesini açın.
3. $(1, 1) \cdot \mathbf{w} = (1, 1) \cdot (0, 5)$ eşitliğini sağlayan, $\mathbf{w} \ne (0, 5)$ olan bir vektör bulun.
:::
