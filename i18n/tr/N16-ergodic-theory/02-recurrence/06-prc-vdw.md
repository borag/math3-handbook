---
title: "Aynı anda birçok dönüş"
source: content/N16-ergodic-theory/02-recurrence/06-prc-vdw.md
source_hash: "8a63b459"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her pozitif tam sayıyı, istediğiniz gibi, kırmızıya ya da maviye boyayın. Aynı renkte üç $a, a + n, a + 2n$ sayısı olmak zorunda mıdır? D1, her renk sayısı ve her uzunluk için evet diyen van der Waerden teoremini ifade etti (@thm:van-der-waerden). Onu şimdi tekrarlamayla, bir ölçü olmadan ispatlıyoruz.

## Furstenberg ve Weiss teoremi

::: theorem thm:prc-multiple-recurrence (Tek bir dönüşümün kuvvetleri için Furstenberg ve Weiss)
$X$, uzaklığı $d$ olan, boş olmayan kompakt bir metrik uzay olsun, $T \colon X \to X$ sürekli olsun, $k \ge 1$ ve $\varepsilon > 0$ olsun. O zaman şu koşulu sağlayan bir $x \in X$ noktası ve bir $n \ge 1$ vardır:
$$ d(T^{jn} x, x) < \varepsilon \qquad \text{şu değerler için: } j = 1, 2, \dots, k . $$ {#eq:prc-multiple}
:::

$k = 1$ için bu, Birkhoff'un tekrarlama teoreminden çıkar (@thm:erg-birkhoff-recurrence). Daha büyük $k$ için, bütün $j$'ler için aynı olan tek bir $n$'ye ihtiyacımız var.

*Plan.* Bir $M$ minimal kümesindeki bir $U$ açık kümesi için öyle bir sonlu zaman listesi vardır ki $M$'nin *her* noktası bunlardan birinde $U$'dadır. Bu listeyi bir renkler kümesi olarak kullanırız. $k$ üzerinden tümevarımla, $n_1, n_2, \dots$ adımlarıyla $V_0, V_1, \dots$ açık kümelerini kurar ve her birine bir renk veririz. Bir renk iki kez geldiğinde aradaki adımların toplamı istediğimiz $n$'dir.

::: lemma lem:prc-minimal-return (Bir minimal kümede dönüşler)
$M$, $T$'nin bir minimal kümesi, $U \subseteq M$ boş olmayan ve $M$'de açık bir küme ve $k \ge 0$ olsun. O zaman $U \cap T^{-n}U \cap \dots \cap T^{-kn}U$'nun boş olmadığı bir $n \ge 1$ vardır. Burada $T^{-c}U$, $T^c x \in U$ olan $x \in M$ noktalarının kümesidir.
:::

::: proof
$T(M)$ kümesi, $M$'nin, $T$'nin kendi içine götürdüğü, boş olmayan kapalı bir alt kümesidir, dolayısıyla $T(M) = M$'dir. Bu yüzden boş olmayan her $V \subseteq M$ açık kümesi için $T^{-c}V \ne \emptyset$'dir. Her yörünge $M$'de yoğundur (@prop:erg-minimal-exists), dolayısıyla $c \ge 0$ olan $T^{-c}U$ açık kümeleri $M$'yi örter. Bunlardan sonlu sayıdakisi yeter:
$$ M = T^{-c_1}U \cup \dots \cup T^{-c_q}U . $$ {#eq:prc-colors}
$k$ üzerinden tümevarım kullanırız. $k = 0$ için ispatlanacak bir şey yoktur. $k \ge 1$ olsun ve lemma $k - 1$ için ve $M$'nin boş olmayan bütün açık kümeleri için geçerli olsun. Boş olmayan $V_s$ açık kümelerini, $n_s \ge 1$ sayılarını ve $a_s \in \{c_1, \dots, c_q\}$ renklerini şu koşullarla kurarız:
$$ V_s \subseteq T^{-a_s}U \; (s \ge 0) , \qquad T^{jn_s} V_s \subseteq V_{s-1} \; \text{, şu değerler için: } s \ge 1 \text{ ve } 1 \le j \le k . $$ {#eq:prc-chain}
$V_0 = T^{-c_1}U$ ve $a_0 = c_1$ olsun. $V_{s-1}$ verilmişse, $k - 1$ ve $V_{s-1}$ kümesi için lemma, $W = V_{s-1} \cap T^{-n_s}V_{s-1} \cap \dots \cap T^{-(k-1)n_s}V_{s-1}$'in boş olmadığı bir $n_s \ge 1$ verir. $T^{-n_s}W$ kümesi açıktır ve boş değildir, dolayısıyla @eq:prc-colors içindeki kümelerden biriyle, diyelim $T^{-a_s}U$ ile kesişir. $V_s = T^{-n_s}W \cap T^{-a_s}U$ olsun. $y \in V_s$ ve $1 \le j \le k$ ise $T^{n_s}y \in W$'dir, dolayısıyla $T^{jn_s}y = T^{(j-1)n_s}(T^{n_s}y) \in V_{s-1}$'dir. Bu, @eq:prc-chain koşuludur.

$a_0, a_1, \dots, a_q$ arasında ikisi eşittir, diyelim $s < t$ olmak üzere $a_s = a_t = a$. $n = n_{s+1} + \dots + n_t$ olsun ve bir $y \in V_t$ noktası alın. $1 \le j \le k$ için, $t, t - 1, \dots, s + 1$ için kullanılan @eq:prc-chain koşulunun ikinci kısmı $V_t$'den aşağı $V_s$'ye götürür, dolayısıyla $T^{jn}y \in V_s \subseteq T^{-a}U$'dur. Ayrıca $y \in V_t \subseteq T^{-a}U$'dur. Demek ki $z = T^a y$, $U$'dadır ve $1 \le j \le k$ için $T^{jn}z = T^a T^{jn} y$, $U$'dadır.
:::

::: proof {of=thm:prc-multiple-recurrence}
@prop:erg-minimal-exists gereğince $X$ uzayı bir $M$ minimal kümesi içerir. $U$, $M$'de, $M$'nin bir noktası çevresindeki $\frac\varepsilon2$ yarıçaplı yuvar olsun. Lemma, $1 \le j \le k$ için $T^{jn}x \in U$ olan bir $x \in U$ verir. $U$'nun iki noktasının uzaklığı $\varepsilon$'dan küçüktür.
:::

## Van der Waerden teoremi

::: theorem thm:prc-vdw (Van der Waerden)
$r, k \ge 1$ olsun. Her pozitif tam sayının $r$ renkten biri varsa öyle $a, n \ge 1$ vardır ki $k$ tane olan $a, a + n, \dots, a + (k-1)n$ sayılarının rengi aynıdır.
:::

::: proof
$k = 1$ için ispatlanacak bir şey yoktur. $k \ge 2$ olsun. Bir $c$ boyaması, $r$ sembolün bütün dizilerinin $\Sigma_r$ uzayının bir $s = (c(1), c(2), c(3), \dots)$ noktasıdır ve $\sigma$ kaydırması ilk sembolü atar (@def:symb-shift). Uzay kompakttır (@prop:symb-cantor) ve uzaklığı $1$'den küçük olan iki dizinin ilk sembolü aynıdır (@prop:symb-cylinders). $X$, $\{ \sigma^m s : m \ge 0 \}$ yörüngesinin kapanışı olsun. $X$ kompakttır ve $\sigma(X) \subseteq X$'tir.

$k - 1$ ve $\varepsilon = 1$ için @thm:prc-multiple-recurrence gereğince öyle $x \in X$ ve $n \ge 1$ vardır ki $x, \sigma^n x, \dots, \sigma^{(k-1)n}x$'in ilk sembolü aynıdır. Demek ki $x$'in $0, n, \dots, (k-1)n$ yerlerindeki sembolü aynıdır. İlk $(k-1)n + 1$ yerde $x$ ile uyuşan diziler $x$ çevresinde açık bir küme oluşturur, dolayısıyla bu küme bir $\sigma^m s$ içerir. $\sigma^m s$'nin $i$ yerindeki sembolü $c(m + 1 + i)$'dir. Demek ki $a = m + 1$ ve $n$, ihtiyacımız olan sayılardır.
:::

::: corollary cor:prc-vdw-finite (Sonlu biçim)
Bütün $r, k \ge 1$ için öyle bir $N$ vardır ki $1, \dots, N$'nin $r$ renkle her boyamasında tek renkli, $k$ terimli bir aritmetik dizi bulunur.
:::

Böyle en küçük $N$'ye **van der Waerden sayısı** (van der Waerden number) denir ve $W(r, k)$ ile gösterilir. Sonlu biçim kompaktlıktan çıkar (@exr:prc-vdw-finite). D1, $W(2, 3) = 9$ olduğunu gösterdi (@exr:ram-vdw-9). Renklerin yer değiştirmesi farkıyla, $1, \dots, 8$'in üç boyamasında tek renkli, üç terimli bir aritmetik dizi yoktur. Hiçbiri $9$'a sürdürülemez (@fig:prc-vdw).

::: figure fig:prc-vdw {fig=n16-prc-vdw width=0.85}
$1, \dots, 8$'in, aritmetik dizi oluşturan üç eşit rengi olmayan üç boyaması. $9$ yerinde R rengi üst yayların aritmetik dizisini, B rengi alt yaylarınkini tamamlar.
:::

::: pitfall pit:prc-vdw (Uzun, ama sonsuz değil)
Teorem her sonlu uzunlukta aritmetik diziler verir, sonsuz bir aritmetik dizi vermez. $[2^m, 2^{m+1})$ bloklarını, $m$ çift sayı ise kırmızıya, $m$ tek sayı ise maviye boyayın. Adımı $n$ olan bir aritmetik dizi her uzun blokla kesişir, dolayısıyla iki rengi de vardır.
:::

İspat $W(r, k)$ için bir sınır vermez. @exr:prc-gallai onu, birbiriyle değişmeli olan birkaç dönüşüme ve düzlemdeki desenlere genişletir.

::: check chk:prc-vdw
1. $T$, çemberin $\alpha$ kadar dönmesi olsun. Hangi $n$'ler @eq:prc-multiple koşulunu sağlar ve hangi $x$ noktaları için?
2. $W(r, 2)$ ve $W(1, k)$'yi bulun.
:::
