---
title: Mostowski çöküşü
source: content/F3-set-theory/04-transfinite-recursion/06-tfr-mostowski.md
source_hash: "1cedb33e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her iyi sıralama bir ordinale izomorftur (@thm:wo-ordinal-type). Bu yüzden geçişken kümeler üzerindeki elemanlık bağıntısı, bütün iyi sıralamaların bir modelidir. Bu kısım sonucu iyi sıralamalardan iyi temelli bağıntılara genişletir. Noktalarını öncülleriyle birbirinden ayıran her iyi temelli bağıntı, bir geçişken küme üzerindeki elemanlık bağıntısına izomorftur.

## Genişlemeli bağıntılar

Bir geçişken $T$ kümesi üzerindeki elemanlık bağıntısının, genişleme aksiyomundan çıkan bir özelliği vardır. $x \in T$ için $x$'in $\in$ altındaki öncülleri $x$'in elemanlarıdır, yani $\operatorname{pred}_\in(x) = x$. Öncülleri aynı olan iki nokta eşit kümelerdir.

::: definition def:tfr-extensional (Genişlemeli bağıntı)
Bir $A$ kümesi üzerindeki bir $R$ bağıntısı, her $x, y \in A$ için $\operatorname{pred}_R(x) = \operatorname{pred}_R(y)$ olması $x = y$ olmasını gerektiriyorsa *genişlemeli* (extensional) bir bağıntıdır.
:::

::: lean def:tfr-extensional
:::

::: example ex:tfr-extensional-examples (Genişlemeli ya da değil)
1. Geçişken bir küme üzerindeki elemanlık bağıntısı, genişleme aksiyomu gereğince genişlemelidir.
2. Bir iyi sıralama genişlemelidir. $x < y$ ise $x$, $y$'nin bir öncülüdür ama $x$'in öncülü değildir.
3. $A = \{\emptyset, \{\{\emptyset\}\}\}$ kümesi üzerindeki elemanlık bağıntısı genişlemeli değildir. $\{\emptyset\} \notin A$ olduğundan iki elemanın da $A$ içinde öncülü yoktur. $A$ kümesi geçişken değildir.
4. $\{a, b, c\}$ üzerinde $a \mathrel{R} c$ ve $b \mathrel{R} c$ ile verilen bağıntı genişlemeli değildir: $a$ ve $b$'nin ikisinin de öncülü yoktur.
:::

## Çöküş

::: theorem thm:tfr-mostowski (Mostowski çöküşü)
$R$, bir $A$ kümesi üzerinde iyi temelli ve genişlemeli bir bağıntı olsun. Şu koşulu sağlayan tek bir geçişken $T$ kümesi ve tek bir $\pi : A \to T$ birebir örten fonksiyonu vardır:
$$ y \mathrel{R} x \iff \pi(y) \in \pi(x) \quad \text{şu değerlerin her biri için: } x, y \in A . $$
Bu fonksiyon $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$ özyinelemesiyle verilir.
:::

::: lean thm:tfr-mostowski
:::

$\pi$ fonksiyonuna $(A, R)$'nin **Mostowski çöküşü** (Mostowski collapse) denir; $T$ ise $R$'nin çöktüğü geçişken kümedir. @fig:tfr-mostowski içindeki resim çöküşü beş noktalı bir bağıntı için hesaplar.

::: figure fig:tfr-mostowski {fig=f3-tfr-mostowski width=0.75}
Solda: $y \mathrel{R} x$ olduğunda $y$'den $x$'e bir okla gösterilen, genişlemeli ve iyi temelli bir $R$ bağıntısı. Sağda, renkli: bağıntının çöküşü. $a$ noktasının öncülü yoktur ve $0 = \emptyset$'ye gider. Sonra $b$, $\{0\} = 1$'e, $c$, $\{1\}$'e, $d$, $\{0, 1\} = 2$'ye ve $e$, $\{\{1\}, 2\}$'ye gider. Sağda her ok $\in$ anlamına gelir.
:::

::: proof
$G(x, g) = \operatorname{ran} g$ alınırsa @thm:tfr-recursion-wf gereğince $A$ üzerinde $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$ koşulunu sağlayan tek bir $\pi$ fonksiyonu vardır. $T = \pi[A]$ olsun; bu, değiştirme aksiyomu gereğince bir kümedir.

*$T$ geçişkendir.* $\pi(x) \in T$ kümesinin bir elemanı, bir $y \mathrel{R} x$ için $\pi(y)$'dir ve $\pi(y) \in T$'dir.

*$\pi$, $T$ üzerine örtendir*; bu, $T$'nin tanımından çıkar.

*$y \mathrel{R} x$ ise $\pi(y) \in \pi(x)$*; bu, $\pi$'nin tanımından çıkar.

İspatın geri kalanı $R$'nin genişlemeli olduğunu kullanır: $\pi$ birebirdir, $\pi(y) \in \pi(x)$ ise $y \mathrel{R} x$'tir ve $T$ ile $\pi$ tektir. Bunları @exr:tfr-mostowski-proof alıştırmasında @prop:tfr-well-founded-induction ile ispatlayacaksınız.
:::

Genişlemelilik olmadan da özyineleme $\pi$'yi tanımlar ve $T = \pi[A]$ yine geçişken bir kümedir. Ama $\pi$'nin birebir olması gerekmez. @fig:tfr-non-extensional içindeki resim en küçük örneği gösterir.

::: figure fig:tfr-non-extensional {fig=f3-tfr-non-extensional width=0.62}
Genişlemeli olmayan iyi temelli bir bağıntı. $a$ ve $b$ noktalarının öncülleri aynıdır: ikisinin de öncülü yoktur. Bu yüzden çöküş ikisini de $\emptyset$'ye gönderir ve $c$'yi $\{\emptyset\}$'ye gönderir. Çöküş birebir değildir: $c$'nin iki öncülü vardır ama $\{\emptyset\}$'nin tek bir elemanı vardır.
:::

::: example ex:tfr-collapse-well-order (Bir iyi sıralamanın çöküşü)
$(W, <)$ bir iyi sıralama olsun. İyi temelli ve genişlemelidir, bu yüzden geçişken bir $T$ kümesi üzerine bir $\pi$ çöküşü vardır. $\pi$, $(W, <)$'den $(T, \in)$ üzerine bir izomorfizma olduğundan $T$ kümesi $\in$ ile iyi sıralıdır, yani bir ordinaldir: $W$'nin sıra tipidir. Bu, @thm:wo-ordinal-type için ikinci bir ispattır. $\pi(x) = \{\pi(y) : y < x\}$ formülü, bir noktanın ordinalinin, altındaki noktaların ordinallerinin kümesi olduğunu söyler.
:::

## Çöküşü hesaplamak

Sonlu bir bağıntı için çöküş sonlu bir hesaptır. $\pi(x)$ görüntüsü kalıtsal sonlu bir kümedir ve onu @sec:zfc-hereditarily-finite içindeki Ackermann koduyla saklarız: birbirinden farklı kümelerden oluşan bir $\{s_1, \dots, s_k\}$ kümesinin kodu $2^{c(s_1)} + \dots + 2^{c(s_k)}$ sayısıdır. Program noktaları rank sırasına göre alır. Böylece $x$'e geldiğinde $x$'in öncüllerinin kodları bilinir.

::: algorithm alg:tfr-collapse (Kodlar olarak Mostowski çöküşü)
1. @alg:tfr-rank algoritmasıyla rankları hesaplayın; bir döngü varsa durun
2. artan rank sırasıyla her $x$ noktası için:
3. $\quad$ $c = 0$ olsun; bu, $\emptyset$'nin kodudur
4. $\quad$ $x$'in her $y$ öncülü için: $c$'nin $c(\pi(y))$ numaralı bitini 1 yapın
5. $\quad$ $c(\pi(x)) = c$ olsun
6. kodları döndürün; $R$ ancak ve ancak kodlar birbirinden farklıysa genişlemelidir
:::

```go file=examples/F3/wf/wf.go region=collapse
for _, x := range order { // increasing rank
    c := new(big.Int) // the code of the empty set
    for _, y := range r.Pred[x] {
        if !pi[y].IsInt64() || pi[y].Int64() >= 1<<24 {
            return nil, ErrTooLarge
        }
        c.SetBit(c, int(pi[y].Int64()), 1) // add the member pi(y)
    }
    pi[x] = c
}
```

Bir biti iki kez 1 yapmak hiçbir şeyi değiştirmez. Bu yüzden görüntüleri aynı olan iki öncül, @fig:tfr-non-extensional içindeki gibi tek bir eleman verir. @fig:tfr-mostowski içindeki bağıntı için kodlar $0, 1, 2, 3$ ve $2^2 + 2^3 = 12$'dir. Testler, kodu $2^{16}$'dan küçük her geçişken küme üzerindeki elemanlık bağıntısını alır ve çöküşün elemanlarının kodlarını geri verdiğini kontrol eder. Geçişken bir küme üzerindeki $\in$ bağıntısının çöküşü birim fonksiyondur. Testler ayrıca rastgele bağıntılarda, kodların ancak ve ancak bağıntı genişlemeliyse birbirinden farklı olduğunu kontrol eder.

## Çöküş neden önemlidir

Teorem, bir küme üzerindeki iyi temelli ve genişlemeli her bağıntının, izomorfizma farkıyla, bir geçişken küme üzerindeki elemanlık bağıntısı olduğunu söyler. Küme teorisinin modellerinin incelenmesine bu biçimiyle girer. $\in$ yerine iyi temelli ve genişlemeli bir bağıntı taşıyan bir model, gerçek $\in$ bağıntısını taşıyan bir geçişken kümeyle değiştirilebilir. Mathlib'de Mostowski çöküşü yoktur; onun yerine neyin bulunduğunu Kısım 4.7 söyler.

::: check chk:tfr-mostowski
1. $\{a, b, c\}$ üzerinde $a \mathrel{R} b$, $a \mathrel{R} c$ ve $b \mathrel{R} c$ ile verilen bağıntı genişlemeli midir? Çöküşünü hesaplayın.
2. $\{a, b, c, d\}$ üzerinde $a \mathrel{R} b$, $b \mathrel{R} c$ ve $a \mathrel{R} d$ ile verilen bağıntının çöküşünü hesaplayın. Çöküş birebir midir?
3. $R$ genişlemeli olmasa bile bir çöküşün görüntüsü neden her zaman geçişken bir kümedir?
:::
