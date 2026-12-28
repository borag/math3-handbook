---
title: "Toplamlar ve çarpımlar"
source: content/S24-precalculus/02-new-from-old/01-nfo-sums-products.md
source_hash: "2b8b0574"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ ve $g$ gibi iki fonksiyon, ikisinin de tanımlı olduğu her $x$ için bir sayı verir. Bu iki sayıyı toplayabilir ya da çarpabiliriz ve böylece iki yeni fonksiyon elde ederiz.

## Yükseklikleri toplamak

::: definition def:nfo-sum-product (Toplam ve çarpım)
$f$ ve $g$ birer fonksiyon olsun. Şu eşitliklerle verilen $f + g$ fonksiyonuna **iki fonksiyonun toplamı**, $fg$ fonksiyonuna **iki fonksiyonun çarpımı** denir:
$$ (f + g)(x) = f(x) + g(x), \qquad (fg)(x) = f(x)\, g(x). $$
İkisi de, hem $f$'nin tanım kümesinde hem de $g$'nin tanım kümesinde bulunan $x$ sayılarında tanımlıdır.
:::

Yani $f + g$ fonksiyonunun tanım kümesi, iki tanım kümesinin ortak sayılarından oluşur. $f(x) = \sqrt{x}$ ve $g(x) = \ln (3 - x)$ için birinci fonksiyon $x \ge 0$, ikincisi $x < 3$ ister. $\sqrt{x} + \ln (3 - x)$ toplamı $0 \le x < 3$ için tanımlıdır.

Grafikte toplam, yüksekliklerle ilgili bir iştir. Her $x$ üzerinde $f + g$ noktası, $f$ ve $g$ noktalarının yüksekliklerinin toplamı kadar yüksektir. Negatif bir yükseklik aşağı doğru sayılır. @fig:nfo-add-heights, $x > 0$ için $y = x$ ve $y = \frac{1}{x}$ fonksiyonlarını toplar ve yükseklikleri üç noktada çubuklarla gösterir.

::: figure fig:nfo-add-heights {fig=s24-nfo-add-heights width=0.8}
$x > 0$ için $y = x + \frac{1}{x}$ grafiği (düz çizgi) ve onun parçaları $y = x$ ile $y = \frac{1}{x}$ (kesikli çizgi). $x = \frac{1}{2}$, 1 ve 3 noktalarında $\frac{1}{x}$ çubuğu (mor), $x$ çubuğunun (gri) üstünde durur. En alçak nokta $(1, 2)$'dir.
:::

Şekilden hiç hesap yapmadan üç şey okunabilir.

1. 0'a yakınken $\frac{1}{x}$ parçası büyük, $x$ küçüktür. Bu yüzden toplam $\frac{1}{x}$'e benzer: yukarı fırlar.
2. Büyük $x$ için $\frac{1}{x}$ parçası küçüktür, bu yüzden toplam $x$'e benzer. Grafik $y = x$ doğrusuna yukarıdan yaklaşır. Bu doğru bir [[slant-asymptote|eğik asimptottur]].
3. Bu iki durum arasında toplamın en alçak bir noktası vardır. Bu nokta $x = 1$'de gibi görünüyor ve yüksekliği 2'dir.

Üçüncü okuma bir ispat ister. $x > 0$ için şu eşitsizlik geçerlidir:
$$ x + \frac{1}{x} - 2 = \frac{x^2 - 2x + 1}{x} = \frac{(x - 1)^2}{x} \ge 0, $$
ve eşitlik yalnızca $x = 1$'de sağlanır. Yani her $x > 0$ için $x + \frac{1}{x} \ge 2$ olur. Bölüm 3 aynı eşitsizliği ortalamalar eşitsizliğiyle ispatlar.

@fig:nfo-opening içindeki $x + \sin x$ toplamı da aynı biçimde işler. $-1 \le \sin x \le 1$ olduğundan toplam, $y = x - 1$ ve $y = x + 1$ doğrularının arasında kalır. $\sin x = 1$ olan yerlerde üst doğruya, $\sin x = -1$ olan yerlerde alt doğruya değer. $\sin x$ fonksiyonunun sıfırlarında, yani $\pi$'nin katlarında $y = x$ doğrusunu keser.

::: example ex:nfo-sum-table (Bir tablodan toplam)
$f(x) = 2^x$ ve $g(x) = 2^{-x}$ olsun. O zaman şu tablo elde edilir:
$$ \begin{array}{c|ccccc} x & -2 & -1 & 0 & 1 & 2 \\ \hline 2^x & 0.25 & 0.5 & 1 & 2 & 4 \\ 2^{-x} & 4 & 2 & 1 & 0.5 & 0.25 \\ 2^x + 2^{-x} & 4.25 & 2.5 & 2 & 2.5 & 4.25 \end{array} $$
Toplam çifttir, çünkü $x$ yerine $-x$ yazmak iki parçanın yerini değiştirir. Grafiği, en alçak noktası $(0, 2)$ olan bir vadidir ve iki yanda da büyük olan parça gibi büyür. $x + \frac{1}{x}$ için yapılan hesabın aynısı, $t = 2^x$ ile $2^x + 2^{-x} = t + \frac{1}{t} \ge 2$ verir.
:::

## Yükseklikleri çarpmak

Bir çarpımı okumak toplamdan zordur ama işaretler ve mutlak değerler yardımcı olur. $f(x) g(x)$ çarpımı, çarpanlardan birinin 0 olduğu yerde 0'dır. Çarpanların işareti aynıysa pozitif, işaretleri zıtsa negatiftir. Çarpanlardan biri $-1$ ile 1 arasında kalıyorsa, çarpımın mutlak değeri öbür çarpanın mutlak değerini aşmaz.

::: proposition prop:nfo-envelope (İki eğri arasında bir dalga)
$h$ bir fonksiyon olsun ve $g$, bütün $x$ için $-1 \le g(x) \le 1$ olan bir fonksiyon olsun. O zaman $h$ ve $g$'nin tanımlı olduğu her $x$ için şu eşitsizlik geçerlidir:
$$ -|h(x)| \le h(x)\, g(x) \le |h(x)| $$
$g(x) = 1$ ve $h(x) \ge 0$ olan yerde çarpım $|h(x)|$'e eşittir.
:::

::: proof
$|g(x)| \le 1$ olduğundan $|h(x) g(x)| = |h(x)|\, |g(x)| \le |h(x)|$ elde ederiz. Mutlak değeri en çok $|h(x)|$ olan bir sayı, $-|h(x)|$ ile $|h(x)|$ arasında yer alır. $g(x) = 1$ ve $h(x) \ge 0$ ise $h(x) g(x) = h(x) = |h(x)|$ olur.
:::

$y = |h(x)|$ ve $y = -|h(x)|$ eğrileri, çarpımın zarfıdır. $x \sin x$ için zarf $y = \pm x$'tir ve bu, @fig:nfo-opening içindeki resmin sağ yarısıdır. $h$ küçüldüğünde salınımlar da onunla birlikte küçülür. @fig:nfo-damped, $e^{-x/4} \sin x$ fonksiyonunu gösterir. Bu dalganın yüksekliği, $2\pi$ uzunluğundaki her periyotta $e^{-\pi/2} \approx 0.21$ katına iner. Böyle sönümlü bir dalga, çekilip bırakılmış bir gitar telini ya da gitgide daha az sallanan, kapı kapatıcılı bir kapıyı anlatır.

::: figure fig:nfo-damped {fig=s24-nfo-damped width=0.85}
$0 \le x \le 4\pi$ için sönümlü dalga $y = e^{-x/4} \sin x$ (düz çizgi) ve zarfı $y = \pm e^{-x/4}$ (kesikli çizgi). Dalganın sıfırları $\sin x$ fonksiyonunun sıfırlarıdır. Dalga üst zarfa $x = \frac{\pi}{2}$ ile $x = \frac{5\pi}{2}$ noktalarında değer.
:::

::: example ex:nfo-x-exp ($x e^{-x}$ çarpımı)
$p(x) = x e^{-x}$ olsun. $e^{-x}$ çarpanı her zaman pozitiftir, bu yüzden $p(x)$ fonksiyonu $x$'in işaretini taşır: $x < 0$ için negatif, 0'da sıfır, $x > 0$ için pozitiftir. $x < 0$ için $x$ sola gittikçe iki çarpanın da mutlak değeri artar, bu yüzden $p(x)$ dik biçimde düşer. $x > 0$ için bir tablo, çarpanlar arasındaki yarışı gösterir:
$$ \begin{array}{c|cccccc} x & 0.5 & 1 & 2 & 3 & 5 & 10 \\ \hline x e^{-x} & 0.303 & 0.368 & 0.271 & 0.149 & 0.034 & 0.000454 \end{array} $$
0'a yakınken $x$ çarpanı, uzaklarda $e^{-x}$ çarpanı üstün gelir. Bu yüzden grafik $x = 1$ yakınında en yüksek noktaya çıkar, sonra 0'a doğru düşer. Bölüm 12 böyle bir çizimi eksiksiz hâle getirir.
:::

## Çift ve tek fonksiyonlarla işlemler

Parçaların çift ya da tek olması, çarpımın çift ya da tek olmasını belirler. Örneğin $x \sin x$ iki tek fonksiyonun çarpımıdır ve @fig:nfo-opening içindeki grafiği $y$ eksenine göre simetriktir.

::: proposition prop:nfo-parity (Toplamların ve çarpımların çift ya da tek olması)
$f$ ve $g$ fonksiyonlarının tanım kümeleri 0'a göre simetrik olsun.

1. $f$ ve $g$ ikisi de çiftse $f + g$ ve $fg$ çifttir.
2. $f$ ve $g$ ikisi de tekse $f + g$ tektir ve $fg$ çifttir.
3. $f$ çift ve $g$ tekse $fg$ tektir.
:::

::: proof
İkinci ifadeyi ispatlarız; öbürleri benzerdir. $f(-x) = -f(x)$ ve $g(-x) = -g(x)$ ise şu eşitlikler geçerlidir:
$$ \begin{gathered} (f + g)(-x) = -f(x) - g(x) = -(f + g)(x), \\ (fg)(-x) = (-f(x))(-g(x)) = f(x) g(x) = (fg)(x). \end{gathered} $$
Yani $f + g$ tektir ve $fg$ çifttir.
:::

Kurallar, işaret kurallarıdır: çift için $+$, tek için $-$ yazın ve çarpın. Böylece $x^2 \sin x$ tektir, $\sin x \cos x$ tektir ve $\sin^2 x$ çifttir. Çift fonksiyon ile tek fonksiyonun toplamı genelde ikisi de değildir, $x^2 + x$ bunu gösterir.

::: pitfall pit:nfo-not-compose (Çarpım bir bileşke değildir)
$(fg)(x) = f(x) g(x)$ çarpımı iki değeri çarpar. $f(g(x))$ bileşkesi ise $g$'nin değerini $f$'nin içine koyar. $f(x) = \sin x$ ve $g(x) = x^2$ için çarpım $x^2 \sin x$, bileşke $\sin (x^2)$'dir. @sec:nfo-compositions kısmında görüleceği gibi grafikleri tamamen farklıdır.
:::

::: check chk:nfo-sums-products
1. $\sqrt{x + 2} + \frac{1}{x}$ ifadesinin tanım kümesini bulun.
2. $y = 2x + \cos x$ grafiği hangi iki doğru arasında kalır? Bu doğrulara nerede değer?
3. $x^3 \cos x$ çift mi, tek mi, ikisi de değil mi? $x + \cos x$ için de söyleyin.
4. $(x - 2) e^{x}$ nerede pozitiftir?
:::
