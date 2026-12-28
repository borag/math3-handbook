---
title: Verilen noktalardan geçen polinom
source: content/S17-functions-and-graphs/08-remainder-factor/05-rft-interpolate.md
source_hash: "4f9a2b43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci koordinatları farklı olan iki noktadan geçen tek bir doğru vardır. S14, Bölüm 4'te bu doğruyu eğimden buluruz. Şimdi üç nokta alın: $(0, 1)$, $(1, 3)$ ve $(2, 7)$. Bu noktalar bir doğru üzerinde değildir: birinci noktadan ikinciye eğim 2, ikinciden üçüncüye eğim 4'tür. Üçünden de geçen bir $y = ax^2 + bx + c$ parabolü var mı? Varsa tek midir? Bu kısımda bu soruları istediğimiz sayıda nokta için cevaplayacağız.

## İnterpolasyon polinomu

::: definition def:rft-interpolating (İnterpolasyon polinomu)
$x_0, x_1, \ldots, x_n$ birbirinden farklı $n + 1$ sayı, $y_0, y_1, \ldots, y_n$ de birer sayı olsun. $i = 0, 1, \ldots, n$ için $p(x_i) = y_i$ olan ve 0 ya da derecesi en çok $n$ olan bir $p$ polinomu, $(x_0, y_0), \ldots, (x_n, y_n)$ noktaları için bir **interpolasyon polinomu**dur. $x_i$ sayılarına *düğüm* denir.
:::

Bir interpolasyon polinomunun grafiği verilen bütün noktalardan geçer. İki nokta için interpolasyon polinomunun derecesi en çok 1'dir ve grafiği iki noktadan geçen doğrudur. Tek bir $(x_0, y_0)$ noktası için polinom, $y_0$ sayısıdır.

## Varlık ve teklik

Temel fikir, polinomu basit parçalardan kurmaktır. Her $x_i$ düğümü için, $x_i$'de değeri 1, diğer bütün düğümlerde değeri 0 olan bir $L_i$ polinomu istiyoruz. Çarpan teoremine göre $L_i$'nin, her $j \ne i$ için $x - x_j$ çarpanları olmalıdır. Bu yüzden bunların çarpımını deneriz ve onu $x_i$'deki değerine böleriz:
$$ L_i(x) = \frac{(x - x_0) \cdots (x - x_{i-1})(x - x_{i+1}) \cdots (x - x_n)}{(x_i - x_0) \cdots (x_i - x_{i-1})(x_i - x_{i+1}) \cdots (x_i - x_n)}. $$
Payın, $x_i$ dışındaki her düğüm için bir tane olmak üzere $n$ çarpanı vardır. Düğümler farklı olduğu için paydadaki çarpım 0 olmayan sayıların çarpımıdır ve kesir tanımlıdır.

::: theorem thm:rft-interpolation (İnterpolasyon)
$x_0, \ldots, x_n$ birbirinden farklı $n + 1$ sayı, $y_0, \ldots, y_n$ de birer sayı olsun. O zaman $(x_0, y_0), \ldots, (x_n, y_n)$ noktaları için tek bir $p$ interpolasyon polinomu vardır. Bu polinom şudur:
$$ p(x) = y_0\,L_0(x) + y_1\,L_1(x) + \cdots + y_n\,L_n(x). $$
:::

::: proof
Varlık. Her $L_i$, 1. dereceden $n$ çarpanın çarpımının bir sayıyla çarpımıdır, bu yüzden derecesi $n$'dir. Kendi düğümünde pay ile payda eşittir, yani $L_i(x_i) = 1$. Başka bir $x_j$ düğümünde payın içinde $x_j - x_j = 0$ çarpanı bulunur, yani $L_i(x_j) = 0$. Şimdi $p = y_0L_0 + \cdots + y_nL_n$ alın. @prop:poly-degree-sum gereği $p$, 0'dır ya da derecesi en çok $n$'dir. $x_j$ düğümünde $y_j\,L_j(x_j) = y_j$ dışındaki bütün terimler 0'dır. Yani her $j$ için $p(x_j) = y_j$ olur.

Teklik. $p$ ve $q$, aynı noktalar için iki interpolasyon polinomu olsun. İkisi de 0'dır ya da derecesi en çok $n$'dir ve $n + 1$ farklı düğümde aynı değeri alırlar. @thm:rft-identity gereği katsayıları aynıdır, yani $p = q$.
:::

$p$ için bu formül *Lagrange biçimi*dir. @fig:rft-lagrange, bu kısmın başındaki üç nokta için onu gösterir.

::: example ex:rft-lagrange
0, 1, 2 düğümleri için şunları buluruz:
$$ L_0(x) = \frac{(x - 1)(x - 2)}{(0 - 1)(0 - 2)} = \frac{(x - 1)(x - 2)}{2}, \quad L_1(x) = \frac{x(x - 2)}{1 \cdot (-1)} = -x(x - 2), \quad L_2(x) = \frac{x(x - 1)}{2 \cdot 1}. $$
1, 3 ve 7 değerleri için:
$$ p(x) = \frac{(x - 1)(x - 2)}{2} - 3x(x - 2) + \frac{7x(x - 1)}{2} = \frac{8x^2 - 10x + 2}{2} - 3x^2 + 6x = x^2 + x + 1. $$
Kontrol: $p(0) = 1$, $p(1) = 3$ ve $p(2) = 7$. Teoreme göre $y = x^2 + x + 1$, bu üç noktadan geçen tek parabol ya da doğrudur.
:::

::: figure fig:rft-lagrange {fig=s17-rft-lagrange width=1}
(a) 0, 1 ve 2 düğümleri için $L_0$, $L_1$ ve $L_2$ parçaları. Her biri kendi düğümünde 1 değerini alır ve diğer iki düğümde $x$ eksenini keser. (b) $1 \cdot L_0 + 3 \cdot L_1 + 7 \cdot L_2 = x^2 + x + 1$ toplamı $(0, 1)$, $(1, 3)$ ve $(2, 7)$ noktalarından geçer.
:::

## İkinci bir yol: her seferinde bir nokta

Lagrange biçimi polinomu tek adımda verir. Başka bir yol her seferinde bir nokta ekler ve elle çoğu zaman daha kısadır. İlk $(0, 1)$ noktasına uyan 1 sayısıyla başlayın. İkinci noktaya da uymak için, ilk düğümde 0 olan $x$'in bir katını ekleyin: $1 + bx$ ve $1 + b = 3$, yani $b = 2$. Üçüncü noktaya uymak için, ilk iki düğümde 0 olan $x(x - 1)$'in bir katını ekleyin: $1 + 2x + c\,x(x - 1)$ ve $1 + 4 + 2c = 7$, yani $c = 1$. Sonuç şudur:
$$ 1 + 2x + x(x - 1) = x^2 + x + 1, $$
yani teoremin teklik kısmının vaat ettiği gibi aynı polinom.

::: example ex:rft-sequence
Bir dizi $1, 3, 7, 13, 21$ ile başlıyor. Komşu terimlerin farkları $2, 4, 6, 8$'dir ve her seferinde 2 artar. Bu, $n = 0, 1, 2, 3, 4$ konumlarına bağlı 2. dereceden bir polinomu akla getirir. İlk üç nokta $(0, 1)$, $(1, 3)$ ve $(2, 7)$'den geçen polinom, yukarıdaki gibi $x^2 + x + 1$'dir. Bu polinom $3^2 + 3 + 1 = 13$ ve $4^2 + 4 + 1 = 21$ değerlerini de verir, yani beş terimin hepsine uyar.
:::

Örnek, verilen terimlere uyan bir polinom bulur. Dizinin bu biçimde devam ettiğini ispatlamaz. Dizi yalnızca bize verilen beş sayıdır ve bunlara uyan birçok kural vardır.

## Sonraki terimi belirlemeyen listeler

::: example ex:rft-same-node
Teorem burada kullanılamaz. $(1, 2)$ ve $(1, 5)$ noktaları için bir interpolasyon polinomu yoktur. Bir polinomun 1'de tek bir değeri vardır, bu yüzden grafiği iki noktadan birden geçemez. Teorem farklı düğümler ister. Aynı düğüm aynı değerle iki kez verilirse, örneğin $(1, 2)$ iki kez yazılırsa, bu iki nokta değil tek nokta olur.
:::

::: pitfall pit:rft-next-term
Bir değer listesi sonraki değeri belirlemez. 1, 2, 4, 8, 16 listesi 2'nin kuvvetlerine benzer ve sırada 32 var gibi görünür. Ama $n = 0, 1, 2, 3, 4$ için $(n, 2^n)$ noktalarının interpolasyon polinomu şudur:
$$ p(x) = \frac{x^4 - 2x^3 + 11x^2 + 14x + 24}{24}, $$
ve $p(5) = 31$'dir (@fig:rft-powers-of-two). İki kural da 1, 2, 4, 8, 16 verir ve bundan sonra ayrılırlar. Hatta her $c$ sayısı için, beş noktadan ve $(5, c)$ noktasından geçen bir polinom vardır. Bu yüzden sonraki terim için bir tahmin, yalnızca bir örüntü değil, bir gerekçe de ister.
:::

::: figure fig:rft-powers-of-two {fig=s17-rft-powers-of-two width=0.8}
$n = 0, 1, 2, 3, 4$ için $(n, 2^n)$ noktaları ve bunlardan geçen interpolasyon polinomu. 5'te eğrinin yüksekliği 31'dir, oysa $2^5 = 32$'dir (içi boş nokta).
:::

::: check chk:rft-interpolate
1. $(1, 4)$ ve $(3, 10)$ noktaları için interpolasyon polinomunu bulun.
2. $(0, 3)$, $(1, 2)$ ve $(2, 3)$ noktalarından geçen, derecesi en çok 2 olan polinomu bulun.
3. Dört nokta $y = 2x - 1$ doğrusu üzerinde yer alıyor. Bunların interpolasyon polinomu nedir?
4. $(2, 0)$ ve $(2, 1)$ noktaları için neden bir interpolasyon polinomu yoktur?
:::
