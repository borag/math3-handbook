---
title: Diziler
source: content/D2-combinatorics/07-symbolic-method/02-smb-sequence.md
source_hash: "c75a0bbf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kelime harflerden oluşan bir dizidir, bir bileşim parçalardan oluşan bir dizidir ve bir şeridin döşemesi karolardan oluşan bir dizidir. Dizi yapısı bunların hepsini bir arada üretir. Bu yapının üreteç fonksiyonlar üzerindeki işlemi formal geometrik seri $1/(1 - A)$'dır ve bu kısım onu her türlü kısıtlamayla bileşimleri saymak için kullanır.

## Dizi yapısı

::: definition def:smb-sequence (Dizi yapısı)
$\mathcal{B}$, büyüklüğü 0 olan hiçbir nesnesi bulunmayan bir sınıf olsun. $k \ge 0$ ve her $\beta_i \in \mathcal{B}$ olmak üzere $(\beta_1, \dots, \beta_k)$ sonlu dizilerinin, büyüklüğü $\lvert \beta_1 \rvert + \dots + \lvert \beta_k \rvert$ alınarak oluşturduğu $\operatorname{SEQ}(\mathcal{B})$ sınıfına **dizi yapısı** (sequence construction) denir. Yani şu eşitlik geçerlidir:
$$ \operatorname{SEQ}(\mathcal{B}) = \mathcal{E} + \mathcal{B} + \mathcal{B} \times \mathcal{B} + \mathcal{B} \times \mathcal{B} \times \mathcal{B} + \cdots . $$
:::

::: lean def:smb-sequence
:::

$k = 0$ olan boş dizi, büyüklüğü 0 olan nesnedir. $b_0 = 0$ koşulu gereklidir. $\mathcal{B}$ sınıfında büyüklüğü 0 olan bir $\varepsilon$ nesnesi olsaydı, $(\varepsilon)$, $(\varepsilon, \varepsilon)$, $(\varepsilon, \varepsilon, \varepsilon)$ ve benzeri dizilerin hepsinin büyüklüğü 0 olurdu ve $\operatorname{SEQ}(\mathcal{B})$ bir sınıf olmazdı.

::: theorem thm:smb-sequence (Dizi yapısı) {lean="none: needs `Nat.card` of the fibers of lists of an infinite class, long"}
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun. O zaman $\operatorname{SEQ}(\mathcal{B})$ bir sınıftır ve üreteç fonksiyonu şudur:
$$ \operatorname{SEQ}(\mathcal{B})(x) = \frac{1}{1 - B(x)} . $$ {#eq:smb-sequence}
:::

::: proof
$b_0 = 0$ olduğundan $\mathcal{B}$ sınıfının her nesnesinin büyüklüğü en az 1'dir ve büyüklüğü $n$ olan bir dizinin en çok $n$ terimi vardır. Yani büyüklüğü $n$ olan diziler, $k \le n$ için $\mathcal{B}^k$ çarpımlarının sonlu birleşiminde yer alır ve sayıları sonludur. @thm:smb-sum-product gereğince $k$ terimli dizilerin üreteç fonksiyonu $B(x)^k$'dir. $B(x)^k$ içinde $x^k$'nin altında terim bulunmadığından $\sum_{k \ge 0} B(x)^k$ toplamı bir formal kuvvet serisidir ve $x^n$'nin katsayısı $k \le n$ üzerinden alınan sonlu bir toplamdır. Bu seri, @thm:geometric-series-formal içindeki formal geometrik seride olduğu gibi, $1 - B(x)$'in tersidir, çünkü $(1 - B) \sum_{k=0}^{K} B^k = 1 - B^{K+1}$ ifadesi $x^{K+1}$'in altında 1 ile aynıdır.
:::

$m$ harfli bir alfabe üzerindeki kelimeler $\operatorname{SEQ}(\mathcal{Z} + \dots + \mathcal{Z})$ sınıfıdır, bu yüzden üreteç fonksiyonları $1/(1 - mx)$'tir ve $n$ uzunluğunda $m^n$ kelime vardır. @sec:tfm-automata kısmındaki düzenli diller harflerden toplamlar, çarpımlar ve dizi yapısıyla kurulur ve üreteç fonksiyonlarının rasyonel olmasının nedenlerinden biri budur.

## Bileşimler

::: definition def:smb-composition (Bileşim)
$n \ge 0$ bir tam sayı olsun. Pozitif tam sayılardan oluşan ve $c_1 + \dots + c_k = n$ koşulunu sağlayan bir $(c_1, \dots, c_k)$ dizisine $n$'nin bir bileşimi, genel adıyla bir **tam sayının bileşimi** (composition of an integer) denir. $c_i$ sayıları bileşimin parçalarıdır ve $k$ parça sayısıdır.
:::

::: lean def:smb-composition
:::

Bir [[integer-partition|bölüntü]], parçaların sırası unutulmuş bir bileşimdir. 3'ün bileşimleri $3$, $2 + 1$, $1 + 2$ ve $1 + 1 + 1$'dir, oysa 3'ün yalnızca üç bölüntüsü vardır. @fig:smb-compositions içindeki resim 4'ün bileşimlerini gösterir.

::: figure fig:smb-compositions {fig=d2-smb-compositions width=0.85}
4'ün 8 bileşimi, parçalara kesilmiş 4 birim kutudan oluşan bir çubuk olarak gösterilmiştir. Her parça bileşimin bir parçasıdır ve kendi rengi vardır. Bir bileşim, kutular arasındaki 3 boşluktan kesilecek olanların seçimidir, bu yüzden $2^3$ tanedir.
:::

::: proposition prop:smb-compositions (Bileşimleri saymak) {lean="none: this library has only the number of all compositions, not the generating function"}
$S$, pozitif tam sayılardan oluşan bir küme olsun ve $c_S(n)$, $n$'nin bütün parçaları $S$ içinde olan bileşimlerinin sayısı olsun. O zaman şu eşitlik geçerlidir:
$$ \sum_{n \ge 0} c_S(n) \, x^n = \frac{1}{1 - \sum_{s \in S} x^s} . $$ {#eq:smb-compositions}
$S$ bütün pozitif tam sayıların kümesi ise seri $(1 - x)/(1 - 2x)$'tir ve $n \ge 1$ için $2^{n-1}$ bileşim vardır. Bunların tam $\binom{n-1}{k-1}$ tanesi $k$ parçalıdır.
:::

::: proof
$\mathcal{I}_S$, $S$ içindeki tam sayıların sınıfı olsun ve $s$ sayısının büyüklüğü $s$ alınsın. Bu sınıfın üreteç fonksiyonu $\sum_{s \in S} x^s$'tir ve parçaları $S$ içinde olan bileşimler $\operatorname{SEQ}(\mathcal{I}_S)$ sınıfıdır. Yani @eq:smb-compositions eşitliği, @eq:smb-sequence eşitliğinin kendisidir. Bütün pozitif tam sayılar için $\sum_{s \ge 1} x^s = x/(1 - x)$ olur ve şu eşitlik geçerlidir:
$$ \frac{1}{1 - \frac{x}{1 - x}} = \frac{1 - x}{1 - 2x} = 1 + \sum_{n \ge 1} 2^{n-1} x^n . $$
$k$ parçalı bileşimler $\mathcal{I}^k$ sınıfıdır, serisi $x^k/(1 - x)^k$'dir ve bu serideki $x^n$'nin katsayısı @eq:gf-negative-powers gereğince $\binom{n-1}{k-1}$'dir.
:::

@fig:smb-compositions içindeki resim, aynı sayıları seri kullanmadan verir. $n$'nin bir bileşimi, bir çubuğun $n - 1$ boşluğu arasından yapılan kesimlerin bir kümesidir ve $k$ parçalı bir bileşim $k - 1$ kesimin bir kümesidir. Parçalar kısıtlandığında seri işe yarar.

- Parçalar $\{1, 2\}$ içinde: seri $1/(1 - x - x^2)$'dir ve sayı Fibonacci sayısı $F_{n+1}$'dir. Bunlar $1 \times n$ şeridin kare ve dominolarla döşemeleridir, aynı zamanda @prop:tfm-domino-2n içindeki $2 \times n$ şeridin domino döşemeleridir.
- Bütün parçalar tek sayı: $\sum_{s \text{ tek}} x^s = x/(1 - x^2)$ ve seri $(1 - x^2)/(1 - x - x^2)$'dir. Katsayıları $n \ge 1$ için $F_n$'dir ve bunu göstermeniz @exr:smb-odd-parts alıştırmasında istenir.
- Parçalar en az 2: seri $(1 - x)/(1 - x - x^2)$'dir ve sayı $n \ge 2$ için $F_{n-1}$'dir.

## Kısıtlı diziler

$\operatorname{SEQ}$ yapısının bazı çeşitleri terim sayısını sabitler. Tam olarak $k$ terimli dizilerin sınıfı $\operatorname{SEQ}_k(\mathcal{B}) = \mathcal{B}^k$'nin serisi $B(x)^k$'dir ve $\operatorname{SEQ}_{\ge k}(\mathcal{B})$ sınıfının serisi $B(x)^k/(1 - B(x))$'dir. Yani pozitif tam sayıların $\mathcal{I}$ sınıfı $\operatorname{SEQ}_{\ge 1}(\mathcal{Z})$'dir ve serisi $x/(1 - x)$'tir: bir tam sayı, birimlerden oluşan boş olmayan bir dizidir. Yapı iç içe kullanılabilir. Bir bileşim $\operatorname{SEQ}(\operatorname{SEQ}_{\ge 1}(\mathcal{Z}))$ sınıfıdır ve @prop:smb-compositions içindeki seri, $1/(1 - A)$ işleminin $A = x/(1 - x)$ üzerine uygulanmasıdır.

$\{0, 1\}$ üzerinde yan yana iki 1 içermeyen bir kelime, $0$ ve $10$ bloklarından oluşan bir dizidir ve sonuna isteğe bağlı bir $1$ gelir. Yani sınıf $\operatorname{SEQ}(\mathcal{Z} + \mathcal{Z}^2) \times (\mathcal{E} + \mathcal{Z})$'dir ve serisi $(1 + x)/(1 - x - x^2)$'dir. Bölüm 6 aynı seriyi bir transfer matrisiyle bulmuştu. Burada betimlemenin kendisi ispattır ve seçilecek durum yoktur.

::: check chk:smb-sequence
1. 6'nın kaç bileşiminin bütün parçaları $\{1, 3\}$ içindedir?
2. 7'nin kaç bileşimi tam olarak 3 parçalıdır?
3. $\{a, b\}$ üzerindeki kelimelerden, her $a$ öbeğinin uzunluğu çift olanları yapılarla tanımlayın ve serisini bulun.
:::
