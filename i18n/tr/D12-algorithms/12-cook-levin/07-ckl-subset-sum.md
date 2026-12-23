---
title: Alt küme toplamı, sırt çantası ve parçalama
source: content/D12-algorithms/12-cook-levin/07-ckl-subset-sum.md
source_hash: "f87bbf33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Düzenek olarak basamaklar

Bölüm 8'deki [[subset-sum-problem|alt küme toplamı problemi]], $a_1, \dots, a_k$ pozitif tam sayılarının bazılarının toplamının $t$ olup olmadığını sorar. Bu problemin düzenekleri basamaklardır. 3-SAT'tan indirgeme sayıları 10 tabanında yazar: her değişken için bir basamak, her tümce için bir basamak kullanır. $\varphi$ formülünün değişkenleri $x_1, \dots, x_n$, tümceleri $C_1, \dots, C_m$ olsun.

1. Her $x_i$ değişkeni için iki sayı vardır: $x_i = 1$ için $y_i$, $x_i = 0$ için $z_i$. İkisinin de $x_i$ basamağında 1 vardır. Ayrıca $y_i$ sayısının, $x_i$ içeren her tümcenin basamağında 1 vardır. $z_i$ sayısının ise $\neg x_i$ içeren her tümcenin basamağında 1 vardır.
2. Her $C_j$ tümcesi için iki aylak sayı vardır: $g_j$ ve $h_j$. Bunların $C_j$ basamağında 1 vardır.
3. $t$ hedefinin her değişken basamağında 1, her tümce basamağında 3 vardır.

Diğer bütün basamaklar 0'dır. Her basamakta en çok beş sayının basamağı 1'dir: bir değişken için iki sayı, bir tümce için üç literal ve iki aylak sayı. Bu yüzden bu sayıların hiçbir toplamında bir basamaktan sonrakine elde olmaz ve bir toplam ancak ve ancak her basamakta $t$'ye eşitse $t$'ye eşittir. @fig:ckl-subset-sum içindeki resim, çalışılan örneğin ilk iki tümcesi için sayıları gösterir.

::: figure fig:ckl-subset-sum {fig=d12-ckl-subset-sum width=0.85}
$C_1 = (x_1 \vee \neg x_2 \vee x_3)$ ve $C_2 = (\neg x_1 \vee x_2 \vee x_3)$ için sayılar; her değişken ve her tümce için bir basamak. $x_1 = x_2 = 1$ ve $x_3 = 0$ için vurgulanan satırlar, dört aylak sayıyla birlikte, 11133 hedefini verecek biçimde toplanır.
:::

::: theorem thm:ckl-subset-sum (Alt küme toplamı NP-tamdır) {lean="none: the proof is a reduction from 3-SAT with numbers written digit by digit, and it is long"}
$\varphi$ ancak ve ancak yukarıdaki sayıların bazılarının toplamı $t$ ise sağlanabilirdir. Dolayısıyla SUBSET-SUM NP-tamdır.
:::

::: proof
SUBSET-SUM, Bölüm 11'e göre NP içindedir. Bir atama $\varphi$'yi sağlasın. $x_i = 1$ ise $y_i$'yi, $x_i = 0$ ise $z_i$'yi seçin. O zaman her değişken basamağının toplamı 1 olur. $C_j$ basamağının toplamı, $C_j$ içindeki doğru literallerin sayısına eşittir ve bu sayı 1, 2 ya da 3'tür. 3'e ulaşmak için $C_j$'nin aylak sayılarından 2, 1 ya da 0 tanesini ekleyin.

Tersine, bu sayılardan oluşan bir kümenin toplamı $t$ olsun. Elde olmadığı için her basamağın toplamı $t$'nin verdiği toplamdır. $x_i$ basamağının toplamı 1'dir, bu yüzden küme $y_i$ ile $z_i$'den tek birini içerir ve bu bir atama tanımlar. $C_j$ basamağının toplamı 3'tür ve aylak sayılar bunun en çok 2'sini verir. Dolayısıyla seçilen $y_i$ ya da $z_i$ sayılarından en az birinin $C_j$ basamağında 1 vardır. Bu da atamanın $C_j$'nin bir literalini doğru yaptığı anlamına gelir.

Her biri $n + m$ basamaklı $2n + 2m$ sayı vardır. Bu yüzden örneğin $O((n + m)^2)$ basamağı vardır ve polinom zamanda yazılır.
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-subset-sum
n, m := f.N, len(f.Clauses)
pow := make([]int64, n+m) // the clause j has the digit j, the variable i the digit m+i
pow[0] = 1
for d := 1; d < n+m; d++ {
    pow[d] = 10 * pow[d-1]
}
var nums []int64
var target int64
for i := range n {
    yes, no := pow[m+i], pow[m+i] // x_i true, x_i false
    for j, c := range f.Clauses {
        for _, l := range c {
            if l == Pos(i) {
                yes += pow[j]
            }
            if l == Neg(i) {
                no += pow[j]
            }
        }
    }
    nums = append(nums, yes, no)
    target += pow[m+i]
}
for j := range m {
    nums = append(nums, pow[j], pow[j]) // two slack numbers for each clause
    target += 3 * pow[j]
}
return nums, target
```

Testler indirgemeyi, bütün alt kümeler üzerinde bir arama ile kontrol eder. Hedefin büyüklüğüne dikkat edin: $n + m$ basamağı vardır, yani $t \ge 10^{n+m-1}$. Bu örneklerde Bölüm 8'deki tablo, $O(kt)$ adımla, üstel zaman alır. Bu yüzden @thm:ckl-subset-sum, [[pseudo-polynomial-time|sözde polinom]] algoritmayla (@def:dyp-pseudo-polynomial) çelişmez. Zorluk, çok basamaklı sayılar ister. Sayılar birli düzende yazılırsa ya da $k$'nin bir polinomuyla sınırlıysa tablo polinom zamanda çalışır. @fig:ckl-pseudo-polynomial içindeki resim iki tür sınırı karşılaştırır.

::: figure fig:ckl-pseudo-polynomial {fig=d12-ckl-pseudo-polynomial width=0.85}
Her biri $b$ bitlik $n = 20$ sayı için alt küme toplamı tablosunun adımları ($n \cdot 2^b$), girdinin $n b$ büyüklüğü ve onun karesiyle birlikte, logaritmik ölçekte. $b$ yaklaşık $\log_2 n$ iken tablo hızlıdır, $b$ $n$ gibi büyüdüğünde yavaştır.
:::

Bu bölümdeki diğer problemler, içlerindeki bütün sayılar küçükken de NP-tam kalır. Bu tür problemlere kuvvetli anlamda NP-tam denir [@garey1979]. Alt küme toplamı, $\mathrm{P} = \mathrm{NP}$ olmadıkça bu türden değildir, çünkü tablosu küçük sayılar için polinom zamanda çalışır.

## Sırt çantası ve parçalama

$a_1, \dots, a_k$ pozitif tam sayılarının toplamları eşit olan iki kümeye ayrılıp ayrılamayacağını soran probleme **parçalama problemi** (partition problem) denir.

::: corollary cor:ckl-knapsack-partition (Sırt çantası ve parçalama) {lean="none: the proof needs the NP-completeness of subset sum, which this library has not stated yet"}
[[knapsack-problem|Sırt çantası probleminin]] (@def:dyp-knapsack) karar biçimi, yani “değeri en az $V$ olan uygun bir küme var mı?” sorusu, ve PARTITION NP-tamdır.
:::

::: proof
İkisi de NP içindedir. Sırt çantası için SUBSET-SUM'ın $a_1, \dots, a_k$, $t$ örneğini, $w_i = v_i = a_i$ olan öğelere, $W = t$ kapasitesine ve $V = t$ değerine eşleyin. Değeri en az $t$ olan uygun bir kümenin ağırlığı en çok $t$, değeri en az $t$'dir ve ağırlık değere eşit olduğundan toplamı $t$'dir.

Parçalama için $S = a_1 + \dots + a_k$ olsun. $t > S$ ise cevap hayırdır, bu yüzden örneği sabit hayır örneği olan $1, 2$'ye eşleyin. Aksi hâlde $p = 2S - t$ ve $q = S + t$ sayılarını ekleyin. Yeni toplam $4S$'tir, bu yüzden bir parçalamanın her tarafının toplamı $2S$'tir. $p + q = 3S > 2S$ olduğundan $p$ ve $q$ sayıları farklı taraflardadır. $p$'nin bulunduğu tarafın toplamı, ancak ve ancak o taraftaki diğer sayıların toplamı $t$ ise $2S$ olur. Böylece yeni örneğin ancak ve ancak $a_i$'lerin bazılarının toplamı $t$ ise bir parçalaması vardır.
:::

::: check chk:ckl-subset-sum
1. Tek bir $(x_1 \vee x_2 \vee \neg x_3)$ tümcesi için sayıları ve hedefi yazın.
2. Yapı neden 2 tabanını değil, 10 tabanını kullanıyor?
3. Parçalamaya indirgemeyi 3, 5, 7 sayılarına ve 10 hedefine uygulayın.
:::
