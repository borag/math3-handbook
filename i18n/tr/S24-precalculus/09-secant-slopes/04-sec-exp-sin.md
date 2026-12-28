---
title: "Üstel fonksiyonların ve sinüsün eğimleri"
source: content/S24-precalculus/09-secant-slopes/04-sec-exp-sin.md
source_hash: "3806386d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün sorusuna dönüyoruz: $y = 2^x$ grafiği $(0, 1)$ noktasında ne kadar diktir? $h$ uzaklığındaki noktaya çizilen kesenin eğimi $\frac{2^h - 1}{h}$ olur. Burada hiçbir cebirsel işlem $h$'yi sadeleştirmez, bu yüzden iki yandan bir tabloyla başlıyoruz.

| $h$ | 1 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 1 | 0.7177 | 0.6956 | 0.6934 |
| $\frac{2^{-h} - 1}{-h}$ | 0.5 | 0.6697 | 0.6908 | 0.6929 |

Sağdan gelen eğimler azalıyor, soldan gelen eğimler artıyor ve ikisi de $0.693$ civarında duruyor. S18'de @prop:logd-slope, tek bir kiriş dizisinin $\ln 2 = 0.693\,147\ldots$ sayısını verdiğini ispatladı. Her adım dizisinin bu sayıyı verdiğini ispatlamak için önce $e$ tabanını ele alıyoruz.

## e üzeri x'in eğimi

S18'deki @prop:enum-chord içindeki kirişler, @prop:sql-e-limit uyarınca $e$'ye yakınsayan $\left(1 + \frac1k\right)^k$ ve $\left(1 + \frac1k\right)^{k+1}$ dizilerinden gelir. Bunlar, $h = \frac1k$ adımları için $1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}$ sınırlarını verir. Diğer adımlar bunlardan ikisinin arasında kalır.

::: lemma lem:sec-exp-bounds (e üzeri x'in kirişleri için sınırlar)
$0 < |h| \le \frac12$ olsun ve $k$, $k \le \frac{1}{|h|} < k + 1$ koşulunu sağlayan doğal sayı olsun. O zaman $k \ge 2$ ve
$$ \frac{k - 1}{k + 1} < \frac{e^h - 1}{h} < \frac{k + 1}{k - 1}. $$
:::

::: proof
$\frac{1}{|h|} \ge 2$ olduğundan $k \ge 2$ ve $\frac{1}{k + 1} < |h| \le \frac1k$ olur. Önce $h > 0$ olsun. Sıralama kuralı @prop:rexp-order-real uyarınca $e^{1/(k+1)} < e^h \le e^{1/k}$ olur. @prop:enum-chord, $\frac{1}{k + 1}$ ve $\frac1k$ adımlarıyla şunu verir:
$$ 1 + \frac{1}{k + 1} < e^h < \frac{1}{1 - \frac1k} = \frac{k}{k - 1}, \qquad \text{yani} \qquad \frac{1}{k + 1} < e^h - 1 < \frac{1}{k - 1}. $$
$h$'ye bölün ve $k \le \frac1h < k + 1$ eşitsizliğini kullanın: bölüm $\frac{k}{k + 1}$ ile $\frac{k + 1}{k - 1}$ arasında kalır ve $\frac{k}{k + 1} > \frac{k - 1}{k + 1}$ olur.

Şimdi $u > 0$ için $h = -u$ olsun. O zaman
$$ \frac{e^{-u} - 1}{-u} = \frac{1 - e^{-u}}{u} = e^{-u} \cdot \frac{e^u - 1}{u}. $$
İlk durum $\frac{k}{k + 1} < \frac{e^u - 1}{u} < \frac{k + 1}{k - 1}$ ve $1 < e^u < \frac{k}{k - 1}$ verir, dolayısıyla $\frac{k - 1}{k} < e^{-u} < 1$ olur. İki sınırı çarpın: altta $\frac{k - 1}{k} \cdot \frac{k}{k + 1} = \frac{k - 1}{k + 1}$, üstte $\frac{k + 1}{k - 1}$ elde edilir.
:::

::: theorem thm:sec-exp (e üzeri x'in eğimi)
$y = e^x$ grafiğinin $(a, e^a)$ noktasındaki eğimi $e^a$'dır. Özellikle $(0, 1)$ noktasındaki eğimi 1'dir.
:::

::: proof
Önce $a = 0$ olsun ve $h_n \ne 0$, $h_n \to 0$ olsun. Belli bir indisten sonra $|h_n| \le \frac12$ olur. $k_n$, @lem:sec-exp-bounds içindeki doğal sayı olsun. O zaman $k_n + 1 > \frac{1}{|h_n|}$ olur ve @prop:sql-reciprocal uyarınca $\frac{1}{|h_n|} \to \infty$ olduğundan $k_n \to \infty$ olur. Lemmanın sınırları şunlardır:
$$ \frac{k_n - 1}{k_n + 1} = 1 - \frac{2}{k_n + 1} \qquad \text{ve} \qquad \frac{k_n + 1}{k_n - 1} = 1 + \frac{2}{k_n - 1}, $$
ve ikisi de 1'e yakınsar. Sıkıştırma teoremi @thm:sql-squeeze, $\frac{e^{h_n} - 1}{h_n} \to 1$ sonucunu verir.

Herhangi bir $a$ için üs kuralları $e^{a + h} - e^a = e^a\left(e^h - 1\right)$ verir. Yani $a$ noktasındaki kesen eğimi, 0 noktasındaki kesen eğiminin $e^a$ katıdır ve katlar kuralı uyarınca $e^a \cdot 1$ değerine yakınsar.
:::

Demek ki $e^x$ grafiği her noktada yüksekliği kadar diktir. Diğer tabanlar doğal logaritmayla elde edilir.

::: corollary cor:sec-base (b üzeri x'in eğimi)
$b > 0$ olsun. $y = b^x$ grafiğinin $(a, b^a)$ noktasındaki eğimi $(\ln b)\, b^a$'dır. $b = 2$ için $(0, 1)$ noktasındaki eğim $\ln 2 = 0.693\,147\ldots$ olur.
:::

::: proof
$c = \ln b$ olsun, yani $b = e^c$ ve $b^x = e^{cx}$ olur. $c = 0$ ise $b = 1$ olur, fonksiyon sabittir ve eğimi $0 = (\ln 1) \cdot 1$'dir. $c \ne 0$ olsun ve $h_n \ne 0$, $h_n \to 0$ olsun. $u_n = c h_n$ alın; bu sıfırdan farklıdır ve 0'a yakınsar. O zaman şu olur:
$$ \frac{b^{h_n} - 1}{h_n} = c \cdot \frac{e^{u_n} - 1}{u_n} \to c \cdot 1 = c $$
Buradaki limit @thm:sec-exp teoreminden gelir. Bir $a$ noktasında $b^a$ çarpanı, teoremin ispatındaki gibi dışarı çıkar.
:::

Bu, bölümün başındaki soruyu cevaplar. $2^x$ grafiğinin $(0, 1)$ noktasındaki eğimi $\ln 2 \approx 0.693$'tür ve oradaki teğeti $y = 1 + 0.693\,147\ldots \cdot x$ doğrusudur. @fig:sec-exp-slopes, üç üstel fonksiyonun kesen eğimlerini adıma karşı çiziyor. Her eğrinin $h = 0$ noktasında bir boşluğu vardır ve boşluğun yüksekliği eğimdir: $\ln 2$, 1 ve $\ln 3$.

::: figure fig:sec-exp-slopes {fig=s24-sec-exp-slopes width=0.8}
$b = 2$, $e$ ve $3$ için $(0, 1)$ noktasındaki $\frac{b^h - 1}{h}$ kesen eğimleri, $h$ adımına karşı. Her eğrinin $h = 0$ noktasında bir boşluğu vardır; boşlukların yükseklikleri $\ln 2 = 0.693$, $1$ ve $\ln 3 = 1.099$'dur.
:::

## Sinüsün eğimi

Sinüsün 0 noktasındaki kesen eğimi $\frac{\sin h - 0}{h} = \frac{\sin h}{h}$ olur; bu, @thm:nfo-sinc içindeki bölümdür. Kosinüsün 0 noktasındaki kesen eğimi $\frac{\cos h - 1}{h}$'dir.

::: lemma lem:sec-sin-zero (0 noktasında sinüs ve kosinüs)
$h_n \ne 0$ ve $h_n \to 0$ olsun. O zaman $\frac{\sin h_n}{h_n} \to 1$ ve $\frac{\cos h_n - 1}{h_n} \to 0$ olur.
:::

::: proof
Belli bir indisten sonra $|h_n| < \frac{\pi}{2}$ olur ve @thm:nfo-sinc, $\cos h_n < \frac{\sin h_n}{h_n} < 1$ verir. @prop:sql-inside uyarınca $\cos h_n \to \cos 0 = 1$ olur ve sıkıştırma ilk limiti verir. İkincisi için, $v = \frac{h}{2}$ ile $\cos 2v = 1 - 2\sin^2 v$ iki kat açı formülü şunu verir:
$$ \frac{\cos h - 1}{h} = \frac{-2\sin^2 \frac{h}{2}}{h} = -\sin\frac{h}{2} \cdot \frac{\sin \frac{h}{2}}{\frac{h}{2}}. $$
$h = h_n$ için birinci çarpan, @prop:sql-inside uyarınca $\sin 0 = 0$'a yakınsar. İkinci çarpan, $\frac{h_n}{2} \to 0$ adımlarıyla kullanılan ilk kısım uyarınca 1'e yakınsar. Çarpım 0'a yakınsar.
:::

::: theorem thm:sec-sin (Sinüs ve kosinüsün eğimleri)
$x = a$ noktasında $y = \sin x$ grafiğinin eğimi $\cos a$, $y = \cos x$ grafiğinin eğimi $-\sin a$'dır.
:::

::: proof
[[addition-formulas|Toplam formülü]] uyarınca $\sin(a + h) = \sin a \cos h + \cos a \sin h$ olur. Dolayısıyla şu eşitlik geçerlidir:
$$ \frac{\sin(a + h) - \sin a}{h} = \sin a \cdot \frac{\cos h - 1}{h} + \cos a \cdot \frac{\sin h}{h}. $$
$h_n \to 0$ adımları için @lem:sec-sin-zero ve @thm:sql-rules, $\sin a \cdot 0 + \cos a \cdot 1 = \cos a$ limitini verir. Aynı biçimde $\cos(a + h) = \cos a \cos h - \sin a \sin h$ şunu verir:
$$ \frac{\cos(a + h) - \cos a}{h} = \cos a \cdot \frac{\cos h - 1}{h} - \sin a \cdot \frac{\sin h}{h} \to -\sin a. $$
:::

@fig:sec-sin-slopes sinüsün beş noktadaki teğetlerini gösteriyor. $0$ ve $2\pi$ noktalarında eğim $\cos 0 = 1$'dir ve teğet, orijin yakınında $y = x$ doğrusudur. $\frac{\pi}{2}$ ve $\frac{3\pi}{2}$ noktalarında eğim 0, $\pi$ noktasında $-1$'dir.

::: figure fig:sec-sin-slopes {fig=s24-sec-sin-slopes width=0.9}
$0 \le x \le 2\pi$ için $y = \sin x$ grafiği ve $x = 0$, $\frac{\pi}{2}$, $\pi$, $\frac{3\pi}{2}$ ve $2\pi$ noktalarındaki kısa teğet doğruları. Eğimleri $1$, $0$, $-1$, $0$ ve $1$'dir; bunlar oradaki $\cos x$ değerleridir.
:::

::: pitfall pit:sec-degrees (Sinüsün eğimi radyan ister)
$x$ derece cinsinden ölçülürse fonksiyon, radyan cinsinden $\sin\left(\frac{\pi x}{180}\right)$ olur ve 0 noktasındaki eğimi 1 değil, $\frac{\pi}{180} \approx 0.017\,45$ olur. Derece kipindeki bir hesap makinesi $\frac{\sin 1^\circ}{1} = 0.017\,45$ verir. $\sin \to \cos$ ve $\cos \to -\sin$ gibi sade sonuçlar yalnızca radyanda geçerlidir ve analizin açıları radyanla ölçmesinin nedeni budur.
:::

::: check chk:sec-exp-sin
1. $y = e^x$ grafiğinin $x = 2$ ve $x = \ln 5$ noktalarındaki eğimini bulun.
2. $y = 3^x$ grafiğinin $(0, 1)$ noktasındaki eğimini üç ondalık basamağa kadar, $y = \left(\frac12\right)^x$ grafiğinin $(0, 1)$ noktasındaki eğimini de bulun.
3. $y = \sin x$ grafiğinin $(\pi, 0)$ noktasındaki ve $y = \cos x$ grafiğinin $\left(\frac{\pi}{2}, 0\right)$ noktasındaki teğet doğrusunu bulun.
4. $[0, 2\pi]$ aralığının hangi noktalarında $\cos x$ grafiğinin eğimi $-1$'dir?
:::
