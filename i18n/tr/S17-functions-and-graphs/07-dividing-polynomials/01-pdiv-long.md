---
title: Yazılı bölme
source: content/S17-functions-and-graphs/07-dividing-polynomials/01-pdiv-long.md
source_hash: "41430318"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

2857'yi 13'e kâğıt ve kalemle bölmek için soldan başlarız. Önce 13, 28'in içine iki kez girer. 2 rakamını yazarız, 28'den $2 \cdot 13 = 26$ çıkarırız ve sıradaki rakamı indiririz: 25 elde ederiz. Sonra 13, 25'in içine bir kez girer ve $25 - 13 = 12$ olur. Sıradaki rakamla birlikte 127 elde ederiz. Son olarak 13, 127'nin içine dokuz kez girer ve $127 - 117 = 10$ olur. Böylece
$$ 2857 = 13 \cdot 219 + 10. $$
Her adım bölümün bir rakamını bulur, çarpar ve çıkarır. Bölmemiz gereken sayı her adımda küçülür ve 13'ten küçük olunca dururuz. Bu kısımda aynı işi polinomlarla yapacağız.

## İlk yazılı bölme

$p(x) = 2x^3 + 3x^2 - x + 5$ polinomunu $d(x) = x + 2$ polinomuna bölelim. Polinomlarda, ilk rakamların yerini baş terim alır.

1\. adım. $p$'nin baş terimini $d$'nin baş terimine bölün: $2x^3 \div x = 2x^2$. Bu, bölümün ilk terimidir. Onu bölenle çarpın, $2x^2(x + 2) = 2x^3 + 4x^2$, ve çarpımı çıkarın:
$$ \left(2x^3 + 3x^2 - x + 5\right) - \left(2x^3 + 4x^2\right) = -x^2 - x + 5. $$

2\. adım. Aynı işi $-x^2 - x + 5$ ile yapın. En yüksek dereceli terimini $x$'e bölünce $-x$ bulunur. Çarpım $-x(x + 2) = -x^2 - 2x$ olur ve
$$ \left(-x^2 - x + 5\right) - \left(-x^2 - 2x\right) = x + 5. $$

3\. adım. En yüksek dereceli terim $x$, $x$'e bölününce 1 olur. Çarpım $1 \cdot (x + 2) = x + 2$ olur ve $(x + 5) - (x + 2) = 3$.

3 sayısının derecesi 0'dır, yani $x + 2$'nin derecesi olan 1'den küçüktür, bu yüzden dururuz. Bölüm, üç yeni terimin toplamı olan $2x^2 - x + 1$'dir ve geriye 3 kalır:
$$ 2x^3 + 3x^2 - x + 5 = (x + 2)\left(2x^2 - x + 1\right) + 3. $$
Bunu çarpmayla kontrol ederiz: $(x + 2)\left(2x^2 - x + 1\right) = 2x^3 - x^2 + x + 4x^2 - 2x + 2 = 2x^3 + 3x^2 - x + 2$ ve $2 + 3 = 5$, $p$'nin sabit terimini verir.

Kâğıt üzerinde adımları, @fig:pdiv-opening içindeki gibi, her $x$ kuvveti için bir sütun olacak biçimde yazarız. Okulda bölen sağa, bölüm de bölenin altına yazılır; adımlar ve sonuç aynıdır. İşte aynı işlem, üstte bölüm olmadan. Başında eksi işareti olan her satır çıkardığımız bir çarpımdır ve çizginin altındaki her satır çıkarmanın sonucudur:
$$ \begin{array}{rrrrr} & 2x^3 & +\,3x^2 & -\,x & +\,5 \\ - & 2x^3 & +\,4x^2 & & \\ \hline & & -x^2 & -\,x & +\,5 \\ - & & -x^2 & -\,2x & \\ \hline & & & x & +\,5 \\ - & & & x & +\,2 \\ \hline & & & & 3 \end{array} $$

Her çizginin altındaki polinom, $p$'nin hâlâ bölmemiz gereken kısmıdır. Ona *ara kalan* diyoruz. @fig:pdiv-steps, her adımdan sonra ara kalanın katsayılarını gösteriyor. Her adımda en yüksek dereceli terim yok olur ve derece düşer.

::: figure fig:pdiv-steps {fig=s17-pdiv-steps width=1}
$2x^3 + 3x^2 - x + 5$ polinomunun $x + 2$ polinomuna bölünmesinde ara kalanın katsayıları; $x^3$, $x^2$, $x$ ve 1 kuvvetlerinin üzerinde çubuklar olarak gösterilmiştir. İşaretli çubuk baş katsayıdır. Her adım onu 0 yapar.
:::

## Yöntem

::: definition def:pdiv-long (Polinomlarda yazılı bölme)
$p$ ve $d$ polinom olsun ve $d \ne 0$ olsun. $p$'yi $d$'ye bölmek için kullanılan **polinomlarda yazılı bölme** şu yöntemdir. Bölüm $q = 0$ ve ara kalan $r = p$ ile başlayın. $r \ne 0$ ve $r$'nin derecesi $d$'nin derecesinden küçük olmadığı sürece şu üç adımı yapın:

1. $r$'nin baş terimini $d$'nin baş terimine bölün. Sonuca $m$ deyin.
2. $m$'yi bölüme ekleyin: $q$ yerine $q + m$ yazın.
3. Bölenin $m$ katını çıkarın: $r$ yerine $r - m\,d$ yazın.

Yöntem durduğunda $q$ bölmenin sonucu, $r$ ise artan kısımdır.
:::

1. adımda $r$ ve $d$'nin baş terimleri $ax^k$ ve $bx^n$ olsun. $k \ge n$ olduğundan $m = \frac{a}{b}x^{k - n}$ sonucu bir tek terimlidir.

::: example ex:pdiv-long-examples
(a) $x^3 - 1$ polinomunu $x - 1$ polinomuna bölün. Her kuvvetin sütunu olsun diye $x^3 - 1 = x^3 + 0x^2 + 0x - 1$ yazarız. Önce $x^3 \div x = x^2$ olur ve $\left(x^3 + 0x^2 + 0x - 1\right) - \left(x^3 - x^2\right) = x^2 + 0x - 1$. Sonra $x^2 \div x = x$ olur ve $\left(x^2 + 0x - 1\right) - \left(x^2 - x\right) = x - 1$. Son olarak $x \div x = 1$ olur ve $(x - 1) - (x - 1) = 0$. Böylece $x^3 - 1 = (x - 1)\left(x^2 + x + 1\right)$.

(b) $2x^3 - 3x^2 + 4$ polinomunu $x^2 + 1$ polinomuna bölün. Önce $2x^3 \div x^2 = 2x$ olur ve $\left(2x^3 - 3x^2 + 0x + 4\right) - \left(2x^3 + 2x\right) = -3x^2 - 2x + 4$. Sonra $-3x^2 \div x^2 = -3$ olur ve $\left(-3x^2 - 2x + 4\right) - \left(-3x^2 - 3\right) = -2x + 7$. $-2x + 7$'nin derecesi 1'dir, yani 2'den küçüktür, bu yüzden dururuz:
$$ 2x^3 - 3x^2 + 4 = \left(x^2 + 1\right)(2x - 3) + (7 - 2x). $$
Burada artan kısım bir sayı değildir. Derecesi 1 olan bir polinomdur.

(c) $x^2 + 1$ polinomunu $2x + 1$ polinomuna bölün. Önce $x^2 \div 2x = \frac{1}{2}x$ olur ve $\left(x^2 + 0x + 1\right) - \left(x^2 + \frac{1}{2}x\right) = -\frac{1}{2}x + 1$. Sonra $-\frac{1}{2}x \div 2x = -\frac{1}{4}$ olur ve $\left(-\frac{1}{2}x + 1\right) - \left(-\frac{1}{2}x - \frac{1}{4}\right) = \frac{5}{4}$. Böylece
$$ x^2 + 1 = (2x + 1)\left(\tfrac{1}{2}x - \tfrac{1}{4}\right) + \tfrac{5}{4}. $$
$x^2 + 1$ ve $2x + 1$ tam sayı katsayılı olduğu hâlde bölümün katsayıları kesirdir. Bunun ne zaman olamayacağını Kısım 2 gösterir.
:::

“Bölünen = bölen çarpı bir şey, artı bir şey” biçimindeki her doğru eşitlik, bir yazılı bölmenin sonu değildir.

::: example ex:pdiv-not-finished
$$ 2x^3 + 3x^2 - x + 5 = (x + 2) \cdot 2x^2 + \left(-x^2 - x + 5\right) $$
eşitliği her $x$ için doğrudur. Ama $2x^3 + 3x^2 - x + 5$ polinomunu $x + 2$ polinomuna yazılı bölmeyle bölmenin sonucu değildir. $-x^2 - x + 5$ kısmının derecesi 2'dir ve bu, $x + 2$'nin derecesi olan 1'den küçük değildir. Bu yüzden yöntem burada durmaz. Bu eşitlik, 1. adımdan sonraki durumdur.
:::

## Yöntem neden durur

Her adım bir eşitliği doğru tutar ve ara kalanın derecesini düşürür. Bu yüzden yöntem her zaman doğru biçimde bir cevapla durur.

::: proposition prop:pdiv-stops (Yazılı bölme durur)
$p$ ve $d$ polinom olsun ve $d \ne 0$ olsun. $p$'yi $d$'ye yazılı bölmeyle bölün.

1. Her adımdan önce ve sonra $p = d\,q + r$ olur.
2. Her adım $r$'yi 0 yapar ya da $r$'nin derecesini küçültür.
3. Yöntem durur. Sonunda $p = d\,q + r$ olur ve $r = 0$ ya da $r$'nin derecesi $d$'nin derecesinden küçüktür.
:::

::: proof
1. Başlangıçta $q = 0$ ve $r = p$ olduğundan $d\,q + r = 0 + p = p$. Şimdi bir adımdan önce $p = d\,q + r$ olduğunu varsayalım. Adım, $q$ yerine $q + m$, $r$ yerine $r - m\,d$ yazar. Adımdan sonra
$$ d\,(q + m) + (r - m\,d) = d\,q + d\,m + r - m\,d = d\,q + r = p. $$
Demek ki eşitlik adımdan sonra da doğrudur. Başlangıçta doğru olduğundan ve her adım onu doğru tuttuğundan, her adımdan sonra doğrudur.

2. Bir adımdan önce $r$'nin derecesi $k$, baş terimi $ax^k$ olsun. $d$'nin derecesi $n$, baş terimi $bx^n$ olsun. Burada $k \ge n$ ve $m = \frac{a}{b}x^{k - n}$ olur. @prop:poly-degree-product uyarınca $m\,d$ çarpımının derecesi $(k - n) + n = k$ ve baş terimi $\frac{a}{b} \cdot b\,x^k = ax^k$ olur. Yani $r$ ile $m\,d$'nin derecesi de baş terimi de aynıdır: derece $k$, baş terim $ax^k$. Öbür bütün terimlerinin derecesi $k$'den küçüktür. $r - m\,d$ farkında iki $ax^k$ terimi birbirini götürür. Bu yüzden $r - m\,d$'nin $k$ ya da daha yüksek dereceli terimi kalmaz. Fark 0'dır ya da derecesi $k$'den küçüktür.

3. Yöntem çalışırken $r$'nin derecesi, $n$'den küçük olmayan bir doğal sayıdır. 2. madde uyarınca her adım $r$'yi 0 yapar ya da bu dereceyi en az 1 düşürür. $p = 0$ ise ya da $p$'nin derecesi $n$'den küçükse hiç adım yapılmaz. Değilse en çok ($p$'nin derecesi) $- n + 1$ adımdan sonra $r = 0$ olur ya da $r$'nin derecesi $n$'den küçük olur ve yöntem durur. 1. madde uyarınca sonunda $p = d\,q + r$ olur.
:::

::: pitfall pit:pdiv-zero-terms
Bölmeden önce bölüneni, eksik her kuvvet için bir 0 koyarak yazın. $x^3 - 8$ için $x^3 + 0x^2 + 0x - 8$ yazın. Sıfırlar olmazsa $-8$ kolayca $x$ ya da $x^2$ sütununa kayar. İkinci tehlike işarettir. Çarpımın tamamını çıkarın: $\left(-x^2 - x + 5\right) - \left(-x^2 - 2x\right) = -x + 2x + 5 = x + 5$, $-3x + 5$ değil.
:::

::: check chk:pdiv-long
1. $x^2 + 7x + 10$ polinomunu $x + 5$ polinomuna bölün.
2. $x^3 + 2x^2 - x + 3$ polinomunu $x - 1$ polinomuna bölün. Sonucunuzu çarparak kontrol edin.
3. $x^3 - 8$ polinomunu $x - 2$ polinomuna bölmeden önce neden $x^3 + 0x^2 + 0x - 8$ yazarız?
4. Bir öğrenci $x^3 + 2x^2 = (x + 1) \cdot x^2 + x^2$ yazıyor ve yazılı bölmenin bittiğini söylüyor. Bitti mi?
:::
