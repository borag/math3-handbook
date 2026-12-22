---
title: Alıştırmalar
source: content/A6-modules/09-length-krull-schmidt/exercises.md
source_hash: "ca972787"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:flen-z360 {level=1}
$\mathbb{Z}/360$ modülünün uzunluğunu, bileşim çarpanlarını ve bir bileşim serisini bulun.
:::

::: exercise exr:flen-kx3 {level=1}
$k$ bir cisim olsun. $k[x]/(x^3)$ modülünün $k[x]$-modülü olarak bir bileşim serisini bulun ve bunun tek seri olduğunu gösterin. Sonra $\mathbb{Q}[x]/(x^3 - x)$ modülünün iki bileşim serisini bulun.
:::

::: exercise exr:flen-prufer-fg {level=1}
$\mathbb{Z}(p^\infty)$ modülünün sonlu üreteçli olmadığını gösterin. Her sonlu alt kümenin bir $H_k$ içinde yer aldığını kullanın.
:::

::: exercise exr:flen-which-finite {level=1}
$\mathbb{Z}/8 \oplus \mathbb{Z}/9$, $\mathbb{Q}$, $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}/2$ ve $\mathbb{Q}/\mathbb{Z}$ $\mathbb{Z}$-modüllerinden hangilerinin uzunluğu sonludur? Uzunluk sonluysa değerini yazın.
:::

::: exercise exr:flen-matrix-length {level=2}
$k$ bir cisim ve $R = M_2(k)$ olsun.

1. İkinci sütunu $0$ olan matrislerin bir $C_1$ sol ideali oluşturduğunu ve $C_1$'in basit olduğunu gösterin.
2. $\ell({}_R R)$ değerini bulun. $k = \mathbb{F}_q$ için $R$'nin sol modül olarak tam olarak $q + 1$ bileşim serisi olduğunu gösterin.
:::

::: exercise exr:flen-z8 {level=2}
1. $\mathbb{Z}/8$ modülünün her endomorfizmasının nilpotent ya da tersinir olduğunu gösterin ve nilpotent olanları bulun.
2. $\mathbb{Z}/12$ modülünün ikisi de olmayan bir endomorfizmasını bulun ve @cor:flen-nilpotent-or-unit ile arasındaki farkı açıklayın.
:::

::: exercise exr:flen-fitting-matrix {level=2}
$\mathbb{Q}$ üzerinde $A = \begin{bmatrix} 1 & 1 & 0 \\ -1 & -1 & 0 \\ 0 & 1 & 3 \end{bmatrix}$ olsun. $A$, $A^2$ ve $A^3$ matrislerinin ranklarını, @thm:flen-fitting içindeki $n$ değerini, $\ker A^n$ ve $A^n(\mathbb{Q}^3)$ için tabanları bulun. $A$'nın matrisini, bu iki tabandan oluşan bir tabanda yazın.
:::

::: exercise exr:flen-t2-ideals {level=2}
$k$ bir cisim ve $T_2(k)$, üst üçgen $2 \times 2$ matrislerin halkası olsun.

1. $T_2(k)$'nin $k$ üzerinde boyutu $1$ olan bütün sol ideallerini bulun.
2. Bunlardan hangileri aynı zamanda sağ idealdir?
:::

::: exercise exr:flen-local-examples {level=2}
Şu halkalardan hangilerinin yerel olduğuna karar verin ve yerel olanlar için $\mathfrak{m}$ idealini bulun: $\mathbb{Z}/27$, $\mathbb{Z}/12$, $\mathbb{R}[x]/(x^2 + 1)$, $\mathbb{R}[x]/(x^2 - 1)$, $\mathbb{Q}[[x]]$ ve $M_2(k)$ halkası.
:::

::: exercise exr:flen-length-lattice {level=3}
$N$ ve $K$, sonlu uzunluklu bir $M$ modülünün alt modülleri olsun.

1. İkinci izomorfizma teoremi gereğince $(N + K)/K \cong N/(N \cap K)$ olur. Buradan şunu çıkarın:
$$ \ell(N + K) + \ell(N \cap K) = \ell(N) + \ell(K) . $$
2. Formülü $M = \mathbb{Z}/60$, $N = (4)$ ve $K = (6)$ için kontrol edin.
:::

::: exercise exr:flen-noetherian-onto {level=3}
1. $M$ Noether modülü ve $f : M \to M$ örten olsun. $f$'nin birebir olduğunu gösterin. $\ker f^k$ zincirini kullanın.
2. $M$ Artin modülü ve $f : M \to M$ birebir olsun. $f$'nin örten olduğunu gösterin. $f^k(M)$ zincirini kullanın.
3. İki varsayımın birbiriyle değiştirilemeyeceğini gösteren örnekler verin.
:::

::: exercise exr:flen-cancel {level=3}
$M$, $N$ ve $N'$ sonlu uzunluklu ve $M \oplus N \cong M \oplus N'$ olsun. @thm:flen-krull-schmidt teoremini kullanarak $N \cong N'$ olduğunu gösterin. Sadeleştirmenin, $\mathbb{Z}$'nin sayılabilir sonsuz kopyasının direkt toplamı olan $M = \mathbb{Z}^{(\mathbb{N})}$, $N = \mathbb{Z}$ ve $N' = 0$ olan $\mathbb{Z}$-modülleri için geçerli olmadığını gösterin.
:::

::: exercise exr:flen-local-one-minus {level=3}
$R \neq 0$ bir halka olsun.

1. $R$'nin ancak ve ancak her $x \in R$ için $x$ ya da $1 - x$ tersinir ise yerel olduğunu gösterin.
2. $R$'nin ancak ve ancak tek bir maksimal sol ideali varsa yerel olduğunu gösterin.
:::

::: exercise exr:flen-length-two {level=3}
$p$ bir asal olsun. İki bileşim çarpanı da $\mathbb{Z}/p$ olan, uzunluğu $2$ olan bütün $\mathbb{Z}$-modüllerini izomorfizma farkıyla bulun. Bunlardan hangileri ayrışmazdır? Aynı soruyu iki çarpanı da $k[x]/(x)$ olan $k[x]$-modülleri için yanıtlayın.
:::

::: exercise exr:flen-remak1911 {level=4 source=remak1911}
Remak, sonlu bir grubun direkt çarpım olarak ayrışmaz çarpanlarının izomorfizma farkıyla tek olduğunu ispatladı [@remak1911]. Krull aynı sonucu, sonlu uzunluklu modüller olan, operatörlü ve zincir koşullu değişmeli gruplar için ispatladı [@krull1925].

1. $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ grubunun, mertebesi $4$ olan ayrışmaz bir alt grup ile mertebesi $2$ olan bir alt grubun direkt toplamı olarak tam olarak dört biçimde yazılabildiğini gösterin.
2. İlk maddedeki mertebesi $2$ olan toplam terimlerinin hepsinin aynı alt grup olmadığını ama hepsinin izomorf olduğunu gösterin.
3. @thm:flen-krull-schmidt teoreminden sonlu değişmeli gruplar için Remak teoremini çıkarın.
:::

::: exercise exr:flen-lam2001 {level=4 source=lam2001}
Lam, değiştirme argümanının yerel endomorfizma halkalarına ihtiyaç duyduğunu gösterir [@lam2001]. $R$, kesirler cismi $F$ olan değişmeli bir tamlık bölgesi ve $I \neq 0$ bir ideal olsun.

1. Her $R$-doğrusal $f : I \to I$ dönüşümünün, $qI \subseteq I$ koşulunu sağlayan bir $q \in F$ elemanıyla çarpma olduğunu gösterin. $I$ esas ise $\operatorname{End}_R(I) \cong R$ olduğunu çıkarın.
2. $R = \mathbb{Z}$ ve $I = 6\mathbb{Z}$ için, ayrıca $R = \mathbb{Z}[\sqrt{-5}]$ ve $I = (2, 1 + \sqrt{-5})$ için $\operatorname{End}_R(I)$ halkasının yerel olmadığını gösterin.
3. $M = \mathbb{Z} \oplus \mathbb{Z} = M_1 \oplus M'$ olsun; burada $M_1 = \mathbb{Z} \oplus 0$ ve $M' = 0 \oplus \mathbb{Z}$'dir. Ayrıca $M = N_1 \oplus N_2$ olsun; burada $N_1 = \mathbb{Z}(2, 1)$ ve $N_2 = \mathbb{Z}(3, 2)$'dir. $N_1 \oplus M'$ ile $N_2 \oplus M'$ toplamlarının hiçbirinin $M$ olmadığını gösterin. Böylece @lem:flen-exchange lemmasının vargısı bozulur.
:::

::: exercise exr:flen-compute {level=2 compute=true}
`examples/A6/length` içindeki `Factors` ve `PolyLength` fonksiyonlarını ya da @alg:flen-length algoritmasını izleyen kendi programınızı kullanın.

1. Mertebesi $n \leq 200$ olan değişmeli grupları değişmez çarpanlarıyla listeleyin ve her birinin uzunluğunu ve bileşim çarpanlarını yazın.
2. Uzunluğun ve çarpanların yalnızca $n$'ye bağlı olduğunu kontrol edin. $n \leq 200$ için en çok grubu olan $n$ hangisidir?
3. $\ell(\mathbb{F}_2[x]/(x^{15} - 1))$ ve $\ell(\mathbb{F}_3[x]/(x^{8} - 1))$ değerlerini bulun.
:::

::: exercise exr:flen-lean {level=2 lean=true}
Mathlib'de `IsNilpotent x`, bir $n$ için $x^n = 0$ olduğu anlamına gelir. $\mathbb{Z}/8$ içinde $2$'nin nilpotent olduğunu ispatlayın. Üssü verin ve kuvveti `decide` ile kontrol ettirin.

```lean
example : IsNilpotent (2 : ZMod 8) := by
  sorry
```
:::
