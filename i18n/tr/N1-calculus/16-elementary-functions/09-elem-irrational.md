---
title: e ve pi için sınırlar ve irrasyonellikleri
source: content/N1-calculus/16-elementary-functions/09-elem-irrational.md
source_hash: "fd27b8d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık $e$ ve $\pi$ sayılarının kesin tanımları elimizde. Bu kısım her birini kısa bir aralığa hapseden sınırlar verir. Sonra ikisinin de iki tam sayının oranı olmadığını ispatlar.

## e için sınırlar

@prop:elem-exp-one gereğince $e = \sum_{k \ge 0} 1/k!$ olur. $1/n!$ teriminden sonraki kuyruk, bir geometrik serinin altında kalır:
$$ 0 < \sum_{k=n+1}^\infty \frac{1}{k!} = \frac{1}{(n+1)!} \Bigl(1 + \frac{1}{n+2} + \frac{1}{(n+2)(n+3)} + \cdots\Bigr) < \frac{1}{(n+1)!} \sum_{j=0}^\infty \frac{1}{(n+1)^j} = \frac{1}{n! \, n} . $$ {#eq:elem-e-tail}
Yani $s_n = \sum_{k=0}^n 1/k!$ için $s_n < e < s_n + 1/(n!\,n)$ olur. $n = 6$ için bu, $2.7180556 < e < 2.7182870$ verir ve $e = 2.7182818$'dir. Sınır iyidir: $n = 2$ için sınır $0.25$'tir, gerçek kuyruk ise $0.218$'dir.

::: proposition prop:e-irrational (e irrasyoneldir)
$e$ sayısı irrasyoneldir.
:::

::: proof
$p$ ve $q$ pozitif tam sayılar olmak üzere $e = p/q$ olduğunu varsayalım. @eq:elem-e-tail eşitsizliğini $n = q$ alarak $q!$ ile çarpalım:
$$ 0 < q!\,e - q!\,s_q < \frac{1}{q} \le 1 . $$
Burada $q!\,e = (q - 1)!\,p$ bir tam sayıdır. $q!\,s_q = \sum_{k=0}^q q!/k!$ de bir tam sayıdır, çünkü $k \le q$ için $k!$, $q!$'i böler. Dolayısıyla farkları, 0'dan büyük ve 1'den küçük bir tam sayıdır. Böyle bir tam sayı yoktur.
:::

::: lean prop:e-irrational
:::

İspat işe yarar, çünkü $e$'nin serisi o kadar hızlı yakınsar ki $q!$ ile kuyruğun çarpımı hâlâ 1'den küçüktür. Çoğu seri bu hileyi kullanmak için fazla yavaş yakınsar.

## Pi için sınırlar

$\pi$ için sınırlar tek bir eşitsizlikten gelir.

::: proposition prop:elem-sin-x-tan
$0 < x < \pi/2$ için $\sin x < x < \tan x$ olur.
:::

::: proof
$g(x) = x - \sin x$ ve $h(x) = \tan x - x$ olsun. O zaman $g(0) = h(0) = 0$ olur. @eq:elem-tan-derivative gereğince $(0, \pi/2)$ üzerinde $g'(x) = 1 - \cos x > 0$ ve $h'(x) = \tan^2 x > 0$ olur. Kosinüs $[0, \pi]$ üzerinde kesin azalandır, dolayısıyla orada $\cos x < 1$ olur ve $\tan x > 0$ olur. @prop:derivative-sign-monotone gereğince $g$ ve $h$, $[0, \pi/2)$ üzerinde kesin artandır; bu yüzden $(0, \pi/2)$ üzerinde pozitiftir.
:::

::: lean prop:elem-sin-x-tan
:::

$n \ge 3$ için $x = \pi/n$ koyup $n$ ile çarpalım:
$$ n \sin\frac\pi n < \pi < n \tan\frac\pi n . $$ {#eq:elem-pi-bounds}
Anlamını @fig:elem-pi-bounds gösterir. Köşeleri birim çember üzerinde olan düzgün $n$-genin uzunluğu $\sin(\pi/n)$ olan $2n$ yarım kenarı vardır, dolayısıyla çevresinin yarısı $n \sin(\pi/n)$'dir. Kenarları çembere değen düzgün $n$-genin çevresinin yarısı $n \tan(\pi/n)$'dir. Çemberin çevresinin yarısı $\pi$'dir ve ikisinin arasında yer alır. Ancak N2'ye kadar bir eğrinin uzunluğunu kullanamayız; önerme bu adımın yerini alır.

::: figure fig:elem-pi-bounds {fig=n1-pi-bounds width=1}
Birim çemberin içindeki ve dışındaki düzgün çokgenler: (a) $n = 6$ ve (b) $n = 12$ için. İç çokgenin çevresinin yarısı $n \sin(\pi/n)$, dış çokgeninki $n \tan(\pi/n)$'dir ve $\pi$ bu ikisinin arasındadır.
:::

@eq:elem-pi-bounds eşitsizliğini kullanmak için $\pi$'yi bilmeden $\sin(\pi/n)$ değerine ihtiyacımız var. $n = 6$ ile başlayalım. @eq:elem-addition gereğince $\sin 3x = 3 \sin x - 4 \sin^3 x$ olur. $x = \pi/6$ ve $\sin(\pi/2) = 1$ ile $s = \sin(\pi/6)$ sayısı, $4s^3 - 3s + 1 = (2s - 1)^2 (s + 1)$ polinomunun bir köküdür ve $s > 0$ olduğundan $s = 1/2$ olur. Sonra $\cos(\pi/6) = \sqrt3/2$ ve $\tan(\pi/6) = 1/\sqrt3$ olur. $n$'den $2n$'ye geçerken yarım açı formülleri
$$ \cos\frac x2 = \sqrt{\frac{1 + \cos x}{2}} , \qquad \sin\frac x2 = \frac{\sin x}{2 \cos(x/2)} , $$ {#eq:elem-half-angle}
$0 < x < \pi$ için geçerlidir ve bir sonraki satırı verir. Bunlar, toplam formüllerinde $y = x$ alındığında elde edilen $\cos x = 2\cos^2(x/2) - 1$ ve $\sin x = 2 \sin(x/2) \cos(x/2)$ eşitliklerinden çıkar. Arşimet bu hesabı karekökler kullanarak elle, $n = 96$'ya kadar yaptı:

| $n$ | 6 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| $n \sin(\pi/n)$ | 3.0000000 | 3.1058285 | 3.1326286 | 3.1393502 | 3.1410320 |
| $n \tan(\pi/n)$ | 3.4641016 | 3.2153903 | 3.1596599 | 3.1460862 | 3.1427146 |

$n = 96$ için aralık $3.14103 < \pi < 3.14271$ olur. Arşimet bunu basit kesirlerle ifade etti: $3\tfrac{10}{71} = 3.1408451 < \pi < 3\tfrac17 = 3.1428571$. $n$'nin her ikiye katlanışı aradaki farkı yaklaşık 4'e böler, dolayısıyla bu yöntem adım başına yaklaşık 0.6 basamak kazandırır. @alg:machin içindeki Machin formülü çok daha hızlıdır.

## Pi irrasyoneldir

$\pi$'nin irrasyonel olduğunun ispatı $e$ için olandan daha zordur, çünkü $\pi$ için yeterince hızlı yakınsayan bir seri yoktur. Aşağıdaki ispat Niven'e aittir [@niven1947]. Bir polinomla $\sin$ çarpımının integralini kullanır; bu integral 1'den küçük pozitif bir sayıdır ve aynı zamanda bir tam sayıdır.

::: theorem thm:pi-irrational (pi irrasyoneldir)
$\pi$ sayısı irrasyoneldir.
:::

::: proof
$a$ ve $b$ pozitif tam sayılar olmak üzere $\pi = a/b$ olduğunu varsayalım. Her $n \ge 1$ için şu fonksiyonları tanımlayalım:
$$ f(x) = \frac{x^n (a - bx)^n}{n!} , \qquad F(x) = f(x) - f''(x) + f^{(4)}(x) - \cdots + (-1)^n f^{(2n)}(x) . $$
Dört olguyu ispatlarız.

1. *$f$'nin 0 ve $\pi$ noktalarındaki türevleri tam sayıdır.* Açalım: $f(x) = \frac{1}{n!} \sum_{k=n}^{2n} c_k x^k$ ve $c_k$ tam sayılardır. Dolayısıyla $k < n$ ve $k > 2n$ için $f^{(k)}(0) = 0$ olur. $n \le k \le 2n$ için $f^{(k)}(0) = k!\,c_k / n!$ olur ve $n!$, $k!$'i böldüğünden bu bir tam sayıdır. Ayrıca $a - b(\pi - x) = bx$ olduğundan $f(\pi - x) = (\pi - x)^n (bx)^n / n! = x^n (a - bx)^n / n! = f(x)$ olur. Zincir kuralına göre $f^{(k)}(\pi - x) (-1)^k = f^{(k)}(x)$ olur ve $x = 0$ için bu, bir tam sayı olan $f^{(k)}(\pi) = (-1)^k f^{(k)}(0)$ değerini verir. Yani $F(0)$ ve $F(\pi)$ tam sayıdır.
2. *$F'' + F = f$.* $F'' + F$ toplamı teleskopik olarak $f + (-1)^n f^{(2n+2)}$ olur ve $f$, $2n$ dereceli bir polinom olduğundan $f^{(2n+2)} = 0$ olur.
3. *$\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$.* Madde 2 ve @thm:sin-cos-derivatives gereğince $(F' \sin - F \cos)' = F'' \sin + F' \cos - F' \cos + F \sin = f \sin$ olur. Dolayısıyla @thm:ftc-second gereğince integral $\big[F'(x)\sin x - F(x)\cos x\big]_0^\pi = F(\pi) + F(0)$ olur.
4. *Büyük $n$ için $0 < \int_0^\pi f(x) \sin x \, dx < 1$.* $(0, \pi)$ üzerinde $x > 0$ ve $a - bx = b(\pi - x) > 0$ olduğundan integrand sürekli ve pozitiftir, integral de pozitiftir. Ayrıca $x(a - bx) = b\,x(\pi - x) \le b\pi^2/4 = a\pi/4$ olduğundan $0 \le f(x)\sin x \le (a\pi/4)^n / n!$ olur ve @thm:integral-properties gereğince integral en fazla $\pi (a\pi/4)^n / n!$'dir. Her $c$ için $c^n/n! \to 0$ olduğundan, @ex:ser-ratio içindeki gibi, bu değer $n \to \infty$ iken 0'a yakınsar.

$n$'yi, madde 4'teki sınır 1'den küçük olacak kadar büyük alın. Madde 1 ve 3 gereğince integral bir tam sayıdır, madde 4 gereğince da 0'dan büyük ve 1'den küçüktür. Bu bir çelişkidir.
:::

::: lean thm:pi-irrational
:::

@fig:elem-niven-integrand, madde 4'teki integrandı $a = \pi$ ve $b = 1$ ile gösterir ($a$ ve $b$ tam sayıları yoktur, ama şekil aynıdır). Tepe noktası $\pi/2$'dedir ve yüksekliği $(\pi^2/4)^n/n!$'dir: $n = 1, 2, 4, 6$ için 2.467, 3.044, 1.544 ve 0.313. Sonunda faktöriyel kazanır, @prop:exp-dominates-polynomials içindeki gibi.

::: figure fig:elem-niven-integrand {fig=n1-niven-integrand width=0.8}
Niven ispatındaki $f(x) \sin x$ integrandı, $a = \pi$ ve $b = 1$ ile, $n = 1, 2, 4, 6$ için çizilmiştir. $(0, \pi)$ üzerinde pozitiftir ve $\pi/2$'ye göre simetriktir. Yüksekliği önce artar, sonra $(\pi^2/4)^n / n!$ gibi 0'a düşer.
:::

Madde 4'teki pozitiflik şu olguyu kullanır: $[c, d]$ üzerinde en az 0 olan ve bir noktada pozitif olan sürekli bir fonksiyonun integrali pozitiftir. Süreklilik gereğince fonksiyon, kısa bir aralıkta o noktadaki değerinin yarısından büyüktür ve @thm:integral-properties integrali, o aralık üzerindeki integralle alttan sınırlar.

::: check chk:elem-irrational
1. Hatanın $10^{-10}$'dan küçük olması için @eq:elem-e-tail gereğince $e$'nin serisinin kaç terimi gerekir?
2. @eq:elem-half-angle ile $\cos(\pi/12)$ ve $\sin(\pi/12)$ değerlerini hesaplayın ve $12 \sin(\pi/12) = 3.1058285$ olduğunu kontrol edin.
3. Niven'in ispatında $n = 1$ için $f$ ve $F$'yi bulun, $a = \pi$, $b = 1$ için $F(0) + F(\pi) = \int_0^\pi f(x) \sin x \, dx$ olduğunu kontrol edin.
:::
