---
title: Pell dizileri
source: content/F5-computability/13-hilberts-tenth-problem/03-mrdp-pell.md
source_hash: "f0c1c0dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Polinomlardan üs almaya giden yol, tek bir denklem ailesinden geçer: $x^2 - (a^2 - 1) y^2 = 1$. Bu denklemlerin çözümleri kuvvetler gibi büyür ve kalanları, denklem olarak yazılabilecek kadar keskin kurallara uyar.

## Diziler

$a \ge 2$ olsun ve $d = a^2 - 1$ alalım. $(a - 1)^2 < d < a^2$ olduğundan $d$ bir kare değildir. Bu yüzden $\sqrt{d}$ irrasyoneldir ve $r, s$ tam sayılarıyla yazılan $r + s \sqrt{d}$ sayısı $r$ ile $s$'yi belirler.

::: definition def:mrdp-pell-sequence (Pell dizisi)
$a \ge 2$ ve $n \ge 0$ için $x_n(a)$ ve $y_n(a)$ doğal sayıları şöyle tanımlanır:
$$ x_n(a) + y_n(a) \sqrt{d} = (a + \sqrt{d})^n , \qquad d = a^2 - 1 . $$
:::

::: lean def:mrdp-pell-sequence
:::

Bunlara $a$'nın **Pell dizileri** (Pell sequences) denir. $a$ sabit olduğunda $x_n$ ve $y_n$ yazarız. Böylece $x_0 = 1$, $y_0 = 0$, $x_1 = a$ ve $y_1 = 1$ olur. $a = 2$ için ikililer $(1, 0)$, $(2, 1)$, $(7, 4)$, $(26, 15)$, $(97, 56)$'dır.

$r + s \sqrt{d} \mapsto r - s \sqrt{d}$ dönüşümü toplamları ve çarpımları korur. Bu yüzden $x_n - y_n \sqrt{d} = (a - \sqrt{d})^n$ olur. İkisini çarpmak $x_n^2 - d y_n^2 = (a^2 - d)^n = 1$ verir. $(a + \sqrt{d})^{-1} = a - \sqrt{d}$ olduğundan, $(a + \sqrt{d})^{m \pm n}$ ifadesini kuvvetlerin çarpımıyla karşılaştırmak toplam formüllerini verir:
$$ x_{m \pm n} = x_m x_n \pm d \, y_m y_n , \qquad y_{m \pm n} = x_n y_m \pm x_m y_n , $$
burada eksi işareti için $n \le m$ alınır. $m + 1$ ve $m - 1$ için olan formülleri toplamak şu indirgeme bağıntılarını verir:
$$ x_{m + 1} = 2a \, x_m - x_{m - 1} , \qquad y_{m + 1} = 2a \, y_m - y_{m - 1} . $$
Toplam formülüne göre $y_{m + 1} = x_m + a y_m > y_m$ olur. Dolayısıyla $y_n$ artar ve $y_n \ge n$ olur, $x_n$ de aynı şekilde artar. İndirgeme bağıntısı buradan $(2a - 1) y_m \le y_{m + 1} \le 2a \, y_m$ verir. Böylece $(2a - 1)^n \le y_{n + 1} \le (2a)^n$ olur (@fig:mrdp-growth). $x_n$ ile $y_n$'nin bir ortak böleni $x_n^2 - d y_n^2 = 1$'i böler, bu yüzden $\gcd(x_n, y_n) = 1$ olur.

::: figure fig:mrdp-growth {fig=f5-mrdp-growth width=0.9}
$a = 2, 4, 10$ ve $1 \le n \le 12$ için $y_n(a)$, logaritmik ölçekte. Her dizi $(2a - 1)^{n - 1}$ ve $(2a)^{n - 1}$ doğrularının arasında kalır, bu yüzden eğim $a$'yı verir.
:::

::: theorem thm:mrdp-pell-solutions (Bütün çözümler)
$a \ge 2$ olsun. $x^2 - (a^2 - 1) y^2 = 1$ denkleminin $(x, y) \in \mathbb{N}^2$ çözümleri, tam olarak $n \ge 0$ için $(x_n(a), y_n(a))$ ikilileridir.
:::

::: proof
Bu ikililer çözümdür. Karşıtı için $y$ üzerinde güçlü tümevarım kullanırız. Değişmez şudur: ikinci bileşeni $y$'den küçük olan her çözüm bir $(x_m, y_m)$'dir. $(x, y)$ bir çözüm olsun. $y = 0$ ise $x = 1 = x_0$ olur. $y \ge 1$ ise $x'$ ve $y'$ şöyle olsun:
$$ x' + y' \sqrt{d} = (x + y \sqrt{d})(a - \sqrt{d}) , \quad \text{yani} \quad x' = a x - d y , \; y' = a y - x . $$
O zaman yukarıdakiyle aynı kuralla $x'^2 - d y'^2 = 1$ olur. $y' < y$ olur, çünkü $(a - 1)^2 < d$ olduğundan $(a - 1)^2 y^2 < 1 + d y^2 = x^2$ eşitsizliği sağlanır. $y' \ge 0$ olur, çünkü $y \ge 1$ olduğundan $x^2 = 1 + d y^2 \le a^2 y^2$ sağlanır. $x' > 0$ olur, çünkü $d < a^2$ olduğundan $d^2 y^2 < a^2 (1 + d y^2) = a^2 x^2$ sağlanır. Değişmez gereğince bir $m$ için $(x', y') = (x_m, y_m)$ olur ve $x + y \sqrt{d} = (x_m + y_m \sqrt{d})(a + \sqrt{d})$ eşitliği $(x, y) = (x_{m + 1}, y_{m + 1})$ sonucunu verir.
:::

::: lean thm:mrdp-pell-solutions
:::

@fig:mrdp-pell içindeki resim $a = 2$ için adımları gösterir.

::: figure fig:mrdp-pell {fig=f5-mrdp-pell width=0.9}
$x^2 - 3 y^2 = 1$ hiperbolü ve $\mathbb{N}^2$ içindeki $(1, 0)$, $(2, 1)$, $(7, 4)$, $(26, 15)$ çözümleri. Her ok $x + y \sqrt{3}$ sayısını $2 + \sqrt{3}$ birimiyle çarpar; bu da $(x, y)$ ikilisini $(2x + 3y, x + 2y)$ ikilisine götürür.
:::

## Denklikler

::: proposition prop:mrdp-congruences (Pell dizilerinin denklikleri)
$a \ge 2$ ve $n, t \ge 0$ olsun.

1. $y_n \equiv n \pmod{a - 1}$ ve $y_n \equiv n \pmod 2$.
2. $b \ge 2$ ve $a \equiv b \pmod c$ ise $x_n(a) \equiv x_n(b)$ ve $y_n(a) \equiv y_n(b) \pmod c$.
3. $1 \le m \le a$ ise $x_n - y_n (a - m) \equiv m^n \pmod{2am - m^2 - 1}$.
4. $n \ge 1$ ise $y_n \mid y_t$ ancak ve ancak $n \mid t$ ise geçerlidir ve $y_n^2 \mid y_t$ ise $y_n \mid t$ olur.
5. $n \ge 1$ ise her $j \ge 0$ için $x_{2n + j} \equiv -x_j$ ve $x_{4n + j} \equiv x_j \pmod{x_n}$ olur. $0 \le j \le 2n$ için $x_{2n - j} \equiv -x_j$ ve $x_{4n - j} \equiv x_j \pmod{x_n}$ olur.
:::

::: proof
Madde 1-3 için, iki taraf da $n = 0$ ve $n = 1$ değerlerinde aynı değerleri alır. İki taraf da aynı modülde $u_{n + 1} \equiv 2a \, u_n - u_{n - 1}$ bağıntısını sağlar, bu yüzden $n$ üzerinde tümevarımla eşit olurlar. 1. madde için $n + 1 = 2n - (n - 1)$ ve $2a \equiv 2 \pmod{a - 1}$ olur. $2$ modülünde ise iki taraf da $u_{n + 1} \equiv u_{n - 1}$ bağıntısını sağlar. 2. madde için $a$ ve $b$ yinelemeleri $c$ modülünde aynıdır. 3. madde için $0$ ve $1$ değerleri $1$ ve $a - (a - m) = m$ olur ve $m^{n + 1} = 2a \, m^n - m^{n - 1} + m^{n - 1} (m^2 - 2am + 1)$ eşitliği geçerlidir.

Madde 4 için, $t = n l$ ise $y_{n(l + 1)} = x_n y_{nl} + x_{nl} y_n$ eşitliğinden $l$ üzerinde tümevarımla $y_n \mid y_{nl}$ olur. Tersine, $y_n \mid y_t$ olsun ve $t = q n + r$ yazalım, burada $0 \le r < n$. O zaman $y_t = x_r y_{qn} + x_{qn} y_r$ olur, bu yüzden $y_n \mid x_{qn} y_r$ olur. $y_n$'yi ve $x_{qn}$'yi bölen bir asal, $y_{qn}$'yi ve $x_{qn}$'yi de böler, bu yüzden $y_n \mid y_r$ olur. $y_r < y_n$ olduğundan $y_r = 0$ ve $r = 0$ bulunur. İkinci iddia için $t = nl$ olsun ve $(x_n + y_n \sqrt{d})^l$ ifadesini binom teoremiyle açalım. $y_n^3$ veya daha yüksek kuvvet içeren terimler $y_n^3$ modülünde düşer, bu yüzden $y_{nl} \equiv l \, x_n^{l - 1} y_n \pmod{y_n^3}$ olur. Şimdi $y_n^2 \mid y_{nl}$ olması $y_n \mid l \, x_n^{l - 1}$ verir, bu yüzden $y_n \mid l$ ve $y_n \mid t$ olur.

Madde 5 için toplam formülleri $x_{2n} = 2 x_n^2 - 1 \equiv -1$ ve $y_{2n} = 2 x_n y_n \equiv 0 \pmod{x_n}$ verir. Böylece her $j \ge 0$ için $x_{2n + j} = x_{2n} x_j + d \, y_{2n} y_j \equiv -x_j$ olur ve $j \le 2n$ için $x_{2n - j} = x_{2n} x_j - d \, y_{2n} y_j \equiv -x_j$ olur. Artı işaretini bir kez daha kullanırsak $x_{4n \pm j} = x_{2n + (2n \pm j)} \equiv -x_{2n \pm j} \equiv x_j$ elde ederiz.
:::

::: lean prop:mrdp-congruences
:::

Madde 5 gereğince $x_t \bmod x_n$ değeri $t$'de $4n$ periyoduyla periyodiktir. Madde 2 gereğince $c$ modülündeki kalanlar yalnızca $a \bmod c$ değerine bağlıdır (@fig:mrdp-congruence).

::: figure fig:mrdp-congruence {fig=f5-mrdp-congruence width=1.0}
$n \le 23$ için $5$ modülünde $x_n(3)$ ve $x_n(8)$. $3 \equiv 8 \pmod 5$ olduğundan iki satır, @prop:mrdp-congruences önermesinin 2. maddesi gereğince aynıdır. İkisi de uzunluğu $6$ olan $1, 3, 2, 4, 2, 3$ bloğunu tekrarlar.
:::

Son olgu, Matiyasevich'in ispatının özüdür. Bir kalandan bir indisi geri bulur; @fig:mrdp-step-down bunu $a = 2$ için gösterir.

::: proposition prop:mrdp-step-down (Aşağı inme lemması)
$n \ge 1$, $0 < i \le n$ ve $0 \le j < 4n$ olsun. $x_i \equiv x_j \pmod{x_n}$ ise $j = i$ veya $j = 4n - i$ olur.
:::

::: proof
Önce, $a = 2$ ve $n = 1$ durumu dışında $2 x_{n - 1} < x_n$ olur. $n \ge 2$ için yineleme $x_n \ge (2a - 1) x_{n - 1} \ge 3 x_{n - 1}$ verir. $n = 1$ için $x_0 = 1$ ve $x_1 = a$ olur. O zaman $x_0 < \cdots < x_{n - 1}$ sayılarının kalanları $(0, x_n / 2)$ aralığında kalır, $x_n$'nin kalanı $0$'dır ve @prop:mrdp-congruences önermesinin 5. maddesine göre $x_{n + 1}, \dots, x_{2n}$ sayılarının kalanları $(x_n / 2, x_n)$ aralığındaki $x_n - x_{n - 1}, \dots, x_n - x_0$ olur. Dolayısıyla $x_0, \dots, x_{2n}$ sayıları $x_n$ modülünde ikişer ikişer denk değildir. $a = 2$ ve $n = 1$ için $x_0, x_1, x_2$ sayılarının kalanları $1, 0, 1$ olur ve tek çakışma $0$ ile $2$ indisleri arasındadır.

$j \le 2n$ ise bu, $j = i$ sonucunu verir, çünkü $0 < i \le n$ olduğundan $i$ bu çakışmanın dışında kalır. $2n < j < 4n$ ise madde 5 gereğince $x_j \equiv x_{4n - j}$ olur ve $0 < 4n - j < 2n$ olduğundan $4n - j = i$ bulunur.
:::

::: lean prop:mrdp-step-down
:::

::: figure fig:mrdp-step-down {fig=f5-mrdp-step-down width=1.0}
$a = 2$ ve $n = 3$ için aşağı inme lemması, $x_3 = 26$. Üst: $j = 0, \dots, 11$. Alt: $x_j \bmod 26$. Satır simetriktir: $0 < j < 12$ için $x_j \equiv x_{12 - j}$ olur ve başka hiçbir kalan tekrarlanmaz. Bu yüzden $x_2 \equiv x_j$ yalnızca $j = 2$ ve $j = 10$ için sağlanır.
:::

## Olguları kontrol etmek

::: algorithm alg:mrdp-pell (Pell dizileri ve denklikleri)
Girdi: $a \ge 2$ ve bir $N$ sınırı.

1. $x_0 = 1$, $x_1 = a$, $y_0 = 0$, $y_1 = 1$ olsun ve $k \le N$ için $x_k, y_k$ değerlerini indirgeme bağıntılarıyla, büyük tam sayılarla hesaplayın.
2. $N$'ye kadar bütün indisler için $x_k^2 - d y_k^2 = 1$ eşitliğini, toplam formüllerini, $y_k$ üzerindeki sınırları ve @prop:mrdp-congruences önermesinin 1, 3 ve 4. maddelerini kontrol edin. $4m \le N$ olan her $m$ için madde 5'i ve @prop:mrdp-step-down önermesini $x_m$ modülünde kontrol edin.
:::

`CheckPell`, her $a \le 20$ için $N = 50$ ile kontrolleri çalıştırır ve hiçbir hata bulmaz. `TestShift` ise madde 2'yi kontrol eder.

::: check chk:mrdp-pell
1. $x_3(3)$ ve $y_3(3)$ değerlerini hesaplayın ve bunların $x^2 - 8 y^2 = 1$ denklemini sağladığını kontrol edin.
2. $y_{10}(5) \bmod 4$ kaçtır?
3. Aşağı inme lemması neden $i > 0$ varsayar?
:::
