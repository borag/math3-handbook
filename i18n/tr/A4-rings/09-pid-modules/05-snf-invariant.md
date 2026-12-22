---
title: Yapı teoremi, değişmez çarpan biçimi
source: content/A4-rings/09-pid-modules/05-snf-invariant.md
source_hash: "7f0f0ad5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi parçaları bir araya getiriyoruz. Sonlu üreteçli bir modül $R^n$'nin bir bölüm modülüdür ve uyumlu tabanlar bu bölüm modülünü devirli modüllerin direkt toplamı yapar.

::: theorem thm:snf-structure (Esas ideal bölgesi üzerinde sonlu üreteçli modüller)
$R$ bir esas ideal bölgesi ve $M$ sonlu üreteçli bir $R$-modül olsun. O zaman
$$ M \cong R^s \oplus R/(d_1) \oplus R/(d_2) \oplus \dots \oplus R/(d_t) $$
olur. Burada $s \geq 0$ bir tam sayıdır ve $d_1, \dots, d_t$, $R$'nin sıfır olmayan, tersinir olmayan ve $d_1 \mid d_2 \mid \dots \mid d_t$ koşulunu sağlayan elemanlarıdır.
:::

::: proof
$M$, $n$ elemanla gerilsin ve $\pi: R^n \to M$ standart tabanı bu elemanlara götürsün. $\pi$ örtendir, bu yüzden birinci izomorfizma teoremi gereğince $K = \ker \pi$ için $M \cong R^n / K$ olur. @prop:snf-stacked gereğince $K \subseteq R^n$ için $e_1, \dots, e_n$ ve $d_1, \dots, d_r$ uyumlu tabanları vardır. @cor:snf-quotient-of-stacked gereğince
$$ M \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} . $$
$d_i$ tersinir ise $(d_i) = R$ ve $R/(d_i) = 0$ olur, bu yüzden bu toplam terimlerini dışarıda bırakırız. $d_1 \mid d_2 \mid \dots$ olduğundan tersinir elemanlar başta gelir: $d_i$ tersinir ve $j < i$ ise $d_j$ bir tersinir elemanı böler ve kendisi de tersinirdir. Geriye kalan elemanlar sıfırdan farklıdır, tersinir değildir ve hâlâ sırayla birbirini böler. $s = n - r$ alın ve onları yeniden $d_1, \dots, d_t$ diye numaralandırın.
:::

@thm:snf-structure, bir esas ideal bölgesi üzerinde **sonlu üreteçli modüller için yapı teoremi**dir (structure theorem for finitely generated modules). $R$ içinde hesap yapabildiğimizde ispat yapıcıdır: üreteçleri seçin, bir sunum matrisi bulun ve onu Smith normal biçimine indirgeyin. @sec:snf-uniqueness, $s$ ve $d_i$ elemanlarının, tersinir çarpanlar farkıyla, yalnızca $M$'ye bağlı olduğunu ispatlar.

::: definition def:snf-invariant-factors (Modülün değişmez çarpanları)
@thm:snf-structure içinde, her biri bir tersinir çarpan farkıyla belirli olan $d_1, \dots, d_t$ elemanlarına $M$ için **modülün değişmez çarpanları** (invariant factors of a module), $s$ tam sayısına da $M$'nin *rankı* denir.
:::

::: lean def:snf-invariant-factors
:::

$\mathbb{Z}$ üzerinde $d_i$ elemanlarını pozitif alırız ve bunlar A3'teki değişmez çarpanlardır (@def:fab-invariant-factors). $F[x]$ üzerinde onları monik alırız. Bir matrisin $V_A$ modülü için bunlar, A2'deki (@def:rcf-invariant-factors) değişmez çarpanların $1$ olmayanlarıdır; Bölüm 10 bunu gösterir. $M$ serbest ise $M$'nin rankı serbest bir modülün rankı ile (@def:modh-rank) aynıdır, çünkü o zaman @thm:snf-uniqueness gereğince $t = 0$ olur.

::: example ex:snf-structure (Değişmez çarpan biçiminde modüller)
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ modülü $\operatorname{diag}(4, 6)$ ile sunulur. Minörleri $\Delta_1 = 2$ ve $\Delta_2 = 24$ verir. Bu yüzden Smith normal biçimi $\operatorname{diag}(2, 12)$'dir ve $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/12$ olur. Değişmez çarpanlar $2, 12$'dir ve rank $0$'dır.
2. $\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{pmatrix}$ matrisi için $\Delta_1 = 1$, $\Delta_2 = 3$ ve determinant $0$'dır. Bu yüzden Smith normal biçimi $\operatorname{diag}(1, 3, 0)$'dır ve sunduğu grup, rankı $1$ ve tek değişmez çarpanı $3$ olan $\mathbb{Z} \oplus \mathbb{Z}/3$'tür.
3. $A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ için, @ex:snf-two-reductions gereğince $\mathbb{Q}[x]$ üzerinde $V_A$ modülü $\mathbb{Q}[x]/((x - 2)^2)$'dir. Rankı $0$'dır ve tek değişmez çarpanı $(x - 2)^2$'dir.
4. $R^n$'nin rankı $n$'dir ve değişmez çarpanı yoktur. Sıfır modülün rankı $0$'dır ve değişmez çarpanı yoktur.
:::

Sonraki örnek izomorfizmayı çizer.

::: example ex:snf-lattice-quotient (Düzlem kafesinin bir bölüm grubu)
$N \subseteq \mathbb{Z}^2$, $A = \begin{pmatrix} 2 & 6 \\ 4 & 2 \end{pmatrix}$ matrisinin sütunları olan $(2, 4)$ ve $(6, 2)$ ile gerilsin. @alg:snf-smith, $\operatorname{diag}(2, 10)$ sonucunu verir ve
$$ P = \begin{pmatrix} 1 & 0 \\ 2 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -3 \\ 0 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 \\ 0 & 10 \end{pmatrix} . $$
$v \mapsto Pv$ dönüşümü $N$'yi $2\mathbb{Z} \oplus 10\mathbb{Z}$'ye örten biçimde götürür. Bu yüzden
$$ (a, b) \mapsto (a \bmod 2, \ (2a - b) \bmod 10) $$
bir $\mathbb{Z}^2 / N \to \mathbb{Z}/2 \oplus \mathbb{Z}/10$ izomorfizmasıdır. Grubun $20 = |\det A|$ elemanı vardır. $(1, 2)$ sınıfının mertebesi $2$, $(0, 1)$ sınıfının mertebesi $10$'dur. @fig:snf-lattice-quotient, $N$'nin bir paralelkenarındaki her noktayı görüntüsüyle etiketler.
:::

::: figure fig:snf-lattice-quotient {fig=a4-snf-lattice-quotient width=0.85}
$N$, $(2, 4)$ ve $(6, 2)$ ile gerildiğinde $\mathbb{Z}^2 / N$ bölüm grubu. Daire içine alınan noktalar $N$'nin noktalarıdır. Kenarlarından ikisi dâhil, $\mathbb{Z}^2$'nin boyalı paralelkenardaki yirmi noktası yirmi farklı sınıfta yer alır. Her nokta, sınıfının $\mathbb{Z}/2 \oplus \mathbb{Z}/10$ içindeki $(a \bmod 2, (2a - b) \bmod 10)$ ikilisini taşır.
:::

Rankı $0$ olan bir modül için son değişmez çarpanın kendine özgü bir anlamı vardır.

::: proposition prop:snf-annihilator (Son değişmez çarpan)
$M$, rankı $0$ ve değişmez çarpanları $d_1 \mid \dots \mid d_t$ olan sonlu üreteçli bir $R$-modül olsun. O zaman $\operatorname{Ann}(M) = (d_t)$ olur ve $M$'nin bir elemanının sıfırlayanı $(d_t)$'dir.
:::

::: proof
$M = R/(d_1) \oplus \dots \oplus R/(d_t)$ yazın. $d_i \mid d_t$ olduğundan $d_t$ her toplam terimini sıfırlar, bu yüzden $(d_t) \subseteq \operatorname{Ann}(M)$ olur. $m = (0, \dots, 0, 1)$ elemanı için $\operatorname{Ann}(m) = (d_t)$ olur, bu yüzden $\operatorname{Ann}(M) \subseteq \operatorname{Ann}(m) = (d_t)$ olur.
:::

$R = \mathbb{Z}$ için bu, sonlu bir değişmeli grubun, mertebesi grubun üssü olan bir elemanı bulunduğunu söyler; A3'teki @prop:fab-exponent-element gibi. $V_A$ için ise son değişmez çarpanın $A$'nın minimal polinomu olduğunu söyler.

::: check chk:snf-invariant
1. $\mathbb{Z}/6 \oplus \mathbb{Z}/10 \oplus \mathbb{Z}/15$ modülünün değişmez çarpanlarını bulun.
2. $\mathbb{Q}[x]$-modülü $M$, $\operatorname{diag}(x, x(x - 1))$ ile sunuluyor. Değişmez çarpanlarını ve $\operatorname{Ann}(M)$'yi bulun.
3. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ modülünün sıfırlayanını ve sıfırlayanı aynı ideal olan bir elemanını bulun.
:::
