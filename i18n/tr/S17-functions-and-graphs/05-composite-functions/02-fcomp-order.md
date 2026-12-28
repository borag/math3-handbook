---
title: "Makinelerin sırası"
source: content/S17-functions-and-graphs/05-composite-functions/02-fcomp-order.md
source_hash: "5e03cafc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önce çorapları, sonra ayakkabıları giyin. Sıra değişirse sonuç da değişir. Arka arkaya dizilen makineler de böyle davranır: genel olarak $g \circ f$ ve $f \circ g$ farklı fonksiyonlardır. Bu kısımda sıranın ne kadar önemli olduğunu ve nerede önemli olmadığını görürüz.

## Sıra önemlidir

@ex:fcomp-formulas içinde $f(x) = x + 3$ ve $g(x) = x^2$ fonksiyonları $(g \circ f)(x) = (x + 3)^2$ ve $(f \circ g)(x) = x^2 + 3$ sonuçlarını verdi. Bunlar farklı fonksiyonlardır. @fig:fcomp-order bunların grafiklerini gösteriyor. İlk grafik, $y = x^2$ parabolünün 3 birim sola ötelenmiş hâlidir. İkincisi, aynı parabolün 3 birim yukarı ötelenmiş hâlidir.

::: figure fig:fcomp-order {fig=s17-fcomp-order width=0.7}
$y = (x + 3)^2$ (düz çizgi) ve $y = x^2 + 3$ (kesikli çizgi) grafikleri. Tek bir noktada kesişirler: $(-1, 4)$.
:::

İki fonksiyon bir girdide aynı değeri alır. $(x + 3)^2 = x^2 + 3$ denklemi $x^2 + 6x + 9 = x^2 + 3$ verir, buradan $6x = -6$ ve $x = -1$ bulunur. Orada iki değer de 4'tür. Bu bölümde bütün değer kümelerini $\mathbb{R}$ alıyoruz. O zaman iki fonksiyon, ancak ve ancak tanım kümeleri aynıysa ve her girdide aynı değeri alıyorlarsa eşittir. Tek bir ortak değer yeterli değildir.

Bazen sıra önemli değildir. $f \circ g = g \circ f$ ise $f$ ile $g$ yer değiştirir deriz. Sayı ekleyen iki makine yer değiştirir: önce 2, sonra 5 eklemek ile önce 5, sonra 2 eklemek aynı sonucu verir. Genel olarak bileşke işleminin değişme özelliği yoktur. Doğrusal fonksiyonlarda sıranın ne zaman önemli olmadığını tam olarak bulabiliriz.

::: proposition prop:fcomp-linear-commute (Doğrusal fonksiyonlar ne zaman yer değiştirir)
$f(x) = ax + b$ ve $g(x) = cx + d$ olsun. O zaman ancak ve ancak $b(c - 1) = d(a - 1)$ ise $f \circ g = g \circ f$ olur.
:::

::: proof
Her $x$ için
$$ (f \circ g)(x) = a(cx + d) + b = acx + ad + b, \qquad (g \circ f)(x) = c(ax + b) + d = acx + bc + d. $$
İki fonksiyonun da tanım kümesi $\mathbb{R}$'dir ve $x$'in katsayıları eşittir. Bu yüzden fonksiyonlar ancak ve ancak $ad + b = bc + d$ ise eşittir. Bu denklem $b - bc = d - ad$ ile, yani $b(1 - c) = d(1 - a)$ ile aynıdır. İki tarafı $-1$ ile çarparsak $b(c - 1) = d(a - 1)$ buluruz.
:::

Üç durum buradan çıkar. $x + b$ ve $x + d$ makineleri yer değiştirir, çünkü $a = c = 1$ olunca iki taraf da 0 olur. $ax$ ve $cx$ makineleri yer değiştirir, çünkü $b = d = 0$ olur. $x + 1$ ve $2x$ makineleri yer değiştirmez: burada $a = 1$, $b = 1$, $c = 2$ ve $d = 0$ olduğundan sol taraf 1, sağ taraf 0 olur. Gerçekten de $2x + 1 \ne 2(x + 1)$.

::: example ex:fcomp-commute (Bir eş bulun)
$f(x) = 3x - 4$ ve $g(x) = 5x + d$ fonksiyonlarının yer değiştirmesini sağlayan bütün $d$ sayılarını bulun.

@prop:fcomp-linear-commute içindeki koşulda $a = 3$, $b = -4$ ve $c = 5$ alınırsa koşul $-4 \cdot 4 = d \cdot 2$ olur, yani $d = -8$. Kontrol edin: $f(g(x)) = 3(5x - 8) - 4 = 15x - 28$ ve $g(f(x)) = 5(3x - 4) - 8 = 15x - 28$.
:::

## Arka arkaya üç makine

$f$, $g$ ve $h$ üç fonksiyon olsun. Bunları iki yolla bileştirebiliriz. Önce $g \circ f$ fonksiyonunu yapıp arkasına $h$ koyabiliriz. Ya da önce $h \circ g$ fonksiyonunu yapıp onu $f$'nin arkasına koyabiliriz. İki yol da aynı fonksiyonu verir.

::: theorem thm:fcomp-assoc (Birleşme özelliği)
$f$, $g$ ve $h$ fonksiyon olsun. O zaman $h \circ (g \circ f) = (h \circ g) \circ f$ olur.
:::

::: proof
İki fonksiyonun aynı tanım kümesine ve aynı değerlere sahip olduğunu gösteririz.

Bir $x$ sayısı, ancak ve ancak $x$ sayısı $g \circ f$ fonksiyonunun tanım kümesindeyse ve $(g \circ f)(x)$ sayısı $h$ fonksiyonunun tanım kümesindeyse $h \circ (g \circ f)$ fonksiyonunun tanım kümesindedir. @def:fcomp-composition uyarınca bu üç şey demektir: $x$ sayısı $f$ fonksiyonunun tanım kümesindedir, $f(x)$ sayısı $g$ fonksiyonunun tanım kümesindedir ve $g(f(x))$ sayısı $h$ fonksiyonunun tanım kümesindedir.

Bir $x$ sayısı, ancak ve ancak $x$ sayısı $f$ fonksiyonunun tanım kümesindeyse ve $f(x)$ sayısı $h \circ g$ fonksiyonunun tanım kümesindeyse $(h \circ g) \circ f$ fonksiyonunun tanım kümesindedir. İkinci koşul, $f(x)$ sayısının $g$ fonksiyonunun tanım kümesinde olması ve $g(f(x))$ sayısının $h$ fonksiyonunun tanım kümesinde olması demektir. Bunlar aynı üç şeydir, bu yüzden tanım kümeleri eşittir.

Bu tanım kümesindeki her $x$ için
$$ \big(h \circ (g \circ f)\big)(x) = h\Big(g\big(f(x)\big)\Big) = \big((h \circ g) \circ f\big)(x). $$
Böylece iki fonksiyon eşittir.
:::

@thm:fcomp-assoc sayesinde $h \circ g \circ f$ ifadesini parantezsiz yazarız. Anlamı şudur: önce $f$, sonra $g$, sonra $h$. Aynı şekilde dört ya da daha çok makineden oluşan bir dizi de parantez gerektirmez.

$\mathbb{R}$ tanım kümeli $\mathrm{id}(x) = x$ fonksiyonuna birim fonksiyon denir. Her girdiyi değiştirmeden geri verir. Her $f$ fonksiyonu için $f \circ \mathrm{id} = f$ ve $\mathrm{id} \circ f = f$ olur. Birim fonksiyonun bileşkedeki rolü, 1 sayısının çarpmadaki rolü gibidir. Bölüm 6'da önemli olacaktır.

## Bileşke ve simetri

Bölüm 3'teki @exr:eo-compose alıştırmasında, dış fonksiyon $f$ ne olursa olsun, iç fonksiyon $g$ çiftse $f \circ g$ fonksiyonunun çift olduğunu gösterirsiniz. Nedeni kısadır: $(f \circ g)(-x) = f(g(-x)) = f(g(x))$. İki tek fonksiyonun bileşkesinin tek fonksiyon olduğunu da gösterirsiniz. Örneğin $\sqrt{x^2 + 1}$ çifttir, çünkü iç fonksiyonu $x^2 + 1$ çifttir. $(x^3 - x)^3$ tek fonksiyondur, çünkü $u^3$ ve $x^3 - x$ tek fonksiyonlarının bileşkesidir.

::: pitfall pit:fcomp-order (Sağdan sola okuyun)
$g \circ f$ ifadesinde sağdaki fonksiyon önce işler. “$g$ bileşke $f$” diye okuruz, ama işlem sırası sağdan soladır. Sık yapılan bir hata, bunu “önce $g$, sonra $f$” diye anlamaktır. Bundan kaçınmak için değeri yazın: $(g \circ f)(x) = g(f(x))$. En içteki parantez önce işler.
:::

::: check chk:fcomp-order
1. $f(x) = 2x$ ve $g(x) = x - 3$ olsun. $f \circ g$ ve $g \circ f$ için formülleri bulun. Hangi $x$ değerleri için aynı değeri alırlar?
2. $f(x) = 4x + 3$ ve $g(x) = -2x - 3$ fonksiyonları yer değiştirir mi?
3. $f(x) = x + 1$, $g(x) = x^2$ ve $h(x) = \frac1x$ olsun. $h \circ g \circ f$ ve $f \circ g \circ h$ için bir formül bulun.
:::
