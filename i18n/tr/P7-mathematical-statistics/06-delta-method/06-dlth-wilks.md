---
title: Wilks teoremi
source: content/P7-mathematical-statistics/06-delta-method/06-dlth-wilks.md
source_hash: "6537f45b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi Kısım 6.1'in eğrisi $k$ parametrenin bir fonksiyonudur ve hipotez bir yüzeydir.

## Log-olabilirlik neredeyse kareseldir

$X_1, X_2, \ldots$ bağımsız olsun ve dağılımları $\{P_\theta : \theta \in \Theta\}$, $\Theta \subseteq \mathbb{R}^k$, modelinden gelsin; modelin skoru $s_\theta$ ve bilgisi $I(\theta)$ olsun. $\ell_n(\theta) = \sum_i \ln p_\theta(X_i)$ olsun. Bu kısımda $\theta_0$ gerçek parametredir ve model $\theta_0$'da @cor:mzes-mle sonucunun koşullarını sağlar. Demek ki $\theta_0$ bir iç noktadır ve $I = I(\theta_0)$ tersinirdir.

::: lemma lem:dlth-quadratic (Karesel açılım) {lean="none: not in Mathlib"}
$\theta_0 + h/\sqrt n$, $\theta_0$'a yakın olmak üzere, $h \in \mathbb{R}^k$ için şunu alalım:
$$ \ell_n \big( \theta_0 + \tfrac{h}{\sqrt n} \big) - \ell_n(\theta_0) = h^{\mathsf T} G_n s_{\theta_0} - \tfrac12 h^{\mathsf T} I h + \varrho_n(h) . $$ {#eq:dlth-quadratic}
$h_n$'ler $h_n/\sqrt n = o_P(1)$ olan rastgele vektörlerse $\varrho_n(h_n) = o_P(\lvert h_n \rvert^2)$ olur.
:::

::: proof
$u = h/\sqrt n$ ve $\lvert u \rvert \le \delta$ olsun. Her veri için Taylor formülü $\ln p_{\theta_0 + u} - \ln p_{\theta_0} = u^{\mathsf T} s_{\theta_0} + \int_0^1 (1 - t) \, u^{\mathsf T} \dot s_{\theta_0 + tu} u \, dt$ verir. Veri üzerinden toplarız. $P s_{\theta_0} = 0$ olduğundan ilk terimler $h^{\mathsf T} G_n s_{\theta_0}$'ı verir. $q_\delta$, $\lvert \theta - \theta_0 \rvert \le \delta$ üzerinden $\lvert \dot s_\theta - \dot s_{\theta_0} \rvert$'ın supremumu olsun. O zaman $\lvert \varrho_n(h) \rvert \le \frac12 \lvert h \rvert^2 ( \lvert P_n \dot s_{\theta_0} + I \rvert + P_n q_\delta )$'dır. Parantezin içindeki ilk terim, büyük sayılar yasası ve @cor:mzes-mle içindeki $V = I$ gereğince olasılıkta $0$'a gider. $P q_\delta$ ortalaması, @eq:mzes-local-lln limitinin ispatındaki gibi, küçük bir $\delta$ için küçüktür ve Markov eşitsizliği gereğince $P_n q_\delta$ büyük bir olasılıkla küçüktür.
:::

## Üç istatistik

Hipotez, $\Theta_0 \subseteq \Theta$ olmak üzere $\theta \in \Theta_0$'dır. Pürüzsüz bir parametre değişiminden sonra $k$ parametrenin $r$ tanesini sabitliyorsa hipotez *$r$ koşul koyar*. Daha kesin olarak, $\theta_0$'ın bir komşuluğundan $\mathbb{R}^k$'nin açık bir kümesi üzerine bir $g = (g_1, \ldots, g_k)$ dönüşümü vardır. Ters dönüşümü vardır, ikisi de iki kez sürekli türevlenebilirdir ve $\theta_0$ yakınında $\Theta_0$ kümesi $g_1 = \cdots = g_r = 0$ kümesidir. $\gamma = (g_1, \ldots, g_r)$ olsun ve $r \times k$ boyutlu türevi $\dot\gamma$ olsun.

$\hat\theta$ ve $\hat\theta^0$, değerleri $\Theta$'da ve $\Theta_0$'da olan kestiriciler olsun. İki özelliğe ihtiyacımız var:

1. *tutarlılık*: olasılıkta $\hat\theta \to \theta_0$ ve $\hat\theta^0 \to \theta_0$ olur;
2. *yaklaşık maksimumlar*: $\theta_0$ çevresindeki bir $B$ yuvarı için $\ell_n(\hat\theta) \ge \sup_B \ell_n - o_P(1)$ ve $\ell_n(\hat\theta^0) \ge \sup_{B \cap \Theta_0} \ell_n - o_P(1)$'dir.

Tutarlı en çok olabilirlik kestiricilerinde ikisi de vardır. Üç istatistik şunlardır:
$$ \begin{aligned} Q_n^{L} &= 2 \big( \ell_n(\hat\theta) - \ell_n(\hat\theta^0) \big) , \\ Q_n^{W} &= n \, \gamma(\hat\theta)^{\mathsf T} \big( \dot\gamma \, I^{-1} \dot\gamma^{\mathsf T} \big)^{-1} \gamma(\hat\theta) , \\ Q_n^{S} &= n \, \big( P_n s_{\hat\theta^0} \big)^{\mathsf T} I(\hat\theta^0)^{-1} \, P_n s_{\hat\theta^0} . \end{aligned} $$ {#eq:dlth-three}
İkinci satırda $\dot\gamma$ ve $I$, $\hat\theta$'da alınır. $\gamma$ dönüşümü yalnızca $\theta_0$ yakınında tanımlıdır. $\hat\theta$ başka yerdeyse $Q_n^W$'ye herhangi bir değer verin; bunun olasılığı $0$'a gider. Birinci istatistik olabilirlik oranı testine aittir (@def:hyt-lrt). $Q_n^W$ büyükse reddeden test **Wald testi**dir (Wald test). Yalnızca tam modeldeki kestirime ihtiyaç duyar ve parantez, $\sqrt n \, \gamma(\hat\theta)$'nın kovaryans matrisini kestirir. $Q_n^S$ büyükse reddeden test **skor testi**dir (score test). Yalnızca hipotez altındaki kestirime ihtiyaç duyar.

::: theorem thm:dlth-wilks (Wilks, Wald, Rao) {lean="none: not in Mathlib"}
Model $\theta_0$'da @cor:mzes-mle sonucunun koşullarını sağlasın. Hipotez doğru, yani $\theta_0 \in \Theta_0$ olsun ve $1 \le r \le k$ olmak üzere $r$ koşul koysun. $\hat\theta$ ve $\hat\theta^0$, yukarıdaki gibi tutarlı yaklaşık maksimumlar olsun. O zaman @eq:dlth-three içindeki üç istatistiğin aralarındaki farklar $o_P(1)$'dir ve her biri dağılımda $\chi^2_r$'ye yakınsar.
:::

*İspatın planı.*

1. Hipotez bir doğrusal alt uzay olacak biçimde parametreleri değiştiririz.
2. Karesel açılım iki hatanın da $O_P(1/\sqrt n)$ olduğunu gösterir.
3. $w = I^{1/2} h$ koordinatlarında log-olabilirlik neredeyse $-\frac12 \lvert Z_n - w \rvert^2$ artı bir sabittir. Demek ki $\hat\theta$, $Z_n$'ye; $\hat\theta^0$ ise onun bir alt uzaya izdüşümüne karşılık gelir (@fig:dlth-wilks-geometry).
4. Üç istatistiğin hepsi, neredeyse, $Z_n$'nin alt uzaya uzaklığının karesidir.

::: figure fig:dlth-wilks-geometry {fig=p7-dlth-wilks-geometry width=0.95 panels=2}
$k = 2$ ve $r = 1$ için ispatın geometrisi. (a) $\hat h = \sqrt n \, (\hat\theta - \theta_0)$ noktası, hipotezin doğrusu ve karesel log-olabilirliğin iki düzey eğrisi. Eğrilerden biri doğruya $\hat h^0$ noktasında değer. (b) $w = I^{1/2} h$ koordinatlarında aynı resim. Düzey eğrileri merkezi $Z_n$ olan çemberlerdir ve büyüğü doğruya $\Pi Z_n$'de değer. $Q_n^L$ istatistiği, neredeyse, bu noktalar arasındaki kesikli doğru parçasının karesidir.
:::

::: proof
*Adım 1.* $\lambda = g(\theta)$ olmak üzere $\kappa$, $g$'nin tersi olsun; $g(\theta_0) = 0$ alabiliriz. @prop:unbi-information-rules gereğince $P_{\kappa(\lambda)}$ modelinin skoru $\tilde s_\lambda = \dot\kappa^{\mathsf T} s_{\kappa(\lambda)}$, bilgisi $\tilde I = \dot\kappa^{\mathsf T} I \dot\kappa$'dır. $\tilde s_\lambda$'nın türevi, $\dot\kappa^{\mathsf T} \dot s \, \dot\kappa$'dan ve $\kappa$'nın ikinci türevleriyle $s$'nin elemanlarının çarpımlarından oluşur. $0$ yakınında $\lambda$'ya göre süreklidir ve $M$, $\lvert \dot s_\theta \rvert$'nın sınırı olmak üzere $M + \lvert s_{\theta_0} \rvert$'ın bir sabit katıyla sınırlıdır. Demek ki yeni model de koşulları sağlar. $Q_n^L$'nin değeri aynıdır. $Q_n^S$ için $s^{\mathsf T} \dot\kappa \, (\dot\kappa^{\mathsf T} I \dot\kappa)^{-1} \dot\kappa^{\mathsf T} s = s^{\mathsf T} I^{-1} s$'dir. $Q_n^W$ için $J = (\mathbf{1}_r \;\, 0)$, ilk $r$ koordinatı alan $r \times k$ boyutlu matris olsun. Koşullar artık $J \lambda = 0$'dır ve $J \tilde I^{-1} J^{\mathsf T} = J \dot g \, I^{-1} \dot g^{\mathsf T} J^{\mathsf T} = \dot\gamma \, I^{-1} \dot\gamma^{\mathsf T}$'dir. Bu yüzden bundan sonra $\theta_0 = 0$'dır ve $0$ yakınında $\Theta_0$ kümesi, boyutu $k - r$ olan $H = \{ h : Jh = 0 \}$ alt uzayıdır.

*Adım 2.* $\hat h = \sqrt n \, \hat\theta$ ve $\hat h^0 = \sqrt n \, \hat\theta^0$ olsun, $\Delta_n = G_n s_0 \Rightarrow N(0, I)$ olsun ve $c > 0$, $I$'nın en küçük özdeğeri olsun. $\ell_n(\hat\theta) - \ell_n(0) \ge - o_P(1)$ olduğundan @lem:dlth-quadratic $\frac12 ( c - o_P(1) ) \lvert \hat h \rvert^2 \le \lvert \hat h \rvert \, \lvert \Delta_n \rvert + o_P(1)$ verir. $1$'e giden bir olasılıkla bu $\frac c4 \lvert \hat h \rvert^2 \le \lvert \hat h \rvert \lvert \Delta_n \rvert + 1$ verir. $\Delta_n = O_P(1)$ olduğundan $\hat h = O_P(1)$ elde ederiz. $0$ noktası $\Theta_0$'dadır, dolayısıyla aynı akıl yürütme $\hat h^0 = O_P(1)$ verir.

*Adım 3.* $Z_n = I^{-1/2} \Delta_n$ olsun, dolayısıyla $Z_n \Rightarrow Z \sim N(0, \mathbf{1}_k)$ olur. $h_n = O_P(1)$ ve $w_n = I^{1/2} h_n$ için @eq:dlth-quadratic açılımı şudur:
$$ \ell_n \big( \tfrac{h_n}{\sqrt n} \big) - \ell_n(0) = \tfrac12 \lvert Z_n \rvert^2 - \tfrac12 \lvert Z_n - w_n \rvert^2 + o_P(1) . $$ {#eq:dlth-square}
$\hat w = I^{1/2} \hat h$ ve $\hat w^0 = I^{1/2} \hat h^0$ olsun. $\hat w$'yi $w_n = Z_n$ noktasıyla karşılaştırırız. $\hat\theta$ yaklaşık bir maksimum olduğundan $\lvert Z_n - \hat w \rvert^2 \le o_P(1)$'dir. Şimdi $\Pi$, $I^{1/2} H$ üzerine ortogonal izdüşüm olsun. $1$'e giden bir olasılıkla $I^{1/2} H$'de bulunan $\hat w^0$'ı $\Pi Z_n$ ile karşılaştırırız. İki karşılaştırma noktası, $h_n = O_P(1)$ olan $h_n/\sqrt n$ parametrelerine karşılık gelir. Demek ki $1$'e giden bir olasılıkla bu parametreler $B$'dedir, ikincisi ayrıca $\Theta_0$'dadır. Dolayısıyla şu sağlanır:
$$ \lvert Z_n - \Pi Z_n \rvert^2 + \lvert \Pi Z_n - \hat w^0 \rvert^2 = \lvert Z_n - \hat w^0 \rvert^2 \le \lvert Z_n - \Pi Z_n \rvert^2 + o_P(1) . $$
Bu, şunu verir:
$$ \hat w = Z_n + o_P(1) , \qquad \hat w^0 = \Pi Z_n + o_P(1) . $$ {#eq:dlth-argmax}

*Adım 4.* $\Pi' = \mathbf{1}_k - \Pi$ olsun. Bu matris simetrik ve idempotenttir, rankı $r$'dir. Her istatistiğin $\lvert \Pi' Z_n \rvert^2 + o_P(1)$ olduğunu gösteririz. O zaman @thm:wconv-mapping ve @thm:nlm-idempotent-chi-squared $\chi^2_r$ limit dağılımını verir.

@eq:dlth-square gereğince $Q_n^L = \lvert Z_n - \hat w^0 \rvert^2 - \lvert Z_n - \hat w \rvert^2 + o_P(1)$'dir ve @eq:dlth-argmax iddiayı verir.

@eq:mzes-segment gereğince, olasılıkta $W_n \to I$ olmak üzere, $\sqrt n \, P_n s_{\hat\theta^0} = \Delta_n - W_n \hat h^0$'dır. Bu, $I^{1/2} (Z_n - \hat w^0) + o_P(1) = I^{1/2} \Pi' Z_n + o_P(1)$'dir. Bilgi süreklidir, dolayısıyla $I(\hat\theta^0)^{-1} \to I^{-1}$ olur. Bu, $Q_n^S$ için olan iddiadır.

$K = I^{-1/2} J^{\mathsf T}$ olsun; bu, rankı $r$ olan $k \times r$ boyutlu bir matristir. O zaman $J \hat h = K^{\mathsf T} \hat w = K^{\mathsf T} Z_n + o_P(1)$'dir ve şu sağlanır:
$$ Q_n^W = (J \hat h)^{\mathsf T} \big( J I(\hat\theta)^{-1} J^{\mathsf T} \big)^{-1} J \hat h = Z_n^{\mathsf T} K (K^{\mathsf T} K)^{-1} K^{\mathsf T} Z_n + o_P(1) . $$
$K (K^{\mathsf T} K)^{-1} K^{\mathsf T}$ matrisi, $K$'nin görüntüsü üzerine ortogonal izdüşümdür. Bu görüntünün boyutu $r$'dir ve $h \in H$ için $K^{\mathsf T} I^{1/2} h = J h = 0$ olduğundan $I^{1/2} H$'ye ortogonaldir. Demek ki matris $\Pi'$'dür.
:::

Bilgi, $\theta_0$'a yakınsayan herhangi bir noktada kestirilebilir ve @eq:mzes-local-lln gereğince bu noktada $I$ yerine $- P_n \dot s$ konabilir. Teorem, hipotez altındaki limitten söz eder; alternatifleri Kısım 10.7 ele alır. P2 hipotezi, gradyanları bağımsız olan $r$ denklemle anlatır (@thm:hyt-wilks). @exr:dlth-equations bunun aynı şey olduğunu gösterir.

## İki örnek

::: example ex:dlth-table (Yeniden tablo)
Tedavi edilen bir hasta ile kontrolden bir hastanın oluşturduğu $20$ çifti $20$ gözlem olarak alın. Burada $k = 2$'dir ve $p_1 = p_2$ hipotezi bir koşul koyar. O zaman $Q^L = G = 5.134$'tür. $\hat p = 0.425$ ortak kestiriminde bilgi, $\mathbf{1}_2/(\hat p (1 - \hat p))$ matrisidir. $0.6 - 0.425$ ve $0.25 - 0.425$ farkları $\pm 0.175$'tir, dolayısıyla $Q^S = 20 \cdot 2 \cdot 0.175^2/(0.425 \cdot 0.575) = 5.013$'tür. Demek ki Pearson istatistiği skor istatistiğidir. Wald istatistiği hipotezin biçimine bağlıdır. $\gamma = p_1 - p_2$ için $20 \cdot 0.35^2/(0.6 \cdot 0.4 + 0.25 \cdot 0.75) = 5.731$'dir, bahis oranlarının oranının logaritması için ise $4.763$'tür. Öteki iki istatistik parametrelerle değişmez.
:::

::: example ex:dlth-gamma (İki gama parametresinden biri)
Süreler üstel midir? Şekil parametresi $a$ ve ortalaması $\mu$ olan gama dağılımını, ikisi de bilinmezken, ve $a = 1$ hipotezini alın. Her $a$ için en iyi $\mu$, $\bar x$'tir. $D = \ln \bar x - \frac1n \sum_i \ln x_i$ ve $\psi = (\ln \Gamma)'$ olsun. O zaman şunlar sağlanır:
$$ \tfrac1n Q^L = 2 \big( \hat a \ln \hat a - \ln \Gamma(\hat a) - (\hat a - 1)(D + 1) \big) , \qquad \ln \hat a - \psi(\hat a) = D . $$
Bilgi, şekil parametresi için elemanı $\psi'(a) - \frac1a$ olan köşegen bir matristir. Demek ki $Q^W = n (\hat a - 1)^2 (\psi'(\hat a) - 1/\hat a)$'dır. $a = 1$'de şekil parametresinin skoru $-\psi(1) - D$'dir; burada $-\psi(1) = 0.5772$ Euler sabitidir ve $\psi'(1) = \frac{\pi^2}{6}$'dır. Demek ki $Q^S = n (0.5772 - D)^2/(\frac{\pi^2}{6} - 1)$'dir. $n = 50$ ve $D = 0.40$ için $\hat a = 1.393$, $Q^L = 3.07$, $Q^W = 2.43$ ve $Q^S = 2.43$ elde ederiz. Hiçbir test $\%5$ düzeyinde reddetmez.
:::

*Güven kümeleri.* Her $c$ değeri için $\gamma(\theta) = c$ hipotezini $Q_n^L$ ile test edin. @thm:hyt-duality teoreminde olduğu gibi, reddedilmeyen $c$ değerleri $\gamma(\theta)$ için bir güven kümesi oluşturur. Kapsaması, gerçek değerin reddedilmeme olasılığıdır ve bu $1 - \alpha$'ya gider.

::: check chk:dlth-wilks
1. Bir hipotez, beş ortalamadan üçünün eşit olduğunu söylüyor. Serbestlik derecesi kaçtır?
2. $\theta = \theta_0$ basit hipotezi için üç istatistiği yazın.
3. İspat, hipotezin doğru olduğunu nerede kullanır?
:::
