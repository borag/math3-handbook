---
title: Devirli alt uzaylar ve eşlik matrisleri
source: content/A2-advanced-linear-algebra/07-rational-form/02-rcf-cyclic.md
source_hash: "d8487d50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En basit modüller, tek bir vektörün ürettiği modüllerdir. Bölüm 4, bir $v$ vektörünü içeren en küçük değişmez alt uzayı buldu (@prop:inv-smallest-invariant). Bölüm 5 ise $v, Tv, T^2 v, \dots$ Krylov dizisinin ne zaman durduğunu söyleyen $m_{T,v}$ polinomunu buldu.

::: definition def:rcf-cyclic-subspace (Devirli alt uzay)
$v$ vektörünün $T$ altındaki **devirli alt uzay**ı (cyclic subspace) şu kümedir:
$$ Z(v) = \{ p(T)v : p \in F[x] \} = \operatorname{span}(v, Tv, T^2 v, \dots). $$
Bir $v$ için $Z(v) = V$ ise $T$ operatörü devirlidir ve böyle bir $v$, $T$'nin bir [devirli vektör]{.idx}üdür.
:::

::: lean def:rcf-cyclic-subspace
:::

@prop:rcf-dictionary içindeki madde 5 gereğince $Z(v)$, $V_T$ modülünün $v$'nin ürettiği alt modülüdür. @ex:rcf-module-diagonal örneğinde $v = (1, 1)$, $\operatorname{diag}(2, 3)$ için devirli bir vektördür. $F^2$ üzerindeki $I$ birim dönüşümü devirli değildir: her $v$ için $Z(v)$, $v$'nin doğrusudur.

::: definition def:rcf-companion (Eşlik matrisi)
$p = x^d + a_{d-1} x^{d-1} + \dots + a_1 x + a_0$, $d \geq 1$ dereceli monik bir polinom olsun. $p$'nin **eşlik matrisi** (companion matrix) şu $d \times d$ matristir:
$$ C(p) = \begin{bmatrix} 0 & 0 & \cdots & 0 & -a_0 \\ 1 & 0 & \cdots & 0 & -a_1 \\ 0 & 1 & \cdots & 0 & -a_2 \\ \vdots & & \ddots & & \vdots \\ 0 & 0 & \cdots & 1 & -a_{d-1} \end{bmatrix}. $$
:::

::: lean def:rcf-companion
:::

Bu matriste köşegenin hemen altında birler, son sütunda $p$'nin katsayılarının eksi işaretlileri ve geri kalan yerlerde sıfırlar vardır. $d = 1$ için $C(x - a) = [a]$ olur. @fig:rcf-companion-shape içindeki resim bu biçimi gösterir. Bazı kitaplar katsayıları son satıra yazar ya da devriğini kullanır. Bu bölümün sonuçları bu yazımların her biri için geçerlidir.

::: figure fig:rcf-companion-shape {fig=a2-rcf-companion-shape width=0.75}
$p = x^4 + a_3 x^3 + a_2 x^2 + a_1 x + a_0$ polinomunun eşlik matrisi. Köşegenin altındaki birler vektörleri $e_1 \to e_2 \to e_3 \to e_4$ biçiminde taşır. Son sütun $e_4$'ü $-a_0 e_1 - a_1 e_2 - a_2 e_3 - a_3 e_4$ vektörüne gönderir.
:::

::: theorem thm:rcf-cyclic-companion (Devirli alt uzaylar ve eşlik matrisleri) {lean="none: Mathlib has no companion matrix of a polynomial"}
$v \neq 0$ olsun ve $d = \deg m_{T,v}$ olsun.

1. $v, Tv, \dots, T^{d-1} v$ vektörleri $Z(v)$ için bir tabandır, yani $\dim Z(v) = d$.
2. Bu tabanda, $T$'nin $Z(v)$'ye kısıtlamasının matrisi $C(m_{T,v})$'dir.
3. $d \geq 1$ dereceli her monik $p$ için $C(p)$'nin karakteristik polinomu ve minimal polinomu ikisi de $p$'dir.
:::

::: proof
1. Bu, @prop:inv-smallest-invariant önermesidir: $d$, $T^d v$'nin kendinden önceki vektörlerin germesinde olduğu ilk indekstir ve tanımı gereğince $m_{T,v}$'nin derecesi $d$'dir.
2. $m_{T,v} = x^d + a_{d-1} x^{d-1} + \dots + a_0$ yazalım ve $b_i = T^{i-1} v$ olsun. O zaman $i < d$ için $T b_i = b_{i+1}$ olur, bu da köşegenin altındaki birleri verir. Son vektör için $m_{T,v}(T) v = 0$ eşitliği şunu verir:
$$ T b_d = T^d v = -a_0 b_1 - a_1 b_2 - \dots - a_{d-1} b_d , $$
bu da $C(m_{T,v})$'nin son sütunudur.
3. $C = C(p)$ olsun. $xI - C$ matrisinde $i = 2, \dots, d$ için $i$. satırın $x^{i-1}$ katını 1. satıra ekleyin. $j < d$ olan $j$. sütunda $j$. satır $x^{j-1} \cdot x$, $j + 1$. satır $x^j \cdot (-1)$ verir, dolayısıyla yeni eleman $0$ olur. $d$. sütunda yeni eleman $a_0 + a_1 x + \dots + a_{d-1} x^{d-1} + x^d = p(x)$ olur. Determinantı yeni birinci satır boyunca açın. $(1, d)$ elemanının minörünün köşegeninde $-1$ vardır ve altında sıfırlar vardır, bu yüzden
$$ \det(xI - C) = (-1)^{1+d} \, p(x) \, (-1)^{d-1} = p(x). $$
Bu satır işlemleri determinantı değiştirmez (A1, @thm:det-elimination). Demek ki $\chi_C = p$. Ardından $i < d$ için $C e_i = e_{i+1}$ olduğundan $e_1, Ce_1, \dots, C^{d-1} e_1$ bağımsızdır. O zaman $m_{C, e_1}$ polinomunun derecesi $d$'dir ve bu polinom $m_C$'yi böler, $m_C$ de $\chi_C = p$'yi böler (@thm:minp-cayley-hamilton). Üçü de $d$ dereceli monik olduğundan $m_C = p$ olur.
:::

Demek ki $T$, ancak ve ancak $V$'nin $T$'nin matrisini bir eşlik matrisi yapan bir tabanı varsa devirlidir. Bu durumda 3. maddeye göre $m_T = \chi_T$ olur. Karşıtı da doğrudur: $m_T = \chi_T$ ise $T$ devirlidir (@cor:rcf-cyclic-test, Kısım 7.5).

::: example ex:rcf-cyclic-three (R^3 içinde devirli bir vektör)
$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ olsun. Bu, Bölüm 5'teki @fig:minp-krylov içindeki matristir. Orada $v = (1, 1, 0)$ için $m_{A,v} = (x - 2)^2$ bulunmuştu, yani $Z(v)$ bir düzlemdir. Şimdi $v = (1, 1, 1)$ alın:
$$ v = (1, 1, 1), \quad Av = (3, 2, 3), \quad A^2 v = (8, 4, 9), \quad A^3 v = (20, 8, 27). $$
İlk üçü bağımsızdır: determinantları $-1$'dir. Böylece $Z(v) = \mathbb{R}^3$ olur ve $v$ devirli bir vektördür. Dördüncüsü $A^3 v = 7A^2 v - 16 Av + 12 v$ eşitliğini sağlar. Yani $m_{A,v} = x^3 - 7x^2 + 16x - 12 = (x - 2)^2 (x - 3)$ olur. $v, Av, A^2 v$ tabanı $S$'nin sütunları olarak alınırsa şu bulunur:
$$ S^{-1} A S = C\big((x - 2)^2 (x - 3)\big) = \begin{bmatrix} 0 & 0 & 12 \\ 1 & 0 & -16 \\ 0 & 1 & 7 \end{bmatrix}. $$
@fig:rcf-cyclic-krylov içindeki resim iki diziyi de çizer.
:::

::: figure fig:rcf-cyclic-krylov {fig=a2-rcf-cyclic-krylov width=1.0}
@ex:rcf-cyclic-three içindeki $A$ için iki Krylov dizisi. (a) $(1, 1, 0)$ vektörünün dizisi $z = 0$ düzleminde kalır, bu yüzden $Z(v)$ bu düzlemdir. (b) $(1, 1, 1)$ vektörünün dizisi üç adımdan sonra $0$'dan geçen her düzlemin dışına çıkar, bu yüzden $Z(v) = \mathbb{R}^3$ olur.
:::

Bir eşlik matrisini saklamak ucuzdur: $d^2$ sayı yerine $d$ sayı yeter. Ama sayısal hesaplar için iyi bir matris değildir. Özdeğerleri $p$'nin kökleridir ve katsayılardaki küçük bir değişiklikle çok uzağa gidebilirler. $\mathbb{Q}$ ya da sonlu bir cisim üzerinde, kesin aritmetikte böyle bir sorun yoktur.

::: check chk:rcf-cyclic
1. $C(x^3 - 2x + 5)$ matrisini yazın ve ispattaki satır işlemiyle $\chi = x^3 - 2x + 5$ olduğunu kontrol edin.
2. $e_1$, $A = \operatorname{diag}(1, 1, 2)$ için devirli bir vektör müdür? $A$ için devirli olan herhangi bir vektör var mıdır?
:::
