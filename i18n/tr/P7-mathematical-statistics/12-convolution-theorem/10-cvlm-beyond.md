---
title: Sonlu sayıda parametrenin ötesi
source: content/P7-mathematical-statistics/12-convolution-theorem/10-cvlm-beyond.md
source_hash: "62adae23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verinin dağılımı hakkında yalnızca varyansının sonlu olduğunu biliyoruz. Gerçek dağılımdan, tek parametreli birçok küçük model geçer ve bunların her biri ortalama için bir sınır verir.

## Dağılım eğrileri

$P$, $\mathbb{R}$ üzerinde, ortalaması $\mu_P$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bir dağılım olsun. $g$, $\int g \, dP = 0$ ve $E_P g^2 > 0$ olan sınırlı bir Borel fonksiyonu olsun. Küçük $\lvert t \rvert$ için
$$ dP_{t,g} = (1 + t g) \, dP $$ {#eq:cvlm-tilt}
bir olasılık ölçüsüdür. Bu, parametresi tek bir $t$ gerçek sayısı olan bir modeldir ve $P_{0,g} = P$'dir. $\lvert t g \rvert \le \frac12$ için $\lvert \sqrt{1 + tg} - 1 - \frac12 t g \rvert \le t^2 g^2$'dir. Demek ki model $t = 0$'da, $g$ skoru ve $E_P g^2$ bilgisiyle, karesel ortalamada türevlenebilirdir. $P_{t,g}$'nin ortalaması şudur:
$$ \mu_P + t \, E_P [x g(x)] = \mu_P + t \, E_P [(x - \mu_P) g(x)] . $$ {#eq:cvlm-mean-curve}
@thm:cvlm-convolution gereğince bu küçük modelde ortalama için sınır şudur:
$$ v_g = \frac{\big( E_P [(x - \mu_P) g(x)] \big)^2}{E_P g^2} . $$ {#eq:cvlm-vg}

Dağılımı bilmeyen bir kestirici bütün bu eğriler boyunca iyi olmalıdır (@fig:cvlm-submodels).

::: theorem thm:cvlm-mean (Bilinmeyen bir dağılımın ortalaması) {lean="none: rests on thm:cvlm-convolution"}
$P$'nin ortalaması $\mu_P$ ve varyansı $\sigma^2 \in (0, \infty)$ olsun.

1. $v_g$'nin yukarıdaki gibi bütün sınırlı $g$'ler üzerinden supremumu $\sigma^2$'dir.
2. Öyle ortak bir $L$ dağılımı olsun ki böyle her $g$ için $T_n$ kestiricileri, $(P_{t,g})$ modelinde $t = 0$'da ortalama için $L$ limit dağılımıyla düzenli olsun. O zaman bir $M$ dağılımı için $L = N(0, \sigma^2) * M$'dir.
3. Örneklem ortalaması bu anlamda, $L = N(0, \sigma^2)$ ile, düzenlidir.
:::

::: proof
*Madde 1.* Cauchy-Schwarz eşitsizliği gereğince $v_g \le E_P (x - \mu_P)^2 = \sigma^2$'dir. $c > 0$ için $f_c(x) = (x - \mu_P) \mathbf{1}\{\lvert x - \mu_P \rvert \le c\}$ ve $g_c = f_c - E_P f_c$ olsun. Bu fonksiyon sınırlıdır ve ortalaması $0$'dır. $c \to \infty$ iken $f_c \to x - \mu_P$ olur ve $\lvert f_c \rvert \le \lvert x - \mu_P \rvert$'dir. Baskın yakınsaklıkla $E_P f_c \to 0$, $E_P g_c^2 \to \sigma^2$ ve $E_P [(x - \mu_P) g_c] \to \sigma^2$ olur. Demek ki $v_{g_c} \to \sigma^2$ olur.

*Madde 2.* Büyük bir $c$ ile $g = g_c$ olsun, dolayısıyla $v_g > 0$'dır. @thm:cvlm-convolution gereğince $L = N(0, v_g) * M_g$'dir. Demek ki $\varphi_L(u) \, e^{\frac12 v_g u^2}$, $M_g$'nin karakteristik fonksiyonudur. $c \to \infty$ iken bu fonksiyonlar her $u$ için, $0$'da sürekli olan $\varphi_L(u) \, e^{\frac12 \sigma^2 u^2}$'ye yakınsar. @thm:chf-levy-continuity gereğince bu, bir $M$ dağılımının karakteristik fonksiyonudur. Demek ki $\varphi_L$, $N(0, \sigma^2)$ ile $M$'nin karakteristik fonksiyonlarının çarpımıdır.

*Madde 3.* $a(x) = x - \mu_P$ ile $\sqrt n \, (\bar X - \mu_P) = n^{-1/2} \sum_i a(X_i)$'dir. @eq:cvlm-mean-curve gereğince ortalamanın eğri boyunca türevi $E_P [a g]$'dir. Bu, @eq:cvlm-condition koşuludur. @prop:cvlm-linear-regular gereğince örneklem ortalaması $L = N(0, E_P a^2)$ ile düzenlidir.
:::

Demek ki bir model olmadan, ortalamanın hiçbir düzenli kestiricisi örneklem ortalamasından daha iyi değildir. Bir modelle daha iyi olabilir: lojistik bir dağılım için sınır $3$, varyans $3.290$'dır.

::: figure fig:cvlm-submodels {fig=p7-cvlm-submodels width=0.98 panels=2}
Ortalaması $1$ ve varyansı $1$ olan $P$ üstel dağılımından geçen dağılım eğrileri. (a) $P$'nin (düz) ve $t = 0.4$ için $P_{t,g}$'nin yoğunluğu: $g = \mathrm{sign}(x - \ln 2)$ için (kesikli) ve $c = 2$ ile $g = g_c$ için (kalın, renkli). (b) Yönü $g_c$ olan eğrilerin $v_{g_c}$ sınırının $c$'ye göre grafiği. $1$ varyansına (kesikli doğru) çıkar. Noktalı doğru, işaret fonksiyonunun $0.480$ sınırıdır.
:::

## Genel teorinin sözcükleri

Aynı ispat, $b \colon \mathcal{X} \to \mathbb{R}^d$'nin ikinci momentleri sonlu olmak üzere, birkaç $E_P b$ ortalamasının türevlenebilir bir $F$ fonksiyonu için de geçerlidir. $\dot F$, $E_P b$'deki türev olmak üzere $a = \dot F (b - E_P b)$ olsun. $E_P a^2 > 0$ ise teorem, $\sigma^2$ yerine $E_P a^2$ ve $\bar X$ yerine örneklem ortalamalarının $F$'si ile geçerlidir. Bir örnek örneklem korelasyonudur (@exr:cvlm-correlation).

Bir modelde $P$'den geçen bütün pürüzsüz eğrilerin $g$ skorları, modelin $P$'deki *teğet uzayını* gerer. $k$ parametreyle boyutu en çok $k$'dir. $P$ hakkında hiçbir şey bilinmiyorsa bu, ortalaması $0$ olan bütün $g \in L^2(P)$'lerin uzayıdır. P16 bu iki durumun arasındaki modelleri inceler.

::: check chk:cvlm-beyond
1. $P$'nin dağılım fonksiyonu sürekli ve $q$ onun ortancası olmak üzere, $g = \mathrm{sign}(x - q)$ için $v_g$'yi hesaplayın. Onu $E_P \lvert x - q \rvert$ ile ifade edin.
2. $P$'nin, ortalamasına göre simetrik olduğu bilinsin. Merkezi sabit olan eğriler için hangi $g$ fonksiyonları kabul edilir?
3. Madde 2 neden bütün $g$'ler için aynı $L$ dağılımını ister?
:::
