---
title: Serbest olmayan projektif modüller
source: content/A6-modules/03-projective-modules/03-proj-examples.md
source_hash: "3584fba3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Halkanın toplam terimleri

$e$, $R$'nin bir idempotent elemanı olsun. O zaman $1 - e$ de idempotenttir ve her $r \in R$ için $r = re + r(1 - e)$ olur. $re = s(1 - e)$ ise sağdan $e$ ile çarpmak $re = re^2 = s(1 - e)e = 0$ verir. Böylece sol $R$-modülleri olarak şu eşitlik geçerlidir:
$$ R = Re \oplus R(1 - e) $$ {#eq:proj-ring-split}
Ayrıca @thm:proj-equivalent gereğince $Re$ ile $R(1 - e)$ projektiftir. Bunlar yalnızca özel durumlarda serbesttir. İki halkanın çarpımında $(1, 0)$ ve $(0, 1)$ idempotentleri vardır ve Çin kalan teoremi (@thm:rcrt-crt) $\mathbb{Z}/6$'yı böyle bir çarpım yapar.

::: proposition prop:proj-crt-summands (Z/6'nın toplam terimleri)
$R = \mathbb{Z}/6$ üzerinde modüller olarak, $3R = \{0, 3\} \cong \mathbb{Z}/2$ ve $4R = \{0, 2, 4\} \cong \mathbb{Z}/3$ alt modülleri projektiftir ve serbest değildir; ayrıca $R = 3R \oplus 4R$ olur.
:::

::: proof
$R$'de $3^2 = 9 = 3$, $4^2 = 16 = 4$, $3 + 4 = 1$ ve $3 \cdot 4 = 0$ olur. Yani $3$ bir idempotenttir ve $4 = 1 - 3$'tür. @eq:proj-ring-split ise $R = 3R \oplus 4R$ verir ve iki toplam terimi de projektiftir. Rankı $n$ olan serbest bir $R$-modülünün $6^n$ elemanı vardır, $3R$ ve $4R$'nin ise $2$ ve $3$ elemanı vardır. Dolayısıyla bunlar serbest değildir.
:::

::: lean prop:proj-crt-summands
:::

@fig:proj-crt içindeki resim iki idempotenti gösteriyor. Sıfırdan farklı iki halkanın her $R = R_1 \times R_2$ çarpımı için aynısı geçerlidir: $R_1 \times 0$ sol ideali projektiftir ve $R_1$ ile $R_2$ sonlu olduğunda, yukarıdaki gibi elemanları sayarak, serbest olmadığı görülür.

::: figure fig:proj-crt {fig=a6-proj-crt width=0.9}
$n \mapsto (n \bmod 2, n \bmod 3)$ dönüşümü $\mathbb{Z}/6$ ile $\mathbb{Z}/2 \times \mathbb{Z}/3$'ü özdeşleştirir. $e = 3$ ve $1 - e = 4$ idempotentleri $(1, 0)$ ve $(0, 1)$'e gider; $3 + 4 = 1$ ve $3 \cdot 4 = 0$ olur. Böylece $\mathbb{Z}/6 = 3\,\mathbb{Z}/6 \oplus 4\,\mathbb{Z}/6$ olur ve iki toplam terimi, serbest olmayan projektif $\mathbb{Z}/6$-modülleridir.
:::

## Bir matris halkasının sütunları

$k$ bir cisim ve $n \geq 2$ olmak üzere $S = M_n(k)$ olsun. $e_{ii}$, köşegen üzerindeki matris birimleri olsun. Bunlar idempotenttir; $e_{11} + \cdots + e_{nn} = 1$ olur ve $i \neq j$ için $e_{ii}e_{jj} = 0$ olur. Bir $a$ matrisi için $ae_{jj}$ çarpımı $a$'nın $j$ numaralı sütununu korur, diğer sütunları $0$ yapar.

::: proposition prop:proj-columns (Bir matris halkasının sütunları) {lean="none: the proof needs a rank count for modules over a matrix ring, a long argument that is not in Lean yet"}
Sütunlardan oluşan sol $S$-modülü $V = k^n$, $S = M_n(k)$ üzerinde projektiftir ve serbest değildir; ayrıca $S \cong V^n$ olur.
:::

::: proof
Her matris sütunlarının toplamıdır: $a = ae_{11} + \cdots + ae_{nn}$. Toplam direkttir, çünkü $ae_{jj}$, $j$ numaralı sütunun dışında $0$'dır. Böylece sol $S$-modülleri olarak $S = Se_{11} \oplus \cdots \oplus Se_{nn}$ olur. $Se_{jj}$ modülü, $j$ numaralı sütunun dışında $0$ olan matrislerin kümesidir ve matrisi $j$ numaralı sütununa götüren $ae_{jj} \mapsto ae_j$ dönüşümü, $b(ae_{jj})e_j = b(ae_j)$ olduğundan, sol $S$-modülleri arasında bir $Se_{jj} \to V$ izomorfizmasıdır. Böylece $S \cong V^n$ olur ve $V$, serbest $S$ modülünün bir direkt toplam terimidir. @thm:proj-equivalent gereğince projektiftir. Rankı $m$ olan serbest bir $S$-modülünün $k$ üzerinde boyutu $mn^2$'dir, $V$'nin boyutu ise $n$'dir ve bu, $n^2$'nin katı değildir. Dolayısıyla $V$ serbest değildir.
:::

@fig:proj-columns içindeki resim $n = 2$ durumunu çiziyor. Bölüm 10, $M_n(k)$ üzerindeki her modülün $V$'nin kopyalarının direkt toplamı olduğunu ispatlar. Bölüm 14, $M_n(k)$-modüllerinin ve $k$-modüllerinin, $k$ yerine $V$ konarak, aynı biçimde davrandığını gösterir; serbestlik, bu değişimin kaybettiği az sayıdaki şeyden biridir.

::: figure fig:proj-columns {fig=a6-proj-columns width=0.9}
Her matris iki sütununun toplamıdır: $A = Ae_{11} + Ae_{22}$. Böylece sol modüller olarak $M_2(k) = M_2(k)e_{11} \oplus M_2(k)e_{22}$ olur. Her toplam terimi, sütun vektörlerinin $k^2$ modülüdür; bu modül $M_2(k)$ üzerinde projektiftir ama serbest değildir.
:::

## Bir esas ideal bölgesi üzerinde

::: theorem thm:proj-pid-free (Bir esas ideal bölgesi üzerinde projektif modüller)
$R$ bir esas ideal bölgesi olsun. Sonlu üreteçli her projektif $R$-modülü serbesttir.
:::

::: proof
$P$ sonlu üreteçli ve projektif olsun. @thm:proj-equivalent gereğince $P$, bir $R^n$'nin direkt toplam terimidir, dolayısıyla $R^n$'nin bir alt modülüdür. Bir esas ideal bölgesi üzerinde $R^n$'nin her alt modülü serbesttir (@thm:snf-submodule-free).
:::

::: lean thm:proj-pid-free
:::

Yani $\mathbb{Z}$ üzerinde, $k[x]$ üzerinde ve bir cisim üzerinde sonlu üreteçli projektif modüller serbest olanlardır ve $n \geq 2$ için $\mathbb{Z}/n$ gibi bir modül projektif değildir. Teorem “sonlu üreteçli” koşulu olmadan da geçerlidir, çünkü bir esas ideal bölgesi üzerinde herhangi bir serbest modülün alt modülü serbesttir; ancak A4 yalnızca sonlu durumu ispatladı. Yukarıdaki örnekler, $R$'nin $0$ ve $1$ dışında idempotentleri olduğunda, örneğin bir halka çarpımında ya da bir matris halkasında teoremin geçersiz olabileceğini gösterir. Sonraki kısım, esas ideal bölgesi olmayan bir bölge için de geçersiz olduğunu gösterir.

::: check chk:proj-examples
1. $\mathbb{Z}/10$'un idempotentlerini listeleyin ve $\mathbb{Z}/10$'u serbest olmayan iki projektif modülün toplamı olarak yazın.
2. $S = M_3(k)$ üzerinde $Se_{11} \oplus Se_{22}$'nin $k$ üzerindeki boyutunu bulun. Serbest midir?
3. $x$, $0$ olarak etki ettiğinde $\mathbb{Q}$ bir projektif $\mathbb{Q}[x]$-modülü müdür?
:::
