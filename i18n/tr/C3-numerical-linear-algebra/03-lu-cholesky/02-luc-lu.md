---
title: LU'nun düzenlenmesi
source: content/C3-numerical-linear-algebra/03-lu-cholesky/02-luc-lu.md
source_hash: "b88604a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, LU ayrışımını tanımladı (@def:lu-factorization), satır değişimi olmadan yok etmenin onu ürettiğini ispatladı (@thm:lu) ve onu @alg:lu olarak yazdı. $n \times n$ bir matris üzerinde yok etme yaklaşık $\frac{2}{3} n^{3}$ flop tutar (@prop:elimination-count). Bu kısım aritmetiği korur ve onun yapılma sırasını değiştirir. Sıra sonucu değiştirmez, birleşik çarpma-toplama kullanılmadığında kayan noktada bile değiştirmez, ama hızı değiştirir.

## Dış çarpım biçimi

$a_{11} \ne 0$ olmak üzere $A$'nın ilk satırını ve ilk sütununu ayırın:
$$ A = \begin{pmatrix} a_{11} & w^{\mathsf T} \\ v & A_{22} \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ v / a_{11} & I \end{pmatrix} \begin{pmatrix} a_{11} & w^{\mathsf T} \\ 0 & A_{22} - v w^{\mathsf T} / a_{11} \end{pmatrix} . $$ {#eq:luc-outer}
Çarpımı açmak $(2, 2)$ bloğunu doğrular. $L$'nin ilk sütunu $(1, v/a_{11})$, $U$'nun ilk satırı $(a_{11}, w^{\mathsf T})$ olur. Ayrışımın geri kalanı, $n - 1$ mertebesindeki $A_{22} - v w^{\mathsf T}/a_{11}$ matrisinin ayrışımıdır. Bu matris $a_{11}$'in Schur tümleyenidir ve @sec:luc-schur kısmının konusudur. Her adım, etkin bloktan rankı bir olan bir matrisi, yani bir dış çarpımı çıkarır.

`lu` paketinin `Factor` fonksiyonu bu adımı her pivotlama stratejisi için çalıştırır ve büyüme çarpanı için en büyük elemanı tutar.

## Döngülerin üç sırası

$i \le j$ için $u_{ij}$ elemanı $a_{ij} - \sum_{k < i} l_{ik} u_{kj}$, $i > j$ için $l_{ij}$ elemanı $(a_{ij} - \sum_{k < j} l_{ik} u_{kj})/u_{jj}$ değerindedir. Yok etme, $i$, $j$ ve $k$ üzerinde üçlü bir döngüdür ve her $l_{ik}$ ile $u_{kj}$'yi kullanmadan önce hesaplayan herhangi bir sırada çalışabilir. Üç sıranın adı vardır.

- $kij$ sırası yukarıdaki dış çarpım biçimidir. Sağa bakandır: $k$ adımında $k$ sütununun sağındaki bütün bloğu günceller.
- $jki$ sırası sola bakandır. $L$ ve $U$'nun $j$ sütununu solundaki sütunlardan hesaplar ve $j$'nin sağındaki hiçbir sütuna dokunmaz. Sütunlara göre saklanan bir matrise uygundur.
- $ijk$ sırası her elemanı tek bir iç çarpım olarak hesaplar. Doolittle ve Crout biçimidir ve iç çarpımlar için hızlı bir biriktiricisi olan bir bilgisayara uygundur.

Üç sıranın hepsinde her eleman $- l_{ik} u_{kj}$ çıkarmalarını $k = 1, 2, \dots$ sırasıyla, birer birer alır. Bu yüzden birleşik çarpma-toplama olmadan üç sıra aynı sayılar üzerinde aynı kayan nokta işlemlerini yapar ve aynı çarpanları bit bit aynı verir. Verileri taşıma biçimleri farklıdır ve kısmın geri kalanının konusu budur.

## Bloklar

Modern bir işlemci aritmetiği, veriyi ana belleğinden taşımaktan çok daha hızlı yapar ve yakın tarihli verileri önbelleklerde, yani çekirdeğin yakınındaki küçük hızlı belleklerde tutar. Bir algoritma, önbelleğe getirdiği her sayı için çok flop yaptığında hızlıdır.

::: definition def:luc-blocked (Bloklu algoritma) {lean="none: a definition of a way to arrange the computation for the memory, with no mathematical content to state"}
**Bloklu algoritma** (blocked algorithm), her seferinde $b$ satırlık ya da sütunluk bloklar üzerinde çalışır. Burada $1 < b \ll n$ olup flop'larının çoğu blokların matris çarpımlarıdır. $b$ sayısı blok boyutudur.
:::

Sağa bakan bloklu LU, $A$'yı $b$ genişliğinde bir blok sütuna ve geri kalana ayırır:
$$ A = \begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix} = \begin{pmatrix} L_{11} & 0 \\ L_{21} & I \end{pmatrix} \begin{pmatrix} U_{11} & U_{12} \\ 0 & A_{22} - L_{21} U_{12} \end{pmatrix} , $$ {#eq:luc-blocked}
burada $A_{11}$ matrisi $b \times b$ boyutundadır. Algoritmanın üç parçası vardır.

1. $\begin{pmatrix} A_{11} \\ A_{21} \end{pmatrix} = \begin{pmatrix} L_{11} \\ L_{21} \end{pmatrix} U_{11}$ panelini bloksuz döngülerle, panel içinde kısmi pivotlama ile ayrıştırın. Satır değişimlerini bütün satırlara uygulayın.
2. $L_{11} U_{12} = A_{12}$ denklemini $U_{12}$ blok satırı için, $b$ satır ve $n - b$ sağ tarafla ileri yerine koyma ile çözün.
3. Arka bloğu, $A_{22} \leftarrow A_{22} - L_{21} U_{12}$, tek bir matris çarpımı ile güncelleyin ve aynı biçimde ayrıştırın.

@fig:luc-blocked bir adımı gösteriyor ve `Blocked` fonksiyonu üç parçayı çalıştırır.

::: figure fig:luc-blocked {fig=c3-luc-blocked width=0.9}
$b$ blok boyutlu sağa bakan bloklu LU'nun bir adımı. Panel (vurgulu) bloksuz döngülerle ayrıştırılır. $U_{12}$ blok satırı (açık renk), $L_{11}$ ile bir üçgen çözümden gelir. $A_{22}$ arka bloğu (gri), iç boyutu $b$ olan bir matris çarpımı olan $-L_{21} U_{12}$ güncellemesini alır. İlk blok satır ve blok sütun (beyaz) artık değişmez.
:::

Bloklu biçim, hangi çıkarmaların yapıldığını ya da bir elemana hangi sırayla ulaştıklarını değil, her çıkarmanın ne zaman yapıldığını değiştirir. `TestBlocked` testi, 200 mertebesinde rastgele bir matrisi $b = 1, 8, 32, 64$ ve $200$ ile ayrıştırır ve çarpanlar `Factor`'ınkilerle son bite kadar uyuşur (@exr:luc-blocked-order).

## BLAS

::: definition def:luc-blas (BLAS) {lean="none: a definition of a software interface, with no mathematical content to state"}
**BLAS** (Basic Linear Algebra Subprograms, Temel Doğrusal Cebir Altprogramları), vektörler ve matrisler üzerinde üç düzeyde standart bir işlemler kümesidir. 1. düzey, $y \leftarrow \alpha x + y$ ve $x^{\mathsf T} y$ gibi vektör işlemlerini içerir. 2. düzey, $y \leftarrow A x + y$, $A \leftarrow A + x y^{\mathsf T}$ güncellemesi ve üçgen bir $T$ ile $T x = b$ çözümü gibi bir matrisin vektörlerle işlemlerini içerir. 3. düzey, $C \leftarrow A B + C$ ve $T X = B$ çözümü gibi matrislerin matrislerle işlemlerini içerir.
:::

Bloksuz dış çarpım biçimi flop'larını 2. düzeyde, rankı bir olan güncellemede harcar. Bloklu LU onları 3. düzeyde harcar. Sonraki önerme farkı ölçer.

::: proposition prop:luc-blas-ratio (Taşınan sayı başına flop)
Uzunluğu $n$ olan vektörler ve mertebesi $n$ olan matrisler için, bir işlemin birer kez okuduğu ya da yazdığı sayıları sayın. O zaman $y \leftarrow \alpha x + y$, $3n$ sayı üzerinde $2n$ flop yapar, $y \leftarrow A x + y$, $n^{2} + 3n$ sayı üzerinde $2n^{2}$ flop yapar ve $C \leftarrow A B + C$, $4n^{2}$ sayı üzerinde $2n^{3}$ flop yapar. Yani flop'ların taşınan sayılara oranları $\frac{2}{3}$, 2'den küçük bir sayı ve $\frac{n}{2}$'dir.
:::

::: proof
$\alpha x + y$ güncellemesi her eleman için bir çarpma ve bir toplama yapar, $x$ ve $y$'yi okur ve $y$'yi yazar. $A x + y$ çarpımı $A$'nın her elemanı için bir çarpma ve bir toplama yapar. $A$, $x$ ve $y$'yi okur ve $y$'yi yazar; bunlar $n^{2} + 3n$ sayıdır ve $2n^{2}/(n^{2} + 3n) < 2$'dir. $A B + C$ çarpımı $C$'nin $n^{2}$ elemanının her biri için $n$ çarpma ve $n$ toplama yapar. $A$, $B$ ve $C$'yi okur ve $C$'yi yazar.
:::

::: lean prop:luc-blas-ratio
:::

Oranı $n$ ile büyüyen tek düzey 3. düzeydir. $A$, $B$ ve $C$ bir önbelleğe birlikte sığan $b$ mertebesinde bloklarsa, çarpım bellekten getirilen sayı başına $b/2$ flop yapar. $b$ onlar ya da yüzler mertebesindeyken işlemci tepe hızına yakın çalışır.

Bloklu LU'nun ne kadarı 3. düzeydir? Paneller ve köşegen blokların üçgen çözümleri, bütün ayrışım boyunca her biri yaklaşık $\frac{1}{2} n^{2} b$ flop yapar ve panel 2. düzeydir. Geri kalan, yani $\frac{2}{3} n^{3}$ flop'un $O(n^{2} b)$ dışındaki hepsi, arka blokların güncellemesidir. Böylece 3. düzeyin dışında kalan oran yaklaşık $3b/(4n)$'dir ve $n = 1000$ ve $b = 64$ için $\%5$'in altındadır (@exr:luc-blocked-cost). 3. düzey BLAS, bu amaçla 1990'da tanımlandı [@dongarra1990] ve LAPACK, LU, Cholesky ve QR ayrışımlarını bunların üzerine kurar.

::: check chk:luc-lu
1. Satırları $(2, 1, 1)$, $(4, 3, 3)$ ve $(8, 7, 9)$ olan matris üzerinde @eq:luc-outer dış çarpım biçiminin bir adımını yapın. 2 mertebesindeki etkin blok nedir?
2. $n \times n$ bir matris için $A \leftarrow A - x y^{\mathsf T}$ güncellemesinin flop sayısını ve taşıdığı sayıları sayın. BLAS'ın hangi düzeyidir?
3. Mertebesi $n$ olan üçgen bir $T$ ve $n \times n$ boyutunda bir $B$ ile $T X = B$ çözümü $n^{3}$ flop tutar. Hangi düzeydir ve flop'ların taşınan sayılara oranı nedir?
:::
