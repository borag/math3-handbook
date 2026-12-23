---
title: Seyrek matrisler ve dolgu
source: content/C1-numerical-analysis/07-direct-methods/06-dls-sparse.md
source_hash: "9eb43050"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Isı denklemi bir kare üzerinde $1000 \times 1000$ noktalı bir ızgarada ayrıklaştırıldığında $n = 10^{6}$ bilinmeyenli bir doğrusal denklem sistemi verir. Her denklem bir noktayı dört komşusuna bağlar, bu yüzden matrisin $10^{12}$ elemanından yaklaşık $5 \cdot 10^{6}$ tanesi sıfırdan farklıdır. Yoğun bir dizi olarak saklansaydı 8 terabayt yer tutardı ve yoğun LU yaklaşık $7 \cdot 10^{17}$ flop isterdi. Yalnızca sıfırdan farklı elemanlarıyla saklandığında 100 megabayttan az yer tutar. Bu kısmın sorusu, bu avantajın yok etmeden sonra ne kadarının kaldığıdır.

## Seyrek matrisi saklamak

Sıfır elemanları o kadar çok olan bir matrise ki yalnızca sıfırdan farklı elemanlarını saklamak ve kullanmak kazanç sağlar, **seyrek matris** (sparse matrix) denir. Sabit bir eşik yoktur; uygulamada sıfırdan farklı eleman sayısı $O(n)$ olur, yani satır başına birkaç tane. En yaygın biçim sıkıştırılmış seyrek satır biçimidir (CSR). Üç dizi kullanır. `Val` sıfırdan farklı değerleri satır satır tutar, `Col` her değerin sütununu tutar. `RowPtr[i]`, $i$ satırının `Val` içinde başladığı yerdir ve `RowPtr[n]` sıfırdan farklı eleman sayısıdır. Go tipi `CSR` bir matrisi bu biçimde saklar ve vektörle çarpım her sıfırdan farklı elemanı bir kez ziyaret eder:

```go file=examples/C1/linsys/linsys.go region=csr
y := make([]float64, m.N)
for i := 0; i < m.N; i++ {
    s := 0.0
    for k := m.RowPtr[i]; k < m.RowPtr[i+1]; k++ {
        s += m.Val[k] * x[m.Col[k]]
    }
    y[i] = s
}
return y
```

Örnek: $\begin{pmatrix} 4 & 0 & -1 \\ 0 & 3 & 0 \\ -1 & 2 & 5 \end{pmatrix}$ matrisinde Go gibi 0'dan saymak üzere `Val` $= (4, -1, 3, -1, 2, 5)$, `Col` $= (0, 2, 1, 0, 1, 2)$ ve `RowPtr` $= (0, 2, 3, 6)$ olur. Çarpım $2 \cdot 9$ yerine $2 \cdot 6$ flop tutar.

$Ax$ çarpımı $2 \operatorname{nnz}(A)$ flop tutar; burada $\operatorname{nnz}(A)$ sıfırdan farklı eleman sayısıdır. Bölüm 8'deki yinelemeli yöntemlerin $A$'dan istediği tek şey budur. Doğrudan yöntemler daha fazlasını ister, çünkü yok etme yeni sıfırdan farklı elemanlar üretir.

## Dolgu

::: definition def:dls-fill-in (Dolgu)
$A = LU$ ayrışımı yok etmeyle hesaplansın. $a_{ij} = 0$ iken $l_{ij} \ne 0$ ya da $u_{ij} \ne 0$ olan bir $(i, j)$ elemanı bir **dolgu** (fill-in) elemanıdır. Ayrışımın dolgusu bu elemanların kümesidir.
:::

::: lean def:dls-fill-in
:::

Dolgu, bilinmeyenlerin sırasına güçlü biçimde bağlıdır. @fig:dls-arrow uç durumu gösterir.

::: figure fig:dls-arrow {fig=c1-dls-arrow width=0.8}
Köşegeninde ve bir tam satır ile sütunda sıfırdan farklı elemanları olan 8 mertebeli ok matrisi, iki sırayla. (a)'da yoğun satır ve sütun başta gelir: yok etmenin ilk adımı kalan bloğun her elemanını sıfırdan farklı yapar ve $L + U$ içinde matrisin bütün sıfırları olan 42 dolgu elemanı (vurgulu) vardır. (b)'de aynı bilinmeyenler ters sırayla numaralanır: yoğun satır ve sütun sonda gelir ve hiç dolgu yoktur.
:::

Örnek: @fig:dls-arrow (a) içinde 1. adım, dolu ilk satırın katlarını diğer bütün satırlardan çıkarır, bu yüzden bütün sıfırlar bir anda kaybolur. (b)'de ilk yedi adımın her birinde pivotun altında son satırda tek bir sıfırdan farklı eleman vardır. Adım, iki sıfırdan farklı elemanlı bir satırın bir katını çıkarır ve bu yalnızca son satırın son elemanını değiştirir.

Karşı örnek: pivotlamasız bir bant matrisin dolgusu yalnızca bandın içindedir (@prop:dls-band-lu) ve bir üç köşegenli matriste hiç dolgu yoktur.

## Yok etmenin çizgesi

Pozitif tanımlı bir matris gibi, sıfırdan farklı elemanlarının deseni simetrik olan bir matris için dolgu en iyi bir çizge üzerinde görülür. $G(A)$ çizgesinin köşeleri $1, \dots, n$'dir ve $i \ne j$ ve $a_{ij} \ne 0$ olduğunda $\{i, j\}$ ayrıtı vardır.

::: proposition prop:dls-graph-elimination (Çizge üzerinde yok etme) {lean="none: the statement uses the assumption that no numbers cancel exactly, which is not a property of the matrix alone"}
$A$'nın deseni simetrik olsun ve önce $k$ bilinmeyeni yok edilsin. Sayılar tam olarak sadeleşmedikçe, kalan bloğun çizgesi $G(A)$'dan $k$ köşesi silinip $k$'nin herhangi iki komşusu bir ayrıtla birleştirilerek elde edilir. Yeni ayrıtlar adımın dolgusudur.
:::

::: proof
Yeni elemanlar $i, j \ne k$ için $a'_{ij} = a_{ij} - a_{ik} a_{kj} / a_{kk}$ ile verilir. $a_{ij} \ne 0$ ise iki terim tam olarak sadeleşmedikçe eleman sıfırdan farklı kalır. $a_{ij} = 0$ ise eleman ancak ve ancak $a_{ik} \ne 0$ ve $a_{kj} \ne 0$ ise, yani $i$ ve $j$ ikisi de $k$'nin komşusu ise sıfırdan farklı olur.
:::

@fig:dls-graph-elimination bir adımı gösterir. Her adım, yok edilen köşenin komşularını bir klike, yani ikişer ikişer birleşmiş köşeler kümesine dönüştürür. Bu yüzden az komşusu olan bir köşe az dolgu üretir. Her adımda mevcut çizgede en az komşusu olan bir köşeyi yok eden sıralamaya [en küçük derece]{.idx} sıralaması denir. Bu açgözlü bir kuraldır, genel olarak en az dolguyu vermez ve en az dolgulu sıralamayı bulmak zor bir kombinatoryal problemdir. Ama uygulamada iyi çalışır ve rafine edilmiş sürümleri seyrek doğrudan çözücülerin varsayılanıdır [@golubvanloan2013, Kısım 11.1].

::: figure fig:dls-graph-elimination {fig=c1-dls-graph-elimination width=0.8}
(a) 6 mertebeli simetrik bir matrisin çizgesi: fazladan $\{1, 4\}$ ayrıtı olan bir altıgen. (b) 1 köşesi (içi boş) yok edildikten sonra komşuları 2, 4 ve 6 birbirine bağlanır. Üç vurgulu ayrıt $\{2, 4\}$, $\{2, 6\}$ ve $\{4, 6\}$ adımın dolgusudur.
:::

Örnek: @fig:dls-arrow (a) içinde ilk köşenin 7 komşusu vardır, diğerlerinin 1. En küçük derece sıralaması önce diğerlerini yok eder, bu da (b) sırasıdır.

@fig:dls-laplacian-fill bir ızgaranın doğal sırasını en küçük derece sıralamasıyla karşılaştırır. Satır satır numaralanan doğal sırada matris, $m \times m$ ızgara için $p = q = m$ olan bir bant matristir ve bant tamamen dolar: çarpanın yaklaşık $n m = n^{3/2}$ elemanı vardır. En küçük derece sıralaması $m = 12$ için bile yaklaşık $\%40$ daha az eleman verir ve kazanç $m$ ile artar.

::: figure fig:dls-laplacian-fill {fig=c1-dls-laplacian-fill width=0.9}
$12 \times 12$ ızgaradaki beş noktalı Laplasyenin Cholesky çarpanı $L$'nin sıfırdan farklı eleman deseni; $n = 144$ ve alt üçgeninde 408 sıfırdan farklı eleman vardır. Siyah noktalar $A$'nın elemanları, vurgulu noktalar dolgudur. (a) Doğal sırada genişliği 12 olan bant tamamen dolar: 1739 eleman. (b) En küçük derece sıralamasında: çoğu son satırlarda olmak üzere 1026 eleman.
:::

::: pitfall pit:dls-sparse-inverse
Seyrek bir matrisin tersi genel olarak yoğundur: çizgesi bağlantılı olan beş noktalı Laplasyen için $A^{-1}$'in her elemanı sıfırdan farklıdır. Seyrek bir matrisin $A^{-1}$'ini hesaplamak bütün kazancı yok eder. Seyrek çarpanları saklayın ve çözün.
:::

::: check chk:dls-sparse
1. $3 \times 3$ birim matrisin CSR dizilerini yazın.
2. @fig:dls-graph-elimination (a) çizgesinde önce 2 köşesini yok edin. Hangi dolgu ayrıtları ortaya çıkar?
3. En küçük derece sıralaması neden bir ağacın yapraklarını önce yok eder ve bir ağaçta ne kadar dolgu üretir?
:::
