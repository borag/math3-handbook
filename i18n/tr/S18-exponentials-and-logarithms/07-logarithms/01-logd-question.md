---
title: "Hangi kuvvet 10 verir?"
source: content/S18-exponentials-and-logarithms/07-logarithms/01-logd-question.md
source_hash: "2b2838a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2^x = 10$ olacak şekilde bir $x$ sayısı arıyoruz. Böyle bir sayı var mı? Yalnızca bir tane mi var? Ondalık basamaklarını nasıl buluruz? Bu kısımda, 1 dışındaki her pozitif taban için bu üç soruyu Bölüm 3 ve 4'ün araçlarıyla cevaplıyoruz.

## Ondalık basamakları adım adım aramak

$2^3 = 8 < 10 < 16 = 2^4$ olduğundan, sıralama kuralı (@prop:rexp-order-real) üssün 3 ile 4 arasında olduğunu söyler. Şimdi bir hesap makinesiyle $3.1$, $3.2$ gibi üsleri deneyin. $2^{3.3} \approx 9.85 < 10$ ve $2^{3.4} \approx 10.56 > 10$ bulunur, yani üs $3.3$ ile $3.4$ arasındadır. Bir ondalık basamak daha bulalım: $2^{3.32} \approx 9.987 < 10$ ve $2^{3.33} \approx 10.056 > 10$. Tablo ilk adımları gösteriyor.

| üsler | küçük üssün kuvveti | büyük üssün kuvveti |
|---|---|---|
| 3 ve 4 | 8 | 16 |
| 3.3 ve 3.4 | 9.849 | 10.556 |
| 3.32 ve 3.33 | 9.987 | 10.056 |
| 3.321 ve 3.322 | 9.9936 | 10.0005 |
| 3.3219 ve 3.3220 | 9.99981 | 10.00050 |

Her satır üssün bir ondalık basamağını daha belirler: $x = 3.3219\ldots$ Bu, Bölüm 3'teki sıkıştırmanın tersine işletilmiş hâlidir. Orada üssü biliyorduk ve kuvveti yakalıyorduk. Burada kuvveti biliyoruz ve üssü yakalıyoruz. @fig:logd-search ilk üç adımı gösteriyor.

::: figure fig:logd-search {fig=s18-logd-search width=1}
$2^x = 10$ olacak şekilde $x$ üssünün aranması. (a) $y = 2^x$ grafiğinde $y = 10$ doğrusu eğriyle $x = 3$ ile $x = 4$ arasında kesişir. (b) $[3, 4]$, $[3.3, 3.4]$ ve $[3.32, 3.33]$ üs aralıkları; her biri bir öncekinin içindedir.
:::

## Tek bir çözüm

Arama, her $b > 1$ tabanı ve her $y > 0$ hedefi için işler. Bölüm 4 bu türden bir aramayı ispata dönüştürmüştü. Orada üs aralığı her adımda ikiye bölünüyordu, burada ise on parçaya bölünüyor, ama düşünce aynıdır.

::: theorem thm:logd-exists (Her pozitif sayı için bir üs)
$b > 0$ ve $b \ne 1$ olsun. $y > 0$ ise $b^x = y$ olacak şekilde tek bir $x$ gerçek sayısı vardır. $y \le 0$ ise $b^x = y$ olacak şekilde hiçbir $x$ gerçek sayısı yoktur.
:::

::: proof
$y > 0$ için bu, @thm:expf-range teoremidir. İspatı üssü iç içe aralıklarla yakalar ve gerçek sayıların tamlığı (@rem:rexp-complete) hepsinin içinde bir sayı verir. $y \le 0$ için, $b > 0$ olan her $b^x$ kuvveti pozitiftir ($b > 1$ için @thm:expf-shape, $0 < b < 1$ için @def:rexp-small-base). Bu yüzden hiçbir kuvvet $y$'ye eşit değildir.
:::

Teorem grafikte şunu söyler: $x$ ekseninin yukarısındaki her yatay doğru $y = b^x$ eğrisiyle yalnızca bir kez kesişir, eksen üzerindeki ya da altındaki bir doğru ise eğriyle hiç kesişmez (@fig:expf-hline). 1 tabanı dışarıda bırakılır, çünkü her $x$ için $1^x = 1$ olur. $1^x = 1$ denkleminin çözümü her gerçek sayıdır, $1^x = 2$ denkleminin ise çözümü yoktur.

## Her adım doğal sayıların bir karşılaştırmasıdır

Bir hesap makinesi $2^{3.3} \approx 9.85$ verir. $2^{3.3} < 10$ olduğunu hesap makinesi olmadan kontrol edebilir miyiz? $3.3$ üssü $\frac{33}{10}$ kesridir ve kesirli bir üs bir kuvvetle ortadan kaldırılabilir.

::: proposition prop:logd-compare (Tam sayı kuvvetleriyle karşılaştırın)
$b > 0$ ve $y > 0$ olsun; $p$ ve $q$ tam sayı, $q \ge 1$ olsun. O zaman ancak ve ancak $b^p < y^q$ ise $b^{p/q} < y$ olur. $<$ yerine $>$ ya da $=$ yazılsa da aynısı geçerlidir.
:::

::: proof
$u$ ve $v$ pozitif sayıları için “$u < v$ ise $u^q < v^q$” kuralı, $q$ tane $u < v$ eşitsizliği taraf tarafa çarpılarak bulunur; iki taraf da pozitif olduğu için bunu yapabiliriz. Karşıtı da doğrudur: $u \ge v$ ise $u^q \ge v^q$. Demek ki ancak ve ancak $u^q < v^q$ ise $u < v$ olur; $>$ ve $=$ için de durum aynıdır. Bunu $u = b^{p/q}$ ve $v = y$ için uygulayın. Kuvvetin kuvveti kuralına (@thm:rexp-laws) göre $u^q = b^{(p/q) \cdot q} = b^p$ olur.
:::

::: example ex:logd-compare
(a) $2^{3.3} < 10$ mu? $p = 33$ ve $q = 10$ ile @prop:logd-compare önermesine göre bu, ancak ve ancak $2^{33} < 10^{10}$ ise doğrudur. $2^{33} = 8\,589\,934\,592 < 10\,000\,000\,000$ olduğundan cevap evettir.

(b) $2^{3.4} > 10$ mu? Burada $3.4 = \frac{17}{5}$ olduğundan $2^{17} = 131\,072$ sayısını $10^5 = 100\,000$ ile karşılaştırırız. 2'nin kuvveti daha büyüktür, yani $2^{3.4} > 10$ olur.

Böylece $2^x = 10$ denkleminin çözümü, hiç hesap makinesi kullanmadan, $3.3$ ile $3.4$ arasındadır.
:::

::: example ex:logd-whole
Her durumda $x$ üssünü bulun.

(a) $3^x = 81$. $3^4 = 81$ olduğundan çözüm $x = 4$'tür ve @thm:logd-exists teoremine göre tek çözümdür.

(b) $5^x = \frac{1}{25}$. $5^{-2} = \frac{1}{25}$ olduğundan $x = -2$ olur.

(c) $8^x = 2$. $8^{1/3} = 2$ olduğundan $x = \frac{1}{3}$ olur.

(d) $2^x = -4$. Çözüm yoktur, çünkü 2'nin her kuvveti pozitiftir.
:::

::: pitfall pit:logd-negative-power
Bir öğrenci şöyle yazar: “$2^x = -4$, öyleyse $x = -2$.” Oysa $2^{-2} = \frac{1}{4}$ pozitif bir sayıdır. Pozitif bir tabanın kuvveti, üs negatif olsa da her zaman pozitiftir. Taban 1'den büyükse negatif bir üs 0 ile 1 arasında bir sayı verir. Her cevabı denklemde yerine koyarak kontrol edin.
:::

::: check chk:logd-question
1. $3^x = 50$ denkleminin çözümü hangi iki doğal sayı arasındadır? Bir gerekçe verin.
2. $4^x = 64$, $10^x = 0.01$ ve $9^x = 3$ denklemlerini çözün.
3. Bir hesap makinesiyle $2^x = 5$ denkleminin çözümünü bir ondalık basamağa kadar bulun.
4. $\left(\frac{1}{3}\right)^x = 0$ denkleminin neden çözümü yoktur?
:::
