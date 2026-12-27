---
title: Dual modüller
source: content/A6-modules/06-hom-adjunction/03-hadj-dual.md
source_hash: "135a3a69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir modülün duali

Bu kısımda $R$ değişmeli bir halkadır. A2'de bir vektör uzayının dual uzayı $V^* = \operatorname{Hom}(V, F)$ incelendi (@def:dual-space). Aynı tanım her değişmeli halka üzerinde geçerlidir, ama dual, modülün büyük bir kısmını kaybedebilir.

::: definition def:hadj-dual-module (Dual modül)
$M$, değişmeli bir $R$ halkası üzerinde bir modül olsun. $M^* = \operatorname{Hom}_R(M, R)$ modülüne, $M$ için **dual modül** (dual module) denir. Bir $f: M \to N$ homomorfizması için dual dönüşüm $f^*: N^* \to M^*$, $\varphi \mapsto \varphi f$ dönüşümüdür.
:::

::: lean def:hadj-dual-module
:::

Bir cisim üzerinde $M^*$ dual uzaydır ve $f^*$, A2'deki dual dönüşümdür (@def:dual-map).

::: example ex:hadj-duals (Dual modüller)
1. $(R^n)^* \cong R^n$. @def:dual-basis içindeki gibi, $e_i^*(e_j) = \delta_{ij}$ olan $e_i^*$ formları $(R^n)^*$ için bir tabandır, çünkü bir form $e_1, \dots, e_n$ üzerindeki değerleriyle belirlenir (@prop:hadj-sums-products).
2. $(\mathbb{Z}/n)^* = \operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$ (@ex:hadj-cyclic). Daha genel olarak $R$ bir tamlık bölgesi ve $M$ bir burulma modülü olsun. $m \in M$ için $am = 0$ olan bir $a \neq 0$ vardır, dolayısıyla $a\varphi(m) = 0$ ve $\varphi(m) = 0$ olur. Yani $M^* = 0$.
3. $\mathbb{Z}$ üzerinde $\mathbb{Q}^* = 0$ (@ex:hadj-cyclic), oysa $\mathbb{Q}$'nun burulması yoktur.
4. $T$ sonlu olmak üzere $A \cong \mathbb{Z}^r \oplus T$ biçimindeki sonlu üreteçli bir değişmeli grup için $A^* \cong (\mathbb{Z}^r)^* \oplus T^* \cong \mathbb{Z}^r$.
5. $R = \mathbb{Z}/6$ üzerinde $\mathbb{Z}/2$ modülü $2$ ile sıfırlanır, ama $(\mathbb{Z}/2)^* \cong \{0, 3\} \cong \mathbb{Z}/2$ (@prop:hadj-cyclic-hom). 2. madde $R$'nin tamlık bölgesi olmasını ister.
:::

## İkinci dual

Her $m \in M$, $M^*$ üzerinde bir form verir: $m$'deki değerlendirme. Değerlendirme dönüşümü şudur:
$$ \mathrm{ev}_M: M \to M^{**}, \qquad \mathrm{ev}_M(m)(\varphi) = \varphi(m) , $$
Bu, @def:dual-evaluation-map tanımındaki dönüşümdür. Sonlu boyutlu bir vektör uzayı için bu bir izomorfizmadır (@thm:dual-double-dual). $\mathbb{Z}$ üzerinde ise burulmayı unutur.

::: proposition prop:hadj-double-dual (Bir modülün ikinci duali)
1. $\mathrm{ev}_M$, $R$-doğrusaldır ve her $f: M \to N$ homomorfizması için $f^{**}\, \mathrm{ev}_M = \mathrm{ev}_N\, f$.
2. $M$ sonlu üreteçli ve projektif ise $\mathrm{ev}_M$ bir izomorfizmadır.
3. Sonlu üreteçli bir $A$ değişmeli grubu için $\mathrm{ev}_A$ örtendir ve çekirdeği $A$'nın burulma alt grubudur.
:::

::: proof
1. $\mathrm{ev}_M(rm)(\varphi) = \varphi(rm) = r\varphi(m)$. $\psi \in N^*$ için
$$ f^{**}(\mathrm{ev}_M(m))(\psi) = \mathrm{ev}_M(m)(\psi f) = \psi(f(m)) = \mathrm{ev}_N(f(m))(\psi) . $$

2. $M = R^n$ için $\mathrm{ev}(e_i)(e_j^*) = \delta_{ij}$ olur. Bu yüzden $\mathrm{ev}$, $e_i$ tabanını $e_j^*$'lerin dual tabanına gönderir ve bir izomorfizmadır. Şimdi $M$ sonlu üreteçli ve projektif olsun ve $F = M \oplus Q \cong R^n$ olsun (@thm:proj-equivalent). İçerme dönüşümleri ve izdüşümler için 1. madde gereğince, $F^{**} \cong M^{**} \oplus Q^{**}$ altında $\mathrm{ev}_F$, $\mathrm{ev}_M \oplus \mathrm{ev}_Q$ dönüşümüdür (@prop:hadj-sums-products). Bir $u \oplus v$ dönüşümü birebir ve örten ise $u$ ve $v$ de öyledir. Yani $\mathrm{ev}_M$ bir izomorfizmadır.

3. $T$ sonlu olmak üzere $A = \mathbb{Z}^r \oplus T$ yazın (@cor:snf-abelian-groups). 2. maddedeki gibi $\mathrm{ev}_A = \mathrm{ev}_{\mathbb{Z}^r} \oplus \mathrm{ev}_T$. İlk dönüşüm bir izomorfizmadır ve $T^* = 0$ olduğundan $T^{**} = 0$ olur. Yani $\mathrm{ev}_A$ örtendir ve çekirdeği $T$'dir.
:::

::: lean prop:hadj-double-dual
:::

@fig:hadj-double-dual, $A = \mathbb{Z} \oplus \mathbb{Z}/2$ için 3. maddeyi gösteriyor. 1. maddedeki kural, $\mathrm{ev}$ dönüşümünün seçimlere bağlı olmadığını söyler. Sonlu bir $A$ değişmeli grubu ile $\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$ duali izomorftur, ama yalnızca üreteçlerin bir seçimi yoluyla (@exr:hadj-pontryagin).

::: figure fig:hadj-double-dual {fig=a6-hadj-double-dual width=0.85}
$A = \mathbb{Z} \oplus \mathbb{Z}/2$ için $\mathrm{ev}: A \to A^{**}$ dönüşümü. $-2 \leq k \leq 2$ olan $(k, t)$ elemanları $t = 0$ ve $t = 1$ olmak üzere iki satırda durur. Burada $A^* \cong \mathbb{Z}$, $(k, t) \mapsto k$ formuyla gerilir ve $A^{**} \cong \mathbb{Z}$. Dönüşüm $(k, 0)$ ve $(k, 1)$ elemanlarını aynı $k$ noktasına gönderir, bu yüzden çekirdeği burulma kısmı olan $\{(0, 0), (0, 1)\}$ kümesidir.
:::

## Tensör olarak dönüşümler

A2, sonlu boyutlu uzaylar arasındaki her $V \to W$ doğrusal dönüşümünü $V^* \otimes W$ içinde bir tensör olarak yazdı (@thm:tp-hom). Modüller için aynı dönüşüm vardır ve $M$ sonlu üreteçli ve projektif olduğunda bir izomorfizmadır.

::: theorem thm:hadj-dual-tensor (Projektif bir modülden çıkan dönüşümler tensördür)
$M$ ve $N$, değişmeli bir $R$ halkası üzerinde modüller olsun. Şu koşulu sağlayan tek bir $R$-doğrusal dönüşüm vardır:
$$ \theta: M^* \otimes_R N \to \operatorname{Hom}_R(M, N), \qquad \theta(\varphi \otimes n)(m) = \varphi(m)\, n . $$
$M$ sonlu üreteçli ve projektif ise $\theta$ bir izomorfizmadır.
:::

::: proof
$(\varphi, n) \mapsto (m \mapsto \varphi(m)n)$ dönüşümü $R$-çift doğrusaldır, bu yüzden @thm:tnsm-universal gereğince $\theta$ vardır ve tektir; @prop:tnsm-commutative gereğince $R$-doğrusaldır. $u: M' \to M$ için hem $\theta_{M'}(u^*\varphi \otimes n)$ hem de $\theta_M(\varphi \otimes n)u$, $m'$'yi $\varphi(u(m'))n$'ye gönderir.

$M = R$ için $\varphi \mapsto \varphi(1)$ ile $R^* \cong R$, $R \otimes N \cong N$ (@prop:tnsm-unit) ve $h \mapsto h(1)$ ile $\operatorname{Hom}(R, N) \cong N$ izomorfizmalarını kullanın (@prop:modh-hom-from-r). Hem $\varphi \otimes n$ hem de $\theta(\varphi \otimes n)$, $\varphi(1)n$'ye gider, dolayısıyla $\theta_R$ bir izomorfizmadır.

$M = M_1 \oplus M_2$ için, @prop:hadj-sums-products ve @prop:tnsm-direct-sums gereğince iki taraf da iki toplam terimine ayrışır. İçerme dönüşümlerine ve izdüşümlere uygulanan $u$ kuralı gereğince $\theta_M = \theta_{M_1} \oplus \theta_{M_2}$. Böylece $M = R^n$ için $\theta$ bir izomorfizmadır. $M \oplus Q \cong R^n$ için $\theta_{R^n} = \theta_M \oplus \theta_Q$ bir izomorfizmadır, dolayısıyla $\theta_M$ de öyledir.
:::

::: lean thm:hadj-dual-tensor
:::

$M$ üzerindeki koşul gereklidir. $\mathbb{Z}$ üzerinde $M = N = \mathbb{Z}/2$ için $M^* = 0$ olduğundan $M^* \otimes N = 0$, ama $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$. Sonsuz boyutlu bir vektör uzayı için $\theta$'nın görüntüsü, sonlu ranklı dönüşümlerin kümesidir (@exr:hadj-finite-rank). $M = N = R^n$ için $\theta(e_j^* \otimes e_i)$ matris birimi $E_{ij}$'dir ve $\varphi \otimes m \mapsto \varphi(m)$ dönüşümü $E_{ij}$'yi $\delta_{ij}$'ye gönderir. Yani bu, @prop:tp-trace-contraction içindeki gibi izdir.

::: check chk:hadj-dual
1. $(\mathbb{Z}^2 \oplus \mathbb{Z}/5)^*$ modülünün rankını ve bu grup için $\mathrm{ev}$'nin çekirdeğini bulun.
2. $\mathbb{Z}^2$ üzerindeki $\varphi(x, y) = 2x + 3y$ formunu $e_1^*, e_2^*$ dual tabanında yazın.
3. $R = \mathbb{Z}/4$ üzerinde $(\mathbb{Z}/2)^*$ modülünü bulun.
4. $\begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$ matrisini, $(\mathbb{Z}^2)^* \otimes \mathbb{Z}^2$ içindeki bir saf tensör $t$ için $\theta(t)$ olarak yazın.
:::
