---
title: "Limitin türetilmiş funktörü"
source: content/A10-homological-algebra/04-derived-functors/05-drvf-lim.md
source_hash: "61091e26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuleler

Bir $R$ halkası üzerindeki modüllerin bir *kulesi*, şu homomorfizmalarla birlikte bir modül dizisidir:
$$ \cdots \to M_2 \xrightarrow{f_1} M_1 \xrightarrow{f_0} M_0 , $$
bunlara *geçiş dönüşümleri* denir. Kulelerin bir morfizması, geçiş dönüşümleriyle değişmeli olan bir $M_n \to N_n$ homomorfizmaları ailesidir. Kuleler, doğal sayıların ters sırayla alınan sıralı kümesinden modüllere giden funktörlerdir. Demek ki bir Abel kategorisi oluştururlar; çekirdekler, koçekirdekler ve tamlık her $n$ konumunda ayrı ayrı alınır. Şu limit
$$ \lim M_n = \{ (x_n) \in \textstyle\prod_n M_n : f_n(x_{n+1}) = x_n \text{ şu değerlerin her biri için: } n \} $$
şu homomorfizmanın çekirdeğidir:
$$ \Delta\colon \prod_n M_n \to \prod_n M_n, \qquad \Delta(x)_n = x_n - f_n(x_{n+1}) . $$ {#eq:drvf-delta-lim}
Demek ki $\lim$ soldan tam bir funktördür. İki yandan tam değildir. $\mathbb{Z}$ grubundan her $\mathbb{Z}/p^n$ üzerine örten bir dönüşüm vardır. Bu, $\mathbb{Z}$ sabit kulesinden $\mathbb{Z}/p^n$ kulesine giden bir dönüşüm olarak epidir, ama limitler üzerinde $\mathbb{Z} \to \mathbb{Z}_p$'dir; burada $\mathbb{Z}_p = \lim \mathbb{Z}/p^n$, $p$-adik tam sayılar halkasıdır. Bu dönüşüm örten değildir, çünkü $\mathbb{Z}_p$ sayılamazdır: $\mathbb{Z}/p^n$'nin bir elemanını $\mathbb{Z}/p^{n+1}$'e kaldırmanın $p$ yolu vardır.

::: theorem thm:drvf-lim (Bir kulenin limitinin türetilmiş funktörleri) {lean="none: Mathlib has no the derived functors of the limit of a tower"}
$R$-modüllerin kuleleri kategorisinde yeterince injektif nesne vardır. **Limitin birinci türetilmiş funktörü** (first derived functor of the limit) $R^1\lim M_n = \operatorname{coker} \Delta$'dır ve $i \geq 2$ için $R^i\lim = 0$'dır. Bütün $f_n$ geçiş dönüşümleri örten ise $R^1\lim M_n = 0$'dır.
:::

::: proof
Bir $N$ modülü ve bir $k$ konumu için $N(k)$, $n \geq k$ konumlarında $N$, bunların arasında birim dönüşümler ve $n < k$ konumlarında $0$ olan kule olsun. Bir $M \to N(k)$ morfizması, $n \geq k$ için $M_n \to M_k$ ile bileştirdiğimiz bir $M_k \to N$ homomorfizmasıyla aynı şeydir. Demek ki $N \mapsto N(k)$, iki yandan tam olan $M \mapsto M_k$ funktörünün sağ eşleniğidir. @prop:resl-adjoint gereğince $N$ injektif olduğunda $N(k)$ kulesi de injektiftir. Bir $M$ kulesi için injektif modüllerin içine $M_k \to N_k$ gömmeleri seçin (@thm:injf-enough-injectives). Bunlar bir $M \to \prod_k N_k(k)$ monosu verir ve injektif nesnelerin bir çarpımı injektiftir. Demek ki yeterince injektif nesne vardır. $n$ konumunda bu çarpım $N_0 \times \cdots \times N_n$'dir ve geçiş dönüşümleri izdüşümlerdir, dolayısıyla örtendirler.

Bütün $f_n$'ler örten ise $\Delta$ örtendir: verilen $y$ için $x_0 = 0$ alın ve $f_n(x_{n+1}) = x_n - y_n$ olan $x_{n+1}$'leri birbiri ardınca seçin.

Şimdi $T^0 = \lim$, $T^1 = \operatorname{coker} \Delta$ ve $i \geq 2$ için $T^i = 0$ olsun. Modüllerin tam dizilerinin bir çarpımı tamdır. Demek ki kulelerin bir kısa tam dizisi, düşey dönüşümleri $\Delta$ olan iki tam satır verir ve @thm:chcx-snake, doğal bir $\delta$ ile şu tam diziyi verir:
$$ 0 \to \lim A_n \to \lim B_n \to \lim C_n \xrightarrow{\ \delta\ } T^1(A) \to T^1(B) \to T^1(C) \to 0 $$ {#eq:drvf-lim-sequence}
Demek ki $T$ bir delta funktörüdür. Her kuleyi $T^1 = 0$ olan bir kulenin içine gömdük, dolayısıyla $T$ pozitif derecelerde silinebilirdir. @cor:drvf-universal gereğince $T^i \cong R^i\lim$'dir.
:::

Demek ki sonsuz sayıda bilinmeyenli bir $x_n - f_n(x_{n+1}) = y_n$ denklem sisteminin, ancak ve ancak $y$'nin $R^1\lim$'deki sınıfı $0$ ise bir çözümü vardır.

::: example ex:drvf-lim-p (Her adımda p ile çarpma)
$M$, $\cdots \to \mathbb{Z} \xrightarrow{p} \mathbb{Z} \xrightarrow{p} \mathbb{Z}$ kulesi olsun. $p^n\colon M_n \to \mathbb{Z}$ dönüşümleri $M$'den $\mathbb{Z}$ sabit kulesine, bölüm kulesi $\mathbb{Z}/p^n$ olan bir mono oluşturur. Sabit kule için $R^1\lim = 0$'dır. Demek ki @eq:drvf-lim-sequence şudur:
$$ 0 \to \lim M_n \to \mathbb{Z} \to \mathbb{Z}_p \to R^1\lim M_n \to 0 . $$
Bütün $p^n$'lere bölünebilen bir tam sayı $0$'dır, dolayısıyla $\lim M_n = 0$ ve $R^1\lim M_n \cong \mathbb{Z}_p/\mathbb{Z}$'dir. Kulenin bütün grupları $\mathbb{Z}$'dir, limit $0$'dır ve türetilmiş limit sayılamazdır. $x_n - p x_{n+1} = y_n$ denklemleri bunu açıklar. $x_0 = y_0 + p y_1 + \cdots + p^{n} y_{n} + p^{n+1} x_{n+1}$ verirler. Demek ki $x_0$, $p$-adik $\sum p^n y_n$ sayısı olmalıdır ve ancak ve ancak bu sayı bir tam sayı ise bir çözüm vardır.
:::

## Engel olmadığında

::: definition def:drvf-mittag-leffler (Mittag-Leffler koşulu)
Her $n$ için, her $k \geq m$ için $M_k \to M_n$ ile $M_m \to M_n$'nin görüntüleri aynı olacak biçimde bir $m \geq n$ varsa $M$ kulesi **Mittag-Leffler koşulu**nu (Mittag-Leffler condition) sağlar.
:::

::: lean def:drvf-mittag-leffler
:::

$M_k$'lerin $M_n$'deki görüntüleri azalan bir zincir oluşturur ve koşul, bu zincirlerin her birinin bir konumdan sonra sabit olduğunu söyler. Bütün geçiş dönüşümleri örten olduğunda, bütün $M_n$'ler sonlu olduğunda ve sonlu boyutlu vektör uzayları olduğunda sağlanır. @fig:drvf-tower içindeki resmin gösterdiği gibi, @ex:drvf-lim-p örneğinde sağlanmaz.

::: figure fig:drvf-tower {fig=a10-drvf-tower width=0.95}
İki kule için $M_k$'lerin $M_0$'daki görüntüleri. Solda: $\cdots \to \mathbb{Z} \to \mathbb{Z}$ kulesinin dönüşümleri $2$ ile çarpmadır ve $2^k\mathbb{Z}$ görüntüleri sonsuza kadar küçülür. Sağda: $\cdots \to \mathbb{Z}/8 \to \mathbb{Z}/8$ kulesinin dönüşümleri $2$ ile çarpmadır. Görüntüler üç adımdan sonra $0$ olur ve Mittag-Leffler koşulu sağlanır.
:::

::: proposition prop:drvf-mittag-leffler (Mittag-Leffler) {lean="none: the statement uses the derived functors of the limit of a tower, which Mathlib does not have"}
Bir $M$ kulesi Mittag-Leffler koşulunu sağlıyorsa $R^1\lim M_n = 0$'dır.
:::

İspat @exr:drvf-mittag-leffler alıştırmasıdır. Geriye kalan görüntüler, dönüşümleri örten olan bir kule oluşturur ve bölüm kulesinde her uzun bileşke $0$'dır. Bir program görüntüleri karşılaştırabilir; serbest gruplar için bunu Smith normal biçimiyle yapar.

::: algorithm alg:drvf-lim1 (Serbest grupların bir kulesinde görüntüler)
Girdi: $1 \leq k \leq N$ olmak üzere $\mathbb{Z}^{r_k} \to \mathbb{Z}^{r_{k-1}}$ dönüşümlerinin tam sayı matrisleri ve bir $n$ konumu. Çıktı: $M_k$'nin $M_n$'deki görüntüsünün $M_{k-1}$'in görüntüsünden küçük olduğu $k > n$ konumları.

1. Her $k \geq n$ için $M_k \to M_n$'nin $D_k$ matrisini, bunun $\rho_k$ rankını ve $\operatorname{coker} D_k$'nin burulma grubunun $t_k$ mertebesini Smith normal biçiminden hesaplayın.
2. $(\rho_k, t_k) \neq (\rho_{k-1}, t_{k-1})$ olan $k > n$ değerlerini döndürün.
:::

$\mathbb{Z}^r$'nin iki $L' \subseteq L$ alt grubunun rankı aynı ise $\mathbb{Z}^r/L'$'nin burulma grubunun eleman sayısı, $\mathbb{Z}^r/L$'ninkinin $[L : L']$ katıdır. Demek ki adım 2'deki sayılar ancak ve ancak görüntüler eşitse eşittir. Bir kulenin sonlu bir parçası koşulu hiçbir zaman ispatlamaz, ama bir yanıt önerebilir.

## Kompleks kuleleri

::: theorem thm:drvf-milnor (Milnor tam dizisi) {lean="none: the statement uses the derived functors of the limit of a tower, which Mathlib does not have"}
$\cdots \to C_2 \to C_1 \to C_0$, geçiş dönüşümleri her derecede örten olan bir $R$-modül kompleksleri kulesi olsun. Her $i$ için şu tam dizi vardır:
$$ 0 \to R^1\lim H^{i-1}(C_n) \to H^i(\lim C_n) \to \lim H^i(C_n) \to 0 . $$ {#eq:drvf-milnor}
:::

::: proof
Her derecede kule için @thm:drvf-lim gereğince $R^1\lim = 0$'dır. Demek ki $0 \to \lim C_n \to \prod C_n \xrightarrow{\Delta} \prod C_n \to 0$ komplekslerin bir tam dizisidir. Modüllerin çarpımları tamlığı korur, dolayısıyla $H^i(\prod C_n) = \prod H^i(C_n)$'dir ve $\Delta$, $H^i(C_n)$ kulesinin @eq:drvf-delta-lim dönüşümünü indükler. @thm:lexh-long-exact gereğince
$$ \prod H^{i-1}(C_n) \xrightarrow{\Delta} \prod H^{i-1}(C_n) \to H^i(\lim C_n) \to \prod H^i(C_n) \xrightarrow{\Delta} \prod H^i(C_n) $$
dizisi tamdır. İlk dönüşümün koçekirdeği $R^1\lim H^{i-1}(C_n)$, son dönüşümün çekirdeği $\lim H^i(C_n)$'dir.
:::

**Milnor tam dizisi** (Milnor exact sequence), kohomolojinin bu limitle, bir derece aşağıdan gelen tek bir düzeltme dışında, değişmeli olduğunu söyler. Topolojide $C_n$'ler, artan bir alt uzay dizisinin kozincirleridir. Burada ise artan bir açık küme dizisi üzerindeki demet kesitleri olacaktır.

::: check chk:drvf-lim
1. $\cdots \to \mathbb{Q} \xrightarrow{p} \mathbb{Q} \xrightarrow{p} \mathbb{Q}$ kulesinin $\lim$'ini ve $R^1\lim$'ini bulun.
2. $\cdots \to \mathbb{Z}/8 \xrightarrow{2} \mathbb{Z}/8$ kulesinin $0$'dan farklı bir limiti var mıdır?
3. @ex:drvf-lim-p örneğinde $p = 2$ alarak her $n$ için $x_n - 2x_{n+1} = 1$ denklemini çözün.
:::
