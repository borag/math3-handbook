---
title: Bir sayı için niceleyiciler
source: content/P5-information-theory/11-rate-distortion/08-ratd-quantizers.md
source_hash: "e180793f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremin kodları uzun kelimeler üzerinde çalışır ve tabloları herhangi bir makine için fazla büyüktür. Bir algılayıcı çok daha basit bir şey yapar. Her sayıyı kendi başına yuvarlar. Bu neye mal olur?

::: definition def:ratd-quantizer (Skaler niceleyici) {lean="none: not in Mathlib"}
Bir **skaler niceleyici** (scalar quantizer), $\mathbb{R}$'yi *hücreler* denen sonlu ya da sayılabilir sayıda aralığa böler ve her hücreye bir nokta verir. $Q$ dönüşümü her sayıyı, hücresinin noktasına gönderir. Rastgele bir $X$ sayısı için hata kareler ortalaması $\mathbb{E} (X - Q(X))^2$'dir.
:::

Bitleri iki yoldan biriyle sayarız. $k$ hücre varsa ve her hücre numarasının uzunluğu aynıysa oran $\log k$'dir. Ardından, uzun hücre numarası kelimeleri için Bölüm 5'teki bir kod gelirse oran, hücre numarasının entropisine yakındır. Bu ikinci yola *ideal kod* deriz.

## İdeal kodlu bir ızgara

En basit niceleyici bir ızgaradır. Bütün hücrelerin genişliği $\Delta$'dır ve bir hücrenin noktası onun ortasıdır. @fig:ratd-grid bunun normal bir değişken için neye mal olduğunu gösteriyor.

::: figure fig:ratd-grid {fig=p5-ratd-grid width=0.9}
$\sigma = 1$ olan normal bir değişken için ideal kodlu bir ızgaranın kaybı. Bu, hücre numarasının entropisi eksi aynı $D$ karesel hatasındaki $\frac12 \log \frac1D$ sınırıdır. Sola doğru, daha ince ızgaralar için kayıp 0.2546 bite yaklaşır.
:::

::: proposition prop:ratd-quarter-bit (Bir çeyrek bit) {lean="none: not in Mathlib"}
$X$'in dağılımı $\mathcal{N}(0, \sigma^2)$ olsun. $\Delta > 0$ için, bütün $k$ tam sayılarına karşılık $[k \Delta, (k + 1) \Delta)$ hücrelerini orta noktalarıyla alın. $H_\Delta$ hücre numarasının entropisi, $D_\Delta$ hata kareler ortalaması olsun. $\Delta \to 0$ için
$$ \frac{D_\Delta}{\Delta^2 / 12} \to 1 \qquad \text{ve} \qquad H_\Delta - \frac12 \log \frac{\sigma^2}{D_\Delta} \to \frac12 \log \frac{2 \pi e}{12} = 0.2546 . $$ {#eq:ratd-quarter-bit}
:::

::: proof
$f$, $X$'in yoğunluğu, $p_k$ de $B_k = [k \Delta, (k + 1) \Delta)$ hücresinin olasılığı olsun. İntegraller için ortalama değer teoremi gereğince kapalı hücredeki bir $\xi_k$ için $p_k = \Delta f(\xi_k)$'dir.

*Entropi.* $- p_k \log p_k = p_k \log \frac1\Delta - \int_{B_k} f(x) \log f(\xi_k) \, dx$'tir. $k$ üzerinden toplayın ve $h(X) = - \int f \log f$'yi çıkarın. Bu şunu verir:
$$ H_\Delta - \log \frac1\Delta - h(X) = \sum_k \int_{B_k} f(x) \log \frac{f(x)}{f(\xi_k)} \, dx . $$ {#eq:ratd-grid-entropy}
Burada $\log f$ ikinci dereceden bir fonksiyondur. $B_k$ hücresindeki $x$ için
$$ \Big| \log \frac{f(x)}{f(\xi_k)} \Big| = \frac{\log e}{2 \sigma^2} \, \lvert \xi_k - x \rvert \, \lvert \xi_k + x \rvert \le \frac{\log e}{2 \sigma^2} \, \Delta \, (2 \lvert x \rvert + \Delta) . $$
Demek ki @eq:ratd-grid-entropy eşitliğinin sağ tarafının mutlak değeri en çok $\frac{\log e}{2 \sigma^2} \Delta \, (2 \, \mathbb{E} \lvert X \rvert + \Delta)$'dır. Bütün seriler yakınsaktır ve sınır $\Delta$ ile birlikte 0'a yakınsar.

*Hata.* $c_k$, $B_k$'nin ortası olsun. O zaman $\int_{B_k} (x - c_k)^2 \, dx = \frac{\Delta^3}{12}$ ve $\sum_k f(\xi_k) \frac{\Delta^3}{12} = \frac{\Delta^2}{12} \sum_k p_k = \frac{\Delta^2}{12}$'dir. Hücre üzerinde $(x - c_k)^2 \le \frac{\Delta^2}4$'tür ve $\lvert f(x) - f(\xi_k) \rvert$, en çok $\lvert f' \rvert$'nün hücre üzerindeki integrali kadardır. Demek ki
$$ \Big| D_\Delta - \frac{\Delta^2}{12} \Big| \le \sum_k \frac{\Delta^2}4 \cdot \Delta \int_{B_k} \lvert f'(x) \rvert \, dx = \frac{\Delta^3}4 \cdot 2 f(0) , $$
çünkü $f$, $f(0)$'a yükselir ve yeniden düşer. $\frac{\Delta^2}{12}$'ye bölmek birinci iddiayı verir.

*İkisi birlikte.* Bu iki adım gereğince
$$ H_\Delta - \frac12 \log \frac{\sigma^2}{D_\Delta} = \Big( H_\Delta - \log \frac1\Delta \Big) + \frac12 \log \frac{D_\Delta}{\sigma^2 \Delta^2} \to h(X) + \frac12 \log \frac1{12 \sigma^2} . $$
@eq:gchn-normal-entropy eşitliğinden $h(X) = \frac12 \log (2 \pi e \sigma^2)$'yi yerine koyun.
:::

$D_\Delta \le \sigma^2$ için $\frac12 \log \frac{\sigma^2}{D_\Delta}$ sayısı, @thm:ratd-gaussian gereğince $R(D_\Delta)$'dır. Demek ki önerme, hatası aynı olan iki yöntemi karşılaştırır. Limit $\sigma$'ya bağlı değildir. Programın $\sigma = 1$ için gösterdiği gibi, limite erken yaklaşılır. Son sütun kesin farktan yuvarlanmıştır.

| $\Delta$ | $H_\Delta$ entropisi | $D_\Delta$ karesel hatası | $R(D_\Delta)$ sınırı | kayıp |
| --- | --- | --- | --- | --- |
| 1 | 2.105 | 0.08333 | 1.792 | 0.312 |
| $\frac12$ | 3.062 | 0.02083 | 2.792 | 0.269 |
| $\frac14$ | 4.051 | 0.00521 | 3.792 | 0.258 |

Demek ki 12 bit ve daha fazlası için kimsenin rastgele kelimelerden bir tabloya ihtiyacı yoktur. Yuvarlama ve hücre numaraları için iyi bir kod yaklaşık $\%2$ kaybeder. Bir ya da iki bit için kayıp, bütünün büyük bir parçasıdır.

## Az sayıda hücre

Hücreler az olduğunda hücrelerin seçimi önemlidir. İki hücreyle başlıyoruz.

::: proposition prop:ratd-two-cells (En iyi iki hücre) {lean="none: not in Mathlib"}
$X$ normal ve varyansı 1 olsun. $\mathbb{R}$'yi bir $t$ yerinden kesen bir niceleyicinin hata kareler ortalaması en az $1 - \frac2\pi = 0.3634$'tür. $t = 0$ ve $\pm \sqrt{2 / \pi}$ noktaları için bu değere ulaşır.
:::

::: proof
$\varphi$, $X$'in yoğunluğu ve $\Phi$ dağılım fonksiyonu olsun. Simetri gereğince $t \ge 0$ alabiliriz. Olasılığı $P$ olan bir $B$ hücresi için en iyi nokta $m = \frac1P \int_B x \varphi(x) \, dx$ ortalamasıdır ve hücrenin hatası $\int_B x^2 \varphi(x) \, dx - P m^2$'dir. $\int_t^\infty x \varphi(x) \, dx = \varphi(t)$ olduğundan, en iyi noktalarıyla iki hücrenin hatası şudur:
$$ 1 - \frac{\varphi(t)^2}{1 - \Phi(t)} - \frac{\varphi(t)^2}{\Phi(t)} = 1 - \frac{\varphi(t)^2}{\Phi(t) (1 - \Phi(t))} . $$ {#eq:ratd-two-cells}
$t = 0$ için kesir $\frac{1/(2 \pi)}{1/4} = \frac2\pi$'dir ve noktalar $\pm 2 \varphi(0) = \pm \sqrt{2/\pi}$'dir.

$t > 0$ için $u = \mathbb{P}(\lvert X \rvert \le t) = 2 \Phi(t) - 1$ olsun, demek ki $\Phi(t) (1 - \Phi(t)) = \frac{1 - u^2}4$'tür. $Y$, $X$'ten bağımsız ikinci bir normal değişken olsun. O zaman $u^2$, $(X, Y)$'nin $[-t, t]^2$ karesinde bulunma olasılığıdır. Kare, yarıçapı $t \sqrt 2$ olan diskin içindedir ve @ex:jd-polar-normal gereğince bu diskin olasılığı $1 - e^{-t^2}$'dir. Demek ki $1 - u^2 \ge e^{-t^2} = 2 \pi \varphi(t)^2$'dir ve @eq:ratd-two-cells içindeki kesir en çok $\frac2\pi$'dir.
:::

Bu, @ex:ratd-one-bit içindeki 0.363 sayısını ispatlar. İki hücrenin de olasılığı $\frac12$'dir, bu yüzden ideal bir kod da hiçbir şeyden tasarruf edemez.

Daha çok hücre için böyle bir formül yoktur. Stuart Lloyd 1957 tarihli bir iç yazıda, iki adımı tekrarlayan bir yöntem betimledi [@lloyd1982].

1. Noktaları koruyun ve her sayıyı en yakın bir noktaya verin. Yeni hücreler aralıklardır.
2. Hücreleri koruyun ve her noktayı, $X$'in o noktanın hücresindeki ortalamasına taşıyın. Olasılığı 0 olan bir hücre noktasını korur.

::: proposition prop:ratd-lloyd (Lloyd'un adımları) {lean="none: not in Mathlib"}
$X$, $\mathbb{E} X^2 < \infty$ olan rastgele bir sayı olsun. Yöntemin hiçbir adımı hata kareler ortalamasını artırmaz, bu yüzden hatalar yakınsar. İkinci adım $B_i$ hücrelerinin $c_i$ noktalarını $m_i$ noktalarına taşırsa hata tam olarak şu kadar düşer:
$$ \sum_i \mathbb{P}(X \in B_i) \, (c_i - m_i)^2 . $$ {#eq:ratd-lloyd}
:::

::: proof
Birinci adımda $(X - Q(X))^2$, $\min_i (X - c_i)^2$ olur ve hiçbir hücre seçimi bunu $X$'in hiçbir değeri için küçültmez. İkinci adım için $P = \mathbb{P}(X \in B_i) > 0$ olsun ve ortalamaları $X$'in $B_i$ hücresindeki dağılımı altında alın. Orada $\mathbb{E}(X - c_i)^2 = \mathbb{E} (X - m_i)^2 + (c_i - m_i)^2$'dir, çünkü $m_i$, $X$'in ortalamasıdır. $P$ ile çarpın ve hücreler üzerinden toplayın. Hatalar artmaz ve negatif değildir, bu yüzden bir limitleri vardır.
:::

@fig:ratd-lloyd yöntemin kötü noktalardan nasıl başladığını gösteriyor.

::: figure fig:ratd-lloyd {fig=p5-ratd-lloyd width=1.0 panels=3}
Normal bir değişken ve dört nokta için Lloyd yöntemi. (a) 0, 1, 2, 3 noktaları ve hücreleriyle başlangıç. (b) Bir turdan sonra. (c) On turdan sonra. Karesel hata 0.542'den 0.312'ye ve 0.136'ya düşer.
:::

200 turdan sonra noktalar dört basamakla $\pm 0.4528$ ve $\pm 1.5104$'tür, hata 0.1175'tir. İki bit için $R(D) = 2$ sınırı $D = \frac1{16} = 0.0625$ verir.

Önerme noktaların yakınsadığını söylemez, limitin en iyi niceleyici olduğunu da söylemez. Yöntem fazla erken durabilir.

::: example ex:ratd-lloyd-stuck (Durulacak iki yer)
$X$, 0, 4, 9 sayıları üzerinde düzgün dağılsın ve iki nokta alın. 2 ve 9 noktalarının hücreleri $\{0, 4\}$ ve $\{9\}$'dur. Her nokta hücresinin ortalamasıdır, bu yüzden hiçbir şey hareket etmez. Hata $\frac{4 + 4 + 0}3 = 2.67$'dir.

0 ve 6.5 noktalarının hücreleri $\{0\}$ ve $\{4, 9\}$'dur, çünkü noktaların ortası 3.25'tir. Yine hiçbir şey hareket etmez. Ama hata $\frac{2 \cdot 2.5^2}3 = 4.17$'dir. Bir kullanıcı birçok başlangıcı dener ve en iyi sonucu alır.
:::

## Niceleyici olarak bir blok kodu

Bitler için tek harflik bir niceleyicinin yararı yoktur: biti ya korur ya da kaybeder. Bu yüzden bir kelimeyi yuvarlarız. Hata düzelten bir kod, rolleri değiştirilerek bu işi yapabilir.

::: example ex:ratd-hamming (Dört bitte yedi bit)
@ex:ccth-hamming içindeki Hamming kodunun 7 bitlik 16 kelimesi vardır ve bunların herhangi ikisi en az 3 yerde farklıdır. Demek ki 1 yarıçaplı 16 yuvar kesişmez. Her yuvarda 8 kelime vardır ve $16 \cdot 8 = 128$'dir. Yuvarlar bütün kelimeleri örter ve hiçbirini iki kez örtmez.

Bir kelimenin yerine yuvarının merkezini koyun ve merkezin numarasını 4 bitte saklayın. Hilesiz bitler için 8 kelimeden 7'sinin bir biti yanlış olur. Demek ki oran $\frac47 = 0.571$, hataların payı $\frac18 = 0.125$'tir.

$\frac47$ oranı için $1 - h(D) = \frac47$ denklemi $D = 0.0876$ sınırını verir. $\frac18$ payı için sınır yalnızca $1 - h(\frac18) = 0.456$ bit ister. 7 bitlik 16 kelimeden oluşan rastgele bir tabloda, @eq:ratd-random-table gereğince ortalama pay 0.179'dur. Demek ki Hamming kodu, uzunluğu aynı olan rastgele bir tablodan çok daha iyidir ve yine de sınırda değildir.
:::

::: check chk:ratd-quantizers
1. Bir algılayıcı $\sigma = 1$ olan normal sayılar veriyor ve bunları $\Delta = 0.1$ olan bir ızgaraya yuvarlıyoruz. İdeal bir kod her sayı için yaklaşık kaç bit gerektirir?
2. $X$, $[0, 1]$ üzerinde düzgün dağılsın; 0 ve $\frac12$ noktalarını, kendilerine en yakın sayılardan oluşan hücreleriyle alın. Lloyd yönteminin ikinci adımı hatayı ne kadar düşürür?
3. Bir ızgaranın kaybı neden yalnızca $\frac\Delta\sigma$'ya bağlıdır?
:::
