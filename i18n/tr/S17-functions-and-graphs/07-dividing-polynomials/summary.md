---
title: Özet
source: content/S17-functions-and-graphs/07-dividing-polynomials/summary.md
source_hash: "093c039e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Polinomlarda yazılı bölme tek bir adımı yineler: ara kalanın baş terimini bölenin baş terimine bölün, böleni bulunan sonuçla çarpın ve çıkarın. Bu işlem, ara kalan 0 olunca ya da derecesi bölenin derecesinden küçük olunca durur.
2. Her adım $p = d\,q + r$ eşitliğini doğru tutar ve $r$'nin derecesini düşürür, bu yüzden yazılı bölme durur.
3. Bölme teoremi: $p$ ve $d \ne 0$ polinomları için $p = d\,q + r$ olan ve $r = 0$ ya da $r$'nin derecesi $d$'nin derecesinden küçük olan tek bir $q$, $r$ ikilisi vardır. Bunlar bölüm ve kalandır.
4. $p$'nin derecesi $k$, $d$'nin derecesi $n$'den küçük değilse, bölümün derecesi $k - n$'dir.
5. Monik bir polinomun baş katsayısı 1'dir. $p$ ve $d$ tam sayı katsayılıysa ve $d$ monikse, bölüm ve kalan tam sayı katsayılıdır.
6. $x - a$'ya Horner yöntemiyle bölme yalnızca katsayıları tutar: $b_{n-1} = a_n$, $b_{k-1} = a_k + a\,b_k$, $r = a_0 + a\,b_0$. Bunlar, $p(a)$ değerini hesaplayan Horner şemasının adımlarıyla aynıdır ve son sayı kalandır.
7. Bir $\frac{r}{d}$ basit cebirsel kesrinde $r = 0$ ya da $r$'nin derecesi $d$'nin derecesinden küçüktür. $d(x) \ne 0$ olmak üzere her zaman $\frac{p}{d} = q + \frac{r}{d}$ olur.
8. Bir basit cebirsel kesrin mutlak değeri, büyük $|x|$ için küçülür: $|x| \ge M$ için en çok $\frac{C}{|x|}$'tir. Bu yüzden büyük $|x|$ için $\frac{p}{d}$'nin grafiği bölümün grafiğine yaklaşır.
9. Öklid algoritması $p$'yi $s$'ye böler, sonra $s$'yi kalana böler ve böyle sürer. 0 olmayan son kalan, monik yapıldığında, en büyük ortak bölendir.
10. İki polinomun ortak kökleri, en büyük ortak bölenlerinin kökleridir.
