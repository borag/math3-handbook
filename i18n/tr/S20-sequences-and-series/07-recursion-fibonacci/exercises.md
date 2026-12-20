---
title: Alıştırmalar
source: content/S20-sequences-and-series/07-recursion-fibonacci/exercises.md
source_hash: "fc45b89d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rcs-first-terms {level=1}
Her dizinin ilk beş terimini yazın. (a) $a_1 = 3$ ve $a_{n+1} = 2a_n - 1$. (b) $a_1 = 1$ ve $a_{n+1} = a_n + 2n$. (c) $a_1 = 1$ ve $a_{n+1} = \frac{1}{1 + a_n}$. (c) şıkkındaki kesirlerde ne görüyorsunuz?
:::

::: exercise exr:rcs-to-rule {level=1}
Her dizi için bir indirgeme bağıntısı ve bir açık formül verin. (a) 5, 8, 11, 14 ve bunun devamı. (b) 3, 6, 12, 24 ve bunun devamı. (c) 1, 4, 9, 16 ve bunun devamı; kuralda yalnızca toplama kullanın.
:::

::: exercise exr:rcs-fib-table {level=1}
@sec:rcs-rabbits kısmındaki tabloyu $F_{25}$'e kadar sürdürün. Sonra @prop:rcs-sum önermesini kullanarak $F_1 + F_2 + \dots + F_{20}$ toplamını bulun.
:::

::: exercise exr:rcs-backwards {level=1}
$F_{n+2} = F_{n+1} + F_n$ kuralını geriye doğru kullanarak $F_0, F_{-1}, F_{-2}, \dots, F_{-6}$ değerlerini hesaplayın. $F_{-n}$ ile $F_n$ değerlerini karşılaştırın. Örüntü nedir?
:::

::: exercise exr:rcs-stairs-five {level=1}
5 basamağı 1 ve 2 basamaklık adımlarla çıkmanın bütün yollarını sıralayın. Bunların $F_6$ tane olduğunu kontrol edin ve @prop:rcs-stairs ispatındaki gibi yolları ilk adıma göre ayırın.
:::

::: exercise exr:rcs-pond-limit {level=1}
Bir depoda 100 litre su var. Her gün suyun %10'u sızıyor, sonra depoya 50 litre su akıyor. Yani $a_1 = 100$ ve $a_{n+1} = 0.9a_n + 50$. Sabit noktayı, açık formülü ve $a_{10}$ değerini bir ondalık basamağa kadar bulun.
:::

::: exercise exr:rcs-lucas {level=1}
Lucas sayılarında $L_1 = 1$, $L_2 = 3$ ve $L_{n+2} = L_{n+1} + L_n$ olur. $L_1$'den $L_{10}$'a kadar olan terimleri yazın. $n = 2$ ile $6$ arasında $L_n = F_{n-1} + F_{n+1}$ olduğunu kontrol edin.
:::

::: exercise exr:rcs-odd-sum {level=2}
$F_1 + F_3 + F_5 + \dots + F_{2n-1}$ toplamını $n = 1, 2, 3, 4$ için hesaplayın ve bir formül tahmin edin. Sonra bunu @thm:sig-telescope ile ispatlayın. $F_{2k-1} = F_{2k} - F_{2k-2}$ eşitliğini kullanın.
:::

::: exercise exr:rcs-even-sum {level=2}
$F_2 + F_4 + \dots + F_{2n} = F_{2n+1} - 1$ olduğunu ispatlayın. @prop:rcs-sum önermesini ve @exr:rcs-odd-sum alıştırmasının sonucunu ya da bir teleskopik toplamı kullanın.
:::

::: exercise exr:rcs-three {level=2}
$F_1, F_2, \dots, F_{16}$ sayılarının 3'e bölümünden kalanları yazın. Kalanların periyodu 8 olacak biçimde tekrar ettiğini gösterin. Ayrıca $F_n$'nin ancak ve ancak $n$, 4'e bölünüyorsa 3'e bölündüğünü gösterin.
:::

::: exercise exr:rcs-strings {level=2}
Uzunluğu $n$ olan bir dizgi, her biri 0 ya da 1 olan $n$ rakamın listesidir. Yan yana iki 1 bulunmayan, uzunluğu $n$ olan dizgilerin sayısını $n = 1, 2, 3, 4$ için bulun. İlk rakama bakın ve sayıların Fibonacci kuralına uyduğunu gösterin. Bu sayı hangi Fibonacci sayısıdır?
:::

::: exercise exr:rcs-three-steps {level=2}
Şimdi 1, 2 ya da 3 basamaklık adımlarla çıkabilirsiniz. $n$ basamağı çıkmanın yollarının sayısına $t_n$ deyin. $t_1$, $t_2$ ve $t_3$ değerlerini bulun, $t_{n+3}$ için bir kural verin ve $t_4$'ten $t_7$'ye kadar olan değerleri hesaplayın.
:::

::: exercise exr:rcs-dose {level=2}
Bir hasta her sabah 100 mg ilaç alıyor. Vücut bir günde içindeki ilacın %25'ini atıyor. $a_n$, $n$. günün dozundan hemen sonra vücuttaki ilaç kütlesi olsun; yani $a_1 = 100$. $a_{n+1}$ için kuralı, sabit noktayı ve açık formülü verin. $a_n$ değerinin 390 mg'ı aşması için kaç doz gerekir?
:::

::: exercise exr:rcs-golden-power {level=2}
$\phi^2 = \phi + 1$ eşitliğini kullanarak $\phi^3$, $\phi^4$ ve $\phi^5$ değerlerini, $a$ ve $b$ doğal sayı olmak üzere $a\phi + b$ biçiminde yazın. $\phi^n = F_n \phi + F_{n-1}$ ise $\phi^{n+1} = F_{n+1}\phi + F_n$ olduğunu gösterin. Bunu kullanarak $\phi^{10}$ değerini üç ondalık basamağa kadar hesaplayın.
:::

::: exercise exr:rcs-puzzle-two {level=2}
$13 \times 13$ boyutundaki bir kareyi @ex:rcs-puzzle örneğindeki gibi kesin; 3 ve 5 yerine 5 ve 8 uzunluklarını kullanın. Parçalar $8 \times 21$ boyutundaki bir dikdörtgeni dolduruyor gibi görünür. Alanları karşılaştırın ve farkı Cassini özdeşliğiyle açıklayın. Bir boşluk mu var, yoksa bir örtüşme mi?
:::

::: exercise exr:rcs-gap {level=3}
$d_n = F_{n+1} - \phi F_n$ olsun. $\phi + \psi = 1$ ve $\phi\psi = -1$ eşitliklerini kullanarak $d_{n+1} = \psi d_n$ olduğunu gösterin. Sonra her $n \ge 1$ için $d_n = \psi^n$ olduğunu gösterin.
:::

::: exercise exr:rcs-gcd {level=3}
Yan yana iki Fibonacci sayısı $F_n$ ile $F_{n+1}$ için 1'den büyük bir ortak bölen olmadığını gösterin.
:::

::: exercise exr:rcs-pell {level=3}
Uzunluğu $n$ olan bir şerit domino ve karelerle döşeniyor ve her kare kırmızı ya da mavi. Döşeme sayısına $p_n$ deyin. $p_1 = 2$, $p_2 = 5$ ve $p_{n+2} = 2p_{n+1} + p_n$ olduğunu gösterin. $p_3$'ten $p_6$'ya kadar olan değerleri hesaplayın. $\frac{p_{n+1}}{p_n}$ oranları hangi sayıya yaklaşır?
:::

## Konuşalım

1. İndirgeme bağıntısı ile açık formül aynı diziyi verebilir. Bağıntı ne zaman, formül ne zaman daha kolaydır? Bir hesap tablosunu ve bir hesap makinesini düşünün.
2. İnsanlar altın oranın çiçeklerde, deniz kabuklarında ve ünlü yapılarda bulunduğunu sık sık söyler. Böyle bir iddiayı bir cetvelle ve sayılarla nasıl test ederdiniz? Neyi kanıt sayardınız?
3. Fibonacci sayıları, Leonardo'dan çok önce Hindistan'da biliniyordu (notlara bakın). Sizce bu sayılar neden onun adını taşıyor?
