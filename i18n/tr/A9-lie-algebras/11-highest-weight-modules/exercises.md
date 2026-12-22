---
title: "Alıştırmalar"
source: content/A9-lie-algebras/11-highest-weight-modules/exercises.md
source_hash: "e64bcebf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hwm-fundamental-a2 {level=1}
1. $A_2$ için $\langle\omega_i, \alpha_j\rangle = \delta_{ij}$'yi $\omega_i = x\alpha_1 + y\alpha_2$ ile çözün. $\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$ ve $\omega_2 = \tfrac13(\alpha_1 + 2\alpha_2)$ olduğunu gösterin.
2. Köklerin uzunluğu $\sqrt2$ olsun. $\lvert\omega_1\rvert$'i ve $\omega_1$ ile $\omega_2$ arasındaki açıyı bulun.
:::

::: exercise exr:hwm-index-a2 {level=1}
$\Lambda$ ve $Q$, $A_2$'nin kafesleri olsun. @prop:hwm-index sonucunu kullanmayın.

1. Ancak ve ancak $a - b$ sayısı $3$'e bölünüyorsa $a\omega_1 + b\omega_2 \in Q$ olduğunu gösterin.
2. Buradan $\Lambda/Q$'nun mertebesinin $3$ olduğunu ve $0$, $\omega_1$ ve $\omega_2$'nin onun elemanlarını temsil ettiğini çıkarın.
:::

::: exercise exr:hwm-triangles {level=1}
Basit kökleri $\alpha_1$ ve $\alpha_2$ olmak üzere $\mathfrak{g} = \mathfrak{sl}_3$ olsun.

1. $\mathbb{C}^3$'ün ve dualinin ağırlıklarını, $\lambda$ en yüksek ağırlık olmak üzere, $\lambda - k\alpha_1 - l\alpha_2$ biçiminde yazın.
2. Altı $\mu$ ağırlığının her biri için $(\mu(h_{\alpha_1}), \mu(h_{\alpha_2}))$ ikilisini bulun.
:::

::: exercise exr:hwm-partition {level=1}
1. $\mathfrak{sl}_3$ için, $p(2\alpha_1 + 2\alpha_2) = 3$'ün saydığı aileleri listeleyin.
2. Pozitif kökler, $B_2$'deki gibi, $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$ olsun. $\alpha_1 + 2\alpha_2$ için aileleri listeleyin.
3. Her $\gamma \in Q^+$ için $p(\gamma) \geq 1$ olduğunu ve her $\alpha_i$ basit kökü ve her $k \geq 0$ tam sayısı için $p(k\alpha_i) = 1$ olduğunu gösterin.
:::

::: exercise exr:hwm-index-rank-two {level=2}
1. $B_2$ için, ancak ve ancak $b$ çift sayı ise $a\omega_1 + b\omega_2 \in Q$ olduğunu doğrudan gösterin. $G_2$ için $\omega_1$ ve $\omega_2$'nin $Q$'da olduğunu doğrudan gösterin.
2. $A_{n-1}$ için $\Lambda/Q$'nun, mertebesi $n$ olan ve $\omega_1$'in sınıfının ürettiği bir devirli grup olduğunu gösterin. $\sum c_i\varepsilon_i \mapsto \sum c_i$ dönüşümünü kullanın.
:::

::: exercise exr:hwm-finite-dominant {level=2}
Bu, @prop:hwm-finite-dominant önermesinin ikinci bir ispatıdır. $V$ sonlu boyutlu bir indirgenemez modül olsun ve $h \in H$, her $i$ için $\alpha_i(h) = 1$ olan eleman olsun.

1. $\lambda$, $V$'nin, $\lambda(h)$'nin gerçek kısmı olabildiğince büyük olan bir ağırlığı olsun. Sıfırdan farklı her $v \in V_\lambda$'nın bir en yüksek ağırlık vektörü olduğunu gösterin.
2. $V$'nin öteki her $\mu$ ağırlığı için, $\lambda(h) - \mu(h)$'nin $\geq 1$ olan bir tam sayı olması anlamında, $\mu(h) < \lambda(h)$ olduğunu gösterin.
3. Bunu $\mu = s_i\lambda$'ya uygulayın ve $\lambda$'nın baskın olduğunu çıkarın.
:::

::: exercise exr:hwm-sl-n-fundamental {level=2}
$\mathfrak{g} = \mathfrak{sl}_n$ olsun.

1. $\Lambda^k\mathbb{C}^n$'nin, $E_{12}, E_{23}, \dots, E_{n-1,n}$'nin sıfırladığı bir vektörünün $e_1 \wedge \dots \wedge e_k$'nin bir katı olduğunu gösterin. Weyl teoremiyle $\Lambda^k\mathbb{C}^n$'nin indirgenemez olduğunu çıkarın.
2. $p_1, \dots, p_{n-1} \geq 0$ tam sayılar olsun. $\mathbb{C}^n$'nin dış kuvvetlerinin bir tensör çarpımında, ağırlığı $\sum p_k\omega_k$ olan bir en yüksek ağırlık vektörü bulun.
3. @thm:hwm-dominant-finite teoremini kullanmadan, $\mathfrak{sl}_n$'nin her $\lambda$ baskın ağırlığı için $L(\lambda)$'nın sonlu boyutlu olduğunu çıkarın.
:::

::: exercise exr:hwm-verma-free {level=2}
Bu, @prop:hwm-verma-free önermesinin, tensör çarpımlarının direkt toplamlarını kullanmayan ikinci bir ispatıdır. $I_\lambda$, $U(\mathfrak{g})$'nin, $\mathfrak{n}^+$'nın ve $h \in H$ olan bütün $h - \lambda(h)$'lerin ürettiği sol ideali olsun.

1. Vektör uzayları olarak $U(\mathfrak{g}) = U(\mathfrak{n}^-) \oplus I_\lambda$ olduğunu gösterin.
2. $U(\mathfrak{g})/I_\lambda$'nın, en yüksek ağırlığı $\lambda$ olan bir en yüksek ağırlık modülü olduğunu ve $y^a$ tek terimlilerinin sınıflarının onun bir tabanı olduğunu gösterin.
3. $U(\mathfrak{g})/I_\lambda \cong M(\lambda)$ olduğunu gösterin. $y^av_\lambda$ vektörlerinin doğrusal bağımsız olduğunu çıkarın.
:::

::: exercise exr:hwm-sl2-verma {level=2}
$\mathfrak{g} = \mathfrak{sl}_2$ ve $\lambda \in \mathbb{C}$ olsun. Bu alıştırma $M(\lambda)$'nın alt modüllerini ikinci bir yoldan bulur. Yalnızca @eq:hwm-sl2-action formüllerini ve $c$'nin $M(\lambda)$ üzerinde $\tfrac12\lambda(\lambda + 2)$ sayısı olduğu olgusunu kullanın.

1. $W \neq 0$ bir alt modül ve $i$, $v_i \in W$ olan en küçük indis olsun. $i$'nin var olduğunu ve $v_i$'nin bir en yüksek ağırlık vektörü olduğunu gösterin.
2. $c$'yi kullanarak, $i = 0$ olduğunu ya da $\lambda$'nın $\geq 0$ olan bir tam sayı ve $i = \lambda + 1$ olduğunu gösterin. $M(\lambda)$'nın bütün alt modüllerini bulun.
3. Bütün $\lambda, \mu \in \mathbb{C}$ için $\dim \operatorname{Hom}(M(\mu), M(\lambda))$'yı bulun.
:::

::: exercise exr:hwm-endomorphisms {level=2}
$V$, en yüksek ağırlığı $\lambda$ olan bir en yüksek ağırlık modülü olsun.

1. Her $V \to V$ homomorfizmasının bir sayıyla çarpma olduğunu gösterin.
2. $U(\mathfrak{g})$'nin merkezinin her elemanının $V$ üzerinde bir sayı olarak etki ettiğini ve bu sayının yalnızca $\lambda$'ya bağlı olduğunu gösterin.
:::

::: exercise exr:hwm-depth {level=2 compute=true}
$M(\lambda)$'nın $\lambda - (k_1\alpha_1 + \dots + k_\ell\alpha_\ell)$ ağırlığının derinliği $k_1 + \dots + k_\ell$'dir.

1. @alg:hwm-verma-dims algoritmasıyla, $\mathfrak{sl}_3$ ve bütün $a + b \leq 4$ için $p(a\alpha_1 + b\alpha_2)$'yi hesaplayın. $d_k$, $k$ derinliğindeki katlılıkların toplamı olsun. $d_0, \dots, d_4$'ü bulun.
2. Aynısını, @exr:hwm-partition alıştırmasındaki pozitif köklerle, $B_2$ için yapın.
3. $\mathfrak{sl}_3$ ve bütün $k \geq 0$ için $d_k = \lfloor (k + 2)^2/4 \rfloor$ olduğunu ispatlayın.
:::

::: exercise exr:hwm-lean {level=2 lean=true}
Mathlib'de `LieModule.genWeightSpace M χ`, nilpotent bir Lie cebiri üzerindeki bir `M` modülünde bir `χ` fonksiyonunun genelleştirilmiş ağırlık uzayıdır. `M`'nin boyutu sonsuz olabilir. Farklı fonksiyonlar için böyle iki uzayın kesişiminin $0$ olduğunu Lean'de ispatlayın. Bütün bu uzayların bağımsız olduğunu söyleyen `LieModule.iSupIndep_genWeightSpace` teoremini kullanın.

```lean
import Mathlib

example (L M : Type*) [LieRing L] [LieAlgebra ℂ L] [LieRing.IsNilpotent L]
    [AddCommGroup M] [Module ℂ M] [LieRingModule L M] [LieModule ℂ L M]
    (χ ψ : L → ℂ) (h : χ ≠ ψ) :
    Disjoint (LieModule.genWeightSpace M χ) (LieModule.genWeightSpace M ψ) := by
  sorry
```
:::

::: exercise exr:hwm-structure {level=3}
$V$, en yüksek ağırlığı $\lambda$ olan ve $v$ en yüksek ağırlık vektörünün ürettiği bir en yüksek ağırlık modülü olsun. $\xi : V \to \mathbb{C}$ doğrusal fonksiyonunu $\xi(v) = 1$ ve $\mu \neq \lambda$ için $\xi(V_\mu) = 0$ ile tanımlayın. Şu küme verilsin:
$$ V' = \{w \in V : \xi(uw) = 0 \text{, şu elemanların her biri için: } u \in U(\mathfrak{g})\} . $$

1. $V'$'nün bir alt modül olduğunu, $V' \neq V$ olduğunu ve $V'$'nün her $W \neq V$ alt modülünü içerdiğini gösterin. Bu, @thm:hwm-structure teoreminin 4. maddesinin ikinci bir ispatıdır.
2. Koşulu $u \in U(\mathfrak{n}^+)$ için test etmenin yettiğini gösterin.
3. $\mathfrak{g} = \mathfrak{sl}_3$ ve $V = M(\lambda)$ olsun; $a = \lambda(h_{\alpha_1})$, $b = \lambda(h_{\alpha_2})$ koyun. $E_{23}E_{12}$ ve $E_{12}E_{23}$'ü $E_{21}E_{32}v$'ye ve $E_{32}E_{21}v$'ye uygulayın. Bütün $a, b \in \mathbb{C}$ için $L(\lambda)$'nın $\lambda - \alpha_1 - \alpha_2$ ağırlığındaki boyutunu bulun. Sonucu @sec:hwm-opening kısmındaki resimlerle karşılaştırın.
:::

::: exercise exr:hwm-dominant-finite {level=3}
$\lambda$ bir baskın ağırlık, $m_i = \langle\lambda, \alpha_i\rangle$ ve $v = v_\lambda$, $M(\lambda)$'nın en yüksek ağırlık vektörü olsun. $N'$, $M(\lambda)$'nın, $f_1^{m_1+1}v, \dots, f_\ell^{m_\ell+1}v$ vektörlerinin ürettiği alt modülü olsun.

1. $M(\lambda)/N' \neq 0$ olduğunu gösterin.
2. $M(\lambda)/N'$'nün sonlu boyutlu olduğunu gösterin.
3. $N' = N(\lambda)$ olduğunu çıkarın.
4. $\mathfrak{sl}_3$ ve $\lambda = \omega_1$ için $L(\lambda)$'nın $\lambda - \alpha_1 - \alpha_2$'deki boyutunu bu bağıntılardan bulun.
:::

::: exercise exr:hwm-dual {level=3}
$\lambda \in \Lambda^+$ olmak üzere $V = L(\lambda)$ olsun.

1. $V_{w_0\lambda}$'yı tek bir $u$ vektörünün gerdiğini ve her $i$ için $f_iu = 0$ olduğunu gösterin.
2. $\xi \in V^*$, $u$ üzerinde $1$, öteki bütün ağırlık uzayları üzerinde $0$ olsun. $\xi$'nin $V^*$'ın bir en yüksek ağırlık vektörü olduğunu gösterin ve ağırlığını bulun. Weyl teoremiyle ya da @cor:hwm-irreducible ile @prop:hwm-dual sonucunu ikinci bir kez çıkarın.
3. Dış çarpımın $\Lambda^k\mathbb{C}^n \otimes \Lambda^{n-k}\mathbb{C}^n \to \Lambda^n\mathbb{C}^n$ biçiminde sıfırdan farklı bir $\mathfrak{sl}_n$-homomorfizması verdiğini ve son modülün aşikâr olduğunu gösterin. $(\Lambda^k\mathbb{C}^n)^* \cong \Lambda^{n-k}\mathbb{C}^n$ olduğunu çıkarın.
4. Hangi $(a, b)$'ler için $\mathfrak{sl}_3$'ün $L(a, b)$ modülü dualine izomorftur?
:::

::: exercise exr:hwm-small-modules {level=3}
1. $\mathfrak{g}$, $B_2$ tipinde ve $v$, $L(0, 1)$'in bir en yüksek ağırlık vektörü olsun. $v$, $f_2v$, $f_1f_2v$ ve $f_2f_1f_2v$'nin bir taban oluşturduğunu gösterin. $e_1, e_2, f_1, f_2$'nin bu taban üzerindeki etkisini bulun.
2. $L(0, 1) \otimes L(0, 1)$'in ağırlıklarını katlılıklarıyla birlikte bulun ve bu modülü indirgenemez modüllere ayırın.
3. $\mathfrak{g}$, $G_2$ tipinde ve $v$, $L(1, 0)$'ın bir en yüksek ağırlık vektörü olsun. $f_1f_2f_1^2f_2f_1v \neq 0$ olduğunu gösterin ve yol üzerindeki yedi vektörün ağırlıklarını listeleyin.
4. $G_2$ için $\Lambda^2L(1, 0)$'ın ağırlıklarının katlılıklarını bulun. $\Lambda^2L(1, 0) \cong L(0, 1) \oplus L(1, 0)$ olduğunu gösterin.
:::

::: exercise exr:hwm-verma-maps {level=4 source=verma1968}
$\mathfrak{g} = \mathfrak{sl}_3$, $\beta = \alpha_1 + \alpha_2$, $f_1 = E_{21}$ ve $f_2 = E_{32}$ olsun. $\lambda \in H^*$ için $A = (\lambda + \rho)(h_{\alpha_1})$ ve $B = (\lambda + \rho)(h_{\alpha_2})$ koyun. O zaman $(\lambda + \rho)(h_\beta) = A + B$'dir. $n = A + B$'nin $\geq 1$ olan bir tam sayı olduğunu varsayın. $M(\lambda)$'da, ağırlığı $\lambda - n\beta$ olan bir en yüksek ağırlık vektörü arıyoruz.

1. $n = 1$ için, $(c_1f_1f_2 + c_2f_2f_1)v_\lambda$ bir en yüksek ağırlık vektörü olacak biçimde, en az biri $0$'dan farklı olan $c_1, c_2$ sayıları bulun.
2. Her $A \in \mathbb{C}$ için şu eleman verilsin:
$$ F(A) = \sum_{k=0}^{n} (-1)^k \binom{A}{k} f_1^{n-k} (\operatorname{ad} f_1)^k(f_2^n) \in U(\mathfrak{n}^-) . $$
$F(A) \neq 0$ olduğunu ve bütün $A \geq n$ tam sayıları için $f_1^{A-n}F(A) = f_2^nf_1^A$ olduğunu gösterin.
3. $A \geq n$ bir tam sayı olsun. $F(A)v_\lambda$'nın bir en yüksek ağırlık vektörü olduğunu gösterin.
4. Aynısını her $A \in \mathbb{C}$ için gösterin. $\mathfrak{sl}_3$ için, $\mu \preceq \lambda$'dan sıfırdan farklı bir $M(\mu) \to M(\lambda)$ homomorfizmasının varlığını çıkarın.
:::

::: exercise exr:hwm-harish-chandra {level=4 source=harishchandra1951}
Bu alıştırma, indirgenemez $L(\lambda)$ modülünü, tensör çarpımları olmadan, $U(\mathfrak{g})$'nin bir bölüm modülü olarak kurar. $\lambda \in H^*$ olsun.

1. $U(\mathfrak{g}) = U(H) \oplus \bigl(\mathfrak{n}^-U(\mathfrak{g}) + U(\mathfrak{g})\mathfrak{n}^+\bigr)$ olduğunu gösterin.
2. $\pi : U(\mathfrak{g}) \to U(H)$ izdüşüm olsun ve $\psi(u)$, $\lambda$'nın $\pi(u)$ üzerindeki değeri olsun: $h \mapsto \lambda(h)$ olan $U(H) \to \mathbb{C}$ cebir homomorfizması $\pi(u)$'ya uygulanır. $u \in U(\mathfrak{g})$, $h \in H$ ve $x \in \mathfrak{n}^+$ için $\psi(uh) = \lambda(h)\psi(u)$ ve $\psi(ux) = 0$ olduğunu gösterin.
3. $J_\lambda = \{u \in U(\mathfrak{g}) : \psi(u'u) = 0 \text{, şu elemanların her biri için: } u' \in U(\mathfrak{g})\}$ olsun. $J_\lambda$'nın, $U(\mathfrak{g})$'den farklı olan ve $\mathfrak{n}^+$'yı ve bütün $h - \lambda(h)$'leri içeren bir sol ideal olduğunu gösterin.
4. $J_\lambda$'nın, bu elemanları içeren biricik maksimal sol ideal olduğunu ve $U(\mathfrak{g})/J_\lambda \cong L(\lambda)$ olduğunu gösterin.
:::
