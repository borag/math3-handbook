---
title: "Çift yan kümeler"
source: content/A8-representations-of-finite-groups/06-mackey-theory/01-mck-opening.md
source_hash: "06e57239"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $gK$ sol yan kümesi, $G$ üzerinde sağdan etki eden $K$'nin bir yörüngesidir. İkinci bir $H$ alt grubu aynı anda soldan etki ederse yörüngeler büyür; bunlar bu kısmın çift yan kümeleridir. Bu bölümdeki her formülün terimleri onlarla indislenir.

Bölüm boyunca $G$ sonlu bir grup, $H$ ve $K$ alt gruplardır; temsiller $\mathbb{C}$ üzerindedir ve sonlu boyutludur.

## Tanım ve büyüklükler

::: definition def:mck-double-coset (Çift yan küme)
$H$ ve $K$, $G$'nin alt grupları ve $g \in G$ olsun. $g$'nin **çift yan küme**si (double coset) şu kümedir:
$$ HgK = \{hgk : h \in H, \ k \in K\}. $$
Bütün çift yan kümelerin kümesi $H \backslash G / K$ ile gösterilir.
:::

::: lean def:mck-double-coset
:::

$H \times K$ grubu $G$ üzerinde $(h, k) \cdot g = hgk^{-1}$ ile etki eder ve $g$'nin yörüngesi $HgK$'dir. Demek ki iki çift yan küme ya eşittir ya da ayrıktır ve $G$ onların ayrık birleşimidir. Her çift yan küme ile tam olarak bir ortak elemanı olan bir $S \subseteq G$ kümesi bir temsilciler kümesidir ve $G = \bigsqcup_{s \in S} HsK$ olur. $H = 1$ ise çift yan kümeler $gK$ sol yan kümeleridir. $K = 1$ ise $Hg$ sağ yan kümeleridir.

Bir çift yan küme $K$'nin sol yan kümelerinin birleşimidir: $HgK = \bigcup_{h \in H} hgK$. Bu sol yan kümeler, $H$'nin $G/K$ üzerinde soldan etkisi altında $gK$'nin yörüngesini oluşturur. Demek ki $H \backslash G/K$ çift yan kümeleri $H$'nin $G/K$ üzerindeki yörüngelerine, aynı biçimde $K$'nin $H \backslash G$ üzerinde sağdan etkisinin yörüngelerine birebir karşılık gelir.

::: proposition prop:mck-double-coset-size (Bir çift yan kümenin büyüklüğü) {lean="none: Mathlib has no formula for the size of a double coset, and the proof is left to a later pass"}
$g \in G$ için
$$ |HgK| = \frac{|H|\,|K|}{|H \cap gKg^{-1}|}. $$
:::

::: proof
$H$, $K$'nin sol yan kümeleri üzerinde $h \cdot xK = hxK$ ile etki etsin. $HgK$ çift yan kümesi, $gK$'nin yörüngesindeki yan kümelerin birleşimidir. Bir $h \in H$ elemanı $gK$'yi ancak ve ancak $g^{-1}hg \in K$ ise, yani $h \in gKg^{-1}$ ise sabit bırakır. Demek ki $gK$'nin sabitleyeni $H \cap gKg^{-1}$'dir ve yörünge-sabitleyen teoremi (A3, @thm:act-orbit-stabilizer) gereğince yörüngede $|H|/|H \cap gKg^{-1}|$ yan küme vardır. Her yan kümenin $|K|$ elemanı vardır ve farklı yan kümeler ayrıktır.
:::

Demek ki, tek bir alt grubun yan kümelerinden farklı olarak, $H$ ve $K$'nin çift yan kümelerinin büyüklükleri farklı olabilir. Her büyüklük $\max(|H|, |K|)$ ile $|H|\,|K|$ arasındadır. $|H|\,|K|$ büyüklüğü, $H$ ile $gKg^{-1}$ yalnızca $1$'de kesiştiğinde ortaya çıkar.

## İki örnek

$S_3$'te $H = K = \{1, (1\ 2)\}$ için $1$'in çift yan kümesi $H$'dir ve büyüklüğü $2$'dir. $g = (1\ 3)$ için $gHg^{-1} = \{1, (2\ 3)\}$ eşleniği $H$ ile yalnızca $1$'de kesişir. Demek ki $|H(1\ 3)H| = 2 \cdot 2/1 = 4$ olur ve $2 + 4 = 6$, $S_3$'ün tamamını verir. Bu, @fig:mck-opening içindeki ayrılıştır.

$S_4$'te $H = K = Y = \langle (1\ 2), (3\ 4) \rangle$, yani mertebesi $4$ olan $S_2 \times S_2$ Young alt grubu olsun. $1$, $(2\ 3)$ ve $(1\ 3)(2\ 4)$'ü alın. $(1\ 3)(2\ 4)$ elemanı $\{1, 2\}$ ile $\{3, 4\}$'ün yerlerini değiştirir, dolayısıyla $Y$'nin normalleyenindedir ve $Y(1\ 3)(2\ 4)Y$'nin $4 \cdot 4/4 = 4$ elemanı vardır. $(2\ 3)Y(2\ 3) = \langle (1\ 3), (2\ 4) \rangle$ eşleniği $Y$ ile yalnızca $1$'de kesişir, dolayısıyla $Y(2\ 3)Y$'nin $16$ elemanı vardır. $4 + 16 + 4 = 24$ olduğundan bunlar çift yan kümelerin hepsidir (@fig:mck-double-cosets).

::: figure fig:mck-double-cosets {fig=a8-mck-double-cosets width=0.95}
$S_4$'ün $24$ elemanı $6 \times 6$ hücrelik bir ızgarada; satırlar $Y = \langle (1\ 2), (3\ 4) \rangle$'nin $gY$ sol yan kümeleri, sütunlar $Yg$ sağ yan kümeleridir. Bir hücre, her iki yan kümede de olan elemanları içerir. $Y$ çift yan kümesi $4$ elemanlı bir hücredir; $Y(1\ 3)(2\ 4)Y$ de öyledir. $Y(2\ 3)Y$ çift yan kümesi, her birinde tek bir eleman olan $16$ hücrelik bir bloktur.
:::

$Y$'nin sol yan kümeleri, $gY \mapsto \{g(1), g(2)\}$ ile, $6$ tane $\{i, j\} \subseteq \{1, 2, 3, 4\}$ çiftine birebir karşılık gelir. $Y$'nin bu çiftler üzerindeki üç yörüngesi $\{\{1, 2\}\}$, $\{\{3, 4\}\}$ ve her yarıda bir noktası olan dört çifttir. Demek ki $3$ sayısı yörüngelerden de çıkar.

## Çift yan kümeleri hesaplama

`examples/A8/mackey` paketi, çift yan kümeleri Bölüm 1'deki `examples/A8/fingroup` paketinin çarpım tablosuyla listeler.

::: algorithm alg:mck-double-cosets (Çift yan kümeler)
Girdi: çarpım tablosuyla birlikte bir $G$ grubu ve eleman listeleri olarak $H$ ve $K$ alt grupları. Çıktı: $HgK$ çift yan kümeleri.

1. $G$'nin hiçbir elemanını görülmüş olarak işaretlemeden başlayın.
2. Görülmemiş her $g \in G$ için, $h \in H$ ve $k \in K$ olmak üzere $hgk$ çarpımlarını oluşturun. Bunları görülmüş olarak işaretleyin ve yeni olanları bir çift yan küme olarak kaydedin.
3. Kaydedilen çift yan kümelerin listesini döndürün.
:::

```go file=examples/A8/mackey/mackey.go region=double-cosets
seen := make([]bool, len(G.Elems))
var out [][]int
for g := range G.Elems {
    if seen[g] {
        continue
    }
    var dc []int
    for _, h := range H {
        for _, k := range K {
            x := G.Table[G.Table[h][g]][k]
            if !seen[x] {
                seen[x] = true
                dc = append(dc, x)
            }
        }
    }
    out = append(out, dc)
}
return out
```

Maliyet her çift yan küme için $|H|\,|K|$ adım, dolayısıyla toplam $|H|\,|K|\,|H \backslash G/K|$ adımdır. Testler $S_3$'te $2, 4$, $S_4$'te $4, 16, 4$ büyüklüklerini bulur ve @prop:mck-double-coset-size önermesini her çift yan küme için kontrol eder.

::: check chk:mck-opening
1. $H = K = C_3$ olmak üzere $C_3 = \langle (1\ 2\ 3) \rangle$'ün $S_3$'teki çift yan kümelerini bulun. Neden bunlar yan kümelerdir?
2. $S_4$'te $H = S_3$, $4$ noktasını sabit bıraksın ve $K = Y$ olsun. Her $HgY$ çift yan kümesinin kaç elemanı vardır?
3. $|H \backslash G / K| = 1$ olmasının ancak ve ancak $G = HK$ ise geçerli olduğunu gösterin.
:::
