---
title: "Eisenstein lemması"
source: content/T1-elementary-number-theory/04-reciprocity/02-rcp-eisenstein.md
source_hash: "1693d93f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss lemması $\left(\frac{a}{p}\right)$ değerini $(-1)^{\mu}$ olarak hesaplar. Burada $\mu$, $p/2$'den büyük kalanların sayısıdır. Tek sayı olan $a$ için Eisenstein, $\mu$ sayısının yerine tam değerlerin bir toplamını koydu. Bu toplamı bir resimde görmek daha kolaydır.

::: theorem thm:rcp-eisenstein (Eisenstein lemması)
$p$ tek sayı olan bir asal, $a$ da $p \nmid a$ koşulunu sağlayan bir tek sayı olsun ve $h = (p - 1)/2$ olsun. O zaman şu eşitlik sağlanır:
$$
\left(\frac{a}{p}\right) = (-1)^{T}, \qquad T = \sum_{k=1}^{h} \left\lfloor \frac{ka}{p} \right\rfloor.
$$
:::

::: lean thm:rcp-eisenstein
:::

Bu formüle **Eisenstein lemması** (Eisenstein's lemma) denir. Burada $\lfloor x \rfloor$, $x$'in tam değeridir, yani $\leq x$ olan en büyük tam sayıdır.

::: proof
Bölme yapalım: $0 < r_k < p$ olmak üzere $ka = p \lfloor ka/p \rfloor + r_k$. @thm:qres-gauss-lemma ispatındaki gibi, $r_k < p/2$ iken $s_k = r_k$, $r_k > p/2$ iken $s_k = p - r_k$ olsun. İkinci durum $\mu$ kez olur. $s_k$ sayıları, bir sırayla, $1, \dots, h$ sayılarıdır, bu yüzden $\sum_k s_k = \sum_k k$ olur. $R$, $p/2$'den büyük $r_k$ sayılarının toplamı olsun. O zaman şu eşitlik sağlanır:
$$
\sum_{k=1}^{h} k = \sum_{k=1}^{h} s_k = \sum_{k=1}^{h} r_k - 2R + \mu p.
$$
Bölmeleri toplamak $a \sum k = pT + \sum r_k$ eşitliğini verir. İki eşitliği birbirinden çıkaralım:
$$
(a - 1) \sum_{k=1}^{h} k = pT - \mu p + 2R.
$$
$a$ tek sayı olduğu için sol taraf çift sayıdır. Öyleyse $p$ tek sayı olduğundan 2 modülünde $0 \equiv T - \mu$ olur. Böylece $(-1)^{\mu} = (-1)^{T}$ ve Gauss lemması iddiayı verir.
:::

$T$ toplamının bir resmi vardır. $\lfloor ka/p \rfloor$ sayısı, $1 \leq y \leq ka/p$ olan $y$ tam sayılarını sayar. Bunlar, $x = k$ düşey doğrusundaki, $y \geq 1$ olan ve $y = ax/p$ doğrusu üzerinde ya da bu doğrunun altında kalan $(k, y)$ kafes noktalarıdır. Yani $T$, bu doğrunun altında kalan ve $1 \leq x \leq h$, $y \geq 1$ olan kafes noktalarının sayısıdır. @fig:rcp-eisenstein içindeki resim, bunları $p = 11$ ve $a = 7$ için gösterir.

::: figure fig:rcp-eisenstein {fig=t1-rcp-eisenstein width=0.6}
$p = 11$ ve $a = 7$ için Eisenstein lemması. $x = k$ düşey doğrusunda, $y = 7x/11$ doğrusunun altındaki noktalardan oluşan sütunda $\lfloor 7k/11 \rfloor$ nokta vardır: $k = 1, \dots, 5$ için 0, 1, 1, 2 ve 3. Böylece $T = 7$ ve $\left(\frac{7}{11}\right) = -1$ olur.
:::

::: example ex:rcp-eisenstein-13
$p = 13$ ve $a = 5$ için, $k = 1, \dots, 6$ olmak üzere $\lfloor 5k/13 \rfloor$ tam değerleri $0, 0, 1, 1, 1, 2$ olur. Böylece $T = 5$ ve $\left(\frac{5}{13}\right) = -1$ olur. Bu, $\mu = 3$ olan @fig:qres-gauss-lemma ile uyumludur: sayılar farklı olsa da $T$ ile $\mu$'nün paritesi aynıdır.
:::

Lemma için $a$ tek sayı olmalıdır. $a = 2$ için, $2k < p$ olduğundan bütün $\lfloor 2k/p \rfloor$ tam değerleri 0 olur, ama 2'nin karesel kalan olmadığı asallar vardır. $\left(\frac{2}{p}\right)$ değeri, Bölüm 3'te Gauss lemmasından gelmişti.

::: check chk:rcp-eisenstein
1. $\left(\frac{3}{11}\right)$ değerini Eisenstein lemmasıyla hesaplayın.
2. $\left(\frac{11}{7}\right)$ değerini Eisenstein lemmasıyla hesaplayın ve @fig:rcp-opening ile karşılaştırın.
:::
