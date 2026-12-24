---
title: Bir grubu sonlu bölümleri aracılığıyla görmek
source: content/G17-geometric-group-theory/01-cayley-graphs/08-wmet-residual.md
source_hash: "b1c37abd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $k \ne 0$ tam sayısı, bir $m$ için modulo $m$ olarak $0$ değildir. Yani $\mathbb{Z}$'nin sonlu bölümleri birlikte her elemanı görür. Bu hangi gruplar için doğrudur?

::: definition def:wmet-residually-finite (Rezidüel sonlu gruplar)
Bir $G$ grubu verilsin. $G$'deki her $g \ne 1$ için $G$'den sonlu bir gruba giden ve $\varphi(g) \ne 1$ olan bir $\varphi$ homomorfizması varsa $G$'ye **rezidüel sonlu grup** (residually finite group) denir.
:::

@lem:wmet-finitely-many gereğince bu, $G$'deki sonlu indeksli alt grupların kesişiminin $\{ 1 \}$ olduğunu söyler. Bu özellik, $\varphi$'nin kısıtlanmasıyla alt gruplara geçer.

::: proposition prop:wmet-integer-matrices (Tam sayı matrislerinin grupları)
$\mathrm{GL}(n, \mathbb{Z})$'nin her alt grubu rezidüel sonludur.
:::

::: proof
$A \ne I$, $\mathrm{GL}(n, \mathbb{Z})$'de olsun. $A - I$'nin bütün elemanlarının mutlak değerlerinden büyük bir $m$ tam sayısı seçin. Modulo $m$ indirgeme, sonlu $\mathrm{GL}(n, \mathbb{Z}/m)$ grubuna giden bir homomorfizmadır. $A - I$'nin bir elemanı $0$ değildir, bu yüzden modulo $m$ olarak da $0$ değildir ve $A$, $I$'ya gitmez.
:::

Demek ki $\mathbb{Z}^n$ ve $H(\mathbb{Z})$ rezidüel sonludur. $BS(1, 2)$ için $u \mapsto 2^ku + d$ dönüşümlerini büyük bir tek asala göre indirgeyin. $L_2$ için sokağın çok sayıda lambası olan bir çember hâlinde kapanmasını sağlayın. Malcev, herhangi bir cisim üzerindeki matrislerin sonlu üreteçli her grubunun rezidüel sonlu olduğunu ispatladı [@malcev1940]. Bunu kullanmıyoruz. Grup sonlu üreteçli olmalıdır: $\begin{pmatrix} 1 & q \\ 0 & 1 \end{pmatrix}$ matrisleri, $q \in \mathbb{Q}$ olmak üzere, $\mathbb{Q}$'ya izomorf bir grup oluşturur ve bu grup rezidüel sonlu değildir (@exr:wmet-rationals).

::: proposition prop:wmet-free-residual (Serbest gruplar)
Her $F(S)$ serbest grubu rezidüel sonludur.
:::

::: proof
$w = x_1 \cdots x_k$, $k \ge 1$ olan bir indirgenmiş kelime olsun. $\{ 0, 1, \dots, k \}$ kümesinin, her $s \in S$ için bir tane olmak üzere, öyle $\sigma_s$ permütasyonlarını arıyoruz ki $w$, $k$'yi $0$'a taşısın. $x_i$ harfi $i$'yi $i - 1$'e göndermelidir. Bu yüzden $x_i = s$ için $\sigma_s(i) = i - 1$ olmasını, $x_i = s^{-1}$ için $\sigma_s(i - 1) = i$ olmasını isteriz. Bu istekler çelişmez. İçlerinden ikisi $\sigma_s(i)$'ye iki değer ya da iki noktaya aynı $i$ değerini ancak $x_ix_{i+1}$ kelimesi $ss^{-1}$ veya $s^{-1}s$ ise verebilirdi, oysa $w$ indirgenmiştir. Demek ki her $\sigma_s$, sonlu bir kümenin iki alt kümesi arasında birebir bir dönüşümdür ve bir permütasyona genişler. @thm:pres-universal gereğince $\sigma_s$'ler $F(S)$'den sonlu bir gruba giden bir homomorfizma verir ve $w$, $1$'e gitmez.
:::

## İki sonuç

::: definition def:wmet-hopfian (Hopf özellikli gruplar)
Bir $G$ grubu verilsin. Her örten $G \to G$ homomorfizması bir izomorfizma ise $G$'ye **Hopf özellikli grup** (Hopfian group) denir.
:::

::: theorem thm:wmet-malcev (Malcev teoremi)
Sonlu üreteçli ve rezidüel sonlu her grup Hopf özelliklidir.
:::

::: proof
$\varphi \colon G \to G$ örten olsun ve bir $g \ne 1$ için $\varphi(g) = 1$ olsun. Sonlu bir $Q$ grubuna giden ve $\psi(g) \ne 1$ olan bir $\psi$ homomorfizması seçin. $n \ge 0$ için $\psi_n = \psi \circ \varphi^n$ olsun. $\varphi^n$ örten olduğundan $\varphi^n(g_n) = g$ olan bir $g_n$ vardır. O zaman $\psi_n(g_n) = \psi(g) \ne 1$ olur, ama bütün $m > n$ için $\psi_m(g_n) = 1$ olur, çünkü $\varphi^m(g_n) = \varphi^{m-n}(g) = 1$. Demek ki $\psi_0, \psi_1, \dots$ homomorfizmalarının hepsi birbirinden farklıdır. Ama $G$'den $Q$'ya giden bir homomorfizmayı sonlu sayıda üretecin görüntüleri belirler, bu yüzden bunlardan yalnızca sonlu sayıda vardır.
:::

Örneğin $n$ eleman $F_n$'yi üretiyorsa bu elemanlar bir tabandır: harfleri onlara gönderen homomorfizma örtendir, bu yüzden bir izomorfizmadır. Hopf özellikli olmayan sonlu üreteçli gruplar da vardır. Baumslag ve Solitar, $BS(2, 3)$'ün böyle olmadığını buldu [@baumslagsolitar1962]. $a \mapsto a^2$ ve $t \mapsto t$ ile verilen dönüşüm örten bir homomorfizmadır, çünkü görüntü $a^2$'yi ve $ta^2t^{-1} = a^3$'ü içerir. Bu dönüşüm $[tat^{-1}, a]$'yı $[a^3, a^2] = 1$'e gönderir. Bölüm 6, bu komütatörün $BS(2, 3)$'te $1$ olmadığını gösterir. Demek ki $BS(2, 3)$ rezidüel sonlu değildir.

::: theorem thm:wmet-mckinsey (Sonlu bölümler kelime problemini çözer)
Sonlu sunumlu ve rezidüel sonlu her grubun kelime problemi çözülebilirdir.
:::

::: proof
$S$ ve $R$ sonlu olmak üzere $G = \langle S \mid R \rangle$ olsun ve $w$, $S$ üzerinde bir kelime olsun. İki aramayı sırayla, her birinden birer adım atarak yürütün. Birincisi $r^{\pm 1}$ elemanlarının eşleniklerinin bütün çarpımlarını listeler ve $w$'nin indirgenmiş biçimi ortaya çıkarsa durur. İkincisi $m = 1, 2, \dots$ değerlerini ve $s \in S$ olmak üzere $\sigma_s \in S_m$ permütasyonlarının bütün ailelerini tarar. Her bağıntı sözcüğünün $1$'e gidip gitmediğini, yani ailenin bir $G \to S_m$ homomorfizması verip vermediğini kontrol eder ve $w$, $1$'e gitmiyorsa durur. $G$'de $w = 1$ ise yalnızca birinci arama durur. $w \ne 1$ ise yalnızca ikincisi durur: $G$'nin bir sonlu bölümü $w$'yi görür ve sonlu bir grup bir $S_m$'ye gömülür.
:::

McKinsey bu ilkeyi 1943'te cebir sınıfları için kullandı [@mckinsey1943]. İlke, Dehn fonksiyonu için bir sınır gerektirmez, ama süre için bir kestirim de vermez. @thm:pres-novikov-boone ile birlikte, rezidüel sonlu olmayan sonlu sunumlu bir grubun var olduğunu gösterir.

::: check chk:wmet-residual
1. $\mathbb{Z}^2$'nin, içinde $(6, 10)$'un $0$ olmadığı bir sonlu bölümünü bulun.
2. @prop:wmet-free-residual için verilen ispat, $w = ab$ için hangi permütasyonları verir?
3. $\mathbb{Z}^\infty = \bigoplus_{\mathbb{N}} \mathbb{Z}$ Hopf özellikli midir?
:::
