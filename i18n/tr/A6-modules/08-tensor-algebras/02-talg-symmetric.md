---
title: Simetrik cebir
source: content/A6-modules/08-tensor-algebras/02-talg-symmetric.md
source_hash: "33cd430c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Harfleri değişmeli yapmak

$M$'nin elemanlarını değişmeli yapmak için $T(M)$ içinde, $x, y \in M$ olmak üzere $x \otimes y - y \otimes x$ elemanlarının ürettiği iki yanlı ideali (@def:rng-ideal) $I$ ile gösterelim. Bir modül olarak $I$, şu çarpımlarla gerilir:
$$ u \otimes (x \otimes y - y \otimes x) \otimes v , $$ {#eq:talg-ideal-span}
Burada $u$ ve $v$ saftır. Bu çarpımlar, derecesi en az $2$ olan homojen elemanlardır. Bu yüzden $I$, $I_k = I \cap T^k(M)$ parçalarının toplamıdır ve $I_0 = I_1 = 0$ olur.

::: definition def:talg-symmetric-algebra (Simetrik cebir)
Bir $M$ modülü için $S(M) = T(M)/I$ cebirine **simetrik cebir** (symmetric algebra) denir. $x_1 \otimes \dots \otimes x_k$ elemanının sınıfını $x_1 x_2 \cdots x_k$ ile yazarız. $k$. dereceden kısım $S^k(M) = T^k(M)/I_k$ olur. Dolayısıyla şu eşitlikler vardır:
$$ S(M) = \bigoplus_{k \geq 0} S^k(M) , \qquad S^0(M) = R , \qquad S^1(M) = M . $$
:::

::: lean def:talg-symmetric-algebra
:::

$M$'nin elemanları değişmelidir ve $S(M)$'yi üretir, bu yüzden $S(M)$ değişmelidir. Bir $V$ vektör uzayı için $S^k(V)$, @def:wedge-symmetric-power içindeki simetrik kuvvettir.

## Polinomlar

::: theorem thm:talg-polynomials (Simetrik cebir ve polinomlar)
1. $A$ değişmeli bir $R$-cebiri ve $f: M \to A$ doğrusal bir dönüşüm olsun. $M$ üzerinde $f$ ile uyuşan, $S(M) \to A$ biçiminde tek bir cebir homomorfizması vardır.
2. $M$, $e_1, \dots, e_n$ tabanıyla serbest olsun. O zaman $e_i \mapsto x_i$ ile $S(M) \cong R[x_1, \dots, x_n]$ olur ve $S^k(M)$, rankı $\binom{n+k-1}{k}$ olan serbest bir modüldür.
:::

::: proof
1. @thm:talg-universal içindeki homomorfizma $F: T(M) \to A$ olsun. $A$ değişmeli olduğundan $F(x \otimes y - y \otimes x) = f(x)f(y) - f(y)f(x) = 0$ olur. Demek ki $I \subseteq \ker F$ ve $F$, @prop:rquo-universal içindeki gibi bir $S(M) \to A$ homomorfizması verir. $M$, $S(M)$'yi ürettiği için bu homomorfizma tektir.
2. Birinci madde, $\Phi(e_i) = x_i$ olan $\Phi: S(M) \to R[x_1, \dots, x_n]$ dönüşümünü verir. @prop:pring-universal her değişken için bir kez uygulanınca $\Psi(x_i) = e_i$ olan ters yönlü $\Psi$ dönüşümünü verir. İki bileşke de üreteçleri sabit bıraktığı için birim dönüşümdür. $\Phi$, $S^k(M)$'yi $\sum a_i = k$ olan $x_1^{a_1} \cdots x_n^{a_n}$ tek terimlilerinin gerdiği alt modülün üzerine götürür. Böyle bir tek terimli, $k$ yıldız ve $n - 1$ çubuktan oluşan bir sıradır. Bunlardan $\binom{n+k-1}{k}$ tane vardır.
:::

::: lean thm:talg-polynomials
:::

Demek ki $S(R^n)$, değişken seçimi yapmadan elde edilen polinom halkasıdır (@fig:talg-symmetric).

::: figure fig:talg-symmetric {fig=a6-talg-symmetric width=0.9}
(a) $S(R^2)$ içindeki $x^a y^b$ tek terimlileri kafes noktaları olarak; $a + b = k$ köşegeni $S^k$ için bir tabandır. (b) $T^2(R^2)$ içindeki dört kelime, $S^2(R^2)$ içinde üç eleman verir.
:::

## Burulmalı bir modül

::: example ex:talg-sym-z2 ($\mathbb{Z}/2$ modülünün $\mathbb{Z}$ üzerindeki simetrik cebiri)
$R = \mathbb{Z}$ ve $M = \mathbb{Z}/2$ olsun; $M$, $e = 1$ ile üretilir. @prop:tnsm-cyclic-groups ve tümevarımla, $k \geq 1$ için $T^k(M) \cong \mathbb{Z}/2$ olur ve bu modül $e^{\otimes k}$ ile üretilir. Böylece şu eşitlik vardır:
$$ T(\mathbb{Z}/2) = \mathbb{Z} \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \dots , $$
Çarpım $e^{\otimes p} e^{\otimes q} = e^{\otimes (p+q)}$ ile verilir. $M$'nin her elemanı $0$ ya da $e$ olduğu için $x \otimes y - y \otimes x = 0$ her zaman geçerlidir, $I = 0$ ve $S(\mathbb{Z}/2) = T(\mathbb{Z}/2)$ olur. $(2x)$ ideali, sabit terimi $0$ olan ve bütün katsayıları çift olan polinomları içerir. Bu yüzden $n \neq 0$ için $n \notin (2x)$ ve $x^k \notin (2x)$ olur, ayrıca $\mathbb{Z}[x]/(2x) = \mathbb{Z} \oplus \bigoplus_{k \geq 1} (\mathbb{Z}/2)\, x^k$ elde edilir. Demek ki $e^{\otimes k} \mapsto x^k$ bir $S(\mathbb{Z}/2) \cong \mathbb{Z}[x]/(2x)$ izomorfizmasıdır. Bu halka bir tamlık bölgesi değildir.
:::

Genel olarak, $M$'nin üreteçleri $e_i$ ve sunum matrisi $(a_{ij})$ ise $S(M) = R[x_1, \dots, x_n]/(\sum_i a_{ij} x_i)_j$ olur (@exr:talg-presented-symmetric).

::: check chk:talg-symmetric
1. $S^3(\mathbb{Z}^2)$ ve $S^3(\mathbb{Z}^3)$ modüllerinin ranklarını bulun ve her birinin bir tabanını yazın.
2. $S(\mathbb{Z}^2)$ içinde $(x + y)^3$ ifadesini açın ve sonucu @chk:talg-tensor-algebra için verdiğiniz cevapla karşılaştırın.
3. $\mathbb{Z}$ üzerinde $S(\mathbb{Z}/3)$ cebirini, $\mathbb{Z}[x]$ halkasının bir bölüm halkası olarak betimleyin.
:::
