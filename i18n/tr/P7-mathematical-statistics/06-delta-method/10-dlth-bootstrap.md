---
title: Bootstrap
source: content/P7-mathematical-statistics/06-delta-method/10-dlth-bootstrap.md
source_hash: "767dec37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

[[bootstrap|Bootstrap]], bilinmeyen $P$ dağılımının yerine $P_n$ ampirik dağılımını koyar ve bir hatanın dağılımını orada hesaplar. P2 bunun, üçüncü momenti sonlu olan bir ortalama için işe yaradığını ispatladı (@thm:boot-mean-consistent). Şimdi ortalamaların fonksiyonlarını iki momentle ele alıyoruz.

$X_1, X_2, \ldots$, $\mathbb{R}^d$'de bağımsız ve aynı dağılımlı vektörler olsun; ikinci momentleri sonlu, ortalamaları $\mu$ ve kovaryans matrisleri $\Sigma$ olsun. Veri verildiğinde $X_1^*, \ldots, X_n^*$, $P_n$'den bağımsız çekilişler olsun ve ortalamaları $\bar X^*$ olsun. Veri verildiğindeki olasılıklar için $P^*$ yazarız. Ölçülebilir bir $\varphi \colon \mathbb{R}^d \to \mathbb{R}$ için şunları alalım:
$$ \begin{aligned} H_n(x) &= P \big( \sqrt n \, (\varphi(\bar X) - \varphi(\mu)) \le x \big) , \\ \hat H_n(x) &= P^* \big( \sqrt n \, (\varphi(\bar X^*) - \varphi(\bar X)) \le x \big) . \end{aligned} $$ {#eq:dlth-boot-laws}
Olasılıkta $\sup_x \lvert \hat H_n(x) - H_n(x) \rvert \to 0$ olmasına **bootstrap'ın tutarlılığı** (consistency of the bootstrap) denir.

::: theorem thm:dlth-bootstrap (Ortalamaların pürüzsüz fonksiyonları için tutarlılık) {lean="none: not in Mathlib"}
$\varphi$'nin $\mu$'de $\dot\varphi$ türevi olsun ve $\tau^2 = \dot\varphi \, \Sigma \, \dot\varphi^{\mathsf T} > 0$ olsun.

1. Olasılıkta $\sup_x \lvert \hat H_n(x) - H_n(x) \rvert \to 0$ olur.
2. $\varphi$, $\mu$ yakınında sürekli türevlenebilirse bu, hemen hemen kesin olarak sağlanır.
:::

::: proof
*Ortalama.* $g_K(x) = (1 + \lvert x \rvert^2) \mathbf{1} \{ \lvert x \rvert > K \}$ olsun. $\Sigma_n$, $P_n$'nin kovaryans matrisi olsun. Büyük sayıların güçlü yasası gereğince, $1$ olasılıkla, $\bar X \to \mu$, $\Sigma_n \to \Sigma$ ve $K = 1, 2, \ldots$ için $P_n g_K \to P g_K$ olur. Böyle bir veri sabitleriz. $t \in \mathbb{R}^d$ olsun. Veri verildiğinde $t^{\mathsf T} (X_i^* - \bar X)/\sqrt n$ değişkenleri bağımsızdır, ortalamaları $0$'dır ve varyanslarının toplamı $t^{\mathsf T} \Sigma_n t$'dir. Büyük $n$ için $\lvert t^{\mathsf T} (x - \bar X) \rvert > \varepsilon \sqrt n$ eşitsizliği $\lvert x \rvert > K$ olmasını gerektirir. Demek ki Lindeberg toplamı en çok $2 \lvert t \rvert^2 ( 1 + \lvert \bar X \rvert^2 ) P_n g_K$'dir. Bunun $n \to \infty$ iken limiti büyük $K$ için küçüktür. @thm:lind-lindeberg-feller ve @thm:chf-cramer-wold gereğince, veri verildiğinde, $\sqrt n \, (\bar X^* - \bar X) \Rightarrow N(0, \Sigma)$ olur. ($t^{\mathsf T} \Sigma t = 0$ ise $t$ için iddia açıktır.)

*Düzgün uzaklık.* $\Phi_\tau$, $N(0, \tau^2)$'nin dağılım fonksiyonu olsun. Dağılım fonksiyonları her noktada $\Phi_\tau$'ya yakınsıyorsa düzgün yakınsar, çünkü monotondurlar ve sonlu sayıda nokta $\Phi_\tau$'yu $\varepsilon$'dan küçük basamaklara böler. @thm:dlth-delta gereğince $\sup_x \lvert H_n - \Phi_\tau \rvert \to 0$ olur. Demek ki $\hat H_n$'yi $\Phi_\tau$ ile karşılaştırmak yeterlidir. $L_n(x) = P^* ( \dot\varphi \sqrt n \, (\bar X^* - \bar X) \le x )$ olsun. İlk adım gereğince, hemen hemen kesin olarak, $\sup_x \lvert L_n - \Phi_\tau \rvert \to 0$ olur.

*Madde 1.* $R(h) = \varphi(\mu + h) - \varphi(\mu) - \dot\varphi h$ ve $D_n = \sqrt n \, R(\bar X^* - \mu) - \sqrt n \, R(\bar X - \mu)$ olsun. O zaman şu sağlanır:
$$ \sqrt n \, \big( \varphi(\bar X^*) - \varphi(\bar X) \big) = \dot\varphi \sqrt n \, (\bar X^* - \bar X) + D_n . $$ {#eq:dlth-boot-split}
Şimdi veriyi ve çekilişleri birlikte ele alırız. $E \lvert \sqrt n \, (\bar X^* - \bar X) \rvert^2 = E \operatorname{tr} \Sigma_n \le \operatorname{tr} \Sigma$'dır. Demek ki $\sqrt n \, (\bar X^* - \mu)$ ve $\sqrt n \, (\bar X - \mu)$, $O_P(1)$'dir ve @lem:dlth-rules lemmasının 4. kuralı gereğince $D_n = o_P(1)$ olur. $P^*(\lvert D_n \rvert > \varepsilon)$ rastgele değişkeninin ortalaması $P(\lvert D_n \rvert > \varepsilon) \to 0$'dır, dolayısıyla kendisi olasılıkta $0$'a gider. @eq:dlth-boot-split gereğince şu sağlanır:
$$ \begin{aligned} \sup_x \lvert \hat H_n - \Phi_\tau \rvert \le{}& \sup_x \lvert L_n - \Phi_\tau \rvert + P^*(\lvert D_n \rvert > \varepsilon) \\ &+ \sup_x \big( \Phi_\tau(x + \varepsilon) - \Phi_\tau(x - \varepsilon) \big) . \end{aligned} $$
Son terim en çok $\varepsilon/\tau$'dur ve $\varepsilon > 0$ serbesttir.

*Madde 2.* İlk adımdaki gibi bir veri sabitleyin. Veri verildiğinde, olasılıkta $\bar X^* \to \mu$ olur. Ortalama değer teoremi gereğince, $1$'e giden bir olasılıkla, $\bar X$ ile $\bar X^*$ arasındaki bir $\xi$ noktasıyla $\varphi(\bar X^*) - \varphi(\bar X) = \dot\varphi_\xi (\bar X^* - \bar X)$'dir. Burada olasılıkta $\dot\varphi_\xi \to \dot\varphi_\mu$ olur. @lem:dlth-rules lemmasının 3. kuralı gereğince her $x$ için $\hat H_n(x) \to \Phi_\tau(x)$ olur.
:::

@fig:dlth-bootstrap içinde bootstrap, dağılımın çarpık olduğunu bile görür.

::: figure fig:dlth-bootstrap {fig=p7-dlth-bootstrap width=0.85}
$n = 20$ üstel değişken için $\sqrt n \, (\bar X - \mu)/S$ studentlaştırılmış ortalamasının dağılım fonksiyonları: simülasyondan elde edilen gerçek fonksiyon (düz çizgi), $N(0, 1)$'inki (kesikli) ve tek bir örneklemden elde edilen bootstrap fonksiyonu (noktalı).
:::

## Nerede başarısız olur?

$\tau^2 > 0$ koşulu gereklidir. $\mu = 0$ ve $\varphi(x) = x^2$ olsun. $\bar X^2$ hatası hiçbir zaman negatif değildir. Ama $\bar X^{*2} - \bar X^2$'nin negatif olma olasılığı $0$'a gitmez (@exr:dlth-boot-square). İki başarısızlık daha, bir örneklemin en büyük değeri (@thm:boot-max-fails) ve sonlu bir varyansı olmayan bir ortalamadır [@athreya1987].

Tutarlılık, varyanslar hakkında değil, dağılımlar hakkında bir ifadedir. $\varphi(x) = 1/x$ ve $-1, 1, 2, 6$ verisini alın. Herhangi bir sıradaki $-1, -1, 1, 1$ çekilişlerinin ortalaması $0$'dır. Demek ki $1/\bar X^*$, $\frac{6}{256}$ olasılıkla tanımlı değildir ve bootstrap standart hatası yoktur.

## Bootstrap-t aralığı neden daha iyidir?

Merkezî limit teoreminin $1/\sqrt n$ mertebesinde bir hatası vardır ve bunun ana kısmı çarpıklıktan gelir.

::: theorem thm:dlth-edgeworth (Bir terimli Edgeworth açılımı) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun; varyansı $\sigma^2 > 0$, üçüncü momenti sonlu ve çarpıklığı $\gamma = E(X_1 - \mu)^3/\sigma^3$ olsun. Dağılım bir $a + b \mathbb{Z}$ kafesinin üzerinde bulunmasın. O zaman, $x$'e göre düzgün olarak, şu sağlanır:
$$ P \Big( \frac{\sqrt n \, (\bar X - \mu)}{\sigma} \le x \Big) = \Phi(x) - \frac{\gamma \, (x^2 - 1)}{6 \sqrt n} \, \varphi_0(x) + o \big( n^{-1/2} \big) . $$ {#eq:dlth-edgeworth}
:::

Bu, bir terimli **Edgeworth açılımı**dır (Edgeworth expansion). Bunu ispatsız ifade ediyoruz [@feller1971]. Daha çok terim için daha çok moment ve *Cramér koşulu* gerekir: $0$'dan uzakta karakteristik fonksiyonun mutlak değeri bir $c < 1$ sayısının altında kalır.

::: example ex:dlth-exponential (On üstel değişken)
Üstel dağılım için $\gamma = 2$'dir. $10$ değerin ortalamasının en çok gerçek ortalama kadar olma olasılığı, gama dağılımıyla, $0.54207$'dir. Normal dağılım $0.5$, $x = 0$'da @eq:dlth-edgeworth ise $0.5 + \frac{2 \cdot 0.39894}{6 \sqrt{10}} = 0.54205$ verir.
:::

Studentlaştırılmış bir ortalamanın, katsayıları momentlere bağlı olan başka bir polinomla benzer bir açılımı vardır. Bootstrap dağılımının açılımı, örneklemin momentleriyle, aynıdır. Demek ki $1/\sqrt n$ mertebesindeki terim, $1/n$ mertebesinde bir hata farkıyla doğrudur. [[bootstrap-t-interval|Bootstrap-t aralığı]] bu dağılımı kullanır. Ortalamaların pürüzsüz fonksiyonları için, yeterli momentlerle ve Cramér koşuluyla, aşağıdakiler bilinmektedir [@hall1992]. Bunları ispatsız ifade ediyoruz.

- Tek yönlü sınırların kapsama hatası bootstrap-t yöntemi için $1/n$, yüzdelik yöntem ve normal dağılım için $1/\sqrt n$ mertebesindedir.
- Eşit kuyruklu iki yönlü aralıkların hatası üçü için de $1/n$ mertebesindedir.

::: check chk:dlth-bootstrap
1. @eq:dlth-edgeworth içinde çarpıklık hangi $x$ için önemli değildir? Bu, iki yönlü aralıklar hakkında ne söyler?
2. İspat $\tau > 0$'ı nerede kullanır?
3. Bütün veriler eşitse, veri verildiğinde $\sqrt n \, (\bar X^* - \bar X)$'in dağılımı nedir?
:::
