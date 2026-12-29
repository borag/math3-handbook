---
title: Airy fonksiyonları
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/06-sdpt-airy.md
source_hash: "ddaf1db0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ai ve Bi için integraller

[[airy-equation|Airy denklemi]] $w'' = xw$'nin $\mathrm{Ai}$ ve $\mathrm{Bi}$ çözümleri N4'te kuvvet serileriyle tanımlanır (@eq:frob-ai-bi). N4 bunların büyük $|x|$ için biçimlerini de ifade eder ve ispatı bu cilde bırakır. İntegrallere gereksinimimiz var. $e^{t^3/3}$ fonksiyonu, $\operatorname{Re} t^3 < 0$ olan üç sektörde, yani $e^{\pm i\pi/3}$ ve $-1$ yönlerinin çevresinde hızlı azalır.

::: proposition prop:sdpt-airy-integral (Airy fonksiyonları için integraller) {lean="none: the Airy functions are not in Mathlib"}
$C$, $\infty e^{-i\pi/3}$'ten 0'a gelen ışın ile 0'dan $\infty e^{i\pi/3}$'e giden ışından oluşsun. $D_\pm$, $-\infty$'dan 0'a gelen yarı doğru ile 0'dan $\infty e^{\pm i\pi/3}$'e giden ışından oluşsun. O zaman bütün $x \in \mathbb{C}$ için
$$ \mathrm{Ai}(x) = \frac{1}{2\pi i} \int_C e^{t^3/3 - xt} \, dt , \qquad \mathrm{Bi}(x) = \frac{1}{2\pi} \int_{D_+} e^{t^3/3 - xt} \, dt + \frac{1}{2\pi} \int_{D_-} e^{t^3/3 - xt} \, dt . $$ {#eq:sdpt-airy-integral}
:::

::: proof
*Üç ışın.* $t = re^{\pm i\pi/3}$ ve $t = -r$ ışınları üzerinde $t^3 = -r^3$ ve $|e^{t^3/3 - xt}| \le e^{-r^3/3 + |x| r}$'dir. Demek ki @lem:gmfn-parameter gereğince her ışın üzerindeki integral $x$'in bir tam fonksiyonudur ve integral işareti altında türev alabiliriz.

*Denklem.* $P$, $C$, $D_+$ ya da $D_-$ olmak üzere $w(x) = \int_P e^{t^3/3 - xt} \, dt$ olsun. O zaman
$$ w''(x) - xw(x) = \int_P (t^2 - x) \, e^{t^3/3 - xt} \, dt = 0 , $$
Çünkü integrand, $P$'nin iki ucunda da 0'a yakınsayan $e^{t^3/3 - xt}$'nin türevidir. Demek ki @eq:sdpt-airy-integral içindeki iki sağ taraf da $w'' = xw$'nin tam fonksiyon olan çözümleridir. Denklem, $w$'nin kuvvet serisinin bütün katsayılarını $w(0)$ ve $w'(0)$'dan verir. Demek ki yalnızca bu iki değeri karşılaştırmamız gerekir.

*0'daki değerler.* $m = 0, 1$ için şöyle olsun:
$$ k_m = \int_0^\infty r^m e^{-r^3/3} \, dr = 3^{(m-2)/3} \, \Gamma \Big( \frac{m+1}{3} \Big) , $$
Bu, $u = \frac{r^3}{3}$ değişken değiştirmesiyle bulunur. $t^m e^{t^3/3}$'ün 0'dan $e^{\pm i\pi/3}$ yönündeki ışın üzerindeki integrali $e^{\pm i(m+1)\pi/3} \, k_m$'dir, $-\infty$'dan 0'a gelen yarı doğru üzerindeki integrali ise $(-1)^m k_m$'dir. @eq:sdpt-airy-integral içindeki birinci integralin ve türevinin 0'daki değerleri şunlardır:
$$ \frac1\pi \sin \frac\pi3 \; k_0 = \frac{\sqrt3}{2\pi} \, 3^{-2/3} \, \Gamma \big( \tfrac13 \big) , \qquad - \frac1\pi \sin \frac{2\pi}3 \; k_1 = - \frac{\sqrt3}{2\pi} \, 3^{-1/3} \, \Gamma \big( \tfrac23 \big) . $$
$\Gamma(\frac13) \Gamma(\frac23) = \frac{2\pi}{\sqrt3}$ (@thm:gz-reflection) olduğundan bunlar $c_1 = \frac{3^{-2/3}}{\Gamma(2/3)}$ ve $-c_2 = - \frac{3^{-1/3}}{\Gamma(1/3)}$, yani @eq:frob-ai-bi içindeki $\mathrm{Ai}(0)$ ve $\mathrm{Ai}'(0)$ değerleridir. İkinci formül için değerler şunlardır:
$$ \frac{1}{2\pi} \Big( 2k_0 + 2\cos\frac\pi3 \; k_0 \Big) = \frac{3k_0}{2\pi} = \sqrt3 \, c_1 , \qquad - \frac{1}{2\pi} \Big( {-2k_1} + 2\cos\frac{2\pi}3 \; k_1 \Big) = \frac{3k_1}{2\pi} = \sqrt3 \, c_2 , $$
Bunlar da $\mathrm{Bi}(0)$ ve $\mathrm{Bi}'(0)$'dır.
:::

$C$ yolunu kaydırabiliriz. $\delta > 0$ ve $|\arg t \mp \frac\pi3| \le \frac\pi6 - \delta$ için $\operatorname{Re} t^3 \le -|t|^3 \sin 3\delta$'dır. Demek ki böyle bir sektörde $|t| = R$ çemberinin bir yayının $R \to \infty$ limitinde katkısı yoktur. Cauchy teoremi gereğince $C$'nin yerine, iki ucunun yakınında bu sektörlerde kalan herhangi bir yol konabilir.

## Açılımlar

$x > 0$ için $\frac{t^3}3 - xt$ üssünün eyer noktaları $\pm\sqrt x$'tir. $C$ yolu $\sqrt x$'ten geçebilir ve orada en iyi basit yol düşey doğrudur. $\mathrm{Ai}(-x)$ için üs $\frac{t^3}3 + xt$'dir, eyer noktaları $\pm i\sqrt x$'tir ve yola ikisi de gerekir. @fig:sdpt-airy-paths iki durumu gösteriyor.

::: figure fig:sdpt-airy-paths {fig=n23-sdpt-airy-paths width=1}
$\frac{t}{\sqrt x}$ düzleminde en dik iniş yolları. Boyalı: $\operatorname{Re} t^3 < 0$ olan sektörler. Solda, $\mathrm{Ai}(x)$ için: yol, 1 eyer noktasından geçen bir hiperbol koludur. Öteki eyer noktası $-1$ onun üzerinde değildir. Sağda, $\mathrm{Ai}(-x)$ için: yol aşağıdan $-i$'den geçerek gelir, sola $-\infty$'a gider, geri döner ve $i$'den geçer.
:::

::: theorem thm:sdpt-airy (Büyük argümanlar için Airy fonksiyonları) {lean="none: the Airy functions are not in Mathlib"}
Şöyle olsun:
$$ u_k = \frac{(2k + 1)(2k + 3) \cdots (6k - 1)}{216^k \, k!} \quad (k \ge 1) , \qquad u_0 = 1 , $$ {#eq:sdpt-uk}
Demek ki $u_1 = \frac{5}{72}$ ve $u_2 = \frac{385}{10\,368}$'dir. $\zeta = \frac23 x^{3/2}$ ve $x \to +\infty$ olsun. O zaman
$$ \mathrm{Ai}(x) \sim \frac{e^{-\zeta}}{2 \sqrt\pi \, x^{1/4}} \sum_{k=0}^\infty (-1)^k \frac{u_k}{\zeta^k} , \qquad \mathrm{Bi}(x) \sim \frac{e^{\zeta}}{\sqrt\pi \, x^{1/4}} \sum_{k=0}^\infty \frac{u_k}{\zeta^k} , $$ {#eq:sdpt-airy-plus}
ve
$$ \mathrm{Ai}(-x) = \frac{1}{\sqrt\pi \, x^{1/4}} \Big( \cos \big( \zeta - \tfrac\pi4 \big) + O \Big( \frac1\zeta \Big) \Big) , \quad \mathrm{Bi}(-x) = \frac{1}{\sqrt\pi \, x^{1/4}} \Big( {-\sin} \big( \zeta - \tfrac\pi4 \big) + O \Big( \frac1\zeta \Big) \Big) . $$ {#eq:sdpt-airy-minus}
$\mathrm{Ai}$'nin açılımı karmaşık $x$ için de geçerlidir: her $\delta > 0$ ile $|\operatorname{Arg} x| \le \pi - \delta$ için düzgün olarak ve $x$'in esas kuvvetleriyle.
:::

İspat önce yolu $\sqrt x$'ten geçen düşey doğruya kaydırır. Orada Watson lemması bütün terimleri verir. Öteki üç durum, karmaşık yönlerdeki $\mathrm{Ai}$'den çıkar.

::: proof
*Düşey doğru.* $x > 0$ olsun. $C$'nin yerine, aşağıdan yukarıya $\operatorname{Re} t = \sqrt x$ doğrusunun konabileceğini ileri sürüyoruz. Büyük bir $R$ için $|t| = R$'nin, doğrudan $e^{i\pi/3}$ yönündeki ışına uzanan yayını ele alın. Üzerinde $a = \operatorname{Re} t$, $\sqrt x \le a \le \frac R2$'yi sağlar ve $(\operatorname{Im} t)^2 = R^2 - a^2$ ile şunu elde ederiz:
$$ \operatorname{Re} \Big( \frac{t^3}3 - xt \Big) = a \Big( \frac{4a^2}{3} - R^2 - x \Big) \le - \frac{2a R^2}{3} \le - \frac{2 \sqrt x}{3} \, R^2 . $$
Yayın uzunluğu en çok $R$'dir, dolayısıyla üzerindeki integral 0'a yakınsar. Aynısı gerçek eksenin altında da geçerlidir. $t = \sqrt x + is$ ile üs $\frac{t^3}{3} - xt = -\zeta - \sqrt x \, s^2 - \frac{is^3}3$'tür. Demek ki
$$ \mathrm{Ai}(x) = \frac{e^{-\zeta}}{2\pi} \int_{-\infty}^\infty e^{-\sqrt x \, s^2 - is^3/3} \, ds = \frac{e^{-\zeta}}{2\pi} \int_0^\infty e^{-\sqrt x \, u} \, u^{-1/2} \cos \Big( \frac{u^{3/2}}3 \Big) \, du , $$ {#eq:sdpt-airy-watson}
Burada $s$'nin iki işaretini birlikte aldık ve $u = s^2$ koyduk. Son integral $\operatorname{Re} \sqrt x > 0$ için yakınsar ve @lem:gmfn-parameter gereğince orada holomorftur. Demek ki özdeşlik teoremi gereğince @eq:sdpt-airy-watson, yarıklı düzlemdeki bütün $x$'ler için geçerlidir.

*Terimler.* Küçük $u$ için $u^{-1/2} \cos \big( \frac13 u^{3/2} \big) = \sum_k \frac{(-1)^k}{9^k (2k)!} \, u^{3k - 1/2}$'dir. $z = \sqrt x$ değişkeniyle Watson lemması (@thm:asxp-watson) şunu verir:
$$ \int_0^\infty e^{-\sqrt x \, u} \, u^{-1/2} \cos \Big( \frac{u^{3/2}}3 \Big) \, du \sim x^{-1/4} \sum_{k=0}^\infty (-1)^k \, \frac{\Gamma(3k + \frac12)}{9^k (2k)!} \, x^{-3k/2} , $$
Bu, $|\operatorname{Arg} \sqrt x| \le \frac\pi2 - \frac\delta2$ için düzgün olarak geçerlidir. Şimdi $x^{-3/2} = \frac{2}{3\zeta}$'dır. Demek ki $k$ numaralı terim $(-1)^k \sqrt\pi \, u_k \, \zeta^{-k}$'dir; burada
$$ u_k = \Big( \frac{2}{27} \Big)^k \frac{\Gamma(3k + \frac12)}{\sqrt\pi \, (2k)!} . $$ {#eq:sdpt-uk-gamma}
Bu, @eq:sdpt-uk eşitliğidir: $\Gamma(3k + \frac12) = \sqrt\pi \; 2^{-3k} \cdot 1 \cdot 3 \cdots (6k - 1)$ ve $(2k)! = 2^k \, k! \cdot 1 \cdot 3 \cdots (2k - 1)$'dir. Bu, $\mathrm{Ai}$'nin açılımını ispatlar.

*Üç yön.* $\omega = e^{2\pi i/3}$ olsun ve $x \in \mathbb{C}$ için $L_+$, $L_-$ ve $L_0$, $e^{t^3/3 - xt}$'nin 0'dan $e^{i\pi/3}$, $e^{-i\pi/3}$ ve $-1$ yönlerindeki ışınlar üzerindeki integralleri olsun. O zaman $\mathrm{Ai}(x) = \frac{1}{2\pi i} (L_+ - L_-)$ ve $\mathrm{Bi}(x) = \frac{1}{2\pi} (L_+ + L_- - 2L_0)$'dır. $\mathrm{Ai}(\omega x)$'in integralinde $s = \omega t$ koyarız. O zaman $s^3 = t^3$'tür ve ışınlar $\frac{2\pi}3$ kadar döner:
$$ \omega \, \mathrm{Ai}(\omega x) = \frac{1}{2\pi i} (L_0 - L_+) , \qquad \bar\omega \, \mathrm{Ai}(\bar\omega x) = \frac{1}{2\pi i} (L_- - L_0) . $$
Toplamı ve farkı alırız:
$$ \mathrm{Ai}(x) = -\omega \, \mathrm{Ai}(\omega x) - \bar\omega \, \mathrm{Ai}(\bar\omega x) , \qquad \mathrm{Bi}(x) = e^{i\pi/6} \, \mathrm{Ai}(\omega x) + e^{-i\pi/6} \, \mathrm{Ai}(\bar\omega x) . $$ {#eq:sdpt-airy-connection}

*$\mathrm{Bi}$ fonksiyonu.* $x > 0$ olsun. $\omega x$ ve $\bar\omega x$ sayılarının argümanları $\pm\frac{2\pi}3$'tür ve orada $\mathrm{Ai}$'nin açılımı geçerlidir. Orada $\frac23 (\omega x)^{3/2} = \zeta e^{i\pi} = -\zeta$ ve $(\omega x)^{1/4} = x^{1/4} e^{i\pi/6}$'dır. Demek ki $e^{i\pi/6} \, \mathrm{Ai}(\omega x) \sim \frac{e^\zeta}{2\sqrt\pi \, x^{1/4}} \sum \frac{u_k}{\zeta^k}$'dir. $\mathrm{Bi}(x)$'in öteki terimi bunun eşleniğidir ve açılımı aynıdır.

*Negatif argümanlar.* @eq:sdpt-airy-connection içinde $-x$ koyarız. $\bar\omega \cdot (-x) = x e^{i\pi/3}$ ve $\omega \cdot (-x) = xe^{-i\pi/3}$ olduğundan ve $\mathrm{Ai}(\bar z) = \overline{\mathrm{Ai}(z)}$ olduğundan
$$ \mathrm{Ai}(-x) = 2\operatorname{Re} \big( e^{i\pi/3} \, \mathrm{Ai}(x e^{i\pi/3}) \big) , \qquad \mathrm{Bi}(-x) = 2 \operatorname{Re} \big( e^{-i\pi/6} \, \mathrm{Ai}(x e^{i\pi/3}) \big) . $$ {#eq:sdpt-airy-negative}
$xe^{i\pi/3}$'te $\zeta$ sayısı $i\zeta$ olur ve $x^{-1/4}$, $x^{-1/4} e^{-i\pi/12}$ olur. Demek ki
$$ 2 e^{i\pi/3} \, \mathrm{Ai}(xe^{i\pi/3}) \sim \frac{e^{-i(\zeta - \pi/4)}}{\sqrt\pi \, x^{1/4}} \sum_{k=0}^\infty i^k \, \frac{u_k}{\zeta^k} . $$ {#eq:sdpt-airy-phase}
Birinci terimin gerçek kısmı @eq:sdpt-airy-minus içindeki $\mathrm{Ai}(-x)$'i verir. $\mathrm{Bi}(-x)$ için ek olarak $e^{-i\pi/2} = -i$ çarpanı vardır ve $\operatorname{Re} (-i e^{-i\eta}) = -\sin\eta$'dır.
:::

Kosinüsün bir sıfırının yakınında $\mathrm{Ai}(-x)$'in asimptotik biçimine oranı 1'e yakınsamaz. Bu nedenle N4, @eq:sdpt-airy-minus eşitliklerini daha geniş bir anlamda $\sim$ ile yazar: fark, $x^{-1/4}$'e göre küçüktür. İki cilt de aynı şeyi söyler. @eq:sdpt-airy-phase sonraki terimleri de içerir. Örneğin
$$ \mathrm{Ai}(-x) = \frac{1}{\sqrt\pi \, x^{1/4}} \Big( \cos\eta + \frac{5}{72\zeta} \sin\eta + O \Big( \frac{1}{\zeta^2} \Big) \Big) , \qquad \eta = \zeta - \frac\pi4 . $$ {#eq:sdpt-airy-next}

@eq:sdpt-airy-minus içindeki hatanın açık bir sınırı vardır. Gerçek $v$ için $|\cos v - 1| \le \frac{v^2}2$'dir. Bunu @eq:sdpt-airy-watson içinde, $\operatorname{Re} \sqrt{x e^{i\pi/3}} = \frac{\sqrt3}{2} \sqrt x$ olan $x e^{i\pi/3}$ noktasında kullanırız. @eq:sdpt-airy-negative ile bütün $x > 0$ için şunu elde ederiz:
$$ \big| \sqrt\pi \, x^{1/4} \, \mathrm{Ai}(-x) - \cos\eta \big| \le \frac{x^{1/4}}{\sqrt\pi} \int_0^\infty e^{-\frac{\sqrt3}2 \sqrt x \, u} \, \frac{u^{5/2}}{18} \, du = \frac{5}{72 \zeta} \Big( \frac{2}{\sqrt3} \Big)^{7/2} < \frac{0.115}{\zeta} . $$ {#eq:sdpt-airy-bound}
Aynı sınır $\mathrm{Bi}(-x)$ ve $-\sin\eta$ için de geçerlidir. @fig:sdpt-airy, fonksiyonları ve baş terimlerini karşılaştırır.

::: figure fig:sdpt-airy {fig=n23-sdpt-airy width=0.95}
$[-8, 3]$ üzerinde $\mathrm{Ai}$ ve $\mathrm{Bi}$ (sürekli çizgi) ve @thm:sdpt-airy içindeki baş terimler (kesikli). Kesikli eğriler sürekli çizilenlerden yalnızca, $x^{-1/4}$'ün sonsuz olduğu 0'ın yakınında ayrılır.
:::

::: example ex:sdpt-airy-numbers (5 ve -5 noktalarındaki biçimler)
$x = 5$ için $\zeta = 7.453560$'tır.

| Fonksiyon | Değer | Baş terim | $u_1$'li terimle |
| --- | --- | --- | --- |
| $\mathrm{Ai}(5)$ | $1.083444 \cdot 10^{-4}$ | $1.092981 \cdot 10^{-4}$ | $1.082798 \cdot 10^{-4}$ |
| $\mathrm{Bi}(5)$ | $657.7920$ | $651.2122$ | $657.2795$ |
| $\mathrm{Ai}(-5)$ | $0.350761$ | $0.349681$ | $0.351001$ |
| $\mathrm{Bi}(-5)$ | $-0.138369$ | $-0.141689$ | $-0.138431$ |

İlk iki satırda baş terimin bağıl hatası yaklaşık $\frac{u_1}{\zeta} = 0.0093$'tür. Son iki satırda hataları $\frac{1}{\sqrt\pi \, 5^{1/4}} = 0.377$ genliğiyle karşılaştırın.
:::

$\mathrm{Ai}$'nin sıfırları $\cos\eta$'nın sıfırlarının yakınındadır. İlk sıfır $-2.338107$'dir. Biçimin ilk sıfırı $\zeta = \frac{3\pi}4$ olan yerde, yani $- \big( \frac{9\pi}8 \big)^{2/3} = -2.320251$'dedir. @exr:sdpt-airy-zeros, bütün sıfırların bu yolla bulunduğunu ispatlar.

::: check chk:sdpt-airy
1. $\mathrm{Ai} \, \mathrm{Bi}' - \mathrm{Ai}' \, \mathrm{Bi} = \frac1\pi$ Wronskiyenini $x \to +\infty$ için baş terimlerle kontrol edin. (Burada açılımların türevi alınabilir.)
2. $u_2$'yi @eq:sdpt-uk ve @eq:sdpt-uk-gamma ile hesaplayın.
3. $\mathrm{Ai}(x)$'in açılımı negatif eksene yakın yönlerde geçerlidir. Negatif eksen üzerinde neden geçerli değildir?
:::
