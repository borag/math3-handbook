---
title: "İnjektif zarflar"
source: content/A10-homological-algebra/03-resolutions/08-resl-hulls.md
source_hash: "93dd3c4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Esas genişlemeler

Verilen bir $M$ modülünü içeren en küçük injektif modülü arıyoruz. $R$ bir halka olsun. Bütün modüller sol $R$-modüllerdir.

::: definition def:resl-essential (Esas genişleme, injektif zarf) {lean="none: Mathlib has no injective hulls of modules"}
$M$, $E$'nin bir alt modülü olsun. $E$'nin her $X \neq 0$ alt modülü için $X \cap M \neq 0$ ise $E$ modülü, $M$'nin bir **esas genişleme**sidir (essential extension). $M$'nin bir **injektif zarf**ı (injective hull), $M$'nin injektif bir modül olan bir esas genişlemesidir.
:::

::: lemma lem:resl-essential (Üç biçim) {lean="none: the proof is long and is left to a later pass"}
$M \subseteq E$ modüller olsun. Aşağıdakiler denktir.

1. $E$, $M$'nin bir esas genişlemesidir.
2. $e \neq 0$ olan her $e \in E$ için $re \in M$ ve $re \neq 0$ olan bir $r \in R$ vardır.
3. $M$ üzerinde birebir olan her $g\colon E \to X$ homomorfizması birebirdir.

$E$, $M$'nin ve $E'$, $E$'nin bir esas genişlemesi ise $E'$, $M$'nin bir esas genişlemesidir.
:::

::: proof
*1'den 2 çıkar.* 1'i $X = Re$'ye uygulayın. *2'den 3 çıkar.* $e \in \ker g$, $0$ değilse 2'den $r$'yi alın. O zaman $re \in M$, $0$ değildir ve $g(re) = 0$'dır. *3'ten 1 çıkar.* $X \cap M = 0$ olsun. O zaman $E \to E/X$, $M$ üzerinde birebirdir, dolayısıyla birebirdir ve $X = 0$'dır. Son önerme 1'den çıkar: $E'$'deki $X \neq 0$ için önce $X \cap E \neq 0$, sonra $X \cap E \cap M \neq 0$ olur.
:::

Örneğin $b \cdot \tfrac{a}{b} = a$ olduğundan $\mathbb{Q}$, $\mathbb{Z}$'nin bir esas genişlemesidir. Hiçbir injektif $M$ modülünün bir $E \neq M$ esas genişlemesi yoktur: @prop:injf-injective-forms gereğince $E = M \oplus X$'tir ve $X \cap M = 0$'dır.

## Zarf

::: theorem thm:resl-hull (İnjektif zarfın varlığı ve biricikliği) {lean="none: the proof needs injective hulls of modules, which Mathlib does not have"}
$M$ bir modül olsun.

1. $M$'nin bir injektif zarfı vardır.
2. $E$, $M$'nin bir injektif zarfı olsun ve $I$ injektif olmak üzere $M \subseteq I$ olsun. $M$ üzerinde birim dönüşüm olan bir $E \to I$ homomorfizması vardır. Böyle her homomorfizma birebirdir ve görüntüsü $I$'nin bir direkt toplam terimidir.
3. $M$'nin iki $E$ ve $E'$ injektif zarfı, $M$ üzerinde birim dönüşüm olan bir izomorfizmayla izomorftur.
:::

::: proof
*Madde 1.* $M$'yi içeren bir $J$ injektif modülü seçin (@thm:injf-enough-injectives). $J$'nin, $M$'nin esas genişlemesi olan alt modüllerini ele alın. @lem:resl-essential lemmasının 2. biçimi gereğince bunların bir zincirinin birleşimi yine böyle bir modüldür. Demek ki Zorn lemması gereğince maksimal bir tane, $E$ vardır. $E$'nin $J$'nin bir direkt toplam terimi olduğunu gösteriyoruz.

Zorn lemması gereğince $N \cap E = 0$ olanlar arasında maksimal olan bir $N \subseteq J$ alt modülü de vardır. $E \to J/N$ dönüşümü birebirdir ve $J/N$'nin, bunun görüntüsünün bir esas genişlemesi olduğunu ileri sürüyoruz. $J/N$'nin sıfırdan farklı bir alt modülü, $N' \supsetneq N$ olan $N'/N$'dir. $N$'nin seçimi gereğince $N' \cap E$'de bir $e \neq 0$ vardır ve görüntüsü $N'/N$'nin ve $E$'nin görüntüsünün sıfırdan farklı bir elemanıdır.

$J$ injektif olduğundan $E \to J$ içermesi bir $g\colon J/N \to J$'ye genişler. $E$'nin görüntüsü üzerinde birebirdir, dolayısıyla @lem:resl-essential lemmasının 3. biçimi gereğince birebirdir. O zaman $g(J/N) \subseteq J$, $E$'nin ve dolayısıyla $M$'nin bir esas genişlemesidir. $E$ maksimal olduğundan $g(J/N) = E$'dir. $J \to J/N \xrightarrow{g} E$ bileşkesi $E$ üzerinde birim dönüşümdür. Demek ki $E$, $J$'nin bir direkt toplam terimidir ve injektiftir.

*Madde 2.* $I$ injektif olduğundan $M \to I$ içermesi $E$'ye genişler. Her genişletme $M$ üzerinde birebirdir, dolayısıyla $E$ üzerinde birebirdir. Görüntüsü injektiftir, dolayısıyla bir direkt toplam terimidir (@prop:injf-injective-forms).

*Madde 3.* Madde 2, $E' = h(E) \oplus X$ ile birebir bir $h\colon E \to E'$ verir. Şimdi $X \cap M \subseteq X \cap h(E) = 0$'dır. $E'$, $M$'nin bir esas genişlemesi olduğundan $X = 0$'dır ve $h$ bir izomorfizmadır.
:::

$M$'nin bir injektif zarfı için $E(M)$ yazarız. Madde 2 gereğince bu, $M$'yi içeren en küçük injektif modüllerden biridir. Sonraki örneğin gösterdiği gibi, madde 3'teki izomorfizma biricik değildir.

::: example ex:resl-hulls (Değişmeli grupların zarfları)
1. $\mathbb{Q}$ bölünebilir ve $\mathbb{Z}$'nin bir esas genişlemesi olduğundan $E(\mathbb{Z}) = \mathbb{Q}$'dur. Aynı biçimde bir esas ideal bölgesinin, kendi üzerinde bir modül olarak, zarfı kesirler cismidir.
2. $p$ bir asal olsun. $\mathbb{Z}(p^\infty)$ Prüfer grubu bölünebilirdir ve öz alt grupları bir zincir oluşturan $H_k \cong \mathbb{Z}/p^k$'lerdir (@prop:injf-prufer). Demek ki sıfırdan farklı her alt grup $H_1$'i içerir. Buradan $E(\mathbb{Z}/p) = \mathbb{Z}(p^\infty)$ çıkar ve bu, $k \geq 1$ olan her $\mathbb{Z}/p^k$'nin de zarfıdır. @fig:resl-hull $p = 2$ durumunu gösterir.
3. $3$ ile çarpma $\mathbb{Z}(2^\infty)$'un bir otomorfizmasıdır: her $H_k$'nin bir otomorfizmasıdır. $H_1 = \{0, \tfrac12\}$ üzerinde birim dönüşümdür, ama $H_2$ üzerinde değildir. Demek ki $\mathbb{Z}/2$'nin zarfının, $\mathbb{Z}/2$ üzerinde birim dönüşüm olan birden çok izomorfizması vardır.
:::

::: figure fig:resl-hull {fig=a10-resl-hull width=0.95}
Devirli grupların bir zinciri olarak $\mathbb{Z}/2$'nin injektif zarfı. $H_k$'nin noktaları, $1$ modülünde $1/2^k$'nin katlarıdır. Renkli noktalar $H_1 \cong \mathbb{Z}/2$'dir ve sıfırdan farklı her alt grup onları içerir.
:::

## Minimal injektif çözülümler

$M$'nin bir $I$ injektif çözülümüne, $I^0$, $M$'nin bir injektif zarfı ve $n \geq 1$ olan her $I^n$, $I^{n-1} \to I^n$'nin görüntüsünün bir injektif zarfı ise *minimal injektif çözülüm* denir. Bir tanesini $I^0 = E(M)$, $I^1 = E(I^0/M)$ ile başlayıp böyle devam ederek elde ederiz.

::: proposition prop:resl-minimal-injective (Her çözülüm minimal olanı içerir) {lean="none: the statement uses injective hulls of modules, which Mathlib does not have"}
$I$, $M$'nin bir minimal injektif çözülümü ve $J$, $M$'nin herhangi bir injektif çözülümü olsun. O zaman injektif modüllerin büzülebilir bir $T$ kompleksi ile $J \cong I \oplus T$ olur. Özel olarak, $M$'nin iki minimal injektif çözülümü izomorftur ve $I$'nin uzunluğu $\operatorname{id} M$'dir.
:::

@exr:resl-minimal-summand ispatı ister.

::: example ex:resl-minimal-injective (İki minimal çözülüm)
$0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ çözülümü minimaldir: $\mathbb{Q}$, $\mathbb{Z}$'nin zarfıdır ve $\mathbb{Q}/\mathbb{Z}$ injektiftir, dolayısıyla kendi zarfıdır. $\mathbb{Z}/2$'nin minimal çözülümü $0 \to \mathbb{Z}/2 \to \mathbb{Z}(2^\infty) \xrightarrow{2} \mathbb{Z}(2^\infty) \to 0$'dır. @ex:resl-z-injective örneğindeki $\mathbb{Q}/\mathbb{Z} \xrightarrow{2} \mathbb{Q}/\mathbb{Z}$ çözülümü, bununla, 2'den farklı $p$ asalları için $\mathbb{Z}(p^\infty) \xrightarrow{2} \mathbb{Z}(p^\infty)$ komplekslerinin toplamıdır. Bunlar üzerinde $2$ ile çarpma bir izomorfizmadır, dolayısıyla büzülebilirdirler.
:::

$M$'nin bir *projektif örtüsü*, projektif bir modülden çıkan ve hiçbir $X \neq P$ alt modülü için $f(X) = M$ olmayan bir $f\colon P \to M$ episidir. Bu, @lem:resl-essential lemmasının 3. biçiminin dualidir. $\mathbb{Z}/2$ grubunun $\mathbb{Z}$ üzerinde projektif örtüsü yoktur ve yalnızca özel halkalar her modüle bir projektif örtü verir (@exr:resl-perfect).

::: check chk:resl-hulls
1. $\mathbb{Z}/12$'nin $\mathbb{Z}$ üzerindeki injektif zarfı nedir?
2. $\mathbb{Q}/\mathbb{Z}$, bütün $p$ asalları üzerinden $\mathbb{Z}/p$'lerin direkt toplamının bir injektif zarfı mıdır?
3. $\mathbb{R}$, $\mathbb{Z}$'nin bir injektif zarfı mıdır?
:::
