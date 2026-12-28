---
title: Normal kaynaklar
source: content/P5-information-theory/11-rate-distortion/06-ratd-gaussian.md
source_hash: "f4530fda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sıcaklık ya da bir sesin basıncı gerçek bir sayıdır ve onu sonlu sayıda bitle saklarız. Demek ki bozulma hiçbir zaman 0 olamaz. Karesel hatayı ölçer ve en basit modeli, normal dağılımlı bağımsız sayıları alırız.

@fig:ratd-gaussian bu kısmın sonucunu gösteriyor. Eğrinin kısa bir formülü vardır: her sayı için fazladan her bit, karesel hatayı 4'e böler.

::: figure fig:ratd-gaussian {fig=p5-ratd-gaussian width=1.0}
Varyansı 1 olan normal bir değişken için bit cinsinden $\frac12 \log \frac1D$ sınırı. Dolu noktalar, @sec:ratd-quantizers kısmındaki Lloyd adımlarıyla bulunan 2, 3, 4 ve 8 hücreli niceleyicilerdir; bütün hücre numaralarının uzunluğu aynı ve sabittir. İçi boş noktalar, hücre numaraları için ideal bir kodla, 2 ve 1 genişliğindeki ızgaralardır.
:::

Alfabe artık $\mathbb{R}$'dir, bu yüzden @def:ratd-code yeni sözler gerektirir. *$M$ kelimeli bir kod*un, $\mathbb{R}^n$'nin noktalarından oluşan bir $c_1, \ldots, c_M$ tablosu ve her $x \in \mathbb{R}^n$ için bir $c(x)$ satırı seçen bir dönüşümü vardır. Bu dönüşümün hücrelerinin, karesel hatanın ortalaması var olacak biçimde olduğunu varsayarız. Ortalama bozulma $\frac1n \mathbb{E} \sum_i (X_i - c(X)_i)^2$'dir.

::: theorem thm:ratd-gaussian (Normal kaynak, karesel hata) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ bağımsız olsun ve dağılımları, $\sigma > 0$ ile $\mathcal{N}(0, \sigma^2)$ olsun; $0 < D \le \sigma^2$ olsun.

1. Her $n \ge 1$ için, $M$ kelimeli ve ortalama bozulması en çok $D$ olan bir kod şunu sağlar:
$$ \frac{\log M}n \ge \frac12 \log \frac{\sigma^2}D . $$ {#eq:ratd-gaussian}
2. Her $R > \frac12 \log \frac{\sigma^2}D$ ve bütün büyük $n$'ler için $M \le 2^{nR}$ kelimeli ve ortalama bozulması en çok $D$ olan bir kod vardır.
:::

Bu kaynak için $R(D)$, ortalama bozulması en çok $D$ olan bütün kodların oranlarının infimumu olsun. Teorem, $0 < D \le \sigma^2$ için $R(D) = \frac12 \log \frac{\sigma^2}D$ olduğunu söyler. $D \ge \sigma^2$ için bir kelime yeterlidir: sıfırlardan oluşan kelime.

Planın dört adımı vardır.

1. Karşıt için kaynağın yoğunluğunu, her kelimenin çevresinde bir tane olmak üzere $M$ normal yoğunlukla karşılaştırırız. Hepsinin integrali 1'dir.
2. Kodlar için, normal gürültülü $V = aX + Z$ geriye doğru kanalını kurarız.
3. @thm:ratd-coding uygulanabilsin diye $X$ ve $V$'yi sonlu sayıda değere yuvarlarız.
4. Yuvarlama bilgiyi artırmaz ve bozulmayı istediğimiz kadar az değiştirir.

## Karşıt

::: proof
*Madde 1.* $f$, $\mathcal{N}(0, \sigma^2)$'nin yoğunluğu olsun ve bir $c$ sayısı için $f_c$, $\mathcal{N}(c, D)$'nin yoğunluğu olsun. Gerçek $x$ ve $c$ için şunu koyun:
$$ s(x, c) = \log \frac{f_c(x)}{f(x)} = \frac12 \log \frac{\sigma^2}D + \frac{\log e}2 \Big( \frac{x^2}{\sigma^2} - \frac{(x - c)^2}D \Big) . $$ {#eq:ratd-gaussian-score}
$X$'in dağılımı $\mathcal{N}(0, \sigma^2)$ ise her $c$ için
$$ \mathbb{E} \, 2^{s(X, c)} = \int f(x) \frac{f_c(x)}{f(x)} \, dx = \int f_c(x) \, dx = 1 . $$ {#eq:ratd-gaussian-one}

Tablonun bir $c = (c_1, \ldots, c_n)$ kelimesi için $S(x, c) = \sum_i s(x_i, c_i)$ olsun. $X_i$'ler bağımsızdır, bu yüzden $2^{S(X, c)}$ çarpımının ortalaması, @eq:ratd-gaussian-one biçiminde $n$ ortalamanın çarpımıdır ve 1'dir. Buradan $M$ kelime üzerinden $Y = \sum_c 2^{S(X, c)}$ sonlu toplamının ortalaması $M$'dir.

$Y$ toplamı en az seçilen kelimenin terimi kadardır. Logaritma, $M$ noktasındaki teğetinin altında kalır. İkisi birlikte
$$ S(X, c(X)) \le \log Y \le \log M + \Big( \frac YM - 1 \Big) \log e . $$
Ortalama alın. Sağ taraf $\log M$ olur. $D'$ kodun ortalama bozulması olsun. @eq:ratd-gaussian-score ve $\mathbb{E} X_i^2 = \sigma^2$ gereğince sol taraf
$$ \frac n2 \log \frac{\sigma^2}D + \frac{n \log e}2 \Big( 1 - \frac{D'}D \Big) , $$
sayısıdır ve $D' \le D$ olması son terimi negatif olmayan yapar. Bu, madde 1'i ispatlar.

*Madde 2.* Önce $D < \sigma^2$ olsun. Her $\delta > 0$ ve her $R > R_0 = \frac12 \log \frac{\sigma^2}D$ için, bütün büyük $n$'lerde, $M \le 2^{nR}$ kelimeli ve ortalama bozulması en çok $D + \delta$ olan kodların var olduğunu ispatlarız. Sonra bunu, @cor:ratd-achievable içindeki gibi, biraz daha küçük bir $D$ için kullanırız ve $\delta$ ortadan kalkar. $D = \sigma^2$ için sıfırlardan oluşan kelime işe yarar.

*Geriye doğru kanal.* $a = 1 - \frac D{\sigma^2}$ olsun, demek ki $0 < a < 1$'dir. $Z$'nin dağılımı $\mathcal{N}(0, aD)$ olsun ve $Z$, $X$'ten bağımsız olsun; $V = aX + Z$ olsun. @ex:jd-normal-sum gereğince $V$ normaldir ve varyansı $a^2 \sigma^2 + aD = a(\sigma^2 - D) + aD = a \sigma^2$'dir. Ayrıca
$$ \mathbb{E} (X - V)^2 = (1 - a)^2 \sigma^2 + aD = \frac{D}{\sigma^2} D + aD = D . $$

*Yuvarlama.* $k \ge 1$ bir tam sayı ve $\Delta = \frac1k$ olsun. $[-k, k)$ aralığını $\Delta$ genişliğinde hücrelere bölün ve $(-\infty, -k)$ ile $[k, \infty)$ kuyruklarını ekleyin. $\rho$ dönüşümü bir hücreyi orta noktasına, kuyrukları $-k$ ve $k$'ye gönderir. $X' = \rho(X)$ ve $\hat X = \rho(V)$ olsun. İkisinin de sonlu sayıda değeri vardır ve her $x'$ değerinin olasılığı pozitiftir.

*Bilgi.* Bir $x'$ değeri için $g_{x'}$, $X' = x'$ verildiğinde $V$'nin yoğunluğu, $g$ de $V$'nin yoğunluğu olsun. Demek ki $g = \sum_{x'} \mathbb{P}(X' = x') \, g_{x'}$'tür. $X' = x'$ verildiğinde $V$ değişkeni, $Z$ artı bağımsız bir değişkendir ve bu değişkenin bir aralık üzerinde uysal bir yoğunluğu vardır. @prop:gchn-sum gereğince $g_{x'}$ uysaldır ve
$$ h(V \mid X' = x') := - \int g_{x'} \log g_{x'} \ge h(Z) . $$ {#eq:ratd-gaussian-entropy}
$B$ bir hücre, $t_0 = \frac{\mathbb{P}(V \in B \mid X' = x')}{\mathbb{P}(V \in B)}$ ve $\phi(t) = t \log t$ olsun. $t_0$ sayısı pozitiftir, çünkü $g_{x'}$ yoğunluğu pozitiftir. Dışbükey $\phi$ fonksiyonu $t_0$'daki teğetinin üstünde kalır. $t = \frac{g_{x'}(v)}{g(v)}$ koyun, $g(v)$ ile çarpın ve $B$ üzerinde integral alın. Teğetin doğrusal teriminin integrali 0'dır, bu yüzden
$$ \int_B g_{x'} \log \frac{g_{x'}}g \, dv \ge \mathbb{P}(V \in B) \, \phi(t_0) = \mathbb{P}(V \in B \mid X' = x') \log \frac{\mathbb{P}(V \in B \mid X' = x')}{\mathbb{P}(V \in B)} . $$ {#eq:ratd-gaussian-cells}
Bu, bir hücre için log-toplam eşitsizliğidir. Hücreler üzerinden toplayın, $\mathbb{P}(X' = x')$ ile çarpın ve $x'$ üzerinden toplayın. Sağ taraflar $I(X'; \hat X)$'i verir. $g_{x'} |\log g|$ fonksiyonlarının integralleri @lem:gchn-tame gereğince yakınsaktır, bu yüzden sol taraflar $h(V) - \sum_{x'} \mathbb{P}(X' = x') \, h(V \mid X' = x')$ verir. @eq:ratd-gaussian-entropy gereğince
$$ I(X'; \hat X) \le h(V) - h(Z) = \frac12 \log \frac{2 \pi e \, a \sigma^2}{2 \pi e \, a D} = R_0 . $$ {#eq:ratd-gaussian-information}

*Bozulma.* Sonlu $X'$ kaynağı için $d(x', \hat x) = \mathbb{E} \big( (X - \hat x)^2 \mid X' = x' \big)$ bozulma fonksiyonunu alırız. Bu, sonlu sayılardan oluşan sonlu bir tablodur, çünkü $X$'in bir ikinci momenti vardır. $X^\circ$, $X$'in aynı hücreden ikinci bir çekilişi olsun: $X'$ verildiğinde $X$ ve $V$'den bağımsızdır ve dağılımı, $X'$ verildiğinde $X$'in dağılımıdır. @thm:tower-rule gereğince $\mathbb{E} \, d(X', \hat X) = \mathbb{E} (X^\circ - \hat X)^2$'dir. Şöyle yazın:
$$ X^\circ - \hat X = (X - V) + w \qquad \text{burada } w = (X^\circ - X) + (V - \hat X) . $$
Her $\theta > 0$ için $(u + w)^2 \le (1 + \theta) u^2 + (1 + \frac1\theta) w^2$'dir, bu yüzden
$$ \mathbb{E} \, d(X', \hat X) \le (1 + \theta) D + \Big( 1 + \frac1\theta \Big) \mathbb{E} \, w^2 . $$ {#eq:ratd-gaussian-distortion}
Sınırlı hücrelerde $|X^\circ - X|$ ve $|V - \hat X|$ en çok $\Delta$'dır. Bir kuyrukta $(X^\circ - X)^2 \le X^2 + (X^\circ)^2$ ve $(V - \hat X)^2 \le V^2$'dir. $|X| \ge k$ olayı üzerinde $X^2 \le \frac{X^4}{k^2}$'dir ve $V$ aynı biçimde ele alınır. Demek ki
$$ \mathbb{E} \, w^2 \le 2 \, \mathbb{E} (X^\circ - X)^2 + 2 \, \mathbb{E} (V - \hat X)^2 \le 4 \Delta^2 + \frac{4 \, \mathbb{E} X^4 + 2 \, \mathbb{E} V^4}{k^2} . $$
Dördüncü momentler sonludur, bu yüzden $k \to \infty$ için $\mathbb{E} \, w^2 \to 0$ olur. Önce $\theta$'yı, sonra $k$'yi, @eq:ratd-gaussian-distortion en çok $D + \frac\delta2$ olacak biçimde seçeriz.

*Kod.* Sonlu $X'$ kaynağı ve $d$ tablosu için @eq:ratd-gaussian-information, $R(D + \frac\delta2) \le R_0 < R$ olduğunu söyler. @thm:ratd-coding gereğince bütün büyük $n$'ler için $M \le 2^{nR}$ olan bir kod $\mathbb{E} \, d(X'^n, \hat X^n) \le D + \delta$ sağlar. Onu gerçek kaynak için kullanırız: her $X_i$'yi $X'_i$'ye yuvarlayın, sonra kodu uygulayın. Cevap yalnızca $X'^n$'ye bağlıdır. $X'^n$ verildiğinde $X_i$ sayısının dağılımı, $X$'in $X'_i$ hücresindeki dağılımıdır. Demek ki $\mathbb{E}(X_i - \hat X_i)^2 = \mathbb{E} \, d(X'_i, \hat X_i)$'dir ve ortalama bozulma en çok $D + \delta$'dır.
:::

$a$ ve $V$'nin bir anlamı vardır. En iyi cevaplar, varyansı $\sigma^2$ olan normal sayılar değildir. Daha küçük olan $\sigma^2 - D$ varyansına sahiptirler; @ex:ratd-coin içindeki para için en iyi cevaplarda daha az bir bulunması da bunun gibidir.

::: example ex:ratd-one-bit (Her sayı için bir bit)
$\sigma = 1$ olsun. Her sayı için bir bitle sınır $D = \frac14$'tür. Basit yol, işareti saklar ve $\pm \sqrt{2/\pi} = \pm 0.798$ cevabını verir. @sec:ratd-quantizers kısmının gösterdiği gibi karesel hatası $1 - \frac2\pi = 0.363$'tür. Bu hata için sınır yalnızca $\frac12 \log \frac1{0.363} = 0.730$ bit ister. Demek ki uzun kelimeler için bir kod, bitlerin dörtte birinden fazlasından tasarruf edebilir.
:::

Karşıtın ispatı kullandığımızdan fazlasını verir. Ortalama bozulması $D'$ ne olursa olsun, *her* kod için $\frac{\log M}n \ge \frac12 \log \frac{\sigma^2}D + \frac{\log e}2 (1 - \frac{D'}D)$ olduğunu söyler. $D'$'nün bir fonksiyonu olarak sağ taraf, eğrinin $D$ noktasındaki teğetidir. Sonraki kısım böyle doğruları herhangi bir kaynak için kullanır.

::: check chk:ratd-gaussian
1. Normal bir değişkenin standart sapması 8'dir. 1 karesel hatası için her sayı kaç bit gerektirir?
2. Her sayı için bir bit ekliyorsunuz. Hatanın tipik büyüklüğüne, yani $D$'nin köküne ne olur?
3. İspatın 2. maddesinde $\sigma = 1$ ve $D = \frac14$ için $a$ ve $V$'nin dağılımı nedir?
4. İspat neden $X$'i yuvarlar? @thm:ratd-coding teoremini neden $X$'in kendisine uygulayamayız?
:::
