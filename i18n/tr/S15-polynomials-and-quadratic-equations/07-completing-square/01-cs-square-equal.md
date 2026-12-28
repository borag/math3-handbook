---
title: $(x + h)^2 = k$ biçimindeki denklemler
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/01-cs-square-equal.md
source_hash: "6fd0a52d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başındaki denklem $(x + 5)^2 = 64$ oldu. Bu biçimde bir karenin bir sayıya eşit olduğunu görürüz. Bu tür denklemleri önce çözeriz, çünkü sonraki kısımların göstereceği gibi her ikinci dereceden denklem bu biçime getirilebilir.

## Bir sayıya eşit olan bir kare

Bölüm 2, $x^2 = c$ denklemini çözdü. Sonucu hatırlayalım (@prop:surd-square-equation). $c > 0$ ise tam olarak iki çözüm vardır: $\sqrt{c}$ ve $-\sqrt{c}$. $c = 0$ ise tek çözüm 0'dır. $c < 0$ ise çözüm yoktur, çünkü bir kare hiçbir zaman negatif olmaz.

Aynı akıl yürütme, kare $x$'in değil de $x + h$'nin karesi olduğunda da geçerlidir. Parantezi yeni bir harfle adlandırırız, yeni harfin değerlerini buluruz ve $x$'e geri döneriz.

::: proposition prop:cs-shifted-square ($(x + h)^2 = k$ denklemi)
$h$ ve $k$ birer sayı olsun.

1. $k > 0$ ise $(x + h)^2 = k$ denkleminin tam olarak iki çözümü vardır: $x = -h + \sqrt{k}$ ve $x = -h - \sqrt{k}$.
2. $k = 0$ ise tek bir çözümü vardır: $x = -h$.
3. $k < 0$ ise çözümü yoktur.
:::

::: proof
$u = x + h$ olsun. Bir $x$ sayısı, ancak ve ancak $u = x + h$ sayısı $u^2 = k$ denkleminin çözümüyse $(x + h)^2 = k$ denkleminin çözümüdür. Her $u$ tek bir $x$'ten gelir: $x = u - h$.

$k > 0$ ise $u^2 = k$ denkleminin çözümleri @prop:surd-square-equation uyarınca $u = \sqrt{k}$ ve $u = -\sqrt{k}$'dir. Böylece $x$ için çözümler $x = \sqrt{k} - h$ ve $x = -\sqrt{k} - h$ olur. $\sqrt{k} > 0$ olduğu için bu çözümler birbirinden farklıdır.

$k = 0$ ise $u^2 = 0$ denkleminin tek çözümü $u = 0$'dır. Böylece $x$ için tek çözüm $x = -h$ olur.

$k < 0$ ise $u^2 = k$ denkleminin çözümü yoktur. Bu yüzden $(x + h)^2 = k$ denkleminin de çözümü yoktur.
:::

İlk durumdaki iki çözümü birlikte $x = -h \pm \sqrt{k}$ diye yazarız. $\pm$ işareti “artı ya da eksi” diye okunur ve iki sayının yerine geçer.

::: example ex:cs-shifted
(a) $(x - 2)^2 = 9$. Burada $x - 2 = 3$ ya da $x - 2 = -3$ olur. Yani $x = 5$ ya da $x = -1$. Kontrol edin: $(5 - 2)^2 = 9$ ve $(-1 - 2)^2 = 9$.

(b) $(x + 1)^2 = 7$. Burada $x + 1 = \pm\sqrt{7}$, yani $x = -1 \pm \sqrt{7}$. Ondalık gösterimle $x \approx 1.65$ ya da $x \approx -3.65$.

(c) $(2x - 3)^2 = 5$. Burada $2x - 3 = \pm\sqrt{5}$, yani $2x = 3 \pm \sqrt{5}$ ve $x = \frac{3 \pm \sqrt{5}}{2}$.

(d) $(x + 4)^2 = 0$. Tek çözüm $x = -4$'tür.

(e) $(x + 4)^2 = -1$. Çözüm yoktur: sol taraf hiçbir zaman negatif olmaz.
:::

(c)'de parantez $x + h$ değil, $2x - 3$'tür. İspat, $p \ne 0$ olmak üzere $px + q$ biçimindeki her parantezle işe yarar: önce parantezin değerlerini bulun, sonra birinci dereceden iki denklemi çözün.

## Resim: bir parabol ve bir doğru

Üç durumu görebiliriz. $y = (x - 2)^2$ grafiğini çizin. Grafik bir kâse biçimindedir ve en alçak noktası $(2, 0)$'dır. $(x - 2)^2 = k$ denkleminin bir çözümü, grafiğin $k$ yüksekliğinde olduğu bir $x$ sayısıdır. Bu yüzden $y = k$ yatay doğrusunu çizeriz ve grafikle kesiştiği noktalara bakarız (@fig:cs-shifted).

::: figure fig:cs-shifted {fig=s15-cs-shifted width=0.8}
$y = (x - 2)^2$ grafiği ve üç yatay doğru. $y = 9$ doğrusu grafikle $x = -1$ ve $x = 5$ noktalarında kesişir. $y = 0$ doğrusu grafikle yalnızca $x = 2$ noktasında kesişir. $y = -1$ doğrusu grafikle kesişmez.
:::

$y = 9$ doğrusu grafikle iki noktada kesişir: $x = -1$ ve $x = 5$. Bu noktalar 2'nin iki yanında, ondan aynı 3 uzaklığındadır. $y = 0$ doğrusu grafiğe tek bir noktada, $x = 2$ noktasında değer. $y = -1$ doğrusu bütün grafiğin altında kalır ve çözüm yoktur. Bölüm 9 parabol denen bu grafikleri inceler.

## İkinci bir yöntem: iki kare farkı

$k > 0$ olduğunda $(x + h)^2 = k$ denkleminin çarpanlara ayırarak da bir çözümü vardır. $k = \left(\sqrt{k}\right)^2$ yazın ve sol tarafa geçirin:
$$ (x + h)^2 - \left(\sqrt{k}\right)^2 = 0. $$
Sol taraf bir [[difference-of-squares|iki kare farkıdır]], bu yüzden çarpanlarına ayrılır:
$$ \left(x + h - \sqrt{k}\right)\left(x + h + \sqrt{k}\right) = 0. $$
Bölüm 6'daki [[zero-product-property|sıfır çarpım özelliği]] uyarınca çarpanlardan biri 0'dır. Bu, aynı iki çözümü verir: $x = -h \pm \sqrt{k}$.

Örneğin $(x - 2)^2 = 9$ denklemi $(x - 2)^2 - 3^2 = 0$ olur, yani $(x - 5)(x + 1) = 0$ ve $x = 5$ ya da $x = -1$. İki yöntem, olması gerektiği gibi, uyuşur.

::: pitfall pit:cs-one-root
Sık yapılan bir hata, her iki tarafın karekökünü alıp bir çözümü kaybetmektir. $(x - 2)^2 = 9$ denkleminden bazı öğrenciler $x - 2 = 3$ yazar ve $x = 5$ ile durur. Oysa $x = -1$ de bir çözümdür. $(x - 2)^2$'nin karekökü $x - 2$ değil, $|x - 2|$'dir (@prop:surd-sqrt-square). Bu yüzden doğru adım $|x - 2| = 3$'tür ve bu, $x - 2 = 3$ ya da $x - 2 = -3$ demektir.
:::

## Bu biçime yakın denklemler

Bazı denklemler $(x + h)^2 = k$ biçimine gelmeden önce bir ya da iki adım ister. Sayıları sağ tarafa geçirin ve parantezin önündeki çarpana bölün.

::: example ex:cs-almost
(a) $3(x + 2)^2 = 12$. İki tarafı 3'e bölün: $(x + 2)^2 = 4$. Yani $x + 2 = \pm 2$ ve $x = 0$ ya da $x = -4$.

(b) $2(x - 1)^2 - 7 = 0$. 7 ekleyin ve 2'ye bölün: $(x - 1)^2 = \frac{7}{2}$. Yani $x = 1 \pm \sqrt{\frac{7}{2}} = 1 \pm \frac{\sqrt{14}}{2}$.

(c) $5 - (x + 3)^2 = 9$. O zaman $(x + 3)^2 = 5 - 9 = -4$. Bir kare hiçbir zaman negatif olmaz, bu yüzden çözüm yoktur.

(d) $(x - 1)^2 = (2x + 1)^2$. Bu bizim biçimimizde değildir ama Bölüm 6'daki kural yardımcı olur: ancak ve ancak $A = B$ ya da $A = -B$ ise $A^2 = B^2$ olur. Yani $x - 1 = 2x + 1$ ise $x = -2$, ya da $x - 1 = -2x - 1$ ise $x = 0$.
:::

(b)'de $\sqrt{\frac{7}{2}}$ ifadesini Bölüm 2'deki en sade biçimde yazdık: $\sqrt{\frac{7}{2}} = \frac{\sqrt{7}}{\sqrt{2}} = \frac{\sqrt{14}}{2}$.

## Merkezden ne kadar uzakta

$-h + \sqrt{k}$ ve $-h - \sqrt{k}$ çözümlerinin sayı doğrusunda basit bir anlamı vardır. Bunların aritmetik ortalaması
$$ \frac{\left(-h + \sqrt{k}\right) + \left(-h - \sqrt{k}\right)}{2} = -h. $$
Yani iki çözüm $-h$'nin iki yanında, ikisi de $\sqrt{k}$ uzaklığında durur. $(x + h)^2 = k$ denklemi şunu sorar: hangi sayıların $-h$ noktasına uzaklığının karesi $k$'dir? Gerçekten de $(x + h)^2 = (x - (-h))^2$, $x$ ile $-h$ arasındaki uzaklığın karesidir.

Bu bakış üç durumu açıklar. $k > 0$ ise $\sqrt{k}$ uzaklığında, her yanda bir tane olmak üzere iki nokta vardır. $k = 0$ ise 0 uzaklığındaki tek nokta $-h$'nin kendisidir. $k < 0$ ise hiçbir uzaklığın karesi negatif değildir.

::: check chk:cs-square-equal
1. $(x + 3)^2 = 16$ ve $(x - 5)^2 = 2$ denklemlerini çözün.
2. $4(x - 1)^2 = 9$ denklemini çözün.
3. Her denklemin kaç çözümü var? (a) $(x - 7)^2 = 0$ (b) $(x + 1)^2 + 3 = 0$ (c) $(x + 1)^2 - 3 = 0$
4. Bir öğrenci $(x + 6)^2 = 25$ denklemini çözüyor ve $x = -1$ yazıyor. Eksik olan nedir?
:::
