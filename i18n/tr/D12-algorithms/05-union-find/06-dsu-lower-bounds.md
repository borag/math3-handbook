---
title: Varyantlar ve alt sınırlar
source: content/D12-algorithms/05-union-find/06-dsu-lower-bounds.md
source_hash: "50396d41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yol sıkıştırma her yolu iki kez tırmanır: bir kez kökü bulmak için, bir kez de ebeveynleri değiştirmek için. İki varyant, ebeveynleri ilk tırmanışta değiştirir. Yol yarılama, yoldaki düğümleri birer atlayarak seçer ve seçtiği her düğümü büyükebeveyninin çocuğu yapar. Yol bölme, yolun her düğümünü büyükebeveyninin çocuğu yapar.

::: algorithm alg:dsu-halving (Yol yarılamalı bulma)
Girdi: ayrık küme ormanının bir $x$ elemanı.

1. $p(x) \neq x$ iken:
2. $\quad$ $p(x) = p(p(x))$ olsun
3. $\quad$ $x = p(x)$ olsun
4. $x$'i döndürün
:::

Satır 2, $x$'i büyükebeveyninin altına asar, satır 3 de bu büyükebeveyne atlar. Böylece bulma işlemi yolun $x_0, x_2, x_4, \dots$ düğümlerini ziyaret eder ve ziyaret edilen her düğüm bir düzey yukarı çıkar. Yol bölme, satır 3'ü eski ebeveyn $p(x)$'e giden bir adımla değiştirir, bu yüzden yolun her düğümünü ziyaret eder. Yol yarılamanın Go ile yazılmış hâli şöyledir. `g != p` testi, ebeveyn kök olduğunda yazmayı atlar:

```go file=examples/D12/unionfind/forest.go region=halving
f.Steps++
for f.parent[x] != x {
    p := f.parent[x]
    g := f.parent[p]
    if g != p { // hang x below its grandparent and jump there
        f.parent[x] = g
        f.Changes++
        f.Steps++
    }
    f.Steps++
    x = g
}
return x
```

R. E. Tarjan ve J. van Leeuwen, ranka göre birleştirme ile yol yarılamanın ve yol bölmenin @thm:dsu-alpha içindeki $O(m \, \alpha(n))$ sınırını koruduğunu ispatladı [@tarjan1984]. Aynı sınırları D1'in kuralı olan büyüklüğe göre birleştirme için de ispatladılar. @exr:dsu-halving-log-star, yol yarılama için daha zayıf olan $O(m \log^{*} n)$ sınırını @sec:dsu-log-star içindeki bloklarla ispatlar.

Ranka göre birleştirme olmadan yol sıkıştırma da hızlıdır ve Tarjan ile van Leeuwen onu da analiz etti [@tarjan1984]. @exr:dsu-compression-only, bunun için $O(m \log n)$ sınırını ispatlar. Açılıştaki resim, böyle bir yapının rank kullanan yapıdan daha yavaş olduğunu, ama rastgele birleştirmelerde aradaki farkın yalnızca küçük bir çarpan olduğunu gösterir.

## Alt sınırlar

$\alpha(n)$ çarpanı gerekli midir, yoksa daha iyi bir analiz onu kaldırabilir mi? Cevap şudur: geniş bir sınıftaki hiçbir yapı ondan kaçınamaz. Aşağıdaki iki sonuç da sınırı iki argümanlı bir $\alpha(m, n)$ fonksiyonuyla belirtir [@tarjan1975]. Bu fonksiyon da Ackermann fonksiyonunun bir biçiminin tersidir, $m$ ile büyümez ve $\alpha(n)$ gibi, bütün pratik $m$ ve $n$ değerleri için en çok küçük bir sabittir.

Bir işaretçi algoritması, kümeleri başka düğümlere işaret eden düğümlerde tutar. Her elemanın bir düğümü vardır ve bir bulma işlemi, elemanın düğümünden kümesinin adının düğümüne kadar işaretçileri izlemek zorundadır. Bu bölümdeki ormanlar işaretçi algoritmalarıdır. Tarjan'ın teoremi, ayrılabilirlik denen bir koşul ister. Bu koşul kabaca, farklı kümelerin düğümlerinin birbirine işaret etmediğini söyler. Bu bölümdeki bütün ormanlar bu koşulu sağlar.

::: theorem thm:dsu-lower-bound (Ayrık kümeler için alt sınırlar) {lean="none: this library has no separable pointer algorithms and no cell probe model yet"}
1. Ayrık küme problemi için ayrılabilir her işaretçi algoritması, $n$ eleman üzerinde $n - 1$ birleştirme ve $m \geq n$ bulma işleminden oluşan en az bir dizi için $\Omega(m \, \alpha(m, n))$ adım ister [@tarjan1979].
2. $\log_2 n$ bitlik hücrelerin olduğu hücre sorgusu modelinde, her ayrık küme yapısı $n$ eleman üzerinde $m \geq n$ işlemden oluşan en az bir dizi için $\Omega(m \, \alpha(m, n))$ hücre sorgusu ister [@fredman1989].
:::

Hücre sorgusu modeli yalnızca bellek hücrelerinin okunmasını ve yazılmasını sayar, hesabın geri kalanı bedavadır. Bu yüzden ikinci sınır, adresleri aritmetikle hesaplayanlar dâhil, $\log_2 n$ bitlik kelimelerle çalışan bir kelime RAM üzerindeki bütün yapılar için geçerlidir. Tarjan'ın 1975 tarihli makalesi, $m \geq n$ için $O(m \, \alpha(m, n))$ üst sınırını da ispatlar [@tarjan1975]. Bu, @thm:dsu-alpha sınırının daha keskin biçimidir. Demek ki yol sıkıştırmalı ranka göre birleştirme, sabit bir çarpan farkıyla optimaldir.

Alt sınırların ispatları zor birleştirme ve bulma dizileri kurar ve birçok sayfa tutar. R. Seidel ve M. Sharir 2005'te üst sınır için daha kısa bir ispat buldu [@seidel2005]. İspat ormanı ranka göre bir üst ve bir alt parçaya böler ve her parçadaki bulma işlemlerinin maliyetini bir indirgeme bağıntısıyla sınırlar. Bu analize yukarıdan aşağıya analiz denir. Tekrarlanan bölmeler aynı $O(m \, \alpha(n))$ sınırına götürür.

::: check chk:dsu-lower-bounds
1. Kökü $x_5$ olan $x_0, x_1, \dots, x_5$ yolunda $x_0$'dan başlayarak yol yarılamayı çalıştırın. Hangi ebeveynler değişir?
2. @thm:dsu-lower-bound içindeki sınır, @sec:dsu-problem içindeki listelerde bir bulma işlemi için geçerli olan $O(1)$ sınırıyla neden çelişmez?
3. Hücre sorgusu modeli rankların karşılaştırmalarını sayar mı?
:::
