---
title: Matroidler
source: content/D12-algorithms/07-greedy/05-grd-matroids.md
source_hash: "0f2acf2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bağımsızlık ve değiştirme

Kruskal algoritması ile en erken bitiş zamanı kuralı aynı örüntüyü paylaşır. İkisi de elemanları sabit bir sırayla tarar ve tutulan küme “iyi” kaldığı sürece elemanı tutar. Kruskal algoritması için bir ayrıt kümesi, orman ise iyidir. Bu örüntü neden ormanlar için bir optimum verir de her iyi kümeler ailesi için vermez? Cevap bir değiştirme aksiyomudur ve ormanlar bu aksiyomu sağlar. Whitney bunu 1935'te vektörlerin doğrusal bağımsızlığında ve çizgelerin ormanlarında buldu [@whitney1935].

::: definition def:grd-matroid (Matroid)
Sonlu bir $E$ kümesi (temel küme) ile $E$'nin alt kümelerinden oluşan bir $\mathcal{I}$ ailesinin (bağımsız kümeler) oluşturduğu ve şu üç özelliği sağlayan $M = (E, \mathcal{I})$ ikilisine **matroid** denir:

1. $\emptyset \in \mathcal{I}$;
2. $J \in \mathcal{I}$ ve $I \subseteq J$ ise $I \in \mathcal{I}$;
3. $I, J \in \mathcal{I}$ ve $|I| < |J|$ ise $I \cup \{e\} \in \mathcal{I}$ olacak biçimde bir $e \in J \setminus I$ elemanı vardır.

1 ve 2 numaralı özelliklere sahip bir ikiliye bağımsızlık sistemi denir. 3 numaralı özellik değiştirme aksiyomudur.
:::

::: lean def:grd-matroid
:::

Bir matrisin sütunları, doğrusal bağımsız sütun kümeleri bağımsız küme alınarak bir matroid oluşturur. O zaman değiştirme aksiyomu, doğrusal cebirdeki Steinitz değiştirme lemmasıdır. İkinci bir örnekte hiçbir yapı yoktur. Düzgün matroid $U_{k,n}$'nin $n$ elemanı vardır ve bağımsız kümeleri en çok $k$ elemanlı kümelerdir. $|I| < |J| \le k$ olduğunda $J \setminus I$ içindeki herhangi bir eleman $I$'ya eklenebildiği için değiştirme aksiyomu sağlanır.

::: definition def:grd-graphic-matroid (Çizgesel matroid)
$G = (V, E)$ çizgesinin **çizgesel matroid**i (graphic matroid) $M(G)$'nin temel kümesi $E$'dir ve bir ayrıt kümesi bir [[forest]] ise, yani hiç döngü içermiyorsa bağımsızdır.
:::

::: lean def:grd-graphic-matroid
:::

::: proposition prop:grd-graphic-is-matroid (Ormanlar bir matroid oluşturur) {lean="none: the exchange axiom for forests needs a count of the components of a forest, and the proof is long"}
Her $G$ çizgesi için çizgesel matroid $M(G)$ bir matroiddir.
:::

::: proof
Boş küme bir ormandır ve bir ormanın her alt kümesi bir ormandır. Değiştirme aksiyomu için $I$ ve $J$, $|I| < |J|$ olan ormanlar olsun. $G$'nin $n$ köşesi üzerinde $k$ ayrıtlı bir ormanın $n - k$ ağacı vardır. $J$'nin her ayrıtının iki ucunun $I$'nın tek bir ağacında olduğunu varsayalım. O zaman $(V, J)$'nin her ağacı $(V, I)$'nın bir ağacının içinde kalır, dolayısıyla $(V, J)$'nin ağaç sayısı $(V, I)$'nınkinden az değildir. Yani $n - |J| \ge n - |I|$ olur ve bu $|I| < |J|$ ile çelişir. Demek ki $J$'nin bir $e$ ayrıtı $I$'nın iki farklı ağacını birleştirir. Bu ayrıt $I$'da değildir ve $I \cup \{e\}$ bir ormandır.
:::

@fig:grd-matroid-exchange içindeki resim ispatı altı köşe üzerinde gösterir. $J$'nin $I$ ile birlikte bir döngü kapatan her ayrıtı $I$'nın bir ağacının içinde kalır ve $J$'nin en az bir ayrıtı böyle değildir.

::: figure fig:grd-matroid-exchange {fig=d12-grd-matroid-exchange width=0.95}
Ormanlar için değiştirme aksiyomu. (a) İki ayrıtlı, dolayısıyla dört ağaçlı bir $I$ ormanı. (b) Dört ayrıtlı bir $J$ ormanı. $04$ ayrıtı $I$ ile bir döngü kapatır ve kesik çizilmiştir. $12$, $34$ ve $45$ ayrıtları $I$'nın iki ağacını birleştirir. (c) $e = 12$ ayrıtı için $I + e$ ormanı.
:::

Matroid olmayan bağımsızlık sistemleri de vardır. $a, b, c, d$ yolunda, ortak ucu olmayan ayrıt kümeleri olan eşlemeleri bağımsız küme olarak alın. $I = \{bc\}$ ve $J = \{ab, cd\}$ eşlemeleri için $|I| < |J|$ olur, ama ne $ab$ ne de $cd$ $I$'ya eklenebilir.

## Tabanlar ve rank

::: definition def:grd-matroid-base (Taban ve rank)
Maksimal olan, yani hiçbir eleman eklenemeyen bağımsız bir kümeye **matroidin tabanı** (base of a matroid) denir. Bir $A \subseteq E$ kümesinin $r(A)$ rankı, $A$'nın bağımsız bir alt kümesinin en büyük büyüklüğüdür.
:::

::: lean def:grd-matroid-base
:::

Bir matroidin bütün tabanlarının büyüklüğü aynıdır. Gerçekten, $|B| < |B'|$ olan $B$ ve $B'$ tabanları olsaydı değiştirme aksiyomu $B'$'nün $B$'ye eklenebilen bir elemanını verirdi ve $B$ maksimal olmazdı. Aynı argüman bir $A$ kümesinin içinde uygulanırsa $A$'nın bütün maksimal bağımsız alt kümelerinin $r(A)$ elemanlı olduğunu gösterir. Bağlantılı bir çizgenin çizgesel matroidinde tabanlar kapsayan ağaçlardır ve $E$'nin rankı $n - 1$'dir. $U_{k,n}$'de tabanlar $k$ elemanlı kümelerdir.

## Bir matroidin açgözlü algoritması

Her $e$ elemanına bir $w(e) \ge 0$ ağırlığı verilir ve bir kümenin ağırlığı elemanlarının ağırlıklarının toplamıdır. En büyük ağırlıklı bir bağımsız küme arıyoruz. Ağırlıklar negatif olmadığı için en büyük ağırlıklı bir taban arayabiliriz. Açgözlü algoritma elemanları ağırlığa göre azalan sırayla dener.

::: algorithm alg:grd-matroid-greedy (Bir bağımsızlık sisteminin açgözlü algoritması)
Girdi: bağımsızlık testi olan bir $(E, \mathcal{I})$ bağımsızlık sistemi ve $w(e) \ge 0$ ağırlıkları.

1. elemanları $w(e_1) \ge w(e_2) \ge \dots \ge w(e_m)$ olacak biçimde sıralayın
2. $A = \emptyset$ olsun
3. $i = 1, \dots, m$ için:
4. $\quad$ eğer $A \cup \{e_i\} \in \mathcal{I}$ ise: $e_i$'yi $A$'ya ekleyin
5. $A$'yı döndürün
:::

```go file=examples/D12/greedy/matroid.go region=matroid-greedy
var chosen []int
for _, x := range order { // the elements by decreasing weight
    if indep(append(slices.Clone(chosen), x)) { // keep x if the set stays independent
        chosen = append(chosen, x)
    }
}
```

Go dilindeki `MatroidGreedy` fonksiyonu bağımsızlık testini bir fonksiyon olarak alır. Çizgesel matroid için `Forest` fonksiyonu bir ayrıt kümesini birleştir-bul ile test eder. En küçük kapsayan ağaç için Kruskal algoritması, $M(G)$ üzerinde, her $w(e)$'den büyük bir $c$ sabiti için $c - w(e)$ ağırlıklarıyla çalışan bu açgözlü algoritmadır. Bütün kapsayan ağaçların $n - 1$ ayrıtı vardır, bu yüzden en büyük ağırlıklı $c(n - 1) - w(T)$ tabanı, en küçük $w(T)$ ağırlıklı kapsayan ağaçtır. $3, 9, 1, 7, 5$ ağırlıklı $U_{2,5}$ için algoritma 9 ve 7 ağırlıklı elemanları, yani en ağır ikisini tutar.

Sonraki teorem, değiştirme aksiyomunun açgözlü algoritmanın tam olarak ihtiyaç duyduğu şey olduğunu söyler.

::: theorem thm:grd-rado-edmonds (Rado ve Edmonds) {lean="none: this library has matroids, but not the greedy algorithm on a set system with weights"}
$(E, \mathcal{I})$ bir bağımsızlık sistemi olsun. @alg:grd-matroid-greedy algoritması ancak ve ancak $(E, \mathcal{I})$ bir matroid ise her $w \ge 0$ ağırlık seçimi için en büyük ağırlıklı bir bağımsız küme döndürür.
:::

::: proof
$(E, \mathcal{I})$ bir matroid olsun ve $G = \{g_1, \dots, g_k\}$ çıktı olsun; elemanlar, algoritmanın onları eklediği sırayla numaralanmış olsun. $G$ kümesi bağımsızdır. Bir tabandır. $G \cup \{e\}$ bağımsız olsaydı, algoritmanın $e$ için test ettiği $A \cup \{e\}$ kümesi onun bir alt kümesi olurdu, dolayısıyla 2. özellik gereğince bağımsız olurdu ve $e$ eklenmiş olurdu. $B = \{b_1, \dots, b_k\}$, $w(b_1) \ge \dots \ge w(b_k)$ olan herhangi bir taban olsun. Her $r$ için $w(g_r) \ge w(b_r)$ olduğunu gösteririz; böylece açgözlü algoritma önde kalır.

Öyle olmadığını varsayalım ve $r$, $w(g_r) < w(b_r)$ olan en küçük indis olsun. Değiştirme aksiyomunu $I = \{g_1, \dots, g_{r-1}\}$ ve $J = \{b_1, \dots, b_r\}$ kümelerine uygulayın. Bu, $I \cup \{b_j\}$ bağımsız olacak biçimde bir $b_j \in J \setminus I$ elemanı verir ve $w(b_j) \ge w(b_r) > w(g_r)$ olur. Demek ki algoritma $b_j$'yi $g_r$'den önce test etti. O sırada $A$, $I$'nın bir alt kümesiydi, dolayısıyla $A \cup \{b_j\}$ bağımsızdı ve algoritma $b_j$'yi ekledi. O zaman $b_j$, $w(g_s) > w(g_r)$ olan bir $g_s$'dir; bu yüzden $s < r$ ve $b_j \in I$ olur. Bu bir çelişkidir. Demek ki her $B$ tabanı için $w(G) \ge w(B)$ olur. Her bağımsız küme bir tabanın içinde yer alır ve $w \ge 0$ olduğundan o taban en az onun kadar ağırdır. Böylece $G$ en büyük ağırlığa sahiptir.

Şimdi bağımsızlık sistemi değiştirme aksiyomunu sağlamasın. $|I| < |J|$ olan öyle $I$ ve $J$ bağımsız kümeleri vardır ki her $e \in J \setminus I$ için $I \cup \{e\}$ bağımlıdır. $k = |I|$ olsun. 2. özellik gereğince $J$'nin alt kümesi olan bir $\{e\}$ kümesi bağımsız olduğundan $k \ge 1$'dir. $I$ üzerinde $w(e) = k + 2$, $J \setminus I$ üzerinde $w(e) = k + 1$ ve başka her yerde $w(e) = 0$ olsun. Algoritma önce $I$'nın elemanlarını dener ve hepsini ekler. Sonra $J \setminus I$'nın elemanlarını dener ve hepsini reddeder. Çıktısının ağırlığı $k(k + 2) = k^2 + 2k$'dır. Oysa $J$'nin ağırlığı en az $(k + 1)^2 = k^2 + 2k + 1$'dir. Demek ki bu ağırlıklar için açgözlü algoritma optimal değildir.
:::

$a, b, c, d$ yolunun eşlemeleri için, $I = \{bc\}$, $J = \{ab, cd\}$ ve $k = 1$ ile yapılan ispat $w(bc) = 3$ ve $w(ab) = w(cd) = 2$ ağırlıklarını verir. Açgözlü algoritma yalnızca ağırlığı 3 olan $bc$'yi tutar, oysa $\{ab, cd\}$'nin ağırlığı 4'tür. En büyük ağırlıklı eşlemeler başka yöntemler ister ve Bölüm 9 ile D13 bunlara değinir.

::: check chk:grd-matroids
1. $E$'nin bütün alt kümelerinin ailesi bir matroid midir? Tabanları nelerdir?
2. $K_4$'te çizgesel matroidin kaç tabanı vardır ve rankı kaçtır?
3. @alg:grd-matroid-greedy algoritmasını $4, 1, 3, 2$ ağırlıklı $U_{2,4}$ üzerinde çalıştırın.
:::
