---
title: Notlar
source: content/S18-exponentials-and-logarithms/06-number-e/notes.md
source_hash: "280ff7a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$e$ sayısı, para ile ilgili bir sorudan doğdu. 1683'te Baselli Jacob Bernoulli, faiz her anda eklendiğinde bir paranın bir yılda ne kadar büyüdüğünü sordu. $\left(1 + \frac1n\right)^n$ tutarlarını inceledi ve bunların 2 ile 3 arasında kaldığını gösterdi. 1690'da soruyu Acta Eruditorum dergisinde yayımladı [@maor1994]. İspatında @prop:enum-expand önermesindeki açılmış parantezleri kullandı. Adını taşıyan @prop:dbl-bernoulli eşitsizliği de, 1713'te Ars conjectandi kitabıyla yayımlanan seriler üzerindeki çalışmasında yer alır [@bernoulli1713].

Sayıya harfini Leonhard Euler verdi. $e$ harfini 1731'de Christian Goldbach'a yazdığı bir mektupta kullandı, 1736 tarihli Mechanica kitabında ise basılı olarak kullandı. Bu harfi neden seçtiğini kimse bilmiyor. Euler 1737'de, sürekli kesirler yöntemiyle, $e$ sayısının rasyonel sayı olmadığını ispatladı. 1748 tarihli Introductio kitabında @thm:enum-series teoremindeki seriyi ve $e$ sayısının birçok ondalık basamağını verdi [@euler1748, Bölüm 7]. Ayrıca “sonsuz büyük” bir $n$ için $e^x = \left(1 + \frac{x}{n}\right)^n$ yazdı. @exr:enum-not-fraction alıştırması seriyle daha kısa bir ispat verir. 1873'te Charles Hermite daha fazlasını ispatladı: $e$, sıfır polinomu dışında tam sayı katsayılı hiçbir polinomun kökü değildir. Böyle sayılara aşkın sayı denir (@fig:enum-history).

::: figure fig:enum-history {fig=s18-enum-history width=0.95}
$e$ sayısının ilk tarihi. Napier'in logaritma tabloları (1614) sayıyı gizler, Bernoulli'nin sorusu (1683) onu 2 ile 3 arasında bulur. Euler ona ad verir (1731), rasyonel sayı olmadığını ispatlar (1737) ve serisini verir (1748). Hermite, tam sayı katsayılı, sıfırdan farklı hiçbir polinomun kökü olmadığını ispatlar (1873).
:::

John Napier'in 1614'te basılan logaritmaları sayıdan önce gelir. Tabloları, tabanı $\frac1e$ olan logaritmalara yakındır ama Napier bunu bilmiyordu. Maor, Napier ve Bernoulli'den Euler'e kadar bütün hikâyeyi anlatır [@maor1994].

## Buradan nereye

Bölüm 7 logaritmayı tanımlar ve tabanı $e$ olan logaritma, doğal logaritma $\ln$'dir. Onunla $b^x = e^{x \ln b}$ olur, yani her üstel fonksiyon, $x$ ölçeği değiştirilmiş doğal üstel fonksiyondur. @sec:enum-natural-exp kısmındaki $0.693$ ve $1.099$ eğimleri $\ln 2$ ve $\ln 3$'tür. Bölüm 10, doğadaki büyüme ve azalma için $e^{rt}$ ifadesini kullanır ve @exr:enum-doubling-time alıştırması, o bölümün 70 kuralıdır.

Bu bölüm, $a_n$ ve $s_j$ limitlerini iç içe aralıklarla ele alır. N1 Analiz limitleri ve türevleri kesin biçimde tanımlar. $e^x$ fonksiyonunun türevinin yine $e^x$ olduğunu ve her gerçek sayı $x$ için $e^x \ge 1 + x$ olduğunu ispatlar. @thm:enum-series teoremindeki seri, Taylor serisinin ilk örneğidir. @prop:enum-expand önermesindeki açılmış parantezler, S21'deki binom teoreminin bir örneğidir ve S20 Diziler ve Seriler, $s_j$ gibi toplamları inceler. Simmons [@simmons1981] ve Axler [@axler2012], $e$ sayısını ve sürekli bileşik faizi üniversite matematiğine hazırlık dersi (precalculus) için ele alır.
