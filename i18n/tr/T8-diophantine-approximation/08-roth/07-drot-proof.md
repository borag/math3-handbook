---
title: İspat
source: content/T8-diophantine-approximation/08-roth/07-drot-proof.md
source_hash: "2631ae88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:drot-roth için ispat artık sayıların hangi sırayla seçildiği meselesidir (@fig:drot-plan). Her seçim önceki seçimlere bağlı olabilir, sonrakilere ise hiçbir zaman bağlı olamaz.

## Seçimler

@lem:drot-integer gereğince $\alpha$'nın derecesi $n \geq 2$ olan gerçek bir cebirsel tam sayı olduğunu varsayabiliriz. $f$ onun monik minimal polinomu olsun ve @prop:drot-polynomial ile @prop:drot-index-at-fractions içindeki gibi $c = 4(1 + H(f))$ ve $C_1 = 16c\max(1, \lvert\alpha\rvert)$ olsun. En az bir $\varepsilon > 0$ için @eq:drot-roth eşitsizliğinin sonsuz çoklukta çözümü olduğunu varsayalım. Daha küçük bir $\varepsilon$ bunların hepsini korur, bu yüzden $\varepsilon \leq 1$ varsayabiliriz. Kısım 8.1 gereğince bunların arasında en sade biçimde olan sonsuz çoklukta çözüm vardır ve bu çözümlerin paydaları sınırsızdır, çünkü her $q$ için yalnızca sonlu sayıda $p$, @eq:drot-roth eşitsizliğini sağlar.

1. *Küçük sayılar.* $\eta = \varepsilon/12$ ve $\gamma = \frac12 - \eta - \frac{(1 + \eta)^2}{2 + \varepsilon}$ olsun. O zaman $\varepsilon \leq 1$ koşulu altında $\gamma + \eta = \frac{\varepsilon - 4\eta - 2\eta^2}{2(2+\varepsilon)} = \frac{\varepsilon(\frac23 - \frac\varepsilon{72})}{2(2 + \varepsilon)} \geq \frac{47\varepsilon}{432}$ olur, dolayısıyla $\gamma \geq \frac{47\varepsilon - 36\varepsilon}{432} = \frac{11\varepsilon}{432} > \frac\varepsilon{40}$ bulunur.
2. *Değişkenlerin sayısı.* $m$, $m > \log(2n)/\eta^2 = 144\log(2n)/\varepsilon^2$ koşulunu sağlayan bir tam sayı olsun.
3. *Derecelerin azalması.* $\omega = (\varepsilon/400)^{2^{m-1}}$ olsun. O zaman $\omega \leq 10^{-2^{m-1}}$ ve $10\,\omega^{2^{1-m}} = \frac\varepsilon{40}$ olur.
4. *İlk kesir.* En sade biçimde, $q_1^\eta \geq C_1$ ve $q_1^\omega \geq c^2$ koşullarını sağlayan bir $p_1/q_1$ çözümü seçin. $c \geq 8$ olduğundan ayrıca $q_1^\omega \geq 64$ olur.
5. *Öteki kesirler.* En sade biçimde, $1 \leq h < m$ için $\log q_{h+1} \geq \frac2\omega\log q_h$ koşulunu sağlayan $p_2/q_2, \dots, p_m/q_m$ çözümlerini seçin. Sonsuz çoklukta çözüme ihtiyaç duyduğumuz yer burasıdır.
6. *Dereceler.* $\eta d_1\log q_1 \geq \log q_m$ ve $\omega d_1\log q_1 \geq 2\log q_m$ koşullarını sağlayan bir $d_1$ tam sayısı seçin ve $h = 1, \dots, m$ için $d_h = \lceil d_1\log q_1/\log q_h\rceil$ olsun.

Dereceler en son gelir, çünkü @eq:drot-balance ve @fig:drot-degrees içindeki gibi paydaları dengelemeleri gerekir.

::: lemma lem:drot-degrees (Dereceler uygundur) {lean="none: for this chapter only"}
Bu seçimlerle, $1 \leq h \leq m$ için şunlar geçerlidir:
$$ q_1^{d_1} \leq q_h^{d_h} \leq q_1^{(1+\eta)d_1}, \qquad d_{h+1} \leq \omega d_h \ (h < m), \qquad d_1 + \dots + d_m \leq 2d_1 . $$
:::

::: proof
$d_h \geq d_1\log q_1/\log q_h$ eşitsizliğinden $q_h^{d_h} \geq q_1^{d_1}$ elde ederiz. $d_h < d_1\log q_1/\log q_h + 1$ eşitsizliğinden, $d_1$ üzerindeki birinci koşul gereğince, $d_h\log q_h < d_1\log q_1 + \log q_h \leq d_1\log q_1 + \log q_m \leq (1 + \eta)d_1\log q_1$ elde ederiz. Sonra, ikinci koşul gereğince $d_h \geq d_1\log q_1/\log q_h \geq d_1\log q_1/\log q_m \geq 2/\omega$ olur ve adım 5 gereğince şu geçerlidir:
$$ d_{h+1} < \frac{d_1\log q_1}{\log q_{h+1}} + 1 \leq \frac\omega2\,\frac{d_1\log q_1}{\log q_h} + 1 \leq \frac\omega2d_h + \frac\omega2d_h = \omega d_h . $$
O zaman $d_1 + \dots + d_m \leq d_1(1 + \omega + \omega^2 + \dots) \leq 2d_1$ olur.
:::

## İki sınır

::: proof (@thm:drot-roth için ispat)
*Polinom.* 1 ile 6 arasındaki seçimleri yapın. @prop:drot-polynomial önermesini $\varepsilon$ yerine $\eta$ ile uygulayın: $0 < \eta < \frac12$ ve $m > \log(2n)/\eta^2$ olduğunu biliyoruz. Önerme, $x_h$'ye göre derecesi en çok $d_h$ olan, $H(P) \leq c^{d_1+\dots+d_m}$ koşulunu sağlayan ve $(\alpha, \dots, \alpha)$ noktasındaki indeksi en az $(\frac12 - \eta)m$ olan bir $P \in \mathbb{Z}[x_1, \dots, x_m]$, $P \neq 0$ verir.

*İndeksin alttan sınırı.* @prop:drot-index-at-fractions önermesini $t = (\frac12 - \eta)m$ ile, $\varepsilon$ ile ve $\eta$ ile uygulayın. Varsayım 1, $p_h/q_h$ kesirleri çözüm olduğu için; varsayım 2, @lem:drot-degrees ve adım 5 gereğince; varsayım 3 ise adım 4 gereğince sağlanır. Dolayısıyla $P$'nin $r = (p_1/q_1, \dots, p_m/q_m)$ noktasındaki indeksi en az şu kadardır:
$$ \Bigl(\frac12 - \eta\Bigr)m - \frac{m(1 + \eta)^2}{2 + \varepsilon} = m\gamma > \frac{m\varepsilon}{40} \geq \frac\varepsilon{40} . $$

*İndeksin üstten sınırı.* @thm:drot-roth-lemma teoremini uygulayın. Varsayım 1, adım 3 gereğince; varsayım 2 ve 3 ise @lem:drot-degrees ve adım 4 gereğince sağlanır. Varsayım 4 için, @lem:drot-degrees ve adım 4 gereğince $H(P) \leq c^{d_1+\dots+d_m} \leq (c^2)^{d_1} \leq q_1^{\omega d_1}$ olur. Dolayısıyla $P$'nin $r$ noktasındaki indeksi en çok $10\,\omega^{2^{1-m}} = \frac\varepsilon{40}$ olur.

İki sınır birbiriyle çelişir. Dolayısıyla @eq:drot-roth eşitsizliğinin yalnızca sonlu sayıda çözümü vardır.
:::

@fig:drot-two-bounds, $n = 3$ ve $\varepsilon = 1$ için sayıları gösterir; burada $m = 259$, adım 2'deki en küçük tam sayıdır.

::: figure fig:drot-two-bounds {fig=t8-drot-two-bounds width=0.9}
$P$'nin $r = (p_1/q_1, \dots, p_m/q_m)$ noktasındaki indeksi için iki sınır; $n = 3$, $\varepsilon = 1$ ve $m = 259$ için, $0$ ile $m$ arasındaki ölçekte. $(\alpha, \dots, \alpha)$ noktasındaki indeksten @prop:drot-index-at-fractions içindeki kayıp çıkarılınca geriye en az $m\gamma = 6.59$ kalır. Roth lemmasının $\frac\varepsilon{40}$ sınırı, alttaki ölçeğin büyüttüğü sol uçtadır.
:::

::: pitfall pit:drot-order (Dereceler kesirlerden sonra)
Dereceler önce gelemez: çözümleri seçmek bizim elimizde değildir, bu yüzden yalnızca dereceler @eq:drot-balance koşuluna uydurulabilir. Ama $m$ ve $\omega$ kesirlerden önce gelmelidir, çünkü adım 5, $\omega$'yı kullanır. $\varepsilon$, $m$, $\omega$, $q_1, \dots, q_m$, $d_1, \dots, d_m$, $P$ sırası zorunludur.
:::

## İspatın vermediği şey

$q_1$'i çok büyük olan bir çözüm varsa, ispat bir çelişki için onun ötesinde $m - 1$ çözüm daha gerektirir ve bunların var olup olmadığını söyleyemeyiz. Bu yüzden ispat, @eq:drot-roth eşitsizliğinin çözümlerinin büyüklüğü için bir sınır vermez: Kısım 7.7'deki Thue teoreminin ispatı gibi, [[effective-bound|etkin]] değildir.

::: remark rem:drot-ineffective (Hesaplanabilir bir sınır yok)
2026-12-24 tarihinde, bildiğimiz hakemli literatürde, derecesi en az $3$ olan ve @eq:drot-roth eşitsizliğinin çözümleri için her $\varepsilon > 0$ değerinde hesaplanabilir bir sınırın bilindiği hiçbir cebirsel $\alpha$ yoktur. 11 Aralık 2026 tarihli, hakemli olmayan bir ön baskı [@openai2026al], Vojta'nın kesilmiş yükseklik sanısının sayı cisimleri üzerinde, hesaplanabilir bir sabitle, etkin bir biçimini iddia eder. $\alpha$'nın eşleniklerinin işaretli noktalar olduğu doğru üzerinde, böyle bir eşitsizlik Roth teoreminde hesaplanabilir bir sabit verirdi. Bu sonuç bizim açıklamamızdır, ön baskının özetindeki bir önerme değildir.
:::

İspat, çözümlerin sayısını ise sınırlar. Bir $Q \leq q \leq Q^{2/\omega}$ penceresinde bunlardan az sayıda vardır, çünkü birbirlerinden uzaktırlar (@lem:dsie-gap), ve bu türden $m - 1$ pencere, $q$'su büyük olan bütün çözümleri içerir (@exr:drot-window). Davenport ve Roth bunu açık hâle getirdi.

::: theorem thm:drot-davenport-roth (Davenport ve Roth) {lean="none: rests on Roth's theorem, which is not in Mathlib"}
$\alpha$, derecesi $n \geq 2$ olan gerçek bir cebirsel sayı ve $0 < \varepsilon \leq 1$ olsun. En sade biçimde, $q \geq 1$ olan ve @eq:drot-roth eşitsizliğini sağlayan $p/q$ kesirlerinin sayısı, $\varepsilon$ ile $\alpha$'nın minimal polinomundan hesaplanabilen bir sayıyı aşmaz.
:::

Bu teoremi ispatlamıyoruz [@davenportroth1955].

::: check chk:drot-proof
1. $\alpha = \sqrt2$ ve $\varepsilon = 1$ için adım 2'deki $m$'yi bulun.
2. Adım 5 neden $q_{h+1}$'in herhangi bir büyük tam sayı değil de bir çözüm olmasını gerektirir?
3. @eq:drot-roth eşitsizliğinin yalnızca $m - 1$ çözümü olsaydı ispatın hangi adımı başarısız olurdu?
:::
