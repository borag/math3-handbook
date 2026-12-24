---
title: Özet
source: content/G9-differential-topology/04-oriented-intersection/summary.md
source_hash: "58cfe884"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Önce normal uzay gelir: $W = f^{-1}(Z)$ için $T_xX = H \oplus T_xW$ olur; burada $H$, $Z$'nin normal uzayının yönlendirmesini taşır (@def:oint-preimage-orientation). O zaman $k = \operatorname{codim} Z$ olmak üzere $\partial(f^{-1}(Z)) = (-1)^k (\partial f)^{-1}(Z)$ olur (@lem:oint-boundary-sign).
- Kesişmelerin işaretlerinin toplamı $I(f, Z)$, sınırı olmayan kompakt $X$ ve kapalı bir $Z$ alt kümesi için bir homotopi değişmezidir (@def:oint-intersection-number, @thm:oint-homotopy). $f$, $\partial V = X$ olan kompakt yönlendirilmiş bir $V$'ye genişliyorsa bu toplam $0$'dır (@thm:oint-boundary).
- $I(g, f) = (-1)^{pq} I(f, g)$. Bu yüzden $2p$ boyutunda, boyutu tek sayı $p$ olan kapalı yönlendirilmiş bir altmanifold için $S \cdot S = 0$ olur (@prop:oint-symmetry). Simit üzerinde $(a, b)$ ve $(c, d)$ sınıflarının sayısı $ad - bc$'dir (@ex:oint-torus).
- Derece, $f$ ile bir noktanın kesişim sayısıdır. Bu, G4'ün integrallerle verilen derecesi ve G5'in homolojiyle verilen derecesidir (@lem:oint-degree-homology).
- $M$ kapalı, bağlantılı, yönlendirilmiş ve $n$ boyutlu olsun. İki $M \to S^n$ dönüşümü ancak ve ancak dereceleri eşit ise homotoptur. Bir $\partial W \to S^n$ dönüşümü, kompakt bağlantılı yönlendirilmiş bir $W$'ye ancak ve ancak derecesi $0$ ise genişler (@thm:oint-hopf-degree).
- Yalıtılmış bir sıfırın indisi, alanın yönünün küçük bir küre üzerindeki derecesidir. Yönlendirme gerektirmez ve dejenere olmayan bir sıfırda $\det dV_p$'nin işaretidir (@def:oint-index, @lem:oint-index-diffeo). İndislerin toplamı yalnızca alanın $\partial M$ üzerindeki değerlerine bağlıdır (@thm:oint-index-sum).
- Dual form $\eta_S$, $S$'nin çevresindeki bir tüpte bulunan ve her lif boyunca integrali $1$ olan kapalı bir formdur. $\int_S \omega = \int_M \eta_S \wedge \omega$ eşitliğini sağlar ve $S \cdot T = \int_M \eta_S \wedge \eta_T$ olur (@prop:oint-dual-form, @thm:oint-intersection-form).
- Euler sayısı $e(E)$, sıfır kesitinin kendisiyle kesişim sayısıdır ve bir kesitin sıfırlarının işaretli sayısıdır (@def:oint-euler-number). $R_m$ yapıştırma fonksiyonu için bu sayı $m$'dir (@ex:oint-clutching).
- Dejenere olmayan sabit noktalar için $\sum \operatorname{sign} \det(1 - df_x) = L(f)$ olur (@thm:oint-lefschetz-count).
- Kapalı bir manifold üzerinde, sonlu sayıda sıfırı olan bir alanın indislerinin toplamı $\chi(M)$'dir (@thm:oint-poincare-hopf). Pozitif boyutlu, kapalı, bağlantılı bir manifoldun sıfırı olmayan bir alanı ancak ve ancak $\chi(M) = 0$ ise vardır (@thm:oint-hopf-field).
- Kenetlenme sayısı, $K$'den $L$'ye giden yönün derecesidir. Eğriler için, $L$'nin $K$ ile sınırlanan bir yüzeyden geçişlerini sayar. Aynı zamanda Gauss kenetlenme integralidir ve $K$ ile $L$'nin işaretli kesişmelerinin toplamının yarısıdır (@def:oint-linking-number, @prop:oint-linking-bound, @prop:oint-crossings).
- Köşeleri tam sayı olan iki çokgenin, determinantların işaretleriyle bulunan kesin bir kenetlenme sayısı vardır (@alg:oint-linking). Bernstein katsayıları, bir polinom alanının kesin dolanım sayısını verir (@alg:oint-planar-index).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $-M$ | ters yönlendirmeli $M$ manifoldu | @sec:oint-orientation |
| $I(f, Z)$ | bir $f$ dönüşümünün bir $Z$ altmanifoldu ile yönlü kesişim sayısı | @sec:oint-number |
| $S \cdot Z$ | kompakt bir $S$ altmanifoldunun içerme dönüşümü için aynı sayı | @sec:oint-number |
| $\deg(f)$ | bir dönüşümün derecesi, bir noktanın ters görüntülerinin işaretli sayısı | @sec:oint-number |
| $\operatorname{ind}_p(V)$ | bir $V$ vektör alanının yalıtılmış bir $p$ sıfırının indisi | @sec:oint-index |
| $\eta_S$ | bir $S$ altmanifoldunun bir dual formu | @sec:oint-duality |
| $e(E)$ | yönlendirilmiş bir $E$ vektör demetinin Euler sayısı | @sec:oint-duality |
| $\operatorname{lk}(K, L)$ | $K$ ile $L$'nin kenetlenme sayısı | @sec:oint-linking |
