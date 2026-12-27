---
title: Parçalanma
source: content/A6-modules/02-exact-sequences/04-exsq-split.md
source_hash: "d85e2587"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Herhangi bir halka üzerinde parçalanma lemması

$0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$ kısa tam dizisi, $g$ dönüşümünün bir sağ tersi $s$ olduğunda [[split-exact-sequence|parçalanır]]. Burada $s$, $gs = \mathrm{id}_P$ koşulunu sağlayan bir homomorfizmadır. A4 parçalanma lemmasını ispatladı (@thm:modh-split): dizi, ancak ve ancak $f$ dönüşümünün bir sol tersi varsa parçalanır. Ayrıca dizi, ancak ve ancak dönüşümlere uyan bir $N \oplus P \to M$ izomorfizması varsa parçalanır. İspat toplamları, çekirdekleri ve satırın tamlığını kullanır ve iki skaleri hiçbir zaman çarpmaz. Bu yüzden herhangi bir halka üzerindeki sol modüller için kelimesi kelimesine geçerlidir. Son koşulu kısa beş lemması hemen verir. $s$ varsa $h(n, p) = f(n) + s(p)$ dönüşümü, $0 \to N \to N \oplus P \to P \to 0$ dizisinden verilen diziye giden, iki uçta birim dönüşüm olan bir kısa tam dizi dönüşümüdür. Dolayısıyla @prop:exsq-short-five gereğince $h$ bir izomorfizmadır.

## Parçalanmayan diziler

$p$ bir asal sayı olsun. Şu dizi tamdır:
$$ 0 \to \mathbb{Z}/p \xrightarrow{\ f\ } \mathbb{Z}/p^2 \xrightarrow{\ g\ } \mathbb{Z}/p \to 0, \qquad f(x) = px, \quad g(x) = x \bmod p, $$ {#eq:exsq-zp2}
Gerçekten, $f$ birebir, $g$ örtendir ve hem $\operatorname{im} f$ hem de $\ker g$, $p$'nin katlarıdır. Bu dizi parçalanmaz. Bir $s$ parçalanması $1$'i, $py = s(p \cdot 1) = s(0) = 0$ koşulunu sağlayan bir $y$ elemanına gönderirdi. $\mathbb{Z}/p^2$ içinde $py = 0$ olan elemanlar $p$'nin katlarıdır ve $g$ onları $1$'e değil, $0$'a gönderir. Bunu görmenin başka bir yolu var: bir parçalanma $\mathbb{Z}/p^2 \cong \mathbb{Z}/p \oplus \mathbb{Z}/p$ verirdi. Oysa $\mathbb{Z}/p^2$ içinde mertebesi $p^2$ olan bir eleman vardır, $\mathbb{Z}/p \oplus \mathbb{Z}/p$ içinde ise yoktur. @fig:exsq-split içindeki resim, mertebesi $4$ olan iki grubu karşılaştırır.

::: figure fig:exsq-split {fig=a6-exsq-split width=0.9}
$ab$ ile $(a, b)$ gösterilmek üzere $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ grubunun ve $\mathbb{Z}/4$ grubunun, $0, 2, 1, 3$ sırasıyla toplama tabloları. Renkli hücreler, ilk iki elemanın alt grubuna düşen toplamlardır. Çerçeveli hücreler, $1$'in üzerindeki iki $x$ elemanı için $x + x$ değerini içerir. Solda bu hücrelerde $(0, 0)$ vardır, bu yüzden dizi parçalanır. Sağda bu hücrelerde $2$ vardır, bu yüzden $1$'in üzerindeki hiçbir elemanın mertebesi $2$ değildir ve dizi parçalanmaz.
:::

## Bir bölme halkası üzerinde her dizi parçalanır

Bir cisim üzerinde vektör uzaylarının her kısa tam dizisi parçalanır (A2, @prop:quo-split). İspat bir bölme halkası üzerinde de çalışır.

::: proposition prop:exsq-division-ring-splits (Bir bölme halkası üzerindeki diziler parçalanır)
$D$ bir bölme halkası olsun. Sol $D$-modüllerin her $0 \to N \to M \xrightarrow{g} P \to 0$ kısa tam dizisi parçalanır.
:::

::: proof
Her vektör uzayının bir tabanı olduğunu gösteren A2 ispatı (@thm:fld-basis-exists) Zorn lemmasını, toplamları ve sıfırdan farklı skalerlerin terslerini kullanır. Hiçbir yerde $ab = ba$ kullanmaz, bu yüzden sol $D$-modüller için de geçerlidir: $P$'nin bir tabanı vardır, yani $P$ serbesttir. Serbest bir modülde biten kısa tam dizi parçalanır (A4, @prop:modh-free-splits) ve bu ispat da herhangi bir halka üzerinde geçerlidir: $P$'nin her $e_i$ taban vektörü için $g(m_i) = e_i$ olacak şekilde $m_i$ seçin ve $s(e_i) = m_i$ alın.
:::

::: lean prop:exsq-division-ring-splits
:::

Demek ki bir bölme halkası üzerinde her alt modül bir direkt toplam terimidir. Bölüm 10, bir halkanın bütün modüllerinin ancak ve ancak halka yarı basit ise bu özelliğe sahip olduğunu gösterir; $M_n(D)$ ve sonlu grupların $\mathbb{C}[G]$ grup cebirleri yarı basit halkalara örnektir. $\mathbb{Z}$ üzerinde bu özellik geçerli değildir, @eq:exsq-zp2 bunu gösterir.

::: check chk:exsq-split
1. $f(x) = 3x$ ve $g(x) = x \bmod 3$ olmak üzere $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/6 \xrightarrow{g} \mathbb{Z}/3 \to 0$ dizisi parçalanır mı? Parçalanıyorsa $s$ dönüşümünü verin.
2. $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi parçalanır mı?
3. $\mathbb{H}$ üzerinde, $\mathbb{H}^2$ sol modülünün $\mathbb{H} \cdot (1, i)$ alt modülü vardır. Bir tümleyen bulun.
:::
