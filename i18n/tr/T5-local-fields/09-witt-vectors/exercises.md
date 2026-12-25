---
title: "Alıştırmalar"
source: content/T5-local-fields/09-witt-vectors/exercises.md
source_hash: "88b4500b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lwit-add-three {level=1}
$W_2(\mathbb{F}_3)$'te $(1, 0) + (1, 0)$'ı $S_1$ ile hesaplayın. Bu vektör $\mathbb{Z}/9$'daki hangi sayıdır? Cevabınızı test edin.
:::

::: exercise exr:lwit-ghost-teichmuller {level=1}
$A$ bir halka ve $a \in A$ olsun. $[a]$'nın ve $[a] + [-a]$'nın hayalet bileşenlerini bulun. Sonra $p = 2$ için $W(\mathbb{Z})$'de $[1] + [-1]$'in ilk iki bileşenini hesaplayın.
:::

::: exercise exr:lwit-z-four {level=1}
$W_2(\mathbb{F}_2)$'nin toplama tablosunu yazın. Tablodan $\mathbb{Z}/4$'e bir izomorfizma okuyun.
:::

::: exercise exr:lwit-two {level=1}
$x = 2 \in W(\mathbb{F}_2) = \mathbb{Z}_2$ olsun. $F(x)$, $V(x)$ ve $V(x) + 1$'in bileşenlerini bulun. Bunlar hangi $2$-adik sayılardır?
:::

::: exercise exr:lwit-product-one {level=2}
Her $p$ asalı için $P_1$'i hesaplayın. $pA = 0$ olsun ve $a \in A$ bir birim olsun. $W_2(A)$'da $(a, b)$'nin tersini bulun.
:::

::: exercise exr:lwit-s-two {level=2}
$p = 2$ olsun. $S_2$'yi $S_0$ ve $S_1$'den hesaplayın. @eq:lwit-s-two-short eşitliğini kontrol edin ve $W_3(\mathbb{F}_2)$'de $(1, 1, 1) + (1, 0, 0)$ için $S_2$'yi kullanın.
:::

::: exercise exr:lwit-p-invertible {level=2}
$p$, $A$'da tersinir olsun. Hayalet dönüşümün bir $W(A) \to A^{\mathbb{N}}$ izomorfizması olduğunu gösterin. $A^{\mathbb{N}}$'nin hangi dönüşümleri $F$ ve $V$'ye karşılık gelir? $W(\mathbb{Q})$ bir tamlık bölgesi midir?
:::

::: exercise exr:lwit-torsion {level=2}
$A = \mathbb{F}_2[x]/(x^2)$ olsun. $2y = 0$ olan, sıfırdan farklı bir $y \in W(A)$ bulun. Sonra $A$, $pA = 0$ olan herhangi bir halka olsun. $W(A)$'da $py = 0$ olan, sıfırdan farklı bir $y$ elemanının ancak ve ancak $A$'nın sıfırdan farklı bir nilpotent elemanı varsa bulunduğunu gösterin.
:::

::: exercise exr:lwit-units {level=2}
$pA = 0$ olsun.

1. $V^iW(A) \cdot V^jW(A) \subseteq V^{i + j}W(A)$ olduğunu gösterin.
2. $x \in W(A)$'nın ancak ve ancak $x_0$, $A$'nın bir birimiyse bir birim olduğunu gösterin.
3. $W_n(\mathbb{F}_q)$'nun kaç birimi vardır?
:::

::: exercise exr:lwit-v-additive {level=2}
$V$'nin toplamsal olduğunu göstermek için hayalet dönüşümü kullanın. Şu sonuca varın:
$$ S_n(0, X_0, \dots, X_{n - 1}; \, 0, Y_0, \dots, Y_{n - 1}) = S_{n - 1}(X_0, \dots, X_{n - 1}; \, Y_0, \dots, Y_{n - 1}) , \qquad n \geq 1 . $$
$S_n$ yerine $P_n$ için böyle bir kural var mıdır?
:::

::: exercise exr:lwit-f-minus-one {level=2}
$F - 1$'in $W(\bar{\mathbb{F}}_p)$'yi kendisinin üzerine götürdüğünü ve çekirdeğinin $\mathbb{Z}_p$ olduğunu gösterin. $W(\mathbb{F}_p)$ üzerinde $F - 1$ nedir?
:::

::: exercise exr:lwit-domain {level=3}
$A$, karakteristiği $p$ olan bir tamlık bölgesi olsun. $W(A)$'nın karakteristiği $0$ olan bir tamlık bölgesi olduğunu gösterin. $A$'nın mükemmel olduğunu varsaymayın.
:::

::: exercise exr:lwit-section {level=3}
$\mathcal{O}$, $\mathbb{Q}_p$'nin $K_f$ dallanmamış genişlemesinin tam sayılar halkası olsun; kalan sınıfı cismi $k$, otomorfizması @cor:lwit-unramified sonucundaki $\varphi$ olsun.

1. Öyle tam olarak bir $s: \mathcal{O} \to W(\mathcal{O})$ dönüşümü olduğunu gösterin ki bütün $x$ ve $n$ için $w_n(s(x)) = \varphi^n(x)$ olsun; $s$'nin birebir bir halka homomorfizması olduğunu da gösterin.
2. $\mathcal{O} \to W(\mathcal{O}) \to W(k)$'nin bir izomorfizma, @cor:lwit-unramified sonucundakinin tersi olduğunu gösterin.
3. $s(p)$'nin ilk iki bileşenini bulun.
:::

::: exercise exr:lwit-not-noetherian {level=3}
$k$, karakteristiği $p$ olan ve mükemmel olmayan bir cisim olsun ve $\mathfrak{a} = VW(k)$ olsun.

1. $\mathfrak{a}^2 = V(pW(k))$ olduğunu gösterin.
2. $n \geq 1$ için $M_n \subseteq \mathfrak{a}/\mathfrak{a}^2$, $V^nW(k)$'nin görüntüsü olsun. $n \geq 2$ için $M_{n + 1} \neq M_n$ olduğunu gösterin. $p$-inci kuvvet olmayan bir $b \in k$ elemanı kullanın.
3. $\mathfrak{a}$'nın sonlu üreteçli olmadığı sonucuna varın. Demek ki $W(k)$ bir Noether halkası değildir.
:::

::: exercise exr:lwit-fixed-vectors {level=3}
$W = W(\bar{\mathbb{F}}_p)$ olsun ve $M$, rankı $2$ olan bir serbest $W$-modül olsun. $\Phi: M \to M$, $x \in W$, $m \in M$ için $\Phi(xm) = F(x)\Phi(m)$ olan, toplamsal ve birebir örten bir dönüşüm olsun.

1. $M/pM$'nin, $\Phi$'nin sabit vektörlerinden oluşan bir tabanını bulun. Sıfırdan farklı bir sabit vektörle başlayın.
2. Onu, $\Phi$'nin sabit vektörlerinden oluşan bir $M$ tabanına yükseltin.
3. $\Phi$'nin sabit vektörlerinin, rankı $2$ olan bir serbest $\mathbb{Z}_p$-modül oluşturduğunu gösterin.
:::

::: exercise exr:lwit-upper-breaks {level=4 source=thomas2005}
$K = \mathbb{F}_p((t))$ ve $a = (a_0, a_1) \in W_2(K)$ olsun. $a_0$ ve $a_1$'in, içinde yalnızca $p$ ile aralarında asal üslerin bulunduğu, $t^{-1}$'e göre polinomlar olduğunu varsayın. $m_0$, $a_0$'ın $t^{-1}$'e göre derecesi olsun ve $a_0 \neq 0$ olduğunu varsayın. $m_1$, $a_1$'in derecesi olsun, $a_1 = 0$ ise $m_1 = 0$ olsun. $\wp(y) = a$ olsun. $K(y)/K$'nin tam dallandığını ve derecesinin $p^2$ olduğunu, @def:lrmg-upper içindeki üst numaralamadaki sıçramalarının da şunlar olduğunu gösterin:
$$ m_0 \qquad \text{ve} \qquad \max(p\,m_0, m_1) . $$

1. Alttaki $K_1 = K(y_0)$ adımını ele alın.
2. $a_1 = 0$ için $y_1^p - y_1$'in $K_1$'deki değerlemesini, sonra $K(y)/K_1$'in alt sıçramasını ve ikinci üst sıçramayı bulun.
3. Genel durum için $a = [a_0] + V[a_1]$'i kullanın.
:::

::: exercise exr:lwit-compute {level=2 compute=true}
$p = 2$ için $S_0, \dots, S_4$'ü hesaplayın. Terimleri sayın ve bir katsayının en büyük mutlak değerini bulun. Sonra $S_n$'yi $\mathbb{F}_2$ üzerinde bir fonksiyon sayın: katsayıları $2$ modülünde indirgeyin ve $m \geq 1$ olan her $x^m$ kuvvetinin yerine $x$ koyun. Kaç terim kalır? Bu sayıyı açıklayın.
:::

::: exercise exr:lwit-lean {level=2 lean=true}
Mathlib ile Lean'de `WittVector p (ZMod p)` ve `ℤ_[p]`'nin izomorf halkalar olduğunu ifade edin ve bunu `WittVector.equiv` ile ispatlayın. Sonra bu izomorfizmanın `verschiebung x`'i, `x`'in görüntüsünün `p` katına götürdüğünü ispatlayın.
:::

::: lean exr:lwit-lean
:::

## Konuşalım

- *Öğretin.* Alışılmış eldeyi bilen bir arkadaşınıza, $[a] + [b]$'nin eldesinin neden bir polinom olduğunu açıklayın. $\mathbb{Z}_5$'i ve @fig:lwit-carry içindeki resmi kullanın.
- Bu bölümün ispatları $k$'nin mükemmel olmasını nerelerde kullanır? O olmadan her sonuçtan geriye ne kalır?
- Proje: $31$'e kadar olan asallar için ilk elde $c(a, b)$'nin tablosunu renklendiren bir program yazın. Hangi simetrileri görüyorsunuz ve bunlardan hangilerini @eq:lwit-carry eşitliğinden ispatlayabilirsiniz?
