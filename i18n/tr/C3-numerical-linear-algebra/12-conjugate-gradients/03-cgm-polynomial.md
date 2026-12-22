---
title: Enerji normu ve polinomlar
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/03-cgm-polynomial.md
source_hash: "db7d5e6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

CG'nin optimalliği vektörler hakkında bir ifadedir. Bu kısım onu polinomlar hakkında bir ifadeye çevirir. Sonraki kısım bu ifadeyi çözer.

## Artık polinomu

$\mathcal{K}_k(A, b)$ içindeki bir vektör, derecesi $k$'den küçük bir $q$ polinomu için $q(A) b$ biçimindedir. $b = A x^{*}$ olduğunda bu vektörün hatası şudur:
$$ x^{*} - q(A) b = \bigl( I - A q(A) \bigr) x^{*} = p(A) e_0 , \qquad p(\lambda) = 1 - \lambda q(\lambda) . $$
Bölüm 11'deki gibi, $\mathcal{P}_k^0$ derecesi en çok $k$ olan ve $p(0) = 1$ koşulunu sağlayan gerçek $p$ polinomlarının kümesi olsun. Her $p \in \mathcal{P}_k^0$ bu biçimde ortaya çıkar. Bu yüzden @eq:cgm-pythagoras optimallik eşitliği şunu söyler: $\lVert e_k \rVert_A = \min_{p \in \mathcal{P}_k^0} \lVert p(A) e_0 \rVert_A$. Bu, @prop:itm-cg-polynomial önermesinin ilk yarısıdır. C1 orada $\mathcal{P}_k^0$ yerine $\mathcal{P}_k$ yazar.

$e_0 = \sum_i c_i u_i$ yazalım. Burada $u_i$, $A$'nın ortonormal özvektörleridir. O zaman şu eşitlik geçerlidir:
$$ \lVert p(A) e_0 \rVert_A^{2} = \sum_{i = 1}^{n} \lambda_i c_i^{2} \, p(\lambda_i)^{2} . $$ {#eq:cgm-weighted}
Demek ki CG, özdeğerler üzerinde polinomlar için ağırlıklı bir en küçük kareler problemini çözer. Ağırlıklar $\lambda_i c_i^{2}$'dir. C1'deki @eq:itm-cg-minmax sınırı, ağırlıklı toplamı en büyük $p(\lambda_i)^{2}$ ile değiştirir:
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le \min_{p \in \mathcal{P}_k^0} \max_{i} \lvert p(\lambda_i) \rvert . $$ {#eq:cgm-minmax}
Sağ taraf $b$'ye bağlı değildir. Her $k$ için eşitliğin sağlandığı bir başlangıç vardır. Bu yüzden @eq:cgm-minmax, özdeğerleri yalnızca konumları aracılığıyla kullanan en iyi sınırdır [@greenbaum1997].

## Sıfırlar Ritz değerleridir

$k$. adımın $p_k$ polinomu, $e_k = p_k(A) e_0$ olacak biçimde, basit bir betimlemesi vardır. @eq:cgm-galerkin gereğince $r_k = p_k(A) b$, $v_{k + 1}$'in bir katıdır. Bölüm 10, $v_{k + 1}$'in $\pi_k(A) v_1$'in bir katı olduğunu gösterdi. Burada $\pi_k$, Lanczos matrisinin karakteristik polinomudur (@sec:arn-lanczos). $k$, $b$'nin minimal polinomunun derecesinden küçük olduğu sürece, derecesi en çok $k$ olan bir polinom $p(A) b$ vektörüyle belirlenir. Dolayısıyla $p_k$, $\pi_k$'nin bir katıdır ve $p_k(0) = 1$ onu belirler:
$$ p_k(\lambda) = \frac{\pi_k(\lambda)}{\pi_k(0)} = \prod_{j = 1}^{k} \Bigl( 1 - \frac{\lambda}{\theta_j^{(k)}} \Bigr) , $$ {#eq:cgm-ritz-poly}
burada $\theta_1^{(k)}, \dots, \theta_k^{(k)}$, $k$. adımın Ritz değerleri, yani $J_k$'nin özdeğerleridir. CG, polinomunun sıfırlarını Ritz değerlerine yerleştirir. Bir Ritz değeri bir özdeğere yakın olduğunda, @eq:cgm-weighted toplamındaki ilgili terim neredeyse yok olur. @sec:cgm-superlinear bunu kullanır.

## Sonlanma

$A$'nın $d$ farklı özdeğeri varsa, hepsinde sıfır olan polinom $\mathcal{P}_d^0$ içindedir ve @eq:cgm-minmax $e_d = 0$ verir. Bu, @cor:itm-cg-distinct sonucudur. $e_0$'ın yalnızca $d$ özdeğer doğrultusunda bileşenleri varsa da aynısı geçerlidir. $2 \times 2$ bir matris için CG, @fig:cgm-conjugate içindeki resimde görüldüğü gibi iki adımda biter.

Uygulamada $n$ büyüktür ve $d$, $n$'ye yakındır. Bu yüzden sonlanmadan çok, ondan önceki hız önemlidir. Ayrık $\{\lambda_i\}$ kümesi üzerindeki minimumu özdeğerleri bilmeden hesaplamak zordur. Özdeğerlerin yalnızca $a > 0$ olmak üzere $[a, b]$ aralığında olduğunu biliyorsak, kümedeki minimumu bütün aralık üzerindeki minimumla sınırlayabiliriz. Sonraki kısmın problemi budur.

::: check chk:cgm-polynomial
1. Her artık polinomu için neden $p(0) = 1$ olur?
2. $e_0$ pürüzsüzse, yani büyük $\lambda_i$ için $c_i$ küçükse, @eq:cgm-weighted toplamında hangi özdeğerlerin önemi azdır?
3. @exr:cgm-hand alıştırmasındaki $2 \times 2$ örnekte, CG için $p_1$'i $\theta_1^{(1)} = \delta_1$ değerinden bulun.
:::
