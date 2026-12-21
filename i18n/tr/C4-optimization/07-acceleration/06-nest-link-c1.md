---
title: "Bağlantı: Chebyshev polinomları ve eşlenik gradyanlar"
source: content/C4-optimization/07-acceleration/06-nest-link-c1.md
source_hash: "dc2b40e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuadratik bir fonksiyonda bu bölümdeki her yöntem, ilk hataya matrisin bir polinomunu uygular. C1 ve C3 bu tür polinomların en iyisini bulur ve bu, hızlandırmaya ikinci bir bakış sağlar. Sonraki bölümler bu kısma bağlı değildir.

## Polinom olarak yöntemler {#sec:nest-link-cg link=C1,C3}

$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun; burada $A$ simetriktir, özdeğerleri $[\mu, L]$ aralığındadır ve $0 < \mu < L$ olur. O zaman $\nabla f(x) = A(x - x^*)$ olur. @def:nest-first-order-model modelinden bir yöntem alın ve $e_0 = x_0 - x^*$ yazın. $k$ üzerinden tümevarımla, $j < k$ için $\nabla f(y_j)$ gradyanları $A e_0, \dots, A^k e_0$ tarafından gerilen [[krylov-subspace|Krylov alt uzayı]] içinde kalır; bu yüzden @eq:nest-krylov şunu verir:
$$ x_k - x^* = p_k(A) \, e_0 , \qquad \deg p_k \le k , \quad p_k(0) = 1 . $$ {#eq:nest-poly}
Bu, @thm:itm-cg-chebyshev ispatının ilk adımıdır. $1/L$ adım uzunluklu gradyan inişinde $p_k(\lambda) = (1 - \lambda/L)^k$ olur. Ağır top yönteminde $p_0 = p_{-1} = 1$ ile $p_{k+1} = (1 + \beta - \alpha\lambda) p_k - \beta p_{k-1}$ olur; bu bağıntı @eq:nest-block içindeki $2 \times 2$ bloktur. $A$'nın özvektörlerden oluşan ortonormal bir tabanı olduğundan ve $f(x) - f^* = \frac12 (x - x^*)^{\mathsf T} A (x - x^*)$ olduğundan şu elde edilir:
$$ f(x_k) - f^* \le \max_{\mu \le \lambda \le L} p_k(\lambda)^2 \, \bigl( f(x_0) - f^* \bigr) . $$ {#eq:nest-poly-bound}
Yani soru şudur: $p(0) = 1$ olan bir polinom $[\mu, L]$ üzerinde ne kadar küçük olabilir?

### Chebyshev'in cevabı

N3'teki $T_k$ [[chebyshev-polynomial|Chebyshev polinomu]] (C1'de @def:bap-chebyshev-t), $[-1, 1]$ üzerinde $\lvert T_k \rvert \le 1$ koşulunu sağlar ve bu aralığın dışında hızla büyür. $y(\lambda) = (L + \mu - 2\lambda)/(L - \mu)$ dönüşümü $[\mu, L]$ aralığını $[-1, 1]$ üzerine, $0$'ı ise $\sigma = (\kappa + 1)/(\kappa - 1) > 1$ noktasına gönderir. Şu polinomu alalım:
$$ c_k(\lambda) = \frac{T_k(y(\lambda))}{T_k(\sigma)} $$ {#eq:nest-chebyshev}
Bu polinomun derecesi $k$'dir, $0$'da $1$ değerini alır ve $[\mu, L]$ üzerinde $\lvert c_k \rvert \le 1/T_k(\sigma)$ olur. Minimallik özelliği gereğince (@thm:bap-chebyshev-minimal, C3'teki @eq:cit-chebyshev-p biçimiyle), derecesi en çok $k$ olan ve $p(0) = 1$ koşulunu sağlayan başka hiçbir polinomun orada daha küçük bir maksimumu yoktur. @thm:itm-cg-chebyshev ispatı $\sigma + \sqrt{\sigma^2 - 1} = (\sqrt\kappa + 1)/(\sqrt\kappa - 1)$ eşitliğini hesaplar; dolayısıyla şu elde edilir:
$$ \frac{1}{T_k(\sigma)} \le 2 \Bigl( \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} \Bigr)^k . $$ {#eq:nest-chebyshev-bound}
Bu, @thm:nest-heavy-ball-quadratic içindeki ağır top yönteminin çarpanıdır. Bu çarpanın karesi, en kötü fonksiyonu kuadratik olan @thm:nest-lower-strong alt sınırının çarpanıdır. Yani kuadratik fonksiyonlarda bu çarpan iyileştirilemez. @fig:nest-chebyshev içindeki resim, $\kappa = 100$ için $c_8$ polinomunu sekiz gradyan adımının polinomuyla yan yana gösterir.

::: figure fig:nest-chebyshev {fig=c4-nest-chebyshev width=0.8}
$[\mu, L] = [1, 100]$ için @eq:nest-chebyshev ile verilen $c_8$ polinomu ve $1/L$ adım uzunluklu sekiz gradyan adımının $(1 - \lambda/100)^8$ polinomu. $[1, 100]$ üzerindeki taralı şeritte $c_8$, dokuz noktada $\pm 0.386$ değerine ulaşır. Gradyan polinomu $\lambda = 1$ noktasında $0.923$ değerini alır (nokta).
:::

Tablo, $[1, 100]$ üzerinde $\lvert p_8 \rvert$ değerinin maksimumlarını verir. @eq:nest-chebyshev-bound sınırı $2 (9/11)^8 = 0.402$ olur.

| yöntem | $\max_{[1, 100]} \lvert p_8 \rvert$ |
| --- | --- |
| $1/L$ adım uzunluklu gradyan inişi | $0.923$ |
| sabit momentum, @alg:nest-agd-strong | $0.775$ |
| @thm:nest-heavy-ball-quadratic içindeki ağır top yöntemi | $3.12$ |
| $c_8$ Chebyshev polinomu | $0.386$ |

Ağır top yönteminin $9/11$ çarpanı doğrudur ama başlangıcı kötüdür. $\lambda = L$ noktasında bloğunun çift katlı özdeğeri $-9/11$'dir ve indirgeme bağıntısı $p_k(L) = (1 + 20k/11)(-9/11)^k$ verir; bu değer $k = 8$ için $3.12$'dir. $k$ çarpanı bir Jordan bloğundan gelir, bu yüzden spektral yarıçap (@thm:man-gelfand) hızı yalnızca limitte verir.

### Chebyshev yinelemesi ve momentum

$c_k$ polinomları $T_k$'nin üç terimli indirgeme bağıntısını sağlar ve C3 bunu [[chebyshev-semi-iteration|Chebyshev yinelemesine]] (@def:cit-chebyshev-iteration) çevirir. $\gamma = 2/(\mu + L)$ ve $r_k = -\nabla f(x_k)$ ile bu yinelemenin adımı şudur:
$$ x_{k+1} = x_k - \omega_{k+1} \gamma \, \nabla f(x_k) + (\omega_{k+1} - 1)(x_k - x_{k-1}) , $$ {#eq:nest-chebyshev-step}
bu da $k$ ile değişen $\alpha_k = \omega_{k+1} \gamma$ ve $\beta_k = \omega_{k+1} - 1$ değerleriyle bir @eq:nest-heavy-ball ağır top adımıdır. $\omega_{k+1} = 1/\bigl( 1 - \omega_k/(4\sigma^2) \bigr)$ ağırlıkları $\omega_1 = 1$ ve $\omega_2 = 1/\bigl( 1 - 1/(2\sigma^2) \bigr)$ ile başlar ve $\omega_2$'den itibaren azalarak bu dönüşümün $\omega_\infty = 2(\kappa + 1)/(\sqrt\kappa + 1)^2$ sabit noktasına yakınsar. Limitte şunlar elde edilir:
$$ \beta_\infty = \omega_\infty - 1 = \Bigl( \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} \Bigr)^2 , \qquad \alpha_\infty = \omega_\infty \gamma = \frac{4}{(\sqrt L + \sqrt\mu)^2} , $$
bunlar @thm:nest-heavy-ball-quadratic içindeki parametrelerdir. Yani Polyak'ın ağır top yöntemi, katsayıları limit değerlerinde dondurulmuş Chebyshev yinelemesidir. Tablonun gösterdiği gibi, dondurmak en iyi başlangıcı kaybettirir.

Her iki yöntem de $\mu$ ve $L$ değerlerini gerektirir ve polinom bakışı yalnızca kuadratik fonksiyonlar için geçerlidir. Nesterov yöntemi hızını her $L$-pürüzsüz, $\mu$-kuvvetli dışbükey fonksiyon için korur. Bunun bedelini üsteki bir sabitle öder; fark için garanti ettiği çarpan $1 - 1/\sqrt\kappa$'dır, oysa @eq:nest-poly-bound içindeki $c_k$ için bu yaklaşık $1 - 4/\sqrt\kappa$'dır.

### Eşlenik gradyanlar

A2'deki [[conjugate-gradient|eşlenik gradyan yöntemi]], aralık için değil eldeki matris için en iyi polinomu seçer. @thm:nla-cg-optimal gereğince $x_k$, Krylov uzayı üzerinde $\lVert x - x^* \rVert_A$ değerini minimize eder. Dolayısıyla en az $c_k$ kadar iyi sonuç verir ve bu da @eq:itm-cg-bound sınırını verir.

- Eşlenik gradyanlar, $\mu$ ve $L$ değerlerini bilmeden Chebyshev hızına ulaşır.
- Özdeğerler kümeler oluşturduğunda daha hızlıdırlar. $m$ farklı özdeğer varsa, kökleri bu özdeğerler olan polinom $e_m = 0$ verir. @eq:gdes-valley üzerinde yöntem her başlangıçtan $2$ adımda biter, sabit momentum ise $(1, 1)$ noktasından $84$ adım alır (`TestCounts` bu $84$ değerini kontrol eder).
- Yalnızca kuadratik fonksiyonlarda işe yararlar, çünkü ispat bütün gradyanların aynı matris altındaki görüntüler olduğunu kullanır. Doğrusal olmayan çeşitleri optimalliği kaybeder [@nocedal2006, Bölüm 5].

::: check chk:nest-link-cg
$\mu = 1$ ve $L = 4$ olsun. @eq:nest-chebyshev ile verilen $c_2$ polinomunu yazın ve $[1, 4]$ üzerindeki maksimumunu bulun. Bunu @eq:nest-chebyshev-bound sınırıyla ve $2/(\mu + L)$ adım uzunluklu iki gradyan adımıyla karşılaştırın. Sonra, iki gradyan adımının polinomu $c_2$ olacak şekilde $h_0$ ve $h_1$ adımlarını bulun.
:::
