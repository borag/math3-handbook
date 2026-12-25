---
title: 10^15'ten yola çıkıp küçük bir tabloya
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/07-dbak-reduction.md
source_hash: "894d1dd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F_{10} = 55$ Fibonacci sayısının rakamları eşittir. Bu özelliği taşıyan daha büyük bir Fibonacci sayısı var mıdır? Matveev teoremi geriye $n < 10^{15}$ aralığını bırakacak. Bu, doğrudan bir arama için çok fazladır, ama bir sürekli kesirle yapılan tek bir hesap onun yerine $n \leq 82$ koyar.

$x$'in en yakın tam sayıya uzaklığını $\lVert x\rVert$ ile gösterelim.

::: lemma lem:dbak-reduction (İndirgeme) {lean="none: not in the pinned Mathlib"}
$\tau$, $\nu$, $A$, $B$, $M$ gerçek sayılar ve $A > 0$, $B > 1$ ve $M \geq 1$ olsun. $q \geq 1$ şu koşulu sağlayan bir tam sayı olsun:
$$ \varepsilon = \lVert\nu q\rVert - M\lVert\tau q\rVert > 0 . $$ {#eq:dbak-epsilon}
O zaman şu koşulları sağlayan $m$ ve $n$ tam sayıları yoktur:
$$ \lvert n\tau - m + \nu\rvert < AB^{-n} \qquad\text{ve}\qquad \max\Bigl(0, \frac{\log(Aq/\varepsilon)}{\log B}\Bigr) \leq n \leq M . $$ {#eq:dbak-reduction}
:::

::: proof
$0 \leq n \leq M$ olsun ve $\lvert n\tau - m + \nu\rvert < AB^{-n}$ olduğunu varsayalım. $p$, $\lvert\tau q - p\rvert = \lVert\tau q\rVert$ koşulunu sağlayan bir tam sayı olsun. O zaman şu eşitlik geçerlidir:
$$ q(n\tau - m + \nu) = n(\tau q - p) + \nu q + (np - mq) . $$
Son parantez bir tam sayıdır, bu yüzden $\lvert\nu q + np - mq\rvert \geq \lVert\nu q\rVert$. Dolayısıyla şunu elde ederiz:
$$ qAB^{-n} > \lVert\nu q\rVert - n\lVert\tau q\rVert \geq \lVert\nu q\rVert - M\lVert\tau q\rVert = \varepsilon . $$
Demek ki $B^n < Aq/\varepsilon$ ve $n < \log(Aq/\varepsilon)/\log B$.
:::

Bu adıma **Baker-Davenport indirgemesi** (Baker-Davenport reduction) denir. Baker ve Davenport onu 1969'da buldu [@bakerdavenport1969], $\varepsilon$ içeren biçimi ise Dujella ve Pethő'ye aittir [@dujellapetho1998]. $q$'yu nasıl buluruz? $\tau$'nun bir yakınsayanının $q > 6M$ koşulunu sağlayan paydasını alın. O zaman $\lVert\tau q\rVert < \frac1q$ olur (@thm:cfr-error), dolayısıyla $M\lVert\tau q\rVert < \frac16$. $\lVert\nu q\rVert \geq \frac16$ ise lemma uygulanır. $\varepsilon \leq 0$ ise bir sonraki yakınsayanı deneriz. $n$ için yeni sınır yaklaşık $\log M/\log B$ kadardır: bir adım, sınırın logaritmasını alır. Küçük bir durum @fig:dbak-reduction içindedir.

::: figure fig:dbak-reduction {fig=t8-dbak-reduction width=0.85}
@ex:dbak-fibonacci içindeki sayılar için $c = 3$ ile, ama $M = 100$ ve $q = 445$ alınarak lemma. Noktalar, $q(n\tau + \nu)$ sayılarının en yakın tam sayıya uzaklıklarıdır. Bunlar, $\lVert\nu q\rVert$ düzeyinin çevresindeki, yarı genişliği $M\lVert\tau q\rVert$ olan şeridin içindedir. Bir çözüm için $qAB^{-n}$ eğrisinin altında bir nokta gerekir. $n = 19$'dan itibaren eğri şeridin altındadır.
:::

$a, b$ küçük tam sayılar olmak üzere $\nu = a + b\tau$ ise lemma hiçbir zaman uygulanamaz (@exr:dbak-reduction-fails). $\nu = 0$ için cevabı $\tau$'nun kısmi bölümleri verir. Bu kısmın programı, uç noktaları kesin tam sayılar olan aralıklarla çalışır, bu yüzden her eşitsizlik ispatlanmış olur.

## Rakamları eşit Fibonacci sayıları

::: example ex:dbak-fibonacci (55 en büyüğüdür)
@thm:dbak-matveev (ispatsız ifade edildi) ve @lem:dbak-reduction gereğince, ondalık rakamları eşit olan Fibonacci sayıları yalnızca $0, 1, 2, 3, 5, 8$ ve $55$'tir. @fig:dbak-pipeline içindeki dört adımı kullanırız.

*Doğrusal form.* $1 \leq c \leq 9$ bir rakam ve $n \geq 13$ olmak üzere $F_n = c\,\frac{10^m - 1}9$ olsun. $\psi = -1/\varphi$ olmak üzere $\sqrt5F_n = \varphi^n - \psi^n$ eşitliği vardır. Şöyle tanımlayalım:
$$ \Gamma = \varphi^n10^{-m}\frac{9}{c\sqrt5} - 1 = 10^{-m}\Bigl(\frac{9\psi^n}{c\sqrt5} - 1\Bigr) . $$ {#eq:dbak-fibonacci}
$\frac9{\sqrt5}\varphi^{-13} < 0.01$ olduğundan parantez negatiftir, bu yüzden $\Gamma \neq 0$ ve $\lvert\Gamma\rvert < 1.01 \cdot 10^{-m}$. $F_n < 10^m$ eşitsizliğinden $\varphi^n < \sqrt5 \cdot 10^m + 1$ ve böylece $\lvert\Gamma\rvert < 2.3\,\varphi^{-n}$ elde ederiz.

*İlk sınır.* $K = \mathbb{Q}(\sqrt5)$, $d = 2$ ve $\varphi$, $10$ ve $\frac9{c\sqrt5}$ sayılarını $n$, $-m$ ve $1$ üsleriyle alalım. $10^{m-1} \leq F_n < \varphi^n$ olduğundan $m \leq n$ olur ve $B = n$ alınabilir. İlk iki yükseklik $A_1 = \log\varphi$ ve $A_2 = 2\log10$ verir. Üçüncü sayının karesi $\frac{81}{5c^2}$'dir, bu yüzden @eq:dbak-height-rational gereğince $2h$, en sade biçimde yazılan bu $\frac uw$ kesri için $\log\max(u, w)$ değeridir. En büyük değer $\log320$'dir ve $c = 8$ için alınır. @prop:dbak-height-rules, madde 3 gereğince $\lvert\log\alpha\rvert \leq d\,h(\alpha)$ olur, bu yüzden $A_3 = \log320$ alınabilir. @thm:dbak-matveev şunu verir:
$$ n\log\varphi - \log2.3 < -\log\lvert\Gamma\rvert < 1.24 \cdot 10^{13}(1 + \log n) . $$
Bu, $n \geq 10^{15}$ için yanlıştır. Demek ki $n < 10^{15}$.

*İndirgeme.* $\tau = \frac{\log\varphi}{\log10} = 0.208987\ldots$ ve $\nu = \log\frac9{c\sqrt5}/\log10$ olsun. $\lvert\Gamma\rvert < 0.005$ olduğundan $\Lambda = \log(1 + \Gamma)$ sayısı $\lvert\Lambda\rvert < 2.4\,\varphi^{-n}$ eşitsizliğini sağlar ve $\log10$ ile böldükten sonra şunu buluruz:
$$ \lvert n\tau - m + \nu\rvert < 2\varphi^{-n} . $$
@lem:dbak-reduction sonucunu $M = 10^{15}$, $A = 2$ ve $B = \varphi$ ile kullanırız. $\tau = [0; 4, 1, 3, 1, 1, 1, 6, 4, 2, \dots]$ sayısının paydası $6M$'den büyük olan ilk yakınsayanı için $q = 9146274886090674$'tür. Dokuz rakam için $\varepsilon$, $0.120$ ($c = 7$) ile $0.485$ arasındadır. Demek ki dokuz durumun hepsinde $n \leq 82$.

*Tablo.* Program $F_{13}, \dots, F_{82}$ sayılarını hesaplar. Hiçbirinin rakamları eşit değildir. $F_0, \dots, F_{12}$ arasında $0, 1, 1, 2, 3, 5, 8$ ve $55$ vardır.
:::

::: figure fig:dbak-pipeline {fig=t8-dbak-pipeline width=0.95}
Fibonacci sayıları için dört adım. Yalnızca ilk sınır, bu kitabın ispatsız ifade ettiği bir teoremi kullanır.
:::

Luca bunu 2000 yılında denkliklerle, elemanter bir yoldan ispatladı [@luca2000]. Logaritmalı yol daha geneldir ve @exr:dbak-alternating onu yeniden kullanır.

## Baker ve Davenport'un denklemleri

::: example ex:dbak-davenport (Bir bilinmeyeni ortak olan iki denklem)
@thm:dbak-matveev (ispatsız ifade edildi) ve @lem:dbak-reduction gereğince, $3x^2 - 2 = y^2$ ve $8x^2 - 7 = z^2$ denklemlerinin $y$ ve $z$ tam sayı çözümlerinin bulunduğu pozitif $x$ tam sayıları yalnızca $x = 1$ ve $x = 11$'dir.

*İki dizi.* $x, y, z > 0$ olsun. O zaman $w = y + x\sqrt3$ sayısı $w(y - x\sqrt3) = -2$ eşitliğini sağlar. $w$'yi, normu $1$ olan $2 + \sqrt3$ sayısının bir kuvvetiyle, $(\sqrt3 - 1, \sqrt3 + 1]$ aralığına girecek şekilde çarpalım. Uç noktaların oranı $2 + \sqrt3$'tür, bu yüzden bu mümkündür. Yeni $x$, $\frac{1}{2\sqrt3}(w + \frac2w)$ olur. $w$'nin bu dışbükey fonksiyonu her iki uç noktada $1$'dir ve pozitiftir, bu yüzden $x = 1$ ve $w = \sqrt3 + 1$. Dolayısıyla baştaki $w$, $(1 + \sqrt3)(2 + \sqrt3)^m$ sayısıdır ve $w \geq 1 + \sqrt3$ olduğu için $m \geq 0$'dır. Aynı şekilde $z + x\sqrt8$ sayısı, $3 + \sqrt8$'in bir kuvvetiyle $[\sqrt8 - 1, 5 + 2\sqrt8)$ aralığına taşınabilir. Orada $x < 2$ olur ve böylece $k \geq 0$ olmak üzere $z + x\sqrt8 = (\pm1 + \sqrt8)(3 + \sqrt8)^k$ elde edilir.

*Doğrusal form.* $P = \frac1{\sqrt3}(y + x\sqrt3)$ ve $Q = \frac1{\sqrt8}(z + x\sqrt8)$ olsun. Her iki denklem de $2x$'i verir, şöyle ki:
$$ P + \frac{2}{3P} = 2x = Q + \frac{7}{8Q} . $$ {#eq:dbak-two-sequences}
$t + \frac2{3t}$ fonksiyonu $t \geq 1$ için artandır ve $P > 1$'dir. $P \leq Q$ ise sol taraf en çok $Q + \frac2{3Q}$ olur ve bu fazla küçüktür. Demek ki $P > Q$ ve $P - Q < \frac7{8Q}$. $m \geq 1$ olsun. O zaman $x \geq 3$ olur ve $Q > 0.96P$ sonucu çıkar. $\Lambda = \log\frac PQ$ için şunu elde ederiz:
$$ 0 < \Lambda < \frac PQ - 1 < \frac{7}{8Q^2} < 0.385\,(2 + \sqrt3)^{-2m} . $$
Burada $\Lambda = m\log(2 + \sqrt3) - k\log(3 + \sqrt8) + \log\alpha_3$ ve $\alpha_3 = \frac{(1 + \sqrt3)\sqrt8}{\sqrt3(\sqrt8 \pm 1)}$'dir; ayrıca $k \leq m$'dir, çünkü $Q < P$.

*İlk sınır.* Bütün sayılar $\mathbb{Q}(\sqrt2, \sqrt3)$ içindedir, bu yüzden $d = 4$. İki tersinir elemanın yükseklikleri $A_1 = 2\log(2 + \sqrt3)$ ve $A_2 = 2\log(3 + \sqrt8)$ verir. $1 + \frac1{\sqrt3}$ ve $1 \pm \frac1{\sqrt8}$ sayılarının polinomları $3x^2 - 6x + 2$ ve $8x^2 - 16x + 7$, bunların Mahler ölçüleri de $3 + \sqrt3$ ve $8 + \sqrt8$'dir, bu yüzden $A_3 = 2\log(3 + \sqrt3) + 2\log(8 + \sqrt8)$ alınabilir. @thm:dbak-matveev, $\Gamma = \frac PQ - 1$ için $2m\log(2 + \sqrt3) < 4 \cdot 10^{14}(1 + \log m)$ ve böylece $m < 10^{16}$ verir.

*İndirgeme.* $\log(3 + \sqrt8)$ ile bölelim ve $A = 0.22$ ve $B = (2 + \sqrt3)^2$ alalım. $q = 94729525691142289$ ile lemma, $+$ işareti için $m \leq 14$ ve $-$ işareti için $m \leq 15$ verir. $M$ olarak bu sınırların alındığı, $q = 87$ ve $q = 518$ ile yapılan ikinci bir adım $m \leq 1$ ve $m \leq 2$ verir.

*Tablo.* $m = 0, 1, 2$ için $x = 1, 3, 11$ olur ve $8x^2 - 7$ değerleri $1$, $65$ ve $961 = 31^2$'dir.
:::

$1, 3, 8, 120$ sayılarından herhangi ikisinin çarpımının $1$ fazlası bir karedir. $N > 0$ sayısı $120$'nin yerini alabiliyorsa $N + 1 = x^2$ olur ve $3x^2 - 2$ ile $8x^2 - 7$ karedir. Demek ki $x = 11$ ve $N = 120$ [@bakerdavenport1969].

::: check chk:dbak-reduction
1. $\varepsilon = 0.1$, $q = 1000$, $A = 2$ ve $B = 10$ olsun. Hangi $n \leq M$ değerleri kalır?
2. $M\lVert\tau q\rVert$ neden küçük olmalıdır ve bunu yakınsayanların hangi özelliği sağlar?
3. @ex:dbak-fibonacci içinde $n \geq 13$ koşulunu nerede kullanırız?
:::
