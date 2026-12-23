---
title: Teklik
source: content/A4-rings/09-pid-modules/07-snf-uniqueness.md
source_hash: "8a90ea83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir modülün birçok sunumu vardır ve bunların Smith normal biçimleri farklıdır. $(2)$ ve $\operatorname{diag}(1, 2)$ matrislerinin ikisi de $\mathbb{Z}/2$ modülünü sunar. Bu yüzden, bir matrisin tek bir Smith normal biçimi olduğunu söyleyen @prop:snf-minors, bir modülün değişmez çarpanlarının iyi tanımlı olduğunu göstermez. Modülün kendisine ait değişmezlere ihtiyacımız var. Rank burulma alt modülünden, elemanter bölenler ise $R/(p)$ cisimleri üzerinde boyut saymaktan gelir.

::: theorem thm:snf-uniqueness (Değişmezlerin tekliği)
$M$, bir $R$ esas ideal bölgesi üzerinde sonlu üreteçli bir modül olsun. @thm:snf-structure içindeki $s$ rankı ve $d_1, \dots, d_t$ değişmez çarpanları, her biri bir tersinir eleman farkıyla, $M$ tarafından belirlenir. @thm:snf-elementary içindeki elemanter bölenler, tersinir eleman ve sıra farkıyla, $M$ tarafından belirlenir. Bu yüzden iki sonlu üreteçli $R$-modülü, ancak ve ancak rankları ve değişmez çarpanları aynıysa izomorftur.
:::

::: proof
$T = R/(d_1) \oplus \dots \oplus R/(d_t)$ olmak üzere $N = R^s \oplus T$ olsun ve $M \cong N$ olsun.

Rank. $N$'nin bir $(v, x)$ elemanı, ancak ve ancak $v = 0$ ise bir burulma elemanıdır. Gerçekten, $r \neq 0$ için $r(v, x) = 0$ ise $R^s$ içinde $rv = 0$ olur ve $R$ bir tamlık bölgesi olduğundan $v = 0$ bulunur. Tersine, $d_t$ her $x \in T$ elemanını sıfırlar ve $d_t \neq 0$'dır. Demek ki $N_{\mathrm{tors}} = 0 \oplus T$ ve $N / N_{\mathrm{tors}} \cong R^s$. Bir izomorfizma burulma elemanlarını burulma elemanlarına götürür, bu yüzden $M_{\mathrm{tors}} \cong T$ ve $M / M_{\mathrm{tors}} \cong R^s$. @thm:modh-rank gereğince $s$, $M$ tarafından belirlenir ve $T$ izomorfizma farkıyla belirlenir.

Elemanter bölenler. @prop:snf-crt-split gereğince $T = R/(q_1) \oplus \dots \oplus R/(q_l)$ yazalım, burada $q_j$ asal kuvvetlerdir. Bir indirgenemez $p$ ve bir $k \geq 1$ tam sayısı seçelim ve şunu tanımlayalım:
$$ V_k(T) = p^{k-1}T / p^k T . $$
$p$ elemanı $V_k(T)$'yi sıfırlar, bu yüzden $V_k(T)$, $(a + (p)) \cdot y = ay$ çarpımıyla $R/(p)$ cismi (@prop:ufd-pid-irreducible-maximal) üzerinde bir vektör uzayıdır. Bir $T \to T'$ izomorfizması her $j$ için $p^j T$'yi $p^j T'$'ye örten biçimde götürür, dolayısıyla vektör uzaylarının bir $V_k(T) \to V_k(T')$ izomorfizmasını indükler. Böylece $c_k(p) = \dim V_k(T)$ yalnızca $M$'ye bağlıdır.

$c_k(p)$'yi hesaplayalım. $p^j(X \oplus Y) = p^j X \oplus p^j Y$ olduğundan, bir direkt toplamın $V_k$'si $V_k$'lerin direkt toplamıdır ve boyutlar toplanır. Tek bir $X = R/(q)$ toplam terimini alalım.

- $q = p'^e$ ve $p'$, $p$ ile ilişkili değilse, $p$ ile $q$'nun en büyük ortak böleni $1$'dir ve bazı $s, u \in R$ için $sp + uq = 1$ olur. Bu yüzden $p$, $X$ üzerinde tersinir bir dönüşüm olarak etki eder, her $j$ için $p^j X = X$ olur ve $V_k(X) = 0$ bulunur.
- $q = p^e$ ve $k > e$ ise $p^{k-1}X = 0$ ve $V_k(X) = 0$'dır.
- $q = p^e$ ve $k \leq e$ ise $p^{k-1}X = (p^{k-1})/(p^e)$ ve $p^k X = (p^k)/(p^e)$ olur, dolayısıyla $V_k(X) \cong (p^{k-1})/(p^k)$ bulunur. $R$'den $(p^{k-1})/(p^k)$'ye giden örten $a \mapsto p^{k-1}a$ dönüşümünün çekirdeği, $R$ bir tamlık bölgesi olduğundan $(p)$'dir. Böylece $V_k(X) \cong R/(p)$ olur ve boyut $1$'dir.

Demek ki $c_k(p)$, bir $e \geq k$ için $q_j \sim p^e$ olan $j$'lerin sayısıdır. O zaman $p^e$ ile ilişkili elemanter bölenlerin sayısı $c_e(p) - c_{e+1}(p)$'dir ve bu yalnızca $M$'ye bağlıdır.

Değişmez çarpanlar. $d_1 \mid \dots \mid d_t$, elemanter bölenleri $q_j$ olan tersinir olmayan elemanlar olsun. Her $p$ için, $p$'nin $d_i$ içindeki üssü $i$ büyüdükçe azalmaz. Sıfırdan farklı değerleri, $q_j$ arasındaki $p$ kuvvetlerinin üsleridir. $d_1$ tersinir olmadığından bir $p$ elemanı $d_1$'i ve dolayısıyla her $d_i$'yi böler ve hiçbir $p$'nin $t$'den fazla kuvveti yoktur. Böylece $d_i$'ler, @thm:snf-elementary teoreminin 2. maddesindeki kuralla $q_j$'lerden elde edilir ve $M$ tarafından belirlenir.
:::

$c_k(p)$ sayılarının bir resmi vardır. $p$'nin kuvveti olan elemanter bölenleri bir diyagramın satırları olarak çizin: $p^e$ için $e$ kutuluk bir satır, en uzunu en üstte. O zaman $c_k(p)$, @fig:snf-young içindeki resimde olduğu gibi, $k$ sütunundaki kutuların sayısıdır. A3, sonlu değişmeli gruplar için tekliği (@thm:fab-uniqueness), $p^k$ tarafından sıfırlanan elemanları sayarak ispatlamıştı. Buradaki ispat çekirdekler yerine görüntüleri sayar ve her esas ideal bölgesi üzerinde çalışır.

::: figure fig:snf-young {fig=a4-snf-young width=0.7}
Bir modülün $p^3, p^2, p^2, p$ elemanter bölenleri, $3$, $2$, $2$ ve $1$ kutuluk satırlardan oluşan bir diyagram olarak. $k$ sütununda $c_k(p) = \dim p^{k-1}T / p^k T$ kutu vardır: $c_1 = 4$, $c_2 = 3$ ve $c_3 = 1$. Satırlar ve sütunlar aynı bilgiyi taşır.
:::

::: example ex:snf-not-isomorphic (Grupları ayırt etmek)
1. $T = \mathbb{Z}/4 \oplus \mathbb{Z}/4$ ve $T' = \mathbb{Z}/2 \oplus \mathbb{Z}/8$ olsun, ikisinin de mertebesi $16$'dır. $p = 2$ için $T/2T \cong (\mathbb{Z}/2)^2$ ve $T'/2T' \cong (\mathbb{Z}/2)^2$ olur, yani ikisi için de $c_1 = 2$'dir. Ama $2T/4T \cong (\mathbb{Z}/2)^2$ iken $2T'/4T' \cong \mathbb{Z}/2$'dir. Böylece $T$ için $c_2 = 2$, $T'$ için $c_2 = 1$ olur ve gruplar izomorf değildir.
2. $\mathbb{Q}[x]$ üzerinde $T = \mathbb{Q}[x]/((x - 1)^2)$ ve $T' = \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1)$ olsun. İkisinin de $\mathbb{Q}$ üzerindeki boyutu $2$'dir. $p = x - 1$ için $T/pT$ uzayının boyutu $1$, $T'/pT'$ uzayının boyutu $2$'dir. Bu yüzden modüller izomorf değildir. A2'nin diliyle, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ Jordan bloğu birim matrise benzer değildir.
:::

::: pitfall pit:snf-matrix-not-module (Bir matris bir modül değildir)
Aynı modülün iki sunum matrisi denk olmak zorunda değildir. Boyutları farklı olabilir ve $(2)$ ile $\operatorname{diag}(1, 2)$ gibi, tersinir olan köşegen elemanlarıyla birbirinden farklı olabilirler. @thm:snf-uniqueness bunların Smith normal biçimleri hakkında şunu söyler: tersinir olmayan, sıfırdan farklı köşegen elemanları, her biri bir tersinir çarpan farkıyla, hepsinde aynıdır; satır sayısından rank çıkarılınca bulunan sayı da hepsinde aynıdır.
:::

::: check chk:snf-uniqueness
1. $\mathbb{Z}/6 \oplus \mathbb{Z}/4$ ve $\mathbb{Z}/12 \oplus \mathbb{Z}/2$ izomorf mudur?
2. $T = \mathbb{Z}/8 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ olsun. $c_1(2)$, $c_2(2)$, $c_3(2)$ ve $c_1(3)$ değerlerini bulun.
3. $T/3T$'yi karşılaştırarak $\mathbb{Z}/9 \oplus \mathbb{Z}/3$ ile $\mathbb{Z}/27$'nin izomorf olmadığını gösterin.
:::
