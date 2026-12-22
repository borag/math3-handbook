---
title: İndirgeme bağıntıları ve basit kesirler
source: content/D1-discrete-mathematics/07-generating-functions/03-gf-recurrences.md
source_hash: "34aa4b92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, doğrusal indirgeme bağıntılarını $r^n$ biçiminde bir tahminle ve bütün çözümlerin bu tür terimlerin toplamı olduğunu söyleyen bir teoremle çözdü. Üreteç fonksiyonlar aynı çözümleri tahmin yapmadan bulur. Yöntemin dört adımı vardır ve Hanoi kuleleri bunları gösterir.

::: example ex:gf-hanoi (Hanoi kuleleri yeniden)
Hamle sayıları $T_0 = 0$ ve her $n \ge 1$ için $T_n = 2T_{n-1} + 1$ bağıntısını sağlar. $T(x) = \sum_{n \ge 0} T_n x^n$ olsun.

1. $n$ için kuralı $x^n$ ile çarpın ve bütün $n \ge 1$ üzerinden toplayın: $\sum_{n \ge 1} T_n x^n = 2x \sum_{n \ge 1} T_{n-1} x^{n-1} + \sum_{n \ge 1} x^n$.
2. Her toplamı $T(x)$ ve bilinen serilerle yazın: $T(x) - T_0 = 2x T(x) + \frac{x}{1 - x}$.
3. $T(x)$ için çözün: $T(x) = \frac{x}{(1 - x)(1 - 2x)}$.
4. Kesri basit kesirlere ayırın ve katsayıları okuyun. Burada $x = (1 - x) - (1 - 2x)$ olduğundan şunu buluruz:
$$ T(x) = \frac{1}{1 - 2x} - \frac{1}{1 - x} = \sum_{n \ge 0} (2^n - 1) x^n , $$
Buradan, tıpkı Bölüm 6'daki gibi, $T_n = 2^n - 1$ çıkar.
:::

## Rasyonel üreteç fonksiyonlar

Adım 2, sabit katsayılı her doğrusal indirgeme bağıntısı için işler ve her zaman iki polinomun kesrini verir.

::: theorem thm:gf-rational (İndirgeme bağıntıları ve kesirler)
$k \ge 1$ olsun, $c_1, \dots, c_k$ sayılar olsun ve $Q(x) = 1 - c_1 x - c_2 x^2 - \dots - c_k x^k$ olsun. Bir $(a_n)$ dizisi, ancak ve ancak $A(x) Q(x)$ çarpımı derecesi $k$'den küçük bir $P(x)$ polinomuysa şu kuralı sağlar:
$$ a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} \qquad \text{şu değerlerin her biri için: } n \ge k $$
Bu durumda $A(x) = \frac{P(x)}{Q(x)}$ olur ve $P$'nin katsayıları $a_0, \dots, a_{k-1}$ değerlerinden gelir.
:::

::: proof
$m < 0$ için $a_m = 0$ alın. @eq:gf-convolution ile $A(x) Q(x)$ çarpımında $x^n$'nin katsayısı $a_n - c_1 a_{n-1} - \dots - c_k a_{n-k}$ olur. Bu katsayı her $n \ge k$ için ancak ve ancak kural her $n \ge k$ için geçerliyse 0'dır ve $A(x)Q(x)$'in derecesi $k$'den küçük bir polinom olması da tam olarak bu demektir. $Q$'nun sabit terimi 1 olduğundan tersi vardır (@prop:gf-inverse) ve $A = P/Q$ olur. $P$'nin katsayıları, $n < k$ için $AQ$ çarpımındaki $x^n$ katsayılarıdır ve yalnızca $a_0, \dots, a_{n}$ değerlerini kullanır.
:::

::: lean thm:gf-rational
:::

$Q$ polinomu, Bölüm 6'daki karakteristik polinomun tersten yazılmış hâlidir. Kuralın karakteristik polinomu $\chi(x) = x^k - c_1 x^{k-1} - \dots - c_k$ ifadesidir (@def:recurrence-characteristic-polynomial) ve $Q(x) = x^k \chi(1/x)$ olur. $r_i$ kökleri farklı olmak üzere $\chi(x) = (x - r_1)^{m_1} \cdots (x - r_s)^{m_s}$ ise şu eşitlik geçerlidir:
$$ Q(x) = x^{m_1}\Bigl(\frac{1}{x} - r_1\Bigr)^{m_1} \cdots \, x^{m_s} \Bigl(\frac{1}{x} - r_s\Bigr)^{m_s} = (1 - r_1 x)^{m_1} \cdots (1 - r_s x)^{m_s} , $$
çünkü $m_1 + \dots + m_s = k$. Yani $\chi$'nin kökleri $Q$ içinde $1 - r x$ çarpanları olarak görünür. $c_k \ne 0$ ise hiçbir kök 0 değildir.

## Basit kesirler

Adım 4, polinomlar cebirinden bir olgu kullanır. Burada onu ispatsız kullanıyoruz; ispatı polinomların kalanlı bölmesini gerektirir.

::: remark rem:gf-partial-fractions (Basit kesirler)
$r_i$ farklı ve sıfırdan farklı sayılar olmak üzere $Q(x) = (1 - r_1 x)^{m_1} \cdots (1 - r_s x)^{m_s}$ olsun ve $P$, derecesi $m_1 + \dots + m_s$'den küçük bir polinom olsun. Bu durumda şu eşitliği sağlayan $b_{ij}$ sayıları vardır:
$$ \frac{P(x)}{Q(x)} = \sum_{i=1}^{s} \sum_{j=1}^{m_i} \frac{b_{ij}}{(1 - r_i x)^j} . $$
:::

$b_{ij}$ sayılarını bulmak için iki tarafı $Q(x)$ ile çarpın ve katsayıları karşılaştırın ya da ortaya çıkan polinom özdeşliğinde $x$ yerine uygun değerler koyun. @eq:gf-negative-powers gereğince her basit kesrin bilinen bir serisi vardır:
$$ [x^n] \frac{1}{(1 - r x)^j} = \binom{n + j - 1}{j - 1} r^n , $$
ve $\binom{n + j - 1}{j - 1}$, $n$'de derecesi $j - 1$ olan bir polinomdur. Böylece $a_n$, $q_i$ derecesi $m_i$'den küçük bir polinom olmak üzere $q_i(n) r_i^n$ terimlerinin toplamıdır. Bu, Bölüm 6'daki @thm:distinct-roots-solution ve @thm:repeated-roots-solution teoremlerinin yeniden elde edilmesidir; bu kez tahmin yoktur ve katlı kökler için ayrı bir işlem gerekmez.

::: example ex:gf-fibonacci (Fibonacci sayıları)
$F_0 = 0$ ve $F_1 = 1$ ile $F_n = F_{n-1} + F_{n-2}$ kuralı $Q(x) = 1 - x - x^2$ ve $P(x) = F_0 + (F_1 - F_0) x = x$ verir, dolayısıyla şunu buluruz:
$$ F(x) = \sum_{n \ge 0} F_n x^n = \frac{x}{1 - x - x^2} . $$ {#eq:gf-fibonacci}
$x^2 - x - 1$ karakteristik polinomunun kökleri $\phi$ ve $\psi$'dir (@def:golden-ratio), bu yüzden $1 - x - x^2 = (1 - \phi x)(1 - \psi x)$ olur. $\phi - \psi = \sqrt{5}$ olduğundan şu eşitlik geçerlidir:
$$ \frac{1}{1 - \phi x} - \frac{1}{1 - \psi x} = \frac{(\phi - \psi) x}{(1 - \phi x)(1 - \psi x)} = \sqrt{5} \, F(x) . $$
@eq:gf-geometric ile $F_n = (\phi^n - \psi^n)/\sqrt{5}$ bulunur; bu Binet formülüdür (@thm:binet).
:::

::: example ex:gf-repeated-root (Katlı bir kök)
$a_0 = 1$, $a_1 = 4$ ve $n \ge 2$ için $a_n = 4a_{n-1} - 4a_{n-2}$ olsun. Burada $Q(x) = 1 - 4x + 4x^2 = (1 - 2x)^2$ ve $P(x) = a_0 + (a_1 - 4a_0) x = 1$ olur. Dolayısıyla $A(x) = \frac{1}{(1 - 2x)^2}$ ve @eq:gf-negative-powers ile $a_n = (n + 1) 2^n$ bulunur. İlk terimler $1, 4, 12, 32$ kurala uyar.
:::

## Fazladan terimli kurallar

Kuraldaki fazladan bir $f(n)$ terimi, denkleme $f$'nin üreteç fonksiyonunu ekler. Bu seri bir kesirse, örneğin $Q$ bir polinom olmak üzere $f(n) = Q(n) s^n$ için, yöntem değişmeden sürer.

::: example ex:gf-extra-term (Fazladan bir terim)
$a_0 = 1$ ve $n \ge 1$ için $a_n = 2a_{n-1} + 3^n$ olsun. Adım 1 ve 2, $A(x) - 1 = 2x A(x) + \frac{1}{1 - 3x} - 1$ verir, dolayısıyla şunu buluruz:
$$ A(x) = \frac{1}{(1 - 2x)(1 - 3x)} = \frac{3}{1 - 3x} - \frac{2}{1 - 2x} , $$
çünkü $3(1 - 2x) - 2(1 - 3x) = 1$. Yani $a_n = 3^{n+1} - 2^{n+1}$. Kontrol: $a_1 = 9 - 4 = 5 = 2 \cdot 1 + 3$.
:::

## Para üstü vermek

Üreteç fonksiyonlar, ortada hiçbir indirgeme bağıntısı yokken de sayar. Madenî paraların sırası önemli değilse, $n$ sentlik tutarı 1 sentlik ve 2 sentlik paralarla kaç yoldan ödeyebilirsiniz? Bir ödeme yolu, $e_1 + 2e_2 = n$ olacak biçimde $e_1, e_2 \ge 0$ tam sayılarından oluşan bir $(e_1, e_2)$ ikilisidir. 1 sentlik paralar $\sum_{e} x^{e} = \frac{1}{1 - x}$ serisini, 2 sentlik paralar $\sum_e x^{2e} = \frac{1}{1 - x^2}$ serisini verir ve çarpımın sayma anlamı gereğince cevap şudur:
$$ [x^n] \frac{1}{(1 - x)(1 - x^2)} . $$
Burada $(1 - x)(1 - x^2) = (1 - x)^2 (1 + x)$ olur ve basit kesirler şunlardır:
$$ \frac{1}{(1 - x)^2 (1 + x)} = \frac{1/2}{(1 - x)^2} + \frac{1/4}{1 - x} + \frac{1/4}{1 + x} . $$
Böylece yol sayısı $\frac{n + 1}{2} + \frac14 + \frac{(-1)^n}{4}$ olur ve bu $\lfloor n/2 \rfloor + 1$'e eşittir. Doğrudan sayım da aynı cevabı verir: 2 sentlik para sayısı $e_2$, 0'dan $\lfloor n/2 \rfloor$'ye kadar gider.

::: proposition prop:gf-change (Para üstü vermek)
$v_1, \dots, v_s$ farklı pozitif tam sayılar olsun. $n$ tutarını $v_1, \dots, v_s$ değerlerindeki paralarla, her biri istenen sayıda kullanılarak ve sıra yok sayılarak ödemenin yollarının sayısı şudur:
$$ [x^n] \frac{1}{(1 - x^{v_1}) (1 - x^{v_2}) \cdots (1 - x^{v_s})} . $$
:::

::: proof
Bir ödeme yolu, $e_i$ değeri $v_i$ olan paraların sayısı olmak üzere $e_1 v_1 + \dots + e_s v_s = n$ koşulunu sağlayan, $e_i \ge 0$ tam sayılarından oluşan bir $(e_1, \dots, e_s)$ demetidir. $\frac{1}{1 - x^{v_i}} = \sum_{e \ge 0} x^{e v_i}$ çarpanı, $e_i$ seçeneklerinin, $e_i v_i$ değerlerine göre sayılan üreteç fonksiyonudur. @prop:convolution-product ile çarpımda $x^n$'nin katsayısı, değerlerinin toplamı $n$ olan demetlerin sayısıdır.
:::

::: lean prop:gf-change
:::

1, 5, 10, 25 ve 50 sentlik beş çeşit madenî para için bir bilgisayar beş seriyi $x^{100}$'e kadar çarpar. Bir doları ödemenin 292 yolu olduğunu bulur; 50 sentlik para olmadan 242 yol vardır. `examples/D1/partitions` içindeki `Change` fonksiyonu, Kısım 5'in bölüntüler için açıkladığı gibi, bunu her seferinde bir çarpanla yapar.

::: check chk:gf-recurrences
1. $a_0 = 2$ ve $a_1 = 3$ ile $a_n = 3a_{n-1} - 2a_{n-2}$ için @thm:gf-rational içindeki $Q(x)$ ve $P(x)$ polinomlarını bulun.
2. $\frac{1}{(1 - x)(1 - 2x)}$ kesrini basit kesirlere ayırın ve katsayılarını bulun.
3. 10 sentlik tutarı 1 ve 2 sentlik paralarla kaç yoldan ödeyebilirsiniz?
:::
