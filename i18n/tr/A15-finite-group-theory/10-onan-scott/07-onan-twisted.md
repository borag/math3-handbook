---
title: Burulmuş çelenk çarpımlar
source: content/A15-finite-group-theory/10-onan-scott/07-onan-twisted.md
source_hash: "a4dbd7f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sabitleyenin bir biçimi kaldı: $N_x = 1$. İlkel bir grubun $T^k$ kaidesi düzenli olabilir mi? @lem:onan-maximal-invariant gereğince, $T^k$ üzerinde etki eden ve $1$ ile $T^k$ dışında hiçbir alt grubu yerinde bırakmayan bir $K = G_x$ grubu gerekir. Bu çok şey istemektir ve tiplerin yayımlanan ilk listeleri bunun olabileceğini gözden kaçırdı. Kuruluş B. H. Neumann'a dayanır [@neumann1963].

## Kuruluş

Alışılmış çelenk çarpımda bir $K$ grubu $T^k$'nin çarpanlarını yalnızca permüte eder. Şimdi ise $K$'nin, bir çarpanı kendisine gönderen bir elemanı bu çarpan üzerinde bir otomorfizmayla da etki edebilir. Bu otomorfizmaları bir çarpan için önceden veririz.

::: definition def:onan-twisted (Burulmuş çelenk çarpım) {lean="none: not in Mathlib"}
$T$ ve $K$ grup, $L \le K$ ve $\varphi \colon L \to \operatorname{Aut}(T)$ bir homomorfizma olsun. $N$, şunu sağlayan bütün $f \colon K \to T$ fonksiyonlarının kümesi olsun:
$$
f(ab) = \varphi(b)^{-1}(f(a)) \qquad \text{şunların hepsi için: } a \in K, \ b \in L .
$$ {#eq:onan-twisted-functions}
Değerlerin çarpımıyla bir gruptur. $K$ grubu $N$ üzerinde $(a \cdot f)(c) = f(a^{-1}c)$ ile etki eder. $N \rtimes K$ yarı direkt çarpımına, $T$ ile $K$'nin $\varphi$'ye göre **burulmuş çelenk çarpım**ı (twisted wreath product) denir. Bunun için $T \wr_\varphi K$ yazarız. $N$ grubu onun *taban grubudur*.
:::

@eq:onan-twisted-functions koşulu tutarlıdır, çünkü $\varphi(bb')^{-1} = \varphi(b')^{-1}\varphi(b)^{-1}$'dir. $f \in N$ ve $a \in K$ ise $a \cdot f$, $N$'dedir, çünkü $f(a^{-1}cb) = \varphi(b)^{-1}(f(a^{-1}c))$'dir.

$r_1 = 1, r_2, \dots, r_k$, $L$'nin $K$ içindeki $aL$ yan kümelerinin temsilcileri olsun. Bir $f \in N$ fonksiyonunu $f(r_1), \dots, f(r_k)$ değerleri belirler ve bunlar serbestçe seçilebilir. Demek ki $k = |K : L|$ olmak üzere $N \cong T^k$'dir. $T_i$, $r_iL$ yan kümesinin dışında $1$ olan $f \in N$'lerin grubu olsun. O zaman $N = T_1 \times \dots \times T_k$'dir ve $ar_iL = r_jL$ ise $a \in K$, $T_i$'yi $T_j$'ye gönderir. Demek ki $K$, çarpanları $L$'nin yan kümelerini permüte ettiği gibi permüte eder. $f \mapsto f(1)$ dönüşümü $T_1$'den $T$'ye bir izomorfizmadır. $b \in L$ için
$$
(b \cdot f)(1) = f(b^{-1}) = \varphi(b)(f(1)) ,
$$ {#eq:onan-twisted-value}
dolayısıyla $L$, $T_1$ üzerinde $\varphi$ ile etki eder. Bunu @fig:onan-twisted gösterir.

::: figure fig:onan-twisted {fig=a15-onan-twisted width=0.85}
Taban grubunda bir $f$ fonksiyonu. Her sütun bir $r_iL$ yan kümesidir ve en alttaki noktası $r_i$'dir. $r_i$'deki değer serbesttir ve sütundaki öbür değerleri $\varphi$ ile belirler. Bir $a \in K$ elemanı sütunları permüte eder. $L$'nin bir elemanı birinci sütunu kendisine gönderir ve $1$'deki değeri $T$'nin bir otomorfizmasıyla değiştirir.
:::

$\varphi$ aşikârsa $N$'deki fonksiyonlar yan kümeler üzerinde sabittir ve alışılmış çelenk çarpımı elde ederiz. Bu durum ilkel gruplara götürmez, bkz. @exr:onan-trivial-twist.

$G = T \wr_\varphi K$ grubu $K$'nin yan kümeleri üzerinde etki eder. $N$, $K$'nin bir tümleyeni olduğundan noktalara $N$'nin elemanlarıyla ad verebiliriz: $f \in N$ ve $a \in K$ olan $fa$ elemanı $g \in N$'yi $f \, (a \cdot g)$'ye gönderir. Demek ki derece $|T|^k$'dir ve $N$ sol ötelemelerle etki eder.

## Ne zaman ilkeldir

::: theorem thm:onan-twisted (İlkel burulmuş çelenk çarpımlar) {lean="none: not in Mathlib"}
$T$, sonlu ve değişmeli olmayan bir basit grup olsun.

1. $k = |K : L|$ ile $G = T \wr_\varphi K$ olsun. $G$'nin $K$'nin yan kümeleri üzerindeki etkisinde $N \cong T^k$ taban grubu düzenlidir. Etki ancak ve ancak $\ker \varphi$, $K$'nin $1$'den başka hiçbir normal alt grubunu içermiyorsa sadıktır.
2. 1\. maddede $L$'nin $K$'nin maksimal bir alt grubu olduğunu ve $\operatorname{Inn}(T) \le \varphi(L)$ olduğunu varsayalım. O zaman etki ancak ve ancak $\varphi$, bir $K \to \operatorname{Aut}(T)$ homomorfizmasının kısıtlanışı değilse ilkeldir.
3. Tersine, $G$, düzenli bir $N = T_1 \times \dots \times T_k$ normal alt grubuyla $X$ üzerinde geçişli olarak etki etsin; burada bütün $T_i$'ler $T$'ye izomorf olsun ve $G$ onları geçişli olarak permüte etsin. $x \in X$, $K = G_x$ ve $L = N_K(T_1)$ olsun. $\varphi \colon L \to \operatorname{Aut}(T_1)$ eşlemeyle etki olsun. O zaman $G$'den $T_1 \wr_\varphi K$'ye, $N$'yi taban grubuna gönderen ve $K$ üzerinde birim dönüşüm olan bir izomorfizma vardır. Bu izomorfizmayla $X$ üzerindeki ve $K$'nin yan kümeleri üzerindeki etkiler denktir.
:::

::: proof
1. $N$'nin sol ötelemelerle etki ettiğini gördük, bu yüzden düzenlidir. Etkinin $R$ çekirdeği $K$'nin içindedir ve her $g \in N$'yi sabit bırakır. Demek ki $R = C_K(N)$'dir. Bir $a \in R$ elemanı $T_1$'i kendisine gönderir, bu yüzden $a \in L$ ve @eq:onan-twisted-value gereğince $a \in \ker \varphi$ olur. Demek ki $R$, $K$'nin $\ker \varphi$ içindeki bir normal alt grubudur. Tersine, $R_0 \le \ker \varphi$ ile $R_0 \trianglelefteq K$ olsun. $a \in R_0$ ve $c \in K$ için $a^{-1}c = c \cdot c^{-1}a^{-1}c$ ve $c^{-1}a^{-1}c \in \ker \varphi$'dir. Demek ki bütün $f \in N$'ler için $f(a^{-1}c) = f(c)$'dir ve $a$ birim dönüşüm olarak etki eder.

2. @lem:onan-maximal-invariant gereğince $N$'nin $K$-değişmez $J$ alt gruplarını ararız. $J \ne 1$ böyle bir alt grup ve $J(1) = \{f(1) : f \in J\}$ olsun. @eq:onan-twisted-value gereğince $\varphi(L)$, $T$'nin $J(1)$ alt grubunu kendisine gönderir. $\varphi(L)$, $\operatorname{Inn}(T)$'yi içerdiğinden $J(1)$, $T$'de normaldir. $J(1) = 1$ ise bütün $f \in J$ ve $a \in K$'ler için $f(a) = (a^{-1} \cdot f)(1) = 1$'dir, dolayısıyla $J = 1$ olur. Demek ki $J(1) = T$'dir. $K$ çarpanları geçişli olarak permüte ettiğinden $J$, $T_1, \dots, T_k$'nin bir alt direkt çarpımıdır. @lem:onan-scott gereğince, çarpanların bir bölüntüsü için tam köşegen alt grupların bir çarpımıdır. Bölüntü tektir, bu yüzden $K$ onu korur. $L$ maksimal olduğundan $K$, $k \ge 2$ olmak üzere $k$ çarpan üzerinde ilkeldir. Demek ki iki durum vardır. Her blok tek bir çarpansa $J = N$'dir. Yalnızca bir blok varsa $J$ bir tam köşegen alt gruptur. Bu ikinci durumun ancak ve ancak $\varphi$, $K$'ye genişliyorsa ortaya çıktığını gösterelim.

$J$, $K$-değişmez bir tam köşegen alt grup olsun. O zaman $f \mapsto f(1)$ bir $J \to T$ izomorfizmasıdır. Demek ki $a \in K$ için $T$'nin, bütün $f \in J$'ler için $\psi(a)(f(1)) = (a \cdot f)(1)$ olan bir $\psi(a)$ otomorfizması vardır. $\psi \colon K \to \operatorname{Aut}(T)$ dönüşümü bir homomorfizmadır ve @eq:onan-twisted-value gereğince $b \in L$ için $\psi(b) = \varphi(b)$'dir. Tersine, $\psi \colon K \to \operatorname{Aut}(T)$, $\varphi$'yi genişleten bir homomorfizma olsun. $t \in T$ için $f_t(a) = \psi(a)^{-1}(t)$ olsun. O zaman $b \in L$ için $f_t(ab) = \varphi(b)^{-1}(f_t(a))$'dır, bu yüzden $f_t \in N$ olur. Ayrıca
$$
(c \cdot f_t)(a) = \psi(c^{-1}a)^{-1}(t) = \psi(a)^{-1}(\psi(c)(t)) = f_{\psi(c)(t)}(a) .
$$ {#eq:onan-invariant-diagonal}
Demek ki bütün $f_t$'lerin grubu $K$-değişmezdir. $T$'ye izomorftur, bu yüzden $1$ değildir; $k \ge 2$ olduğundan $N$ de değildir.

3. $N$ düzenli olduğundan $G = NK$ ve $N \cap K = 1$'dir. $p_1 \colon N \to T_1$ izdüşüm olsun. $n \in N$ için $f_n \colon K \to T_1$'i $f_n(a) = p_1(a^{-1}na)$ ile tanımlayın. Bir $b \in L$ elemanı $T_1$'i kendisine gönderir ve öbür çarpanları permüte eder, bu yüzden $m \in N$ için $p_1(b^{-1}mb) = b^{-1}p_1(m)b$'dir. $m = a^{-1}na$ ile bu, $f_n(ab) = \varphi(b)^{-1}(f_n(a))$ verir. Demek ki $f_n$, $T_1 \wr_\varphi K$'nin $N'$ taban grubundadır. $n \mapsto f_n$ dönüşümü bir homomorfizmadır. $f_n = 1$ ise her $a \in K$ için $n$'nin $aT_1a^{-1}$'deki bileşeni $1$'dir. $G = NK$ olduğundan ve $N$ her çarpanı normallediğinden $K$ çarpanları geçişli olarak permüte eder. Demek ki $n = 1$'dir. Yörünge-sabitleyen teoremi gereğince $|K : L| = k$'dir, dolayısıyla $|N'| = |T|^k = |N|$'dir ve $n \mapsto f_n$ bir $N \to N'$ izomorfizmasıdır. $c \in K$ için
$$
f_{cnc^{-1}}(a) = p_1(a^{-1}cnc^{-1}a) = f_n(c^{-1}a) = (c \cdot f_n)(a) .
$$
Demek ki $G = N \rtimes K$'den $N' \rtimes K$'ye $na \mapsto f_na$ dönüşümü bir izomorfizmadır. $x$'in $K$ sabitleyenini $K$'ye gönderir ve @prop:prim-cosets gereğince etkiler denktir.
:::

2\. maddede $L$ ve $\varphi(L)$ üzerine koşullar varsayımdır. İlkel her burulmuş çelenk çarpımın birincisini sağladığını iddia etmiyoruz. $L$, $K$'de maksimal değilse daha büyük bloklu bölüntüler ortaya çıkabilir ve daha çok değişmez alt grubu test etmek gerekir.

2\. madde $N$'nin bütün kaide olduğunu da söylemez. $k \ge 2$ ile $K = T \wr S_k$ olsun ve $T_1$, $K$'nin taban grubunun birinci çarpanı olsun. $L = N_K(T_1)$ ve $\varphi$, $L$'nin $T_1$ üzerindeki etkisi olsun. O zaman $T \wr_\varphi K$, 2. madde gereğince ilkeldir, ama kaidesinin $T^{2k}$ olduğu gösterilebilir.

::: definition def:onan-twisted-type (Burulmuş çelenk tipi) {lean="none: not in Mathlib"}
Kaidesi, değişmeli olmayan bir $T$ basit grubu ve $k \ge 2$ ile düzenli bir $N \cong T^k$ grubu olan ilkel bir grup *burulmuş çelenk tiplidir*.
:::

Böyle bir grubun yalnızca bir minimal normal alt grubu vardır. İki tane olsaydı çarpımları olan $N$'nin mertebesi $|X|^2$ olurdu ve $N$ düzenli olmazdı. Demek ki $G$ çarpanları geçişli olarak permüte eder ve 3. madde $G$'nin bir burulmuş çelenk çarpım olduğunu gösterir.

::: example ex:onan-twisted-a6 ($A_6$ ve $A_5$ ile kurulan grup)
$T = A_5$, $K = A_6$ olsun ve $L \cong A_5$, $6$ noktasının sabitleyeni olsun. $\varphi(b) = c_b$, $T = L$ üzerinde $b \in L$ ile eşleme olsun. Varsayımları kontrol edelim. $A_6$, 6 nokta üzerinde ilkel olduğundan $L$ grubu $K$'de maksimaldir. $\varphi(L) = \operatorname{Inn}(T)$ ve $\ker \varphi = 1$'dir. Bir $\psi \colon A_6 \to \operatorname{Aut}(A_5)$ homomorfizmasının çekirdeği $1$ ya da $A_6$'dır. Çekirdek $1$ değildir, çünkü $\operatorname{Aut}(A_5)$'in yalnızca 120 elemanı vardır. Demek ki $\psi$ aşikârdır ve $\varphi$'yi genişletmez. Dolayısıyla $G = A_5 \wr_\varphi A_6$ ilkeldir. Etki 1. madde gereğince sadıktır.

$N$ taban grubu bütün kaide midir? $K$ çarpanları geçişli olarak permüte ettiğinden $N$ bir minimal normal alt gruptur. İkinci bir tane olsaydı @thm:prim-two-minimal gereğince $|G| \ge |N|^2 = 60^{12}$ olurdu. Ama $|G| = 60^6 \cdot 360$'tır. Demek ki $N$ kaidedir ve $G$ burulmuş çelenk tiplidir. Derecesi ve mertebesi şunlardır:
$$
60^6 = 46656000000 \qquad \text{ve} \qquad 60^6 \cdot 360 = 16796160000000 .
$$ {#eq:onan-smallest-twisted}
Program bu grupta noktaları olmadan çarpma yapar. `TestTwisted` testi tanımın kurallarını rastgele elemanlar için kontrol eder.
:::

```go file=examples/A15/onan/twisted.go region=twisted
// Value returns f(c) for any c in K. It writes c = rb with b in L.
func (w *TwistedWreath) Value(f []int, c int) int {
    i := w.at[c]
    b := w.K.Mul(w.K.Inv(w.reps[i]), c)
    return w.phi[b].Inv()[f[i]]
}

// Act returns the function c -> f(a^{-1}c).
func (w *TwistedWreath) Act(a int, f []int) []int {
    out := make([]int, len(f))
    for i, r := range w.reps {
        out[i] = w.Value(f, w.K.Mul(w.K.Inv(a), r))
    }
    return out
}

// Mul returns the product (f, a)(g, b) = (f * a(g), ab).
func (w *TwistedWreath) Mul(x, y Elem) Elem {
    g := w.Act(x.A, y.F)
    for i := range g {
        g[i] = w.T.Mul(x.F[i], g[i])
    }
    return Elem{g, w.K.Mul(x.A, y.A)}
}
```

## Düzenli bir kaide altı çarpan gerektirir

Örnekte $k = 6$'dır. Şimdi, [[schreier-conjecture|Schreier sanısını]] kullanabiliyorsak, daha az çarpanın olanaksız olduğunu gösteriyoruz. Aynı akıl yürütme Kısım 10.4'ün sorusunu bir çarpan için cevaplar.

::: proposition prop:onan-inner (Düzenli kaideler) {lean="none: not in Mathlib"}
Schreier sanısını, yani her sonlu $T$ basit grubu için $\operatorname{Out}(T)$'nin çözülebilir olduğunu varsayın. $G \le \operatorname{Sym}(X)$ ilkel olsun ve $N = \operatorname{Soc}(G) = T_1 \times \dots \times T_k$'nin değişmeli olmadığını ve düzenli olduğunu varsayalım. $K = G_x$, $L = N_K(T_1)$ ve $\varphi \colon L \to \operatorname{Aut}(T_1)$ eşlemeyle etki olsun. O zaman $\operatorname{Inn}(T_1) \le \varphi(L)$ ve $k \ge 6$'dır.
:::

$\varphi(L)$, $1$'den başka iç otomorfizma içermiyorsa sanı $\varphi(L)$'yi çözülebilir kılar. O zaman aralarında asal etki, değişmez bir Sylow alt grubu verir ve ilkel bir grup buna izin vermez. Bundan sonra, bir nokta sabitleyeninde $T$'yi içermesi için bir permütasyon grubunun ne kadar büyük olması gerektiğini sayarız.

::: proof
@def:onan-twisted-type tanımından sonra gördüğümüz gibi, düzenli bir kaide, $k = 1$ için de, $G$'nin bir minimal normal alt grubudur. Demek ki $K$ çarpanları geçişli olarak permüte eder.

*Adım 1: $T_1$'in $\varphi(L)$-değişmez alt grupları yalnızca $1$ ve $T_1$'dir.* $R$ bir başkası olsun. $a \in K$ için $aRa^{-1}$ grubu yalnızca $aL$ yan kümesine bağlıdır. Bu $k$ grubun çarpımı $N$'nin $K$-değişmez bir alt grubudur ve ne $1$ ne $N$'dir. Bu, @lem:onan-maximal-invariant lemmasının 3. maddesiyle çelişir.

*Adım 2: $\operatorname{Inn}(T_1) \le \varphi(L)$.* $A = \varphi(L)$ olsun. $c_t \in A$ olan bütün $t \in T_1$'lerin kümesi, @eq:gfit-inner-conjugate gereğince, $A$-değişmez bir alt gruptur. Demek ki $T_1$ ya da $1$'dir. Birinci durumda ispat biter. $1$ olduğunu varsayalım. O zaman $A \cap \operatorname{Inn}(T_1) = 1$'dir, bu yüzden $A$, $\operatorname{Out}(T_1)$'in bir alt grubuna izomorftur. Schreier sanısı gereğince $A$ çözülebilirdir. $A \ne 1$'dir, çünkü $A = 1$ için $T_1$'in her alt grubu değişmezdir.

$M$, $A$'nın bir minimal normal alt grubu olsun. Çözülebilirdir, bu yüzden bir $r$ asalı için bir $r$-gruptur (@thm:prim-minimal-normal, @lem:solv-simple). $M$, $A$'da normal olduğundan $C = C_{T_1}(M)$ grubu $A$-değişmezdir. $M \ne 1$ olduğundan $T_1$ değildir. Demek ki $C = 1$'dir. $M$ $r$-grubu $T_1$ kümesi üzerinde etki eder ve sabit noktalarının sayısı $|C| = 1$'dir. @prop:act-fixed-points-mod-p gereğince $|T_1| \equiv 1 \pmod r$'dir. Demek ki $r$, $|T_1|$'i bölmez ve $M$'nin $T_1$ üzerindeki etkisi aralarında asaldır.

$s$, $|T_1|$'in bir asal böleni olsun. @thm:schz-coprime-action teoreminin 1. maddesi gereğince $T_1$'in $M$-değişmez bir $S$ Sylow $s$-alt grubu vardır ve $C$ böyle bütün alt grupları geçişli olarak permüte eder. $C = 1$ olduğundan yalnızca bir tane vardır. $a \in A$ için $a(S)$ grubu bir Sylow $s$-alt grubudur ve $aMa^{-1} = M$ altında değişmezdir. Demek ki $a(S) = S$'dir. Dolayısıyla $S$, $A$-değişmezdir. $1$ değildir; $T_1$ de değildir, çünkü değişmeli olmayan bir basit grup bir $s$-grup değildir. Bu, Adım 1 ile çelişir.

*Adım 3: $K$'nin bütün $T_i$'leri normalleyen elemanlarının $B$ grubu çözülebilirdir.* Bir $b \in B$ elemanı her $T_i$ üzerinde bir otomorfizmayla etki eder. Bu, bir $B \to \operatorname{Out}(T_1) \times \dots \times \operatorname{Out}(T_k)$ homomorfizması verir. $b$ bunun çekirdeğinde olsun. O zaman $b$, $T_i$ üzerinde bir $t_i \in T_i$ ile eşleme olarak etki eder. $n = t_1 \cdots t_k$ ile $n^{-1}b$ elemanı $N$'yi merkezler ve @prop:onan-embedding gereğince $C_G(N) = 1$'dir. Demek ki $b = n \in N \cap K = 1$'dir. Dolayısıyla $B$, $\operatorname{Out}(T_i)$ gruplarının bir çarpımının bir alt grubuna izomorftur ve sanı gereğince çözülebilirdir.

*Adım 4: $k \ge 6$.* Adım 2 gereğince $L$'nin bir bölüm grubunun $T_1$'e izomorf bir alt grubu vardır, bu yüzden $L$ çözülebilir değildir. Ayrıca $B \le L$'dir ve Adım 3 gereğince $L/B$ çözülebilir değildir (@thm:solv-closure). $L/B$ grubu $T_1, \dots, T_k$ çarpanları üzerinde sadık olarak etki eder ve $T_1$'i sabit bırakır. Demek ki $S_{k-1}$'in bir alt grubudur. @thm:solv-sn gereğince $m \le 4$ olan $S_m$ grupları çözülebilirdir. Dolayısıyla $k - 1 \ge 5$'tir.
:::

Demek ki Schreier sanısı altında burulmuş çelenk tipli ilkel bir grubun derecesi en az $60^6$'dır, çünkü $60$, değişmeli olmayan bir basit grubun en küçük mertebesidir (@prop:syl-not-simple). @ex:onan-twisted-a6 gereğince bu sınıra ulaşılır. $k = 1$ durumu da dışlanır: hemen hemen basit tipli ilkel bir grubun kaidesi düzenli değildir.

$N$'nin bütün kaide olduğu varsayımı gereklidir. 60 nokta üzerindeki $A_5 \times A_5$'te iki çarpanın her biri düzenli bir minimal normal alt gruptur ve her biri tek bir basit gruptur.

::: check chk:onan-twisted
1. @def:onan-twisted tanımında $\varphi(b) = c_b$ ile $T = A_5$, $K = S_5$ ve $L = A_5$ alın. $60^2$ nokta üzerindeki etki neden ilkel değildir?
2. $T$ ve $L$, @ex:onan-twisted-a6 örneğindeki gibi olsun, ama $K = A_7$ ve $L$ iki noktanın sabitleyeni olsun. $L$, $K$'de maksimal midir?
3. @prop:onan-inner ispatı $G$'nin ilkel olduğunu nerede kullanır?
:::
