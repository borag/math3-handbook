---
title: En iyi plan bulutlardır
source: content/P5-information-theory/12-multiuser-channels/08-mbch-degraded-converse.md
source_hash: "ce80b37f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiçbir kodun bulutları geçemediğini göstermek için herhangi bir kodda bir $U$ harfi bulmalıyız. Onu oraya kimse koymamıştır. Hile, onu güçlü alıcının o ana kadar gördüklerinden okumaktır.

## Karşıt

::: theorem thm:mbch-degraded-converse (Bozunmuş bir yayın kanalının bölgesi) {lean="none: not in Mathlib"}
Bozunmuş bir yayın kanalının kapasite bölgesi $\mathcal{D}$'nin kapanışıdır. Daha kesin olarak, bir $(n, M_1, M_2)$ kodunun ortalama hatası $e$ ve $R_j = \frac1n \log M_j$ ise koordinatları $r_j = \max\big( (1 - e) R_j - \frac1n, \, 0 \big)$ olan nokta, fiziksel olarak bozunmuş kanal için $\mathcal{D}$'dedir.
:::

::: proof
Kanalın fiziksel olarak bozunmuş olduğunu varsayalım. Mesajlar bağımsızdır ve düzgün dağılır.

*Güçlü alıcı.* $\log M_1 = H(m_1 \mid m_2)$'dir. @eq:mbch-fano-one içindeki gibi Fano eşitsizliği $(1 - e) \log M_1 - 1 \le I(m_1; Y^n \mid m_2)$ verir. Şunu koyun:
$$ U_i = (m_2, Y^{i-1}) , \qquad i = 1, \ldots, n . $$ {#eq:mbch-auxiliary}
$X_i$ verildiğinde $(Y_i, Z_i)$ çifti mesajlara ve önceki çıktılara bağlı değildir. Demek ki $U_i \to X_i \to Y_i \to Z_i$'dir. Bilgi için zincir kuralı şunu verir:
$$ I(m_1; Y^n \mid m_2) = \sum_{i=1}^n I(m_1; Y_i \mid U_i) \le \sum_{i=1}^n I(X_i; Y_i \mid U_i) . $$ {#eq:mbch-strong-sum}
Son adım geçerlidir, çünkü $H(Y_i \mid U_i, m_1) \ge H(Y_i \mid U_i, m_1, X_i) = H(Y_i \mid X_i) = H(Y_i \mid U_i, X_i)$'dir.

*Zayıf alıcı.* Fano eşitsizliği $(1 - e) \log M_2 - 1 \le I(m_2; Z^n)$ verir. Zincir kuralı gereğince
$$ I(m_2; Z^n) = \sum_{i=1}^n I(m_2; Z_i \mid Z^{i-1}) \le \sum_{i=1}^n I(m_2, Z^{i-1}, Y^{i-1}; Z_i) . $$
@eq:mbch-physically gereğince her $Z_l$, $Y_l$'den ayrı bir gürültüyle yapılır. Demek ki $(m_2, Y^{i-1})$ verildiğinde $Z^{i-1}$ kelimesi $Z_i$ hakkında daha fazla bir şey söylemez ve
$$ (1 - e) \log M_2 - 1 \le \sum_{i=1}^n I(U_i; Z_i) . $$ {#eq:mbch-weak-sum}

*Bütün yerler için tek bir harf.* $J$, $\{1, \ldots, n\}$ üzerinde düzgün dağılsın ve öteki her şeyden bağımsız olsun. $U = (J, U_J)$, $X = X_J$, $Y = Y_J$ ve $Z = Z_J$ koyun. O zaman $U$'nun sonlu sayıda değeri vardır ve $W$ kanalıyla $U \to X \to Y \to Z$'dir. İki toplam şöyle olur:
$$ \frac1n \sum_{i=1}^n I(X_i; Y_i \mid U_i) = I(X; Y \mid U) , \qquad \frac1n \sum_{i=1}^n I(U_i; Z_i) = I(U_J; Z \mid J) \le I(U; Z) . $$ {#eq:mbch-one-letter}
Demek ki $(r_1, r_2)$ bu $U$ ile @eq:mbch-degraded-pairs koşulunu sağlar ve $\mathcal{D}$'dedir.

*Bölge.* $(R_1, R_2)$ ulaşılabilir olsun. $\mathcal{D}$ her noktasıyla birlikte, koordinatları $\ge 0$ ve daha küçük olan bütün noktaları içerir. Demek ki kodların oranlarını $R_1$ ve $R_2$'ye indirebiliriz ve $\mathcal{D}$'nin elde ettiğimiz noktaları $(R_1, R_2)$'ye yakınsar. Buradan bölge kapanıştadır. Öteki yarıyı @thm:mbch-degraded-coding, bütün bozunmuş kanallar için iddiayı @prop:mbch-marginals verir.
:::

Bu ispatta $U$'nun değerlerinin sayısı $n$ ile birlikte büyür. $\min(|\mathcal{X}|, |\mathcal{Y}|, |\mathcal{Z}|) + 1$ değerin yeterli olduğu bilinmektedir [@elgamalkim2010]. Bunu ispatlamıyoruz ve kullanmıyoruz. İkili simetrik kanallar için şimdi en iyi $U$'yu başka bir yoldan buluyoruz.

## Bayan Gerber lemması

Zayıf alıcı $Y$'yi daha çok gürültüyle görür. Gürültü bir $H(Y \mid U)$ entropisini ne kadar yükseltir? $U$ sabitse ve $Y$, entropisi $v$ olan bir bitse cevap bir formüldür. $h$ fonksiyonu $[0, \frac12]$ üzerinde 0'dan 1'e yükselir. $h^{-1}(v) \in [0, \frac12]$ onun oradaki tersi olsun. $0 \le q \le \frac12$ için şunu koyun:
$$ f_q(v) = h\big( h^{-1}(v) * q \big) , \qquad 0 \le v \le 1 . $$ {#eq:mbch-gerber-function}
Bu, $q$ gürültüsünden sonraki entropidir. @fig:mbch-gerber onu $q$'nun üç değeri için gösteriyor. Genel bir $U$ için onun dışbükey olmasına ihtiyacımız var. Bu, **Bayan Gerber lemması**nın (Mrs. Gerber's lemma) ana parçasıdır.

::: figure fig:mbch-gerber {fig=p5-mbch-gerber width=0.75}
Bir bitin gürültüden sonraki $f_q(v)$ entropisi, önceki $v$ entropisinin bir fonksiyonu olarak, $q = 0.02$, $q = 0.11$ ve $q = 0.25$ için. Her eğri $h(q)$'da başlar, $(1, 1)$'de biter ve dışbükeydir. Kesikli doğru $q = 0$ durumudur.
:::

::: lemma lem:mbch-gerber (Bayan Gerber lemması) {lean="none: not in Mathlib"}
$0 \le q \le \frac12$ olsun.

1. $f_q$ fonksiyonu $[0, 1]$ üzerinde süreklidir, dışbükeydir ve azalmaz.
2. $U$'nun sonlu sayıda değeri olsun, $Y$ bir bit olsun ve $Z = Y \oplus B$ olsun; burada $B$ biti $q$ olasılıkla 1'dir ve $(U, Y)$'den bağımsızdır. O zaman
$$ H(Z \mid U) \ge f_q\big( H(Y \mid U) \big) . $$ {#eq:mbch-gerber}
:::

::: proof
*Madde 1.* $h$ fonksiyonu $[0, \frac12]$ üzerinde süreklidir ve kesin artar, demek ki $h^{-1}$ süreklidir ve $f_q$ de öyledir. $q = 0$ için $f_q(v) = v$, $q = \frac12$ için $f_q(v) = 1$'dir. $0 < q < \frac12$ olsun, $c = 1 - 2q$ koyun ve $0 < v < 1$ alın. $w = h^{-1}(v)$ ve $x = 1 - 2w$ olsun, demek ki $0 < x < 1$'dir. @eq:mutu-star gereğince $1 - 2 (w * q) = c x$'tir. $L(x) = \ln \frac{1 + x}{1 - x}$ koyun. O zaman $h'(w) = \log \frac{1 - w}w = L(x) / \ln 2$'dir ve türevin zincir kuralı şunu verir:
$$ f_q'(v) = \frac{c \, h'(w * q)}{h'(w)} = \frac{c \, L(c x)}{L(x)} > 0 . $$ {#eq:mbch-gerber-slope}
$v$ büyürse $w$ büyür ve $x$ küçülür. Demek ki $x$ büyürken $L(cx) / L(x)$'in küçüldüğünü göstermeliyiz. $L'(x) = \frac2{1 - x^2}$ olduğundan bu bölümün logaritmasının türevi şudur:
$$ \frac{c L'(cx)}{L(cx)} - \frac{L'(x)}{L(x)} = \frac1x \Big( \frac1{g(cx)} - \frac1{g(x)} \Big) \qquad \text{burada} \quad g(x) = \frac{(1 - x^2) \, L(x)}{2x} . $$ {#eq:mbch-gerber-log}
$\frac12 L(x) = x + \frac{x^3}3 + \frac{x^5}5 + \cdots$ serisi şunu verir:
$$ g(x) = (1 - x^2) \Big( 1 + \frac{x^2}3 + \frac{x^4}5 + \cdots \Big) = 1 - \sum_{j=1}^\infty \Big( \frac1{2j - 1} - \frac1{2j + 1} \Big) x^{2j} . $$
Demek ki $g$, $(0, 1)$ üzerinde kesin azalır ve $g(cx) > g(x) > 0$'dır. @eq:mbch-gerber-log içindeki fark negatiftir. Buradan $f_q'$ artar ve $f_q$, @prop:convex-second-derivative gereğince $(0, 1)$ üzerinde dışbükeydir. Süreklilik gereğince dışbükeylik eşitsizliği 0 ve 1 uçlarında da geçerlidir.

*Madde 2.* $U = u$ verildiğinde $Y$, $w_u$ olasılıkla 1 olsun. O zaman $Z$, $w_u * q$ olasılıkla 1'dir. $w_u \le \frac12$ ise $H(Z \mid U = u) = h(w_u * q) = f_q(h(w_u))$'dur. $w_u > \frac12$ ise aynısı geçerlidir, çünkü $(1 - w_u) * q = 1 - (w_u * q)$'dur ve $h$, $s$ ile $1 - s$'de aynı değeri alır. $u$ üzerinden ortalama ve @prop:jensen-finite şunu verir:
$$ H(Z \mid U) = \sum_u p(u) f_q\big( H(Y \mid U = u) \big) \ge f_q\Big( \sum_u p(u) H(Y \mid U = u) \Big) = f_q\big( H(Y \mid U) \big) . $$
:::

Demek ki verilen bir $H(Y \mid U)$ entropisi için gürültü entropiyi en az, $Y$'nin gürültüsü her $u$ için aynıysa yükseltir. @eq:gchn-epi entropi gücü eşitsizliği normal gürültü için benzer bir şey söyler. Orada en iyiler normal dağılımlardır, burada ise ikili simetrik kanaldır.

## İki ikili simetrik kanalın bölgesi

::: theorem thm:mbch-bsc-broadcast (İki ikili simetrik kanal) {lean="none: not in Mathlib"}
$Y$'ye ve $Z$'ye giden kanallar, gürültüleri $0 \le p_1 < p_2 < \frac12$ olan ikili simetrik kanallar olsun. Kapasite bölgesi, bir $\beta \in [0, \frac12]$ için aşağıdaki koşulu sağlayan, $\ge 0$ sayılardan oluşan bütün $(R_1, R_2)$ çiftlerinin kümesidir:
$$ R_1 \le h(\beta * p_1) - h(p_1) , \qquad R_2 \le 1 - h(\beta * p_2) . $$ {#eq:mbch-bsc-region}
:::

Planın dört adımı vardır. @ex:mbch-bsc-clouds içindeki bulutlar bütün bu çiftlere ulaşır. Başka herhangi bir $U$ için bulutun büyüklüğünü $H(Y \mid U)$ ile ölçün ve ona $h(\beta * p_1)$ deyin. O zaman Bayan Gerber lemması $H(Z \mid U)$'yu alttan sınırlar. Teoremdeki küme kapalıdır, demek ki kapanışını almak hiçbir nokta eklemez.

::: proof
$\mathcal{S}$ teoremdeki küme olsun. @ex:mbch-bsc-clouds ve @thm:mbch-degraded-coding gereğince bölgenin içindedir.

Şimdi bir $U$ ile $(r_1, r_2) \in \mathcal{D}$ olsun. $Z = Y \oplus B$ alabiliriz; burada $B$, $(U, X, Y)$'den bağımsızdır ve @eq:mbch-extra-noise içindeki $q$ olasılıkla 1'dir. O zaman $H(Y \mid U) \ge H(Y \mid U, X) = h(p_1)$ ve $H(Y \mid U) \le 1$'dir. $\beta \mapsto h(\beta * p_1)$ fonksiyonu $[0, \frac12]$ üzerinde süreklidir ve $h(p_1)$'den 1'e gider. @thm:intermediate-value gereğince $H(Y \mid U) = h(\beta * p_1)$ olan bir $\beta$ vardır. Demek ki
$$ r_1 \le H(Y \mid U) - H(Y \mid X) = h(\beta * p_1) - h(p_1) . $$
$\beta * p_1 \le \frac12$ olduğundan bu sayı, $h^{-1}$'in $H(Y \mid U)$'daki değeridir. @lem:mbch-gerber gereğince $H(Z \mid U) \ge h\big( (\beta * p_1) * q \big) = h(\beta * p_2)$'dir. Ayrıca $H(Z) \le 1$'dir, demek ki $r_2 \le H(Z) - H(Z \mid U) \le 1 - h(\beta * p_2)$'dir. Buradan $\mathcal{D} \subseteq \mathcal{S}$'dir.

$\mathcal{S}$'nin kapalı olduğunu göstermek kalır. $\mathcal{S}$'nin, değerleri $\beta_k$ olan noktaları $(R_1, R_2)$'ye yakınsasın. $\beta_k$'lerin bir alt dizisi bir $\beta \in [0, \frac12]$ sayısına yakınsar. @eq:mbch-bsc-region içindeki bütün fonksiyonlar süreklidir, demek ki $(R_1, R_2)$ koşulları bu $\beta$ ile sağlar. @thm:mbch-degraded-converse gereğince bölge $\mathcal{D}$'nin kapanışıdır ve $\mathcal{S}$'nin içindedir.
:::

@fig:mbch-region bölgeyi sırayla konuşmakla karşılaştırıyor. $\beta = 0.05$, 0.1, 0.2 ve 0.3 için güçlü alıcı 0.167, 0.298, 0.492 ve 0.618 alır. Sırayla konuşmada, zayıf alıcı için aynı oranla, 0.144, 0.269, 0.468 ve 0.606 alır.

::: figure fig:mbch-region {fig=p5-mbch-region width=0.8}
0.05 ve 0.2 gürültüleri için kapasite bölgesi. Eğri, $\beta$ sol üst uçta 0'dan sağ alt uçta $\frac12$'ye kadar olmak üzere, bulutlara aittir. Kesikli doğru sırayla konuşmayı gösterir. Noktalar $\beta = 0.05$, 0.1, 0.2 ve 0.3'ü işaretler.
:::

::: check chk:mbch-degraded-converse
1. @thm:mbch-degraded-converse ispatı $m_1$ ve $m_2$'nin bağımsız olduğunu nerede kullanır?
2. $I(U_i; Z_i)$ neden $I(m_2; Z_i \mid Z^{i-1})$'den küçük değildir?
3. Bir $Y$ biti için $H(Y \mid U) = 0.469 = h(0.1)$'dir ve $Y$, $q = 0.2$ olan bir ikili simetrik kanaldan geçer. $H(Z \mid U)$'nun olanaklı en küçük değeri nedir?
4. $p_1 = p_2$ için @eq:mbch-bsc-region içindeki iki sınır ne der?
:::
