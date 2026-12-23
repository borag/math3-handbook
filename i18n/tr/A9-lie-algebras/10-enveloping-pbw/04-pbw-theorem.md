---
title: "Poincaré-Birkhoff-Witt teoremi"
source: content/A9-lie-algebras/10-enveloping-pbw/04-pbw-theorem.md
source_hash: "ff44c08a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teoremin ifadesi

$(x_i)_{i \in I}$, $L$'nin bir tabanı olsun ve $I$ indis kümesi üzerinde bir tam sıralama seçin. Her vektör uzayının bir tabanı ve her kümenin bir tam sıralaması vardır, dolayısıyla bu her Lie cebiri için, sonsuz boyutta da mümkündür. Sıralı bir tek terimli, taban elemanlarının $U(L)$'deki
$$ x_{i_1}x_{i_2} \cdots x_{i_p} \qquad \text{burada } i_1 \le i_2 \le \dots \le i_p , \quad p \ge 0 , $$ {#eq:pbw-ordered}
biçiminde bir çarpımıdır; burada $x_i$, $\iota(x_i)$ yerine yazılmıştır. $p = 0$ için bu $1$'dir.

::: theorem thm:pbw-theorem (Poincaré-Birkhoff-Witt) {lean="none: Mathlib has no Poincaré Birkhoff Witt theorem in v4.36.0"}
$L$, bir $k$ cismi üzerinde, herhangi bir boyutta bir Lie cebiri olsun.

1. @prop:pbw-surjection önermesindeki $\varphi \colon S(L) \to \operatorname{gr} U(L)$ homomorfizması bir izomorfizmadır.
2. $L$'nin her $(x_i)_{i \in I}$ tabanı ve $I$ üzerindeki her tam sıralama için, sıralı tek terimliler $U(L)$'nin bir tabanını oluşturur. $p \le m$ olanlar $U_m(L)$'nin bir tabanını oluşturur.
:::

Bu, **Poincaré-Birkhoff-Witt teoremi** (Poincaré-Birkhoff-Witt theorem) ya da PBW teoremidir. @prop:pbw-surjection sayesinde sıralı tek terimlilerin uzayı gerdiğini biliyoruz. Bağımsız olduklarını görmek için onları polinom cebiri üzerinde etki ettiririz.

## Polinomlar üzerinde bir modül

$z_i$, $x_i$'nin $S = S(L)$'deki görüntüsü olsun. O zaman $S$, $i \in I$ olan $z_i$ değişkenlerinin polinom cebiridir. (Sonlu bir taban için bu, @thm:talg-polynomials teoreminin ikinci iddiasıdır ve aynı ispat her $I$ için işler.) $i_1 \le \dots \le i_p$ olan bir $M = (i_1, \dots, i_p)$ dizisi için $z_M = z_{i_1} \cdots z_{i_p}$ ve $|M| = p$ olsun. $z_M$'ler $S$'nin bir tabanını oluşturur. $i \le i_1$ olduğunda ve $M$ boş olduğunda da $i \le M$ yazarız. $S_p$, $|M| \le p$ olan $z_M$'lerin gerdiği uzay olsun.

::: lemma lem:pbw-module-on-s (Polinomlar üzerindeki etki) {lean="none: a step in the proof of the PBW theorem, which Mathlib does not have"}
$S$ üzerinde şunları sağlayan bir $L$-modül yapısı vardır:
$$ x_i \cdot z_M = z_iz_M \quad \text{eğer } i \le M , \qquad x_i \cdot z_M - z_iz_M \in S_p \quad \text{şunlar için: her } i \text{ ve } |M| = p . $$ {#eq:pbw-action}
:::

::: proof
$p$ üzerinde tümevarımla, şu koşulları sağlayan, çift doğrusal tek bir $L \times S_p \to S_{p+1}$, $(x, s) \mapsto x \cdot s$ dönüşümü olduğunu gösteririz:

1. $(A_p)$: $i \le M$ ve $|M| \le p$ için $x_i \cdot z_M = z_iz_M$;
2. $(B_p)$: her $i$ ve $|M| = q \le p$ olan her $M$ için $x_i \cdot z_M - z_iz_M \in S_q$;
3. $(C_p)$: her $i, j$ ve $|N| \le p - 1$ için $x_i \cdot (x_j \cdot z_N) = x_j \cdot (x_i \cdot z_N) + [x_i, x_j] \cdot z_N$.

$(B_p)$ gereğince $(C_p)$'deki terimler tanımlıdır. $p$ için olan dönüşümün $S_{p-1}$'e kısıtlaması $p - 1$ için olan koşulları sağlar, dolayısıyla biriciklik gereğince $p - 1$ için olan dönüşümdür. Demek ki dönüşümler birbirine uyar ve tek bir $L \times S \to S$ dönüşümü oluşturur. Her $p$ için $(C_p)$ gereğince bu bir modül yapısıdır; $(A_p)$ ve $(B_p)$ de @eq:pbw-action koşullarını verir.

*Başlangıç.* $p = 0$ için $(A_0)$ koşulu $x_i \cdot 1 = z_i$ olduğunu söyler. Bu, dönüşümü tanımlar ve öteki koşullar geçerlidir.

*Tanım.* $p \ge 1$ olsun ve $p - 1$ için olan dönüşümün var ve biricik olduğunu varsayalım. $|M| = p$ için $x_i \cdot z_M$'yi tanımlamalıyız. $i \le M$ ise $(A_p)$ geriye yalnızca $z_iz_M$'yi bırakır. Değilse, $j$ birinci indis olmak üzere $M = (j, N)$ yazın. O zaman $j \le N$, $j < i$ ve $|N| = p - 1$'dir. $(A_{p-1})$ gereğince $z_M = x_j \cdot z_N$'dir. $(B_{p-1})$ gereğince $w \in S_{p-1}$ olmak üzere $x_i \cdot z_N = z_iz_N + w$'dir. $(C_p)$ koşulu şunu ister:
$$ x_i \cdot z_M = x_i \cdot (x_j \cdot z_N) = x_j \cdot (z_iz_N) + x_j \cdot w + [x_i, x_j] \cdot z_N . $$
Burada $z_iz_N$, $i$ ile $N$'nin artan sıradaki indislerinin tek terimlisidir ve $j$ bunların her birinden küçük ya da ona eşittir. Demek ki $(A_p)$, $x_j \cdot (z_iz_N) = z_jz_iz_N = z_iz_M$ verir. Demek ki biricik seçim şudur:
$$ x_i \cdot z_M = z_iz_M + x_j \cdot w + [x_i, x_j] \cdot z_N . $$ {#eq:pbw-define}
Son iki terim, $p - 1$ için olan dönüşümden bilinir ve $S_p$'dedir. Doğrusallıkla genişletiriz. O zaman $(A_p)$ ve $(B_p)$ geçerlidir ve biriciklik gösterilmiştir. Geriye $(C_p)$'yi $|N| = p - 1$ için kontrol etmek kalır, çünkü daha kısa $N$ için o $(C_{p-1})$'dir.

*$(C_p)$ koşulu, kolay durumlar.* $i = j$ ise $[x_i, x_i] = 0$ olduğundan iki taraf uyuşur. $(C_p)$, $(i, j)$ için geçerliyse, $[x_j, x_i] = -[x_i, x_j]$ olduğundan $(j, i)$ için de geçerlidir. Demek ki $i > j$ olsun. $j \le N$ ise $M = (j, N)$ koyalım. O zaman $x_i \cdot (x_j \cdot z_N) = x_i \cdot z_M$, @eq:pbw-define ile verilir. Ayrıca
$$ x_j \cdot (x_i \cdot z_N) = x_j \cdot (z_iz_N) + x_j \cdot w = z_iz_M + x_j \cdot w . $$
Fark, $(C_p)$'nin söylediği gibi $[x_i, x_j] \cdot z_N$'dir. Demek ki iki indisten en az biri $\le N$ olduğunda $(C_p)$ geçerlidir.

*Jacobi özdeşliğini gerektiren durum.* Şimdi ne $i \le N$ ne de $j \le N$ olsun. O zaman $N$ boş değildir. $l \le Q$ olmak üzere $N = (l, Q)$ yazın; demek ki $l < i$, $l < j$ ve $|Q| = p - 2$'dir. Noktaları yazmaz ve $xys$'yi $x \cdot (y \cdot s)$ olarak okuruz. $(A_{p-1})$ ve $(C_{p-1})$ gereğince
$$ x_jz_N = x_jx_lz_Q = x_lx_jz_Q + [x_j, x_l]z_Q . $$ {#eq:pbw-first-swap}
$x_i$'yi uygularız. Birinci terimde $w' \in S_{p-2}$ olmak üzere $x_jz_Q = z_jz_Q + w'$'dür. $z_jz_Q$ tek terimlisinin derecesi $p - 1$'dir ve $l$, indislerinin her birinden küçük ya da ona eşittir. Demek ki $(i, l)$ ikilisi için $(C_p)$, $z_jz_Q$ üzerinde kolay durumlar gereğince geçerlidir. $w'$ üzerinde $(C_{p-1})$ gereğince geçerlidir. @eq:pbw-first-swap eşitliğinin ikinci teriminde $z_Q$ üzerinde $(C_{p-1})$'i kullanırız. Sonuç şudur:
$$ x_ix_jz_N = x_lx_ix_jz_Q + [x_i, x_l]x_jz_Q + [x_j, x_l]x_iz_Q + [x_i, [x_j, x_l]]z_Q . $$
Aynısı $i$ ile $j$'nin yerleri değiştirildiğinde de geçerlidir. İki denklemi birbirinden çıkarın. Ortadaki iki terim birbiriyle yer değiştirir, dolayısıyla birbirini götürürler ve
$$ (x_ix_j - x_jx_i)z_N = x_l(x_ix_j - x_jx_i)z_Q + [x_i, [x_j, x_l]]z_Q - [x_j, [x_i, x_l]]z_Q . $$
$(C_{p-1})$ gereğince sağdaki birinci terim $x_l[x_i, x_j]z_Q$'dur. Yine $(C_{p-1})$ gereğince bu $[x_i, x_j]x_lz_Q + [x_l, [x_i, x_j]]z_Q$'dur ve $x_lz_Q = z_N$'dir. Demek ki
$$ (x_ix_j - x_jx_i)z_N = [x_i, x_j]z_N + \bigl([x_l, [x_i, x_j]] + [x_i, [x_j, x_l]] + [x_j, [x_l, x_i]]\bigr)z_Q . $$
Jacobi özdeşliği gereğince büyük parantezlerin içindeki toplam $0$'dır. Bu, $(C_p)$'dir.
:::

Jacobi özdeşliği yalnız bir yerde, üç harfin yanlış sırada durduğu yerde kullanılır. @ex:pbw-no-jacobi onun atlanamayacağını göstermişti.

## Teoremin ispatı

::: proof (@thm:pbw-theorem teoreminin ispatı)
Önce 2. maddeyi ispatlarız. $|M| = p$ olan $z_M$'ler $S^p(L)$'yi gerdiğinden, @prop:pbw-surjection gereğince, uzunluğu $p$ olan sıralı tek terimlilerin sınıfları $\operatorname{gr}_p U(L)$'yi gerer. $m$ üzerinde tümevarımla, uzunluğu en çok $m$ olan sıralı tek terimliler $U_m(L)$'yi gerer.

@prop:pbw-modules gereğince lemmanın $S$ modülü bir sol $U(L)$-modülüdür. $i_1 \le \dots \le i_p$ olmak üzere $M = (i_1, \dots, i_p)$ ve $x_M = x_{i_1} \cdots x_{i_p}$ olsun. @eq:pbw-action içindeki birinci kural, sağdan başlayarak $p$ kez kullanılınca şunu verir:
$$ x_M \cdot 1 = x_{i_1} \cdots x_{i_{p-1}} \cdot z_{i_p} = \dots = z_{i_1} \cdots z_{i_p} = z_M . $$ {#eq:pbw-on-one}
$z_M$'ler $S$'de doğrusal bağımsızdır. Demek ki $x_M$'ler $U(L)$'de doğrusal bağımsızdır.

1\. madde için $\varphi$'nin her $S^p(L)$ üzerinde birebir olduğunu göstermeliyiz. Bütün $M$'ler için $|M| = p$ olmak üzere $\varphi(\sum_M c_Mz_M) = 0$ olsun. Bu, $\sum_M c_Mx_M$'nin $U_{p-1}(L)$'de olduğunu söyler. Demek ki daha kısa sıralı tek terimlilerin bir bileşimidir. 2. madde gereğince bütün $c_M$'ler $0$'dır.
:::

::: definition def:pbw-basis (PBW tabanı)
$L$'nin tam sıralı bir tabanı için, @eq:pbw-ordered biçimindeki sıralı tek terimlilerden oluşan tabana $U(L)$'nin bir **PBW tabanı** (PBW basis) denir.
:::

::: lean def:pbw-basis
:::

## İlk sonuçlar

::: corollary cor:pbw-injective ($L$, $U(L)$'nin içindedir) {lean="none: Mathlib does not prove that a Lie algebra embeds in its enveloping algebra over a field"}
1. $\iota \colon L \to U(L)$ dönüşümü birebirdir. Demek ki bir cisim üzerindeki her Lie cebiri, parantezi $ab - ba$ olan birleşmeli bir cebirin bir alt cebirine izomorftur.
2. $M$, $L$'nin bir alt cebiri ise $U(M) \to U(L)$ birebirdir ve $U(L)$ serbest bir sol $U(M)$-modülüdür.
:::

::: proof
1. $x_i = \iota(x_i)$'ler, uzunluğu $1$ olan sıralı tek terimlilerdir, dolayısıyla doğrusal bağımsızdırlar.
2. $M$'nin bir tabanını seçin, onu $L$'nin bir tabanına genişletin ve $M$'nin taban elemanları önce gelsin. O zaman $L$'nin her sıralı tek terimlisi, $x_A$, $M$'nin bir sıralı tek terimlisi ve $x_B$ öteki taban elemanlarının bir sıralı tek terimlisi olmak üzere, tek bir biçimde $x_Ax_B$'dir. Demek ki $U(M) \to U(L)$ bir tabanı bağımsız elemanlara gönderir ve $x_B$'ler $U(L)$'nin $U(M)$ üzerinde bir tabanıdır.
:::

Bundan sonra $\iota(x)$ için $x$ yazar ve $L$'yi $U(L)$'nin bir alt uzayı olarak görürüz. $\dim L = n$ için @ex:pbw-upper-bound örneğindeki sınır bir eşitliktir:
$$ \dim U_p(L) = \binom{n+p}{p} . $$ {#eq:pbw-dimension}

::: corollary cor:pbw-domain (Sıfır bölen yoktur) {lean="none: needs the PBW theorem, which Mathlib does not have"}
$U(L)$ cebirinin sıfır böleni yoktur ve bir çarpımın derecesi derecelerin toplamıdır.
:::

::: proof
Teorem gereğince $\operatorname{gr} U(L) \cong S(L)$, bir cisim üzerinde bir polinom cebiridir. İki polinomda yalnızca sonlu sayıda değişken bulunur ve bir cisim üzerinde sonlu sayıda değişkenli bir polinom halkasının sıfır böleni yoktur. Şimdi @lem:pbw-leading lemmasını kullanın.
:::

@thm:pbw-theorem teoreminin ispatı $k$ cismini yalnızca $L$'nin bir tabanını seçmek için kullandı. Demek ki teorem, $L$ serbest bir $R$-modülü ise, değişmeli bir $R$ halkası üzerindeki bir Lie cebiri için de geçerlidir.

@fig:pbw-staircase içindeki resim, $\mathfrak{sl}_2$ için tabanı bir kafesin noktaları olarak gösterir.

::: figure fig:pbw-staircase {fig=a9-pbw-staircase width=0.95}
$U(\mathfrak{sl}_2)$'nin $3$. dereceye kadar PBW tabanı. $f^ah^be^c$ tek terimlisi, $b = 0, 1, 2, 3$ katmanlarında çizilen $(a, b, c)$ noktasıdır. Katmanlarda $10$, $6$, $3$ ve $1$ nokta vardır, dolayısıyla toplam $20 = \binom{6}{3}$ nokta vardır.
:::

$d$ harfli, uzunluğu en çok $p$ olan sıralı tek terimlilerin $N(d, p)$ sayısı $N(d, p) = N(d - 1, p) + N(d, p - 1)$ eşitliğini sağlar: ya son harf kullanılmaz, ya da kullanılır ve onu bir kez çıkarırız.

::: algorithm alg:pbw-count (Sıralı tek terimlileri sayma)
Girdi: $d = \dim L$ ve bir $m$ sınırı. Çıktı: $p = 0, \dots, m$ için $\dim U_p(L)$.

1. Bütün $p$'ler için $n_p = 1$ koyun; bunlar hiç harf olmadığı durumun sayılarıdır.
2. $d$ harfin her biri için, $p = 1, 2, \dots, m$ sırasıyla $n_p$'nin yerine $n_p + n_{p-1}$ koyun.
3. $n_0, \dots, n_m$'yi döndürün.
:::

```go file=examples/A9/pbw/pbw.go region=count
n := make([]*big.Int, top+1) // with no letter there is only the monomial 1
for k := range n {
    n[k] = big.NewInt(1)
}
for range d { // one more letter: use it no time, or once more
    for k := 1; k <= top; k++ {
        n[k].Add(n[k], n[k-1])
    }
}
return n
```

$d = 3$ ve $m = 5$ için program $1, 4, 10, 20, 35, 56$ döndürür.

::: check chk:pbw-theorem
1. $L$, @ex:pbw-affine örneğindeki gibi olsun. $U_2(L)$'nin bir tabanını elde etmek için $1, x, y, xy, yx, x^2, y^2$'den hangilerini çıkarabilirsiniz?
2. $x, y \in L$ doğrusal bağımsız olsun. $U(L)$'de $xy \neq 0$ olduğunu gösterin. $xy$ ve $yx$ ne zaman doğrusal bağımsızdır?
3. @lem:pbw-module-on-s lemmasının ispatı $[x, x] = 0$'ı nerede kullanır?
:::
