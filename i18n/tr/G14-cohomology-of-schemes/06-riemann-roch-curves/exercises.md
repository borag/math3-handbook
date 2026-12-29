---
title: "Alıştırmalar"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/exercises.md
source_hash: "2508f653"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Metin başka bir şey söylemedikçe bu alıştırmalarda $k$ cebirsel kapalı bir cisim, $C$ de $k$ üzerinde cinsi $g$ olan pürüzsüz ve bağlantılı bir eğridir.

::: exercise exr:rrcv-degree-two {level=1}
$E$, $\mathbb{Q}$ üzerinde, sonsuzdaki noktası $O$ olan $y^2 = x^3 - 2$ pürüzsüz eğrisi olsun. $P$, $E$'nin $x = 0$ olan noktası olsun.

1. $\deg P$ ve $\deg\mathcal{O}_E(3P - 2O)$'yu bulun.
2. Bütün $n \geq 0$'lar için $h^0(nP)$'yi ve $L(P)$'nin bir tabanını bulun.
3. $h^0(P)$'yi $h^0(O)$ ile karşılaştırın. Bu, bir basit kutbu olan bir fonksiyonun $\mathbb{P}^1$ ile bir izomorfizma vermesiyle neden çelişmez?
:::

::: exercise exr:rrcv-forms {level=1}

1. Bütün $n \in \mathbb{Z}$'ler için $\chi(\Omega_C^{\otimes n})$'yi bulun.
2. $g \geq 2$ olsun. Bütün $n \in \mathbb{Z}$'ler için $h^0(\Omega_C^{\otimes n})$'yi bulun.
3. $C$ pürüzsüz bir düzlem kuartiği olsun ve $n = 2, 3, 4$ için 2. maddeyi formları sayarak kontrol edin.
:::

::: exercise exr:rrcv-genus-one-gap {level=1}
$g = 1$ olsun.

1. Her $P$ noktasındaki biricik boşluğun $1$ olduğunu gösterin.
2. $P \neq Q$ olsun. Kutupları yalnızca $P$ ve $Q$'daki basit kutuplar olan bir fonksiyon bulunduğunu ve bunun, $a \neq 0$ olan $f \mapsto af + b$ farkıyla tek türlü belirli olduğunu gösterin.
:::

::: exercise exr:rrcv-delta {level=1}
$k$'nin karakteristiği $2$'den farklı ve $C_n$, $n \geq 2$ ile $y^2 = x^n$ afin eğrisi olsun.

1. Orijin $Q$'daki $\delta_Q$'yu $n = 2, \dots, 6$ için, sonra bütün $n$'ler için bulun.
2. İndirgenemez bir düzlem kuartiğinin yalnızca bir tekil noktası vardır ve oradaki $\delta$, $C_n$'ninkiyle aynıdır. Normalleştirmenin cinsini bulun ve $n \leq 7$ olduğunu gösterin.
:::

::: exercise exr:rrcv-char-two {level=1}
$k$'nin karakteristiği $2$, $m$ tek sayı ve $C$, sonsuzdaki noktası $P$ olan $y^2 - y = x^m$ Artin-Schreier eğrisi olsun.

1. $P$'deki boşlukları $x$ ve $y$'nin kutup mertebelerinden bulun. $g = (m - 1)/2$'yi çıkarın.
2. $g \geq 1$ olsun. $dx$'in bölenini ve $H^0(C, \Omega_C)$'nin bir tabanını bulun.
:::

::: exercise exr:rrcv-genus-two {level=2}
$g = 2$ ve $\mathcal{L}$, derecesi $d$ olan bir tersinir demet olsun.

1. Bütün durumlarda $h^0(\mathcal{L})$'yi bulun.
2. Hangi $\mathcal{L}$'ler için $\mathcal{L}$ kesitleriyle üretilir?
3. Hangi $\mathcal{L}$'ler için $\mathcal{L}$ çok boldur?
:::

::: exercise exr:rrcv-not-plane {level=2}
$g = 2$ olsun.

1. $C$'nin bir düzlem eğrisine izomorf olmadığını gösterin.
2. $C$'nin hiçbir $\mathbb{P}^N_k$'de bir tam kesişime izomorf olmadığını gösterin.
:::

::: exercise exr:rrcv-cusp {level=2}
$C$ indirgenmiş bir eğri ve $P$, $C$'nin, üstünde yalnızca bir $P'$ noktası olan bir noktası olsun. $t$, $\widetilde{\mathcal{O}}_P$'nin maksimal idealini üretsin.

1. $P$ bir sivri nokta olsun. $\omega^\circ_{C, P}$ sapını formların bir uzayı olarak betimleyin ve $dt/t^2$'nin onun bir tabanı olduğunu gösterin.
2. $\mathcal{O}_{C, P} = k + t^3\widetilde{\mathcal{O}}_P$ olsun. Bu, $t \mapsto (t^3, t^4, t^5)$'in görüntüsünün orijindeki yerel halkasıdır. $\delta_P$'yi ve $\omega^\circ_{C, P}$'nin üreteçlerinin sayısını bulun.
:::

::: exercise exr:rrcv-two-lines {level=2}
$C$, ikisi de $\mathbb{P}^1_k$'ye izomorf olan ve $n \geq 1$ noktada kesişen iki bileşeni olan düğümlü bir eğri olsun.

1. $\operatorname{Pic} C$'yi hesaplayın. $n = 2$ için cevap $k^\times \times \mathbb{Z}^2$'dir.
2. $n = 2$ olsun ve $\mathcal{L}$'nin iki bileşen üzerindeki derecesi de $0$ olsun. $\mathcal{L} \cong \mathcal{O}_C$ ise $h^0(\mathcal{L}) = 1$, değilse $h^0(\mathcal{L}) = 0$ olduğunu gösterin.
3. $n = 2$ olsun. $\omega^\circ_C \cong \mathcal{O}_C$ olduğunu gösterin.
:::

::: exercise exr:rrcv-frobenius {level=2}
$k$, karakteristiği $p > 0$ olan mükemmel bir cisim ve $C$, $k$ üzerinde, fonksiyon cismi $K$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri olsun. $D$, fonksiyon cismi $K^p = \{a^p : a \in K\}$ olan düzenli eğri, $F : C \to D$ de $K^p \subset K$'ye ait olan sonlu morfizma olsun. ($k$ mükemmel olduğundan $D$ eğrisi pürüzsüzdür.)

1. $[K : K^p] = p$ olduğunu gösterin.
2. $\Omega_{C/D} \cong \Omega_C$ olduğunu gösterin. Demek ki $\Omega_{C/D}$'nin desteği sonlu değildir.
3. $D$ ile $C$'nin cinslerinin aynı olduğunu gösterin. Bu, hangi cinsler için, her $R$ efektif böleniyle, @eq:rrcv-hurwitz formülüyle çelişir?
:::

::: exercise exr:rrcv-cone {level=2}
$C \subset \mathbb{P}^3_k$, cinsi $4$ olan bir kanonik eğri olsun ve $C$'yi içeren $Q$ kuadriği, pürüzsüz bir düzlem koniği üzerinde, tepe noktası $v$ olan bir koni olsun.

1. $v \notin C$ olduğunu gösterin.
2. Derecesi $3$ ve $h^0(D) = h^0(D') = 2$ olan herhangi iki $D, D'$ efektif böleninin $D \sim D'$'yü sağladığını gösterin. Ayrıca böyle bir $D$ bulunduğunu ve $K \sim 2D$ olduğunu gösterin.
3. $k$'nin karakteristiği $2$'den ve $3$'ten farklı olsun. $x_0x_2 = x_1^2$, $x_3^3 = x_0^3 + x_2^3$'ün böyle bir eğri olduğunu gösterin.
:::

::: exercise exr:rrcv-degree-five {level=2}
$g = 2$ ve $C \to \mathbb{P}^3_k$, derecesi $5$ olan bir tersinir demetin kapalı daldırması olsun.

1. Tam olarak bir kuadriğin $C$'yi içerdiğini ve bunun indirgenemez olduğunu gösterin.
2. $C$'yi içeren ve kuadriği içermeyen bir kübik yüzey bulunduğunu gösterin.
3. $\mathbb{P}^1_k \times \mathbb{P}^1_k \subset \mathbb{P}^3_k$ üzerinde tipi $(2, 3)$ olan pürüzsüz bir eğrinin cinsinin $2$ ve derecesinin $5$ olduğunu gösterin.
:::

::: exercise exr:rrcv-hermitian {level=2 compute=true}
$N_n$, $y^3 + y = x^4$ eğrisinin $\mathbb{F}_{3^n}$ üzerindeki noktalarının, sonsuzdaki noktayla birlikte, sayısı olsun.

1. $N_1$, $N_2$ ve $N_3$'ü elle bulun.
2. $\mathbb{F}_{3^n}$'de hesap yapan bir program yazın ve $N_1, \dots, N_4$'ü bulun. $n = 4$ için ne fark edersiniz?
:::

::: exercise exr:rrcv-line-covers {level=3}
$k$'nin karakteristiği $p > 0$ olsun. Bir $h \in k[x]$ polinomu için $X_h$, $x : X_h \to \mathbb{A}^1_k$ morfizmasıyla birlikte, $y^p - y = h(x)$ afin eğrisi olsun.

1. $x$'in sonlu ve étale olduğunu ve derecesinin $p$ olduğunu gösterin. $X_h$'nin ancak ve ancak $h$, $u \in k[x]$ ile $u^p - u$ biçiminde değilse bağlantılı olduğunu gösterin.
2. Her $h$ için, $\mathbb{A}^1_k$ üzerinde $X_h \cong X_{h_1}$ olan öyle bir $h_1$ bulunduğunu gösterin ki $h_1$, $0$ olsun ya da derecesi $p$ ile aralarında asal olsun.
3. $h$'nin derecesi $m$, $p$ ile aralarında asal olsun. $X_h$'yi içeren pürüzsüz projektif eğrinin cinsini bulun. $\mathbb{A}^1_k$'nin, derecesi $p$ olan ve herhangi ikisi $k$ üzerindeki şemalar olarak izomorf olmayan sonsuz sayıda bağlantılı étale örtüsü olduğunu çıkarın.
:::

::: exercise exr:rrcv-wild-line {level=3}
$f : \mathbb{P}^1_k \to \mathbb{P}^1_k$, derecesi $n \geq 2$ olan ve en çok bir dal noktası olan ayrılabilir bir morfizma olsun. (Bir *dal noktası*, $d_P > 0$ olan bir $P$ noktasının görüntüsüdür.)

1. $k$'nin karakteristiğinin bir $p > 0$ olduğunu ve $f$'nin vahşi dallanması olduğunu gösterin.
2. $p > 0$ ve $f(y) = y^p - y$ olsun. Dal noktalarını ve $y = \infty$'daki $d_P$ üssünü bulun ve @eq:rrcv-hurwitz formülünü kontrol edin.
3. $f^{-1}(\infty) = \{\infty\}$ olsun ve $\infty$ biricik dal noktası olsun. $a \in k^\times$ ve bir $b$ polinomuyla $f(y) = ay + b(y^p)$ olduğunu, $p$'nin $n$'yi böldüğünü ve $d_\infty = 2(n - 1)$ olduğunu gösterin.
:::

::: exercise exr:rrcv-pencil {level=3}

1. $P$, $C$'nin bir noktası olsun. Derecesi en çok $g + 1$ olan ve $\infty$'un üstündeki biricik noktası $P$ olan bir $C \to \mathbb{P}^1$ morfizması bulunduğunu gösterin.
2. $g \geq 2$ olsun. Derecesi en çok $g$ olan bir $C \to \mathbb{P}^1$ morfizması bulunduğunu gösterin. ($K$'den noktalar çıkarın.)
3. $C$ pürüzsüz bir düzlem kuartiği olsun. Sonlu bir $C \to \mathbb{P}^1$ morfizmasının en küçük derecesini bulun.
:::

::: exercise exr:rrcv-weierstrass {level=3}
$k$'nin karakteristiği $0$ ve $g \geq 2$ olsun. Bir $P$ noktası için $n_1 < n_2 < \dots$ boşluklar, yani $h^0(nP) = h^0((n - 1)P)$ olan $n \geq 1$ sayıları olsun. Boşluklar $1, 2, \dots, g$ değilse $P$ noktası bir *Weierstrass noktasıdır*.

1. $n$'nin ancak ve ancak $P$'de mertebesi tam olarak $n - 1$ olan bir sıfırı bulunan bir $\omega \in H^0(C, \Omega_C)$ formu varsa bir boşluk olduğunu gösterin. $g$ tane boşluk olduğunu çıkarın.
2. $t$, $dt \neq 0$ olan bir rasyonel fonksiyon olsun ve $f' = df/dt$ yazın. $\omega_1, \dots, \omega_g$, $H^0(C, \Omega_C)$'nin bir tabanı ve $\omega_i = f_i\,dt$ olsun. $W = \det(f_i^{(j-1)})_{1 \leq i, j \leq g}$ Wronskiyen olsun. $W \cdot (dt)^{g(g+1)/2}$'nin $t$'ye bağlı olmadığını ve $\Omega_C^{\otimes g(g+1)/2}$'nin bir kesiti olduğunu gösterin.
3. Bunun $P$'deki mertebesinin $w(P) = \sum_{i=1}^g (n_i - i)$ *ağırlığı* olduğunu gösterin. $\sum_P w(P) = g^3 - g$ olduğunu çıkarın. Demek ki Weierstrass noktalarının sayısı sonludur ve $0$ değildir.
4. Hipereliptik bir eğrinin Weierstrass noktalarını ve ağırlıklarını bulun.
:::

::: exercise exr:rrcv-atiyah {level=4}
$E$, $k$ üzerinde, cinsi $1$ olan pürüzsüz ve bağlantılı bir eğri olsun. $E$ üzerinde rankı $2$ ve derecesi $0$ olan bütün $\mathcal{E}$ yerel serbest demetlerini buluruz.

1. $\mathcal{E}$'nin, derecesi pozitif olan bir tersinir alt demeti olduğunu varsayın. $\mathcal{L}$ ve $\mathcal{M}$ tersinir olmak üzere $\mathcal{E} \cong \mathcal{L} \oplus \mathcal{M}$ olduğunu gösterin.
2. $P$ bir nokta olsun. $h^0(\mathcal{E}(P)) \geq 2$ olduğunu gösterin. Bir $Q$ noktası ve $\mathcal{E}(P)$'nin, $Q$'da $0$ olan sıfırdan farklı bir kesiti bulunduğunu çıkarın. Demek ki $\mathcal{E}$'nin, derecesi en az $0$ olan bir tersinir alt demeti vardır.
3. $\mathcal{E}$'nin iki tersinir demetin bir toplamı olmadığını varsayın. Derecesi $0$ olan bir $\mathcal{L}$ tersinir demetiyle $\mathcal{E} \cong \mathcal{F}_2 \otimes \mathcal{L}$ olduğunu ve $\mathcal{L}$'nin izomorfizma farkıyla tek türlü belirli olduğunu gösterin.
4. $\mathcal{L} \oplus \mathcal{M}$'nin toplananlarının izomorfizma ve sıra farkıyla tek türlü belirli olduğunu gösterin. Tam listeyi yazın.
:::

::: exercise exr:rrcv-lean {level=2 lean=true}
Projektif doğru üzerinde bir polinomun esas böleninin derecesinin $0$ olduğunu Lean'de ispatlayın. Afin doğrunun bir $a$ noktasında $f$'nin mertebesi, $a$ kökünün katlılığıdır. Sonsuzda mertebe $-\deg f$'dir.

```lean
import Mathlib.FieldTheory.IsAlgClosed.Basic

open Polynomial

theorem degree_principal_divisor {k : Type*} [Field k] [IsAlgClosed k] [DecidableEq k]
    (f : k[X]) :
    ∑ a ∈ f.roots.toFinset, (f.rootMultiplicity a : ℤ) - f.natDegree = 0 := by
  sorry
```

`Multiset.toFinset` ve `Multiset.count` hakkındaki ve cebirsel kapalı bir cisim üzerinde köklerin sayısı için olan lemmaları arayın.
:::

## Konuşalım

1. $\deg\mathcal{L} = \chi(\mathcal{L}) - \chi(\mathcal{O}_C)$ tanımı, Riemann-Roch teoreminin yarısını bir tanım yapar. Asıl iş nereye gitti?
2. Bir düğüm Picard grubunda $k^\times$'e, bir sivri nokta ise $k$'ye mal olur. Bir kübiğin resminden iki gruptan hangisinin ortaya çıktığını nasıl görebilirsiniz?
3. Karakteristik $0$ iken bir örtünün cinsini dallanma indeksleri belirler. Karakteristik $p$ iken başka neye ihtiyacınız vardır?

Proje: $q = 2, 3, 4, 5$ için $y^q + y = x^{q+1}$'in $\mathbb{F}_{q^2}$ üzerindeki noktalarını bir programla sayın ve cinsi hesaplayın.
