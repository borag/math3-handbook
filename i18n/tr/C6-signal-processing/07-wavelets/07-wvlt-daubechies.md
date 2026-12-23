---
title: "Daubechies'in filtreleri"
source: content/C6-signal-processing/07-wavelets/07-wvlt-daubechies.md
source_hash: "47a76727"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi filtreler $p$ tane sıfır olan momenti olan bir dalgacık verir? @prop:wvlt-strang-fix gereğince $\big( \frac{1 + e^{-i\omega}}{2} \big)^p$ çarpanı $m_0$'ı bölmelidir. Gerisi tek bir polinom üzerine bir sorudur. Ingrid Daubechies onu 1988'de cevapladı.

::: theorem thm:wvlt-daubechies (Daubechies) {lean="none: Daubechies's theorem needs the Bezout identity for the polynomials of the filter, spectral factorization and the infinite product of Cohen, which Mathlib does not have"}
$p \ge 1$ olsun.

1. $h$, sonlu sayıda katsayısı olan ve toplamı $\sqrt2$ olan gerçek bir eşlenik ayna filtresi olsun ve $m_0$'ın $\pi$'de mertebesi en az $p$ olan bir sıfırı olsun. $h[N_1]$ ve $h[N_2]$ sıfırdan farklı ilk ve son katsayıysa $N_2 - N_1 + 1 \ge 2p$'dir.
2. Tam $2p$ katsayısı, yani $h[0], \dots, h[2p - 1]$ olan böyle bir filtre vardır. Bu filtre @thm:wvlt-cohen teoreminin koşullarını sağlar. $\varphi$ ve $\psi$ fonksiyonları, uzunluğu $2p - 1$ olan aralıklar üzerinde yaşar, $\psi$ dalgacığının $p$ tane sıfır olan momenti vardır ve $\psi_{j, k}$'ler $L^2(\mathbb{R})$'nin bir ortonormal tabanıdır.
:::

::: proof
*Adım 1: tek bir polinom.* $h$, 1. maddedeki gibi olsun. O zaman $m_0(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^p r(\omega)$'dır; burada $r$, katsayıları gerçek olan ve $N_2 - N_1 - p + 1$ katsayısı bulunan bir trigonometrik polinomdur. $r(-\omega) = \overline{r(\omega)}$ olduğundan $|r|^2$ çift fonksiyondur. Demek ki $\cos \omega$'nın, derecesi $N_2 - N_1 - p$ olan bir polinomudur, çünkü $r$'nin ilk ve son katsayısının çarpımı $0$ değildir. Şunları alın:
$$ y = \sin^2 \tfrac\omega2 = \tfrac12 (1 - \cos \omega) , \qquad \Big| \frac{1 + e^{-i\omega}}{2} \Big|^2 = \cos^2 \tfrac\omega2 = 1 - y , \qquad |r(\omega)|^2 = B(y) , $$ {#eq:wvlt-y}
burada $B$, derecesi $N_2 - N_1 - p$ olan gerçek bir polinomdur. $\omega$, $\pi$ kadar arttığında $y$, $1 - y$'ye değişir. Demek ki @eq:wvlt-cmf şu olur:
$$ (1 - y)^p B(y) + y^p B(1 - y) = 1 . $$ {#eq:wvlt-bezout}
Bu, $0 \le y \le 1$ için, dolayısıyla her $y$ için geçerlidir.

*Adım 2: en küçük çözüm.* $B$, @eq:wvlt-bezout denklemini sağlayan herhangi bir polinom olsun. İkinci terim $y^p$ ile başlar, dolayısıyla $B(y)$'nin ve $(1 - y)^{-p} = \sum_k \binom{p - 1 + k}{k} y^k$'nin $0$'daki Taylor serileri $y^{p - 1}$ kuvvetine kadar aynıdır. Demek ki
$$ B(y) = B_p(y) + y^p R(y) , \qquad B_p(y) = \sum_{k=0}^{p - 1} \binom{p - 1 + k}{k} \, y^k , $$ {#eq:wvlt-smallest}
burada $R$ bir polinomdur. $B$'deki $y^{p - 1}$'in katsayısı $\binom{2p - 2}{p - 1} \ne 0$'dır. Demek ki $B$'nin derecesi en az $p - 1$'dir ve bu, $N_2 - N_1 \ge 2p - 1$ verir. Bu, 1. maddedir.

*Adım 3: $B_p$ bir çözümdür.* $(1 - y)^p$ ve $y^p$ polinomlarının ortak çarpanı yoktur. Bézout özdeşliği (@prop:minp-bezout) gereğince $(1 - y)^p U(y) + y^p V(y) = 1$ olan $U$ ve $V$ polinomları vardır. $U$'yu $y^p$'ye kalanlı böler ve $(1 - y)^p$'nin katını $V$'ye ekleriz. Demek ki $U$'yu derecesi $p$'den küçük alabiliriz ve o zaman $V$'nin derecesi de $p$'den küçüktür. Bu çift biriciktir: iki çift için $y^p$ iki $U$'nun farkını böler, dolayısıyla bu fark $0$'dır. $y$ ile $1 - y$'nin yerini değiştirin. $V(1 - y)$, $U(1 - y)$ çifti aynı denklemi çözer, dolayısıyla $V(y) = U(1 - y)$'dir. Demek ki $U$, @eq:wvlt-bezout denklemini çözer. Derecesi $p$'den küçüktür ve Adım 2, $U = B_p$ verir.

*Adım 4: karekök.* $B_p$'nin bütün katsayıları pozitiftir, dolayısıyla $0 \le y \le 1$ için $B_p(y) \ge 1$'dir. Demek ki $B_p\big( \sin^2 \frac\omega2 \big)$, derecesi $p - 1$ olan pozitif bir trigonometrik polinomdur. Fejér ve Riesz teoremi (@thm:ztrf-fejer-riesz) gereğince bu, $r(\omega) = \sum_{n=0}^{p - 1} r_n e^{-in\omega}$ ile $|r(\omega)|^2$'dir. Sıfırları birim diskte olan çarpan bir sabit dışında biriciktir, dolayısıyla katsayıları gerçek olan bir güç spektrumu için $r_n$'leri gerçek alabiliriz. $B_p(0) = 1$ olduğundan işareti de $r(0) = 1$ olacak biçimde seçebiliriz. Şunları alın:
$$ m_0(\omega) = \Big( \frac{1 + e^{-i\omega}}{2} \Big)^p r(\omega) , \qquad h[n] = \sqrt2 \cdot (\text{şunun katsayısı: } e^{-in\omega} \text{, şunun içinde: } m_0) . $$ {#eq:wvlt-factor}
Bu, $e^{-i\omega}$'nın $2p - 1$ dereceli bir polinomudur, dolayısıyla $h$'nin katsayıları $h[0], \dots, h[2p - 1]$'dir ve önce ya da sonra başka katsayı yoktur. Adım 3 gereğince @eq:wvlt-cmf eşitliğini sağlar ve toplamı $\sqrt2 \, m_0(0) = \sqrt2$'dir. $[-\pi, \pi]$ içinde $m_0$'ın yalnızca $\pm\pi$ sıfırları vardır, çünkü $|r|^2 \ge 1$'dir. Demek ki @thm:wvlt-cohen uygulanır ve @thm:wvlt-mallat-meyer tabanı verir. @prop:wvlt-strang-fix sıfır olan momentleri verir.
:::

Bunlara **Daubechies dalgacıkları** (Daubechies wavelets) denir. $p = 1$ için $B_1 = 1$'dir ve yine Haar'ı elde ederiz. 1\. madde gereğince, daha az katsayısı olan hiçbir gerçek filtrenin bu kadar çok sıfır olan momenti yoktur.

::: example ex:wvlt-daubechies-four (Dört katsayılı filtre)
$p = 2$ için $B_2(y) = 1 + 2y = 2 - \cos \omega$'dır. $|r|^2 = \alpha^2 + \beta^2 + 2\alpha\beta \cos \omega$ ve $r(0) = 1$ olan $r(\omega) = \alpha + \beta e^{-i\omega}$ arıyoruz. Demek ki
$$ \alpha^2 + \beta^2 = 2 , \quad 2\alpha\beta = -1 , \quad \alpha + \beta = 1 , \qquad \text{dolayısıyla} \quad \alpha = \frac{1 + \sqrt3}{2} , \quad \beta = \frac{1 - \sqrt3}{2} . $$ {#eq:wvlt-r-four}
$\big( \frac{1 + e^{-i\omega}}{2} \big)^2 = \frac14 (1 + 2 e^{-i\omega} + e^{-2i\omega})$ ile çarpımın katsayıları $\frac14 (\alpha, \, 2\alpha + \beta, \, \alpha + 2\beta, \, \beta)$'dır. $\sqrt2$ ile çarpılınca @eq:wvlt-four katsayıları olurlar. $\alpha$ ile $\beta$'nın yerini değiştirirsek aynı filtreyi ters sırada elde ederiz.
:::

Daha büyük $p$ için $B_p$'nin sıfırlarını bir bilgisayar bulmalıdır. $p = 3$ ve $p = 4$ için katsayılar şunlardır:
$$ \begin{aligned} h &= (0.332671, \ 0.806892, \ 0.459878, \ -0.135011, \ -0.085441, \ 0.035226) , \\ h &= (0.230378, \ 0.714847, \ 0.630881, \ -0.027984, \ -0.187035, \ 0.030841, \ 0.032883, \ -0.010597) . \end{aligned} $$ {#eq:wvlt-longer}
Her sıfır grubundan çemberin içindekileri ya da dışındakileri alabiliriz, dolayısıyla $2p$ katsayılı birkaç filtre vardır. Alışılmış seçim, bütün sıfırların birim diskin içinde olmasıdır. @prop:ztrf-energy-delay gereğince bu, ilk katsayılara en çok enerjiyi koyar. @fig:wvlt-daubechies fonksiyonları gösterir.

::: figure fig:wvlt-daubechies {fig=c6-wvlt-daubechies width=0.95}
$p = 2, 3, 4$ için $\varphi$ ölçekleme fonksiyonları (üstte) ve $\psi$ dalgacıkları (altta). $3$, $5$ ve $7$ uzunluğundaki aralıklar üzerinde yaşarlar. $p$ ile birlikte fonksiyonlar uzar ve daha pürüzsüz olur.
:::

## Pürüzsüzlük

@fig:wvlt-daubechies içindeki fonksiyonlar süreklidir, ama $p = 2$ için olanların her ölçekte köşeleri vardır. $p = 2$ için $\varphi$ ve $\psi$ fonksiyonları
$$ 2 - \log_2 (1 + \sqrt3) = 0.5500 , $$ {#eq:wvlt-holder}
mertebesinden Hölder'dir ve daha yüksek hiçbir mertebeden değildir. İki $\frac{1 + e^{-i\omega}}{2}$ çarpanı pürüzsüzlük verir, geriye kalan $r$ ise bunun bir parçasını götürür. Büyük $p$ için pürüzsüzlük mertebesi $0.2075 \, p$ gibi büyür. İki sonucu da ispatsız ifade ediyoruz [@daubechies1992, Bölüm 7].

Demek ki bir bedel vardır. Her yeni sıfır olan moment iki katsayıya daha mal olur ve fonksiyonlar uzar, dolayısıyla daha çoğu bir sıçramayla karşılaşır. Büyük $p$ için karşılığında yalnızca yaklaşık beşte bir türev verir. Uygulamada $4$ ile $20$ arasında katsayısı olan filtreler kullanılır. Uzun filtreler pürüzsüz sinyallere, kısa olanlar birçok sıçraması olan sinyallere uygundur.

::: check chk:wvlt-daubechies
1. $B_3(y)$'yi bulun ve $p = 3$ için @eq:wvlt-bezout eşitliğini $y = \frac12$'de kontrol edin.
2. $5$ tane sıfır olan moment için gerçek bir filtrenin en az kaç katsayısı olmalıdır ve $\psi$'nin desteği ne kadar uzundur?
3. @ex:wvlt-stretched örneğindeki filtre neden @thm:wvlt-daubechies teoreminin 2. maddesiyle çelişmez?
:::
