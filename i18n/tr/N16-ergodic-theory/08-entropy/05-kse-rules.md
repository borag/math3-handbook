---
title: "Kurallar ve örnekler"
source: content/N16-ergodic-theory/08-entropy/05-kse-rules.md
source_hash: "b3699abc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuvvetler, tersler, çarpımlar ve genişlemeler aldığımızda entropi kurallarla bulunur.

::: proposition prop:kse-rules (Bir sistemin entropisi için kurallar)
1. $k \ge 1$ için $h_\mu(T^k) = k \, h_\mu(T)$'dir.
2. $T$ tersinirse $h_\mu(T^{-1}) = h_\mu(T)$'dir.
3. $h_{\mu \times \nu}(T \times S) = h_\mu(T) + h_\nu(S)$'dir.
4. Standart bir sistemin [[natural-extension|doğal genişlemesinin]] entropisi sisteminkiyle aynıdır.
:::

::: proof
*Madde 1.* $\xi$ sonlu bir bölüntü ve $\zeta = \xi_0^{k-1}$ olsun. $j < n$ olan $T^{-kj}\zeta$'ların ortak incelmesi $\xi_0^{kn-1}$'dir, dolayısıyla $h_\mu(T^k, \zeta) = \lim_n \frac1n H(\xi_0^{kn-1}) = k \, h_\mu(T, \xi)$'dir. Buna göre $h_\mu(T^k) \ge k \, h_\mu(T)$'dir. $\zeta$, $\xi$'yi incelttiğinden $h_\mu(T^k, \xi) \le h_\mu(T^k, \zeta) = k \, h_\mu(T, \xi)$ de geçerlidir. Bu, öbür eşitsizliği verir.

*Madde 2.* $\xi, T\xi, \dots, T^{n-1}\xi$'nin ortak incelmesi $T^{n-1}(\xi_0^{n-1})$'dir ve $T^{n-1}$ ölçüyü korur.

*Madde 3.* $X$'in sonlu $\xi$ ve $Y$'nin sonlu $\eta$ bölüntüleri için $\xi \times \eta$, hücreleri $A \times B$ kümeleri olan bölüntü olsun. $n$ adımın ortak incelmesi $\xi_0^{n-1} \times \eta_0^{n-1}$'dir. Bu, entropileri $H(\xi_0^{n-1})$ ve $H(\eta_0^{n-1})$ olan bağımsız iki bölüntünün ortak incelmesidir. Demek ki
$$ h(T \times S, \xi \times \eta) = h_\mu(T, \xi) + h_\nu(S, \eta) , $$ {#eq:kse-product}
ve bu bölüntüler üzerinden supremum, sonlu olsun ya da olmasın, $h_\mu(T) + h_\nu(S)$'dir. Bunların yettiğini gösteriyoruz. $\zeta$, $X \times Y$'nin sonlu bir bölüntüsü olsun. Üretilen bir σ-cebirin bir kümesi, sayılabilir sayıda üretecin ürettiği σ-cebire aittir, çünkü bu özellikteki kümeler bir σ-cebir oluşturur. Demek ki $\zeta$'nın hücreleri, dikdörtgenlerin ürettiği σ-cebire ait olacak biçimde $A_i \times B_i$, $i = 1, 2, \dots$ dikdörtgenleri vardır. $\xi_n$, $A_1, \dots, A_n$'nin ürettiği sonlu bölüntü, $\eta_n$ de $B_1, \dots, B_n$'ninki olsun. @thm:kse-entropy-rules gereğince $H(\zeta \mid \xi_n \times \eta_n) \to 0$'dır. @prop:kse-rate önermesinin 3. maddesi $h(T \times S, \zeta) \le h_\mu(T) + h_\nu(S)$ verir.

*Madde 4.* $\varphi : \widehat{X} \to X$ çarpan dönüşümü olsun. @prop:kse-invariant gereğince $\widehat{T}$'nin entropisi en az $T$'ninki kadardır. Standart bir uzayın Borel kümeleri sayılabilir sayıda kümeyle üretilir, dolayısıyla $X$'in, $\mathcal{B}$'yi üreten ve $\eta_{n+1}$'in $\eta_n$'yi incelttiği sonlu $\eta_1, \eta_2, \dots$ bölüntüleri vardır. $\zeta_n$, $0 \le j \le n$ olan $\widehat{T}^j \varphi^{-1} \eta_n$'lerin ortak incelmesi olsun. O zaman $\zeta_{n+1}$, $\zeta_n$'yi inceltir ve @thm:mps-natural-extension teoreminin 3. maddesi gereğince bu bölüntüler $\widehat{X}$'in Borel kümelerini üretir. $\zeta_n = \widehat{T}^n \varphi^{-1}\big( (\eta_n)_0^n \big)$ olduğundan
$$ h(\widehat{T}, \zeta_n) = h\big( \widehat{T}, \varphi^{-1} ((\eta_n)_0^n) \big) = h_\mu\big( T, (\eta_n)_0^n \big) = h_\mu(T, \eta_n) \le h_\mu(T) . $$
@thm:kse-kolmogorov-sinai teoreminin 3. maddesi gereğince sol taraf $h(\widehat{T})$'ye yakınsar.
:::

Madde 3 gereğince bir dönmeyle çarpımın entropisi aynıdır. Demek ki entropi, bir sistemin içindeki bir dönmeyi göstermez.

## Simidin otomorfizmaları

Kedi dönüşümü için iyi bir üreteç bulmak kolay değildir. Sonraki ispat hiçbir üreteç gerektirmez. Küçük bir kutunun nasıl uzatıldığını ölçer.

::: proposition prop:kse-cat (İki boyutlu simidin hiperbolik otomorfizmaları)
$A$, $\det A = \pm 1$ olan ve mutlak değeri $1$ olan özdeğeri bulunmayan $2 \times 2$ bir tam sayı matrisi olsun. $\lambda$, onun $\lvert \lambda \rvert > 1$ olan özdeğeri olsun. O zaman $\mathbb{T}^2$'nin $T_A$ otomorfizmasının entropisi $h_m(T_A) = \log \lvert \lambda \rvert$'dir.
:::

::: proof
$\lambda$ ve $\pm \lambda^{-1}$ özdeğerleri gerçektir, çünkü çarpımları $\pm 1$ olan karmaşık eşlenik iki özdeğerin mutlak değeri $1$'dir. $u, s$ bunların birim özvektörleri olsun. $v = au + bs$ ve $\lVert v \rVert = \max(\lvert a \rvert, \lvert b \rvert)$ yazın. O zaman $A$, $\lvert a \rvert$'yı $\lvert \lambda \rvert$ ile, $\lvert b \rvert$'yi $\lvert \lambda \rvert^{-1}$ ile çarpar. $L = \lvert \lambda \rvert$ yazarız. $N = 2^i$ için $\xi_N$, $\mathbb{T}^2$'nin $N^2$ kareye bölüntüsü olsun. Bu bölüntüler birbirini inceltir ve Borel kümelerini üretir.

*Alt sınır.* $\delta > 0$'ı o kadar küçük seçin ki $\lVert v \rVert \le (L + 1) \delta$ olan biricik tam sayı vektörü $0$ olsun. $N$'yi o kadar büyük seçin ki aynı karedeki iki noktanın farkı $\lVert v \rVert \le \delta$ olan bir vektör olsun. $\xi = \xi_N$ olmak üzere $x$ ve $y$, $\xi_0^{n-1}$'in aynı hücresinde olsun. $0 \le j < n$ için $v_j$, $\lVert v_j \rVert \le \delta$ olan ve simit üzerinde $T_A^j y = T_A^j x + v_j$ eşitliğini sağlayan bir vektör olsun. $A v_j - v_{j+1}$ vektörü bir tam sayı vektörüdür ve $\lVert A v_j - v_{j+1} \rVert \le (L + 1) \delta$'dır. Demek ki $v_{j+1} = A v_j$ ve $v_{n-1} = A^{n-1} v_0$'dır. $v_0$'ın birinci koordinatı $a$, $L^{n-1} \lvert a \rvert \le \delta$ eşitsizliğini sağlar. Demek ki $y - x$, kenarları $2 \delta L^{-(n-1)}$ ve $2 \delta$ olan bir paralelkenarın içindedir ve
$$ m\big( \xi_0^{n-1}(x) \big) \le 4 \delta^2 L^{-(n-1)} \qquad \text{şunların her biri için: } x . $$ {#eq:kse-cat-cell}
$-\log$ alıp integralleyin: $H(\xi_0^{n-1}) \ge (n - 1) \log L - \log(4 \delta^2)$. Buna göre $h_m(T_A) \ge \log L$'dir.

*Üst sınır.* $N \ge 2$'yi ve $\xi = \xi_N$'yi sabit tutun. Simidin, farkları $\lVert v \rVert \le \delta$ koşulunu sağlayan noktalarından oluşan her küme $\xi_N$'nin en çok $4$ karesiyle kesişecek biçimde bir $\delta > 0$ seçin. $n \ge 1$ için $[0, 1)^2$ birim karesini, $u$ yönündeki kenarı $\delta L^{-n}$, $s$ yönündeki kenarı $\delta$ olan paralelkenarlardan oluşan bir ızgarayla örtün. $C$, $n$'den bağımsız olmak üzere, bunlardan en çok $C L^n$ tane gerekir. Bunlar birim kareyi, $\mathbb{T}^2$'nin bir $\zeta_n$ bölüntüsünün hücrelerine ayırır. $0 \le j < n$ için $\zeta_n$'nin bir hücresinin $T_A^j$ altındaki görüntüsü, kenarları $\delta L^{j-n}$ ve $\delta L^{-j}$ olan bir paralelkenarın içindedir. İkisi de en çok $\delta$'dır. Demek ki görüntü en çok $4$ kareyle ve $\zeta_n$'nin bir hücresi $T_A^{-j}\xi$'nin en çok $4$ hücresiyle kesişir. Bu şunu verir:
$$ H(\xi_0^{n-1}) \le H(\zeta_n) + \sum_{j=0}^{n-1} H(T_A^{-j}\xi \mid \zeta_n) \le \log C + n \log L + n \log 4 . $$ {#eq:kse-cat-upper}
Demek ki her $N$ için $h_m(T_A, \xi_N) \le \log L + \log 4$'tür ve @thm:kse-kolmogorov-sinai teoreminin 3. maddesi gereğince $h_m(T_A) \le \log L + \log 4$'tür.

$\log 4$ sabiti kuvvetlerle yok olur. $A^k$ matrisi, $\lambda^k$ özdeğeriyle varsayımları sağlar. Demek ki $k \, h_m(T_A) = h_m(T_A^k) \le k \log L + \log 4$'tür. $k$'ye bölün ve $k \to \infty$ alın.
:::

::: example ex:kse-cat (Kedi dönüşümü)
Satırları $(2, 1)$ ve $(1, 1)$ olan matris için $\lambda = \frac{3 + \sqrt 5}{2}$'dir. Demek ki kedi dönüşümünün entropisi $\log \frac{3 + \sqrt 5}{2} = 0.9624$'tür. Satırları $(3, 1)$ ve $(2, 1)$ olan matrisin izi $4$'tür ve $\lambda = 2 + \sqrt 3$'tür, dolayısıyla entropisi $1.3170$'tir. İki otomorfizmanın da sayılabilir Lebesgue spektrumu vardır (@thm:kpm-lebesgue) ve bunlar izomorf değildir.
:::

## İndüklenmiş dönüşümler

Ölçüsü pozitif olan bir $A$ kümesi için $T_A$, [[induced-transformation|indüklenmiş dönüşümdür]]: $\mu_A = \mu(\cdot \cap A) / \mu(A)$ ölçüsüyle $A$'ya ilk dönüş. Kac teoremi gereğince $T_A$'nın bir adımı ortalama olarak $T$'nin $1/\mu(A)$ adımını alır. Demek ki bilginin $1/\mu(A)$ katını taşımalıdır. Ergodik tersinir bir sistem için bu doğrudur:
$$ h_{\mu_A}(T_A) = \frac{h_\mu(T)}{\mu(A)} . $$ {#eq:kse-abramov}
Bu, Abramov formülüdür [@abramov1959]. @exr:kse-abramov onu standart uzaylar için ispatlar.

::: check chk:kse-rules
1. Kedi dönüşümünün karesinin, tersinin ve bir dönmeyle çarpımının entropisini hesaplayın.
2. Satırları $(1, 1)$ ve $(1, 0)$ olan matrisin determinantı $-1$'dir. Otomorfizmasının entropisi nedir? Bunun kedi dönüşümüyle ilişkisi nedir?
3. @prop:kse-cat önermesindeki alt sınırın ispatı, özdeğerleri $1$ ve $1$ olan bir matris için neden bozulur?
:::
