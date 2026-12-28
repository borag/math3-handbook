---
title: En büyük akış en küçük kesim teoremi
source: content/D12-algorithms/09-network-flows/04-flw-mfmc.md
source_hash: "bc703f05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ford-Fulkerson yöntemi durduğunda, artık ağda $s$'den $t$'ye giden bir yol yoktur. $s$'nin $N_f$ içinde hâlâ ulaşabildiği köşeler bir kesimin bir tarafını oluşturur ve bu kesim doludur. Bu tek gözlem, bölümün ana teoremini ispatlar.

## Teorem

Kapasiteler hangi gerçek sayılar olursa olsun bir en büyük akış vardır. Akışlar, ikililer üzerindeki fonksiyonların $\mathbb{R}^{n^2}$ uzayında kapalı ve sınırlı bir küme oluşturur, çünkü @def:flw-flow içindeki koşullar sonlu sayıda eşitsizlik ve denklemdir. $|f|$ değeri bu küme üzerinde sürekli bir fonksiyondur, bu yüzden en büyük değerine ulaşır. Bu değerin bir kesimin en küçük kapasitesi olduğunu söyleyen teoreme **en büyük akış en küçük kesim teoremi** (max-flow min-cut theorem) denir.

::: theorem thm:flw-max-flow-min-cut (En büyük akış en küçük kesim) {lean="none: this library has only some of the implications, not that a maximum flow has a cut of the same value"}
Bir $N$ ağındaki bir $f$ akışı için şu üç koşul denktir.

1. $f$ bir en büyük akıştır.
2. $N_f$ artık ağında $s$'den $t$'ye giden bir yol yoktur.
3. $|f| = c(S, T)$ olan bir $(S, T)$ kesimi vardır.

Özellikle, bir akışın en büyük değeri bir kesimin en küçük kapasitesine eşittir.
:::

::: proof
1'den 2 çıkar. $N_f$ içinde $s$'den $t$'ye giden bir yol olsaydı, @prop:flw-augment gereğince bu yol boyunca artırmak daha büyük değerli bir akış verirdi. O zaman $f$ bir en büyük akış olmazdı.

2'den 3 çıkar. $S$, $s$'nin $N_f$ içinde ulaştığı köşelerin kümesi olsun ve $T = V \setminus S$ alalım. O zaman $s \in S$ olur, 2'den dolayı da $t \in T$ olur, yani $(S, T)$ bir kesimdir. $u \in S$ ve $v \in T$ alalım. O zaman $(u, v)$, $N_f$ ağının bir yayı değildir, yoksa $s$, $v$'ye ulaşırdı. Dolayısıyla
$$0 = c_f(u, v) = \bigl( c(u, v) - f(u, v) \bigr) + f(v, u).$$
Toplamdaki iki terim de en az 0'dır, bu yüzden ikisi de 0'dır: $f(u, v) = c(u, v)$ ve $f(v, u) = 0$. @lem:flw-cut-flow gereğince $|f| = f(S, T) - f(T, S) = c(S, T) - 0$ olur.

3'ten 1 çıkar. Bu tam olarak @prop:flw-weak-duality önermesidir.

Son iddia için bir en büyük akış $f$ alalım. 1 ve 3'ten dolayı kapasitesi $|f|$ olan bir kesim vardır ve @prop:flw-weak-duality gereğince hiçbir kesimin kapasitesi bundan küçük değildir.
:::

“2'den 3 çıkar” ispatı bir algoritmadır. Bir akışın artırıcı yolu kalmadığında, $N_f$ içinde yapılan tek bir arama bir en küçük kesim verir.

::: algorithm alg:flw-min-cut (Bir en büyük akıştan bir en küçük kesim)
Girdi: bir $N$ ağı ve bir en büyük akış $f$.

1. $N_f$ içinde $s$'den başlayarak genişlik öncelikli ya da derinlik öncelikli arama yapın
2. $S$ ulaşılan köşelerin kümesi ve $T = V \setminus S$ olsun
3. $(S, T)$ kesimini döndürün
:::

Arama $O(n + m)$ adım sürer. Go'da `MinCut`, pozitif artık kapasiteli yaylar üzerinde genişlik öncelikli arama yapan `Distances` fonksiyonunu çağırır ve uzaklığı sonlu olan her köşeyi $s$'nin tarafına koyar.

```go file=examples/D12/flow/mincut.go region=min-cut
dist := g.Distances(s)
side := make([]bool, g.N())
for v, d := range dist {
    side[v] = d >= 0 // reachable from s in the residual network
}
return side
```

@fig:flw-opening içindeki akış için $s$'den başlayan arama $a$, $b$ ve $d$'ye ulaşır. Orada durur, çünkü $ac$, $dc$ ve $df$ yayları doludur ve dışarıdan $\{s, a, b, d\}$ içine akışlı hiçbir yay girmez. Böylece kesim, resimdeki gölgeli kesimdir ve kapasitesi 13'tür. Go paketinin testleri, 500 rastgele ağda bu kesimin `CutCapacity` değerinin akışın değerine eşit olduğunu ve bütün alt kümelerin taranmasıyla bulunan hiçbir kesimin daha küçük olmadığını kontrol eder.

## Tam değerli akışlar

Kapasiteler tam sayı olduğunda Ford-Fulkerson yöntemi, @prop:flw-ford-fulkerson-integer gereğince tam değerli bir akışta durur ve teorem bu akışın en büyük olduğunu gösterir. Bu sonuca **tam değerlilik teoremi** (integrality theorem) denir. Akışların eşlemeler ve yollar gibi tam nesnelerle ilgili problemleri çözmesinin nedeni budur.

::: theorem thm:flw-integrality (Tam değerlilik) {lean="none: the proof needs the integer case of the Ford-Fulkerson method, which this library has not stated yet"}
$N$'nin bütün kapasiteleri tam sayı ise, $N$'nin her $f(u, v)$ değeri tam sayı olan bir en büyük akışı vardır ve en büyük değer bir tam sayıdır. Ford-Fulkerson yöntemi, artırıcı yolların nasıl seçildiğinden bağımsız olarak böyle bir akış bulur.
:::

::: proof
@prop:flw-ford-fulkerson-integer gereğince yöntem tam değerli bir $f$ akışında durur. Durur, çünkü $N_f$ içinde $s$'den $t$'ye giden bir yol yoktur. Dolayısıyla @thm:flw-max-flow-min-cut gereğince $f$ bir en büyük akıştır.
:::

Teorem, her en büyük akışın tam değerli olduğunu söylemez. $sa$, $ab$, $ac$, $bt$ ve $ct$ yaylarını alın ve hepsinin kapasitesi 1 olsun. $sa$ üzerinde 1, diğer dört yay üzerinde $\frac12$ olan akışın değeri, en büyük değer olan 1'dir ama tam değerli değildir. Teorem yalnızca tam değerli bir en büyük akışın var olduğunu ve yöntemin onu bulduğunu söyler.

Rasyonel kapasiteler tam sayılara indirgenir. Bütün kapasiteleri ortak bir $D$ paydasıyla çarpın, bir en büyük akış bulun ve onu $D$'ye bölün. Böylece yöntem rasyonel kapasitelerde de durur. İrrasyonel kapasitelerde durmayabilir. L. R. Ford ve D. R. Fulkerson, irrasyonel kapasiteli bir ağ ve yöntemin sonsuza kadar çalıştığı bir artırıcı yol seçimi verdi [@ford1962]. Daha kötüsü, akışların değerleri yakınsar ama en büyük değerin altında bir limite yakınsar. U. Zwick bu davranışı gösteren en küçük ağları buldu [@zwick1995]. @sec:flw-edmonds-karp kısmındaki kural bu sorunu önler: en kısa yollar seçilirse yöntem, bütün gerçek kapasiteler için en çok $nm$ artırmadan sonra durur.

## İspatın sonuçları

@prop:flw-weak-duality gereğince her en büyük akış, her en küçük kesimin ileri yaylarını doldurur ve geri yaylarını boş bırakır. @alg:flw-min-cut ile bulunan kesim, bütün en küçük kesimler arasında en küçük $S$ tarafına sahiptir (@exr:flw-min-cut-from-flow). Aynı kapasiteli bir akış ve bir kesim kısa bir sertifika oluşturur ve bunu herkes $O(n + m)$ adımda kontrol edebilir.

::: check chk:flw-mfmc
1. “2'den 3 çıkar” ispatında $t \notin S$ neden doğrudur?
2. Bir ağın kapasiteleri tam sayıdır ve en büyük akışının değeri $7.5$'tir. Bu neden olanaksızdır?
3. @fig:flw-augment içindeki ağın bütün en küçük kesimlerini bulun.
:::
