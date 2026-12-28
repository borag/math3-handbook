---
title: Aritmetik kodlama
source: content/P5-information-theory/05-source-coding/07-srcd-arithmetic.md
source_hash: "739e0619"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün bir $x^n = x_1 x_2 \ldots x_n$ metnini $\mathcal{X}^n$ alfabesinin tek bir harfi gibi kodlamak istiyoruz. $n$ uzunluğundaki kelimeler sözlük sırasındadır: iki kelimenin farklı olduğu ilk yer belirleyicidir. Metnin parçası, uzunluğu $p(x^n)$ olan bir aralıktır. Onu harf harf buluruz.

Bir model, her $x^{i-1}$ geçmişi için sonraki harfin bir $p(\cdot \mid x^{i-1})$ dağılımını verir. O zaman @eq:entr-word gereğince $p(x^n) = \prod_i p(x_i \mid x^{i-1})$, $\mathcal{X}^n$ üzerinde bir dağılımdır. Model, bir kaynağın gerçek dağılımı ya da herhangi bir tahmin, örneğin bir Markov zinciri olabilir. $[0, 1)$ aralığıyla başlayın. Her adımda $x^{i-1}$'in aralığını, alfabenin sırasıyla ve $p(a \mid x^{i-1})$ sayılarıyla orantılı olarak, harfler için parçalara bölün. $x_i$ harfinin parçasını tutun. $x^i$'nin aralığı $I(x^i) = [F(x^i), F(x^i) + p(x^i))$'dir; burada
$$ F(x^i) = F(x^{i-1}) + p(x^{i-1}) \sum_{a < x_i} p(a \mid x^{i-1}) , \qquad p(x^i) = p(x^{i-1}) \, p(x_i \mid x^{i-1}) , $$ {#eq:srcd-refine}
eşitlikleri geçerlidir ve $F(x^0) = 0$, $p(x^0) = 1$'dir. Sonraki lemma bir aralığa bir kelime verir.

::: lemma lem:srcd-dyadic (Bir aralığın içindeki bir kelime) {lean="none: not in Mathlib in this form"}
$\delta > 0$ ile $[s, s + \delta) \subseteq [0, 1)$ ve $\ell = \lceil \log \frac1\delta \rceil + 1$ olsun. $z = 2^{-\ell} \lceil 2^\ell s \rceil$, yani $2^{-\ell}$'nin $s$'de ya da $s$'den sonraki ilk katı olsun. O zaman $[z, z + 2^{-\ell}) \subseteq [s, s + \delta)$ olur. Bu, $\ell$ bitlik bir $u$ kelimesinin $J(u)$ aralığıdır.
:::

::: proof
$s \le z < s + 2^{-\ell}$ ve $2 \cdot 2^{-\ell} \le \delta$'dır. Demek ki $z + 2^{-\ell} < s + 2 \cdot 2^{-\ell} \le s + \delta \le 1$ olur. Buradan $2^\ell z$, 0 ile $2^\ell - 1$ arasında (uçlar dahil) bir tam sayıdır ve $u$, bu sayının $\ell$ bitle yazılışıdır.
:::

::: theorem thm:srcd-arithmetic (Aritmetik kod) {lean="none: not in Mathlib"}
$p(x^n)$, bir modelin $\mathcal{X}^n$ üzerindeki dağılımı olsun. $p(x^n) > 0$ olan her metin için $c(x^n)$, metnin $I(x^n)$ aralığı için @lem:srcd-dyadic lemmasındaki kelime olsun. O zaman $c(x^n)$'nin bit sayısı şudur:
$$ \ell(x^n) = \Big\lceil \log \frac1{p(x^n)} \Big\rceil + 1 < \log \frac1{p(x^n)} + 2 $$
Sabit $n$ için bu kelimeler bir önek kodu oluşturur. $X^n$'nin dağılımı modelin dağılımıysa ortalama uzunluk $H(X^n) + 2$'den küçüktür.
:::

::: proof
$n$ uzunluğundaki farklı metinlerin $I(x^n)$ aralıklarının ortak noktası yoktur: iki metnin farklı olduğu ilk yerde @eq:srcd-refine iki farklı parçayı tutar. @lem:srcd-dyadic gereğince her $J(c(x^n))$, $I(x^n)$'nin içindedir. @lem:srcd-intervals gereğince hiçbir kelime bir başkasının öneki değildir. $\log \frac1{p(X^n)}$'nin beklenen değeri $H(X^n)$'dir.
:::

Bu türden bir koda **aritmetik kod** (arithmetic code) denir. Gerçek dağılım $q$, modelin dağılımı $p$ ise ortalama uzunluk $H + D(q \,\Vert\, p)$ ile $H + D(q \,\Vert\, p) + 2$ arasındadır; burada $H$, $q$'nun $\mathcal{X}^n$ üzerindeki entropisidir. (Gelen her metnin modelde pozitif bir olasılığı olmalıdır.) Demek ki metinler üzerinde bir dağılım ile metinler için bir kod neredeyse aynı şeydir. Bir dağılım, $\log(1/p(x^n))$'den en çok 2 bit fazlasını gerektiren bir kod verir. Tersine, tek türlü çözülebilen bir kod, toplamı en çok 1 olan $2^{-\ell(x^n)}$ sayılarını verir. Kısım 6.3 bunu, bilinmeyen bir kaynağa model seçmek için kullanır.

::: example ex:srcd-abac (abac kelimesi)
Harfler bağımsız olsun ve olasılıkları $p(a) = 0.6$, $p(b) = 0.3$, $p(c) = 0.1$ olsun. $abac$ metni için aralıklar şunlardır:

| Şimdiye kadarki metin | Aralık | Genişlik |
| --- | --- | --- |
| $a$ | $[0, 0.6)$ | 0.6 |
| $ab$ | $[0.36, 0.54)$ | 0.18 |
| $aba$ | $[0.36, 0.468)$ | 0.108 |
| $abac$ | $[0.4572, 0.468)$ | 0.0108 |

$\log(1/0.0108) = 6.53$'tür, bu yüzden $\ell = 8$ olur. Şimdi $2^8 \cdot 0.4572 = 117.04$'tür ve sonraki tam sayı 118'dir. Bitleri 01110110'dır ve kod kelimesi budur. Aralığı $[0.4609, 0.4648)$'dir. @fig:srcd-arithmetic dört adımı gösteriyor.
:::

::: figure fig:srcd-arithmetic {fig=p5-srcd-arithmetic width=1.0}
$abac$ metni için dört inceltme. Her satır, şimdiye kadarki metnin tam genişliğe uzatılmış aralığını ve üç parçasını gösterir. Boyalı parça, sonraki satırın aralığıdır. Son satırın altındaki şerit, 01110110 kod kelimesinin aralığıdır.
:::

## Metin nasıl geri okunur

Okuyucu modeli, $n$ sayısını ve bitleri bilir. $t$, basamakları önce kod kelimesi, sonra sonlu sayıda başka basamak, örneğin dosyadaki sonraki metin olan sayı olsun. O zaman $t \in J(c(x^n)) \subseteq I(x^n)$ olur. Metnin öneklerinin aralıkları $I(x^n)$'yi içerir, bu yüzden her $i \le n$ için $t \in I(x^i)$ olur. Okuyucu aynı adımları izler. $x^{i-1}$'i biliyorsa $I(x^{i-1})$'i aynı parçalara böler ve $t$'yi içeren parçayı bulur. Bu, $x_i$'nin parçasıdır, çünkü parçaların ortak noktası yoktur.

Farklı uzunluktaki metinlerin kelimeleri birbirinin öneki olabilir. Örneğin $a$ metni ile $aa$ metninin aralıklarının sol ucu aynıdır. @ex:srcd-abac içindeki dağılımla kelimeleri 00 ve 000'dır. Demek ki okuyucu $n$'yi bilmelidir. $n$'yi metnin önüne yazabilir ya da alfabeye, sonu işaretleyen özel bir harf ekleyebiliriz.

## İş miktarı

Her harf için kodlayıcının $\sum_{a < x_i} p(a \mid x^{i-1})$ toplamına, sonra da @eq:srcd-refine gereğince iki çarpmaya ve bir toplamaya ihtiyacı vardır. Model toplamları veriyorsa bütün metin için $2n$ çarpma ve $n$ toplama yapılır. Bunu, Huffman kodu için gereken $\lvert \mathcal{X} \rvert^n$ kelimelik listeyle karşılaştırın. Okuyucunun ayrıca doğru parçayı bulması gerekir; toplamlar sırayla verilmişse bunun için en çok $\lceil \log \lvert \mathcal{X} \rvert \rceil$ karşılaştırma yeter.

Ama bu sayım bir şeyi gizler: sayılar uzar. Örnekte dört harften sonraki genişlik dört ondalık basamak gerektirir. Bütün olasılıklar $2^{-w}$'nin katlarıysa $F(x^i)$ ve $p(x^i)$ için $iw$'ye kadar bit gerekir. Böyle sayılarla bir işlemin süresi $i$ ile büyür ve bütün metnin süresi $n^2$ gibi büyür. Sonraki kısım genişliğin yalnızca $w$ bitini tutar ve yine de neredeyse hiçbir şey kaybetmez.

::: check chk:srcd-arithmetic
1. @ex:srcd-abac içindeki dağılım için $ca$ metninin aralığını ve kod kelimesini bulun.
2. Bir model, belli bir geçmişten sonra bir harfe 0 olasılığını veriyor, ama o harf geliyor. Ne ters gider?
3. Bütün harflerin olasılığı $\frac12$ ve alfabe $\{0, 1\}$ olsun. $x^n$'nin kod kelimesi nedir?
:::
