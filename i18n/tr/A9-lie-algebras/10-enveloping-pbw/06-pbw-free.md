---
title: "Serbest Lie cebirleri"
source: content/A9-lie-algebras/10-enveloping-pbw/06-pbw-free.md
source_hash: "dea8268e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuruluş

Bir $X$ kümesi üzerindeki serbest Lie cebiri, $X$'in elemanlarının parantezlerini içerir ve aksiyomların zorunlu kıldıkları dışında hiçbir bağıntısı yoktur. $B_1 = X$ olsun ve $m \ge 2$ için $B_m$, $u \in B_p$, $v \in B_q$ ve $p + q = m$ olan bütün $(u, v)$ ikililerinin kümesi olsun. $B_m$'nin bir elemanı $m$ yapraklı bir ikili ağaçtır ve her yaprak $X$'in bir elemanını taşır (@fig:pbw-brackets). $N(X)$, tabanı $\bigcup_m B_m$ olan vektör uzayı ve taban elemanları üzerinde $u \cdot v = (u, v)$ olsun. Bu, $N(X)$ üzerinde birleşmeli olmayan, çift doğrusal bir çarpıma genişler.

::: definition def:pbw-free (Serbest Lie cebiri)
$R$, $N(X)$'in,
$$ a \cdot a , \qquad a \cdot (b \cdot c) + b \cdot (c \cdot a) + c \cdot (a \cdot b) \qquad (a, b, c \in N(X)) $$ {#eq:pbw-free-relators}
elemanlarından, $N(X)$'in elemanlarıyla soldan ya da sağdan herhangi sayıda çarpmayla ortaya çıkan bütün elemanların gerdiği alt uzayı olsun. Parantezi $[a + R, b + R] = a \cdot b + R$ olan $\mathcal{L}(X) = N(X)/R$ bölüm cebirine $X$ üzerindeki **serbest Lie cebiri** (free Lie algebra) denir.
:::

::: lean def:pbw-free
:::

$R$, $N(X)$ ile çarpma altında kapalı olduğundan parantez iyi tanımlıdır. @eq:pbw-free-relators elemanları $R$'de olduğundan parantez alternedir ve Jacobi özdeşliğini sağlar. Demek ki $\mathcal{L}(X)$ bir Lie cebiridir ve onu $X$'in elemanlarının sınıfları üretir.

Derece korunur. $N_m$, $B_m$'nin gerdiği uzay olsun. $a_i \in N_i$ olmak üzere $a = \sum_i a_i$ için $a \cdot a$, $a_i \cdot a_i$'lerin ve $i < j$ olan $a_i \cdot a_j + a_j \cdot a_i$'lerin toplamıdır. Burada $a_i \cdot a_j + a_j \cdot a_i = (a_i + a_j)^2 - a_i^2 - a_j^2$, $R$'de ve $N_{i+j}$'dedir. Jacobi toplamı $a$, $b$, $c$'nin her birinde doğrusaldır. $N(X)$'in bir elemanıyla çarpma, onun homojen parçalarıyla çarpmaların bir toplamıdır. Demek ki $R$'yi homojen elemanlar gerer ve
$$ \mathcal{L}(X) = \bigoplus_{m \ge 1} \mathcal{L}_m(X) , \qquad [\mathcal{L}_p(X), \mathcal{L}_q(X)] \subseteq \mathcal{L}_{p+q}(X) , $$ {#eq:pbw-free-grading}
burada $\mathcal{L}_m(X)$, $N_m$'nin görüntüsüdür. $X$ sonlu ise her $B_m$ sonludur, dolayısıyla her $\mathcal{L}_m(X)$ sonlu boyutludur.

::: figure fig:pbw-brackets {fig=a9-pbw-brackets width=0.95}
İkili ağaçlar olarak $x$ ve $y$'nin parantezleri. Sekiz ağaç, $\mathcal{L}(\{x, y\})$'nin $1$'den $4$'e kadar dereceli parçalarının bir tabanını verir. Ağaçların sayıları $2$, $1$, $2$, $3$'tür.
:::

::: proposition prop:pbw-free-universal (Evrensel özellik)
$M$ bir Lie cebiri ve $g \colon X \to M$ herhangi bir dönüşüm olsun. Her $x \in X$ için $x$'in sınıfını $g(x)$'e gönderen tek bir $\mathcal{L}(X) \to M$ Lie cebiri homomorfizması vardır.
:::

::: proof
$G$'yi ağaçlar üzerinde, yaprak sayısı üzerinde tümevarımla $G(x) = g(x)$ ve $G((u, v)) = [G(u), G(v)]$ ile tanımlayın ve onu doğrusal olarak $N(X)$'e genişletin. O zaman $G(a \cdot b) = [G(a), G(b)]$'dir. $M$'nin aksiyomları $G$'nin @eq:pbw-free-relators elemanlarını $0$'a gönderdiğini söyler. Demek ki $R$'nin tamamını $0$'a gönderir ve $\mathcal{L}(X)$ üzerinde bir homomorfizma verir. $X$, $\mathcal{L}(X)$'i ürettiğinden bu, biricik homomorfizmadır.
:::

::: lean prop:pbw-free-universal
:::

## Serbest birleşmeli cebirin içinde

Bu tanımda bir elemanın ne zaman $0$ olduğunu görmek zordur. PBW teoremi daha iyi bir resim verir. $k\langle X \rangle$ serbest cebirinde (@def:talg-free-algebra) kelimeler bir taban oluşturur, dolayısıyla orada hesap yapabiliriz.

::: theorem thm:pbw-free-envelope (Serbest bir Lie cebirinin zarf cebiri)
1. Her $x \in X$ için $x$'in sınıfını $x$'e gönderen bir $U(\mathcal{L}(X)) \cong k\langle X \rangle$ cebir izomorfizması vardır.
2. $\mathcal{L}(X)$ serbest Lie cebiri, parantezi $[u, v] = uv - vu$ olan $k\langle X \rangle$ Lie cebirinin $X$ ile üretilen alt cebirine izomorftur.
:::

::: proof
1. @prop:pbw-free-universal gereğince $x \mapsto x$ olan bir $j \colon \mathcal{L}(X) \to k\langle X \rangle$ Lie cebiri homomorfizması vardır. @thm:pbw-universal gereğince bu, bir $F \colon U(\mathcal{L}(X)) \to k\langle X \rangle$ cebir homomorfizmasına genişler. Öteki yönde, $k\langle X \rangle$, tabanı $X$ olan uzayın tensör cebiridir. Demek ki @thm:talg-universal gereğince $x \mapsto \iota(x)$ olan bir $G \colon k\langle X \rangle \to U(\mathcal{L}(X))$ homomorfizması vardır. $U(\mathcal{L}(X))$ cebirini $\iota(\mathcal{L}(X))$ üretir. $\iota$ bir Lie cebiri homomorfizması olduğundan onu $x \in X$ olan $\iota(x)$ elemanları üretir. Hem $G \circ F$ hem de $F \circ G$ üreteçleri sabit bırakır, dolayısıyla birim dönüşümdürler.
2. $j = F \circ \iota$'dır. Burada $\iota$, @cor:pbw-injective gereğince birebirdir ve $F$ birebir örtendir. Demek ki $j$ birebirdir. Görüntüsü $X$ ile üretilen alt cebirdir.
:::

::: lean thm:pbw-free-envelope
:::

Demek ki $[x, [x, y]]$'yi $k\langle x, y \rangle$'nin $xxy - 2xyx + yxx$ elemanı olarak okuyabiliriz.

::: example ex:pbw-degree-four (İki harfte dördüncü derece)
$w = [x, y]$ koyalım. Jacobi özdeşliği gereğince
$$ [x, [y, w]] - [y, [x, w]] = [[x, y], w] = [w, w] = 0 . $$
Demek ki $\mathcal{L}_4$'ü $[x, [x, w]]$, $[y, [x, w]]$ ve $[y, [y, w]]$ gerer: $u, v$'nin derecesi $2$ olan bir $[u, v]$ parantezi $0$'dır ve $3$. derecede yalnızca $[x, w]$ ve $[y, w]$ vardır. Üçünde farklı sayıda $x$ harfi vardır. Hiçbiri $0$ değildir: $xxxy$, $xxyy$ ve $xyyy$'nin bunlardaki katsayıları, bu sırayla, $1$, $-1$ ve $1$'dir. Demek ki $\dim \mathcal{L}_4 = 3$'tür.
:::

## Witt formülü

$X$'in $n$ elemanı olsun ve $\ell_m = \dim \mathcal{L}_m(X)$ olsun. Sıralı tek terimlileri saymak bütün $\ell_m$'leri verir. $\mu(d)$ Möbius fonksiyonu, $d$, $s$ farklı asalın bir çarpımı olduğunda $(-1)^s$, dolayısıyla $\mu(1) = 1$, bir asalın karesi $d$'yi böldüğünde ise $0$'dır.

::: proposition prop:pbw-witt (Witt formülü) {lean="none: needs the PBW theorem for free Lie algebras and Möbius inversion; Mathlib does not state Witt's formula"}
Herhangi bir $k$ cismi üzerinde, $X$'in $n \ge 1$ elemanı olsun. Tam sayı katsayılı kuvvet serilerinde şu eşitlik geçerlidir:
$$ \prod_{d \ge 1} \frac{1}{(1 - t^d)^{\ell_d}} = \frac{1}{1 - nt} . $$ {#eq:pbw-witt-product}
Her $m \ge 1$ için şunlar geçerlidir:
$$ \sum_{d \mid m} d\,\ell_d = n^m \qquad \text{ve} \qquad \ell_m = \frac1m \sum_{d \mid m} \mu(d)\, n^{m/d} . $$ {#eq:pbw-witt}
:::

::: proof
*Çarpım.* Her $\mathcal{L}_d(X)$'in bir tabanını seçin. Bunlar birlikte $\mathcal{L}(X)$'in bir tabanını oluşturur ve onu herhangi bir biçimde sıralarız. @thm:pbw-theorem gereğince sıralı tek terimliler $U(\mathcal{L}(X))$'in bir tabanıdır. $k\langle X \rangle$ ile olan izomorfizma, $\mathcal{L}_d(X)$'in bir elemanını, uzunluğu $d$ olan kelimelerin bir bileşimine gönderir. Demek ki çarpanlarının derecelerinin toplamı $m$ olan sıralı tek terimliler, uzunluğu $m$ olan kelimelerin gerdiği uzayın bir tabanını oluşturur. Bu uzayın boyutu $n^m$'dir ve bu, @eq:pbw-witt-product eşitliğinin sağ tarafında $t^m$'nin katsayısıdır (@prop:talg-hilbert-series ile karşılaştırın). Sıralı bir tek terimliyi, her $b$ taban elemanının $a_b \ge 0$ üssü belirler. Demek ki bu tek terimlilerin sayısı, $t^m$'nin şu çarpımdaki katsayısıdır:
$$ \prod_b (1 + t^{\deg b} + t^{2 \deg b} + \cdots) = \prod_{d \ge 1} \frac{1}{(1 - t^d)^{\ell_d}} . $$
Bu katsayı için yalnızca $d \le m$ olan sonlu sayıdaki çarpan önemlidir.

*Bölenler üzerinden toplam.* Sabit terimi $1$ olan bir $F$ kuvvet serisi için $D(F) = tF'/F$ olsun. O zaman $D(FG) = D(F) + D(G)$'dir. $D(1/(1 - t^d)) = d\,t^d/(1 - t^d)$'dir. $D$'yi @eq:pbw-witt-product eşitliğine uygulayın. $t^{m+1}$ modülünde yalnızca $d \le m$ olan çarpanlar önemlidir, dolayısıyla
$$ \sum_{d \ge 1} \ell_d\, d\,(t^d + t^{2d} + t^{3d} + \cdots) = nt + n^2t^2 + n^3t^3 + \cdots . $$
Solda $t^m$'nin katsayısı, $m$'nin $d$ bölenleri üzerinden $d\,\ell_d$'lerin toplamıdır.

*Tersine çevirme.* $s$ farklı asal çarpanı olan $r > 1$ için $\sum_{d \mid r} \mu(d) = \sum_{i=0}^{s} \binom si (-1)^i = (1 - 1)^s = 0$'dır. $r = 1$ için toplam $1$'dir. Demek ki
$$ \sum_{d \mid m} \mu(d)\, n^{m/d} = \sum_{d \mid m} \mu(d) \sum_{e \mid m/d} e\,\ell_e = \sum_{e \mid m} e\,\ell_e \sum_{d \mid m/e} \mu(d) = m\,\ell_m . $$
:::

$n = 2$ için bu $\ell_4 = \tfrac14(16 - 4) = 3$ ve $\ell_6 = \tfrac16(64 - 8 - 4 + 2) = 9$ verir. $1$'den $6$'ya kadar derecelerdeki boyutlar $2, 1, 2, 3, 6, 9$'dur (@fig:pbw-free-dims).

::: figure fig:pbw-free-dims {fig=a9-pbw-free-dims width=0.8}
İki harf üzerindeki serbest Lie cebirinin homojen parçalarının $m = 1, \dots, 6$ için $\ell_m$ boyutları. Her çubuğun altında, $m$'nin $d$ bölenleri üzerinden $d\,\ell_d$ sayılarının toplamı durur ve bu toplam $2^m$'dir.
:::

@eq:pbw-witt içindeki birinci formül $\ell_m$'leri, $\mu$ olmadan birbiri ardına bulur.

::: algorithm alg:pbw-witt (Serbest bir Lie cebirinin boyutları)
Girdi: harflerin $n$ sayısı ve bir $T$ sınırı. Çıktı: $\ell_1, \dots, \ell_T$.

1. $m = 1, \dots, T$ için $r = n^m$ ile başlayın.
2. $m$'nin her $d < m$ böleni için $r$'den $d\,\ell_d$ çıkarın.
3. $\ell_m = r/m$ koyun.
:::

```go file=examples/A9/pbw/pbw.go region=witt
l := make([]*big.Int, top+1)
power := big.NewInt(1)
for m := 1; m <= top; m++ {
    power.Mul(power, big.NewInt(n)) // n^m, the number of words
    rest := new(big.Int).Set(power)
    for d := 1; d < m; d++ {
        if m%d == 0 { // take away d l_d for the proper divisors
            rest.Sub(rest, new(big.Int).Mul(big.NewInt(int64(d)), l[d]))
        }
    }
    l[m] = rest.Div(rest, big.NewInt(int64(m)))
}
return l
```

::: check chk:pbw-free
1. $X$'in tek bir elemanı olduğunda $\mathcal{L}(X)$ nedir?
2. $n = 3$ için $\ell_1, \ell_2, \ell_3$'ü bulun.
3. $[y, [x, y]]$'yi $k\langle x, y \rangle$'deki kelimelerin bir bileşimi olarak yazın.
:::
