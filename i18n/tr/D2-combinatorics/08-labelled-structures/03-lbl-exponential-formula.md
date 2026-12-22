---
title: Üstel formül
source: content/D2-combinatorics/08-labelled-structures/03-lbl-exponential-formula.md
source_hash: "3d0c6768"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok etiketli nesne, daha fazla bölünemeyen parçalara ayrılır: bir çizge bağlantılı bileşenlerine, bir permütasyon devirlerine, bir küme bölüntüsü bloklarına. Parçalar kesişmeyen etiket kümeleri üzerinde durur ve aralarında bir sıra yoktur. Bu yüzden nesne parçalardan oluşan bir kümedir ve küme yapısı, nesnenin serisini parçaların serisinden verir. Buna **üstel formül** (exponential formula) denir ve iki yönde de işler.

## Bağlantılı parçalardan oluşan nesneler

::: theorem thm:lbl-exponential-formula (Üstel formül) {lean="none: same, plus the decomposition into parts"}
$\mathcal{G}$ ve $\mathcal{C}$, $c_0 = 0$ ve $\mathcal{G} \cong \operatorname{SET}(\mathcal{C})$ olan, serileri $G(x)$ ve $C(x)$ olan etiketli sınıflar olsun.

1. $G(x) = \exp C(x)$.
2. $n \ge 1$ için şu eşitlik vardır:
$$ g_n = \sum_{k=1}^{n} \binom{n-1}{k-1} c_k \, g_{n-k} . $$ {#eq:lbl-exp-recurrence}
3. $C(x)$, sabit terimi 0 olan ve üsteli $G(x)$ olan tek seridir.
4. $g_{n,k}$, $\mathcal{G}$ sınıfının $n$ büyüklüğünde ve $k$ parçalı nesnelerinin sayısı olsun. O zaman
$$ \sum_{n, k \ge 0} g_{n,k} \, u^k \frac{x^n}{n!} = \exp \bigl( u \, C(x) \bigr) . $$ {#eq:lbl-exp-bivariate}
:::

::: proof
Madde 1, @thm:lbl-set-cycle teoremidir. Madde 2 için $G = \exp C$ serisinin türevini alın. @lem:smb-exp-log lemmasının 2. maddesi gereğince $G' = C' G$. $G'$ içinde $x^{n-1}/(n-1)!$ teriminin katsayısı $g_n$'dir, $C' G$ içinde ise @thm:lbl-product gereğince $\sum_{j} \binom{n-1}{j} c_{j+1} g_{n-1-j}$'dir. $k = j + 1$ koyun.

Madde 3 için $D$, $d_0 = 0$ ve $\exp D = G$ olan bir seri olsun. Madde 2'nin ispatı yalnızca bu iki olguyu kullandı, bu yüzden @eq:lbl-exp-recurrence bağıntısı $c_k$ yerine $d_k$ ile de geçerlidir. $k = n$ terimi $d_n g_0 = d_n$'dir, dolayısıyla bağıntı $d_n$'yi $g_1, \dots, g_n$ ve $d_1, \dots, d_{n-1}$ değerlerinden verir. $n$ üzerinden tümevarımla her $n$ için $d_n = c_n$.

Madde 4 için $k$ parçalı nesneler $\operatorname{SET}_k(\mathcal{C})$ sınıfını oluşturur ve @thm:lbl-set-cycle gereğince bu sınıfın serisi $C(x)^k/k!$'dir. $u^k$ ile çarpın ve $k$ üzerinden toplayın.
:::

@eq:lbl-exp-recurrence bağıntısının doğrudan bir ispatı da vardır. $n$ büyüklüğündeki bir nesnede $n$ etiketini taşıyan parçaya bakın. Bu parçanın $k$ etiketi varsa, öteki etiketleri için $\binom{n-1}{k-1}$, parçanın kendisi için $c_k$ ve geri kalan için $g_{n-k}$ seçim vardır. Madde 3 gereğince $C(x)$'e $G(x)$'in logaritması diyebilir ve $C = \log G$ yazabiliriz. $G = 1/(1 - A)$ olduğunda bu, @lem:smb-exp-log lemmasının 3. maddesi gereğince @eq:smb-exp-log ile uyuşur.

Parçalara çoğu zaman nesnenin bağlantılı parçaları denir. Teorem “bağlantılı” sözcüğünün hiçbir anlamını kullanmaz. Yalnızca $\mathcal{G}$ sınıfının her nesnesinin, $\mathcal{C}$ sınıfından parçaların bir kümesi olarak tek bir biçimde yazılmasını gerektirir.

## Bağlantılı çizgeler

Bir $n \ge 1$ için $[n]$ köşe kümesi üzerindeki bağlantılı bir çizgeye **bağlantılı etiketli çizge** (connected labelled graph) denir; bunların sınıfını $\mathcal{C}$ ile gösteririz. $[n]$ üzerindeki bir çizge, her biri kendi köşe kümesi üzerinde bağlantılı bir çizge olan [[connected-component|bağlantılı bileşenlerinin]] kümesidir ve @fig:lbl-components böyle bir ayrışımı gösterir. Her bileşen, $1, \dots, k$ etiketlerine indirgendiğinde $\mathcal{C}$ sınıfının bir nesnesidir.

::: figure fig:lbl-components {fig=d2-lbl-components width=0.9}
1'den 12'ye kadar etiketler üzerinde, her biri kendi renginde dört bağlantılı bileşeni olan bir çizge. Parçaları $\{1, 5, 9, 12\}$, $\{2, 6, 7\}$, $\{3, 8, 10, 11\}$ ve $\{4\}$ etiket kümeleri üzerindedir ve bu kümeler $[12]$ kümesini parçalara ayırır.
:::

::: theorem thm:lbl-connected-graphs (Bağlantılı etiketli çizgeler) {lean="none: rests on the exponential formula"}
$c_n$, $[n]$ üzerindeki bağlantılı etiketli çizgelerin sayısı olsun ve $c_0 = 0$ olsun. O zaman
$$ \sum_{n \ge 1} c_n \frac{x^n}{n!} = \log \sum_{n \ge 0} 2^{\binom{n}{2}} \frac{x^n}{n!} , $$ {#eq:lbl-connected}
ve $n \ge 1$ için $c_n = 2^{\binom{n}{2}} - \sum_{k=1}^{n-1} \binom{n-1}{k-1} c_k \, 2^{\binom{n-k}{2}}$.
:::

::: proof
Bileşenlere ayırma, $[n]$ üzerindeki çizgelerden, $[n]$ kümesini parçalara ayıran etiket kümeleri üzerindeki bağlantılı çizgelerin kümelerine bir eşlemedir. Yani $\mathcal{G} \cong \operatorname{SET}(\mathcal{C})$ ve @thm:lbl-exponential-formula teoreminin 2. ve 3. maddeleri, $g_n = 2^{\binom{n}{2}}$ ile iki iddiayı verir.
:::

Bağıntı $c_3 = 8 - (1 \cdot 1 \cdot 2 + 2 \cdot 1 \cdot 1) = 4$ (üç yol ve üçgen) ve @fig:lbl-opening içindeki gibi $c_4 = 64 - (8 + 6 + 12) = 38$ verir. Aşağıdaki algoritma bağıntıyı hesaplar.

::: algorithm alg:lbl-connected-graphs (Bağlantılı etiketli çizgeler)
1. girdi: bir $N \ge 1$ sayısı
2. $n = 0, \dots, N$ için: $g_n \gets 2^{n(n-1)/2}$
3. $n = 1, \dots, N$ için:
4. | $c_n \gets g_n$
5. | $k = 1, \dots, n - 1$ için: $c_n \gets c_n - \binom{n-1}{k-1} c_k \, g_{n-k}$
6. $c_1, \dots, c_N$ değerlerini döndürün
:::

Satır 5, $n$ köşesinin bileşeninde yalnızca $k < n$ köşe olan çizgeleri çıkarır. Algoritma, en çok $N^2/2$ bitlik tam sayılar üzerinde yaklaşık $N^2$ işlem yapar. `examples/D2/labelled` içinde döngü şöyledir:

```go file=examples/D2/labelled/labelled.go region=connected
for n := 1; n < size; n++ {
    c[n].Set(g[n])
    for k := 1; k < n; k++ {
        t.Mul(binom(n-1, k-1), c[k])
        c[n].Sub(c[n], t.Mul(t, g[n-k])) // remove the graphs where the part of n has k vertices
    }
}
```

Aynı paket, bütün çizgelerin serisinin logaritmasını `examples/D2/series` içindeki `Log` fonksiyonuyla da hesaplar ve test, iki yolun $n = 29$'a kadar uyuştuğunu kontrol eder. İlk değerler şunlardır:
$$ 1, \ 1, \ 4, \ 38, \ 728, \ 26704, \ 1866256, \ 251548592 \qquad (n = 1, \dots, 8) . $$
@fig:lbl-connected-table bunları bütün çizgelerle karşılaştırır. Çizgelerin çoğu bağlantılıdır ve ötekilerin payı hızla düşer. Yalıtılmış köşesi olan bir çizge bağlantılı değildir ve bu tür çizgeler en çok $n \, 2^{\binom{n-1}{2}}$ tanedir. Bunların payı en çok $n/2^{n-1}$'dir ve büyük $n$ için bağlantısız olmanın başlıca yolu budur.

::: figure fig:lbl-connected-table {fig=d2-lbl-connected-table width=0.85}
$n \le 8$ için $[n]$ üzerindeki bütün çizgelerin ve bağlantılı çizgelerin sayıları, 10'un kuvvetlerinden oluşan bir ölçekte, iki renkli nokta serisi olarak. İki eğri birbirine yaklaşır: $n = 8$ için bağlantılı çizgeler bütün çizgelerin $\%93.7$'sidir.
:::

## Yine permütasyonlar ve bölüntüler

Bir permütasyonun devirleri onun bağlantılı parçalarıdır ve @fig:lbl-permutation-cycles bunları çizer. Burada $\mathcal{C} = \mathcal{K}$, yani devirli permütasyonlardır ve üstel formül, @sec:lbl-constructions kısmındaki $\exp \log \frac{1}{1 - x} = \frac{1}{1 - x}$ özdeşliğidir. @eq:lbl-exp-recurrence bağıntısı $n! = \sum_k \binom{n-1}{k-1} (k - 1)! \, (n - k)!$ olur: $n$'nin devri $\binom{n-1}{k-1} (k - 1)!$ yolla $k$ elemanlıdır ve toplamın her terimi $(n - 1)!$'dir.

::: figure fig:lbl-permutation-cycles {fig=d2-lbl-permutation-cycles width=0.9}
$[9]$ kümesinin tek satırlı gösterimle $4 7 1 3 9 6 2 5 8$ permütasyonu ve onun $(1 4 3)$, $(2 7)$, $(5 9 8)$ ve $(6)$ devirleri. Her devir, kendi renginde bir ok halkası olarak çizilmiştir. Devirler, permütasyonun bağlantılı parçalarıdır.
:::

Bir küme bölüntüsünün blokları onun bağlantılı parçalarıdır; burada $\mathcal{C} = \mathcal{U}_{\ge 1}$ ve formül @eq:lbl-bell-egf eşitliğidir. $c_k = 1$ ile @eq:lbl-exp-recurrence bağıntısı $B_n = \sum_k \binom{n-1}{k-1} B_{n-k}$ olur; bu, D1'deki Bell sayılarının indirgeme bağıntısıdır. Bir sonraki kısım, parçalarının büyüklükleri kısıtlı olan permütasyonları ve bölüntüleri sayar.

::: check chk:lbl-exponential
1. @thm:lbl-connected-graphs teoremindeki indirgeme bağıntısını kullanarak $c_5$'i $c_1, \dots, c_4$ değerlerinden hesaplayın.
2. $[n]$ üzerindeki bir orman, ağaçlardan oluşan bir kümedir. Cayley formülünden gelen $c_k = k^{k-2}$ ile @eq:lbl-exp-recurrence bağıntısını kullanarak $[3]$ ve $[4]$ üzerindeki ormanları sayın.
3. @eq:lbl-exp-bivariate eşitliğini kullanarak $[n]$ üzerindeki, tam iki bileşeni olan çizgelerin serisini yazın.
:::
