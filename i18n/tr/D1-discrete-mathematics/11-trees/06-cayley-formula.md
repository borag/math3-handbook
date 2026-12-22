---
title: Cayley formülü
source: content/D1-discrete-mathematics/11-trees/06-cayley-formula.md
source_hash: "674252c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\{1, 2, \dots, n\}$ köşe kümesine sahip kaç ağaç vardır? Ayrıt kümeleri farklıysa iki ağaç, izomorf olsalar bile farklı sayılır. $n = 4$ için 16 ağaç vardır ve @fig:cayley-counts içindeki resim bunları gösterir: 4 yıldız ve 12 yol. Her $n$ için cevap $n^{n-2}$'dir. Prüfer kısa bir ispat buldu: her ağacı $n - 2$ uzunluğunda bir kelime olarak listeleyen bir kod.

::: figure fig:cayley-counts {fig=d1-cayley-counts width=0.95}
$\{1, 2, 3, 4\}$ köşe kümesi üzerindeki 16 ağaç. İlk dördü yıldızlardır, her merkez için bir tane. Diğer on ikisi yollardır: köşelerin $4!$ sıralaması vardır ve her yol bunlardan ikisine karşılık gelir.
:::

## Kod

::: definition def:pruefer-code (Prüfer kodu)
$T$, köşe kümesi $n \ge 2$ sayıdan oluşan bir ağaç olsun. Şöyle elde edilen $(c_1, \dots, c_{n-2})$ listesine $T$'nin **Prüfer kodu** (Prüfer code) denir. $i = 1, \dots, n - 2$ için: kalan ağacın en küçük yaprağına $\ell$ deyin, onun komşusunu $c_i$ olarak yazın ve $\ell$'yi silin.
:::

::: lean def:pruefer-code
:::

@prop:tree-two-leaves ve @prop:tree-remove-leaf gereğince her adımda bir yaprak vardır ve geriye kalan yine bir ağaçtır. $n - 2$ adımdan sonra iki köşe ve bir ayrıt kalır. $n = 2$ için kod boştur. @fig:pruefer içindeki resim, kodu $(6, 4, 6, 8, 4, 8)$ olan 8 köşeli bir ağaç için adımları gösterir.

::: figure fig:pruefer {fig=d1-pruefer width=0.95}
8 köşeli bir ağacın Prüfer kodu. Her karede en küçük yaprak içi boştur ve ayrıtı renklidir. Adım yaprağı siler ve komşusunu yazar. Her karenin altında şimdiye kadarki kod vardır. En sonda $78$ ayrıtı kalır.
:::

::: proposition prop:tree-code-degree (Koddaki dereceler) {lean="none: needs an invariant of the Prüfer encoder `treePrueferCode` through each removal of a leaf; the proof is long"}
$T$'nin her $v$ köşesi, $T$'nin Prüfer kodunda tam olarak $\deg v - 1$ kez görünür. Özel olarak $T$'nin yaprakları tam olarak kodda görünmeyen köşelerdir.
:::

::: proof
Bir $v$ köşesi, $v$ kalırken komşularından biri her silindiğinde yazılır. Sonunda $v$ ya kendisi silinmiştir (bir komşusu kalmış bir yaprak olarak) ya da son iki köşeden biridir (yine bir komşusu kalmıştır). Yani $v$ komşularından $\deg v - 1$ tanesini yitirmiştir ve her yitirme $v$'yi bir kez yazmıştır.
:::

## Kod çözme

Önerme geri dönmenin yolunu söyler. Silinen ilk yaprak, kodda görünmeyen en küçük köşedir ve komşusu $c_1$'dir. Silmeden sonra kodun geri kalanı daha küçük ağacın kodudur ve aynı kural yeniden uygulanır.

::: algorithm alg:pruefer (Koddan ağaca)
1. $V$, $n$ sayıdan oluşan küme ve $(c_1, \dots, c_{n-2})$ kod olsun
2. $i = 1, \dots, n - 2$ için:
3. $\quad$ $\ell$, $V$'nin $(c_i, \dots, c_{n-2})$ içinde geçmeyen en küçük elemanı olsun
4. $\quad$ $\ell c_i$ ayrıtını ekleyin ve $\ell$'yi $V$'den çıkarın
5. $V$'de kalan iki eleman arasındaki ayrıtı ekleyin
:::

::: lean alg:pruefer
:::

@fig:pruefer içinde $(6, 4, 6, 8, 4, 8)$ kodunda görünmeyen köşeler 1, 2, 3, 5 ve 7'dir, bu yüzden ilk ayrıt $16$'dır. Sonra 1 gitmiştir ve $(4, 6, 8, 4, 8)$ içinde görünmeyen en küçük köşe 2'dir, bu da $24$ ayrıtını verir. `examples/D1/pruefer` içindeki `Decode` fonksiyonu köşeleri 0'dan numaralandırır. Her köşe için, kodun geri kalanındaki yerlerinin sayısından bir fazlasını tutar. Değeri 1 olan bir köşe, kalan ağacın bir yaprağıdır:

```go file=examples/D1/pruefer/pruefer.go region=decode
deg := make([]int, n) // deg[v] = 1 + the number of times v occurs in the rest of the code
for v := range deg {
    deg[v] = 1
}
for _, v := range c {
    deg[v]++
}
var edges [][2]int
for _, v := range c {
    leaf := 0
    for deg[leaf] != 1 { // the smallest vertex that does not occur any more and is not used up
        leaf++
    }
    edges = append(edges, [2]int{leaf, v})
    deg[leaf]-- // the leaf is used up
    deg[v]--
}
u := -1
for w := range deg { // two vertices are left, and they form the last edge
    if deg[w] == 1 {
        if u < 0 {
            u = w
        } else {
            edges = append(edges, [2]int{u, w})
        }
    }
}
```

## Sayım

::: theorem thm:cayley-formula (Cayley formülü) {lean="none: Mathlib has no Cayley formula; the proof that the Prüfer code is a bijection onto the words of length n - 2 is long"}
$n \ge 2$ için $\{1, 2, \dots, n\}$ köşe kümesine sahip tam olarak $n^{n-2}$ ağaç vardır.
:::

::: proof
Kod, $n$ sayıdan oluşan bir $V$ kümesi üzerindeki ağaçlardan, $V$ üzerinde $n - 2$ uzunluğundaki kelimelere giden bir fonksiyondur. $n^{n-2}$ kelime vardır, bu yüzden fonksiyonun birebir örten olduğunu göstermek yeterlidir. Her kelimenin tek bir ağacın kodu olduğunu $n$ üzerinden tümevarımla ispatlarız. $n = 2$ için bir ağaç ve bir kelime vardır: boş kelime.

$n \ge 3$ olsun ve $c = (c_1, \dots, c_{n-2})$ bir kelime olsun. $T$, kodu $c$ olan bir ağaç olsun. @prop:tree-code-degree gereğince $T$'nin yaprakları $V$'nin $c$'de görünmeyen elemanlarıdır, bu yüzden ilk adım bu elemanların en küçüğü olan $\ell$'yi siler ve $\ell c_1$, $T$'nin bir ayrıtıdır. $V \setminus \{\ell\}$ üzerindeki $T - \ell$ ağacının kodu $(c_2, \dots, c_{n-2})$'dir. Tümevarım gereğince bu koda sahip tek bir ağaç vardır, dolayısıyla $T$, o ağaca $\ell c_1$ ayrıtı eklenmiş hâlidir. Yani en çok bir ağacın kodu $c$'dir.

Tersine, $\ell$, $V$'nin $c$ içinde görünmeyen en küçük elemanı olsun. $c$'nin $n - 2$ terimi, $V$'nin $n$ elemanı olduğundan $\ell$ vardır. Tümevarım gereğince $V \setminus \{\ell\}$ üzerinde kodu $(c_2, \dots, c_{n-2})$ olan bir $T'$ ağacı vardır. $\ell$'yi $c_1$'e bir yaprak olarak ekleyin. Sonuç olan $T$, @prop:tree-remove-leaf gereğince bir ağaçtır. $\ell$ dışındaki yaprakları, $T'$ ağacının $c_1$'den farklı yapraklarıdır, bu yüzden @prop:tree-code-degree gereğince $c$'de hiçbir yerde görünmezler ve $\ell$'den büyüktürler. Yani $T$'nin kodunun ilk adımı $\ell$'yi siler ve $c_1$'i yazar, sonraki adımlar $T'$ ağacının adımlarıdır ve $T$'nin kodu $c$'dir.
:::

Böylece $\tau(K_n) = n^{n-2}$ olur: $K_n$ çizgesinin kapsayan ağaçları tam olarak köşe kümesi üzerindeki ağaçlardır. $n = 2, \dots, 6$ için değerler $1, 3, 16, 125, 1296$'dır. Altı köşeli 1296 ağaç, @fig:trees-six içindeki altı izomorfizma sınıfına ayrılır ve bu sınıfların büyüklükleri farklıdır: yolun $6!/2 = 360$ etiketlemesi vardır, yıldızın ise yalnızca 6.

::: example ex:tree-code-run (Elle bir kod)
$n = 5$ için $(3, 3, 1)$ kodu. Kodda olmayan sayılar 2, 4, 5'tir, bu yüzden ilk ayrıt $23$'tür. $(3, 1)$ içinde $\{1, 3, 4, 5\}$ kümesinin görünmeyen en küçük sayısı 4'tür, bu yüzden sonraki ayrıt $43$'tür. $(1)$ içinde $\{1, 3, 5\}$ kümesinin görünmeyen en küçük sayısı 3'tür ve $31$ ayrıtını verir. 1 ve 5 elemanları kalır ve $15$ ayrıtını verir. Ağacın ayrıtları $23$, $34$, $13$, $15$'tir ve 3'ün derecesi, @prop:tree-code-degree önermesinin dediği gibi 3'tür.
:::

::: pitfall pit:tree-code-labels (Kod etiket ister)
Cayley formülü etiketli ağaçları sayar. $n$ köşeli ağaçların izomorfizma farkıyla sayısı çok daha küçüktür ve bunun için kapalı bir formül bilinmiyor: $n = 6$ için bu sayı 6'dır, etiketli ağaç sayısı ise $6^4 = 1296$'dır. $n^{n-2}$'yi $n!$'e bölmeyin: sınıfların büyüklükleri farklıdır.
:::

::: check chk:tree-pruefer
1. $(1, 2, 3, 4, 5)$ yolunun ve $\{1, \dots, 5\}$ üzerinde merkezi 5 olan yıldızın Prüfer kodunu bulun.
2. $\{1, \dots, 6\}$ üzerinde hangi ağacın kodu $(5, 5, 5, 5)$'tir? Hangisinin kodu $(2, 3, 4, 5)$'tir?
3. $\{1, \dots, n\}$ üzerinde kaç ağaçta 1 köşesi bir yapraktır?
:::
