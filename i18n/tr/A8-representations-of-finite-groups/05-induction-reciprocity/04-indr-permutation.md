---
title: "Permütasyon karakterleri"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/04-indr-permutation.md
source_hash: "51cd793c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ sonlu bir $X$ kümesi üzerinde etki etsin. @def:rgal-permutation tanımındaki $\mathbb{C}X$ permütasyon temsilinin, $ge_x = e_{gx}$ olan bir $e_x$ tabanı vardır. $g$'nin matrisi bir permütasyon matrisidir ve izi, $g$'nin sabit bıraktığı noktaları sayar. Bu kısım böyle karakterleri indüklenmiş karakterler olarak okur ve onları ayrıştırmak için karşılıklılığı kullanır.

## Sabit noktalar

::: definition def:indr-permutation-character (Permütasyon karakteri)
$G$ sonlu bir $X$ kümesi üzerinde etki etsin. $\mathbb{C}X$'in $\pi$ karakterine etkinin **permütasyon karakteri** (permutation character) denir; şöyledir:
$$ \pi(g) = |\{x \in X : gx = x\}|. $$
:::

::: lean def:indr-permutation-character
:::

Etki geçişli, $x_0 \in X$ ve $H$, $x_0$'ın sabitleyeni olsun. $gH \mapsto gx_0$ dönüşümü birebir örten bir $G/H \to X$ dönüşümüdür ve $G$'nin etkisiyle değişmelidir. @prop:indr-induced-perm gereğince
$$ \pi = \operatorname{Ind}_H^G 1. $$
Etkinin birkaç yörüngesi varsa $\pi$, yörüngelerin permütasyon karakterlerinin toplamıdır. Geçişli bir etki için karşılıklılık gereğince $\langle \pi, 1 \rangle_G = \langle 1, \operatorname{Res}1 \rangle_H = 1$ olur. Genel olarak $\langle \pi, 1 \rangle$ yörüngelerin sayısıdır; bu, Burnside lemmasının (A3, @thm:act-burnside) karakterler diliyle ifadesidir.

## Bir etkinin rankı

$G$ grubu $X \times X$ üzerinde $g(x, y) = (gx, gy)$ ile etki eder. $G$, $X$ üzerinde geçişli ise $\{(x, x)\}$ köşegeni tek bir yörüngedir.

::: definition def:indr-rank (Rank)
$G$ sonlu bir $X$ kümesi üzerinde geçişli olarak etki etsin. $G$'nin $X \times X$ üzerindeki yörüngelerinin sayısına **geçişli etkinin rankı** (rank of a transitive action) denir.
:::

::: lean def:indr-rank
:::

::: definition def:indr-doubly-transitive (İki kat geçişli etki)
$G$, $|X| \ge 2$ olan sonlu bir $X$ kümesi üzerinde etki etsin. Farklı noktalardan oluşan herhangi iki $(x, y)$ ve $(x', y')$ ikilisi için $gx = x'$ ve $gy = y'$ olan bir $g \in G$ varsa etkiye **iki kat geçişli etki** (doubly transitive action) ya da $2$-geçişli etki denir.
:::

::: lean def:indr-doubly-transitive
:::

İki kat geçişli bir etki geçişlidir. Rankı $2$'dir: $X \times X$ üzerindeki yörüngeler, köşegen ile farklı noktalardan oluşan ikililerin kümesidir. Tersine, rankı $2$ olan geçişli bir etki iki kat geçişlidir.

::: proposition prop:indr-rank (Bir permütasyon karakterinin normu)
$G$ sonlu bir $X$ kümesi üzerinde geçişli olarak etki etsin, permütasyon karakteri $\pi$ olsun ve $H$ bir noktanın sabitleyeni olsun. O zaman $\langle \pi, \pi \rangle$ etkinin rankıdır; aynı zamanda $H$'nin $X$ üzerindeki yörüngelerinin sayısıdır.
:::

::: proof
$\pi$'nin değerleri tam sayılardır. $g$ elemanı $(x, y)$ ikilisini ancak ve ancak $x$'i ve $y$'yi sabit bırakıyorsa sabit bırakır; demek ki $g$, $X \times X$'in $\pi(g)^2$ noktasını sabit bırakır. $X \times X$ üzerinde Burnside lemması gereğince
$$ \langle \pi, \pi \rangle = \frac{1}{|G|}\sum_{g \in G}\pi(g)^2 $$
sayısı, $G$'nin $X \times X$ üzerindeki yörüngelerinin sayısıdır. İkinci iddia için $\pi = \operatorname{Ind}_H^G 1$ ile karşılıklılığı kullanın:
$$ \langle \pi, \pi \rangle_G = \langle 1, \operatorname{Res}\pi \rangle_H = \frac{1}{|H|}\sum_{h \in H}\pi(h). $$
$H$ için Burnside lemması gereğince bu, $H$'nin $X$ üzerindeki yörüngelerinin sayısıdır.
:::

::: lean prop:indr-rank
:::

::: theorem thm:indr-doubly-transitive (İki kat geçişli etkiler) {lean="none: the proof needs that a permutation character of rank 2 is 1 plus an irreducible character, which rests on the decomposition into irreducible characters and is left to a later pass"}
$G$, $|X| \ge 2$ olan sonlu bir $X$ kümesi üzerinde geçişli olarak etki etsin ve permütasyon karakteri $\pi$ olsun. O zaman $\pi - 1$ bir karakterdir ve ancak ve ancak etki iki kat geçişli ise indirgenemezdir.
:::

::: proof
$\langle \pi, 1 \rangle = 1$ olduğundan aşikâr karakter $\pi$'nin katlılığı $1$ olan bir indirgenemez bileşenidir. Demek ki $\theta = \pi - 1$, derecesi $|X| - 1 \ge 1$ olan bir karakterdir. $r$ rank olsun. @prop:indr-rank gereğince
$$ \langle \theta, \theta \rangle = \langle \pi, \pi \rangle - 2\langle \pi, 1 \rangle + \langle 1, 1 \rangle = r - 2 + 1 = r - 1. $$
@thm:chor-irreducibility gereğince $\theta$ ancak ve ancak $r - 1 = 1$ ise, yani etkinin rankı $2$ ise indirgenemezdir.
:::

Aynı sayım daha fazlasını verir. Rank $3$ ise $\langle \pi, \pi \rangle = 3$, katlılıkların karelerinin bir toplamıdır ve bunlardan biri, aşikâr karakter için $1$'dir. Demek ki $\pi$, $1$ ile farklı iki indirgenemez karakterin toplamıdır.

## Permütasyon karakterlerini hesaplama

::: algorithm alg:indr-perm-char (Permütasyon karakteri ve rank)
Girdi: $G$'nin sınıfları ile büyüklükleri ve $X$'i içeren sonlu bir kümenin permütasyonları olarak her sınıfın bir temsilcisi; $X$'in noktaları. Çıktı: sınıflar üzerinde $\pi$ permütasyon karakteri ve $\langle \pi, \pi \rangle$.

1. $s = 0$ ile başlayın.
2. Temsilcisi $g$ olan her $C$ sınıfı için $gx = x$ olan $x \in X$ noktalarını sayın. Bu, $\pi(C)$'dir. $s$'ye $|C|\,\pi(C)^2$ ekleyin.
3. $\pi$'yi ve $s/|G|$'yi döndürün.
:::

```go file=examples/A8/induce/induce.go region=perm-char
pi := make([]characters.Cyc, len(cl.Rep))
var sum int64
for c, x := range cl.Rep {
    var fixed int64
    for _, p := range pts {
        if cl.G.Elems[x][p] == p {
            fixed++
        }
    }
    pi[c] = characters.Int(m, fixed)
    sum += int64(cl.Size[c]) * fixed * fixed
}
return pi, sum / int64(len(cl.G.Elems))
```

Maliyet, her sınıf ve her nokta için bir testtir. Paketin bir testi, $S_5$'in $10$ nokta çifti üzerindeki etkisini hesaplar; bu, @exr:indr-compute alıştırmasıdır.

## $S_4$'ün üç etkisi

Büyüklükleri $1, 6, 3, 8, 6$ olan $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4)$ sınıflarını ve $S_4$'ün @sec:chor-decompose kısmındaki beş indirgenemez karakterini kullanırız. @fig:indr-permutation üç etkiyi ve $(1\ 2)$'nin sabit bıraktığı nesneleri gösterir.

::: figure fig:indr-permutation {fig=a8-indr-permutation width=0.95}
$S_4$'ün, köşeleri $1, 2, 3, 4$ olan bir dörtyüzlünün parçaları üzerindeki üç etkisi: köşeler üzerinde, ayrıtlar üzerinde ve üç karşılıklı ayrıt çifti üzerinde. $(1\ 2)$'nin sabit bıraktığı nesneler vurgu renginde çizilmiştir. Her etkinin altında, beş sınıf üzerindeki permütasyon karakteri ve rankı vardır.
:::

Dört nokta üzerinde $\pi = 4, 2, 0, 1, 0$ ve $\langle \pi, \pi \rangle = \frac{1}{24}(16 + 6 \cdot 4 + 8 \cdot 1) = 2$'dir. $S_n$'nin $\{1, \dots, n\}$ üzerindeki etkisi $n \ge 2$ için iki kat geçişlidir, dolayısıyla $\pi - 1$ indirgenemezdir. $S_4$ için bu, $\chi_3$'tür.

Altı ayrıt üzerinde $\pi = 6, 2, 2, 0, 0$ ve $\langle \pi, \pi \rangle = \frac{1}{24}(36 + 6 \cdot 4 + 3 \cdot 4) = 3$'tür. Sıralı ayrıt ikilileri üzerindeki üç yörünge @fig:indr-rank içinde görülür: eşit iki ayrıt ($6$ ikili), ortak bir köşesi olan iki ayrıt ($24$ ikili) ve karşılıklı iki ayrıt ($6$ ikili). $\{1, 2\}$ ayrıtının sabitleyeni $\{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$'tür. Bunun ayrıtlar üzerindeki yörüngeleri $\{1, 2\}$, $\{3, 4\}$ ve öteki dört ayrıttır. Demek ki $\pi$, $1$ ile farklı iki indirgenemez karakterin toplamıdır. @sec:chor-decompose bunları buldu: $\pi = 1 + \chi_2 + \chi_3$.

::: figure fig:indr-rank {fig=a8-indr-rank width=0.95}
$S_4$'ün sıralı ikililer üzerindeki yörüngeleri. Solda: noktaların $16$ $(i, j)$ ikilisi, iki yörüngede: $i = j$ ve $i \ne j$. Sağda: $36$ ayrıt ikilisi, üç yörüngede: eşit ayrıtlar, ortak bir köşesi olan ayrıtlar ve karşılıklı ayrıtlar. Her yörüngenin kendi rengi vardır; sayılar yörüngelerin büyüklükleridir.
:::

Üç karşılıklı ayrıt çifti üzerinde $\pi = 3, 1, 3, 0, 1$ ve $\langle \pi, \pi \rangle = \frac{1}{24}(9 + 6 + 27 + 6) = 2$'dir. Demek ki $S_4$'ün bu etkisi iki kat geçişlidir ve $\pi - 1 = 2, 0, 2, -1, 0 = \chi_2$ olur.

## $A_5$'in Sylow alt grupları

$A_5$ grubunun mertebesi $5$ olan $24$ elemanı, dolayısıyla mertebesi $5$ olan $6$ alt grubu vardır ve $A_5$ bunlar üzerinde eşleme ile etki eder. Etki, ikinci Sylow teoremi (A3, @thm:syl-second) gereğince geçişlidir. Üçüncü Sylow teoremi (A3, @thm:syl-third) gereğince bunlardan biri olan $P$'nin $N(P)$ sabitleyeninin mertebesi $60/6 = 10$'dur. Elemanları, $P$'nin $5$ elemanı ile mertebesi $2$ olan $5$ elemandır.

Bir $g$ elemanı $Q$ alt grubunu ancak ve ancak $g \in N(Q)$ ise sabit bırakır. $6$ normalleyen, bir involüsyon ile onu içeren bir normalleyenden oluşan $6 \cdot 5 = 30$ ikili verir. $A_5$'in $15$ involüsyonu birbirine eşleniktir, dolayısıyla her biri $2$ normalleyendedir. $3$, $10$'u bölmediğinden mertebesi $3$ olan bir eleman hiçbir normalleyende değildir. Mertebesi $5$ olan bir eleman yalnızca kendi ürettiği alt grubun normalleyenindedir. Büyüklükleri $1, 15, 20, 12, 12$ olan $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4\ 5)$ ve $(1\ 3\ 5\ 2\ 4)$ sınıfları üzerinde
$$ \pi = 6, 2, 0, 1, 1, \qquad \langle \pi, \pi \rangle = \tfrac{1}{60}(36 + 15 \cdot 4 + 12 + 12) = 2. $$
Demek ki etki iki kat geçişlidir ve $\pi - 1 = 5, 1, -1, 0, 0$, $A_5$'in derecesi $5$ olan indirgenemez bir karakteridir. Bu, Bölüm 4'teki $A_5$ tablosunun bir satırıdır.

## Sonlu bir cisim üzerindeki düzlemin doğruları

$q$ bir asal kuvvet olsun ve $\mathrm{GL}_2(\mathbb{F}_q)$, $\mathbb{F}_q^2$'de $0$'dan geçen $q + 1$ doğru üzerinde etki etsin. Farklı iki $\langle u \rangle$ ve $\langle v \rangle$ doğrusu bir $u, v$ tabanı verir ve her taban başka her tabana gönderilebilir. Demek ki etki iki kat geçişlidir ve $\pi - 1$, derecesi $q$ olan indirgenemez bir karakterdir.

$q = 3$ için $4$ doğru vardır ve $|\mathrm{GL}_2(\mathbb{F}_3)| = 48$'dir (@fig:indr-lines). $\langle (1, 0) \rangle$ doğrusunun sabitleyeni, mertebesi $2 \cdot 2 \cdot 3 = 12$ olan üst üçgensel matrisler grubudur ve $48/12 = 4$ olur. Bir matris bir doğruyu ancak ve ancak doğruyu bir özvektör geriyorsa sabit bırakır. $\pm I$ matrisleri $4$ doğrunun hepsini sabit bırakır. Özdeğerleri $1$ ve $-1$ olan $12$ matris $2$ doğruyu sabit bırakır. Tek bir özdeğeri ve tek bir özvektör doğrusu olan $16$ matris $1$ doğruyu sabit bırakır; $\mathbb{F}_3$'te özdeğeri olmayan $18$ matris ise hiçbir doğruyu sabit bırakmaz. O zaman, teoremin öngördüğü gibi, $\langle \pi, \pi \rangle = \frac{1}{48}(2 \cdot 16 + 12 \cdot 4 + 16) = 2$ olur. Etkinin çekirdeği $\{I, -I\}$'dır, dolayısıyla etki $S_4$'ün mertebesi $24$ olan bir alt grubu üzerine bir dönüşüm verir; bu alt grup $S_4$'tür.

::: figure fig:indr-lines {fig=a8-indr-lines width=0.8}
$\mathbb{F}_3^2$'nin dokuz noktası ve $0$'dan geçen dört doğru. $U = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisi, vurgu renginde çizilmiş olan $\langle (1, 0) \rangle$ doğrusunu sabit bırakır ve öteki üç doğruyu, okların gösterdiği gibi, devirli olarak permüte eder. Demek ki $\pi(U) = 1$'dir.
:::

::: check chk:indr-permutation
1. $\{\{1, 2\}, \{3, 4\}\}$ karşılıklı ayrıt çiftinin $S_4$'teki sabitleyeninin mertebesi $8$'dir. Bunun üç çift üzerindeki yörüngelerini ve etkinin rankını bulun.
2. $C_n$'nin kendi üzerinde soldan çarpma ile etkisinin rankını bulun.
3. $G$, $n$ noktalı bir küme üzerinde iki kat geçişli olarak etki etsin. $n(n - 1)$'in $|G|$'yi böldüğünü gösterin.
:::
