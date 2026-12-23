---
title: Yazmaç makineleri
source: content/F5-computability/01-register-machines/02-rgm-machines.md
source_hash: "d8ef4e91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yazmaç makinesinin akla gelebilecek en basit belleği vardır: her biri bir doğal sayı tutan bir kutu dizisi. Makinenin üç çeşit komutu vardır ve bir program, bu komutların numaralı bir listesidir. Bu kısım makineyi, programlarını ve çalışmalarını tanımlar ve iki programı çalıştırır: biri toplama yapar, öbürü hiç durmaz.

## Yazmaçlar ve komutlar

::: definition def:rgm-machine (Yazmaç makinesi)
Sonsuz sayıda $R_0, R_1, R_2, \dots$ yazmacı olan makineye **yazmaç makinesi** (register machine) denir. Her yazmaç bir doğal sayı tutar ve her anda, sonlu sayıdakiler dışında bütün yazmaçlar $0$ tutar. Makine bir program çalıştırır ve programın bir sonraki komutunun numarasını tutar. Bu numaraya $\ell$ diyoruz.
:::

::: lean def:rgm-machine
:::

$R_r$ yazısını hem yazmaç için hem de içindeki sayı için kullanırız. Yazmaçların sınırı yoktur: bir yazmaç $3$'ü tutabildiği gibi $10^{100}$'ü de tutabilir ve bir program adını andığı kadar yazmaç kullanabilir. Bu, @sec:rgm-algorithms kısmında bir algoritmadan istenen, önceden belirlenmiş bir sınırın olmaması koşuludur. Bir program yalnızca sonlu sayıda yazmacın adını andığı için her çalışma sonlu sayıda yazmaç kullanır.

::: definition def:rgm-program (Program)
Bir komut aşağıdakilerden biridir. Burada $r$ ve $k$ doğal sayılardır:

1. $\mathrm{inc}(r)$: $R_r$'ye $1$ ekler ve sonraki komuta geçer;
2. $\mathrm{dec}(r, k)$: $R_r > 0$ ise $R_r$'den $1$ çıkarır ve sonraki komuta geçer; $R_r = 0$ ise $k$ numaralı komuta gider;
3. $\mathrm{halt}$: durur.

$n \ge 0$ olmak üzere, komutların sonlu bir $I_1, I_2, \dots, I_n$ listesine **program** denir. $I_j$ komutunun $j$ numarası listedeki yeridir ve $I_j$'den sonraki komut $I_{j + 1}$'dir.
:::

::: lean def:rgm-program
:::

@fig:rgm-instructions üç komutu kutular olarak çiziyor. Bir artırma komutunun bir çıkışı, bir azaltma komutunun iki çıkışı vardır: “$R_r$ sıfır mı?” testi ikisi arasında seçim yapar. Bu anlamdaki bir programa, bağlamda başka çeşit programlar da varsa yazmaç programı da denir.

::: figure fig:rgm-instructions {fig=f5-rgm-instructions width=1.0}
Bir programın $j$ yerindeki üç komut. (a) $\mathrm{inc}(r)$, $R_r$'ye $1$ ekler ve $j + 1$'e geçer. (b) $\mathrm{dec}(r, k)$, $R_r > 0$ iken $R_r$'den $1$ çıkarır ve $j + 1$'e geçer, $R_r = 0$ iken $k$'ye atlar. (c) $\mathrm{halt}$'ın çıkışı yoktur.
:::

“$k$'ye git” diye bir komut yoktur. Programın hiçbir komutunun artırmadığı bir $z$ yazmacı, başlangıçta $0$ tutuyorsa bütün çalışma boyunca $0$ tutar ve o zaman $\mathrm{dec}(z, k)$ her zaman $k$'ye atlar. Bu bölümün programları atlamaları için böyle bir yazmaç kullanır ve $\mathrm{dec}(z, k)$ için “$k$'ye git” deriz.

## Konfigürasyonlar, adımlar ve çalışmalar

::: definition def:rgm-configuration (Konfigürasyon, adım, çalışma)
$P = I_1, \dots, I_n$ bir program olsun.

1. $(\ell; r_0, r_1, \dots, r_m)$ biçimindeki bir demete **makine konfigürasyonu** (configuration of a machine) denir: bir sonraki komutun $\ell$ numarası ve $R_0, \dots, R_m$ yazmaçlarındaki sayılar. Burada $m$, girdi sayısından ve $P$'nin adını andığı her yazmacın numarasından küçük değildir ve $R_m$'nin ötesindeki her yazmaç $0$ tutar.
2. $\ell$, $1, \dots, n$ sayılarından biri değilse ya da $I_\ell$ komutu $\mathrm{halt}$ ise konfigürasyon *durma konfigürasyonudur*.
3. $c$ konfigürasyonu durma konfigürasyonu değilse bir *adım*, $I_\ell$ komutunu @def:rgm-program tanımındaki gibi uygular ve bir sonraki $c'$ konfigürasyonunu verir. Bir durma konfigürasyonunun sonraki konfigürasyonu yoktur.
4. $P$'nin $x_1, \dots, x_k$ girdisi üzerindeki *çalışması*, girdi $R_1, \dots, R_k$ içinde ve diğer her yazmaçta $0$ olacak şekilde $c_0 = (1; 0, x_1, \dots, x_k, 0, \dots, 0)$ konfigürasyonundan başlar ve yapabildiği sürece adım atarak $c_0, c_1, c_2, \dots$ konfigürasyonlarından geçer. $c_t$ durma konfigürasyonuysa çalışma $t$ adım sonra *durur*. Aksi hâlde çalışma sonsuzdur.
5. Bir çalışmanın $c_0, c_1, \dots$ konfigürasyon listesine **hesaplama izi** (trace of a computation) denir. Çalışma durduğunda sonlu, durmadığında sonsuzdur.
:::

::: lean def:rgm-configuration
:::

Bir çalışma program ve girdi tarafından belirlenir: durma konfigürasyonu olmayan her konfigürasyonun tek bir sonraki konfigürasyonu vardır. Bu, @sec:rgm-algorithms kısmındaki, her adımın komutlar ve mevcut veri tarafından belirlenmesi koşuludur. Bir komut numarası olmayan bir numaraya atlamaya izin verilir ve bu, $\mathrm{halt}$ gibi çalışmayı durdurur. Özellikle $n = 0$ olan boş program, her girdide hemen durur.

Çalışma, konfigürasyonlar üzerinde bir algoritmadır ve `examples/F5/regm` Go paketi onu yürütür.

::: algorithm alg:rgm-run (Bir programı çalıştırmak)
1. girdi: bir $P = I_1, \dots, I_n$ programı, bir $x_1, \dots, x_k$ girdisi ve adım sayısı için bir $N$ sınırı
2. $c \leftarrow (1; 0, x_1, \dots, x_k, 0, \dots, 0)$, $t \leftarrow 0$
3. $c$ durma konfigürasyonu olmadığı sürece: $t = N$ ise durun ve çalışmanın $N$ adım sonra henüz durmadığını bildirin; aksi hâlde $c \leftarrow c'$ ve $t \leftarrow t + 1$
4. $t$ değerini ve $c$'nin $R_0$ değerini döndürün
:::

$N$ sınırı vardır, çünkü bir çalışma hiç durmayabilir; $N$ ile herhangi bir çalışmanın başlangıcını izleyebiliriz. Paketin `Step` fonksiyonu bir komutu yerinde uygular. Yazmaç diliminin sonunun ötesindeki bir yazmaç $0$ tutar ve program o yazmacın adını ilk andığında dilim büyür.

```go file=examples/F5/regm/regm.go region=step
in := p[c.L-1]
for in.R >= len(c.R) {
    c.R = append(c.R, 0)
}
switch in.Op {
case Inc:
    c.R[in.R]++
    c.L++
case Dec:
    if c.R[in.R] > 0 {
        c.R[in.R]--
        c.L++
    } else {
        c.L = in.K
    }
}
```

## Toplama yapan bir program

@fig:rgm-opening içindeki Add programının yedi komutu vardır:

$$ \begin{array}{ll} 1 & \mathrm{dec}(1, 4) \\ 2 & \mathrm{inc}(0) \\ 3 & \mathrm{dec}(3, 1) \\ 4 & \mathrm{dec}(2, 7) \\ 5 & \mathrm{inc}(0) \\ 6 & \mathrm{dec}(3, 4) \\ 7 & \mathrm{halt} \end{array} $$ {#eq:rgm-add}

Hiçbir komut $R_3$'ü artırmaz, bu yüzden 3 ve 6 numaralı komutlar “1'e git” ve “4'e git” komutlarıdır. 1'den 3'e kadar olan komutlar $R_1$'in birimlerini tek tek $R_0$'a taşır, 4'ten 6'ya kadar olan komutlar da $R_2$ için aynısını yapar.

::: proposition prop:rgm-add (Toplama)
Her $x, y$ girdisinde, @eq:rgm-add ile verilen Add programı $3x + 3y + 2$ adım sonra durur ve $R_0$ içinde $x + y$ bulunur.
:::

::: proof
İlk döngünün adımlarını tümevarımla sayarız. Konfigürasyon $b > 0$ olmak üzere $(1; a, b, y, 0)$ ise üç adım $(1; a + 1, b - 1, y, 0)$ konfigürasyonuna götürür: 1 numaralı komut çıkarır, 2 numaralı komut ekler ve 3 numaralı komut geri atlar. $(1; 0, x, y, 0)$ konfigürasyonundan $3x$ adım sonra konfigürasyon $(1; x, 0, y, 0)$ olur ve bir adım daha $(4; x, 0, y, 0)$ konfigürasyonuna atlar. Aynı şekilde, oradan $3y$ adım $(4; x + y, 0, 0, 0)$ konfigürasyonuna götürür ve bir adım daha durma konfigürasyonu olan $(7; x + y, 0, 0, 0)$ konfigürasyonuna atlar. Çalışma $3x + 1 + 3y + 1$ adım sürer.
:::

::: lean prop:rgm-add
:::

$3, 2$ girdisinde çalışma, @fig:rgm-opening ile gösterildiği gibi $3 \cdot 3 + 3 \cdot 2 + 2 = 17$ adım sürer. Paketin `ExampleWriteTrace` testi aynı izi satır satır yazdırır ve kontrol eder.

## Hiç durmayan bir program

Tek komutu $\mathrm{dec}(0, 1)$ olan program hiç durmaz. Başlangıçta $R_0 = 0$ olduğu için komut kendisine atlar ve $(1; 0, x)$ konfigürasyonu bir adım sonra geri gelir. Bu programa Loop diyoruz.

Bir konfigürasyona geri dönen çalışma, şu gerekçeyle hiç durmaz. $q \ge 1$ olmak üzere $c_s = c_{s + q}$ ise sonraki konfigürasyonlar da aynıdır, çünkü bir konfigürasyon bir sonrakini belirler. Yani her $i \ge 0$ için $c_{s + i} = c_{s + q + i}$ olur ve çalışma $c_s, \dots, c_{s + q - 1}$ konfigürasyonlarını sonsuza kadar tekrarlar. Bunların hiçbiri durma konfigürasyonu değildir, çünkü her birinin bir sonraki konfigürasyonu vardır. @fig:rgm-never-halts, $q = 8$ olan böyle bir çalışmayı gösteriyor.

::: figure fig:rgm-never-halts {fig=f5-rgm-never-halts width=1.0}
PingPong programı ve onun $1$ girdisi üzerindeki çalışması. 1'den 3'e kadar olan komutlar $R_1$'i $R_2$'ye, 4'ten 6'ya kadar olan komutlar geri taşır; “git” komutları $\mathrm{dec}(3, \cdot)$ ile yazılmıştır. $c_0, \dots, c_7$ sekiz konfigürasyonunun hepsi birbirinden farklıdır ve $c_8 = c_0$ olur, bu yüzden çalışma halkada sonsuza kadar döner.
:::

Paketin `Cycle` fonksiyonu, adımlar için verilen bir sınır içinde varsa bir çalışmanın ilk tekrar eden konfigürasyonunu bulur. PingPong üzerinde $1$ girdisiyle $s = 0$ ve $q = 8$ döndürür. Gerekçenin karşıtı geçerli değildir: bir yazmaç sınırsız büyüyorsa bir çalışma hiç tekrar olmadan sonsuza kadar sürebilir. @sec:rgm-computable kısmında bir örnek vardır.

::: check chk:rgm-machines
1. Add programını $1, 1$ girdisinde çalıştırın ve izi @fig:rgm-opening içindeki resimde olduğu gibi yazın. Kaç adım sürer?
2. $\mathrm{inc}(1), \mathrm{dec}(1, 1), \mathrm{halt}$ programı $0$ girdisinde ne yapar? Peki $\mathrm{inc}(0), \mathrm{dec}(0, 5)$ programı?
3. Loop programının $5$ girdisi üzerindeki çalışmasının ilk konfigürasyonlarını yazın. Hangi konfigürasyon ilk geri gelir ve kaç adım sonra?
:::
