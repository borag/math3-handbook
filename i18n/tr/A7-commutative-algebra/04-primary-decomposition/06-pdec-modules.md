---
title: "Modüller"
source: content/A7-commutative-algebra/04-primary-decomposition/06-pdec-modules.md
source_hash: "b084f493"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Noether'in A4, @thm:noeth-lasker-noether için verdiği ispat bir ideali indirgenemez parçalara ayırır ve her parçanın primer olduğunu gösterir. İspatın hiçbir yerinde idealin $A$'nın içinde bulunması gerekmez. Bu kısım aynı ispatı bir $M$ Noether modülünün bir $N$ alt modülü için yürütür ve radikalleri $M/N$'nin ilişkili asalları olarak bulur.

## Primer ve indirgenemez alt modüller

::: definition def:pdec-primary-submodule (Primer alt modül)
$M$ bir $A$-modülü olsun. Bir $N \neq M$ alt modülüne, $M/N$ üzerindeki her sıfır bölen $M/N$ üzerinde nilpotent ise **primer alt modül** (primary submodule) denir. Yani, bir $x \in M \setminus N$ için $ax \in N$ ise bir $n \ge 1$ için $a^n M \subseteq N$ olur.
:::

::: lean def:pdec-primary-submodule
:::

$M = A$ için bu, primer bir idealdir. Genel olarak $\operatorname{Ann}(M/N)$ ideali primerdir. $b \notin \operatorname{Ann}(M/N)$ olmak üzere $ab \in \operatorname{Ann}(M/N)$ olsun. O zaman bir $x \in M$ için $bx \notin N$ ve $a(bx) \in N$, dolayısıyla $a^n M \subseteq N$ ve $a^n \in \operatorname{Ann}(M/N)$ olur. Demek ki $\mathfrak{p} = \operatorname{rad}(\operatorname{Ann}(M/N))$ asaldır ve $N$'ye $\mathfrak{p}$-primer alt modül deriz. $\mathfrak{p}$ asalı, bir $n$ için $a^n M \subseteq N$ olan $a$'ların kümesidir. $\mathfrak{p}$-primer alt modüllerin sonlu bir $N = N_1 \cap \dots \cap N_r$ kesişimi $\mathfrak{p}$-primerdir. $\operatorname{Ann}(M/N)$ ideali $\operatorname{Ann}(M/N_i)$'lerin kesişimidir, dolayısıyla radikali $\mathfrak{p}$'dir. $ax \in N$ ve $x \notin N$ ise bir $j$ için $x \notin N_j$, dolayısıyla $a \in \mathfrak{p}$ ve bir $n$ için $a^n M \subseteq N$ olur.

::: definition def:pdec-irreducible (İndirgenemez alt modül)
$M$'nin bir $N \neq M$ alt modülüne, $N_1$ ve $N_2$ alt modülleri için $N = N_1 \cap N_2$ olması $N = N_1$ ya da $N = N_2$ olmasını gerektiriyorsa $M$'nin bir **indirgenemez alt modül**ü (irreducible submodule) denir. $M = A$ için buna **indirgenemez ideal** (irreducible ideal) denir.
:::

::: lean def:pdec-irreducible
:::

$\mathbb{Z}$ içinde indirgenemez idealler $(0)$ ve $p$ asal, $n \ge 1$ olmak üzere $(p^n)$'lerdir. İndirgenemez bir ideal aşağıdaki @prop:pdec-irreducible-primary gereğince primerdir, dolayısıyla bu listededir. Tersine, $(p^n)$'yi içeren idealler bir zincir oluşturur ve $(0)$, sıfırdan farklı iki idealin kesişimi değildir. $k[x, y]$ içinde $(x^2, y)$ ve $(x, y^3)$ idealleri indirgenemezdir (@exr:pdec-staircase), ama $(x, y)^2 = (x^2, y) \cap (x, y^2)$ indirgenemez değildir.

::: proposition prop:pdec-irreducible-primary (İndirgenemez alt modüller primerdir)
$M$ bir Noether $A$-modülü olsun.

1. Her $N \neq M$ alt modülü sonlu sayıda indirgenemez alt modülün bir kesişimidir.
2. $M$'nin her indirgenemez alt modülü primerdir.
:::

::: proof
1\. madde için, böyle bir ifadesi olmayan $N \neq M$ alt modüllerinin kümesinin boş olmadığını varsayalım. $M$ Noether olduğundan bu kümenin bir $N$ maksimal elemanı vardır. O zaman $N$ indirgenemez değildir, dolayısıyla $N_1 \neq N$ ve $N_2 \neq N$ olmak üzere $N = N_1 \cap N_2$ olur. İkisi de $M$ değildir, çünkü $N = M \cap N_2$ olması $N = N_2$ verirdi. Maksimallik gereğince ikisi de indirgenemez alt modüllerin sonlu kesişimleridir, $N$ de öyledir; bu bir çelişkidir.

2\. madde için $N$ indirgenemez ve $\bar M = M/N$ olsun. $\bar M$'nin alt modülleri, kesişimlerle birlikte, $M$'nin $N$'yi içeren alt modülleriyle eşleşir, dolayısıyla $0$, $\bar M$ içinde indirgenemezdir. $a \in A$, $\bar M$ içindeki bir $\bar x \neq 0$ elemanını sıfırlasın. $\bar M$ üzerinde $a^n$ ile çarpmanın $K_n$ çekirdekleri artan bir zincir oluşturur, dolayısıyla bir $n$ için $K_n = K_{n + 1}$ olur. $a^n \bar M \cap K_1 = 0$ olduğunu iddia ediyoruz. $y = a^n z$ ve $ay = 0$ ise $z \in K_{n + 1} = K_n$, dolayısıyla $y = 0$ olur. Şimdi, $\bar x$'i içerdiğinden $K_1 \neq 0$ olur. $0$ indirgenemez olduğundan $a^n \bar M = 0$, yani $a^n M \subseteq N$ olur.
:::

::: lean prop:pdec-irreducible-primary
:::

$M = A$ için bu, $\operatorname{Ann}(b^n)$ sıfırlayanlarının yerinde $a^n$'nin çekirdekleri olmak üzere, A4, @thm:noeth-lasker-noether ispatıdır. Primer bir ideal indirgenemez olmayabilir: $(x, y)^2$, @prop:pdec-maximal-radical gereğince primerdir.

## Alt modüllerin ayrışımları

::: corollary cor:pdec-modules (Modüllerin primer ayrışımı)
$A$ Noether halkası, $M$ sonlu üreteçli bir $A$-modülü ve $N \neq M$ bir alt modül olsun.

1. $N_i$'si $\mathfrak{p}_i$-primer bir alt modül olan, $\mathfrak{p}_i$'leri birbirinden farklı olan ve hiçbir $N_i$'si ötekilerin kesişimini içermeyen bir $N = N_1 \cap \dots \cap N_r$ ayrışımı vardır.
2. Böyle her ayrışım için $\{\mathfrak{p}_1, \dots, \mathfrak{p}_r\} = \operatorname{Ass}(M/N)$ olur.
:::

::: proof
$M$ modülü A4, @prop:noeth-fg-module gereğince Noether'dir. @prop:pdec-irreducible-primary önermesinin 1. maddesi $N$'yi, 2. madde gereğince primer olan indirgenemez alt modüllerin sonlu bir kesişimi olarak yazar. İdeallerde olduğu gibi, radikali aynı olan parçaları birleştirin, sonra fazlalık olanları atın.

2\. madde için önce $\operatorname{Ass}(M/N_i) = \{\mathfrak{p}_i\}$ olduğunu gösteriyoruz. $M/N_i$ içinde $\bar x \neq 0$ ve $a \bar x = 0$ olsun. O zaman bir $n$ için $a^n M \subseteq N_i$, dolayısıyla $a \in \mathfrak{p}_i$ olur. Demek ki $\operatorname{Ann}(\bar x) \subseteq \mathfrak{p}_i$ olur. $\operatorname{Ann}(\bar x) = \mathfrak{p}$ asal ise $\operatorname{Ann}(M/N_i)$'yi içerir, dolayısıyla $\mathfrak{p}_i$ radikalini içerir ve $\mathfrak{p} = \mathfrak{p}_i$ olur. $\operatorname{Ass}(M/N_i)$ kümesi @prop:pdec-ass-nonempty gereğince boş değildir, dolayısıyla $\{\mathfrak{p}_i\}$'dir.

$M/N \to \bigoplus_i M/N_i$ dönüşümü birebirdir, çünkü çekirdeği $\bigcap_i N_i / N = 0$'dır. @prop:pdec-ass-exact önermesinin 1. maddesi $\operatorname{Ass}(M/N) \subseteq \operatorname{Ass}(\bigoplus_i M/N_i)$ verir ve $r$ üzerinde tümevarımla, bu sonuncunun $\bigcup_i \operatorname{Ass}(M/N_i) = \{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$ içinde olduğunu gösterir. Tersine, $i$'yi sabit tutun ve $N'_i = \bigcap_{j \neq i} N_j$ koyun. O zaman $N'_i \cap N_i = N$, dolayısıyla $N'_i / N$, $M/N_i$'nin içine birebir olarak gider. Ayrışım minimal olduğundan $0$ değildir. Demek ki $\operatorname{Ass}(N'_i/N)$ boş değildir ve $\operatorname{Ass}(M/N_i) = \{\mathfrak{p}_i\}$ içindedir. $N'_i/N \subseteq M/N$ olduğundan $\mathfrak{p}_i \in \operatorname{Ass}(M/N)$ elde ederiz.
:::

::: lean cor:pdec-modules
:::

$M = A$ ve $N = I$ için bu, @prop:pdec-ass-decomposition önermesini başka bir yoldan yeniden verir. İkinci teklik teoremi modüller için de geçerlidir. $\mathfrak{p}_i$'nin içinde başka hiçbir $\mathfrak{p}_j$ yoksa $\mathfrak{p}_i$'ye yalıtılmış deyin. O zaman $N_i$, bir $s \notin \mathfrak{p}_i$ için $sx \in N$ olan $x \in M$'lerin kümesidir. $s \notin \mathfrak{p}_i$ olmak üzere $sx \in N \subseteq N_i$ ise $N_i$, $\mathfrak{p}_i$-primer olduğundan $x \in N_i$ olur. Tersine, her $j \neq i$ için bir $s_j \in \mathfrak{p}_j \setminus \mathfrak{p}_i$ elemanının, $M$'yi $N_j$'nin içine gönderen bir kuvveti vardır. Bu kuvvetlerin $s$ çarpımı $\mathfrak{p}_i$'nin dışındadır ve her $x \in N_i$ için $sx \in N$ olur.

::: example ex:pdec-module-z (Gömülü asalı olan bir modül)
$M = \mathbb{Z} \oplus \mathbb{Z}/2$ ve $N = 0$ olsun. $(1, 0)$ elemanının sıfırlayanı $(0)$, $(0, 1)$'inki $(2)$'dir, dolayısıyla iki asal da $\operatorname{Ass} M$'nin içindedir. $0 \to \mathbb{Z} \to M \to \mathbb{Z}/2 \to 0$ için @prop:pdec-ass-exact önermesinin 1. ve 2. maddeleri başkalarının olmadığını gösterir. Demek ki $\operatorname{Ass} M = \{(0), (2)\}$ olur ve $(2)$ gömülüdür. İki ayrışım şunlardır:
$$ 0 = (0 \oplus \mathbb{Z}/2) \cap (\mathbb{Z} \oplus 0) = (0 \oplus \mathbb{Z}/2) \cap \mathbb{Z}(1, 1) . $$
$0 \oplus \mathbb{Z}/2$'ye göre bölüm modülü $\mathbb{Z}$'dir, dolayısıyla bu parça $(0)$-primerdir. $\mathbb{Z} \oplus 0$'a ve $\mathbb{Z}(1, 1)$'e göre bölüm modüllerinin ikişer elemanı vardır, dolayısıyla bu parçalar $(2)$-primerdir. Yalıtılmış $0 \oplus \mathbb{Z}/2$ parçası ikisinde de burulma alt modülüdür, gömülü parça ise hareket eder.
:::

::: check chk:pdec-modules
1. $2\mathbb{Z} \oplus 3\mathbb{Z} = (2\mathbb{Z} \oplus \mathbb{Z}) \cap (\mathbb{Z} \oplus 3\mathbb{Z})$'nin $\mathbb{Z}^2$ içinde bir primer ayrışım olduğunu gösterin ve $\operatorname{Ass}(\mathbb{Z}^2 / (2\mathbb{Z} \oplus 3\mathbb{Z}))$'yi bulun.
2. $0$, $\mathbb{Z}/4$ içinde indirgenemez midir? Ya $\mathbb{Z}/6$ içinde?
3. Hangi $a \ge 1$'ler için $0 = (0 \oplus \mathbb{Z}/2) \cap \mathbb{Z}(a, 1)$, $\mathbb{Z} \oplus \mathbb{Z}/2$ içinde bir primer ayrışımdır?
:::
