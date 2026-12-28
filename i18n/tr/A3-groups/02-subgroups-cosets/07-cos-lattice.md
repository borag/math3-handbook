---
title: Alt grup kafesi
source: content/A3-groups/02-subgroups-cosets/07-cos-lattice.md
source_hash: "c167b3e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grubun alt grupları kapsama ile sıralanır ve bu sıranın resmi grubun yapısının büyük bir kısmını bir anda gösterir. @fig:cos-opening içindeki resim $D_4$ grubunun alt gruplarını bu biçimde çizer, @fig:cos-lattice-z12 içindeki resim de $\mathbb{Z}/12$ grubununkileri. Bu kısım resmi adlandırır, bir programla hesaplar ve iki alt grubun $HK$ çarpımının eleman sayısını sayar.

## Alt grupların Hasse diyagramları

::: definition def:cos-subgroup-lattice (Alt grup kafesi)
Bir $G$ grubunun **alt grup kafesi** (lattice of subgroups), $G$'nin bütün alt gruplarının kapsama ile kısmen sıralanmış kümesidir. Resmi, bu sıranın Hasse diyagramıdır (@def:hasse-diagram): her alt grup için bir düğüm vardır ve $H < K$ olup aralarında kesin olarak yer alan bir alt grup bulunmuyorsa $H$'den $K$'ye yukarı doğru bir çizgi çizilir.
:::

::: lean def:cos-subgroup-lattice
:::

İki alt grup $H$ ve $K$, bu sırada bir en büyük ortak alt sınıra sahiptir: kesişim $H \cap K$ (@prop:cos-intersection). Ayrıca bir en küçük ortak üst sınıra sahiptir: ikisinin birlikte ürettiği $\langle H \cup K \rangle$ alt grubu. Herhangi iki elemanının böyle sınırları olduğu bir kısmi sıraya kafes denir, adın nedeni budur. Aynı mertebedeki alt grupları aynı düzeye çizeriz, böylece diyagram Lagrange teoremini de gösterir: her düzey $|G|$'nin bir bölenidir.

::: example ex:cos-lattices (Dört kafes)
1. $\mathbb{Z}/12$ grubunda kafes, @thm:cos-cyclic-subgroups gereğince 12'nin bölenlerinin kafesidir (@fig:cos-lattice-z12). $\langle 4 \rangle$ ile $\langle 6 \rangle$'nın kesişimi $\langle 0 \rangle$, en küçük ortak üst sınırları ise $\langle 2 \rangle$'dir: iki bölenin en büyük ortak alt sınırı en büyük ortak bölenleri, en küçük ortak üst sınırı en küçük ortak katlarıdır.
2. $S_3$'ün altı alt grubu vardır: $\{e\}$, mertebesi 2 olan üç alt grup $\langle (1\ 2) \rangle$, $\langle (1\ 3) \rangle$, $\langle (2\ 3) \rangle$, mertebesi 3 olan dönmeler $\langle (1\ 2\ 3) \rangle$ ve $S_3$. Mertebesi 2 olan birbirinden farklı herhangi iki alt grup $S_3$'ü üretir.
3. $D_4$'ün on alt grubu vardır ve @fig:cos-opening içindeki resimde çizilmiştir: mertebesi 2 olan beş, mertebesi 4 olan üç alt grup, aşikâr grup ve $D_4$.
4. $Q_8$'in altı alt grubu vardır (@fig:cos-q8-lattice). Mertebesi 2 olan tek elemanı $-1$'dir, bu yüzden $\{1, -1\}$ mertebesi 2 olan tek alt grubudur. $\langle i \rangle$, $\langle j \rangle$ ve $\langle k \rangle$ alt gruplarının her birinin mertebesi 4'tür ve $-1$'i içerir.
:::

::: figure fig:cos-q8-lattice {fig=a3-cos-q8-lattice width=0.6}
Kuaterniyon grubu $Q_8$'in altı alt grubu. $\{1\}$ dışındaki her alt grup $-1$'i içerir.
:::

$D_4$ ve $Q_8$ kafesleri farklıdır, oysa iki grubun da mertebesi 8'dir ve ikisi de değişmeli değildir. Bir izomorfizma alt grupları alt gruplara götürür ve kapsamayı korur, bu yüzden izomorf grupların kafesleri aynı biçimdedir. Kafes, Bölüm 1'deki anlamda bir değişmez daha verir.

## Bütün alt grupları hesaplamak

Küçük bir grup için bir program bütün alt grupları listeleyebilir. Her $K$ alt grubu sonlu sayıda $g_1, \dots, g_m$ elemanıyla üretilir ve şu zincir boyunca elde edilir:
$$ \{e\} \le \langle g_1 \rangle \le \langle g_1, g_2 \rangle \le \dots \le \langle g_1, \dots, g_m \rangle = K , $$
Bu zincirde her adım bir eleman ekler. Bu yüzden $\{e\}$ ile başlarız ve o ana kadar bulunan her $H$ alt grubundan, $H$'nin dışındaki her $g$ için @alg:cos-closure algoritmasıyla $\langle H \cup \{g\} \rangle$ oluştururuz.

::: algorithm alg:cos-all-subgroups (Sonlu bir grubun bütün alt grupları)
1. $\{e\}$'yi bir $L$ listesine koyun
2. $L$'nin her $H$ alt grubu için, sırayla
3. | $G$'nin $H$ içinde olmayan her $g$ elemanı için
4. | | @alg:cos-closure algoritmasıyla $K = \langle H \cup \{g\} \rangle$ alt grubunu hesaplayın
5. | | $K$, $L$'de yoksa onu $L$'nin sonuna ekleyin
6. $L$'yi döndürün
:::

```go file=examples/A3/subgroups/subgroups.go region=all
seen := map[string]bool{"0": true}
subs := [][]int{{0}}
for next := 0; next < len(subs); next++ {
    h := subs[next]
    for g := 0; g < n; g++ {
        if slices.Contains(h, g) {
            continue
        }
        k := Generated(t, append(slices.Clone(h), g))
        if !seen[Key(k)] {
            seen[Key(k)] = true
            subs = append(subs, k)
        }
    }
}
```

Paket bir alt grubu elemanlarının sıralı listesiyle adlandırır, bu yüzden aynı kümeyi veren iki kapanış bir kez sayılır. Testleri şu sayıları kontrol eder:

| Grup | Mertebe | Alt gruplar | Alt grupların mertebeleri |
| --- | --- | --- | --- |
| $\mathbb{Z}/12$ | 12 | 6 | 1, 2, 3, 4, 6, 12 |
| $S_3$ | 6 | 6 | 1, 2, 2, 2, 3, 6 |
| $D_4$ | 8 | 10 | 1, mertebesi 2 olan beş, mertebesi 4 olan üç, 8 |
| $Q_8$ | 8 | 6 | 1, 2, 4, 4, 4, 8 |
| $A_4$ | 12 | 10 | 1, mertebesi 2 olan üç, mertebesi 3 olan dört, 4, 12 |

Yöntem büyük gruplar için yavaştır, çünkü her alt grup ve eleman ikilisi için bir kapanış oluşturur. Mertebesi birkaç yüze kadar olan gruplar için hızlıdır. @exr:cos-subgroups-s4 alıştırması yöntemi $S_4$ üzerinde çalıştırır.

## İki alt grubun çarpımı

$G$'nin $H$ ve $K$ alt grupları için $HK = \{hk : h \in H, k \in K\}$ olsun.

::: proposition prop:cos-product-formula (Çarpım formülü)
$H$ ve $K$, bir grubun sonlu alt grupları olsun. O zaman
$$ |HK| = \frac{|H| \, |K|}{|H \cap K|} . $$ {#eq:cos-product-formula}
:::

::: proof
$HK$ kümesi, $h$ elemanı $H$'de değişirken $hK$ sol yan kümelerinin birleşimidir. Bunların her birinin $|K|$ elemanı vardır ve herhangi ikisi ya eşittir ya da ayrıktır. $H$'nin $h$, $h'$ elemanları için @prop:cos-cosets-partition gereğince ancak ve ancak $h^{-1}h' \in K$ ise $hK = h'K$ olur. $h^{-1}h'$ her zaman $H$'de bulunduğundan bu, ancak ve ancak $h^{-1}h' \in H \cap K$ ise, yani $h$ ve $h'$, $H \cap K$'nin $H$ içindeki aynı sol yan kümesinde bulunuyorsa olur. Böylece farklı $hK$ yan kümelerinin sayısı $[H : H \cap K] = |H|/|H \cap K|$ olur ve $|HK| = |K| \cdot |H|/|H \cap K|$ bulunur.
:::

$HK$ kümesi bir alt grup olmak zorunda değildir. $S_3$ içinde $H = \langle (1\ 2) \rangle$ ve $K = \langle (1\ 3) \rangle$ olsun. O zaman $H \cap K = \{e\}$ ve formül $|HK| = 2 \cdot 2/1 = 4$ verir. Gerçekten $HK = \{e, (1\ 2), (1\ 3), (1\ 3\ 2)\}$ olur. 4, 6'yı bölmediği için $HK$ bir alt grup değildir. Formül hızlı bir sınır da verir: mertebesi 8 olan bir grupta mertebesi 4 olan iki alt grup en az $4 \cdot 4/8 = 2$ elemanda kesişir, $D_4$'ün mertebesi 4 olan üç alt grubunun yaptığı gibi.

::: check chk:cos-lattice
1. $\mathbb{Z}/8$ ve $V_4$ gruplarının alt grup kafeslerini çizin.
2. $D_4$ içinde $\langle s \rangle$ ile $\langle r^2 s \rangle$'nin en küçük ortak üst sınırı nedir? $\langle s \rangle$ ile $\langle rs \rangle$'nin en küçük ortak üst sınırı nedir?
3. $\mathbb{Z}/12$ içinde $H = \langle 4 \rangle$ ve $K = \langle 6 \rangle$ için $|H + K|$ değerini çarpım formülüyle bulun ve $H + K$ kümesini listeleyin.
:::
