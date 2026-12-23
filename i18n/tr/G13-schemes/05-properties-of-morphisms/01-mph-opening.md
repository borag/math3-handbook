---
title: "Hangi görüntüler ortaya çıkabilir"
source: content/G13-schemes/05-properties-of-morphisms/01-mph-opening.md
source_hash: "6ee34b14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düzlemin bir dönüşümü

$k$ bir cisim ve $f : \mathbb{A}^2_k \to \mathbb{A}^2_k$, $(x, y) \mapsto (x, xy)$ morfizması olsun. $u \mapsto x$ ve $v \mapsto xy$ ile $k[u, v] \to k[x, y]$ homomorfizmasına aittir. @exr:fpr-chart-of-blowup alıştırmasında, hedefin, kapalı olan ya da olmayan, her $P$ noktası üzerindeki lifi bulursunuz. $a$ ve $b$, $u$ ve $v$'nin $\kappa(P)$'deki değerleri olsun. Lif $\operatorname{Spec}\kappa(P)[x, y]/(x - a, xy - b)$'dir.

- $a \ne 0$ için lif, $y = b/a$ ile, tek bir noktadır.
- $a = 0$ ve $b \ne 0$ için lif boştur.
- $a = b = 0$ için lif $\operatorname{Spec} k[y]$ doğrusudur.

Demek ki görüntü şudur:
$$ f(\mathbb{A}^2_k) = D(u) \cup V(u, v) . $$ {#eq:mph-opening-image}

::: example ex:mph-opening (Ne açık ne de kapalı olan bir görüntü)
@eq:mph-opening-image kümesi, yoğun olan $D(u)$ açık kümesini içerir. Bütün düzlem değildir, dolayısıyla kapalı değildir. Açık mıdır? Tümleyen, $V(u)$ doğrusunun jenerik noktası olan $(u)$ noktasını içerir: orada $a = 0$'dır ve $b$ doğrunun koordinatıdır. Bu noktanın kapanışı $V(u)$'dur ve orijini içerir. Orijin görüntüdedir. Demek ki tümleyen kapalı değildir ve görüntü açık değildir.

Görüntü, bir $U$ açık kümesi ile bir $Z$ kapalı kümesinin kesişimi de değildir. Böyle bir $Z$, yoğun olan $D(u)$ kümesini içerir. Demek ki $Z$ düzlemdir ve görüntü $U$ olurdu. Ama görüntü, böyle iki kesişimin, $D(u)$ ve $V(u, v)$'nin, birleşimidir.
:::

$U$ açık ve $Z$ kapalı olmak üzere $U \cap Z$ biçimindeki bir kümeye *yerel kapalı* denir. Demek ki burada görüntü iki yerel kapalı kümenin bir birleşimidir.

Görüntüyü sonlu bir cisim üzerinde sayabiliriz. $k = \mathbb{F}_p$ için $f(\mathbb{A}^2_k)$'nin değerleri $\mathbb{F}_p$'de olan noktaları, $a \ne 0$ olan $(a, b)$ ikilileri ve $(0, 0)$ ikilisidir. Bu, $(p - 1)p + 1 = p^2 - p + 1$ ikili verir. $f$'yi bütün $p^2$ ikiliye uygulayan bir program aynısını bulur.

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
| --- | --- | --- | --- | --- | --- | --- |
| görüntüdeki ikililer | $3$ | $7$ | $21$ | $43$ | $111$ | $157$ |

## Gerçek bir resmin gizlediği

@fig:mph-opening koordinatları gerçek olan noktaları gösterir. $f$ dönüşümü için bu, doğru cevabı verir. $g : \mathbb{A}^1_{\mathbb{R}} \to \mathbb{A}^1_{\mathbb{R}}$, $t \mapsto t^2$ dönüşümü için vermez. Kare olan gerçek sayılar bir yarı doğru oluşturur. $\mathbb{R}$'nin, polinom denklemleri ve bunların değillemeleriyle betimlenen bir alt kümesi sonludur ya da tümleyeni sonludur ve bir yarı doğru bunların hiçbiri değildir. Ama $g$, şemaların bir dönüşümü olarak örtendir. $-1$ üzerindeki lif $\operatorname{Spec}\mathbb{R}[t]/(t^2 + 1) = \operatorname{Spec}\mathbb{C}$, yani tek bir noktadır.

::: pitfall pit:mph-rational-image (Noktaların görüntüsü ve görüntünün noktaları)
$f : X \to Y$, bir $k$ cismi üzerindeki şemaların bir morfizması olsun. Bir $y$ noktası, $X_y$ lifi boş olmadığında $f(X)$'tedir. Yalnızca $X_y$'nin $k$ değerli bir noktası olduğunda $k$ değerli bir noktadan gelir. Bu bölümde görüntü sözcüğü $f(X)$, yani $X_y \ne \varnothing$ olan bütün $y$'lerin kümesi demektir.
:::

## Tam sayılar üzerinde görüntüler

Aynı soru $\mathbb{Z}$ üzerinde de anlamlıdır. $\operatorname{Spec}\mathbb{Z}$'ye giden üç morfizmaya bakıyoruz.

1. $\mathbb{Z}[x]/(2x - 1)$ halkası $\mathbb{Z}[1/2]$'dir. Tek sayı olan bir $p$ asalı üzerindeki lif tek bir noktadır, $(0)$ üzerindeki lif de öyledir. $2$ üzerindeki lif $\mathbb{F}_2[x]/(-1) = 0$'ın spektrumudur, dolayısıyla boştur. Görüntü $D(2)$ açık kümesidir. Kapalı değildir, çünkü jenerik noktayı içerir.
2. $\mathbb{Z}/6$ halkası $2$ ve $3$ üzerinde iki nokta verir. Görüntü kapalıdır.
3. $\mathbb{Q}$ halkası $(0)$ üzerinde tek bir nokta verir. Görüntü $\{(0)\}$'dır. $\operatorname{Spec}\mathbb{Z}$'nin boş olmayan bir açık kümesi, sonlu sayıda asal dışında bütün asalları içerir. Demek ki $(0)$'ı içeren yerel kapalı bir küme sonsuzdur ve görüntü, yerel kapalı kümelerin sonlu bir birleşimi değildir.

$\mathbb{Z}[1/2]$ ile $\mathbb{Q}$ arasındaki fark nedir? $\mathbb{Z}[1/2]$ için tek bir yeni eleman yeter. $\mathbb{Q}$ için hiçbir sonlu sayıda yeni eleman yetmez: sonlu sayıda kesrin paydalarında yalnızca sonlu sayıda asal vardır. Bu, @sec:mph-finite-type kısmının koşuludur ve orada, gereken biricik koşulun bu olduğunu ispatlıyoruz.

::: check chk:mph-opening
1. $(x, y) \mapsto (x, x^2y)$'nin ve $(x, y) \mapsto (xy, xy^2)$'nin görüntüsünü, @eq:mph-opening-image içindeki gibi, bulun.
2. $p$ tek sayı olmak üzere $k = \mathbb{F}_p$ olsun. $\mathbb{F}_p^2$'nin kaç ikilisi $(x, y) \mapsto (x, y^2)$ altında ikililerin görüntüsüdür? Şemaların bu morfizmasının görüntüsü nedir?
3. $\operatorname{Spec}\mathbb{Z}[x]/(6x^2 - 2x) \to \operatorname{Spec}\mathbb{Z}$'nin görüntüsünü bulun.
4. $\operatorname{Spec}\mathbb{Z}_{(2)} \to \operatorname{Spec}\mathbb{Z}$'nin görüntüsü yerel kapalı kümelerin sonlu bir birleşimi midir?
:::
