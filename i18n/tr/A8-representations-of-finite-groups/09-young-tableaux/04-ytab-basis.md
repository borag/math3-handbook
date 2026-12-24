---
title: "Standart taban"
source: content/A8-representations-of-finite-groups/09-young-tableaux/04-ytab-basis.md
source_hash: "0514811d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Politabloitler $S^\lambda$'yı gerer, ama sayıları $n!$'dir ve bağımsız olmaktan uzaktırlar. Bu kısım, standart tabloların politabloitlerinin bir taban oluşturduğunu gösterir. Bağımsızlık tabloitler üzerindeki bir sıralamadan, germe ise her politabloidi yeniden yazan bağıntılardan gelir.

## Tabloitler için baskınlık

Şekli $\lambda$ olan bir $\{t\}$ tabloidi ve $k = 1, \dots, n$ için $m_{ik}(t)$, $\{t\}$'nin ilk $i$ satırındaki $\le k$ olan elemanların sayısı olsun. Bütün $i$ ve $k$ için $m_{ik}(s) \ge m_{ik}(t)$ ise $\{s\}$, $\{t\}$'ye baskındır deriz ve $\{s\} \trianglerighteq \{t\}$ yazarız. Bu sayıların hepsi eşitse her satırda aynı sayılar vardır, dolayısıyla $\{s\} = \{t\}$ olur. Demek ki bu bir kısmi sıralamadır; $\{s\} \trianglerighteq \{t\}$ ve $\{s\} \ne \{t\}$ olduğunda $\{s\} \triangleright \{t\}$ yazarız. Yukarıdaki satırlarda küçük sayıların bulunması bir tabloidi büyütür. @fig:ytab-dominance-tabloids, şekli $(2, 2)$ olan altı tabloit üzerindeki sıralamayı gösterir.

::: figure fig:ytab-dominance-tabloids {fig=a8-ytab-dominance-tabloids width=0.95}
Şekli $(2, 2)$ olan altı tabloit üzerindeki baskınlık sıralaması; büyük tabloitler daha yukarıdadır ve her örtme için bir ayrıt vardır. En büyük tabloit $\{12|34\}$, en küçüğü $\{34|12\}$'dir. $\{14|23\}$ ve $\{23|14\}$ tabloitleri karşılaştırılabilir değildir.
:::

::: lemma lem:ytab-dominance-tabloids (Tabloitler için baskınlık) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
$t$, şekli $\lambda$ olan bir Young tablosu olsun.

1. $k < l$ ise ve $k$, $\{t\}$'nin $l$'den daha aşağıdaki bir satırındaysa $(k\ l)\{t\} \triangleright \{t\}$ olur.
2. $t$ standart ise ve $q \in C_t$, $q \ne 1$ ise $\{qt\} \triangleleft \{t\}$ olur.
:::

::: proof
1. $a < b$ olmak üzere $l$ $a$ satırında, $k$ $b$ satırında olsun ve $s = (k\ l)t$ alın. $r < k$ için ve $r \ge l$ için $\le r$ olan elemanlar $s$'de ve $t$'de aynı satırlardadır. $k \le r < l$ için $k$ elemanı $b$ satırından yukarıya, $a$ satırına taşınır ve $\le r$ olan öteki elemanlar yerinde kalır. Demek ki $a \le i < b$ için $m_{ir}(s) = m_{ir}(t) + 1$, öteki $i$'ler için $m_{ir}(s) = m_{ir}(t)$ olur.
2. Bir tablonun bir sütunundaki iki sayıdan büyük olanı küçük olanın üstündeyse bu iki sayıya inversiyon diyelim. İddiayı $s = qt$ için, $s$'nin inversiyon sayısı üzerinde tümevarımla ispatlıyoruz. $s$'nin sütunları, $t$'nin sütunlarıyla aynı kümeleri içerir. $s$'nin inversiyonu yoksa sütunları artar, dolayısıyla $s = t$ ve $q = 1$ olur. Aksi hâlde $s$'nin bir sütununda, $k < l$ olmak üzere $l$'nin $k$'nin üstünde olduğu iki komşu kutu vardır. Bunların yerlerini değiştirmek $s' = (k\ l)s = (k\ l)q\,t$ verir; $(k\ l)q \in C_t$'dir ve bir inversiyon eksilir. Madde 1 gereğince $\{s\} \triangleleft \{s'\}$ olur. Tümevarımla $\{s'\} \trianglelefteq \{t\}$ olur; $s' = t$ olduğunda eşitlik vardır. Demek ki $\{s\} \triangleleft \{t\}$'dir.
:::

Demek ki standart bir $t$ için $\{t\}$ tabloidi $e_t$'de $1$ katsayısıyla geçer ve $e_t$'nin öteki her tabloidi kesin olarak onun altındadır.

## Garnir bağıntıları

Sayılardan oluşan bir $A$ kümesi için $S_A$, $A$'nın, öteki bütün sayıları sabit bırakan permütasyonlarının grubu olsun.

::: proposition prop:ytab-garnir (Garnir bağıntıları) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$t$, şekli $\lambda$ olan bir Young tablosu olsun. $|A| + |B| > \lambda'_j$ olmak üzere $A$, $t$'nin $j$ sütunundaki sayılardan, $B$ de $j + 1$ sütunundaki sayılardan oluşan birer küme olsun. $\pi$, $S_A \times S_B$'nin $S_{A \cup B}$'deki sol yan kümelerinin bir temsilciler kümesini tarasın. O zaman
$$ \sum_\pi \varepsilon(\pi)\, e_{\pi t} = 0 . $$ {#eq:ytab-garnir}
:::

::: proof
$G = S_{A \cup B}$ ve $G^- = \sum_{\sigma \in G}\varepsilon(\sigma)\sigma$ alın. $q \in C_t$ olsun. $qt$'de $A$'nın sayıları yine $j$ sütununda, $B$'ninkiler de $j + 1$ sütunundadır ve her sütunda farklı satırlardadır. Bu iki sütunun en çok $\lambda'_j$ satırı vardır. $|A| + |B| > \lambda'_j$ olduğundan $qt$'nin bir satırı hem bir $a \in A$ hem bir $b \in B$ içerir. $(a\ b)$ transpozisyonu $G$'dedir ve $\{qt\}$'yi sabit bırakır. @lem:ytab-submodule lemmasının 1. maddesindeki gibi, $G$'yi $\{1, (a\ b)\}$'nin yan kümelerine ayırınca $G^-\{qt\} = 0$ elde edilir. Demek ki $G^-e_t = \sum_q \varepsilon(q)G^-\{qt\} = 0$'dır. Şimdi $H = S_A \times S_B$ ve $H^- = \sum_{h \in H}\varepsilon(h)h$ olsun. O zaman $G^- = \sum_\pi \varepsilon(\pi)\pi H^-$ olur. $H \subseteq C_t$ olduğundan @lem:ytab-polytabloid-action, $H^-e_t = \sum_h \varepsilon(h)^2 e_t = |H|e_t$ verir. Demek ki $0 = G^-e_t = |H|\sum_\pi \varepsilon(\pi)\pi e_t$ olur ve bu, @eq:ytab-garnir eşitliğidir.
:::

@eq:ytab-garnir özdeşliklerinin her birine **Garnir bağıntısı** (Garnir relation) denir. Bu bağıntı, $t$'nin bir satırında bir iniş olduğunda kullanılır. $t$'nin sütunları artsın ve $t(i, j) > t(i, j + 1)$ olsun. $A$ olarak $j$ sütununun $i$ satırından aşağıya doğru olan sayılarını, $B$ olarak da $j + 1$ sütununun $1$ satırından $i$ satırına kadar olan sayılarını alın. O zaman $|A| + |B| = \lambda'_j + 1$ olur ve $B$'nin her sayısı $A$'nın her sayısından küçüktür:
$$ t(1, j + 1) < \dots < t(i, j + 1) < t(i, j) < t(i + 1, j) < \cdots . $$
$S_A \times S_B$'nin bir yan kümesi, $A$'nın yerlerine gelen kümeyle belirlenir. Demek ki $\pi$ için, bir $A' \subseteq A$ kümesi ile aynı büyüklükte bir $B' \subseteq B$ kümesinin yerlerini değiştiren permütasyonları alabiliriz. $\pi = 1$ terimi $e_t$'dir ve bağıntı $e_t$'yi öteki terimlerle yazar. @fig:ytab-garnir, $A = \{4\}$ ve $B = \{2, 3\}$ ile $t = 12|43$ durumunu gösterir. $(2\ 4)$ ve $(3\ 4)$ terimleri $e_{12|43} = e_{14|23} + e_{12|34}$ verir. $14|23$'ün ikinci sütununu sıralamak $e_{14|23} = -e_{13|24}$ verir, dolayısıyla
$$ e_{12|43} = e_{12|34} - e_{13|24} . $$

::: figure fig:ytab-garnir {fig=a8-ytab-garnir width=0.95}
$(2, 2)$ şekli için bir düzleştirme adımı. $12|43$ tablosunun ikinci satırında $4 > 3$ inişi vardır. $A = \{4\}$ ve $B = \{2, 3\}$ için Garnir bağıntısı, onun politabloidini $12|34$ ve $13|24$ standart tablolarıyla yazar.
:::

## Taban

::: theorem thm:ytab-standard-basis (Standart taban) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Şekli $\lambda$ olan standart $t$ tablolarının $e_t$ politabloitleri $S^\lambda$'nın bir tabanını oluşturur. Her politabloit bunların tam sayı katsayılı bir bileşimidir.
:::

::: proof
Bağımsızlık. Standart bir tablonun satırları artar, dolayısıyla tablo tabloidiyle belirlenir ve birbirinden farklı $t_1, \dots, t_m$ standart tablolarının tabloitleri de birbirinden farklıdır. En az bir $c_k \ne 0$ ile $\sum_k c_k e_{t_k} = 0$ olduğunu varsayın. $c_k \ne 0$ olan $t_k$'ler arasından $\{t_1\}$'i maksimal olan birini, diyelim $t_1$'i, seçin. @lem:ytab-dominance-tabloids lemmasının 2. maddesi gereğince $e_{t_k}$'nin her tabloidi $\trianglelefteq \{t_k\}$'dir. Demek ki $\{t_1\}$, $c_k \ne 0$ olan başka hiçbir $e_{t_k}$'de geçmez, çünkü $\{t_1\} \triangleleft \{t_k\}$ maksimallikle çelişirdi. Toplamdaki katsayısı $c_1 \ne 0$'dır; bu bir çelişkidir.

Germe. @lem:ytab-polytabloid-action gereğince $q \in C_t$ için $e_{qt} = \pm e_t$ olur. Demek ki her politabloit, sütunları artan bir $t$ tablosu için $\pm e_t$'dir. Böyle bir $t$ için ve $k \le n$ için $c_{jk}(t)$, ilk $j$ sütundaki $\le k$ olan elemanların sayısı olsun. Bütün $j, k$ için $c_{jk}(s) \ge c_{jk}(t)$ ise ve bu eşitsizliklerin en az biri kesinse $[s] \triangleright [t]$ yazın. Bir $e_t$'nin standart politabloitlerin tam sayı katsayılı bir bileşimi olmadığını varsayın ve böyle $t$'ler arasından $[t]$'si maksimal olan birini seçin. O zaman $t$ standart değildir, dolayısıyla bir satırında bir iniş vardır. Yukarıdaki Garnir bağıntısını uygulayın: $e_t = -\sum_{\pi \ne 1}\varepsilon(\pi)e_{\pi t}$ olur ve $s$, $\pi t$'nin sütunlarını sıralayarak elde edilen tablo olmak üzere $e_{\pi t} = \pm e_s$'dir. $\pi t$ tablosu, $j$ sütunundaki $A' \subseteq A$ ile $j + 1$ sütunundaki $B' \subseteq B$'nin yerlerini değiştirir; burada $|A'| = |B'| \ge 1$'dir ve $B'$'nün her sayısı $A'$'nün her sayısından küçüktür. Her $k$ için $j$ sütunu, $\le k$ olan elemanlardan en az yitirdiği kadarını kazanır; $k = \max B'$ için ise yitirdiğinden fazlasını kazanır. $j$ ve $j + 1$ sütunlarının birlikte oluşturduğu küme aynı kalır, öteki sütunların kümeleri de aynı kalır. Demek ki bütün $k$'ler için $c_{jk}(s) \ge c_{jk}(t)$ olur, $k = \max B'$ için eşitsizlik kesindir, öteki $c_{ik}$'ler değişmez ve $[s] \triangleright [t]$ olur. $t$'nin seçimi gereğince her $e_s$ standart politabloitlerin tam sayı katsayılı bir bileşimidir; o zaman $e_t$ de öyledir ve bu bir çelişkidir.
:::

::: corollary cor:ytab-dimension ($\chi^\lambda$'nın derecesi) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$\dim S^\lambda = \chi^\lambda(1) = f^\lambda$, yani şekli $\lambda$ olan standart tabloların sayısıdır. Standart politabloitlerin tabanında her $\sigma \in S_n$, $S^\lambda$ üzerinde elemanları tam sayı olan bir matrisle etki eder.
:::

::: proof
Birinci iddia @thm:ytab-standard-basis ve @thm:ytab-irreducible teoremlerinden çıkar. İkincisi için, $\sigma e_t = e_{\sigma t}$ bir politabloittir, dolayısıyla @thm:ytab-standard-basis gereğince koordinatları tam sayıdır.
:::

Bu, Young'ın doğal temsilidir. @cor:ytab-rational sonucunu, rasyonel matrislerden tam sayı matrislerine geçerek iyileştirir.

## Matrisleri hesaplama

Bağımsızlığın ispatı koordinatları da bulur. Bir tabloidi, $1, 2, \dots, n$ sayılarının satırlarından oluşan kelime olarak yazın. $\{s\} \triangleright \{t\}$ ise $m_{ik}$'nin tanımı, farklı satırlarda bulunan ilk $k$ sayısının $\{s\}$'de daha yukarıda olduğunu gösterir. Demek ki $\{s\}$'nin kelimesi sözlük sırasında daha küçüktür. Dolayısıyla standart $t$'ler üzerinden $v = \sum_t c_t e_t$ için, $v$'nin kelimesi en küçük olan tabloidi, $c_t \ne 0$ olan bir $t$ için $\{t\}$'dir ve $v$'deki katsayısı $c_t$'dir.

::: algorithm alg:ytab-specht (Bir Specht modülünün matrisleri)
Girdi: $n$'nin bir $\lambda$ bölüntüsü ve $\sigma \in S_n$. Çıktı: $\sigma$'nın $S^\lambda$ üzerindeki, standart politabloitlerin tabanındaki matrisi.

1. Standart tabloları @alg:ytab-standard ile listeleyin.
2. Her standart $t$ için $v = e_{\sigma t}$'yi tabloitler tabanında alın. $v = 0$ olana kadar şunu yineleyin: $v$'nin kelimesi en küçük olan $\{s\}$ tabloidini alın, $c$ katsayısını $s$'deki koordinat olarak kaydedin ve $v$'den $ce_s$'yi çıkarın.
3. $e_{\sigma t}$'nin koordinatları $t$'nin sütununu oluşturur.
:::

```go file=examples/A8/young/young.go region=specht
for len(w) > 0 {
    top := ""
    for k := range w {
        if top == "" || k < top {
            top = k
        }
    }
    s, ok := index[top]
    if !ok {
        panic("young: the vector is not in the Specht module")
    }
    c := w[top]
    x[s] = c
    for k, a := range Polytabloid(std[s]) {
        w[k] -= c * a
        if w[k] == 0 {
            delete(w, k)
        }
    }
}
```

$S^{(2, 1)}$ için, $e_{12|3}, e_{13|2}$ tabanıyla, program şunu bulur:
$$ (1\ 2) \mapsto \begin{pmatrix} 1 & 0 \\ -1 & -1 \end{pmatrix}, \qquad (2\ 3) \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
Paketin testi, $n \le 4$ için bu matrislerin permütasyonlar gibi çarpıldığını, $n \le 5$ için de izlerinin $\chi^\lambda$'nın değerleri olduğunu kontrol eder.

::: check chk:ytab-basis
1. $\{13|24\} \trianglerighteq \{14|23\}$ midir? $\{14|23\} \trianglerighteq \{23|14\}$ midir?
2. $e_{21|3}$'ü $e_{12|3}, e_{13|2}$ tabanında yazın.
3. Yukarıdaki iki matrisin çarpımının izini hesaplayın ve $\chi^{(2, 1)}$'in bir $3$-devirdeki değeriyle karşılaştırın.
:::
