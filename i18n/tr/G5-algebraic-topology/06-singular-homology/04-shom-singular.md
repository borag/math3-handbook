---
title: "Tekil homoloji"
source: content/G5-algebraic-topology/06-singular-homology/04-shom-singular.md
source_hash: "9ecc200a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simpleksel homoloji, uzayın simplekslere bir bölünüşünü gerektirir ve iki bölünüşün aynı grupları verdiği açık değildir. Tekil homoloji, simplekslerden uzaya giden bütün dönüşümleri aynı anda alır. Hiçbir seçim gerektirmez, dolayısıyla en baştan uzayın bir değişmezidir ve sürekli dönüşümler onun üzerinde etki eder. Bedeli büyüklüktür: zincir grupları sayılamaz kümeler üzerinde serbesttir ve onlarla doğrudan hesap yapamayız.

## Tekil zincirler

::: definition def:shom-singular (Tekil homoloji)
$X$ bir uzay olsun. $X$'te $n$ boyutlu bir **tekil simpleks** (singular simplex), bir $\sigma \colon \Delta^n \to X$ dönüşümüdür. Tabanı tekil $n$-simpleksler olan $C_n(X)$ serbest Abel grubu, $n$ derecesindeki **tekil zincir**ler (singular chains) grubudur. Bir tekil simpleksin sınırı şudur:
$$ \partial \sigma = \sum_{i=0}^{n} (-1)^i \, \sigma \circ \delta_i , $$ {#eq:shom-singular-boundary}
bu sınır zincirlere doğrusal olarak genişletilir ve $n < 0$ için $C_n(X) = 0$'dır. $X$'in **tekil homoloji**si (singular homology) $H_n(X) = H_n(C(X))$'tir.
:::

::: lean def:shom-singular
:::

Burada dönüşüm, Bölüm 1'deki gibi, sürekli fonksiyon demektir. Tekil simpleksin birebir olması gerekmez: sabit bir $\Delta^n \to X$ dönüşümü bir tekil simplekstir. $d_i \sigma = \sigma \circ \delta_i$ ile tekil $n$-simplekslerin $X_n$ kümeleri @eq:shom-delta-identity özdeşliğini sağlar. Gerçekten $i < j$ için @eq:shom-face-identity şunu verir:
$$ d_i d_j \sigma = \sigma \circ \delta_j \circ \delta_i = \sigma \circ \delta_i \circ \delta_{j-1} = d_{j-1} d_i \sigma . $$
Demek ki @prop:shom-dd önermesi $\partial \partial = 0$ verir ve $C(X)$ bir zincir kompleksidir.

Bir tekil $1$-simpleks bir yoldur. $\Delta^1$'i $(1 - s, s) \leftrightarrow s$ ile $I = [0, 1]$'e özdeşleştiririz. O zaman $\delta_0$, $\Delta^0$ noktasını $e_1 = 1$'e, $\delta_1$ ise $e_0 = 0$'a gönderir. Demek ki $x$'ten $y$'ye giden bir $f$ yolunun sınırı $\partial f = y - x$'tir; burada değeri o nokta olan tekil $0$-simpleks için noktanın kendisini yazarız. Bir ilmek bir $1$-çevrimdir. Bir $\tau$ tekil $2$-simpleksinin üç ayrıtı $\tau \circ \delta_0$, $\tau \circ \delta_1$ ve $\tau \circ \delta_2$'dir; bunlar sırasıyla $\tau(e_1)$'den $\tau(e_2)$'ye, $\tau(e_0)$'dan $\tau(e_2)$'ye ve $\tau(e_0)$'dan $\tau(e_1)$'e giden yollardır.

## İndüklenen dönüşümler

$f \colon X \to Y$ bir dönüşüm olsun. $X$'teki her $\sigma$ tekil simpleksini $Y$'deki $f \circ \sigma$ tekil simpleksine gönderir. Bunu doğrusal olarak $f_\sharp \colon C_n(X) \to C_n(Y)$'ye genişletin.

::: lemma lem:shom-functor (Dönüşümler homoloji üzerinde etki eder)
$f_\sharp$ dönüşümü bir zincir dönüşümüdür. Demek ki $f$, $f_* \colon H_n(X) \to H_n(Y)$ homomorfizmalarını indükler. $f \colon X \to Y$ ve $g \colon Y \to Z$ dönüşümleri için $(g \circ f)_* = g_* \circ f_*$ ve $(\mathrm{id}_X)_* = \mathrm{id}$ olur.
:::

::: proof
Bir $\sigma$ tekil simpleksi için
$$ \partial f_\sharp \sigma = \sum_i (-1)^i f \circ \sigma \circ \delta_i = f_\sharp \partial \sigma . $$
Demek ki $f_\sharp$ bir zincir dönüşümüdür ve @prop:shom-chain-map-homology $f_*$'ı verir. Ayrıca $(g \circ f)_\sharp = g_\sharp \circ f_\sharp$ ve $(\mathrm{id}_X)_\sharp = \mathrm{id}$ her simpleks üzerinde, dolayısıyla zincirler üzerinde geçerlidir ve @prop:shom-chain-map-homology gereğince homolojiye geçer.
:::

::: lean lem:shom-functor
:::

Demek ki homeomorf uzayların homoloji grupları izomorftur: $f$'nin tersi $g$ ise $g_* f_* = \mathrm{id}$ ve $f_* g_* = \mathrm{id}$ olur. Kategorilerin diliyle, $\pi_1$'in noktalı uzaylardan gruplara bir funktör olması gibi (@def:fgrp-induced), $H_n$ de uzaylardan değişmeli gruplara bir funktördür.

## Yol bileşenleri

Bir tekil simpleksin görüntüsü yol bağlantılıdır, çünkü $\Delta^n$ dışbükeydir. Demek ki $X$'in tek bir yol bileşeninde bulunur (@def:tcon-path-component). Bu, zincir kompleksini parçalar.

::: lemma lem:shom-components (Homoloji yol bileşenlerine ayrılır) {lean="none: this library has not stated it yet"}
$X_\alpha$, $X$'in yol bileşenleri ve $i_\alpha \colon X_\alpha \to X$ içerme dönüşümleri olsun. O zaman $(i_\alpha)_*$ dönüşümleri şu izomorfizmayı verir:
$$ \bigoplus_\alpha H_n(X_\alpha) \cong H_n(X) . $$
:::

::: proof
$X$'teki her tekil simpleks tek bir $X_\alpha$'da bulunur, dolayısıyla $C_n(X) = \bigoplus_\alpha C_n(X_\alpha)$'dır. $X_\alpha$'daki bir simpleksin sınırı $X_\alpha$'da bir zincirdir, dolayısıyla $\partial$ bu ayrışımı korur. Çevrimler ve sınırlar aynı biçimde ayrışır, bölüm grupları da öyle.
:::

::: theorem thm:shom-h0 (Sıfır derecesinde homoloji)
Her $X$ uzayı için $H_0(X)$, $X$'in her yol bileşeni için bir taban elemanı olan serbest Abel grubudur. İki noktanın $H_0(X)$'teki sınıfları, ancak ve ancak aynı yol bileşenindeyseler aynıdır.
:::

::: proof
@lem:shom-components gereğince $X$'in yol bağlantılı olduğunu ve boş olmadığını varsayabiliriz. $C_{-1}(X) = 0$ olduğundan her $0$-zincir bir çevrimdir. $\varepsilon \colon C_0(X) \to \mathbb{Z}$ dönüşümünü $\varepsilon(\sum_x m_x x) = \sum_x m_x$ ile tanımlayın. Bu dönüşüm örtendir. Bir $f$ yolu için $\varepsilon(\partial f) = \varepsilon(y - x) = 0$ elde ederiz, dolayısıyla $B_0(X) \subseteq \ker \varepsilon$'dur.

Bir $x_0$ noktası sabitleyin. Her $x$ noktası için $x_0$'dan $x$'e giden bir $\gamma_x$ yolu seçin. $\ker \varepsilon$'daki bir $c = \sum_x m_x x$ zinciri şudur:
$$ c = \sum_x m_x x - \Big( \sum_x m_x \Big) x_0 = \sum_x m_x (x - x_0) = \partial \Big( \sum_x m_x \gamma_x \Big) . $$
Demek ki $\ker \varepsilon = B_0(X)$'tir ve $\varepsilon$, her noktanın sınıfını $1$'e gönderen bir $H_0(X) \cong \mathbb{Z}$ izomorfizması indükler.
:::

::: lean thm:shom-h0
:::

Örneğin ayrık topolojili üç noktalı bir kümenin üç yol bileşeni vardır, dolayısıyla $H_0 \cong \mathbb{Z}^3$'tür. G1'deki topoloğun sinüs eğrisi bağlantılıdır ama iki yol bileşeni vardır, dolayısıyla $H_0 \cong \mathbb{Z}^2$'dir. Homoloji bileşenleri değil, yol bileşenlerini görür.

## Bir noktanın homolojisi

::: theorem thm:shom-point (Bir noktanın homolojisi)
Tek noktalı bir $P$ uzayı için $H_0(P) \cong \mathbb{Z}$ ve $n \ne 0$ için $H_n(P) = 0$'dır.
:::

::: proof
Her $n \ge 0$ derecesinde tek bir tekil simpleks vardır: $\sigma_n$ sabit dönüşümü. Demek ki $C_n(P) = \mathbb{Z} \sigma_n$'dir. $\sigma_n$'nin her yüzü $\sigma_{n-1}$'dir, dolayısıyla
$$ \partial \sigma_n = \sum_{i=0}^{n} (-1)^i \sigma_{n-1} = \begin{cases} \sigma_{n-1} & n \ge 2 \text{ çift} , \\ 0 & n \text{ tek} . \end{cases} $$
Kompleks şudur:
$$ \cdots \xrightarrow{\ 1\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \xrightarrow{\ 1\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \to 0 , $$
burada $\partial_1 = 0$, $\partial_2 = 1$, $\partial_3 = 0$ vb. olur. $n$ tek sayıysa $\ker \partial_n = \mathbb{Z}$ ve $\operatorname{im} \partial_{n+1} = \mathbb{Z}$ elde ederiz, dolayısıyla $H_n = 0$'dır. $n \ge 2$ çift sayıysa $\ker \partial_n = 0$ elde ederiz. $0$ derecesinde $\ker \partial_0 = \mathbb{Z}$ ve $\operatorname{im} \partial_1 = 0$'dır, dolayısıyla $H_0 = \mathbb{Z}$'dir.
:::

::: lean thm:shom-point
:::

## İndirgenmiş homoloji

Bir noktanın $0$ derecesindeki $\mathbb{Z}$ grubu can sıkıcıdır: bir uzayın homolojisi ancak uzay boşsa bütün derecelerde aşikârdır. İndirgenmiş homoloji bu grubu ortadan kaldırır.

::: definition def:shom-reduced (İndirgenmiş homoloji) {lean="none: Mathlib has singular homology, but not reduced homology"}
$X$ boş olmayan bir uzay olsun. $\tilde{C}(X)$ genişletilmiş zincir kompleksi her $n \ne -1$ derecesinde $C(X)$ ile aynıdır, $\tilde{C}_{-1}(X) = \mathbb{Z}$'dir ve $\partial_0$ olarak $\varepsilon \colon C_0(X) \to \mathbb{Z}$, $\varepsilon(\sum m_x x) = \sum m_x$ genişletme dönüşümü alınır. Homolojisi, $X$'in $\tilde{H}_n(X)$ **indirgenmiş homoloji**sidir (reduced homology).
:::

@thm:shom-h0 teoreminin ispatı gereğince $\varepsilon \partial_1 = 0$ olduğundan bu kompleks bir zincir kompleksidir. $C(X)$'ten yalnızca $0$ ve $-1$ derecelerinde farklıdır. Demek ki $n \ge 1$ için $\tilde{H}_n(X) = H_n(X)$ ve $\tilde{H}_0(X) = \ker \varepsilon / B_0(X)$'tir. $\varepsilon$ dönüşümü örtendir, dolayısıyla $\tilde{H}_{-1}(X) = 0$'dır. $0 \to \tilde{H}_0(X) \to H_0(X) \to \mathbb{Z} \to 0$ dizisi tamdır ve $\mathbb{Z}$ serbest olduğundan parçalanır: bir noktanın sınıfı $1$'e gider. Demek ki
$$ H_0(X) \cong \tilde{H}_0(X) \oplus \mathbb{Z} . $$
@thm:shom-h0 gereğince $\tilde{H}_0(X)$ serbesttir ve rankı, yol bileşenlerinin sayısından bir eksiktir. @thm:shom-point gereğince bütün $n$ için $\tilde{H}_n(P) = 0$'dır. Bir $f \colon X \to Y$ dönüşümü $\varepsilon \circ f_\sharp = \varepsilon$ eşitliğini sağlar, dolayısıyla indirgenmiş homolojide de dönüşümler indükler.

## Tekil simpleksel küme

$d_i$ yüz dönüşümleriyle tekil simplekslerin $X_n$ kümeleri bir $S(X)$ Delta kompleksi oluşturur. Bunlar daha fazla yapı taşır. $i$ ve $i + 1$ yerlerindeki koordinatları toplayan $s_i \colon \Delta^{n+1} \to \Delta^n$ dönüşümü, $X_n$'den $X_{n+1}$'e giden $\sigma \mapsto \sigma \circ s_i$ dejenerelik dönüşümlerini verir. Bu dönüşümlerin özdeşliklerini sağlayan yüz ve dejenerelik dönüşümleri olan kümeler bir simpleksel küme oluşturur ve $S(X)$, $X$'in tekil simpleksel kümesidir. F6 simpleksel kümeleri, sonlu sıralı kümelerin bir kategorisi üzerindeki funktörler olarak inceler.

$S(X)$ Delta kompleksinin $|S(X)|$ uzayının, her $\Delta^n \to X$ dönüşümü için bir $n$-simpleksi vardır. $\sigma$ dönüşümlerinin kendileri bir $|S(X)| \to X$, $[\sigma, t] \mapsto \sigma(t)$ dönüşümü tanımlar. Bunun bütün homotopi grupları üzerinde izomorfizmalar indüklediği gösterilebilir; böylece her uzay, bu tür dönüşümler farkıyla, bir Delta kompleksinin uzayıdır.

Uzaylar ile kompleksler arasındaki ikinci bir köprü, bir açık örtünün siniridir. $\mathcal{U}$, $X$'in bir açık örtüsü olsun. Siniri, $\mathcal{U}$ kümesi üzerinde, simpleksleri ortak bir noktası olan sonlu ve boş olmayan aileler olan simpleksel komplekstir. Örneğin $S^1$'i, herhangi ikisi kesişen ama üçünün birden ortak noktası olmayan üç açık yayla örtün. Sinir, bir üçgenin sınırıdır, yani bir çemberdir. Örtü sonlu olsun ve $X$ parakompakt, örneğin bir metrik uzay olsun. Örtünün kümelerinin boş olmayan bütün sonlu kesişimleri büzülebilir olduğunda, sinirin uzayı $X$'in homotopi tipine sahiptir. Bu, ispatsız verdiğimiz sinir teoremidir [@hatcher2002, Sonuç 4G.3]. F6 kategorilerin sinirlerine geri döner.

::: check chk:shom-singular
1. $\sigma \colon \Delta^2 \to X$ sabit ve değeri $x$ olsun. $\partial \sigma$'yı hesaplayın.
2. $\mathbb{R}$'nin $\{ 0 \} \cup [1, 2] \cup \{ 1/n : n \ge 2 \}$ alt uzayının $H_0$'ı nedir? Rankını bir kardinal olarak verin.
3. $X$ iki ayrık çemberin birleşimi olsun. $\tilde{H}_0(X)$ nedir?
:::
