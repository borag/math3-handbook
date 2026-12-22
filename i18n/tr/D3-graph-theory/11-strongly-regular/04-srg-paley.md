---
title: Paley çizgeleri
source: content/D3-graph-theory/11-strongly-regular/04-srg-paley.md
source_hash: "d8c22a67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:srg-conference-graph ile tanımlanan konferans çizgelerinin özdeğerleri irrasyoneldir, bu yüzden tam sayılık koşulu onları sınırlamaz. Sayı teorisi, $p \equiv 1 \pmod 4$ olan her $p$ asalı için bir tane verir. $p$ modülünde $0, 1, \dots, p - 1$ kalanlarıyla çalışırız (@def:congruence). Sıfırdan farklı bir $x$ kalanı, bir $y$ için $x \equiv y^2 \pmod p$ ise $x$'e [p modülünde kare]{.idx} denir.

::: proposition prop:srg-squares-mod-p (Bir asal modülünde kareler)
$p$, tek sayı olan bir asal olsun. O zaman:

1. sıfırdan farklı $p - 1$ kalanın tam $(p - 1)/2$ tanesi karedir;
2. iki karenin çarpımı bir karedir, bir kare ile kare olmayan bir kalanın çarpımı kare değildir, kare olmayan iki kalanın çarpımı bir karedir;
3. $p \equiv 1 \pmod 4$ ise $-1$ bir karedir.
:::

::: proof
1. $x^2 \equiv y^2$ ise $p$, $(x - y)(x + y)$ çarpımını böler, dolayısıyla @thm:euclid-lemma gereğince $x \equiv y$ ya da $x \equiv -y$ olur. $p$ tek sayı olduğundan, $y \not\equiv 0$ için $y \not\equiv -y$ olur. Yani her karenin sıfırdan farklı kalanlar arasında tam iki karekökü vardır ve $(p - 1)/2$ kare vardır.
2. Karelerin çarpımı, köklerin çarpımının karesidir. $q = y^2$ sıfırdan farklı bir kare olsun ve $y'$, $y$'nin tersi olsun (@prop:inverse-mod-n). $qt$ bir $z^2$ karesi ise $t = (y'z)^2$ bir karedir. Yani bir kare ile kare olmayan bir kalanın çarpımı kare değildir. Kare olmayan bir $t$ seçin. $x \mapsto tx$ dönüşümü birebirdir, bu yüzden $(p - 1)/2$ kareyi, kare olmayan $(p - 1)/2$ kalana örten biçimde gönderir. Dolayısıyla kare olmayan her kalan, $q$ bir kare olmak üzere $tq$ biçimindedir ve $(tq)(tq') = t^2qq'$ bir karedir.
3. $1, \dots, p - 1$ içindeki her $x$'i $-x$ ile eşleştirin. O zaman $m = ((p - 1)/2)!$ olmak üzere $(p - 1)! \equiv (-1)^{(p - 1)/2}\, m^2$ olur. $(p - 1)/2$ üssü çifttir. Wilson teoremi (@exr:pc-wilson) $(p - 1)! \equiv -1$ verir, yani $-1 \equiv m^2$.
:::

::: lean prop:srg-squares-mod-p
:::

$p = 13$ için kareler $1, 4, 9, 3, 12, 10$'dur, bunlar $1, \dots, 6$ sayılarının kareleridir. $p \equiv 3 \pmod 4$ için $-1$ bir kare değildir (@exr:srg-minus-one).

::: definition def:srg-paley-graph (Paley çizgesi)
$p$, $p \equiv 1 \pmod 4$ olan bir asal olsun. Köşeleri $p$ modülündeki kalanlar olan ve $x - y$ sıfırdan farklı bir kare olduğunda $x$ ile $y$ köşelerini komşu yapan çizgeye **Paley çizgesi** (Paley graph) denir ve bu çizge $P(p)$ ile gösterilir.
:::

::: lean def:srg-paley-graph
:::

$-1$ bir kare olduğundan, $y - x = (-1)(x - y)$ ancak ve ancak $x - y$ kare ise karedir, dolayısıyla kural simetriktir. Her köşenin $(p - 1)/2$ komşusu vardır. $P(5)$ çizgesi $C_5$'tir, çünkü 5 modülünde kareler $1$ ve $4$'tür. @fig:srg-paley içindeki resim $P(13)$ çizgesini gösteriyor.

::: figure fig:srg-paley {fig=d3-srg-paley width=0.85}
$P(13)$ Paley çizgesi. Her $x$ köşesi $x \pm 1$, $x \pm 3$ ve $x \pm 4$ köşeleriyle komşudur. (a) Komşu 0 ve 1 köşelerinin $a = 2$ ortak komşusu vardır: 4 ve 10. (b) Komşu olmayan 0 ve 2 köşelerinin $c = 3$ ortak komşusu vardır: 1, 3 ve 12.
:::

::: proposition prop:srg-paley-self-complementary (Paley çizgeleri kendi tümleyenine izomorftur)
$t$, $p$ modülünde kare olmayan bir sayı olsun. $x \mapsto tx$ dönüşümü, $P(p)$'den onun tümleyenine bir izomorfizmadır.
:::

::: proof
$t$'nin tersi olduğundan dönüşüm birebirdir. $x \ne y$ için $tx - ty = t(x - y)$, @prop:srg-squares-mod-p gereğince, ancak ve ancak $x - y$ kare ise kare değildir. Yani komşu köşeler komşu olmayanlara, komşu olmayanlar da komşulara gider.
:::

::: lean prop:srg-paley-self-complementary
:::

::: theorem thm:srg-paley (Paley çizgeleri güçlü düzenlidir) {lean="none: needs quadratic character sums over ZMod p; the proof is long"}
$p$, $p \equiv 1 \pmod 4$ olan bir asal olsun. $P(p)$ Paley çizgesi, şu parametrelere sahip bir konferans çizgesidir:
$$ \Big(p, \ \frac{p - 1}{2}, \ \frac{p - 5}{4}, \ \frac{p - 1}{4}\Big) . $$
:::

::: proof
İki tür dönüşüm $P(p)$'nin otomorfizmalarıdır: bütün farkları koruyan $x \mapsto x + b$ ötelemeleri ve $q$ sıfırdan farklı bir kare olmak üzere her farkı bir kareyle çarpan $x \mapsto qx$ dönüşümleri. $\{x, y\}$ bir ayrıt olsun. $-x$ ile öteleme onu $\{0, y - x\}$'e götürür, $y - x$ karesinin tersiyle çarpma da (o da bir karedir) bunu $\{0, 1\}$'e götürür. Bir otomorfizma ortak komşu sayısını korur, bu yüzden bütün komşu çiftlerin ortak komşu sayısı $\{0, 1\}$ çiftininkiyle aynıdır. Kare olmayan bir $t$ seçin. Aynı biçimde, kare olmayan iki kalanın oranı bir kare olduğundan, komşu olmayan her çift $\{0, t\}$ çiftine gider. Yani $P(p)$, $k = (p - 1)/2$ ve belirli $a$ ile $c$ değerleriyle güçlü düzenlidir.

$p - 2k = 1$ olduğundan @prop:srg-complement tümleyene $(p, k, c - 1, a + 1)$ parametrelerini verir. @prop:srg-paley-self-complementary gereğince tümleyenin parametreleri $P(p)$'ninkilerle aynıdır, yani $c = a + 1$. @eq:srg-relation eşitliği $k(k - a - 1) = kc$ biçimini alır, yani $c = k - a - 1$. O zaman $a + 1 = k - a - 1$ olur, bu da $a = (k - 2)/2 = (p - 5)/4$ ve $c = (p - 1)/4$ verir.
:::

$p = 13$ için bu, @fig:srg-paley içindeki resimde de görüldüğü gibi, $(13, 6, 2, 3)$'tür. Tanım, $q \equiv 1 \pmod 4$ elemanlı her sonlu cisimde işler. $q = 9$ için $(9, 4, 1, 2)$ parametreli $P(9)$ Paley çizgesi elde edilir, bu da $3 \times 3$ tahtasının kale çizgesidir. İspatta tek bir üçgen bile saymadık. Simetri sayıları sabit yaptı, kendi tümleyenine giden dönüşüm de değerlerini belirledi. $p \equiv 3 \pmod 4$ için aynı kural bir turnuva verir: $y - x$ bir kare olduğunda $x$'ten $y$'ye bir yay vardır (@exr:srg-paley-tournament).

::: check chk:srg-paley
1. 17 modülündeki kareleri listeleyin ve $P(17)$'nin parametrelerini verin.
2. 13 modülünde kare olmayan bir $t$ bulun ve $x \mapsto tx$ dönüşümünün $P(13)$'ün $\{0, 1\}$ ayrıtını ayrıt olmayan bir çifte götürdüğünü kontrol edin.
3. @prop:srg-squares-mod-p ispatı, $m^2 \equiv -1 \pmod{13}$ olan hangi $m$ sayısını verir?
:::
