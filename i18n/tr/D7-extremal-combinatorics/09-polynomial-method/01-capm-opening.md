---
title: Yirmi kart
source: content/D7-extremal-combinatorics/09-polynomial-method/01-capm-opening.md
source_hash: "3046abe0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kartlar, noktalar ve doğrular

Her özelliğin üç değerine $0$, $1$ ve $2$ adını veriyoruz. O zaman bir kart, $\mathbb{F}_3^4$ uzayının bir $x = (x_1, x_2, x_3, x_4)$ noktasıdır. $\mathbb{F}_3$'ün üç elemanını alalım. Hepsi eşit ya da hepsi farklı ise toplamları 0'dır, çünkü $3a = 0$ ve $0 + 1 + 2 = 0$. Diğer bütün durumlarda ikisi eşit, üçüncüsü farklıdır: $a, a, b$. Bu durumda $2a + b = b - a$ toplamı 0 değildir. Demek ki üç farklı kart ancak ve ancak toplamları sıfır vektörü ise bir doğru oluşturur.

Bu, geometrideki anlamıyla da bir doğrudur. $\mathbb{F}_3^n$'nin iki farklı $x$ ve $y$ noktasından geçen doğru, $t \in \mathbb{F}_3$ olmak üzere $x + t(y - x)$ noktalarının kümesidir. Bu doğrunun $t = 0, 1, 2$ için üç noktası vardır. Üçüncü nokta $2y - x = -x - y$ noktasıdır ve üç noktanın toplamı 0'dır. Demek ki herhangi iki farklı $x$ ve $y$ noktası tek bir doğru üzerindedir ve bu doğrunun üçüncü noktası $-x - y$'dir. Bu üç nokta aynı zamanda $d \ne 0$ olan bir $x$, $x + d$, $x + 2d$ aritmetik dizisidir.

::: definition def:capm-cap-set (Cap kümesi)
$n \ge 1$ olsun. $\mathbb{F}_3^n$'nin hiçbir doğru içermeyen bir $A$ alt kümesine **cap kümesi** (cap set) denir. Başka bir deyişle, $x + y + z = 0$ olan üç farklı $x, y, z \in A$ noktası yoktur. $\mathbb{F}_3^n$ içindeki bir cap kümesinin en büyük nokta sayısını $c(n)$ ile gösteririz.
:::

Ayrıca $A$ *bir cap'tir* de deriz. Tanımın her zaman kullandığımız başka bir biçimi vardır:
$$ A \text{ bir cap'tir} \iff \text{her } x, y, z \in A \text{ için, eğer } x + y + z = 0 \text{ ise } x = y = z . $$ {#eq:capm-all-equal}
$A$'nın bir cap ve $x + y + z = 0$ olduğunu varsayalım. O zaman üç noktadan ikisi eşittir, diyelim ki $x = y$. Buradan $z = -2x = x$ olur, çünkü $\mathbb{F}_3$ içinde $-2 = 1$'dir. Böylece üçü de eşittir. Öbür yön açıktır.

Bir $x \mapsto x + v$ ötelemesi ve tersinir bir doğrusal dönüşüm doğruları doğrulara gönderir, bu yüzden cap'leri cap'lere gönderir.

Bir doğru üzerinde iki nokta bir cap'tir, üç nokta değildir. Demek ki $c(1) = 2$.

::: example ex:capm-plane (Düzlem)
$\mathbb{F}_3^2$ içinde $(0,0)$, $(1,0)$, $(0,1)$, $(1,1)$ dört noktası bir cap'tir. Birinci koordinatta yalnızca 0 ve 1 değerleri görülür. Noktaların üçü bir doğru oluşturuyorsa birinci koordinatlarının hepsi eşit ya da hepsi farklıdır, dolayısıyla burada hepsi eşittir. Aynısı ikinci koordinatlar için de geçerlidir. Demek ki üç nokta eşittir ve bir doğru değildir.

Beş nokta her zaman bir doğru içerir. Düzlemin 9 noktası vardır ve her birinde 3 paralel doğru bulunan 4 yönü vardır. 5 noktalı bir cap'te her doğru en çok 2 nokta içerir, bu yüzden bir yönün üç paralel doğrusunda 2, 2 ve 1 nokta vardır. Demek ki her yön, cap'in tam olarak iki nokta ikilisini birleştirir. Dört yön birlikte $4 \cdot 2 = 8$ ikiliyi birleştirir. Ama 5 noktanın $\binom 52 = 10$ ikilisi vardır ve her ikili bir doğru üzerindedir. Demek ki $c(2) = 4$.
:::

İlk argüman her boyutta işe yarar. Bütün koordinatları $\{0, 1\}$ içinde olan $2^n$ nokta bir cap'tir, dolayısıyla $c(n) \ge 2^n$. Boyut 3'te bu, 8 nokta verir, ama 9 nokta mümkündür (@exr:capm-bowl) ve @prop:capm-small-caps, 10 noktanın mümkün olmadığını gösterir. Boyut 4'te 16 elde ederiz, @fig:capm-opening içinde ise 20 nokta vardır.

::: proposition prop:capm-twenty (Doğru içermeyen yirmi nokta)
$x \ne 0$ ve $x_1^2 + x_2^2 + x_3^2 = x_4^2$ olan bütün $x \in \mathbb{F}_3^4$ noktalarının $Q$ kümesi 20 noktalı bir cap'tir.
:::

::: proof
*Sayım.* $\mathbb{F}_3$ içinde bir kare 0 ya da 1'dir ve yalnızca $x_i = 0$ için 0'dır. Demek ki $x_1^2 + x_2^2 + x_3^2$, ilk üç koordinat arasında sıfırdan farklı olanların sayısının 3 modülüne göre değeridir. $x_4 = 0$ ise bu sayı 3 olmalıdır, çünkü $x \ne 0$. Bu, $2^3 = 8$ nokta verir. $x_4 = \pm 1$ ise bu sayı 1 olmalıdır. Bu, $2 \cdot 3 \cdot 2 = 12$ nokta verir. Toplam 20'dir.

*Doğru yok.* $q(x) = x_1^2 + x_2^2 + x_3^2 - x_4^2$ ve $b(x, y) = x_1 y_1 + x_2 y_2 + x_3 y_3 - x_4 y_4$ olsun. O zaman $q(x + y) = q(x) + 2 b(x, y) + q(y)$. $x, y, z \in Q$ noktalarının farklı ve $x + y + z = 0$ olduğunu varsayalım. O zaman $0 = q(-z) = q(x + y) = 2 b(x, y)$, dolayısıyla $b(x, y) = 0$. Buradan bütün $s, t \in \mathbb{F}_3$ için $q(sx + ty) = s^2 q(x) + 2st \, b(x, y) + t^2 q(y) = 0$ olur. $x$ ve $y$ vektörleri doğrusal bağımsızdır: her ikisi de sıfırdan farklıdır, $y \ne x$'tir ve $y = -x$ olsaydı $z = 0$ olurdu. Demek ki $q$, bu vektörlerin gerdiği $P$ düzlemi üzerinde 0'dır.

İki boyut ve bir denklem, $P$ içinde $u_4 = 0$ olan bir $u \ne 0$ vektörü bırakır. $q(u) = 0$ olduğundan, yukarıdaki sayım $u_1$, $u_2$ ve $u_3$'ün hepsinin sıfırdan farklı olduğunu gösterir. $u$'nun katı olmayan bir $v \in P$ seçelim. $v_4 = 0$ ise $v_1, v_2, v_3$ de sıfırdan farklıdır. $v$ yerine $-v$ alabiliriz, bu yüzden $v_1 = u_1$ olsun. O zaman $u - v$, $P$'nin dördüncü koordinatı 0 ve birinci koordinatı 0 olan sıfırdan farklı bir vektörüdür; bu bir çelişkidir. $v_4 \ne 0$ ise $v_1, v_2, v_3$'ten yalnız biri sıfırdan farklıdır, diyelim ki $v_i$, ve $b(u, v) = u_i v_i \ne 0$ olur. Ama o zaman $u + v \in P$ olduğu hâlde $q(u + v) = 2 b(u, v) \ne 0$ olur; bu yine bir çelişkidir.
:::

B. Davis ve D. Maclagan bu kartlarla oynanan oyunun tarihini anlatır ve 20'nin maksimum olduğunun kısa bir ispatını verir [@davismaclagan2003]. @exr:capm-dimension-four bu ispatın bir biçimini adım adım işler. Demek ki $c(4) = 20$.

## Soru

::: remark rem:capm-rate (Hız)
$c(n)$ ne kadar hızlı büyür? $2^n \le c(n) \le 3^n$ olduğunu biliyoruz, dolayısıyla $2 \le c(n)^{1/n} \le 3$. $c(n)^{1/n}$ sayısına $n$ boyutundaki [hız]{.idx} deriz. @sec:capm-constructions kısmında, $n \to \infty$ için hızların bir limiti olduğunu ve hiçbir hızın bu limitten büyük olmadığını göreceğiz. Cap kümesi problemi bu limiti sorar. Özellikle, bu limit 3'ten küçük müdür?
:::

Son sorunun cevabı evettir. Limit en çok 2.7552'dir (@thm:capm-ellenberg-gijswijt). İspat birkaç sayfa ve yalnızca doğrusal cebir gerektirir. İspat tek terimlileri sayar ve onu bir yöntemin ikinci adımı olarak görmek en iyisidir. İlk adım, bir polinomun sıfırları üzerine bir teoremdir ve onunla başlıyoruz. @sec:capm-nullstellensatz bu teoremi ispatlar ve @sec:capm-regular-subgraph onu çizgelere uygular. @sec:capm-slice-rank kısmından @sec:capm-sunflowers kısmının sonuna kadar tek terimliler sayılır. @sec:capm-constructions ve @sec:capm-limits alt sınırlar ve yöntemin sınırları hakkındadır, programlar ise @sec:capm-computing kısmındadır.

::: check chk:capm-opening
1. $(0, 1, 2, 2)$ ve $(1, 1, 0, 2)$ kartlarıyla bir doğruyu hangi kart tamamlar?
2. $\mathbb{F}_3^n$'nin kaç doğrusu vardır? Bu sayıyı $n = 4$ için verin.
3. @fig:capm-opening içinde, ortadaki karede iki büyük nokta seçin. Bu noktaların doğrusunun üçüncü noktası nerededir?
:::
