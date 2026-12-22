---
title: Doğrusal indirgeme bağıntıları ve farklı kökler
source: content/D1-discrete-mathematics/06-recurrence-relations/02-distinct-roots.md
source_hash: "7f1668c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1'deki $T_n = 2T_{n-1} + 1$, $L_n = L_{n-1} + n$ ve $F_n = F_{n-1} + F_{n-2}$ indirgeme bağıntılarının bir ortak yanı vardır. Her biri bir terimi, kendinden önceki terimlerin sabit katlarının toplamı artı belki yalnızca $n$'ye bağlı bir terim olarak verir. Bu kısım ve sonraki iki kısım, bu türden bütün indirgeme bağıntılarını çözer.

## Doğrusal indirgeme bağıntıları

::: definition def:linear-recurrence (Doğrusal indirgeme bağıntısı)
$k \ge 1$, $c_k \ne 0$ olmak üzere $c_1, \dots, c_k$ sayılar ve $(f(n))_{n \ge k}$ bir dizi olsun. Şu kurala sabit katsayılı, $k$. mertebeden bir **doğrusal indirgeme bağıntısı** (linear recurrence) denir:
$$ a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} + f(n) \qquad \text{şu değerler için: } n \ge k $$ {#eq:rec-linear}
Her $n$ için $f(n) = 0$ ise bağıntı homojendir. Bir çözüm, her $n \ge k$ için bu kurala uyan bir $(a_n)_{n \ge 0}$ [[sequence|dizisidir]].
:::

::: lean def:linear-recurrence
:::

Fibonacci kuralı $c_1 = c_2 = 1$ olan, 2. mertebeden homojen bir bağıntıdır. Hanoi kuralı $c_1 = 2$ ve $f(n) = 1$ olan, 1. mertebeden bir bağıntıdır. Bölüm 5'teki $D_n = n D_{n-1} + (-1)^n$ kuralı doğrusaldır ama $n$ katsayısı sabit değildir, bu yüzden bu bölümün yöntemleri ona uygulanmaz. $a_n = a_{n-1}^2$ kuralı doğrusal değildir. $c_k \ne 0$ koşulu, kuralın tam $k$ adım geriye uzandığını söyler.

::: proposition prop:rec-solutions (Doğrusal indirgeme bağıntısının çözümleri)
$k$ mertebeli bir doğrusal indirgeme bağıntısı alın.

1. Her $u_0, \dots, u_{k-1}$ sayıları için bağıntının, $i = 0, \dots, k - 1$ için $a_i = u_i$ olan tek bir çözümü vardır.
2. Bağıntı homojense, $(a_n)$ ve $(b_n)$ çözümlerse ve $s$ ile $t$ sayılarsa $(s a_n + t b_n)$ bir çözümdür.
:::

::: proof
Madde 1, $k$ başlangıç değerli bir [[recursive-definition|özyinelemeli tanımdır]]: kural her terimi öncekilerden verir, bu yüzden böyle tek bir dizi vardır (@prop:recursion-unique). Madde 2 için $a_n$ kuralını $s$ ile, $b_n$ kuralını $t$ ile çarpın ve toplayın.
:::

::: lean prop:rec-solutions
:::

Demek ki bir çözüm ilk $k$ terimiyle belirlenir ve bir indirgeme bağıntısını çözmek, ilk terimleri verilen çözüm için bir formül bulmak demektir. Madde 2, çözümleri basit çözümlerden kurmamızı sağlar.

## Geometrik çözümler

$r \ne 0$ olmak üzere hangi $a_n = r^n$ geometrik dizileri homojen bir doğrusal indirgeme bağıntısını çözer? $f = 0$ alarak @eq:rec-linear içine $r^n$ koyun; şunu elde edersiniz:
$$ r^n - c_1 r^{n-1} - \dots - c_k r^{n-k} = r^{n-k} \left( r^k - c_1 r^{k-1} - \dots - c_{k-1} r - c_k \right) . $$
Bu ifade, ancak ve ancak parantez içindeki polinom $r$'de sıfırsa her $n \ge k$ için sıfırdır.

::: definition def:recurrence-characteristic-polynomial (Karakteristik polinom)
@eq:rec-linear bağıntısı için şu polinoma **indirgeme bağıntısının karakteristik polinomu** (characteristic polynomial of a recurrence) denir:
$$ p(x) = x^k - c_1 x^{k-1} - c_2 x^{k-2} - \dots - c_{k-1} x - c_k . $$
:::

::: lean def:recurrence-characteristic-polynomial
:::

$p$'nin sabit terimi $-c_k \ne 0$ olur, bu yüzden 0, $p$'nin bir kökü değildir. $F_n = F_{n-1} + F_{n-2}$ kuralının karakteristik polinomu $x^2 - x - 1$, $a_n = 5a_{n-1} - 6a_{n-2}$ kuralınınki ise $x^2 - 5x + 6 = (x - 2)(x - 3)$ olur. $p$'yi yazmak için kuralın bütün terimlerini sola taşıyın ve $a_{n-i}$ yerine $x^{k-i}$ koyun.

::: proposition prop:rec-geometric-solution (Geometrik çözümler)
$r \ne 0$ olsun. $(r^n)$ dizisi, ancak ve ancak $p(r) = 0$ ise karakteristik polinomu $p$ olan homojen indirgeme bağıntısının bir çözümüdür.
:::

::: proof
Yukarıdaki hesaba göre kural $n$'de $r^{n-k} p(r)$ farkıyla bozulur ve $r^{n-k} \ne 0$ olur.
:::

::: lean prop:rec-geometric-solution
:::

Demek ki $2^n$ ve $3^n$, $a_n = 5a_{n-1} - 6a_{n-2}$ bağıntısının çözümleridir ve @prop:rec-solutions gereğince her $b_1$ ve $b_2$ sayısı için $b_1 2^n + b_2 3^n$ de bir çözümdür. Bunlar bütün çözümler midir? Evet; nedeni, bunların herhangi iki başlangıç değerine uyacak kadar çok olmasıdır.

## Teorem

::: theorem thm:distinct-roots-solution (Farklı kökler)
Karakteristik polinomunun gerçek ya da karmaşık $k$ farklı kökü $r_1, \dots, r_k$ olan, $k$. mertebeden homojen bir doğrusal indirgeme bağıntısı alın. O zaman bir $(a_n)$ dizisi, ancak ve ancak şu koşulu sağlayan $b_1, \dots, b_k$ sayıları varsa bir çözümdür:
$$ a_n = b_1 r_1^n + b_2 r_2^n + \dots + b_k r_k^n \qquad \text{şu değerlerin her biri için: } n \ge 0 . $$
:::

::: proof
Bu biçimdeki diziler, @prop:rec-geometric-solution önermesi ve @prop:rec-solutions önermesinin 2. maddesi gereğince çözümlerdir. Karşıtını burada $k = 2$ için, her $k$ için ise Kısım 3'te, @thm:repeated-roots-solution teoreminin bir durumu olarak ispatlıyoruz.

$k = 2$, kökler $r_1 \ne r_2$ ve $(a_n)$ bir çözüm olsun. Şu koşulu sağlayan $b_1$ ve $b_2$ arıyoruz:
$$ b_1 + b_2 = a_0 , \qquad b_1 r_1 + b_2 r_2 = a_1 . $$
İkinci denklemden birinci denklemin $r_1$ katını çıkarın: $b_2 (r_2 - r_1) = a_1 - r_1 a_0$. $r_2 \ne r_1$ olduğundan bu $b_2$'yi verir, sonra da $b_1 = a_0 - b_2$ olur. Bu sayılarla $b_1 r_1^n + b_2 r_2^n$ dizisi, ilk iki terimi $(a_n)$'ninkilerle aynı olan bir çözümdür. @prop:rec-solutions önermesinin 1. maddesi gereğince iki dizi eşittir.
:::

::: lean thm:distinct-roots-solution
:::

İspat aynı zamanda yöntemdir. Homojen bir indirgeme bağıntısını çözmek için:

1. karakteristik polinomu yazın ve köklerini bulun;
2. kökler farklı ise çözümü, bilinmeyen $b_i$ sayılarıyla $b_1 r_1^n + \dots + b_k r_k^n$ biçiminde yazın;
3. $b_i$'leri, $k$ doğrusal denklem veren başlangıç değerlerinden bulun.

::: example ex:rec-two-roots (İki kök)
$a_0 = 1$ ve $a_1 = 8$ olmak üzere $n \ge 2$ için $a_n = a_{n-1} + 6 a_{n-2}$ bağıntısını çözün. Karakteristik polinom $x^2 - x - 6 = (x - 3)(x + 2)$ olur ve kökleri 3 ile $-2$'dir. Böylece $a_n = b_1 3^n + b_2 (-2)^n$ olur ve başlangıç değerleri $b_1 + b_2 = 1$ ile $3b_1 - 2b_2 = 8$ denklemlerini verir. Buradan $5b_1 = 10$, yani $b_1 = 2$ ve $b_2 = -1$ bulunur ve şu olur:
$$ a_n = 2 \cdot 3^n - (-2)^n . $$
Kontrol: kural $a_2 = 8 + 6 = 14$, formül de $18 - 4 = 14$ verir. Büyük $n$ için $2 \cdot 3^n$ terimi öbüründen çok büyüktür, bu yüzden $a_n$, $3^n$ gibi büyür.
:::

Katsayısı sıfır olmadıkça, mutlak değeri en büyük olan kök bir çözümün ne kadar hızlı büyüdüğünü belirler. Negatif bir kök, kendi teriminin işaretinin sırayla değişmesine yol açar.

## Karmaşık kökler

Katsayılar gerçek olsa bile karakteristik polinomun kökleri karmaşık sayılar olabilir. Teorem ve ispatı yine geçerlidir, çünkü ispat yalnızca aritmetik kurallarını kullanır ve karmaşık sayılar bu kurallara uyar. Başlangıç değerleri gerçek olan bir indirgeme bağıntısının çözümü, formül karmaşık sayılar kullansa bile gerçektir.

::: example ex:rec-complex-roots (Periyodu 6 olan bir kural)
$a_0 = 0$ ve $a_1 = 1$ olmak üzere $a_n = a_{n-1} - a_{n-2}$ olsun. Terimler şunlardır:
$$ 0, 1, 1, 0, -1, -1, 0, 1, 1, 0, \dots , $$
ve altı adımda bir tekrar ederler: $a_{n+3} = a_{n+2} - a_{n+1} = -a_n$, dolayısıyla $a_{n+6} = a_n$ olur. $x^2 - x + 1$ karakteristik polinomunun kökleri $\omega = \frac{1 + i\sqrt{3}}{2}$ ve $\bar\omega = \frac{1 - i\sqrt{3}}{2}$ olur. Başlangıç değerleri $b_1 + b_2 = 0$ ve $b_1 \omega + b_2 \bar\omega = 1$ verir, bu yüzden $b_1 = 1/(\omega - \bar\omega) = 1/(i\sqrt{3})$ ve $b_2 = -b_1$ olur. Böylece şu bulunur:
$$ a_n = \frac{\omega^n - \bar\omega^n}{i \sqrt{3}} . $$
Kökler birim çember üzerindedir ve $\omega^3 = -1$, dolayısıyla $\omega^6 = 1$ olur; periyodu açıklayan budur.
:::

Üç kuralın köklerini @fig:rec-roots içindeki resim gösterir. Fibonacci kuralının kökleri gerçek ve farklıdır; onları Kısım 5'te inceliyoruz. Ortadaki kuralın iki katlı bir kökü vardır ve @thm:distinct-roots-solution ona uygulanmaz. Bu durumu bir sonraki kısım ele alır.

::: figure fig:rec-roots {fig=d1-characteristic-roots width=0.9}
Üç karakteristik polinomun kökleri, düzlemin noktaları olarak. Solda: Kısım 5'teki gibi, Fibonacci kuralı için $\phi$ ve $\psi$. Ortada: $x^2 - 4x + 4$ polinomunun halkayla çizilen çift katlı kökü 2. Sağda: @ex:rec-complex-roots örneğindeki kural için $x^2 - x + 1$ polinomunun birim çember üzerindeki $\omega$ ve $\bar\omega$ kökleri.
:::

::: check chk:rec-distinct
1. $a_n = 7a_{n-1} - 12a_{n-2}$ bağıntısının karakteristik polinomunu ve köklerini yazın.
2. Bu indirgeme bağıntısını $a_0 = 2$ ve $a_1 = 7$ ile çözün.
3. Hangi $r^n$ geometrik dizileri $a_n = 4a_{n-2}$ bağıntısını çözer?
:::
