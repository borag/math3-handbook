---
title: "Varyasyon ilkesi"
source: content/N16-ergodic-theory/08-entropy/09-kse-variational.md
source_hash: "8fad2736"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ kompakt bir metrik uzay ve $T : X \to X$ sürekli olsun. O zaman $T$'nin iki tür entropisi vardır. @def:chao-entropy tanımındaki $h(T)$ [[topological-entropy|topolojik entropisi]] yörüngeleri sayar ve ölçü gerektirmez. Her $\mu \in M(X, T)$ için $h_\mu(T)$ sayısı vardır. Bu, $h(T)$'den çok daha küçük olabilir, çünkü bir ölçü yörüngelerin çoğunu göz ardı edebilir.

$s(n, \varepsilon)$'un, bir $(n, \varepsilon)$-ayrılmış $E$ kümesinin en büyük eleman sayısı olduğunu hatırlayın: $E$'nin herhangi iki $x \neq y$ noktası için $d(T^j x, T^j y) \ge \varepsilon$ olan bir $j < n$ vardır. $n \to \infty$ için $\frac1n \log s(n, \varepsilon)$'un üst limiti, $\varepsilon \to 0$ iken artarak $h(T)$'ye yakınsar.

::: theorem thm:kse-variational (Varyasyon ilkesi)
$T : X \to X$, kompakt bir metrik uzayın sürekli bir dönüşümü olsun. O zaman
$$ h(T) = \sup \{ h_\mu(T) : \mu \in M(X, T) \} . $$ {#eq:kse-variational}
Buna **entropi için varyasyon ilkesi** (variational principle for entropy) denir.
:::

::: proof
*Hiçbir ölçünün entropisi $h(T)$'den büyük değildir.* $\mu \in M(X, T)$ ve $\xi = \{ A_1, \dots, A_k \}$, Borel kümelerine sonlu bir bölüntü olsun. @thm:rmk-regular gereğince, $K_0 = X \setminus (K_1 \cup \dots \cup K_k)$ için $\mu(K_0) \log k \le 1$ olacak biçimde kompakt $K_i \subseteq A_i$ kümeleri vardır. $\eta = \{ K_0, K_1, \dots, K_k \}$ olsun. $i \ge 1$ olan $K_i$ hücresi $A_i$'nin içindedir, dolayısıyla $H(\xi \mid \eta)$'ya yalnızca $K_0$ katkı yapar. @thm:kse-entropy-rules teoreminin 1. maddesi gereğince bu entropi en çok $\mu(K_0) \log k \le 1$'dir.

$1 \le i \le k$ olan $U_i = K_0 \cup K_i$ kümeleri açıktır, çünkü tümleyenleri sonlu sayıda kompakt kümenin birleşimidir. Bunlar $X$'i örter. $\varepsilon$, bu örtünün bir Lebesgue sayısı olsun (@thm:cpt-lebesgue-number): yarıçapı $\varepsilon$ olan her açık yuvar $U_i$'lerden birinin içindedir, dolayısıyla $\eta$'nın en çok iki hücresiyle kesişir. $E$, eleman sayısı $s(n, \varepsilon)$ olan bir $(n, \varepsilon)$-ayrılmış küme olsun. $E$ daha büyük yapılamadığından her $x$ için, bütün $j < n$'lerde $d(T^j x, T^j y) < \varepsilon$ olan bir $y \in E$ vardır. Sabit tutulan bir $y$ için bu $x$ noktaları $\eta_0^{n-1}$'in en çok $2^n$ hücresindedir. Demek ki $\eta_0^{n-1}$'in boş olmayan en çok $2^n s(n, \varepsilon)$ hücresi vardır ve
$$ h_\mu(T, \xi) \le h_\mu(T, \eta) + 1 \le \log 2 + h(T) + 1 . $$ {#eq:kse-goodwyn}
Buna göre her $T$ dönüşümü ve her $\mu \in M(X, T)$ için $h_\mu(T) \le h(T) + \log 2 + 1$'dir. Bunu $T^m$ için kullanın. $T^m$ için $(n, \varepsilon)$-ayrılmış bir küme $T$ için $(mn, \varepsilon)$-ayrılmıştır, dolayısıyla $h(T^m) \le m \, h(T)$'dir. @prop:kse-rules önermesinin 1. maddesiyle $m \, h_\mu(T) = h_\mu(T^m) \le m \, h(T) + \log 2 + 1$ olur. $m$'ye bölün ve $m \to \infty$ alın.

*Bazı ölçüler $h(T)$'ye yaklaşır.* $\varepsilon > 0$ olsun. $h_\mu(T) \ge \limsup_n \frac1n \log s(n, \varepsilon)$ olan bir $\mu \in M(X, T)$ buluyoruz ve bu yeterlidir. $E_n$, eleman sayısı $s(n, \varepsilon)$ olan bir $(n, \varepsilon)$-ayrılmış küme olsun. $\nu_n$, $E_n$'nin her noktasına aynı kütleyi versin ve şöyle olsun:
$$ \mu_n = \frac1n \sum_{i=0}^{n-1} T^i_* \nu_n . $$ {#eq:kse-misiurewicz-measure}
$n_1 < n_2 < \dots$ tam sayılarını, $\frac1n \log s(n, \varepsilon)$ onlar boyunca üst limitine yakınsayacak ve $\mu_{n_l}$ bir $\mu$ olasılığına zayıf yakınsayacak biçimde seçin. @thm:wconv-prokhorov gereğince bu olanaklıdır. $f \in C(X)$ için $f \circ T$'nin ve $f$'nin $\mu_n$'ye göre integrallerinin farkı en çok $\frac2n \lVert f \rVert_\infty$'dur. Demek ki $\mu$ değişmezdir (@prop:uqe-integrals).

Sonra, çapı $\varepsilon$'dan küçük ve sınırları $\mu$ için sıfır kümesi olan kümelere sonlu bir $\xi$ bölüntüsüne ihtiyacımız var. Bir $x$ noktası için, yarıçapı $t$ olan yuvarın sınırı $\{ d(x, \cdot) = t \}$ küresinin içindedir. Bu küreler ayrıktır, dolayısıyla yalnızca sayılabilir sayıda kürenin ölçüsü pozitiftir. Her $x$ için, küresinin ölçüsü $0$ olan bir $t < \frac\varepsilon2$ yarıçapı seçin. Bu yuvarlardan sonlu tanesi $X$'i örter ve her birinden öncekileri çıkararak onları ayrık yaparız. $\xi$'nin $k$ hücresi olsun.

$\xi_0^{n-1}$'in bir hücresindeki iki noktanın uzaklığı bütün $j < n$ anlarında $\varepsilon$'dan küçüktür. Demek ki bir hücre $E_n$'nin en çok bir noktasını içerir ve $H_{\nu_n}(\xi_0^{n-1}) = \log s(n, \varepsilon)$'dur. İndis, entropiyi hangi ölçü için aldığımızı söyler.

$q \ge 1$'i sabit tutun ve $n > q$ olsun. $0 \le i < q$ olan her $i$ için $0, \dots, n - 1$ anlarını, $i, i + q, i + 2q, \dots$'da başlayan ve $[0, n)$ içinde kalan, $q$ uzunluğundaki bloklarla örtün. En çok $2q$ an geriye kalır ve bunların her biri en çok $\log k$ ekler. @eq:kse-subadditive gereğince
$$ \log s(n, \varepsilon) = H_{\nu_n}(\xi_0^{n-1}) \le \sum_{r} H_{\nu_n}\big( T^{-(i + rq)} \xi_0^{q-1} \big) + 2q \log k , $$
burada toplam bloklar üzerindendir (@fig:kse-tiling). $T^{-p}\xi_0^{q-1}$'in $\nu_n$ için entropisi, $\xi_0^{q-1}$'in $T^p_* \nu_n$ için entropisidir. Bu eşitsizlikleri $i = 0, \dots, q - 1$ için toplayın. Her $p \le n - q$ anı tek bir bloğun başlangıcıdır. Demek ki
$$ q \log s(n, \varepsilon) \le \sum_{p=0}^{n-1} H_{T^p_* \nu_n}(\xi_0^{q-1}) + 2q^2 \log k \le n \, H_{\mu_n}(\xi_0^{q-1}) + 2q^2 \log k . $$ {#eq:kse-tiling}
Son adım, $\phi$ içbükey olduğu ve $\mu_n$, $T^p_* \nu_n$ ölçülerinin ortalaması olduğu için geçerlidir.

$qn$'ye bölün ve $n = n_l$ sonsuza gitsin. $\xi_0^{q-1}$'in bir hücresinin sınırı, $A \in \xi$ ve $j < q$ olan $T^{-j}(\partial A)$ kümelerinin birleşiminin içindedir. Bunlar, değişmez $\mu$ ölçüsünün sıfır kümeleridir. Demek ki @thm:wconv-portmanteau gereğince her $C$ hücresi için $\mu_{n_l}(C) \to \mu(C)$'dir ve
$$ \limsup_n \frac1n \log s(n, \varepsilon) \le \frac1q H_\mu(\xi_0^{q-1}) . $$
Şimdi $q \to \infty$ alın. Sağ taraf $h_\mu(T, \xi) \le h_\mu(T)$'ye yakınsar.
:::

::: figure fig:kse-tiling {fig=n16-kse-tiling width=0.85}
$n = 23$ için $0, \dots, n - 1$ anları ve her $i$ başlangıcı için $q = 5$ uzunluğundaki bloklar. Tek başına duran noktalar, hiçbir bloğun örtmediği anlardır. Her $p \le n - q$ anı, sıraların birindeki tek bir bloğun başlangıcıdır.
:::

::: definition def:kse-maximal-entropy (Maksimal entropili ölçü)
$h_\mu(T) = h(T)$ olan bir $\mu \in M(X, T)$ ölçüsüne **maksimal entropili ölçü** (measure of maximal entropy) denir.
:::

Supremuma ulaşılmayabilir.

::: example ex:kse-no-maximum (Maksimal entropili ölçüsü olmayan bir sistem)
$n \ge 2$ için $X_n$, $0$'lardan ve $1$'lerden oluşan ve art arda $n$ tane $1$ içermeyen dizilerin kümesi olsun; üzerinde çapı en çok $1$ olan bir metrik alın. $X$, sabit kalan bir $p$ noktasından ve her $X_n$'nin bir kopyasından oluşsun. $X_n$'nin kopyasında uzaklıkları $n$'ye bölün. Onun her noktasının $p$'ye uzaklığı $\frac1n$'dir ve $n \ne m$ için $X_n$ ile $X_m$'nin kopyalarının noktaları arasındaki uzaklık $\frac1n + \frac1m$'dir. O zaman $X$ kompakt bir metrik uzaydır ve kopyaların kaydırmaları, $T(p) = p$ olan sürekli bir $T$ dönüşümü verir.

*Topolojik entropi $\log 2$'dir.* $n, 2n, \dots, kn$ yerlerinin her birinde bir $0$, öbür yerlerde serbest semboller bulunan $kn$ uzunluğundaki kelimeleri alın. Bunlar $X_n$'nin dizilerine aittir ve sayıları $2^{k(n-1)}$'dir. Demek ki her $n$ için $h(T) \ge (1 - \frac1n) \log 2$'dir. Tersine, $\varepsilon > 0$ olsun. $\frac1n < \varepsilon$ olan kopyalar, $p$'nin çevresindeki $\varepsilon$ yarıçaplı yuvarın içinde kalır. Öbür sonlu sayıda kopyanın her birinde, her yörüngeye $k$ adım boyunca $\varepsilon$ yakınlığında olmak için, $c$, $k$'den bağımsız olmak üzere, en çok $c \, 2^k$ nokta yeter. Demek ki $h(T) \le \log 2$'dir.

*Hiçbir ölçünün entropisi bu değildir.* $\nu$ değişmez olsun. $\nu = \delta_p$ ise entropisi $0$'dır. Değilse bir $n$ için $a = \nu(X_n) > 0$'dır. $\nu_n$, $X_n$'ye kısıtlamanın $a$'ya bölünmüşü olsun. Birinci sembol, $X_n$'nin iki hücreli bir üretecini verir ve $n$ uzunluğunda en çok $2^n - 1$ kelime görülür. @prop:kse-rate gereğince $h_{\nu_n}(T) \le \frac1n \log(2^n - 1) < \log 2$'dir. @exr:kse-affine ve @thm:kse-variational gereğince $h_\nu(T) \le a h_{\nu_n}(T) + (1 - a) \log 2 < \log 2$'dir.
:::

## Sonlu tipte alt kaydırmalar

$A$, satırları $i = 1, \dots, k$ olan, $0$'lardan ve $1$'lerden oluşan indirgenemez bir matris olsun. @def:symb-sft tanımındaki $\Sigma_A$ uzayı, bütün $n$ için $A_{x_n x_{n+1}} = 1$ olan tek yönlü $x$ dizilerinden oluşur. Topolojik entropisi, $\lambda$, $A$'nın Perron değeri olmak üzere $\log \lambda$'dır (@thm:chao-sft-entropy). Hangi ölçünün entropisi budur? $A$ ve devriği için @thm:man-perron-frobenius gereğince, $Ar = \lambda r$ ve $lA = \lambda l$ olan $r > 0$ ve $l > 0$ vektörleri vardır. Bunları $\sum_i l_i r_i = 1$ olacak biçimde ölçekler ve şöyle alırız:
$$ P_{ij} = \frac{A_{ij} r_j}{\lambda r_i} , \qquad \pi_i = l_i r_i . $$ {#eq:kse-parry}
$Ar = \lambda r$ olduğu için $P$'nin satırlarının toplamı $1$'dir ve $lA = \lambda l$ olduğu için $\pi P = \pi$'dir.

::: definition def:kse-parry (Parry ölçüsü)
@eq:kse-parry içindeki $P$ ve $\pi$ için Markov kaydırmasının ölçüsüne, $\Sigma_A$'nın **Parry ölçüsü** (Parry measure) denir.
:::

::: proposition prop:kse-parry (Maksimal entropili ölçü)
$A$ indirgenemez olsun. Parry ölçüsü, $\Sigma_A$ üzerindeki kaydırmanın biricik maksimal entropili ölçüsüdür.
:::

::: proof
$\nu$, $\Sigma_A$ üzerinde değişmez bir olasılık ve $\xi$, $x_0$'a göre bölüntü olsun. $i$ ve $ij$ kelimelerinin silindirlerinin ölçüleri için $\nu(i)$ ve $\nu(ij)$ yazın. @prop:kse-rate ve zincir kuralı gereğince
$$ h_\nu(\sigma) = \lim_{n \to \infty} \big( H(\xi_0^n) - H(\xi_0^{n-1}) \big) \le H(\xi_0^1) - H(\xi) = -\sum_{i,j} \nu(ij) \log \frac{\nu(ij)}{\nu(i)} , $$ {#eq:kse-parry-one}
çünkü farklar azalır. $\nu(i) > 0$ olan her $i$ için $\frac{\nu(ij)}{\nu(i)}$ sayıları bir olasılık vektörü oluşturur ve bu vektör, $P_{ij} = 0$ olan yerde $0$'dır. Gibbs eşitsizliği (@prop:ldev-gibbs) şunu verir:
$$ -\sum_{i,j} \nu(ij) \log \frac{\nu(ij)}{\nu(i)} \le -\sum_{i,j} \nu(ij) \log P_{ij} = \log \lambda + \sum_{i,j} \nu(ij) (\log r_i - \log r_j) = \log \lambda . $$ {#eq:kse-parry-two}
Son toplam $0$'dır, çünkü $\nu(i) = \sum_j \nu(ij)$'dir ve $\nu$ değişmez olduğundan $\nu(j) = \sum_i \nu(ij)$'dir.

Şimdi $h_\nu(\sigma) = \log \lambda$ olsun. O zaman iki eşitsizlik de eşitliktir. @eq:kse-parry-two içindeki eşitlik, bütün $i, j$ için $\nu(ij) = \nu(i) P_{ij}$ verir. Demek ki $\nu(i)$'lerin vektörü $P$ için durağandır. $P$ matrisi indirgenemezdir, dolayısıyla bu vektör $\pi$'dir (@thm:man-perron-frobenius). @eq:kse-parry-one içindeki eşitlik bütün farkların eşit olduğunu söyler. $H(\xi_0^n) - H(\xi_0^{n-1})$ farkı, $x_0, \dots, x_{n-1}$ verildiğinde $x_n$'nin entropisidir ve @thm:kse-entropy-rules teoreminin 4. maddesi gereğince $x_n$'nin koşullu dağılımı yalnızca $x_{n-1}$'e bağlıdır. Demek ki $x_0 \dots x_n$ silindirinin ölçüsü $\pi_{x_0} P_{x_0 x_1} \cdots P_{x_{n-1} x_n}$'dir ve $\nu$, Parry ölçüsüdür. Parry ölçüsünün kendisi için bütün eşitsizlikler eşitliktir.
:::

::: example ex:kse-golden-shift (Altın oran kaydırması)
$A$'nın satırları $(1, 1)$ ve $(1, 0)$ olsun: art arda iki tane 1 yoktur. $\varphi = \frac{1 + \sqrt 5}{2}$ ile $\lambda = \varphi$ ve bir çarpan farkıyla $r = l = (\varphi, 1)$ elde ederiz. Demek ki $P$'nin satırları $(\frac1\varphi, \frac{1}{\varphi^2}) = (0.6180, 0.3820)$ ve $(1, 0)$'dır ve $\pi = (0.7236, 0.2764)$'tür. Entropi $\log \varphi = 0.4812$'dir. $\Sigma_A$ üzerinde değişmez bir Markov ölçüsünün satırları $(p, 1 - p)$ ve $(1, 0)$, entropisi $\frac{H(p, 1 - p)}{2 - p}$'dir. @fig:kse-variational içindeki resim bu fonksiyonu gösteriyor.
:::

::: figure fig:kse-variational {fig=n16-kse-variational width=0.75}
Altın oran kaydırması üzerindeki Markov ölçülerinin entropisi. Maksimum $p = \frac1\varphi = 0.6180$'de $\log \varphi = 0.4812$'dir ve topolojik entropiye eşittir.
:::

::: check chk:kse-variational
1. $k$ sembollü tam kaydırma için Parry ölçüsü ve entropisi nedir?
2. Çemberin $\alpha$ kadar dönmesinin topolojik entropisi $0$'dır (@prop:chao-rotation). Bu, onun değişmez ölçüleri hakkında ne söyler?
3. İspatın ikinci yarısında $\mu(\partial A) = 0$ olduğunu nerede kullanırız?
:::
