---
title: Ters dönüşüm
source: content/P1-probability/13-simulation/02-sim-inverse.md
source_hash: "d8296428"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'teki kantil dönüşümü, tek bir düzgün sayıyı doğru üzerindeki herhangi bir dağılımın örneğine çevirir (@thm:quantile-transform). Bu, simülasyonun ilk ve en genel yöntemidir. Bu kısımda onu bir yöntem olarak veriyoruz, karşıtını ekliyoruz ve yöntemin nerede hızlı, nerede yavaş olduğunu gösteriyoruz.

## Yöntem ve karşıtı

$0 < u < 1$ için bir $F$ dağılım fonksiyonunun $F^{-1}(u) = \inf \{x : F(x) \ge u\}$ kantil fonksiyonunu (@def:quantile-function) ve $F^{-1}(u) \le x \iff u \le F(x)$ değişme kuralını (@prop:rv-quantile-switch) hatırlayın.

::: theorem thm:inverse-transform (Ters dönüşüm)
$F$ bir dağılım fonksiyonu olsun.

1. $U$, $(0, 1)$ üzerinde düzgün ise $X = F^{-1}(U)$ rastgele değişkeninin dağılım fonksiyonu $F$'dir.
2. $X$'in dağılım fonksiyonu $F$ ise ve $F$ sürekli ise $F(X)$, $(0, 1)$ üzerinde düzgündür.
:::

::: proof
Madde 1, @thm:quantile-transform teoreminin kendisidir: değişme kuralına göre $\mathbb{P}(X \le x) = \mathbb{P}(U \le F(x)) = F(x)$. Madde 2'yi @exr:sim-integral-transform alıştırmasına bırakıyoruz.
:::

Madde 2'deki sonuca olasılık integral dönüşümü denir. $F$'nin sürekli olması gerekir: $X \in \{0, 1\}$ olan bir madenî para için $F(X)$ yalnızca $\frac12$ ve 1 değerlerini alır. @sec:sim-testing kısmında, sürekli bir örnekleyicinin her testini düzgün sayıların bir testine çevirmek için 2. madde kullanılıyor.

::: algorithm alg:inverse-transform (Ters dönüşümle örnekleme)
Girdi: bir dağılımın $F^{-1}$ kantil fonksiyonu. Çıktı: dağılımdan bir örnek.

1. $(0, 1)$ üzerinde düzgün bir $U$ çekin. Üreteç 0 döndürdüyse yeniden çekin.
2. $F^{-1}(U)$ değerini döndürün.
:::

`examples/P1/sampling` içindeki Go fonksiyonu `Inverse` bu algoritmadır. Kantil fonksiyonunu bir argüman olarak alır.

Hız parametresi $\lambda$ olan üstel dağılım için $F^{-1}(u) = -\ln(1 - u)/\lambda$ olur. Paket bunu `-math.Log1p(-u) / lambda` ile hesaplar, çünkü `Log1p(t)`, küçük $t$ için $\ln(1 + t)$ değerini tam duyarlılıkla hesaplar.

@fig:inverse-transform içindeki resim yöntemi gösteriyor. Dikey eksendeki düzgün sayılar $F$'nin grafiğine yatay gider, oradan yatay eksene iner. $F$'nin dik olduğu yerde $u$'nun birçok değeri birbirine yakın $x$ değerleri verir ve yoğunluk yüksektir. $F$'nin düz olduğu yerde değerler açılır.

::: figure fig:inverse-transform {fig=p1-inverse-transform width=1}
$\operatorname{Exp}(1)$ için ters dönüşüm. (a) Sekiz düzgün $u$ sayısı $F(x) = 1 - e^{-x}$ grafiğine yatay gider ve $x = F^{-1}(u) = -\ln(1 - u)$ noktasına iner. $u$'daki eşit aralıklar, $F$'nin düz olduğu yerde $x$'te geniş aralıklar verir. (b) $-\ln(1 - U)$ biçimindeki $10^4$ örneğin histogramı ve $e^{-x}$ yoğunluğu.
:::

## Kantili için formül bulunan dağılımlar

@sec:cl-sampling kısmında düzgün, üstel, Cauchy ve $\operatorname{Beta}(\alpha, 1)$ dağılımlarının kantil fonksiyonları verildi. Başka birçok dağılım da aynı yolla çıkar: $F(x) = u$ denklemini $x$ için çözün.

::: example ex:sim-inverse-laws (Çözümlü bir örnek: Pareto örnekleri)
$\alpha > 0$ indeksli Pareto dağılımı için $x \ge 1$ iken $F(x) = 1 - x^{-\alpha}$ olur. $1 - x^{-\alpha} = u$ denklemini çözün: $x = (1 - u)^{-1/\alpha}$. $1 - U$ da düzgün olduğundan (@prop:cl-uniform-facts), $U^{-1/\alpha}$ da bir örnektir. $\alpha = 2$ ve $u = 0.75$ için örnek $0.25^{-1/2} = 2$ olur.
:::

## Ters dönüşümün yavaş olduğu yerler

Normal dağılım için $\Phi^{-1}$ formülü yoktur. Bir program, @sec:cl-sampling kısmında `examples/P1/normalcdf` paketindeki `Quantile` fonksiyonunun yaptığı gibi, $\Phi(x) = u$ denklemini ikiye bölme ile çözebilir. Bunun bedeli yaklaşık 100 kez $\Phi$ hesaplamaktır. Genel parametreli gama ve beta dağılımlarında $F$'nin kendisinin formülü yoktur. Bu tür dağılımlar için daha hızlı yöntemler @sec:sim-rejection ve @sec:sim-normal kısımlarında var.

::: pitfall pit:sim-inverse-tail (Kuyruktaki ızgara)
`Float64` yöntemi $2^{-53}$'ün katlarını döndürür. Bu yüzden $1 - U$ değerleri $2^{-53}, 2 \cdot 2^{-53}, \dots$ olur ve $-\ln(1 - U)$ en çok $53 \ln 2 \approx 36.7$ olur. $-\ln(1 - U)$'nun 30'dan büyük değerleri kaba bir ızgara üzerinde yer alır. $\operatorname{Exp}(1)$ için bunun önemi yoktur, çünkü $36.7$'nin ötesindeki kuyruğun olasılığı $e^{-36.7} \approx 2^{-53}$'tür. Bir simülasyonun olasılığı $2^{-53}$ civarında olan olaylara ulaşması gerektiğinde ya da bir dağılımın ağır kuyruğu olduğunda önem kazanır. Bu tür sorular, @exr:sim-importance alıştırmasındaki önem örneklemesi gibi başka yöntemler ister.
:::

::: check chk:sim-inverse
1. $[0, 1]$ üzerinde $f(x) = 3x^2$ yoğunluğu verilsin. $F^{-1}$'i ve $u = 0.125$ için örneği bulun.
2. $n$ bağımsız düzgün sayının maksimumunun dağılımı için $[0, 1]$ üzerinde $F(x) = x^n$ olur. Tek bir düzgün sayı kullanan bir örnekleyici verin.
3. Bir program zar için $X = \lfloor 6U \rfloor + 1$ kullanıyor. Bunun, $\{1, \dots, 6\}$ üzerindeki düzgün dağılım için ters dönüşüm olduğunu gösterin.
:::
