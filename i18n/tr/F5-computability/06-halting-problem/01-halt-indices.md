---
title: Sayılar olarak programlar
source: content/F5-computability/06-halting-problem/01-halt-indices.md
source_hash: "d3eb22cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 her yazmaç programına bir sayı, her sayıya da bir program verdi: $\#\mathrm{halt} = 0$, $\#\mathrm{inc}(r) = 2r + 1$, $\#\mathrm{dec}(r, k) = 2\pi(r, k) + 2$ ve $I_1, \dots, I_n$ programı $\operatorname{code}(\# I_1, \dots, \# I_n)$ sayısını alır (@prop:rgm-numbering). Bu kısım, bu numaralandırmanın cildin geri kalanında kullanılan parçalarını adlandırır.

::: definition def:halt-index (İndis, tanım kümesi)
$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ hesaplanabilir bir fonksiyon olsun. $\varphi^{(k)}_e = f$ olacak şekildeki bir $e$ sayısına $f$ fonksiyonunun **indis**i (index) denir. $\varphi_e$ fonksiyonunun tanım kümesi şudur:
$$ W_e = \{ x \in \mathbb{N} : \varphi_e(x) \downarrow \}, $$
yani $P_e$ programının durduğu girdilerin kümesi.
:::

::: lean def:halt-index
:::

@fig:halt-numbering ilk yirmi programı listeler. Çoğu hemen durur. $P_2$ programı $\mathrm{inc}(0)$ olup $1$ sabitini hesaplar, bu yüzden $W_2 = \mathbb{N}$ olur. Daha ileride $P_{22} = \mathrm{dec}(0, 1)$ her girdide döngüye girer, bu yüzden $W_{22} = \emptyset$ olur. $P_{56} = \mathrm{dec}(1, 1)$ ancak ve ancak $x = 0$ ise döngüye girer, bu yüzden $W_{56} = \{ x : x \ge 1 \}$ olur. $P_{3566} = \mathrm{dec}(1, 0), \mathrm{dec}(0, 2)$ yalnızca $0$ girdisinde durur, bu yüzden $W_{3566} = \{ 0 \}$ olur. Sayılar, programın uzunluğuyla birlikte hızla büyür: Bölüm 1'deki Add programı yedi komuttan oluşur ve sayısı $99$ basamaklıdır.

::: figure fig:halt-numbering {fig=f5-halt-numbering width=1.0}
$P_0, \dots, P_{19}$ programları sayılarının sırasıyla ve her birinin hesapladığı tek argümanlı fonksiyonla. Bir program $\mathrm{halt}$ komutuna ya da programda bulunmayan bir komut numarasına ulaşınca durur. Bu yüzden $\mathrm{dec}(0, 0)$ hemen durur ve $R_0 = 0$ olur.
:::

Numaralandırmayla ilgili iki olgu bu bölümü taşır. $e \mapsto P_e$ ve $P \mapsto$ sayısı dönüşümleri algoritmalarla hesaplanır: bunlar Bölüm 1'deki `ProgramOf` ve `ProgramCode` fonksiyonlarıdır. Ayrıca her hesaplanabilir fonksiyon listede sonsuz kez görünür.

::: proposition prop:halt-padding (Dolgu lemması)
İlkel özyinelemeli öyle bir $\operatorname{pad}$ fonksiyonu vardır ki her $e$ ve $k$ için $\varphi^{(k)}_{\operatorname{pad}(e)} = \varphi^{(k)}_e$ ve $\operatorname{pad}(e) > e$ olur. Böylece her hesaplanabilir fonksiyonun sonsuz sayıda indisi vardır: $e < \operatorname{pad}(e) < \operatorname{pad}(\operatorname{pad}(e)) < \cdots$.
:::

::: proof
$\operatorname{pad}(e)$, $P_e$ programının ardına bir $\mathrm{halt}$ eklenmesiyle elde edilen programın sayısı olsun. $P_e$ programının $n$ komutu varsa yeni programda $n + 1$ numaralı komut $\mathrm{halt}$ olur. $P_e$ programının bir çalışması bir $\mathrm{halt}$ komutunda ya da $1, \dots, n$ dışındaki bir komut numarasında durur. $n + 1$ numaralı komut $\mathrm{halt}$ olduğundan yeni program da bunların her birinde durur. Böylece iki çalışma adım adım aynıdır.

Kodlar üzerinde $\operatorname{pad}$, $e = 1 + \pi(a_1, 1 + \pi(a_2, \dots 1 + \pi(a_n, 0)))$ ifadesindeki en içteki $0$ değerini $\operatorname{code}(0) = 1$ ile değiştirir. $\pi(m, n)$ değeri $n$ ile arttığından iç içe yerleşimin her düzeyi artar ve $\operatorname{pad}(e) > e$ olur. Fonksiyon, @prop:prec-coding gereğince ilkel özyinelemelidir: $e$ sayısını çözer, sonuna $0$ ekler ve yeniden kodlar. Döngüler $e$ sayısının uzunluğuyla sınırlıdır.
:::

::: lean prop:halt-padding
:::

Bölüm 1, @exr:rgm-padding alıştırmasında sonsuz sayıda indis istemişti. **Dolgu lemması** bunlara ek olarak, indisleri ilkel özyinelemeli bir fonksiyonun ürettiğini ve bu fonksiyonun artan olduğunu söyler. Bölüm 8 bu biçimi özyineleme teoreminde kullanır.

::: check chk:halt-indices
1. @fig:halt-numbering içindeki programlardan hangileri $0$ sabitini, hangileri $1$ sabitini hesaplar?
2. $W_{11}$ nedir? $\operatorname{pad}(2)$ değerini hesaplayın.
3. Bir programın başına $\mathrm{halt}$ eklemek neden bir dolgu vermez?
:::
