---
title: "Çözümler"
source: content/A7-commutative-algebra/10-valuations-dedekind/solutions.md
source_hash: "eb966c74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dede-opening
1. $\sqrt{-5}$ sayısı $P$, $Q$, $Q'$'nün hiçbirinin içinde değildir, dolayısıyla sütunu $(0, 0, 0)$'dır. $1 + 2\sqrt{-5}$ için kongrüanslar, onun $Q'$ içinde olduğunu, $P$ ve $Q$ içinde olmadığını gösterir. Ayrıca $(1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) = 21 = 3 \cdot 7$ olur. $7$, $A_{Q'}$'nün tersinir bir elemanı olduğundan $21$'in $Q'$'deki üssü $1$'dir. Demek ki sütun $(0, 0, 1)$'dir.
2. $PQQ' = 3P$. Bu ideal esas değildir: $3P = (\alpha)$ ise $P = (\alpha/3)$ esas olurdu.
3. $A_Q$ içinde $2$ ve $1 - \sqrt{-5}$ sayıları tersinirdir, çünkü hiçbiri $Q$ içinde değildir. Demek ki $3 = (1 + \sqrt{-5})(1 - \sqrt{-5})/2$, $1 + \sqrt{-5}$'in bir katıdır ve $Q$'nun ikinci üreteci yeter.
:::

::: answer chk:dede-valuation
1. $v(y/x) = (-1, 1) < 0$, dolayısıyla $y/x \notin V$ olur. $v(x/y) = (1, -1) > 0$, dolayısıyla $x/y$ bir elemandır ve tersinir değildir. $v(x + y) = (0, 1)$, dolayısıyla $(x + y)/y$'nin değeri $0$'dır ve tersinir bir elemandır.
2. $v_2(12/5) = 2$ ve $v_2(3/4) = -2$'dir. Değerler farklıdır, dolayısıyla toplamın değeri $-2$'dir. Gerçekten toplam $63/20$'dir.
3. Hayır. Ne $2/3$'ü ne de $3/2$'yi içerir.
:::

::: answer chk:dede-dvr
1. $18$ dışında hepsi. Değerler $1$, $1$, $2$, $1$ ve $1$'dir.
2. $x^2 + x^5 = x^2(1 + x^3)$'ün değeri $2$ ve $x^3$'ün değeri $3$'tür, dolayısıyla $n = 2$'dir.
3. $(\pi)^n$ ideali $\pi^n$'yi içerir; bu, bir tamlık bölgesinde $0$ değildir.
:::

::: answer chk:dede-dedekind
1. $\mathbb{Q}$ bir cisimdir ve $\mathbb{Z}[1/6]$ bir esas ideal bölgesidir, dolayısıyla ikisi de Dedekind bölgesidir. $6 \equiv 2 \pmod 4$ olduğundan $\mathbb{Z}[\sqrt 6]$ Dedekind bölgesidir. $5 \equiv 1 \pmod 4$ olduğundan $\mathbb{Z}[\sqrt 5]$ tam kapalı değildir. $\mathbb{Z}[x]$'in $0 \subset (2) \subset (2, x)$ asal zinciri vardır, dolayısıyla boyutu en az $2$'dir.
2. $10 = 2 \cdot 5$ ve $5 = -(\sqrt{-5})^2$'dir. $P$'de $5$ sayısı tersinirdir ve $v_P(2) = 2$'dir, dolayısıyla $v_P(10) = 2$ olur. $(\sqrt{-5})$'te $2$ sayısı tersinirdir ve $5$'in değeri $2$'dir, dolayısıyla değer yine $2$'dir.
3. Bir tamlık bölgesidir, @prop:lclz-noetherian gereğince Noether halkasıdır ve @prop:intx-normal-local gereğince tam kapalıdır. Asalları, aynı kapsamalarla $A$'nın asallarına karşılık gelir, dolayısıyla boyutu en çok $1$'dir. Bir cisim olabilir.
:::

::: answer chk:dede-fractional
1. $QQ' = (3)$'ten $Q^{-1} = \tfrac13 Q'$ buluruz.
2. $\tfrac{12}{5}\mathbb{Z} = (2)^2(3)(5)^{-1}$.
3. $\beta x$ ve $\beta y$ polinom ise $\beta = f/g$'yi sadeleşmiş olarak yazın. O zaman $g$, $x$'i ve $y$'yi böler, dolayısıyla $g$ bir sabittir. O hâlde $I^{-1} = k[x, y]$ ve $II^{-1} = I \ne k[x, y]$ olur. Demek ki $I$ tersinir değildir.
:::

::: answer chk:dede-class-group
1. $PQ = (1 + \sqrt{-5})$ esastır. $PQQ' = 3P$ esas değildir. Sınıf grubunda, $P$'nin sınıfından üç çarpan $P$'nin sınıfını verir.
2. $Q$'nun sınıfının mertebesi $2$'dir, dolayısıyla $Q^2$ esastır. Normu $9$'dur. $2 - \sqrt{-5}$ sayısının normu $9$'dur ve $2 \equiv -1 \pmod 3$ olduğundan $Q$ içindedir. $2 \not\equiv 1 \pmod 3$ olduğundan $Q'$ içinde değildir. Demek ki $(2 - \sqrt{-5})$, normu $9$'u bölen asalların, $Q'$ ile bölünmeyen bir çarpımıdır ve $Q^2$'ye eşittir.
3. $\mathbb{Z}[i]$ kafesinin alanı $1$'dir, dolayısıyla $N(J) \le 2/\sqrt 3 < 2$ olur. O hâlde her sınıfta $J = \mathbb{Z}[i]$'dir ve sınıf grubu aşikârdır.
:::

::: answer chk:dede-modules
1. Hayır. $R^2 \oplus PQQ'$'ye izomorftur ve $PQQ' = 3P$ esas değildir.
2. İki: $R^5$ ve $R^4 \oplus P$, her sınıf için bir tane.
3. $n = m = 2$ ile teoremin 3. maddesi gereğince, sıfırdan farklı bir $\lambda \in K$ için $J' = \lambda J$ olur. $\lambda$ ile çarpma bir $J \to J'$ izomorfizmasıdır.
:::

## Alıştırmalar

::: solution exr:dede-p-squared
$P^2$, $4$, $2(1 + \sqrt{-5})$ ve $(1 + \sqrt{-5})^2 = 2(-2 + \sqrt{-5})$ ile üretilir. Üçü de $(2)$ içindedir. Son ikisinin farkı $6$'dır ve $6 - 4 = 2$'dir, dolayısıyla $2 \in P^2$ olur. O hâlde $P^2 = (2)$'dir. $\tfrac12$ ile çarpmak $P \cdot \tfrac12 P = A$ verir, dolayısıyla $P^{-1} = \tfrac12 P$ olur. Bu, $1$ ve $\tfrac12(1 + \sqrt{-5})$ ile üretilir.
:::

::: solution exr:dede-z-p
$p$, $a, b, c, d$'nin hiçbirini bölmemek üzere $\alpha = p^na/b$ ve $\beta = p^mc/d$ olsun. Çarpanlara tek türlü ayrılış gereğince $n$ yalnızca $\alpha$'ya bağlıdır. $\alpha\beta = p^{n + m}ac/(bd)$ ve $p \nmid ac$, $p \nmid bd$, dolayısıyla $v_p(\alpha\beta) = n + m$ olur. $n \le m$ ve $\alpha + \beta \ne 0$ ise $\alpha + \beta = p^n(ad + p^{m - n}bc)/(bd)$ olur. Parantez içindeki pay bir tam sayıdır, dolayısıyla değer en az $n$'dir. $v_p(p) = 1$ olduğundan değer grubu $\mathbb{Z}$'dir.

Sadeleşmiş bir kesir için ancak ve ancak $p$ paydasını bölmüyorsa $v_p \ge 0$ olur. Demek ki $v_p$'nin halkası $\mathbb{Z}_{(p)}$'dir ve $v_p(p) = 1$ olduğundan $p$ bir yerel üreteçtir. @lem:dede-powers gereğince idealler $0$ ve $n \ge 0$ için $(p^n)$'dir.
:::

::: solution exr:dede-power-series
$a_0 \ne 0$ ile $f = \sum a_nx^n$ olsun. $fg = 1$ olan bir $g = \sum b_nx^n$ arıyoruz. Bu, $a_0b_0 = 1$ ve $n \ge 1$ için $a_0b_n = -(a_1b_{n-1} + \dots + a_nb_0)$ demektir. $a_0$, $k$ içinde tersinir olduğundan bu denklemler $b_0, b_1, \dots$'yi birbiri ardınca belirler.

Sıfırdan farklı bir seri $x^nu$'dur; burada $n$, katsayısı sıfırdan farklı olan en küçük üstür ve $u(0) \ne 0$'dır. Böyle iki serinin bir oranı $x^{n - m}u/w$'dir ve $u/w$ tersinirdir. $n \in \mathbb{Z}$ için $v(x^nu) = n$ koyun. O zaman $v$ toplamsaldır. $n \le m$ ise $x^nu + x^mw = x^n(u + x^{m - n}w)$'nin değeri, $0$ olmadığında, en az $n$'dir. Demek ki $v$ bir ayrık değerlemedir. Halkası $0$'dan ve $n \ge 0$ olan $x^nu$'lardan oluşur; bu, $k[[x]]$'tir.
:::

::: solution exr:dede-which
- $\mathbb{Q}$, kendisinin bir değerleme halkasıdır ve bir Dedekind bölgesidir. Bir DVR cisim olmadığından $\mathbb{Q}$ bir DVR değildir.
- $\mathbb{Z}_{(5)}$'in üç özelliği de vardır.
- $\mathbb{Z}[1/5]$ bir esas ideal bölgesidir, dolayısıyla Dedekind bölgesidir. Ne $2/3$'ü ne de $3/2$'yi içerir, dolayısıyla değerleme halkası da DVR de değildir.
- $-3 \equiv 1 \pmod 4$ olduğundan $\mathbb{Z}[\sqrt{-3}]$ tam kapalı değildir. Demek ki özelliklerin hiçbiri yoktur.
- $k[x, y]$ ne $x/y$'yi ne de $y/x$'i içerir, dolayısıyla değerleme halkası da DVR de değildir. Boyutu en az $2$'dir, dolayısıyla Dedekind bölgesi değildir.
- @ex:dede-lex örneğindeki halka bir değerleme halkasıdır. Noether halkası değildir, dolayısıyla ne bir DVR ne de bir Dedekind bölgesidir.
:::

::: solution exr:dede-intersection
$0$ tam olduğundan $\alpha \ne 0$'dır.

1. $\alpha^{-1}$'in $A[\alpha^{-1}]$'in tersinir bir elemanı olduğunu varsayalım. O zaman $\alpha \in A[\alpha^{-1}]$, dolayısıyla $c_i \in A$ ile $\alpha = c_0 + c_1\alpha^{-1} + \dots + c_n\alpha^{-n}$ olur. $\alpha^n$ ile çarpmak $\alpha^{n + 1} - c_0\alpha^n - \dots - c_n = 0$ verir, dolayısıyla $\alpha$, $A$ üzerinde tamdır; bu bir çelişkidir.
2. 1\. madde gereğince $B = A[\alpha^{-1}]$'in, $\alpha^{-1}$'i içeren bir $\mathfrak{n}$ maksimal ideali vardır. @thm:dede-existence teoremini $B_{\mathfrak{n}} \subseteq K$ yerel halkasına uygulayın. $V$ değerleme halkası $A$'yı içerir ve maksimal ideali $\alpha^{-1}$'i içerir. $\alpha$, $V$ içinde olsaydı $\alpha^{-1}$, $V$'nin tersinir bir elemanı olurdu; bu yanlıştır.
:::

::: solution exr:dede-lex
1. Değer grubu, $\mathbb{Z}^2$'yi üreten $v(x) = (1, 0)$ ve $v(y) = (0, 1)$'i içerir. $h = f/g$'nin değeri $0$ olsun. O zaman $f$ ve $g$'nin en küçük terimlerinin üsleri aynıdır; katsayıları $c$ ve $c'$ olsun. $c'f - cg$ içinde bu terimler birbirini götürür, dolayısıyla $h - c/c' = (c'f - cg)/(c'g)$ ya $0$'dır ya da değeri pozitiftir. $V$'nin değeri pozitif olan elemanları $(y)$ içindedir. Demek ki $V$'nin her elemanı, $(y)$ modülünde $k$'nin bir elemanına kongrüandır ve $k \cap (y) = 0$ olur.
2. $f$, $v(f) = (i, j)$ olan, sıfırdan farklı bir polinom olsun. O zaman $f = x^if_1$ olur; burada $f_1$ bir polinomdur ve $f_1(0, y) = \sum_l c_{il}y^l$'nin $y = 0$'daki mertebesi $j$'dir. Özel olarak $f_1$, $W$'nin tersinir bir elemanıdır. Demek ki $k(x, y)$ içinde $v(h) = (i, j)$ olan her $h \ne 0$, $u \in W^\times$ ve $u(0, y)$'nin mertebesi $j$ olmak üzere $x^iu$'dur. $i < 0$ ise $h \notin W$ ve $h \notin V$ olur. $i > 0$ ise $h \in V$ ve $h(0, y) = 0$ ile $h \in W$ olur. $i = 0$ ise $h \in W$ ve $h(0, y)$'nin mertebesi $j$'dir. Bu, ancak ve ancak $j \ge 0$ ise $k[y]_{(y)}$ içindedir; bu da $h \in V$ koşuludur.
3. 2\. madde gereğince $xW$, $h \mapsto h(0, y)$ ile verilen $V \to k[y]_{(y)}$ halka homomorfizmasının çekirdeğidir. Demek ki $V$'nin bir asalıdır, örnekteki $\mathfrak{p}$'dir. $V$'nin $\mathfrak{p}$'nin dışındaki bir elemanının değeri bir $(0, j)$'dir, dolayısıyla $W$'nin tersinir bir elemanıdır. O hâlde $V_{\mathfrak{p}} \subseteq W$ olur. Tersine $h \in W$ sıfırdan farklı, değeri $(i, j)$ ve $i \ge 0$ olsun. Büyük $n$ için $y^nh$'nin $(i, j + n)$ değeri en az $0$'dır. Demek ki $y^nh \in V$ olur ve $y \notin \mathfrak{p}$, $h \in V_{\mathfrak{p}}$ verir.
:::

::: solution exr:dede-three-splits
1. $QQ'$ ideali $9$, $3(1 - \sqrt{-5})$, $3(1 + \sqrt{-5})$ ve $6$ ile üretilir, dolayısıyla $QQ' \subseteq (3)$ olur. @lem:dede-norm gereğince ikisinin de normu $9$'dur, dolayısıyla eşittirler. Sonra, $1 + \sqrt{-5}$, $P \cap Q$ içindedir; $P$ ve $Q$ aralarında asal olduğundan bu kesişim $PQ$'dur. Demek ki $(1 + \sqrt{-5}) \subseteq PQ$ olur ve ikisinin de normu $6$'dır. $PQ'$ için aynı biçimde $1 - \sqrt{-5} \in P \cap Q'$ kullanın.
2. $3^2 \equiv -5 \pmod 7$ olduğundan @prop:dede-quadratic-primes, $S = (7, \sqrt{-5} - 3)$ ve $S' = (7, \sqrt{-5} + 3)$ ile $(7) = SS'$ verir. Demek ki $(21) = QQ'SS'$ olur; burada normları $3, 3, 7, 7$ olan dört farklı asal vardır. $a^2 + 5b^2$ hiçbir zaman $3$ ya da $7$ olmadığından hiçbiri esas değildir. @prop:dede-class-z-sqrt-5 gereğince bunlardan herhangi ikisinin çarpımı esastır. Demek ki $21$'in indirgenemez bir çarpanı, dördünden tam olarak ikisinin bir çarpımını üretir. Bunları eşlemenin üç yolu vardır:
$$ QQ' \cdot SS', \qquad QS \cdot Q'S', \qquad QS' \cdot Q'S . $$
Birincisi $3 \cdot 7$'dir. $4 \equiv 1 \pmod 3$ olduğundan $4 + \sqrt{-5}$ sayısı $Q$ içindedir. $4 + 3 = 7$ olduğundan $S$ içindedir. Normu $21$'dir, dolayısıyla $QS = (4 + \sqrt{-5})$ olur. $1 + 2\sqrt{-5}$ sayısı $Q'$ içindedir, $1 + 2 \cdot 3 = 7$ olduğundan $S$ içindedir ve normu $21$'dir. Demek ki $Q'S = (1 + 2\sqrt{-5})$ olur. Sıra ve tersinir eleman farkıyla çarpanlara ayrılışlar şunlardır:
$$ 21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5}) = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) . $$
:::

::: solution exr:dede-two-generators
1. $\mathfrak{p}^n$'yi içeren bir asal $\mathfrak{p}$'yi içerir, dolayısıyla $\mathfrak{p}$'ye eşittir. O hâlde $A/\mathfrak{p}^n$ bir yerel halkadır ve $\mathfrak{p}/\mathfrak{p}^n$'nin dışındaki elemanlar tersinirdir. Demek ki $\mathfrak{p}$'de yerelleştirme onu değiştirmez ve $A/\mathfrak{p}^n \cong A_{\mathfrak{p}}/\mathfrak{p}^nA_{\mathfrak{p}}$ olur. Bu, her ideali esas olan bir DVR'nin bir bölüm halkasıdır.
2. $I = A$ ise bölüm halkası $0$'dır. Değilse farklı asallarla $I = \mathfrak{p}_1^{n_1} \cdots \mathfrak{p}_r^{n_r}$ olur ve Çin kalan teoremi gereğince $A/I \cong \prod_i A/\mathfrak{p}_i^{n_i}$ olur. Halkaların sonlu bir çarpımının bir ideali, ideallerin bir çarpımıdır. 1. madde gereğince bunların $c_i$ üreteçleri vardır ve $(c_1, \dots, c_r)$ çarpımı üretir.
3. $\alpha \in I$ sıfırdan farklı olsun. $\alpha A$ ideali için 2. madde gereğince, $A/\alpha A$'nın $I/\alpha A$ ideali tek bir $\beta \in I$'nın sınıfıyla üretilir. Demek ki $I = \alpha A + \beta A$ olur.
:::

::: solution exr:dede-semilocal
$\mathfrak{p}_1, \dots, \mathfrak{p}_r$ sıfırdan farklı asalların hepsi ve $I$ sıfırdan farklı bir ideal olsun. @prop:dede-crt önermesinin 2. maddesi gereğince sıfırdan farklı öyle bir $\alpha \in I$ vardır ki her $i$ için $v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(I)$ olur. @thm:dede-factorization gereğince $\alpha A$ ve $I$ eşittir, çünkü üsleri aynıdır. İspat cisimleri kapsar: o zaman $r = 0$ ve $I = A$'dır, $\alpha$ ise sıfırdan farklı herhangi bir elemandır.
:::

::: solution exr:dede-hyperelliptic
1. $g$, $f$'nin indirgenemez bir çarpanı olsun. $g^2 \nmid f$ olduğundan $f$, $k(x)$ içinde bir kare değildir. Demek ki $y^2 - f$, $k(x)$ üzerinde indirgenemezdir ve $L = k(x)(\sqrt f)$'nin derecesi $2$'dir. Karakteristik $2$ olmadığından ayrılabilirdir. $B$ halkası $k[x]$ üzerinde $1, y$ tabanıyla serbesttir, dolayısıyla $y \mapsto \sqrt f$, $B$'yi $k[x] + k[x]\sqrt f \subset L$ ile özdeşleştirir. $\sqrt f$ elemanı $k[x]$ üzerinde tamdır, dolayısıyla $B$'nin tamamı da öyledir.

   Tersine $a, b \in k(x)$ ile $\alpha = a + b\sqrt f$ tam olsun. $b = 0$ ise $k[x]$ tam kapalı olduğundan $a \in k[x]$ olur. $b \ne 0$ ise $\alpha$'nın minimal polinomu $T^2 - 2aT + (a^2 - fb^2)$'dir ve @lem:intx-minpoly gereğince katsayıları $k[x]$ içindedir. Demek ki $2$ tersinir olduğundan $a \in k[x]$ olur; $fb^2 \in k[x]$ de olur. İndirgenemez bir $g$, $b$'nin sadeleşmiş paydasını bölseydi $g^2$, $f$'yi bölerdi. Bu dışlanmıştır, dolayısıyla $b \in k[x]$ olur. O hâlde $B$ tam kapanıştır ve @prop:dede-closure gereğince Dedekind bölgesidir.
2. $x + 1$ polinomu $k(x)$ içinde bir kare değildir. Demek ki $y^2 - x^2(x + 1)$, $k(x)$ üzerinde indirgenemezdir ve yukarıdaki gibi halka, $y \mapsto x\sqrt{x + 1}$ ile $k(x)(\sqrt{x + 1})$ cismine gömülür. Demek ki bir tamlık bölgesidir. $t = y/x$ elemanı $t^2 = x + 1$ eşitliğini sağlar, dolayısıyla halka üzerinde tamdır. Halkanın elemanları $a, b \in k[x]$ ile $a + by$'ler olduğundan ve $1/x \notin k[x]$ olduğundan $t$ halkanın içinde değildir. Demek ki halka tam kapalı değildir.
:::

::: solution exr:dede-dvr
1. *1, 6'yı* tanım gereğince *gerektirir*. *6, 3'ü gerektirir*: $\mathfrak{m}$ sonlu üreteçlidir, dolayısıyla @prop:dede-valuation-local gereğince esastır. *3, 5'i gerektirir*: $\mathfrak{m} = (\pi)$ ise $\pi$'nin sınıfı $\mathfrak{m}/\mathfrak{m}^2$'yi üretir, dolayısıyla boyut en çok $1$'dir. Boyut $0$ değildir, çünkü $\mathfrak{m} = \mathfrak{m}^2$, Nakayama lemması gereğince $\mathfrak{m} = 0$ verirdi. *5, 3'ü gerektirir*: $\pi$'nin sınıfı $\mathfrak{m}/\mathfrak{m}^2$'yi üretsin. O zaman $(\pi) + \mathfrak{m}^2 = \mathfrak{m}$, dolayısıyla Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $(\pi) = \mathfrak{m}$ olur. @thm:dede-dvr ile birlikte altı koşulun hepsi denktir.
2. $a$ ve $b$'yi teoremin ispatındaki gibi, $b \notin (a)$ ve $b\mathfrak{m} \subseteq (a)$ olacak biçimde alın. O zaman $b/a \in \mathfrak{m}^{-1}$ ve $b/a \notin A$, dolayısıyla $\mathfrak{m}^{-1} \ne A$ olur. $A$ tam kapalı olsun. $1 \in \mathfrak{m}^{-1}$ olduğundan $\mathfrak{m} \subseteq \mathfrak{m}\mathfrak{m}^{-1} \subseteq A$ olur, dolayısıyla $\mathfrak{m}\mathfrak{m}^{-1}$, $\mathfrak{m}$ ya da $A$'dır. Birinci durumda her $\beta \in \mathfrak{m}^{-1}$, sadık ve sonlu üreteçli $\mathfrak{m}$ modülünü kendi içine gönderir. O zaman $\beta$, $A$ üzerinde tamdır, dolayısıyla $\beta \in A$ olur. Bu, $\mathfrak{m}^{-1} = A$ verir; bu yanlıştır. Demek ki $\mathfrak{m}\mathfrak{m}^{-1} = A$ olur.

   $I$, bir yerel tamlık bölgesinin tersinir bir ideali olsun. O zaman $\alpha_i \in I$ ve $\beta_i \in I^{-1}$ ile $\alpha_1\beta_1 + \dots + \alpha_n\beta_n = 1$ olur. Tersinir olmayan elemanlar bir ideal oluşturur, dolayısıyla bir $u = \alpha_i\beta_i$ tersinirdir. $\alpha \in I$ için $\alpha = u^{-1}(\alpha\beta_i)\alpha_i \in (\alpha_i)$ buluruz. Demek ki $I = (\alpha_i)$ olur.
:::

::: solution exr:dede-factorization
$A$ bir cisim ise $I = A$'dır ve boş çarpım biricik çarpımdır. $A$ cisim olmasın.

1. $I = A$ ise $I$'yı hiçbir asal içermez. Değilse $I$'nın bir minimal primer ayrışımı vardır (@prop:pdec-minimal-exists), dolayısıyla $I$ üzerinde minimal olan sonlu sayıda asal vardır (@prop:pdec-isolated-minimal). $I$'yı içeren bir asal, @prop:prsp-minimal-exist gereğince bunlardan birini içerir. $I$'yı içeren asallar sıfırdan farklıdır, dolayısıyla maksimaldir ve her biri bir minimal asala eşittir.
2. $A_{\mathfrak{p}}$ bir DVR olduğundan üsler vardır. $I \not\subseteq \mathfrak{p}$ ise $IA_{\mathfrak{p}} = A_{\mathfrak{p}}$ ve $n_{\mathfrak{p}} = 0$ olur. Demek ki $J = \prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$ çarpımı sonludur. $\mathfrak{m}$ bir maksimal ideal olsun. $\mathfrak{p} \ne \mathfrak{m}$ için $\mathfrak{p} \not\subseteq \mathfrak{m}$, dolayısıyla $\mathfrak{p}A_{\mathfrak{m}} = A_{\mathfrak{m}}$ olur. O hâlde $JA_{\mathfrak{m}} = \mathfrak{m}^{n_{\mathfrak{m}}}A_{\mathfrak{m}} = IA_{\mathfrak{m}}$ olur. Demek ki $(I + J)/I$ ve $(I + J)/J$ modülleri her maksimal idealde $0$'dır. @prop:lclz-exact-local gereğince bunlar $0$'dır ve $I = I + J = J$ olur.
3. $I = \prod_{\mathfrak{p}} \mathfrak{p}^{m_{\mathfrak{p}}}$ ise aynı hesap $IA_{\mathfrak{p}} = \mathfrak{p}^{m_{\mathfrak{p}}}A_{\mathfrak{p}}$ verir. @lem:dede-powers gereğince bir DVR'nin maksimal idealinin farklı üsleri olan kuvvetleri farklıdır, dolayısıyla $m_{\mathfrak{p}} = n_{\mathfrak{p}}$ olur.
:::

::: solution exr:dede-class-group
1. $\alpha$'dan $A$'nın bir elemanını çıkararak $|a|, |b| \le \tfrac12$ ile $\alpha = a + b\sqrt{-5}$ olduğunu varsayabiliriz. $|b| \le \tfrac38$ ise $t = 1$ ve $\gamma = 0$ alın, çünkü $N(\alpha) \le \tfrac14 + 5 \cdot \tfrac{9}{64} = \tfrac{61}{64}$ olur. Değilse $\tfrac34 < |2b| \le 1$ olur. $t = 2$ alın. $2\alpha$'dan $\pm\sqrt{-5}$'i ve bir tam sayıyı çıkarmak, $|a'| \le \tfrac12$ ve $|b'| \le \tfrac14$ olan ve normu en çok $\tfrac14 + \tfrac{5}{16} = \tfrac{9}{16}$ olan $a' + b'\sqrt{-5}$'i bırakır. Başlangıçta $\alpha$'dan $\varepsilon \in A$ çıkarıldıysa $\gamma$'ya $t\varepsilon$'u ekleyin.
2. $\delta \in I$ olsun. $\alpha = \delta/\beta$ için $t$ ve $\gamma$ seçin. O zaman $t\delta - \gamma\beta$, $I$ içindedir ve normu $N(\beta)$'dan küçüktür. Demek ki $0$'dır ve $t\delta \in \beta A$ olur. $t$, $2$'yi böldüğünden $2\delta \in \beta A$ olur.
3. 2\. madde gereğince $J = 2\beta^{-1}I$, $A$'nın bir idealidir. $I$'nın sınıfındadır ve $2\beta^{-1}\beta = 2$'yi içerir. Demek ki $J$, $(2) = P^2$'yi böler ve $J$; $A$, $P$ ya da $(2)$'dir. O hâlde her sınıf $[A]$ ya da $[P]$'dir. Hiçbir elemanın normu $2$ olmadığından $P$ ideali esas değildir. Demek ki mertebe $2$'dir.
:::

::: solution exr:dede-sum
1. $x \in I$ ve $y \in J$ için $bx$ de $ay$ de $IJ$ içindedir, dolayısıyla dönüşüm $R \oplus IJ$'ye gider. $(u, w) \mapsto (au + w, bu - w)$ dönüşümü $R \oplus IJ$'den $I \oplus J$'ye gider. İki dönüşüm birbirinin tersidir: $a(x + y) + bx - ay = (a + b)x = x$ ve $b(x + y) - bx + ay = y$; ayrıca $(au + w) + (bu - w) = u$ ve $b(au + w) - a(bu - w) = w$ olur. $P$ ve $Q$ için $a = -2$ ve $b = 3$ alın. Dönüşüm, $P \oplus Q$'dan $R \oplus (1 + \sqrt{-5})$'e giden $(x, y) \mapsto (x + y, 3x + 2y)$'dir.
2. $I$ ve $J$ sıfırdan farklı kesirli idealler olsun. @prop:dede-sum ispatındaki gibi, $J$'nin yerine $R$'nin içindeki bir katını, $I$'nın yerine ise $J$ ile aralarında asal olan bir $\lambda I \subseteq R$ katını koyun. O zaman 1. madde uygulanır ve $I \oplus J \cong R \oplus \lambda IJ \cong R \oplus IJ$ olur. @prop:dede-torsion-free gereğince sonlu üreteçli burulmasız bir $M \ne 0$ modülü $I_1 \oplus \dots \oplus I_n$'dir ve $n - 1$ uygulama $R^{n-1} \oplus I_1 \cdots I_n$ verir.
3. Ranklar toplanır, dolayısıyla $M$ ve $M'$'nün $n$ rankı aynıdır. $n = 0$ ise ikisi de $0$'dır ve $N = 0$ ise gösterilecek bir şey yoktur. Değilse $M \cong R^{n-1} \oplus J$, $M' \cong R^{n-1} \oplus J'$ ve $N \cong R^{m-1} \oplus C$ olur. 2. madde gereğince $M \oplus N \cong R^{n + m - 1} \oplus JC$ ve $M' \oplus N \cong R^{n + m - 1} \oplus J'C$ olur. @thm:dede-steinitz teoreminin 3. maddesi gereğince sıfırdan farklı bir $\lambda \in K$ için $J'C = \lambda JC$ olur. $C^{-1}$ ile çarpmak $J' = \lambda J$ verir, dolayısıyla $M \cong M'$ olur.
:::

::: solution exr:dede-kummer
1. $\zeta$'nın minimal polinomu $\Phi_{23} = 1 + x + \dots + x^{22}$'dir, dolayısıyla $A \cong \mathbb{Z}[x]/(\Phi_{23})$ olur. $\Phi_{23}(2) = 2^{23} - 1 = 47 \cdot 178481$'dir. Demek ki $\zeta \mapsto 2$, $A$'dan $\mathbb{F}_{47}$ üzerine bir dönüşüm tanımlar ve $A/\mathfrak{q} \cong \mathbb{F}_{47}$ olur.
2. $F = \mathbb{Q}(\sqrt{-23})$ ve $H$, $\mathbb{Q}(\zeta)$'nın $F$'yi sabit bırakan otomorfizmalarının grubu olsun. $\alpha \in A$ için $\beta = \prod_{\sigma \in H} \sigma(\alpha)$ koyun. Her $\sigma(\alpha)$, $A$ içindedir, dolayısıyla $\beta$, $\mathbb{Z}$ üzerinde tamdır ve $\beta$'yı $H$ sabit bırakır, dolayısıyla $\beta \in F$ olur. $-23 \equiv 1 \pmod 4$ olduğundan @prop:intx-quadratic, $a, b \in \mathbb{Z}$ ile $\beta = (a + b\sqrt{-23})/2$ verir. $\alpha$'nın normu bütün eşleniklerinin çarpımıdır. Bunlar $H$'nin iki yan kümesine dağılır, dolayısıyla norm $\beta\bar\beta = (a^2 + 23b^2)/4$'tür.
3. $\mathfrak{q} = (\alpha)$ olduğunu varsayalım. $A$ halkası $\mathbb{Z}$ üzerinde $1, \zeta, \dots, \zeta^{21}$ tabanıyla serbesttir. $\alpha A$'nın indeksi, $\alpha$ ile çarpmanın determinantının, yani $\alpha$'nın normunun mutlak değeridir. Demek ki $a^2 + 23b^2 = 4 \cdot 47 = 188$ olur. O zaman $|b| \le 2$'dir ve $a^2$; $188$, $165$ ya da $96$'dır. Bunların hiçbiri kare değildir. Demek ki $\mathfrak{q}$ esas değildir.
:::

::: solution exr:dede-pruefer
1. $A$ bir Prüfer bölgesi ve $\mathfrak{p}$ bir asal olsun. $a, b \in A$ sıfırdan farklı ve $I = (a, b)$ olsun. $II^{-1} = A$ olduğundan $a\beta + b\gamma = 1$ olan $\beta, \gamma \in I^{-1}$ vardır. $a\beta$, $b\beta$, $a\gamma$, $b\gamma$'nın hepsi $A$ içindedir. $a\beta$, $b\gamma$'dan biri $\mathfrak{p}$ içinde değildir. Bu $a\beta$ ise $b/a = (b\beta)/(a\beta) \in A_{\mathfrak{p}}$ olur. Değilse $a/b = (a\gamma)/(b\gamma) \in A_{\mathfrak{p}}$ olur. Demek ki $A_{\mathfrak{p}}$ bir değerleme halkasıdır.

   Tersine bütün $A_{\mathfrak{p}}$'ler değerleme halkası olsun ve $I$, sıfırdan farklı $\alpha_1, \dots, \alpha_n$ ile üretilsin. $II^{-1}$'in bir $\mathfrak{m}$ maksimal idealinin içinde olduğunu varsayalım. $v$, $A_{\mathfrak{m}}$'nin değerlemesi olsun ve üreteçleri, $v(\alpha_1)$ en küçük değer olacak biçimde sıralayın. O zaman $a_i \in A$ ve $s \in A \setminus \mathfrak{m}$ ile $\alpha_i/\alpha_1 = a_i/s$ olur. Demek ki $s/\alpha_1 \in I^{-1}$ ve $s \in II^{-1} \subseteq \mathfrak{m}$ olur; bu bir çelişkidir.
2. Bir Noether bölgesinde her ideal sonlu üreteçlidir ve sıfırdan farklı her kesirli ideal, $\alpha \in K^\times$ ve $I$ sıfırdan farklı bir ideal olmak üzere $\alpha I$'dır. Demek ki bölge ancak ve ancak sıfırdan farklı her kesirli ideali tersinir ise Prüfer bölgesidir ve bu, @thm:dede-invertible teoremidir. @ex:dede-lex örneğindeki halkada sonlu üreteçli her ideal esastır, dolayısıyla sıfırdan farklı olan her biri tersinirdir. Halka bir Prüfer bölgesidir ve Noether halkası değildir.
:::

::: solution exr:dede-compute
@prop:dede-quadratic-primes gereğince ancak ve ancak $-5$, $p$ modülünde bir kare ise normu $p$ olan bir asal vardır. @alg:dede-factor ve @alg:dede-principal programları şu tabloyu verir.

| $p$ | Normu $p$ olan asallar | Esas | $p \bmod 20$ |
| --- | --- | --- | --- |
| 2 | $P$ | hayır | 2 |
| 3 | $Q$, $Q'$ | hayır | 3 |
| 5 | $(\sqrt{-5})$ | evet | 5 |
| 7 | $(7, \sqrt{-5} \pm 3)$ | hayır | 7 |
| 11, 13, 17, 19 | yok | | 11, 13, 17, 19 |
| 23 | $(23, \sqrt{-5} \pm 8)$ | hayır | 3 |
| 29 | $(3 + 2\sqrt{-5})$, $(3 - 2\sqrt{-5})$ | evet | 9 |

$p \ne 2, 5$ için tablo şu kuralı düşündürür. $p \equiv 1, 3, 7, 9 \pmod{20}$ olduğunda normu $p$ olan asallar vardır ve $p \equiv 1, 9 \pmod{20}$ olduğunda bunlar esastır. Bir yarısı kolaydır: $p = a^2 + 5b^2$ ise $p \equiv a^2 \pmod 5$, dolayısıyla $p \equiv \pm 1 \pmod 5$ olur. Ayrıca $p$ tek sayıdır, dolayısıyla $a$, $b$'den biri çift sayı, öteki tek sayıdır ve $p \equiv a^2 + b^2 \equiv 1 \pmod 4$ olur. Birlikte, $p \equiv 1$ ya da $9 \pmod{20}$ olur. $1$'in sınıfındaki ilk asal sayı $41 = 6^2 + 5$'tir.
:::

::: solution exr:dede-lean
Mathlib'deki ispat bir örnektir (instance). Üç olguyu birleştirir: bir esas ideal bölgesi Noether halkasıdır, sıfırdan farklı asalları maksimaldir ve tam kapalıdır. Sonuncusu, @ex:dede-dedekind örneğindeki gibi, çarpanlara tek türlü ayrılıştan geçer.

```lean
import Mathlib

example (A : Type*) [CommRing A] [IsDomain A] [IsPrincipalIdealRing A] :
    IsDedekindDomain A := by
  exact IsPrincipalIdealRing.isDedekindDomain A
```
:::
