---
title: Üssün ötesi
source: content/T8-diophantine-approximation/08-roth/09-drot-beyond.md
source_hash: "dc99fdbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üssü bakımından cebirsel bir irrasyonel sayı, hemen hemen her gerçek sayı gibidir. Daha ince sorular, bunun daha küçük terimler için de geçerli olup olmadığını sorar. Neredeyse hiçbir şey bilinmemektedir.

## Lang'ın sorusu

Hemen hemen her gerçek $\alpha$ için $\lvert\alpha - p/q\rvert < 1/(q^2\log q)$ eşitsizliğinin sonsuz çoklukta çözümü vardır, $\lvert\alpha - p/q\rvert < 1/(q^2(\log q)^{1+\varepsilon})$ eşitsizliğinin ise yalnızca sonlu çoklukta çözümü vardır (@exr:drot-almost-all ve Bölüm 11). Lang, ikinci önermenin her cebirsel irrasyonel $\alpha$ ve her $\varepsilon > 0$ için geçerli olup olmadığını sordu [@lang1991].

::: remark rem:drot-lang-open (Açık bir soru)
2026-12-24 tarihinde Lang'ın sorusu, bildiğimiz kadarıyla, derecesi en az $3$ olan her cebirsel sayı için açıktır. Karesel sayılar için cevap evettir, çünkü bunların kısmi bölümleri sınırlıdır (@exr:drot-quadratic).
:::

## 2'nin küpkökünün sürekli kesri

Kısmi bölümler cinsinden Roth teoremi $\log a_{n+1}/\log q_n \to 0$ olduğunu söyler. Lang'ın sorusu ise $a_{n+1} \leq (\log q_n)^{1+\varepsilon}$ eşitsizliğinin her $\varepsilon > 0$ ve bütün büyük $n$ için geçerli olup olmadığını sorar.

`examples/T8/roth/drot_cfrac.go` programı $\sqrt[3]2$'nin ilk yüz kısmi bölümünü tam sayılarla hesaplar: $f = x^3 - 2$ polinomundan gerçek kökün tam kısmı $a$'yı alır ve $x^3f(a + 1/x)$ ile devam eder. Bunların en büyüğü $a_{35} = 534$'tür. Bu yüz kısmi bölümün $39$ tanesi $1$'e eşittir; Gauss ve Kuzmin yasasının (@prop:cfr-gauss-kuzmin) hemen hemen her sayı için öngördüğü pay ise $\log_2\frac43 \approx \%41.5$'tir. @fig:drot-cube-root sıklıkları karşılaştırır.

::: figure fig:drot-cube-root {fig=t8-drot-cube-root width=0.85}
$\sqrt[3]2$'nin ilk yüz kısmi bölümü arasında $1, 2, \dots, 9$ değerlerinin ve $10$ ve daha büyük değerlerin sıklıkları (sütunlar) ile Gauss ve Kuzmin yasasının $\log_2(1 + 1/(k(k + 2)))$ olasılıkları (noktalar).
:::

$\sqrt[3]2$'nin kısmi bölümlerinin sınırlı olup olmadığı bilinmemektedir (@rem:drot-bounded).

::: example ex:drot-exponent-tenth (Üssü 2.1 olan bir sayı)
Bölüm 2'deki inşa, $\mu = 2.1$ ile, $a_0 = 0$, $a_1 = 2$ ve $a_{n+1} = \lfloor q_n^{1/10}\rfloor$ alır. Şunu verir:
$$ \xi = [0; 2, 1, \dots, 1, 2, 2, 2, 2, 2, 3, 3, 4, 4, 5, 6, 7, 9, 11, 15, 19, 26, 37, \dots] , $$
burada on dört tane bir vardır, çünkü $q_{14} < 2^{10} \leq q_{15}$. @thm:dcfr-exponent gereğince üssü $2.1$'dir. Roth teoremi gereğince cebirsel değildir: derecesi $1$ olan bir cebirsel sayının üssü $1$, irrasyonel bir cebirsel sayının üssü $2$'dir. Liouville teoremi bunu gösteremez, çünkü $n$ derecesi için $n$ üssüne izin verir.
:::

## Vojta sanısı

Vojta, Diofant yaklaşımı ile meromorf fonksiyonların değerleri teorisi arasında bir sözlük buldu. Sanısı, Roth teoremini doğru durumundan bütün pürüzsüz projektif varyetelere genişletir [@vojta1987].

2026-12-24 tarihinde, 11 Aralık 2026 tarihli ve hakem denetiminden geçmemiş bir ön baskı [@openai2026al], Vojta'nın kesilmiş yükseklik sanısının sayı cisimleri üzerinde etkin bir biçimini iddia etmektedir. @rem:drot-ineffective bunun Roth teoremi için ne vereceğini söyler. Bu iddia, sınırlı kısmi bölümlere ya da Lang'ın sorusuna dokunmaz. Bu kitaptaki hiçbir ispat ona dayanmaz.

Bölüm 9 yöntemi aynı anda birkaç sayıya taşır. Roth'un başka bir teoremi, tam sayıların yoğun kümelerindeki üç uzunluklu aritmetik diziler üzerine olan teorem, N16 Bölüm 11'de ve D7 Bölüm 5'tedir.

::: check chk:drot-beyond
1. @thm:dcfr-exponent gereğince, $\sqrt[3]2$'nin hangi kısmi bölümü $p_{34}/q_{34}$ yakınsayanına $2.16$ üssünü verir?
2. Bütün büyük $n$ için $a_{n+1} \leq (\log q_n)^3$ ise, bu, $\lvert\alpha - p_n/q_n\rvert > 1/(q_n^2(\log q_n)^k)$ eşitsizliğinde $\log q$'nun hangi üssünü verir?
3. @ex:drot-exponent-tenth içindeki $\xi$ sayısı neden irrasyoneldir?
:::
