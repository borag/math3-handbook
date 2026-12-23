---
title: Uygulamalar
source: content/D12-algorithms/05-union-find/07-dsu-applications.md
source_hash: "8a7518d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kruskal algoritması

Kruskal algoritması (@alg:kruskal), $n$ köşeli bir çizgenin $m$ ayrıtını sıralar ve uçları farklı ağaçlarda bulunan her ayrıtı alır. D1, bunun bir en küçük kapsayan ağaç verdiğini ispatladı (@thm:kruskal-correct). Ayrık küme ormanıyla bu test, iki kökün farklı olup olmadığını bildiren bir birleştirme işlemidir:

```go file=examples/D12/unionfind/apps.go region=kruskal
f := New(n, Compress)
var tree []Edge
total := 0.0
for _, e := range sorted { // the edges by increasing weight
    if f.Union(e.U, e.V) { // the ends lie in different trees: take e
        tree = append(tree, e)
        total += e.W
    }
}
```

Döngü $n$ tane MakeSet işlemi ve $m$ tane birleştirme yapar. Bu yüzden @thm:dsu-alpha gereğince maliyeti $O(m \, \alpha(n))$ olur. Sıralamanın maliyeti $O(m \log m)$ adımdır ve baskın olan odur. Yani Kruskal algoritması $O(m \log m)$ adım sürer. Ayrıtlar sıralı gelirse $O(m \, \alpha(n))$ adım sürer. @fig:dsu-kruskal içindeki resim, bir ızgara üzerindeki çalıştırma sırasında ormanın ağaçlarını gösterir.

::: figure fig:dsu-kruskal {fig=d12-dsu-kruskal width=0.9}
Rastgele ağırlıklı 8'e 8 ızgara çizgesinde Kruskal algoritması. Solda, ağacın ilk 40 ayrıtından sonraki orman var; her ağaç kendi renginde, tek başına kalan köşeler gridir. Sağda, 63 ayrıtlı en küçük kapsayan ağaç var.
:::

## Çevrimdışı en küçük ortak ata

Köklü bir ağaçta $u$ ve $v$ düğümlerinin en küçük ortak atası, ikisinin de atası olan en derindeki düğümdür. Bir düğüm kendisinin de atasıdır. Çevrimdışı problemde ağaç ve $q$ çiftten oluşan bir liste önceden verilir ve cevaplar herhangi bir sırayla gelebilir. Aşağıdaki algoritma ağacı derinlik öncelikli sırayla bir kez gezer. CLRS buna Tarjan'ın çevrimdışı algoritması der [@cormen2022, Problem 19-3]. Biten her alt ağacın düğümlerini bir kümede tutar ve kümeyi adlandıran $\mathrm{anc}$ atasını da bu kümeyle birlikte saklar.

::: algorithm alg:dsu-offline-lca (Çevrimdışı en küçük ortak atalar)
Girdi: $n$ düğümlü köklü bir ağaç ve düğümlerin $\{u, v\}$ çiftlerinden oluşan bir liste.

1. Visit($u$):
2. $\quad$ $\mathrm{MakeSet}(u)$ yapın ve $\mathrm{anc}(u) = u$ olsun
3. $\quad$ $u$'nun her $v$ çocuğu için:
4. $\quad\quad$ Visit($v$)
5. $\quad\quad$ $\mathrm{Union}(u, v)$ yapın ve $\mathrm{anc}(\mathrm{Find}(u)) = u$ olsun
6. $\quad$ $u$'yu bitmiş olarak işaretleyin
7. $\quad$ listede $v$'nin bitmiş olduğu her $\{u, v\}$ çifti için:
8. $\quad\quad$ $\{u, v\}$ için cevap $\mathrm{anc}(\mathrm{Find}(v))$ olur
9. Visit'i kökte çağırın
:::

İşte Visit'in Go'daki gövdesi. Orman, başlangıçta bütün düğümlerin kümelerini oluşturur:

```go file=examples/D12/unionfind/apps.go region=lca
anc[u] = u
for _, v := range children[u] {
    visit(v)
    f.Union(u, v) // the finished subtree of v joins the set of u
    anc[f.Find(u)] = u
}
done[u] = true
for _, i := range ask[u] {
    v := queries[i][0] + queries[i][1] - u
    if done[v] {
        ans[i] = anc[f.Find(v)]
    }
}
```

::: theorem thm:dsu-lca (Çevrimdışı en küçük ortak atalar) {lean="none: this library has not stated the offline algorithm of Tarjan for least common ancestors yet"}
@alg:dsu-offline-lca, listedeki her çiftin en küçük ortak atasını verir. $n$ düğümlü bir ağaç ve $q$ çift için $O((n + q) \, \alpha(n))$ adım sürer.
:::

::: proof
Her anda, ziyareti başlamış ve bitmemiş düğümler, $a_0$ kökünden aşağıya doğru $a_0, a_1, \dots, a_d$ olsun. Her $i$ için $S_i$, $a_i$ ile $a_i$'nin bitmiş çocuklarının alt ağaçlarından oluşan küme olsun. İddiamız şudur: ormanın, başlamış düğümleri tutan kümeleri tam olarak $S_0, \dots, S_d$'dir ve $S_i$ içindeki her $z$ için $\mathrm{anc}(\mathrm{Find}(z)) = a_i$ olur.

İddia, $u$'nun $S_d = \{u\}$ ile $a_d$ olduğu satır 2'den sonra geçerlidir. Visit($v$) bittiğinde $v$'nin bütün çocukları bitmiştir, bu yüzden $v$'nin kümesi $v$'nin alt ağacının tamamıdır. Satır 5, bu alt ağacı $u$'nun kümesine katar ve birleşimi $u$ ile adlandırır. $u = a_d$ için yeni $S_d$ budur.

Şimdi satır 8'deki $\{u, v\}$ çiftini alın. Orada $u = a_d$ olur ve $v$ bitmiştir. $v$, $S_i$ içinde olsun. $i = d$ ise $v$, $u$'nun alt ağacındadır ve cevap $u$'dur. $i < d$ ise $v$, $a_i$'nin alt ağacındadır ama $u$'yu içeren çocuğu $a_{i+1}$'in alt ağacında değildir. Her iki durumda da en küçük ortak ata $a_i$'dir. Her çift, ikinci düğümünün ziyareti bittiğinde cevabını alır, çünkü o zaman birinci düğüm bitmiştir.

Ormanın dışında ziyaret $O(n + q)$ adım sürer. Orman $n$ tane MakeSet işlemi, $n - 1$ birleştirme ve en çok $n - 1 + q$ tane daha bulma işlemi yapar. @thm:dsu-alpha gereğince bunlar $O((n + q) \, \alpha(n))$ adım sürer.
:::

A. V. Aho, J. E. Hopcroft ve J. D. Ullman da 1976'da çevrimdışı problemi ayrık kümelerle çözdü [@aho1976].

## Perkolasyon

$L$'ye $L$ bir ızgaranın her noktasını birbirinden bağımsız olarak $p$ olasılıkla açın. Bir kenarı paylaşan iki açık nokta birleşir ve kümeler, açık noktaların bileşenleridir. S. R. Broadbent ve J. M. Hammersley, gözenekli bir taşın bu modelini 1957'de ortaya koydu [@broadbent1957]. Bir sıvı üst satırdan girer ve açık noktalardan akar. Soru, bir kümenin üst satırı alt satıra bağlayıp bağlamadığıdır. $L$ büyükken bu olay, bir $p_c$ eşiğinin altındaki $p$ için 0'a yakın, üstündeki $p$ için 1'e yakın bir olasılıkla gerçekleşir.

M. E. J. Newman ve R. M. Ziff, noktaları rastgele bir sırayla tek tek açtı ve kümeleri bir ayrık küme ormanında tuttu [@newman2000]. Yeni açılan her nokta, açık komşularıyla birleştirme işlemleriyle birleşir. İki ek eleman üst satırı ve alt satırı temsil eder, böylece tek bir test bir kümenin ızgarayı geçip geçmediğini söyler.

::: algorithm alg:dsu-percolation (Tek bir çalıştırmanın perkolasyon eşiği)
Girdi: $L^2$ noktalı bir ızgaranın $L$ boyutu.

1. her nokta için bir küme ve $\mathit{top}$ ile $\mathit{bottom}$ adlı iki küme oluşturun
2. $k = 1, \dots, L^2$ için, rastgele bir sırada $k$-inci gelen $x$ noktasıyla:
3. $\quad$ $x$'i açın
4. $\quad$ eğer $x$ üst satırdaysa: $\mathrm{Union}(x, \mathit{top})$; eğer $x$ alt satırdaysa: $\mathrm{Union}(x, \mathit{bottom})$
5. $\quad$ $x$'in her açık $y$ komşusu için: $\mathrm{Union}(x, y)$
6. $\quad$ eğer $\mathrm{Find}(\mathit{top}) = \mathrm{Find}(\mathit{bottom})$ ise: $k / L^2$ değerini döndürün
:::

```go file=examples/D12/unionfind/apps.go region=percolation
top, bottom := L*L, L*L+1 // two extra elements for the top and the bottom rows
f := New(L*L+2, Compress)
open := make([]bool, L*L)
for k, x := range rnd.Perm(L * L) { // open the sites in a random order
    open[x] = true
    i, j := x/L, x%L
    if i == 0 {
        f.Union(x, top)
    }
    if i == L-1 {
        f.Union(x, bottom)
    }
    for _, y := range [4]int{x - L, x + L, x - 1, x + 1} {
        if y >= 0 && y < L*L && open[y] && (y/L == i || y%L == j) {
            f.Union(x, y)
        }
    }
    if f.Same(top, bottom) {
        return float64(k+1) / float64(L*L)
    }
}
```

Bir çalıştırma $O(L^2 \, \alpha(L^2))$ adım sürer, yani her nokta için yaklaşık bir adım. İlk geçiş ortaya çıktığı anda açık noktaların oranını döndürür. Bu oranın çok sayıda çalıştırmadaki ortalaması $p_c$ için bir kestirimdir. Newman ve Ziff bu ızgara için $p_c \approx 0.59274621$ buldu [@newman2000]. @fig:dsu-percolation içindeki resim kümeleri üç $p$ değerinde gösterir ve @exr:dsu-percolation-compute alıştırması 1000 çalıştırmadan $p_c$ için bir kestirim bulur.

::: figure fig:dsu-percolation {fig=d12-dsu-percolation width=0.9}
Noktaları tek bir rastgele sırayla açılan 40'a 40 bir ızgara, $p = 0.45$, $0.59$ ve $0.70$ yoğunluklarında. Açık noktalar, birleştir-bul yönteminin bulduğu kümelerinin renklerini taşır ve en büyük küme koyu renktir. $p = 0.45$ için kümeler küçüktür. $p_c$'ye yakın $p = 0.59$ için en büyük küme incedir ama üstten alta geçer. $p = 0.70$ için tek bir küme açık noktaların çoğunu içerir.
:::

## Bir görüntünün bileşenleri

Siyah beyaz bir görüntü bir piksel ızgarasıdır ve bir kenarı paylaşan siyah pikseller bölgeler oluşturur. Aynı birleştirme işlemleri bölgeleri etiketler. Her siyah pikseli sağındaki ve altındaki siyah komşularıyla birleştirin, sonra her pikseli ağacının köküyle adlandırın. examples/D12/unionfind içindeki `Clusters` fonksiyonu bunu yapar ve @fig:dsu-percolation içindeki resim onunla renklendirildi. Her pikseli iki kez ziyaret eder ve $N$ piksel için $O(N \, \alpha(N))$ adım sürer.

::: check chk:dsu-applications
1. Kruskal algoritması, ayrıtları ağırlığa göre sıralı gelen bir çizge üzerinde çalışıyor. Maliyeti nedir?
2. Kökü 1 olan $1, 2, 3$ yolu için @alg:dsu-offline-lca uygulandığında $\{1, 3\}$ çifti ne zaman cevaplanır ve cevap nedir?
3. @alg:dsu-percolation neden üst satırın aranması yerine iki ek kümeye ihtiyaç duyar?
:::
