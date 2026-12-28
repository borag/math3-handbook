---
title: Kaide belirler
source: content/A15-finite-group-theory/10-onan-scott/02-onan-socle.md
source_hash: "c548a81c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, $N \ne 1$ normal alt grubu olan ilkel bir grup olsun. Bir $G_x$ nokta sabitleyeni $G$'nin maksimal bir alt grubudur. $N_x = N \cap G_x$ alt grubu $N$'de maksimal olmak zorunda değildir. Ama daha zayıf bir anlamda maksimaldir ve tam olarak bu zayıf anlam gerekir. Bu kısım onu kesinleştirir.

## Sabitleyenin koruduğu bir alt grup

25 hücre üzerindeki $G = S_5 \wr S_2$'ye, $N = A_5 \times A_5$ ve $x = (0, 0)$ ile yeniden bakın. Burada $N_x = A_4 \times A_4$'tür ve bu grup $N$'de maksimal değildir, çünkü arada $A_4 \times A_5$ vardır. Ama $s$ yansıması $x$'i sabit bırakır ve $s$ ile eşleme $A_4 \times A_5$'i $A_5 \times A_4$'e çevirir. Aradaki grubu $G_x$'in bir elemanı bozar.

$N$'nin bir $J$ alt grubuna, bütün $g \in G_x$'ler için $gJg^{-1} = J$ ise *$G_x$-değişmez* denir. $N_x$ grubu $G_x$-değişmezdir, çünkü $N$, $G$'de normaldir. Sıradaki lemma, $N_x$ ile $N$ arasındaki grupları $G_x$ ile $G$ arasındakilerle karşılaştırır, bkz. @fig:onan-socle.

::: lemma lem:onan-maximal-invariant (Normal bir alt gruptan ilkellik) {lean="none: not in Mathlib"}
$G$, $|X| \ge 2$ olan $X$ üzerinde geçişli olarak etki etsin. $N$, $G$'nin $X$ üzerinde geçişli olan bir normal alt grubu ve $x \in X$ olsun.

1. $J \mapsto JG_x$ dönüşümü, $N_x \le J \le N$ olan $G_x$-değişmez $J$ alt gruplarından $G_x \le H \le G$ olan $H$ alt gruplarına birebir örten bir dönüşümdür. Tersi $H \mapsto H \cap N$'dir.
2. $G$ ancak ve ancak $N_x$, $N$'nin $N$'den farklı $G_x$-değişmez alt grupları arasında maksimalse $X$ üzerinde ilkeldir.
3. $N$, $X$ üzerinde düzenli olsun. O zaman $G$ ancak ve ancak $N$'nin $G_x$-değişmez alt grupları yalnızca $1$ ve $N$ ise ilkeldir.
4. $N$'nin, değişmeli olmayan $T_1, \dots, T_k$ basit normal alt gruplarının direkt çarpımı olduğunu varsayalım. O zaman $G$ bu grupları eşlemeyle permüte eder ve $G_x$ bunların, $G$ ile aynı permütasyonlarını verir.
:::

::: proof
$N$ geçişli olduğundan @lem:prim-transitive gereğince $G = NG_x$'tir.

1. $J$, $G_x$-değişmezse $JG_x = G_xJ$ bir alt gruptur ve $G_x$'i içerir. $JG_x \cap N$'nin bir elemanı, $j \in J$ ve $g \in G_x$ olmak üzere bir $jg$ çarpımıdır. Burada $g = j^{-1}(jg)$, $N$'dedir, bu yüzden $g \in N_x \le J$ olur. Dolayısıyla $JG_x \cap N = J$'dir. Tersine, $G_x \le H \le G$ ve $J = H \cap N$ olsun. $N$, $G$'de normal ve $G_x \le H$ olduğundan $J$ grubu $G_x$-değişmezdir ve $N_x$'i içerir. Bir $h \in H$ elemanı, $n \in N$ ve $g \in G_x \le H$ olmak üzere bir $h = ng$ çarpımıdır. Demek ki $n = hg^{-1} \in H \cap N = J$ ve $H = JG_x$'tir.
2. @cor:prim-maximal gereğince $G$ ancak ve ancak $G_x$'i içeren alt gruplar yalnızca $G_x$ ve $G$ ise ilkeldir; burada $|X| \ge 2$ olduğundan $G_x \ne G$'dir. 1. madde gereğince bu, $N_x$ ile $N$ arasındaki $G_x$-değişmez alt grupların yalnızca $N_x$ ve $N$ olduğunu ve $N_x \ne N$ olduğunu söyler.
3. Bu, $N_x = 1$ olan 2. maddedir, çünkü $N$'nin her alt grubu $1$'i içerir.
4. @thm:prim-minimal-normal teoreminin 2. maddesi gereğince $N$'nin minimal normal alt grupları yalnızca $T_i$ gruplarıdır. (Oradaki ispat, izomorf olduklarını değil, yalnızca basit olduklarını ve değişmeli olmadıklarını kullanır.) Demek ki $g \in G$ ile eşleme onları permüte eder. $N$'nin bir elemanı her $T_i$'yi kendisine gönderir. $G = NG_x$ olduğundan çarpanların $G$'den gelen her permütasyonu $G_x$'ten de gelir.
:::

::: figure fig:onan-socle {fig=a15-onan-socle width=0.85}
Geçişli bir $N$ normal alt grubu olan ilkel bir $G$ grubunun alt grupları. Çizgiler bir alt gruptan daha büyük olana yukarı doğru gider. Solda $N_x$ ile $N$ arasındaki değişmez bir $J$ grubu, sağda $G_x$ ile $G$ arasındaki $JG_x$ grubunu verirdi. İlkel bir grup için $N_x$ ve $N$'den başka böyle bir $J$ yoktur.
:::

2\. madde, tekrar tekrar kullanacağımız bir araç verir. $G$ ilkel olsun ve $J \le N$ herhangi bir $G_x$-değişmez alt grup olsun. $J$, $N_x$'i içeriyorsa $J = N_x$ ya da $J = N$'dir. $J$, $N_x$'i içermiyorsa yine $JN_x$ grubunu kullanabiliriz. Bu $G_x$-değişmezdir, dolayısıyla $J \le N_x$ ya da $JN_x = N$'dir.

::: pitfall pit:onan-not-maximal (Değişmez alt gruplar arasında maksimal)
Genel olarak $N_x$, $N$'nin maksimal bir alt grubu değildir. Düzenli bir $N$ için $N_x = 1$'dir ve $1$ ancak $N$'nin mertebesi asalsa $N$'de maksimaldir. $\mathbb{F}_5$ üzerindeki düzlem bir örnektir: $V$'nin, mertebesi 5 olan altı alt grubu vardır ve $\mathrm{GL}_2(5)$ bunların hiçbirini yerinde bırakmaz.
:::

$N$'nin geçişli olduğu varsayımı gereklidir. Bu, ilkel bir grubun her $N \ne 1$ normal alt grubu için sağlanır (@thm:prim-normal-transitive). Bir grubun ilkel olduğunu ispatlamak istediğimizde ise önce onu kontrol etmeliyiz.

## Kaidesinin otomorfizmaları içindeki grup

$G$ ilkel olsun ve $N = \operatorname{Soc}(G)$ değişmeli olmasın. @thm:prim-two-minimal gereğince iki durum vardır. Ya $N$ tek minimal normal alt gruptur ya da izomorf iki minimal normal alt grupla $N = M \times C$'dir. İki durumda da $N = T_1 \times \dots \times T_k$'dir ve bütün $T_i$'ler değişmeli olmayan bir $T$ basit grubuna izomorftur. Bölümün geri kalanında $T$ ve $k$'nin anlamı budur.

::: proposition prop:onan-embedding (Kaide grubu denetler) {lean="none: not in Mathlib"}
$G$, kaidesi değişmeli olmayan $N \cong T^k$ olan ilkel bir grup olsun. O zaman $C_G(N) = 1$'dir. Eşleme, $G$'yi $\operatorname{Aut}(N) \cong \operatorname{Aut}(T) \wr S_k$ grubuna gömer. Demek ki $|G| \le |\operatorname{Aut}(T)|^k \, k!$'dir.
:::

::: proof
$N$ tek minimal normal alt grupsa, $N$ değişmeli olmadığından, @thm:prim-two-minimal gereğince $C_G(N) = 1$'dir. $M$ ve $C$ olmak üzere iki tane varsa $C_G(M) = C$ ve $C_G(C) = M$'dir. Demek ki $C_G(N) = C \cap M = 1$'dir. $G \to \operatorname{Aut}(N)$'nin çekirdeği $C_G(N)$'dir. $\operatorname{Aut}(N)$'nin yapısı @thm:gfit-power teoremidir.
:::

Demek ki verilen bir kaide için, $X$ kümesi ne olursa olsun, yalnızca sonlu sayıda grup vardır. 25 hücre örneğinde $\operatorname{Aut}(T) = S_5$ ve $k = 2$'dir ve $G = S_5 \wr S_2$ olabilecek en büyük gruptur.

## Sabitleyenin üç biçimi

$p_i \colon N \to T_i$, $T_i$ çarpanına izdüşüm olsun ve $R_i = p_i(N_x)$ olsun. $N$'nin tek minimal normal alt grup olduğunu varsayalım. O zaman $G$, dolayısıyla $G_x$, $T_1, \dots, T_k$'yi geçişli olarak permüte eder. $N_x$ grubu $G_x$-değişmezdir, bu yüzden $G_x$, $R_1, \dots, R_k$ gruplarını aynı biçimde permüte eder. Dolayısıyla bütün $i$'ler için aynı anda şu üç şeyden biri olur:

- $R_i = 1$. O zaman $N_x = 1$'dir ve $N$ düzenlidir.
- $1 \ne R_i \ne T_i$. O zaman $R_1 \times \dots \times R_k$, $N$'nin, $N$'ye eşit olmayan bir $G_x$-değişmez alt grubudur ve $N_x$'i içerir. @lem:onan-maximal-invariant gereğince $N_x$'e eşittir. Demek ki $N_x$, çarpanların alt gruplarının bir çarpımıdır.
- $R_i = T_i$. O zaman $N_x$ her çarpan üzerine örtendir, ama $N$ değildir.

İkinci biçim, örneğimizdeki $A_4 \times A_4$'tür. Üçüncü biçimde $N_x$, @ex:prim-two-minimal içindeki $A_5 \times A_5$'in köşegeni gibi, çarpanlar boyunca çapraz durur. Sonraki kısım böyle bütün alt grupları betimler.

::: check chk:onan-socle
1. $G = S_4$, 4 nokta üzerinde etki etsin ve $N = V_4$ olsun. $N$'nin hangi alt grupları $G_x$-değişmezdir?
2. $n \ge 5$ nokta üzerinde $G = A_n$ ve $N = G$ olsun. @lem:onan-maximal-invariant lemmasının 2. maddesi bu durumda ne söyler?
3. İlkel bir grubun kaidesi $A_5 \times A_5$'tir. Mertebesi için @prop:onan-embedding önermesinden bir üst sınır verin.
:::
