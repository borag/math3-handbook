---
title: İç içe kapalı kümeler
source: content/N3-real-analysis/03-complete-spaces/04-cmpl-nested.md
source_hash: "d568e59e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de, her biri bir öncekinin içinde olan kapalı ve sınırlı aralıklardan oluşan bir dizinin ortak bir noktası vardır (@prop:reals-nested-intervals). Ortak nokta bir supremum olarak bulunur ve bunun için doğrunun sıralaması gerekir. Bir metrik uzayda sıralama yoktur, ama uzay tam olduğunda, çapları $0$'a küçülen iç içe kapalı kümeler dizisinin yine de ortak bir noktası vardır.

::: theorem thm:cmpl-cantor-intersection (Cantor kesişim teoremi)
$X$ tam bir metrik uzay olsun ve $F_1 \supseteq F_2 \supseteq F_3 \supseteq \cdots$, $X$'in boş olmayan kapalı kümeleri olsun ve $\operatorname{diam} F_n \to 0$ olsun. O zaman $\bigcap_{n} F_n$ kesişimi tek bir noktadan oluşur.
:::

::: proof
Her $n$ için $x_n \in F_n$ olacak şekilde bir nokta seçin. $m \ge n$ için $F_m \subseteq F_n$ olduğundan $x_m$ ve $x_n$ ikisi de $F_n$ içindedir. Böylece $d(x_m, x_n) \le \operatorname{diam} F_n$ olur. $\varepsilon > 0$ verilsin ve $\operatorname{diam} F_N < \varepsilon$ olacak şekilde $N$ seçin. $m, n \ge N$ için $d(x_m, x_n) \le \operatorname{diam} F_{\min(m, n)} \le \operatorname{diam} F_N < \varepsilon$ buluruz. Demek ki $(x_n)$ bir Cauchy dizisidir ve $X$ tam olduğundan bir $x$ limiti vardır.

$n$'yi sabitleyin. $m \ge n$ olan $x_m$ terimleri $F_n$ içindedir ve $x$'e yakınsar. $F_n$ kapalı olduğundan @thm:mtop-closed-sequential gereğince $x \in F_n$ olur. Bu her $n$ için geçerlidir, yani $x$ kesişimin içindedir. $y$ kesişimin ikinci bir noktası ise her $n$ için $d(x, y) \le \operatorname{diam} F_n$ olur. Böylece $d(x, y) = 0$ ve $y = x$ bulunur.
:::

::: lean thm:cmpl-cantor-intersection
:::

@fig:cmpl-nested-balls içindeki kapalı yuvarlar tipik bir örnektir. Her yuvar bir öncekinin içindedir ve yarıçapı öncekinin yarıçapının yarısıdır. Merkezler, ortak noktaya yakınsayan bir Cauchy dizisi oluşturur.

::: figure fig:cmpl-nested-balls {fig=n3-cmpl-nested-balls width=0.5}
Düzlemin $B_1 \supseteq B_2 \supseteq B_3 \supseteq \cdots$ kapalı yuvarları. Her birinin yarıçapı bir öncekinin yarısıdır. Cantor kesişim teoremi gereğince tek bir ortak $x$ noktaları vardır.
:::

Uzunlukları $b_n - a_n \to 0$ olan, iç içe kapalı ve sınırlı $[a_n, b_n]$ aralıkları dizisi için teorem, @prop:reals-nested-intervals önermesinin tek ortak noktalı durumunu verir. N1'deki önerme uzunluklarla ilgili koşul olmadan da geçerlidir. Bu ek güç, kapalı ve sınırlı aralıkların kompaktlığından gelir. Bölüm 4, her metrik uzaydaki kompakt kümeler için bir sürümünü ispatlar.

## Koşullar gereklidir

Teoremin üç koşulunun her biri gereklidir: tamlık, kapalı kümeler ve $0$'a yakınsayan çaplar.

::: example ex:cmpl-nested-empty (Ortak noktası olmayan iç içe kapalı kümeler)
1. $\mathbb{R}$ içinde $F_n = [n, \infty)$ kümeleri boş değildir, kapalıdır ve iç içedir. Kesişimleri boştur, çünkü bir $x$ gerçek sayısı, $n > x$ olan her $F_n$ kümesinin dışında kalır (@fig:cmpl-nested-empty). Burada $\operatorname{diam} F_n = \infty$ olur.
2. $\mathbb{N}$ üzerinde ayrık metriği alın. Böylece uzay tamdır ve her küme kapalıdır. $F_n = \{ n, n + 1, n + 2, \dots \}$ kümeleri boş değildir ve iç içedir, kesişimleri boştur. Her birinin çapı $1$'dir, yani çaplar $0$'a yakınsamaz.
3. Tam olmayan $\mathbb{Q}$ uzayında $F_n = \{ q \in \mathbb{Q} : |q - \sqrt 2| \le \tfrac1n \}$ kümeleri $\mathbb{Q}$ içinde kapalıdır, $\mathbb{Q}$'nun yoğunluğu sayesinde boş değildir, iç içedir ve çapları en çok $\tfrac2n$'dir. Kesişimleri boştur, çünkü tek aday olan $\sqrt 2$ rasyonel değildir.
4. $\mathbb{R}$ içinde $(0, \tfrac1n)$ aralıkları iç içedir ve uzunlukları $0$'a yakınsar, ama kapalı değillerdir ve kesişimleri boştur.
:::

::: figure fig:cmpl-nested-empty {fig=n3-cmpl-nested-empty width=0.7}
Doğrunun $F_n = [n, \infty)$ kapalı kümeleri, doğrunun üstünde ışınlar olarak çizilmiştir. Her biri bir öncekinin içindedir ve $x$ noktası, sağında başlayan ışınların dışında kalır. Bu yüzden hiçbir nokta hepsinin içinde değildir.
:::

Teoremin bir karşıtı da vardır. Çapları $0$'a yakınsayan, boş olmayan iç içe kapalı kümelerin her dizisinin ortak bir noktası varsa uzay tamdır (@exr:cmpl-nested-converse). Yani Cantor kesişim teoremi, tamlığın dizi yerine kümelerden söz eden başka bir biçimidir. Bölüm 9, Baire teoremini ispatlamak için bu biçimi kullanır: tam bir uzayda, yoğun açık kümelerin sayılabilir bir kesişimi yoğundur.

## Bir kullanım: bir diziden kaçan noktalar

Bölüm 9'un tarzında, teoremin bir kullanımı şöyledir. $X$, hiçbir noktası $X$'in yalıtılmış noktası olmayan tam bir metrik uzay olsun. Hiçbir $(a_n)$ dizisinin $X$'in bütün noktalarını listelemediğini gösteririz. $B_0$, yarıçapı pozitif olan herhangi bir kapalı yuvar olsun. $r > 0$ olmak üzere $B_{n-1} = \overline{B}(c, r)$ kapalı yuvarı verildiğinde, $c$ yalıtılmış olmadığından $B(c, r)$ açık yuvarı $c$'den başka bir nokta içerir. Yani en az iki nokta içerir ve bunlardan biri, $c'$, $a_n$'den farklıdır. $0 < r' \le r/2$, $r' < d(c', a_n)$ ve $r' < r - d(c, c')$ olacak şekilde bir $r'$ yarıçapı seçin. O zaman $B_n = \overline{B}(c', r')$, $B_{n-1}$ içinde kalır ve $a_n$'i içermez. $B_n$ yuvarları iç içe ve kapalıdır, yarıçapları $0$'a yakınsar, bu yüzden ortak bir noktaları vardır. Bu nokta $B_n$ içinde olduğundan her $a_n$'den farklıdır.

$X = \mathbb{R}$ ile bu, $\mathbb{R}$'nin sayılamaz olduğunun yeni bir ispatıdır (@thm:reals-uncountable). Ayrıca, @exr:mtop-cantor-set içindeki Cantor kümesi gibi, $\mathbb{R}$'nin boş olmayan ve yalıtılmış noktası bulunmayan kapalı alt kümelerinin sayılamaz olduğunu da gösterir.

::: check chk:cmpl-nested
1. $(0, 1)$ aralığında, olağan metrikle, çapları $0$'a yakınsayan ve kesişimi boş olan, boş olmayan $F_1 \supseteq F_2 \supseteq \cdots$ kapalı kümeleri bulun.
2. $\ell^\infty$ içinde $F_n$, her $k$ için $|x_k| \le 1$ olan ve $k \le n$ için $x_k = 1$ olan $x$ dizilerinin kümesi olsun. $F_n$ kümeleri kapalı ve iç içe midir? Kesişimleri nedir ve çapları nedir?
3. Teoremin ispatı neden $F_n$ kümelerinin iç içe olmasını gerektirir?
:::
