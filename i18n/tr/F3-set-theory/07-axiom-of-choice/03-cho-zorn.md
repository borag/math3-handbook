---
title: Zorn lemması
source: content/F3-set-theory/07-axiom-of-choice/03-cho-zorn.md
source_hash: "b4ac22c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cebirde seçimi kullanan ispatların çoğu bir iyi sıralama kurmaz. Maksimal bir nesne alır: maksimal bir ideal, maksimal bir bağımsız küme, bir sıralamanın maksimal bir genişlemesi. Zorn lemması böyle nesneleri verir. Önce, bir sıralamanın tam olduğu alt kümelere ad verelim.

::: definition def:cho-chain (Zincir)
$(P, \le)$ kısmi sıralı bir küme olsun. $P$ içinde bir **zincir** (chain), tüm $x, y \in C$ için $x \le y$ ya da $y \le x$ olan bir $C \subseteq P$ alt kümesidir.
:::

::: lean def:cho-chain
:::

Boş küme bir zincirdir, bir elemanlı her küme de öyledir. Tam bir sıralamada her alt küme bir zincirdir. @fig:cho-chain, $\{1, 2, 3\}$ kümesinin alt kümelerinde bir zinciri ve onun iki üst sınırını gösteriyor.

::: figure fig:cho-chain {fig=f3-cho-chain width=0.55}
$\{1, 2, 3\}$ kümesinin alt kümeleri, kapsama ile sıralanmış. $\emptyset \subseteq \{1\} \subseteq \{1, 2\}$ zinciri renklidir. Üst sınırları halkayla işaretli $\{1, 2\}$ ve $\{1, 2, 3\}$'tür. En büyük eleman tek maksimal elemandır.
:::

::: theorem thm:cho-zorn (Zorn lemması)
Seçim aksiyomunu varsayın. $(P, \le)$, her zincirinin bir üst sınırı olan kısmi sıralı bir küme olsun. O zaman $P$'nin bir maksimal elemanı vardır.
:::

Bu önermeye **Zorn lemması** (Zorn's lemma) diyoruz. A2, Bölüm 1 onu bir aksiyom olarak kullandı. Boş zincirin de bir üst sınırı vardır, bu yüzden hipotez $P$'yi boş olmayan bir küme yapar.

::: proof
$P$'nin maksimal elemanı olmadığını varsayın. $C$ bir zincir olsun ve $u$, $C$'nin bir üst sınırı olsun. $u$ maksimal olmadığı için $u < v$ olan bir $v$ vardır ve $v$, $C$'nin kesin bir üst sınırıdır: her $c \in C$ için $c < v$. Böylece her $C$ zinciri için, $C$'nin kesin üst sınırlarından oluşan $U(C)$ kümesi boş değildir.

$g$, $P$'nin boş olmayan alt kümeleri için bir seçim fonksiyonu olsun. $\{x_\beta : \beta < \alpha\}$ bir zincir olduğu sürece, sonlu ötesi özyineleme ile $x_\alpha = g(U(\{x_\beta : \beta < \alpha\}))$ tanımlayalım. $\alpha$ üzerinde tümevarımla bu küme her zaman bir zincirdir: her $x_\alpha$, öncekilerin kesin bir üst sınırıdır, yani $\beta < \gamma$ için $x_\beta < x_\gamma$. Böylece özyineleme hiç durmaz ve $\alpha \mapsto x_\alpha$ bire birdir. Bu fonksiyonun $h(P)$ Hartogs sayısına kısıtlaması, $h(P)$'den $P$'ye bire bir bir fonksiyondur ve bu, @thm:crd-hartogs ile çelişir.
:::

::: lean thm:cho-zorn
:::

@fig:cho-zorn-proof ispattaki tırmanışı gösteriyor. Bu, @thm:cho-well-ordering ispatının başka bir kılıkta hâlidir: bir seçim fonksiyonu bütün seçimleri yapar, özyineleme onları izler ve Hartogs teoremi tırmanışı durdurur.

::: figure fig:cho-zorn-proof {fig=f3-cho-zorn-proof width=0.75}
@thm:cho-zorn ispatındaki tırmanış. Her $x_\alpha$, kendinden önceki noktaların kesin bir üst sınırıdır. $\omega$'da $x_n$ noktaları bir zincir oluşturur ve $x_\omega$ hepsinin üstünde yer alır. $P$'nin maksimal elemanı olmasaydı, tırmanış $h(P)$'nin altındaki bütün ordinallerden geçerek sürerdi.
:::

Zorn lemmasını kullanmak için her zincirin bir üst sınırı olduğunu kontrol edersiniz. Kapsama ile sıralanmış bir küme ailesinde olağan aday, zincirin birleşimidir. Sonra bir maksimal elemanın istediğiniz nesne olduğunu gösterirsiniz. Sonlu bir kısmi sıralı küme için seçime gerek yoktur: aşağıdaki algoritma noktaları bir sırayla okur ve o ana kadar tuttuğu bütün noktalarla karşılaştırılabilen her noktayı tutar.

::: algorithm alg:cho-maximal-chain (Sonlu bir kısmi sıralı kümenin maksimal zinciri)
1. girdi: sonlu bir kısmi sıralı küme $(P, \le)$
2. $P$'nin noktalarını $p_1, \dots, p_n$ diye sıralayın
3. $C = \emptyset$ olsun
4. $i = 1, \dots, n$ için: $p_i$, $C$'nin her noktasıyla karşılaştırılabiliyorsa $p_i$'yi $C$'ye ekleyin
5. $C$'yi döndürün
:::

Sonuç bir zincirdir, çünkü eklenen her nokta öncekilerle karşılaştırılabilir. Zincir maksimaldir: döngünün reddettiği bir $p_i$ noktası, $i$ adımında $C$'nin bir noktasıyla karşılaştırılamaz ve o nokta $C$ içinde kalır. `examples/F3/zorn` paketi noktaları, Kısım 7.5'teki @alg:cho-linear-extension algoritmasının verdiği bir doğrusal genişlemenin sırasıyla okur:

```go file=examples/F3/zorn/zorn.go region=chain
var chain []int
for _, x := range LinearExtension(p) {
    ok := true
    for _, c := range chain {
        if !p.Comparable(x, c) {
            ok = false // x is not comparable to a point kept
            break
        }
    }
    if ok {
        chain = append(chain, x)
    }
}
return chain
```

Sonsuz bir kısmi sıralı kümede aynı döngü $P$'nin bir iyi sıralaması üzerinde çalışır ve iyi sıralama seçim gerektirir. Bu, Kısım 7.5'teki Hausdorff maksimallik ilkesidir.

::: check chk:cho-zorn
1. Bölünebilmeyle sıralanmış $\{2, 3, 4, 5, 6, 7, 8, 9\}$ kümesinin maksimal elemanlarını bulun. Üç elemanlı bir zincir verin.
2. Olağan sıralamasıyla $\omega$ içinde her zincir bir doğal sayı kümesidir. Hangi zincirlerin $\omega$ içinde bir üst sınırı vardır? Zorn lemması neden uygulanmaz?
3. $P$, $\omega$'nın sonlu alt kümelerinin kapsama ile sıralanmış kümesi olsun. Zorn lemmasının hangi hipotezi sağlanmaz?
:::
