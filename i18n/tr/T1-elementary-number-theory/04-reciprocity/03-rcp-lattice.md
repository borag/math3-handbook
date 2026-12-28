---
title: Kafes noktalarıyla ispat
source: content/T1-elementary-number-theory/04-reciprocity/03-rcp-lattice.md
source_hash: "ef4f6ab2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eisenstein lemması, hem $\left(\frac{q}{p}\right)$ hem de $\left(\frac{p}{q}\right)$ değerini kafes noktası sayımlarından gelen birer işaret olarak yazar. İki sayım bir dikdörtgeni doldurur ve bu, yasayı ispatlar.

::: proposition prop:rcp-lattice-count (İki sayım bir dikdörtgeni doldurur)
$p$ ve $q$ birbirinden farklı ve tek sayı olan asallar olsun, $h = (p - 1)/2$ ve $k = (q - 1)/2$ olsun. O zaman şu eşitlik sağlanır:
$$
\sum_{x=1}^{h} \left\lfloor \frac{qx}{p} \right\rfloor + \sum_{y=1}^{k} \left\lfloor \frac{py}{q} \right\rfloor = hk.
$$
:::

::: proof
$1 \leq x \leq h$, $1 \leq y \leq k$ dikdörtgeninin $hk$ tane $(x, y)$ kafes noktasını sayın. Hiçbiri $py = qx$ köşegeni üzerinde değildir, çünkü $p \mid qx$ olsaydı $p \mid x$ olması gerekirdi, oysa $0 < x < p$'dir. Bir nokta, $y < qx/p$ olduğunda köşegenin altındadır. Sabit bir $x$ için bunlar $1 \leq y \leq \lfloor qx/p \rfloor$ olan $y$ değerleridir ve hepsi dikdörtgenin içindedir, çünkü $qx/p < q/2$ olduğundan $\lfloor qx/p \rfloor \leq k$ olur. Böylece ilk toplam köşegenin altındaki noktaları sayar. Aynı şekilde, $x$ ile $y$'nin rolleri değiştirilerek, ikinci toplam köşegenin üstündeki noktaları sayar.
:::

::: lean prop:rcp-lattice-count
:::

@fig:rcp-lattice-counts içindeki resim, $p = 5$ ve $q = 7$ için sayımı gösterir: altta 3 nokta, üstte 3 nokta ve toplam $2 \cdot 3 = 6$ nokta.

::: figure fig:rcp-lattice-counts {fig=t1-rcp-lattice-counts width=0.5}
$p = 5$ ve $q = 7$ için dikdörtgen. $5y = 7x$ köşegeni, altındaki $(1, 1)$, $(2, 1)$, $(2, 2)$ noktalarını üstündeki $(1, 2)$, $(1, 3)$, $(2, 3)$ noktalarından ayırır. İki sayım da 3'tür, bu yüzden $\left(\frac{7}{5}\right) = \left(\frac{5}{7}\right) = -1$ olur.
:::

## İspat

Şimdi @thm:rcp-reciprocity teoremini ispatlayabiliriz.

::: proof (Karesel karşılıklılık yasasının ispatı)
$p$ ve $q$ sayılarının ikisi de tek sayıdır. Eisenstein lemması gereğince $\left(\frac{q}{p}\right) = (-1)^{T_1}$ ve $\left(\frac{p}{q}\right) = (-1)^{T_2}$ olur. Burada $T_1$ ve $T_2$, @prop:rcp-lattice-count önermesindeki iki toplamdır. Böylece şu eşitlik elde edilir:
$$
\left(\frac{q}{p}\right) \left(\frac{p}{q}\right) = (-1)^{T_1 + T_2} = (-1)^{hk} = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.
$$
:::

İspatın tamamı üç adımdan oluşur: Gauss lemması (@thm:qres-gauss-lemma), Eisenstein lemması (@thm:rcp-eisenstein) ve dikdörtgenin sayımı. Her adım yalnızca kalanları ve pariteleri kullanır. İspat işareti de açıklar: işaret, bir dikdörtgendeki nokta sayısının paritesidir. Dikdörtgenin nokta sayısı ancak ve ancak $h$ ve $k$ kenarlarının ikisi de tek sayı ise tek sayıdır.

Gauss'un 1808 tarihli üçüncü ispatı aynı biçimde sayıyordu, ama resim kullanmıyordu. Eisenstein kafes noktalarını 1844'te, Berlin'de öğrenciyken yazdığı üç sayfalık bir notta çizdi [@eisenstein1844].

::: check chk:rcp-lattice
1. $p = 3$ ve $q = 7$ için dikdörtgeni çizin ve köşegenin altındaki ve üstündeki noktaları sayın.
2. @prop:rcp-lattice-count önermesini $p = 11$ ve $q = 13$ için kontrol edin ve $\left(\frac{11}{13}\right) \left(\frac{13}{11}\right)$ değerini çıkarın.
:::
