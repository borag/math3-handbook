---
title: "Dereceli bir halkanın Proj'u"
source: content/G13-schemes/07-proj/02-prj-proj.md
source_hash: "d0158d14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Homojen asallar

$S_\bullet = \bigoplus_{n \ge 0} S_n$ bir dereceli halka olsun (@def:hsam-graded-ring). $S_+$ ideali pozitif dereceli elemanlarla üretilir. Bu, $S_\bullet$'nin **ilgisiz ideal**idir (irrelevant ideal). $S_\bullet = k[x_0, \dots, x_n]$ için $(x_0, \dots, x_n)$'dir ve biricik sıfırı, $\mathbb{P}^n$'nin bir noktası olmayan $0$ vektörüdür.

$f$, derecesi $d \ge 1$ olan bir homojen eleman olsun. $S_f$ halkası bütün tam sayılarla derecelendirilir ve $a/f^m$'nin derecesi $\deg a - md$'dir. Derecesi $0$ olan parçası şu halkadır:
$$ S_{(f)} = \{ a/f^m : m \ge 0, \ a \in S_{md} \} \subseteq S_f . $$ {#eq:prj-degree-zero}

::: definition def:prj-proj (Proj kümesi ve topolojisi)
Küme olarak $\operatorname{Proj} S_\bullet$, $S_\bullet$'nin $S_+ \not\subseteq \mathfrak{p}$ olan $\mathfrak{p}$ homojen asal ideallerinden oluşur. Bir $I$ homojen ideali ve bir $f$ homojen elemanı için şunları koyarız:
$$ V_+(I) = \{ \mathfrak{p} : I \subseteq \mathfrak{p} \} , \qquad D_+(f) = \{ \mathfrak{p} : f \notin \mathfrak{p} \} . $$ {#eq:prj-topology}
$\operatorname{Proj} S_\bullet$'nin kapalı kümeleri $V_+(I)$ kümeleridir.
:::

::: lean def:prj-proj
:::

Bu, spektrumun bir alt uzayının topolojisidir. Homojen bir $\mathfrak{p}$ bir ideali, ancak ve ancak onun elemanlarının bütün homojen parçalarını içeriyorsa içerir. Demek ki $V_+(I)$, homojen $f \in I$'ler için $V_+(f)$ kümelerinin kesişimidir ve $D_+(f)$ kümeleri bir tabandır. $f$'nin derecesi *pozitif* olanlar yeter. $f$'nin derecesi $0$ ve $\mathfrak{p} \in D_+(f)$ olsun. Pozitif dereceli, $\mathfrak{p}$'de olmayan homojen bir $g$ vardır ve o zaman $\mathfrak{p} \in D_+(fg) \subseteq D_+(f)$'dir. Asal idealin tanımı gereğince $D_+(f) \cap D_+(g) = D_+(fg)$'dir.

Homojen bir $\mathfrak{p} \ne S_\bullet$ idealinin asal olup olmadığını test etmek için homojen elemanlar yeter. $a, b \notin \mathfrak{p}$ olsun ve $a_i$ ile $b_j$, bunların $\mathfrak{p}$'de olmayan en yüksek dereceli parçaları olsun. $ab$'nin $i + j$ dereceli parçası, $a_ib_j$ artı $\mathfrak{p}$'nin elemanlarıdır. Demek ki $a_ib_j \notin \mathfrak{p}$ ise $ab \notin \mathfrak{p}$'dir.

::: example ex:prj-first (Üç küçük halka)
1. $x$, $1$ derecesinde olmak üzere, $S_\bullet = A[x]$ olsun. $x$'i içermeyen homojen bir asal, $A$'nın bir $\mathfrak{q}$ asalıyla $\mathfrak{q}[x]$'tir. Demek ki $\operatorname{Proj} A[x] = D_+(x)$'tir ve noktaları $\operatorname{Spec} A$'nınkilerdir. $S_{(x)}$ halkası $A$'dır.
2. $k$ cebirsel kapalı iken $S_\bullet = k[x, y]$ için noktalar, $0$ ideali ve $(a : b) \in \mathbb{P}^1(k)$ olan $(bx - ay)$ idealleridir (@fig:prj-homogeneous bir konik üzerinde böyle idealler gösterir).
3. Bütün $n \ge 1$'ler için $S_n = 0$ ise $S_+ = 0$'dır ve $\operatorname{Proj} S_\bullet$ boştur.
:::

::: figure fig:prj-homogeneous {fig=g13-prj-homogeneous width=0.95}
$S_\bullet = k[x, y, z]/(xz - y^2)$'nin homojen asalları. Solda: $\operatorname{Spec} S_\bullet$ konisi. Tepe noktasından geçen bir doğru bir homojen asaldır, tepe noktası ise $S_+$ asalıdır. Sağda: $\operatorname{Proj} S_\bullet$'de her doğru bir koniğin tek bir noktasıdır ve tepe noktası çıkarılmıştır. Jenerik nokta $0$ idealidir.
:::

## Şema

::: theorem thm:prj-proj (Proj bir şemadır)
$S_\bullet$ bir dereceli halka, $f$ ve $g$ ise dereceleri $d \ge 1$ ve $e \ge 1$ olan homojen elemanlar olsun.

1. $\varphi_f : D_+(f) \to \operatorname{Spec} S_{(f)}$, $\mathfrak{p} \mapsto \mathfrak{p}S_f \cap S_{(f)}$ dönüşümü bir homeomorfizmadır.
2. $D_+(fg)$'yi $D(g^d/f^e)$'nin üzerine gönderir ve kesirlerin $S_{(f)} \to S_{(fg)}$ dönüşümü bir $S_{(f)}[(g^d/f^e)^{-1}] \cong S_{(fg)}$ izomorfizması indükler.
3. $\operatorname{Proj} S_\bullet$ üzerinde, kısıtlama dönüşümleri kesirlerin dönüşümleri olmak üzere, böyle bütün $f$'ler için $\mathcal{O}(D_+(f)) = S_{(f)}$ olan bir $\mathcal{O}$ halka demeti vardır. Bu demetle $\operatorname{Proj} S_\bullet$ bir şemadır. $D_+(f)$ kümesi, halkası $S_{(f)}$ olan bir afin açık kümedir. $S_0 \to S_{(f)}$ homomorfizmaları bir $\operatorname{Proj} S_\bullet \to \operatorname{Spec} S_0$ morfizması verir.
:::

::: proof
*Madde 1.* Ters dönüşümü kuralım. $\mathfrak{q}$, $S_{(f)}$'nin bir asalı olsun. $n \ge 0$ için şunları koyalım:
$$ \mathfrak{p}_n = \{ a \in S_n : a^d/f^n \in \mathfrak{q} \} , \qquad \mathfrak{p} = \bigoplus_n \mathfrak{p}_n . $$ {#eq:prj-inverse}
$a^d/f^n$ kesrinin derecesi $0$'dır, dolayısıyla koşulun bir anlamı vardır. $a, b \in \mathfrak{p}_n$ olsun. $(a + b)^{2d}/f^{2n}$'nin her terimi $a^d$'yi ya da $b^d$'yi içerir, dolayısıyla $S_{(f)}$'de $a^d/f^n$'nin ya da $b^d/f^n$'nin bir katıdır. $(a + b)^d/f^n$'nin karesi $\mathfrak{q}$'dadır ve bu yüzden $a + b \in \mathfrak{p}_n$'dir. $c \in S_m$ için $(ca)^d/f^{m + n} = (c^d/f^m)(a^d/f^n) \in \mathfrak{q}$'dur. Demek ki $\mathfrak{p}$ bir homojen idealdir. $f^d/f^d = 1$ olduğundan $f$'yi içermez. $a \in S_n$ ve $c \in S_m$ için $ca \in \mathfrak{p}$ ise, aynı çarpım $c$'nin ya da $a$'nın $\mathfrak{p}$'de olduğunu gösterir. Demek ki $\mathfrak{p}$, $D_+(f)$'nin bir noktasıdır.

$\mathfrak{p} \in D_+(f)$ ile başlayın. $a \in S_n$ için $a^d/f^n$ kesri, ancak ve ancak $a^d \in \mathfrak{p}$, yani $a \in \mathfrak{p}$ ise $\mathfrak{p}S_f$'dedir. Demek ki @eq:prj-inverse geriye $\mathfrak{p}$'yi verir. $\mathfrak{q}$ ile başlayın. $a \in S_{md}$ olan bir $h = a/f^m$ elemanı, ancak ve ancak $a \in \mathfrak{p}$, yani $h^d = a^d/f^{md} \in \mathfrak{q}$, dolayısıyla $h \in \mathfrak{q}$ ise $\mathfrak{p}S_f$'dedir. Bu yüzden $\varphi_f$ birebir örtendir.

$\mathfrak{p} \in D_+(f)$ için, ancak ve ancak $g^d/f^e \notin \varphi_f(\mathfrak{p})$ ise $g \notin \mathfrak{p}$'dir. Demek ki $\varphi_f$, $D_+(fg)$'yi $D(g^d/f^e)$'nin üzerine gönderir. $\operatorname{Spec} S_{(f)}$'nin her temel açık kümesi bu biçimdedir. Gerçekten, verilen bir elemanı $m \ge 1$ ve $g \in S_{md}$ ile $h = g/f^m$ olarak yazın. O zaman $g^d/f^{md} = h^d$ ve $D(h^d) = D(h)$'dir. Demek ki iki topolojinin tabanları birbirine karşılık gelir.

*Madde 2.* $h = g^d/f^e$ olsun. $S_{(fg)}$'de bunun tersi $f^{d + e}/(fg)^d$'dir, dolayısıyla $S_{(f)}[h^{-1}] \to S_{(fg)}$ dönüşümü vardır. Örtendir, çünkü derecesi $m(d + e)$ olan $a$ için
$$ \frac{a}{(fg)^m} = \frac{a\,g^{m(d - 1)}}{f^{m + me}} \cdot \Big( \frac{g^d}{f^e} \Big)^{-m} . $$ {#eq:prj-fraction}
$a/f^m \in S_{(f)}$, $S_{fg}$'de $0$ olsun. O zaman bir $N$ için $f^Ng^Na = 0$'dır ve dolayısıyla $h^N \cdot a/f^m = g^{Nd}a/f^{Ne + m} = 0$'dır. Demek ki dönüşüm birebirdir.

*Madde 3.* $D_+(f)$ üzerinde $\mathcal{O}_f$, $\operatorname{Spec} S_{(f)}$'nin, $\varphi_f$ ile taşınmış yapı demeti olsun. 2\. madde gereğince $\mathcal{O}_f$ ve $\mathcal{O}_g$'nin $D_+(fg)$'ye kısıtlamalarının ikisi de $\mathcal{O}_{fg}$'ye izomorftur. Bir $D_+(fgh)$ kümesi üzerinde bütün bu izomorfizmalar, kesirlerin $S_{(fgh)}$'ye dönüşümleridir. Demek ki yapıştırma koşulunu sağlarlar ve @thm:lrs-glue-sheaves $\mathcal{O}$'yu verir. $D_+(f)$ kümeleri $\operatorname{Proj} S_\bullet$'yi örter, dolayısıyla bu bir şemadır. $S_0 \to S_{(f)}$ dönüşümleri kesirlerle uyumludur ve $\operatorname{Spec} S_0$'a bir morfizmaya yapışırlar (@thm:schm-glue).
:::

::: lean thm:prj-proj
:::

$\operatorname{Proj} S_\bullet$ şemasına **dereceli halkanın Proj'u** (Proj of a graded ring) denir. $\mathfrak{p}$'deki yerel halka, $a$ ve $s$ aynı dereceden homojen ve $s \notin \mathfrak{p}$ olmak üzere, $a/s$ kesirlerinden oluşur.

::: pitfall pit:prj-degree-zero (Derecesi 0 olan elemanlar)
$f \in S_0$ olsun. O zaman $D_+(f)$ açık bir kümedir, ama genelde $\operatorname{Spec} (S_f)_0 = \operatorname{Spec} (S_0)_f$ değildir. $D(f) \subseteq \operatorname{Spec} S_0$'ın ters görüntüsüdür, dolayısıyla $S_f$ dereceli halkasının $\operatorname{Proj}$'udur. $\mathbb{P}^1_{\mathbb{Z}}$'de $D_+(2)$ kümesi, $\mathbb{Z}[1/2]$ üzerindeki projektif doğrudur. Global fonksiyonları $\mathbb{Z}[1/2]$'dir, ama afin değildir. Fonksiyonlar da farklı olabilir. $S_\bullet = \mathbb{Z}[x]/(2x)$ ve $f = 1$ için $(S_f)_0 = \mathbb{Z}$'dir, ama $\operatorname{Proj} S_\bullet = D_+(x)$, $\operatorname{Spec} \mathbb{F}_2$'dir.
:::

## Yine projektif uzay

::: proposition prop:prj-projective-space (Projektif uzay bir Proj'dur) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$A$ bir halka ve $n \ge 0$ olsun ve bütün $x_i$'ler $1$ derecesinde olmak üzere $S_\bullet = A[x_0, \dots, x_n]$ olsun. O zaman $\operatorname{Proj} S_\bullet$, @def:schm-projective-space tanımının $\mathbb{P}^n_A$ şemasıdır ve $D_+(x_i)$, $U_i$ parçasıdır.
:::

::: proof
Bütün $x_i$'leri içeren bir asal $S_+$'yı içerir. Demek ki $D_+(x_i)$ kümeleri örter. $S_{(x_i)}$ halkası $A[x_0/x_i, \dots, x_n/x_i]$, yani @eq:schm-pieces içindeki $A_i$ halkasıdır. $D_+(x_ix_j)$'nin, $D_+(x_i)$'nin bir parçası olarak ve $D_+(x_j)$'nin bir parçası olarak halkaları, $A[x_0^{\pm 1}, \dots, x_n^{\pm 1}]$'in aynı $S_{(x_ix_j)}$ alt halkasıdır. Demek ki geçiş dönüşümleri, @def:schm-projective-space tanımındaki gibi, birim dönüşümlerdir ve @thm:schm-glue izomorfizmayı verir.
:::

## Ayrılmıştır; peki ne zaman kuazi kompakttır

::: lemma lem:prj-radical (Boş bir kapalı küme) {lean="none: the proof is long and is left to a later pass"}
$I$, $S_\bullet$'nin bir homojen ideali ve $g$, pozitif dereceli bir homojen eleman olsun. $V_+(I) \subseteq V_+(g)$, ancak ve ancak bir $N \ge 1$ için $g^N \in I$ ise geçerlidir.
:::

::: proof
$g^N \in I$ ise $I$'yı içeren her asal $g$'yi içerir. Tersine $V_+(I) \cap D_+(g)$ boş ve $e = \deg g$ olsun. Derecesi $n$ olan homojen $a \in I$'ler için $a^e/g^n$ kesirleri, @thm:prj-proj teoreminin 1. maddesi gereğince, $S_{(g)}$'nin hiçbir ortak asalında değildir. Demek ki $S_{(g)}$ idealini üretirler. Bu yüzden $a \in I \cap S_{me}$ ile $1 = a/g^m$'dir ve büyük bir $N$ için $g^N = g^{N - m}a \in I$'dır.
:::

::: proposition prop:prj-separated (Proj ayrılmıştır)
1. Her $S_\bullet$ dereceli halkası için $\operatorname{Proj} S_\bullet \to \operatorname{Spec} S_0$ morfizması ayrılmıştır.
2. $\operatorname{Proj} S_\bullet$, ancak ve ancak her homojen $g \in S_+$'nın $(f_1, \dots, f_r)$'de bir kuvveti olacak biçimde, pozitif dereceli sonlu sayıda homojen $f_1, \dots, f_r$ varsa kuazi kompakttır.
:::

::: proof
1. $D_+(f)$ kümeleriyle örtüyü ve @prop:vlc-cover önermesini kullanırız. $D_+(f) \cap D_+(g) = D_+(fg)$ kesişimi afindir. @eq:prj-fraction gereğince $S_{(fg)}$'nin her elemanı, $S_{(f)}$'nin bir elemanı ile $S_{(g)}$'nin $(g^d/f^e)^{-m} = f^{me}/g^{md}$ elemanının çarpımıdır. Demek ki $S_{(f)} \otimes_{S_0} S_{(g)} \to S_{(fg)}$ örtendir.
2. $\operatorname{Proj} S_\bullet$ kuazi kompakt ise sonlu sayıda $D_+(f_i)$ onu örter. Tersine, sonlu sayıda $D_+(f_i)$ onu örtüyorsa afin şemaların sonlu bir birleşimidir, dolayısıyla kuazi kompakttır. Bunlar, ancak ve ancak $V_+(f_1, \dots, f_r)$ boş ise örter. @lem:prj-radical gereğince bu, kuvvetler üzerindeki koşuldur.
:::

::: lean prop:prj-separated
:::

Derecesi $1$ olan sonsuz sayıda değişkeni olan $k[x_1, x_2, \dots]$ için $\operatorname{Proj}$ şeması kuazi kompakt değildir. Pozitif dereceli sonlu sayıda $f_i$ yalnızca sonlu sayıda değişken, diyelim $x_1, \dots, x_m$, içerir ve $x_{m + 1}$'in hiçbir kuvveti $(x_1, \dots, x_m)$'de değildir.

::: check chk:prj-proj
1. $\deg x = 1$ ve $\deg y = 2$ ile $S_\bullet = k[x, y]$ olsun. $S_{(x)}$ ve $S_{(y)}$'yi bulun.
2. $x$ ve $y$, $1$ derecesinde olmak üzere, $S_\bullet = \mathbb{Z}[x, y]/(xy)$ olsun. $D_+(x)$ ve $D_+(y)$ parçalarını ve kesişimlerini bulun.
3. @thm:prj-proj teoreminin 1. maddesinin ispatı $d \ge 1$ olduğunu nerede kullanır?
4. $S_\bullet = A[x]$ olsun ve $T_\bullet$, $x$'in katsayısı $0$ olan polinomların alt halkası olsun. $\operatorname{Proj} S_\bullet$ ile $\operatorname{Proj} T_\bullet$'yi karşılaştırın.
:::
