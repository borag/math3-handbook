---
title: Etiketsiz ağaçlar
source: content/D2-combinatorics/07-symbolic-method/06-smb-trees.md
source_hash: "7d727a5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, $[n]$ köşe kümesi üzerindeki ağaçları Cayley formülü $n^{n-2}$ ile saydı (@thm:cayley-formula). Orada köşelerin adı vardır ve aynı biçime sahip ama adları farklı iki ağaç iki kez sayılır. Bu kısım biçimleri sayar. Bir köşenin çocuklarının sırası yoktur, bu yüzden bir ağaç, bir kök ile ağaçlardan oluşan bir çoklu kümeden oluşur ve sayıyı @sec:smb-multiset içindeki çoklu küme yapısı verir.

## İzomorfizma farkıyla köklü ağaçlar

İki köklü ağaç, köşe kümeleri arasında kökü köke ve ayrıtları ayrıtlara götüren bir eşleme varsa izomorftur. İzomorf köklü ağaçlardan oluşan bir sınıfa, ya da köşelerinde ad olmadan çizilmiş bir köklü ağaca, **etiketsiz köklü ağaç** (unlabelled rooted tree) denir. Büyüklük, köşe sayısıdır. @fig:smb-rooted-trees içindeki resim, 5 köşeli dokuz etiketsiz köklü ağacı gösterir.

::: figure fig:smb-rooted-trees {fig=d2-smb-rooted-trees width=1.0}
5 köşeli 9 etiketsiz köklü ağaç. Kök üstte yer alır. Kökü silince 4 köşeli bir orman kalır, yani daha küçük ağaçlardan oluşan bir çoklu küme. Kökün alt ağaçları, köşe sayılarına göre 1'den 4'e kadar renklendirilmiştir.
:::

$\mathcal{H}$, etiketsiz köklü ağaçların sınıfı olsun ve bu sınıfta büyüklüğü $n$ olan $h_n$ ağaç bulunsun. Bir ağacın kökünü silin. Kökün çocuklarının alt ağaçları köklü ağaçlardır ve bunların türleri bir çoklu küme oluşturur. İki köklü ağaç, ancak ve ancak bu çoklu kümeler eşitse izomorftur. Gerçekten, bir izomorfizma bir kökün çocuklarını öbür kökün çocuklarına, her alt ağacı da izomorf bir alt ağaca götürür. Tersine, alt ağaçların eşleştirilmiş izomorfizmaları ağaçların bir izomorfizmasını verir. Böylece şu izomorfizma geçerlidir:
$$ \mathcal{H} \cong \mathcal{Z} \times \operatorname{MSET}(\mathcal{H}) . $$ {#eq:smb-rooted-class}

::: theorem thm:smb-rooted-trees (Köklü ağaçlar) {lean="none: needs unlabelled rooted trees as multisets, and `exp`"}
Etiketsiz köklü ağaçların $H(x) = \sum_n h_n x^n$ serisi şunu sağlar:
$$ H(x) = x \prod_{n \ge 1} \frac{1}{(1 - x^n)^{h_n}} = x \exp \Bigl( \sum_{k \ge 1} \frac{H(x^k)}{k} \Bigr) . $$ {#eq:smb-rooted-trees}
Dolayısıyla $h_1 = 1$ olur ve $c_k = \sum_{d \mid k} d \, h_d$ ile şu eşitlik geçerlidir:
$$ n \, h_{n+1} = \sum_{k=1}^{n} c_k \, h_{n-k+1} \qquad (n \ge 1) . $$ {#eq:smb-rooted-recurrence}
:::

::: proof
Denklem, @eq:smb-rooted-class ifadesinden @thm:smb-sum-product ve @thm:smb-multiset gereğince çıkar. $h_0 = 0$ olduğu için $\mathcal{H}$ sınıfı, çoklu küme yapısında $\mathcal{B}$ yerine kullanılabilir. Çarpımda $x^n$'nin katsayısı yalnızca $h_1, \dots, h_n$ değerlerine bağlıdır. Bu yüzden $x$ çarpanı, denklemin $h_{n+1}$ değerini öncekilerden hesaplamasını sağlar. O zaman $h_{n+1}$, $\operatorname{MSET}(\mathcal{H})$ içinde $x^n$'nin katsayısıdır ve @alg:smb-polya-exp algoritmasının 6. satırı @eq:smb-rooted-recurrence ifadesini verir.
:::

$h_1 = 1$ değerinden indirgeme bağıntısı $c_1 = 1$ ve $h_2 = 1$ verir. Sonra $c_2 = 1 + 2 = 3$ ve $2 h_3 = c_1 h_2 + c_2 h_1 = 4$ olduğundan $h_3 = 2$ bulunur. Sonra $c_3 = 1 + 3 \cdot 2 = 7$ ve $3 h_4 = 1 \cdot 2 + 3 \cdot 1 + 7 \cdot 1 = 12$ olduğundan $h_4 = 4$ olur. Değerler şöyle sürer:
$$ 1, 1, 2, 4, 9, 20, 48, 115, 286, 719, 1842, 4766, \dots $$
ve $h_5 = 9$, @fig:smb-rooted-trees içindeki sayıdır. Cayley, @eq:smb-rooted-trees içindeki çarpımı 1857'de buldu ve ilk değerleri elle hesapladı [@cayley1857].

::: algorithm alg:smb-rooted-trees (Etiketsiz köklü ağaçlar)
1. girdi: bir $N \ge 1$ tam sayısı
2. $h_1 \gets 1$
3. $m = 1, \dots, N - 1$ için:
4. | $c_m \gets \sum_{d \mid m} d \, h_d$
5. | $h_{m+1} \gets \frac{1}{m} \sum_{k=1}^{m} c_k \, h_{m+1-k}$
6. $h_1, \dots, h_N$ sayılarını döndürün
:::

$c_m$ değeri $h_m$ değerini ister ve onu bir önceki adımın 5. satırı hesaplamıştır. Algoritma, tam sayılar üzerinde yaklaşık $N^2$ işlem kullanır. `examples/D2/symbolic` içinde şöyle yazılır:

```go file=examples/D2/symbolic/symbolic.go region=rooted
h, c := zeros(n), zeros(n)
t := new(big.Int)
if n > 1 {
    h[1].SetInt64(1)
}
for m := 1; m+1 < n; m++ {
    for d := 1; d <= m; d++ { // c_m is the sum of d h_d over d | m
        if m%d == 0 {
            c[m].Add(c[m], t.Mul(big.NewInt(int64(d)), h[d]))
        }
    }
    for k := 1; k <= m; k++ { // m h_{m+1} = c_1 h_m + ... + c_m h_1
        h[m+1].Add(h[m+1], t.Mul(c[k], h[m+1-k]))
    }
    h[m+1].Quo(h[m+1], big.NewInt(int64(m)))
}
return h
```

Testi, $n \le 11$ için $h_n$ değerlerini, tüm ağaçları sıralı alt ağaçların iç içe listeleri olarak kuran bir aramayla karşılaştırır. Ayrıca $h_{30} = 354\,426\,847\,597$ değerini, OEIS içindeki Cayley sayıları tablosuyla, yani A000081 dizisiyle kontrol eder. Sayılar, Pólya'nın bir teoremine göre [@polya1937], $n$'nin bir kuvvetiyle çarpılmış $2.9558^n$ gibi büyür ve bu teorem Bölüm 11'de ifade edilir.

## Serbest ağaçlar

Kökü olmayan bir ağaca serbest ağaç denir. Etiketsiz sürümü izomorf ağaçlardan oluşan bir sınıftır ve $n$ köşeli bir ağaç, her köşesi bir kez kök alınarak en çok $n$ köklü ağaç verir; ağacın simetrileri varsa daha az verir. Otter kesin bağıntıyı 1948'de buldu [@otter1948].

::: theorem thm:smb-otter (Otter formülü) {lean="none: dissimilarity theorem, long"}
Etiketsiz [serbest ağaç]{.idx}ların $F(x) = \sum_{n \ge 1} f_n x^n$ serisi şunu sağlar:
$$ F(x) = H(x) - \frac{1}{2} \bigl( H(x)^2 - H(x^2) \bigr) . $$ {#eq:smb-otter}
:::

Formülü ispatsız veriyoruz. Fikri, her ağacın köşelerini ve ayrıtlarını ağacın simetrileri farkıyla saymaktır. İlk terim, işaretli bir köşesi olan ağaçları sayar. Bir ayrıt ağacı sırasız bir köklü ağaç çiftine böler. $\frac12 (H(x)^2 - H(x^2))$ ise işaretli bir ayrıtı olan ve iki yanı farklı köklü ağaçlar olan ağaçları sayar. Otter, ağacın merkezini kullanarak her ağaç için köşe türlerinin bu ayrıt türlerinden tam 1 fazla olduğunu ispatladı. İlk değerler şunlardır:
$$ f_n = 1, 1, 1, 2, 3, 6, 11, 23, 47, 106, 235 \qquad (n = 1, \dots, 11) . $$
$n = 4$ için iki ağaç vardır, yol ve yıldız, ve $h_4 - \frac12 (h_1 h_3 + h_2 h_2 + h_3 h_1 - h_2) = 4 - \frac12 (2 + 1 + 2 - 1) = 2$ olur.

## Kimyada ağaçlar

Bir [alkan]{.idx} $\mathrm{C}_n \mathrm{H}_{2n+2}$, $n$ karbon atomu ve $2n + 2$ hidrojen atomundan oluşan bir moleküldür. Karbon atomları bir ağaç oluşturur ve her karbon atomunun dört bağı vardır. Hidrojen atomları, ağacın boş bıraktığı bağları doldurur. Bu yüzden bir alkan, derecesi en çok 4 olan $n$ köşeli bir ağaçtır. Formülü aynı ama ağacı farklı olan moleküller izomerdir. @fig:smb-alkanes içindeki resim, $\mathrm{C}_5 \mathrm{H}_{12}$ için üç izomeri gösterir.

::: figure fig:smb-alkanes {fig=d2-smb-alkanes width=0.9}
Beş karbon atomlu ağaçlar olarak üç alkan $\mathrm{C}_5 \mathrm{H}_{12}$: pentanın yolu, bir dalı olan izopentanın ağacı ve neopentanın yıldızı. Karbon atomları renklidir ve küçük gri noktalar, boş bağlardaki hidrojen atomlarıdır.
:::

Cayley, bu tür izomerleri saymak için ağaçlarını kullandı. Sayım, bir köşenin alt ağaçlarını en çok üç ağaçtan oluşan bir çoklu küme olarak ister. Sabit büyüklükteki çoklu kümeler ise @thm:smb-multiset içindeki yapıdan fazlasını gerektirir. Bölüm 10 bunları simetrik grubun devir indeksinden elde eder ve alkanları orada sayar.

::: check chk:smb-trees
1. $h_5 = 9$ değerini bulmak için @thm:smb-rooted-trees içindeki indirgeme bağıntısını sürdürün.
2. 5 köşeli üç serbest ağacı çizin ve @eq:smb-otter ile $f_5 = 3$ olduğunu kontrol edin.
3. 4 köşeli etiketsiz köklü ağaçlardan kaç tanesinin kökünün tam iki çocuğu vardır?
:::
