---
title: "Kodlar ve uzaklıklar"
source: content/N16-ergodic-theory/09-ornstein-theorem/04-orn-codes.md
source_hash: "4e951532"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pencereli kodlar

Sonlu $A$ ve $B$ alfabeleri ve bir $f : A^{2n+1} \to B$ fonksiyonu ile $\varphi(x)_i = f(x_{i-n}, \dots, x_{i+n})$ biçiminde olan bir $\varphi : A^{\mathbb{Z}} \to B^{\mathbb{Z}}$ dönüşümüne, penceresi $n$ olan bir **kayan blok kodu** (sliding block code) denir. Böyle bir dönüşüm süreklidir ve $\varphi \sigma = \sigma \varphi$'dir. Demek ki her $\mu$ değişmez ölçüsü için $\varphi$, $\varphi_*\mu$ görüntü ölçüsüyle $B^{\mathbb{Z}}$'ye bir çarpan dönüşümüdür.

$p$ ve $q$, $A$ ve $B$ alfabeleri üzerinde, @sec:orn-opening kısmındaki dağılımlar olsun. $\varphi$, kaydırmaları arasında, hemen her yerde bir $f$ kayan blok koduyla aynı olan bir izomorfizma olsun ve tersi de bir $g$ kayan blok koduyla aynı olsun. $g(f(x)) = x$ olan $x$'lerin kümesi kapalıdır ve ölçüsü $1$'dir. Her silindirin ölçüsü pozitiftir, dolayısıyla küme yoğundur. Demek ki her $x$ için $g(f(x)) = x$ ve aynı biçimde her $y$ için $f(g(y)) = y$'dir. Dolayısıyla $f$, $\sigma$ ile değişmeli olan birebir örten bir dönüşümdür ve $\sigma$'nın sabit noktalarını yine $\sigma$'nın sabit noktalarının üzerine götürür. Bunlar sabit metinlerdir; bir yanda $4$, öbür yanda $5$ tanedir. Bu bir çelişkidir.

Bir pencere yine de Meshalkin'in koduna yaklaşabilir. @fig:orn-code içindeki gibi, yalnızca eşin dışarıda olduğu yerde başarısız olur.

::: figure fig:orn-code {fig=n16-orn-code width=0.95}
@ex:orn-twenty örneğinin metni ve görüntüsü. İşaretler, parçanın dışından gelen bitleri gösterir.
:::

::: proposition prop:orn-window (Bir pencerenin hatası)
$\varphi$, Meshalkin'in kodu ve $\psi : A^{\mathbb{Z}} \to B^{\mathbb{Z}}$, penceresi $n \ge 1$ olan bir kayan blok kodu olsun. O zaman
$$ p^{\mathbb{Z}} \{ \varphi(x)_0 \ne \psi(x)_0 \} \ge \tfrac14 u_n , $$ {#eq:orn-window}
burada $u_n$, @eq:orn-open içindeki sayılardır. Böyle $\psi$ kodlarından biri için eşitlik vardır.
:::

::: proof
$E$, $0$ yerinde, ondan önceki $n$ yer arasında eşi olmayan bir kapama parantezinin bulunması olayı olsun. @lem:orn-open gereğince olasılığı $\frac12 u_n$'dir. $E$ üzerinde $\varphi(x)_0$'ın ilk biti, bir $i < -n$ yerindeki bittir. Tipleri sabitleyin. O zaman bu bit hilesizdir ve penceredeki bitlerden bağımsızdır. Demek ki $\psi(x)_0$ en az $\frac12$ olasılıkla yanlıştır. Eşitlik için $\psi$, pencerenin eşi gösterdiği yerde eşi, başka yerde onun yerine $0$ bitini kullansın.
:::

$n = 10, 100, 1000$ için en küçük hata $0.0615$, $0.0199$ ve $0.0063$'tür. Hatanın onda biri için pencere $100$ katı uzunlukta olmalıdır (@fig:orn-open).

::: figure fig:orn-open {fig=n16-orn-open width=0.85}
$1$'den $10^4$'e kadar olan $n$ için, bir parantezin $n$ yer içinde eşinin bulunmaması olasılığı $u_n$. İki ölçek de logaritmiktir. Noktalar $\sqrt{2/(\pi n)}$ doğrusunu izler.
:::

## Süreçler arasında bir uzaklık

İki süreç, sembolleri yerlerin yalnızca küçük bir oranında farklı olacak biçimde yan yana yürüyebiliyorsa birbirine yakındır.

::: definition def:orn-dbar (d-bar uzaklığı)
$A$ sonlu olmak üzere $\mu$ ve $\nu$, $A^{\mathbb{Z}}$ üzerindeki kaydırmanın değişmez ölçüleri olsun. $\bar d(\mu, \nu)$ ile gösterilen **d-bar uzaklığı** (d-bar distance), $A^{\mathbb{Z}} \times A^{\mathbb{Z}}$ üzerindeki, $\sigma \times \sigma$ altında değişmez olan ve iki koordinat altındaki görüntüleri $\mu$ ve $\nu$ olan $\lambda$ ölçüleri üzerinden $\lambda \{ (x, y) : x_0 \ne y_0 \}$ sayısının minimumudur.
:::

Bir minimum vardır. $\mu \times \nu$ çarpımı, $\lambda$ ölçülerinden biridir. Görüntüler üzerindeki koşullar sürekli fonksiyonların integralleri için eşitliklerdir, dolayısıyla @prop:uqe-set gereğince $\lambda$ ölçüleri kompakt bir küme oluşturur. $\{ x_0 \ne y_0 \}$ kümesi hem açık hem kapalıdır, dolayısıyla ölçüsü $\lambda$'nın sürekli bir fonksiyonudur.

$\bar d(\mu, \nu) = 0$ ise en iyi $\lambda$ için hemen hemen kesin olarak $x_0 = y_0$'dır. Değişmezlik gereğince hemen hemen kesin olarak $x = y$ ve $\mu = \nu$'dür. Uzaklık simetriktir ve @exr:orn-triangle üçgen eşitsizliğini ispatlar. $\varphi$ ve $\psi$ aynı $(X, \mu, T)$ sisteminden $A^{\mathbb{Z}}$'ye iki çarpan dönüşümü ise $(\varphi, \psi)_*\mu$, $\lambda$ ölçülerinden biridir. Demek ki $\bar d(\varphi_*\mu, \psi_*\mu) \le \mu \{ \varphi(x)_0 \ne \psi(x)_0 \}$'dir.

::: proposition prop:orn-dbar-iid (Bağımsız semboller)
$p$ ve $q$, $A$ üzerinde iki dağılım olsun. O zaman $\bar d(p^{\mathbb{Z}}, q^{\mathbb{Z}}) = \frac12 \sum_{a \in A} \lvert p(a) - q(a) \rvert$ olur.
:::

Sağ taraf, $p$ ile $q$'nun [[total-variation-distance|toplam varyasyon uzaklığıdır]].

::: proof
*Alt sınır.* Tanımdaki her $\lambda$ için $(x_0, y_0)$ ikilisi, $p$ ile $q$'nun bir [[coupling|bağlaşımıdır]]. @lem:coupling-inequality ve @prop:markov-tv-formula gereğince $x_0 \ne y_0$ olayının olasılığı en az sağdaki kadardır.

*Üst sınır.* $r(a) = \min(p(a), q(a))$ ve $m = \sum_a r(a)$ olsun. Bir $(a, b)$ ikilisini şöyle seçeriz. $m$ olasılıkla $a$'yı $r / m$ dağılımından seçin ve $b = a$ olsun. $1 - m$ olasılıkla $a$'yı $(p - r)/(1 - m)$'den, $b$'yi $(q - r)/(1 - m)$'den, bağımsız olarak seçin. $m$, $0$ ya da $1$ ise yalnız bir durum ortaya çıkar. O zaman $a$'nın dağılımı $r + (p - r) = p$, $b$'ninki $q$'dur. İkinci durumda $a \ne b$'dir, çünkü $p - r$ ve $q - r$ bir sembolde hiçbir zaman birlikte pozitif değildir. $\lvert p - q \rvert = p + q - 2r$ olduğundan $a \ne b$ olasılığı $1 - m = \frac12 \sum_a \lvert p(a) - q(a) \rvert$'dir. $w$, ikilinin dağılımı olsun. İkililerin dizileri üzerindeki $w^{\mathbb{Z}}$ ölçüsü değişmezdir ve görüntüleri $p^{\mathbb{Z}}$ ve $q^{\mathbb{Z}}$'dir.
:::

$(0.5, 0.5)$ ve $(0.6, 0.4)$ dağılımları için uzaklık $0.1$'dir. @fig:orn-dbar en iyi bağlaşımı gösterir.

::: figure fig:orn-dbar {fig=n16-orn-dbar width=0.95}
Sol: $(0.5, 0.5)$ ile $(0.6, 0.4)$'ün en iyi bağlaşımı, eşit sembollere koyabildiği kadar çok kütle koyar. Sağ: bu bağlaşımdan iki metin. İşaretler farklı oldukları yerleri gösterir.
:::

## Entropi bu uzaklık için süreklidir

::: proposition prop:orn-dbar-entropy (Entropi ve uzaklık)
$A$'nın $k \ge 2$ sembolü olsun ve $\delta = \bar d(\mu, \nu)$ olsun. O zaman
$$ \lvert h_\mu(\sigma) - h_\nu(\sigma) \rvert \le H(\delta, 1 - \delta) + \delta \log(k - 1) . $$ {#eq:orn-dbar-entropy}
:::

::: proof
Minimuma ulaşan bir $\lambda$ ölçüsü alın. $\xi$, $x_0$'a göre bölüntü; $\eta$, $y_0$'a göre bölüntü; $\zeta$ ise $\{ x_0 = y_0 \}$ ve tümleyenine bölüntü olsun. @thm:kse-kolmogorov-sinai gereğince $\sigma$'nın $\mu$ için entropisi, $x_0$'a göre bölüntününkidir. Bu yalnızca silindirlerin ölçülerine bağlıdır, dolayısıyla $h_\lambda(\sigma \times \sigma, \xi)$'ye eşittir. Aynı biçimde $h_\nu(\sigma) = h_\lambda(\sigma \times \sigma, \eta)$'dır. @prop:kse-rate önermesinin 3. maddesi gereğince $h_\mu(\sigma) - h_\nu(\sigma)$ farkı en çok $H(\xi \mid \eta) \le H(\xi \vee \zeta \mid \eta)$'dır. @eq:kse-chain gereğince son sayı $H(\zeta \mid \eta) + H(\xi \mid \eta \vee \zeta)$'dır. Birinci terim en çok $H(\zeta) = H(\delta, 1 - \delta)$'dır. İkincisi için $\eta \vee \zeta$'nın bir hücresine bakın. Üzerinde $x_0 = y_0$ ise $x_0$ orada bilinir. Değilse $x_0$'ın en çok $k - 1$ değeri vardır ve hücre üzerindeki entropisi en çok $\log(k - 1)$'dir. İkinci türden hücrelerin ölçüsü birlikte $\delta$'dır. Şimdi $\mu$ ile $\nu$'nün yerlerini değiştirin.
:::

Bu ispattaki, $H(\xi \mid \eta)$ üzerindeki sınır Fano eşitsizliğidir. @eq:orn-dbar-entropy eşitsizliğinin sağ tarafı $\delta$ ile birlikte $0$'a yakınsar. Yukarıdaki iki para için entropiler arasındaki fark $0.029$ bit, sınır ise $H(0.1, 0.9)$, yani $0.469$ bittir.

::: check chk:orn-codes
1. $\varphi(x)_i = x_{i+3}$ dönüşümü, $p$'nin kaydırmasının kendisiyle bir izomorfizmasıdır. Bir kayan blok kodu mudur? Tersi nedir?
2. $(\frac12, \frac14, \frac14)$ ve $(\frac14, \frac14, \frac12)$'nin kaydırmaları için $\bar d$'yi hesaplayın.
3. $\nu$, $\{0, 1\}^{\mathbb{Z}}$ üzerinde entropisi $0$ olan bir değişmez ölçü olsun. $(\frac12, \frac12)$'nin kaydırmasına uzaklığının $\frac12$ olduğunu gösterin.
:::
