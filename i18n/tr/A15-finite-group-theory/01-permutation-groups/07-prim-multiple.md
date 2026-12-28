---
title: Çok kat geçişli gruplar
source: content/A15-finite-group-theory/01-permutation-groups/07-prim-multiple.md
source_hash: "2d3a2209"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

On iki kartın iki karıştırması herhangi beş kartı herhangi beş yere, hem de yalnızca bir biçimde getirir. Bu kısımda bir grubun kaç noktayı istediği yere götürebildiğini sayacağız.

## Birkaç noktayı birden taşımak

::: definition def:prim-multiply-transitive (k kat geçişli ve kesin k kat geçişli) {lean="none: Mathlib has multiply pretransitive actions, and the tie is not made yet"}
$G$, $|X| = n$ olan $X$ üzerinde etki etsin ve $1 \le k \le n$ olsun. Farklı noktalardan oluşan herhangi iki $(x_1, \dots, x_k)$ ve $(y_1, \dots, y_k)$ dizisi için, her $i$ için $gx_i = y_i$ olan bir $g \in G$ varsa etki *$k$ kat geçişlidir*. Böyle bir $g$'den her zaman tam olarak bir tane varsa etkiye **kesin k kat geçişli etki** (sharply k-transitive action) denir. Bir $k \ge 2$ için $k$ kat geçişli olan bir etkiye **çok kat geçişli etki** (multiply transitive action) denir.
:::

Demek ki 1 kat geçişli geçişli demektir, kesin 1 kat geçişli ise düzenli demektir. $k$ kat geçişli bir etki her $j \le k$ için $j$ kat geçişlidir. Bu, genellikle noktalar birer birer alınarak test edilir.

::: lemma lem:prim-one-point-more (Noktaları birer birer almak) {lean="none: Mathlib has it for point stabilizers, and the tie is not made yet"}
$1 \le j < k \le n$ olsun ve $G$, $n$ noktalı bir $X$ kümesi üzerinde etki etsin.

1. $Y$, $j$ noktalı bir küme olsun. Etki ancak ve ancak $j$ kat geçişli ise ve $G_{(Y)}$, $X \setminus Y$ üzerinde $(k - j)$ kat geçişli ise $k$ kat geçişlidir.
2. Etki $k$ kat geçişliyse $|G|$, $n(n - 1) \cdots (n - k + 1)$'in bir katıdır. Sadık ve $k$ kat geçişli bir etki ancak ve ancak $|G|$ bu sayıya eşitse kesin $k$ kat geçişlidir.
:::

::: proof
Madde 1 için $Y$'nin bir $(y_1, \dots, y_j)$ sırasını sabitleyin. Etki $k$ kat geçişliyse $y_1, \dots, y_j$ ile başlayan $k$ noktalı dizilere bakın. Bunlardan birini bir başkasına gönderen bir eleman $G_{(Y)}$'dedir, bu yüzden $G_{(Y)}$ geri kalan noktalar üzerinde $(k - j)$ kat geçişlidir. Tersine, $(x_1, \dots, x_k)$ farklı noktalardan oluşan herhangi bir dizi olsun. $j$ kat geçişlilik gereğince bir $g$, dizinin ilk $j$ noktasını $y_1, \dots, y_j$'ye gönderir. Sonra $G_{(Y)}$'nin bir elemanı öbür $k - j$ görüntüyü $Y$'nin dışında önceden verilen herhangi noktalara gönderir. Demek ki her dizi belirli bir diziye götürülebilir, dolayısıyla başka herhangi bir diziye de götürülebilir.

Madde 2 için: $G$, $k$ farklı noktadan oluşan $n(n - 1) \cdots (n - k + 1)$ dizi üzerinde geçişli olarak etki eder. Yörünge-sabitleyen teoremi gereğince bu sayı $|G|$'yi böler. Oran, bir dizinin sabitleyeninin mertebesidir. Diziler üzerindeki etki ancak ve ancak bu mertebe 1 ise düzenlidir.
:::

$S_n$ grubu $n$ nokta üzerinde kesin $n$ kat geçişlidir. Aynı zamanda kesin $(n - 1)$ kat geçişlidir, çünkü son noktanın görüntüsü bir seçim değildir. $n \ge 3$ olan $A_n$ grubu kesin $(n - 2)$ kat geçişlidir. $n$ noktanın, verilen $n - 2$ noktayı verilen görüntülere gönderen iki permütasyonundan biri çift, öbürü tek permütasyondur. Kısım 1.1 gereğince $r$ ve $s$ karıştırmalarının grubu 12 nokta üzerinde kesin 5 kat geçişlidir.

Bunlar güçlü isteklerdir ve örnekler seyrektir. Jordan 1870'lerde, $k \ge 4$ için kesin $k$ kat geçişli bir grubun $S_k$, $S_{k+1}$ ya da $A_{k+2}$ olduğunu, ya da $k = 4$ ve $n = 11$ olduğunu, ya da $k = 5$ ve $n = 12$ olduğunu ispatladı [@dixon1996, Bölüm 7]. Sonlu basit grupların sınıflandırılması daha fazlasını verir: $n$ nokta üzerinde 6 kat geçişli bir grup $A_n$'yi içerir [@dixon1996, Bölüm 7]. Sınıflandırmayı kullanmayan bir ispat bilinmemektedir. İki sonuç da burada yalnızca ifade edilir ve onları kullanmayız. @exr:prim-sharply-four, Jordan teoreminin ilk adımını ele alır.

## Kesirli doğrusal dönüşümler

$k = 3$ için sonsuz bir aile vardır. $\mathbb{F}_q$, $q$ elemanlı cisim olsun; burada $q$ bir asalın kuvvetidir. $\mathbb{F}_q^2$ uzayında sıfırdan farklı $q^2 - 1$ vektör vardır ve 0'dan geçen her doğru bunların $q - 1$ tanesini içerir. Demek ki 0'dan geçen $q + 1$ doğru vardır. Bu doğruların kümesine $\mathbb{F}_q$ üzerindeki *projektif doğru* denir. $x \in \mathbb{F}_q$ olmak üzere $(x, 1)$ vektörünün doğrusuna $x$, $(1, 0)$'ın doğrusuna $\infty$ adını verin. Tersinir bir matris doğruları şöyle permüte eder:

$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix} \colon \ x \mapsto \frac{ax + b}{cx + d} , \qquad ad - bc \ne 0 .
$$ {#eq:prim-fractional}

Burada $x = -d/c$, $\infty$'a gider; $\infty$ ise $a/c$'ye gider ve bu $c = 0$ için $\infty$'dur. Bir matris ancak ve ancak birim matrisin bir katı ise her doğruyu sabit bırakır: $(1, 0)$, $(0, 1)$ ve $(1, 1)$ kendi katlarına gidiyorsa matris, elemanları eşit olan köşegen bir matristir. $\mathrm{PGL}_2(q)$ grubu, $\mathrm{GL}_2(q)$'nun bu $q - 1$ matrise göre bölüm grubudur. $q + 1$ doğru üzerinde sadık olarak etki eder.

::: proposition prop:prim-pgl2 (Kesin 3 kat geçişli bir grup) {lean="none: not in Mathlib"}
$\mathrm{PGL}_2(q)$ grubu, $\mathbb{F}_q^2$ içinde $0$'dan geçen $q + 1$ doğru üzerinde kesin 3 kat geçişlidir. Mertebesi $(q + 1)q(q - 1)$'dir.
:::

::: proof
$\ell_1, \ell_2, \ell_3$ üç farklı doğru olsun ve $w \in \ell_3$ sıfırdan farklı bir vektör olsun. $\ell_1$ ve $\ell_2$'nin sıfırdan farklı vektörleri bir taban oluşturur, bu yüzden $u_1 \in \ell_1$ ve $u_2 \in \ell_2$ olmak üzere $w = u_1 + u_2$ yazılır. $\ell_3$, $\ell_1$ ve $\ell_2$'den farklı olduğundan ne $u_1$ ne de $u_2$ 0'dır. Demek ki üç doğru, $u_1 + u_2$ üçüncü doğruyu gerecek biçimde bir $u_1, u_2$ tabanı verir. $w$'nin başka bir seçimi bir $tw$ katıdır ve $tu_1, tu_2$ tabanını verir. Demek ki taban, ortak bir çarpan farkıyla tektir.

$\ell_1', \ell_2', \ell_3'$, tabanı $u_1', u_2'$ olan başka üç farklı doğru olsun. $u_i \mapsto u_i'$ olan doğrusal dönüşüm, $i = 1, 2, 3$ için $\ell_i$'yi $\ell_i'$'ye gönderir. $A$ bunu yapan herhangi bir doğrusal dönüşümse $Au_1, Au_2$, $\ell_1', \ell_2', \ell_3'$'ye ait türden bir tabandır. Demek ki ortak bir $t$ çarpanıyla $Au_i = tu_i'$ olur ve böyle bütün $A$'lar $\mathrm{PGL}_2(q)$'nun aynı elemanını verir. Mertebe @lem:prim-one-point-more ile çıkar.
:::

Küçük $q$ için bildiğimiz grupları buluruz. $q = 2$ ve $q = 3$ için mertebeler 6 ve 24'tür, dolayısıyla $\mathrm{PGL}_2(2) \cong S_3$ ve $\mathrm{PGL}_2(3) \cong S_4$ olur. $\mathrm{PGL}_2(4)$ grubunun 60 elemanı vardır ve 5 nokta üzerinde sadık olarak etki eder. $S_5$ içindeki indeksi 2'dir, dolayısıyla @cor:alt-normal-sn gereğince $A_5$'tir. İlk yeni grup $\mathrm{PGL}_2(5)$'tir.

::: example ex:prim-pgl-five (Altı nokta ve 120 eleman)
$\mathrm{PGL}_2(5)$ grubu $0, 1, 2, 3, 4, \infty$ üzerinde etki eder ve $6 \cdot 5 \cdot 4 = 120$ elemanı vardır. $0 \mapsto 1$, $1 \mapsto 3$ ve $\infty \mapsto 0$ olan elemanı arayalım. $\infty$, $0$'a gittiği için dönüşüm $x \mapsto b/(cx + d)$'dir ve $b = 1$ alabiliriz. $0 \mapsto 1$'den $d = 1$, $1 \mapsto 3$'ten $c + 1 = 1/3 = 2$ elde ederiz. Demek ki dönüşüm $x \mapsto 1/(x + 1)$'dir. Öbür görüntüler artık zorunludur: $2 \mapsto 2$, $3 \mapsto 4$ ve $4 \mapsto \infty$, bkz. @fig:prim-projective-line.

$x \mapsto x + 1$ dönüşümü $\infty$'u sabit bırakan bir 5-devirdir. $x \mapsto 2x$ dönüşümü $0$ ve $\infty$'u sabit bırakan bir 4-devirdir. 1'den farklı hiçbir eleman üç noktayı sabit bırakmaz. Özellikle grup hiçbir transpozisyon ve hiçbir 3-devir içermez. Mertebesine göre $S_6$ içindeki indeksi 6'dır. Altı nokta sabitleyeninden biri değildir, çünkü geçişlidir. @exr:prim-s5-in-s6, bu grubun $S_5$'e izomorf olduğunu gösterir.
:::

::: figure fig:prim-projective-line {fig=a15-prim-projective-line width=0.85}
Altı noktasıyla $\mathbb{F}_5$ üzerindeki projektif doğru ve $\mathrm{PGL}_2(5)$'in $x \mapsto 1/(x + 1)$ elemanı. Üç düz ok, seçtiğimiz $0 \mapsto 1$, $1 \mapsto 3$ ve $\infty \mapsto 0$ görüntülerini gösterir. Bunlar dönüşümü belirler. Kesikli oklar ve 2'deki kesikli ilmek öbür üç görüntüyü gösterir.
:::

::: example ex:prim-shuffles-pgl (Kusursuz karıştırmaların altı çifti)
@eq:prim-perfect-shuffles içindeki $o$ ve $i$ kusursuz karıştırmaları, $0 \le t \le 5$ olan altı $\{t, 11 - t\}$ çiftini permüte eder. Formüllere göre $o$, $0$'ın çiftini sabit bırakır ve öbürlerini $1 \to 2 \to 4 \to 3 \to 5 \to 1$ devri içinde hareket ettirir. $i$ karıştırması çiftleri $0 \to 1 \to 3 \to 4 \to 2 \to 5 \to 0$ devri içinde hareket ettirir. 0'ın çiftine yeni ad olarak $\infty$, $1, 2, 4, 3, 5$'in çiftlerine de $0, 1, 2, 3, 4$ adlarını verin. O zaman $o$, $x \mapsto x + 1$ olur. Yeni adlarla $i$, $\infty \to 0 \to 3 \to 2 \to 1 \to 4 \to \infty$'dur ve bu $x \mapsto 3/(x + 1)$'dir. Demek ki altı çift üzerindeki grup $\mathrm{PGL}_2(5)$'in içindedir. Program bu grubun 120 elemanı olduğunu bulur, dolayısıyla grup $\mathrm{PGL}_2(5)$'in tamamıdır.
:::

## Düzenli normal alt gruplar

2 kat geçişli bir grup @prop:prim-two-transitive gereğince ilkeldir. Demek ki her minimal normal alt grubu @thm:prim-two-minimal içindeki türlerden biridir. Alt grup düzenliyse yüksek geçişlilik az yer bırakır.

::: theorem thm:prim-regular-normal (Düzenli normal alt gruplar) {lean="none: not in Mathlib"}
$G$, $k \ge 2$ olmak üzere $X$ üzerinde $k$ kat geçişli bir permütasyon grubu olsun ve $N$, $G$'nin düzenli bir normal alt grubu olsun.

1. $N$, bir $p$ asalı için elemanter değişmeli bir $p$-grubudur.
2. $k \ge 3$ ise $p = 2$ ya da $|N| = 3$'tür.
3. $k \ge 4$ ise $|X| = 4$ ve $G = \operatorname{Sym}(X) \cong S_4$'tür.
:::

::: proof
Bir $x$ noktasını sabitleyin ve $ux$ noktasına $u \in N$ adını verin. @thm:prim-affine ispatındaki gibi bir $g \in G_x$ elemanı $ux$'i $(gug^{-1})x$'e gönderir. Demek ki yeni adlarla $G_x$, $N$ üzerinde otomorfizmalarla etki eder. @lem:prim-one-point-more gereğince $N \setminus \{1\}$ kümesi üzerinde $(k - 1)$ kat geçişlidir. Bir otomorfizma denklemleri korur ve kısıtlamaları bu verir.

Madde 1 için: $N \setminus \{1\}$'in herhangi iki elemanından birini öbürüne bir otomorfizma götürür, bu yüzden mertebeleri aynıdır. Bu mertebe bir $p$ asalıdır, çünkü mertebesi bileşik olan bir elemanın, mertebesi daha küçük olan ve 1 olmayan bir kuvveti vardır. Demek ki $N$ bir $p$-grubudur ve @prop:act-p-group-center gereğince $Z(N) \ne 1$'dir. Merkez karakteristiktir, bu yüzden $N \setminus \{1\}$'in bir elemanıyla birlikte bütün elemanlarını içerir. Dolayısıyla $N$ değişmelidir.

Madde 2 için $u \ne 1$ ve $p \ne 2$ olsun. O zaman $u^{-1} \ne u$'dur. $G_x$'in $u$'yu sabit bırakan bir elemanı $u^{-1}$'i de sabit bırakır. Ama $u$'nun $G_x$ içindeki sabitleyeni $N \setminus \{1, u\}$ üzerinde geçişlidir. Demek ki bu küme $\{u^{-1}\}$'dir ve $|N| = 3$ olur.

Madde 3 için $|N| = |X| \ge 4$'tür, bu yüzden 2. madde gereğince $p = 2$ olur. $u \ne v$, $N \setminus \{1\}$'in elemanları olsun. $G_x$'in $u$'yu ve $v$'yi sabit bırakan bir elemanı $uv$'yi de sabit bırakır ve $uv$, $1, u, v$'nin hiçbiri değildir. $u$ ve $v$'nin $G_x$ içindeki sabitleyeni $N \setminus \{1, u, v\}$ üzerinde geçişlidir. Demek ki bu küme $\{uv\}$'dir ve $|X| = 4$ olur. 4 nokta üzerinde 4 kat geçişli bir grup simetrik grubun tamamıdır.
:::

Bütün durumlar ortaya çıkar. $\mathbb{F}_q$'nun $a \ne 0$ olan $x \mapsto ax + b$ afin dönüşümleri kesin 2 kat geçişlidir ve düzenli normal alt grup ötelemelerdir. $\mathbb{F}_2$ üzerinde boyutu en az 2 olan bir uzayın $\mathrm{AGL}(V)$ grubu 3 kat geçişlidir (@exr:prim-agl-two). $|N| = 3$ istisnası, üç nokta üzerindeki $S_3$'tür.

## Basit gruplar için bir test

Bir grubun düzenli bir normal alt grubu yoksa basit bir nokta sabitleyeni bütün grubu basit yapar.

::: proposition prop:prim-simple-stabilizer (Basit sabitleyenler) {lean="none: not in Mathlib in this form"}
$G$, $X$ üzerinde, düzenli bir normal alt grubu olmayan ilkel bir permütasyon grubu olsun. Bir $x$ noktası için $G_x$ basitse $G$ de basittir.
:::

::: proof
$N \ne 1$, $G$'nin normal bir alt grubu olsun. @thm:prim-normal-transitive gereğince geçişlidir, bu yüzden @lem:prim-transitive gereğince $G = NG_x$ olur. $N \cap G_x$ grubu $G_x$'te normaldir. 1 ise $N$ düzenlidir ve bu dışlanmıştır. Demek ki $G_x$'tir ve o zaman $G_x \le N$ ve $G = NG_x = N$ olur.
:::

::: example ex:prim-an-simple (Alterne gruplar bir kez daha)
$A_5$'in basit olduğunu bildiğimizi varsayalım (@thm:alt-a5-simple). $A_6$ grubu 6 nokta üzerinde 4 kat geçişlidir ve bir noktanın sabitleyeni $A_5$'tir. @thm:prim-regular-normal gereğince düzenli bir normal alt grubu olan 4 kat geçişli bir grubun derecesi 4'tür. Demek ki $A_6$'nın böyle bir alt grubu yoktur ve $A_6$ basittir. Aynı biçimde $A_6$ basit olduğu için $A_7$ de basittir ve bu, bütün $n \ge 6$ için böyle sürer. Bu, @thm:alt-an-simple için ikinci bir ispattır. $A_4$'ten $A_5$'e geçen adım işlemez, çünkü $A_4$ basit değildir.
:::

::: check chk:prim-multiple
1. $\mathrm{PGL}_2(7)$'nin kaç elemanı projektif doğrunun sekiz noktasından hiçbirini, tam olarak birini, tam olarak ikisini sabit bırakır? Grubun kesin 3 kat geçişli olduğunu ve yalnızca bir sabit noktası olan elemanların, $b \ne 0$ olan $x \mapsto x + b$'nin eşlenikleri olduğunu kullanın.
2. $\mathrm{PGL}_2(5)$'in, $0$ ile $\infty$'un yerlerini değiştiren ve $1$'i sabit bırakan elemanını bulun.
3. Derecesi 9 olan 4 kat geçişli bir grubun, mertebesi 9 olan normal bir alt grubu olabilir mi?
:::
