---
title: Bazı üçüncü ve daha yüksek dereceden denklemler
source: content/T1-elementary-number-theory/09-diophantine/05-dio-cubic.md
source_hash: "1e0e7376"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y^2 = x^3 + k$ denklemi, bir karenin ve bir küpün ne zaman $k$ kadar farklı olduğunu sorar. Her $k \neq 0$ için bu denklemin sonlu sayıda tam sayı çözümü vardır. Bu, Mordell'in bu kitabın kapsamı dışında kalan bir teoremidir. İki durumu elle çözeriz.

## $y^2 = x^3 - 2$ denklemi

Fermat, bir karenin 2 fazlasının küp olduğu tek durumun $25 + 2 = 27$ olduğunu ileri sürdü. Euler, 1770 tarihli Cebir kitabında bir argüman verdi [@euler1770]. $y^2 + 2 = (y + \sqrt{-2})(y - \sqrt{-2})$ diye çarpanlarına ayırdı ve çarpanlara, sanki tek türlü çarpanlara ayırma özelliği geçerliymiş gibi davrandı. Bu özellik gerçekten geçerlidir, ama bunun bir ispatı gerekir.

$\mathbb{Z}[\sqrt{-2}]$ halkası, $a$ ve $b$ tam sayı olmak üzere $\alpha = a + b\sqrt{-2}$ sayılarından oluşur; normu $N(\alpha) = a^2 + 2b^2$ olur. Norm çarpımsaldır ve tersinir elemanlar, normu 1 olan elemanlar, yani $\pm 1$'dir. $\mathbb{Z}[i]$ içinde olduğu gibi burada da kalanlı bölme vardır. $\alpha / \beta = s + t\sqrt{-2}$ yazın; burada $s, t$ rasyoneldir. İkisini de en yakın tam sayılara, yani $m, n$ sayılarına yuvarlayın. $\kappa = m + n\sqrt{-2}$ için $\rho = \alpha - \kappa\beta$ kalanı şunu sağlar:
$$
N(\rho) \leq \left( \tfrac14 + 2 \cdot \tfrac14 \right) N(\beta) = \tfrac34 N(\beta) .
$$
Böylece @sec:sqs-gaussian kısmındaki argüman aynen buraya taşınır: Öklid algoritması, Bézout özdeşliği, Öklid lemması ve tersinir çarpanlar farkıyla asal çarpanlara tek türlü ayırma (@exr:dio-sqrt-minus-two).

::: proposition prop:dio-mordell-minus-two (Fermat, Euler)
$y^2 = x^3 - 2$ denkleminin tam sayılardaki tek çözümleri $(3, 5)$ ve $(3, -5)$'tir.
:::

::: proof
$y$ çift ise $x$ de çifttir ve $y^2 + 2 \equiv 2 \pmod 4$ iken $x^3 \equiv 0 \pmod 8$ olur. Bu yüzden $y$ ve $x$ tek sayıdır. $\mathbb{Z}[\sqrt{-2}]$ içinde
$$
(y + \sqrt{-2})(y - \sqrt{-2}) = x^3 .
$$
İki çarpanın bir $\delta$ ortak böleni, bunların $2\sqrt{-2} = -(\sqrt{-2})^3$ farkını böler. $\sqrt{-2}$ elemanının normu 2'dir, bu yüzden asaldır. $\delta$ tersinir değilse $\sqrt{-2}$, $y + \sqrt{-2}$ elemanını böler ve 2, $N(y + \sqrt{-2}) = y^2 + 2$ sayısını böler. Oysa bu sayı tek sayıdır. Demek ki çarpanlar aralarında asaldır. Çarpımları bir küp olduğundan, tek türlü çarpanlara ayırma gereğince her biri tersinir bir elemanla bir küpün çarpımıdır. $\pm 1$ tersinir elemanları zaten küptür, bu yüzden
$$
y + \sqrt{-2} = (a + b\sqrt{-2})^3 = (a^3 - 6ab^2) + (3a^2 b - 2b^3)\sqrt{-2} .
$$
$\sqrt{-2}$ katsayılarını karşılaştırmak $b(3a^2 - 2b^2) = 1$ verir. Böylece $b = \pm 1$ ve $3a^2 - 2 = \pm 1$ olur. Bu da $b = 1$ ve $a = \pm 1$ olmasını zorunlu kılar. O zaman $y = a^3 - 6a = \mp 5$ ve $x = 3$ bulunur.
:::

@fig:dio-mordell içindeki resim eğriyi gösteriyor. $x = 2^{1/3}$ ile $x = 4$ arasında eğri birçok kafes noktasına yakın geçer ama yalnızca ikisinden geçer.

::: figure fig:dio-mordell {fig=t1-dio-mordell width=0.45}
$y^2 = x^3 - 2$ eğrisi ve yakınındaki kafes noktaları. Bunların yalnızca $(3, 5)$ ve $(3, -5)$ noktaları eğri üzerindedir.
:::

## $y^2 = x^3 + 7$ denklemi

Bazı durumlar yalnızca bir denklik ve bir karesel kalan gerektirir. V. A. Lebesgue 1850'de Gauss tam sayılarıyla, $x^m = y^2 + 1$ denkleminin $y \neq 0$ olan bir çözümünün olmadığını ispatladı [@lebesgue1850]. Sıradaki ispat $y^2 + 1$ ifadesini benzer biçimde kullanır.

::: proposition prop:dio-lebesgue
$y^2 = x^3 + 7$ denkleminin tam sayılarda çözümü yoktur.
:::

::: proof
$x$ çift ise $y^2 \equiv 7 \pmod 8$ olur ve bu imkânsızdır. Bu yüzden $x$ tek sayıdır. Her iki tarafa 1 ekleyin:
$$
y^2 + 1 = x^3 + 8 = (x + 2)(x^2 - 2x + 4) .
$$
İkinci çarpan $(x - 1)^2 + 3$ ifadesidir. $x$ tek sayı olduğundan $(x - 1)^2 \equiv 0 \pmod 4$ olur. Bu yüzden bu çarpan pozitiftir ve 4 modülünde 3'e denktir. 4 modülünde 3'e denk olan pozitif bir tam sayının $q \equiv 3 \pmod 4$ olan bir asal çarpanı vardır, çünkü 4 modülünde 1'e denk olan asalların çarpımı da 4 modülünde 1'e denktir. O zaman $q$, $y^2 + 1$ sayısını böler, yani $-1$ sayısı $q$ modülünde bir karedir. Bu, @thm:qres-supplements ile çelişir.
:::

## Nokta aramak

Bir bilgisayar araması $y^2 = x^3 + k$ denkleminin küçük çözümlerini bulur ama başka çözüm olmadığını ispatlayamaz. Ucuz bir filtre aramayı hızlandırır: $x^3 + k$ bir kare ise küçük modüllerin her birinde de bir karedir.

::: algorithm alg:dio-search ($y^2 = x^3 + k$ denkleminin tam sayı noktaları)
1. girdi: $k$ ve bir $B$ sınırı
2. $x = -B, \dots, B$ için:
3. | $n = x^3 + k$ olsun; $n < 0$ ise sonraki $x$'e geçin
4. | $n$, 64, 63, 65 ve 11 modüllerinden en az birinde kare değilse sonraki $x$'e geçin
5. | $y = \lfloor \sqrt n \rfloor$ için $n = y^2$ ise $(x, \pm y)$ ikililerini yazdırın
:::

Rastgele bir tam sayı dört testi yaklaşık $1/120$ olasılıkla geçer, bu yüzden karekök nadiren hesaplanır. Go dilindeki `Search` fonksiyonu algoritmayı izler ve testleri, $|x| \leq 10^4$ için $y^2 = x^3 - 2$ denkleminin yalnızca $(3, \pm 5)$ çözümüne sahip olduğunu doğrular:

```go file=examples/T1/dio/dio.go region=search
// Search returns the integer points (x, y) of y^2 = x^3 + k with
// |x| <= bound, ordered by x and then by y. A value n = x^3 + k is
// tested for being a square only if it is a square modulo 64, 63, 65
// and 11; most values fail one of these tests and cost no square root.
func Search(k, bound int64) []Point {
    var out []Point
    for x := -bound; x <= bound; x++ {
        n := x*x*x + k
        if n < 0 {
            continue
        }
        ok := true
        for _, m := range filterMods {
            if !squareMod[m][n%m] {
                ok = false
                break
            }
        }
        if !ok {
            continue
        }
        if y := isqrt(n); y*y == n {
            if y > 0 {
                out = append(out, Point{x, -y})
            }
            out = append(out, Point{x, y})
        }
    }
    return out
}
```

Arama sürprizler bulur. $k = 17$ için $y > 0$ olan sekiz çözüm vardır. En büyüğü $5234^3 + 17 = 378\,661^2$ çözümüdür.

## Catalan sanısı

8 ve 9 sayıları ardışıktır ve ikisi de bir kuvvettir. Catalan 1844'te, bunun başka hiçbir yerde olmadığını ispatsız olarak ileri sürdü [@catalan1844]. Başka bir deyişle, $x, y, p, q \geq 2$ tam sayıları için $x^p - y^q = 1$ denkleminin tek çözümü $3^2 - 2^3 = 1$'dir. Lebesgue'in teoremi $q = 2$ durumudur. Preda Mihăilescu sanıyı 2002'de siklotomik cisimlerin aritmetiğini kullanarak ispatladı ve ispat 2004'te yayımlandı [@mihailescu2004].

::: check chk:dio-cubic
1. $(1 + \sqrt{-2})^3$ ifadesini hesaplayın ve $y^2 = x^3 - 2$ denkleminin bir çözümünü okuyun.
2. 4 modülünde çalışarak $y^2 = x^3 + 7$ denkleminin $x$ çift iken çözümünün olmadığını gösterin.
3. $\equiv 3 \pmod 4$ olan pozitif bir tam sayının neden $\equiv 3 \pmod 4$ olan bir asal çarpanı vardır?
:::
