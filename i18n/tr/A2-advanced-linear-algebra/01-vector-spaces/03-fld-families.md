---
title: Aileler, bağımsızlık ve tabanlar
source: content/A2-advanced-linear-algebra/01-vector-spaces/03-fld-families.md
source_hash: "698c4d2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'de taban sonlu bir listeydi. $F[x]$ uzayının sonlu bir tabanı yoktur: $n$ polinomun dereceleri bir $d$ sayısını aşmaz ve bunların bileşimleri $x^{d + 1}$'i vermez. Bu uzayın doğal tabanı $1, x, x^2, \dots$ sonsuz listesidir. Böyle tabanlardan söz etmek için listelerin yerine herhangi bir kümeyle indislenen aileleri kullanırız ve toplamları sonlu tutarız.

## Aileler ve sonlu bileşimler

Bir $(v_i)_{i \in I}$ vektör ailesi, bir $I$ indis kümesinden $V$'ye giden bir fonksiyondur. F1, Kısım 4.5 anlamında bir [[indexed-family>|indisli aile]]dir. $I$ kümesi, bir liste için $\{1, \dots, n\}$ gibi sonlu olabilir ya da $\mathbb{N}$ veya $\mathbb{R}$ gibi sonsuz olabilir. Bir aile bir vektörü tekrar edebilir: $v_1 = v_2$ olabilir ve göreceğimiz gibi bu önemlidir.

Bir uzayda limit kavramı olmadığı için sonsuz toplamlar yoktur. Bu yüzden bir ailenin bileşimi, vektörlerinin yalnızca sonlu sayıda tanesini kullanmalıdır. Bir $(c_i)_{i \in I}$ skaler ailesi, yalnızca sonlu sayıda $i$ için $c_i \neq 0$ ise [sonlu destek]{.idx}lidir. Böyle bir aile için
$$ \sum_{i \in I} c_i v_i $$
toplamı, $c_i \neq 0$ olan $i$'ler üzerinden alınan sonlu toplam anlamına gelir ve ailenin bir [doğrusal bileşim]{.idx}idir. Ailenin germesi, onun bütün doğrusal bileşimlerinin kümesidir. Bu küme, A1'deki ispatın her seferinde sonlu bir indis kümesiyle uygulanmasıyla, her $v_i$'yi içeren en küçük alt uzaydır.

::: definition def:fld-family-independent (Bağımsız aile)
$V$ içindeki bir $(v_i)_{i \in I}$ ailesi için, $\sum_{i \in I} c_i v_i = 0$ eşitliğini sağlayan sonlu destekli tek $(c_i)_{i \in I}$ ailesi sıfır aile, yani her $i$ için $c_i = 0$ ise bu aileye **bağımsız aile** (independent family) denir. Aksi hâlde aile bağımlıdır.
:::

::: lean def:fld-family-independent
:::

Demek ki bir aile, ancak ve ancak her sonlu parçası @def:linearly-independent anlamında bağımsız olduğunda bağımsızdır. $v_1 = v_2$ olan bir aile bağımlıdır, çünkü $1 \cdot v_1 + (-1) v_2 = 0$ olur. Oysa $\{v_1, v_2\}$ kümesinin yalnızca bir elemanı vardır. Ailelerle çalışmamızın nedeni budur: bir vektör listesi vektörlerini tekrarlarıyla birlikte sayar, bir aile de öyle. Bir $S$ vektör kümesi, kümenin kendisiyle indislenen $(v)_{v \in S}$ ailesi bağımsız olduğunda bağımsızdır.

::: definition def:fld-basis-family (Taban)
$V$'nin bir tabanı, germesi $V$ olan bağımsız bir $(v_i)_{i \in I}$ ailesidir.
:::

::: lean def:fld-basis-family
:::

Sonlu bir $I$ için bu, A1'deki @def:basis tanımıdır. Orada olduğu gibi, her $v$ vektörü bir tabanın bileşimi olarak tek bir biçimde yazılır: $\sum c_i v_i = \sum d_i v_i$ ise $\sum (c_i - d_i) v_i$ sonlu bileşimi sıfırdır, dolayısıyla her $i$ için $c_i = d_i$ olur. $(c_i)$ ailesi $v$'nin koordinatlar ailesidir ve sonlu desteği vardır.

## Polinomların tabanı ve sınırları

$(x^k)_{k \in \mathbb{N}}$ tek terimlileri $F[x]$'in bir tabanını oluşturur. Uzayı gererler, çünkü her polinom $a_0 + a_1x + \dots + a_nx^n$ biçiminde sonlu bir bileşimdir. Bağımsızdırlar, çünkü sonlu destekli bir bileşim bir polinomdur ve yalnızca bütün katsayıları sıfır olduğunda sıfır polinomudur. @fig:fld-polynomial-basis içindeki (a) resmi bir polinomun koordinatlarını çiziyor: yalnızca sonlu sayıda çubuk sıfırdan farklıdır.

::: figure fig:fld-polynomial-basis {fig=a2-fld-polynomial-basis width=0.95}
Sonlu destek. (a) $3 - x + 2x^4$ polinomunun $1, x, x^2, \dots$ tabanındaki koordinatları $3, -1, 0, 0, 2, 0, \dots$'dır; bunların yalnızca üçü sıfırdan farklıdır. (b) $(1, 1, 1, \dots)$ dizisi her yerde 1 değerini alır. Bu dizi, yalnızca $k$ yerinde tek bir 1 bulunan $e_k$ dizilerinin sonlu bir bileşimi değildir.
:::

$F^{\mathbb{N}}$ dizileri $F[x]$'e çok benzer görünür ama bu benzetme bozulur. $e_k$, $k$ yerinde $1$, başka yerlerde 0 olan dizi olsun. $(e_k)_{k \in \mathbb{N}}$ ailesi bağımsızdır. $e_k$'lerin sonlu bir bileşimi belli bir yerden sonra sıfırdır. Bu yüzden @fig:fld-polynomial-basis içindeki (b) resminde görülen $(1, 1, 1, \dots)$ dizisi germenin içinde değildir ve $e_k$'ler $F^{\mathbb{N}}$'in tabanı değildir. Hatta $F^{\mathbb{N}}$'in sayılabilir bir tabanı hiç yoktur. Sayılabilir bir cisim için bunu F1'deki saymayla şimdi ispatlayabiliriz.

::: proposition prop:fld-sequences-no-countable-basis (Dizilerin sayılabilir tabanı yoktur)
$F$, $\mathbb{Q}$ ya da $\mathbb{F}_p$ gibi sayılabilir bir cisim olsun. O zaman $F^{\mathbb{N}}$ uzayının sonlu ya da sayılabilir bir tabanı yoktur.
:::

::: proof
$(v_k)_{k \in \mathbb{N}}$ ailesinin $F^{\mathbb{N}}$'i gerdiğini varsayalım; sonlu bir aile, yalnızca sonlu sayıda $v_k$'nin sıfırdan farklı olduğu durumdur. Her $n$ için $c_0v_0 + \dots + c_nv_n$ bileşimleri, @prop:card-product-countable gereğince sayılabilir bir küme olan $F^{n + 1}$'in görüntüsüdür. Germe, $n$ üzerinden bu sayılabilir kümelerin birleşimidir, dolayısıyla yine @prop:card-countable-union gereğince sayılabilirdir. Ama $F^{\mathbb{N}}$ sayılamazdır: 0 ve 1'lerden oluşan diziler Cantor'un köşegen yöntemiyle (@thm:cantor-diagonal) sayılamazdır ve bunlar $F^{\mathbb{N}}$'in içindedir. Demek ki $v_k$'ler germez.
:::

::: lean prop:fld-sequences-no-countable-basis
:::

Sonuç her cisim üzerinde geçerlidir. Erdős ve Kaplansky'ye ait genel ispat, $F^{\mathbb{N}}$'in boyutunun $F^{\mathbb{N}}$'in kendi kardinalitesi olduğunu gösterir. Bölüm 3 bu uzayla $F[x]$'in duali olarak yeniden karşılaşır ve $F[x]$ ile $F^{\mathbb{N}}$ arasındaki fark, bir uzayla duali arasındaki farktır.

## Koordinatlar

Bir $(v_i)_{i \in I}$ tabanı her vektöre koordinatlar ailesini verir. $F^{(I)}$, sonlu destekli $(c_i)_{i \in I}$ ailelerinin kümesi olsun. Bu küme $F^I$'nın bir alt uzayıdır. $(c_i)$'yi $\sum c_i v_i$'ye götüren dönüşüm, $F^{(I)}$'dan $V$'ye doğrusaldır. Aile gerdiği için örten, bağımsız olduğu için birebirdir. Dolayısıyla bir izomorfizmadır (@def:isomorphism) ve $I$ ile indislenen tabanı olan her uzay, $F^{(I)}$'ın bir kopyasıdır. $I = \{1, \dots, n\}$ için $F^{(I)}$, $F^n$'dir ve bu, A1'deki koordinat dönüşümüdür.

::: example ex:fld-polynomials-as-sequences (Sonlu destekli diziler olarak polinomlar)
$I = \mathbb{N}$ için $F^{(\mathbb{N})}$ uzayı, belli bir yerden sonra sıfır olan dizilerin kümesidir. $(x^k)$ tabanının koordinat dönüşümü $a_0 + a_1x + \dots + a_nx^n$ polinomunu $(a_0, a_1, \dots, a_n, 0, 0, \dots)$ dizisine götürür. Demek ki $F[x]$, $F^{\mathbb{N}}$'in has alt uzayı olan $F^{(\mathbb{N})}$'dir.
:::

::: check chk:fld-families
1. $\mathbb{R}^2$ içinde $(v_1, v_2, v_3) = ((1, 0), (0, 1), (1, 0))$ ailesi bağımsız mıdır? $\{v_1, v_2, v_3\}$ kümesi bağımsız mıdır?
2. $1$, $1 + x$, $1 + x + x^2$, $\dots$, $1 + x + \dots + x^k$, $\dots$ polinomlarının $F[x]$'in bir tabanını oluşturduğunu gösterin.
3. $(1, 0, 1, 0, 1, 0, \dots)$ dizisi $e_k$'lerin germesinin içinde midir?
:::
