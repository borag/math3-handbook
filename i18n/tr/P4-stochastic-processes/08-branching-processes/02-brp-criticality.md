---
title: "Kritiklik"
source: content/P4-stochastic-processes/08-branching-processes/02-brp-criticality.md
source_hash: "5e30d7cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:brp-offspring (Yavru dağılımı)
Bir dallanma sürecinin **yavru dağılımı** (offspring distribution), tek bir bireyin $\xi$ çocuk sayısının $(p_k)_{k \ge 0}$ dağılımıdır. Şöyle yazarız:
$$ f(s) = \sum_{k=0}^{\infty} p_k s^k \quad (0 \le s \le 1) , \qquad m = f'(1) = \mathbb{E}[\xi] \in [0, \infty] , \qquad \sigma^2 = \operatorname{Var}(\xi) \text{ şu koşulda: } m < \infty . $$
:::

::: lean def:brp-offspring
:::

Bölümün tamamında soy tek bir bireyle başlar, yani $Z_0 = 1$'dir ve $p_1 < 1$'dir. $p_1 = 1$ ise her kuşağın tek bir üyesi vardır ve inceleyecek bir şey yoktur. $f$'nin $n$-inci yinelemesi, $f_0(s) = s$ ve $f_{n+1} = f \circ f_n$ olmak üzere, $f_n$'dir. Bu, $Z_n$'nin üreten fonksiyonudur ve $\mathbb{E}[Z_n] = m^n$'dir (@prop:gf-generation-pgf). Dolayısıyla $\mathbb{P}(Z_n = 0) = f_n(0)$'dır ve bu sayılar artarak $q$ [[extinction-probability|tükenme olasılığına]] yakınsar; $q$, $f(s) = s$'nin $[0, 1]$'deki en küçük köküdür (@thm:extinction-probability).

Büyüklükler, $\{0, 1, 2, \ldots\}$ üzerinde, $0$'ın yutucu olduğu bir Markov zinciri oluşturur. Bir özelliği her zaman kullanırız. $j$ kuşağının $k$ üyesi varsa, sonraki kuşaklar $k$ bağımsız soydan gelir:
$$ \text{şu verildiğinde: } Z_j = k, \text{ } (Z_{j+n})_{n \ge 0} \text{ süreci, } k \text{ bağımsız kopyanın toplamıdır; kopyalanan süreç: } (Z_n)_{n \ge 0} . $$ {#eq:brp-property}
Dolayısıyla böyle bir kuşağın soyundan, $q^k$ olasılıkla, sonunda yaşayan kimse kalmaz. @alg:brp-simulate içindeki sınırın nedeni budur.

::: definition def:brp-criticality (Üç hâl)
Bir dallanma süreci, $m < 1$ ise bir **kritik altı dallanma süreci** (subcritical branching process), $m = 1$ ise bir **kritik dallanma süreci** (critical branching process) ve $m > 1$ ise bir **kritik üstü dallanma süreci**dir (supercritical branching process).
:::

::: lean def:brp-criticality
:::

::: theorem thm:brp-criticality (Tükenme ya da sonsuza büyüme) {lean="none: this library has only the smallest fixed point, not the process and its extinction"}
$p_1 < 1$ olsun. Hemen hemen kesin olarak ya bütün büyük $n$'ler için $Z_n = 0$'dır ya da $Z_n \to \infty$'dur. Birinci hâlin olasılığı $q$'dur. Kritik altı ve kritik hâlde $q = 1$'dir. Kritik üstü hâlde $q < 1$'dir.
:::

::: proof
Zincirin her $k \ge 1$ durumunun geçici olduğunu gösteririz. $p_0 > 0$ ise zincir $k$'den $0$'a tek adımda $p_0^k > 0$ olasılıkla gider ve sonra $k$'ye hiç dönmez. $p_0 = 0$ ise her bireyin en az bir çocuğu vardır, dolayısıyla büyüklükler hiç azalmaz. Zincir $k$'den tek adımda $1 - p_1^k > 0$ olasılıkla ayrılır ve sonra $k$'nin üstünde kalır.

Geçici bir durum, hemen hemen kesin olarak, yalnızca sonlu kez ziyaret edilir (@prop:markov-returns-geometric). İstisna olaylarının $k = 1, 2, \ldots$ üzerinden birleşimini alın. Hemen hemen kesin olarak, her $K$ için zincir $\{1, \ldots, K\}$'de yalnızca sonlu kez bulunur. Hiç $0$ olmazsa, her $K$ için bütün büyük $n$'lerde $Z_n > K$'dir; bu da $Z_n \to \infty$ demektir. Öteki önermeler P1'in @thm:extinction-probability teoremidir.
:::

Demek ki hiçbir soy, ortalama ne olursa olsun, orta bir büyüklükte sonsuza kadar yaşamaz. Kritik hâlde ortalama büyüklük her kuşakta 1'dir ve soy yine de tükenir: birkaç büyük soy ortalamayı 1'de tutar.

$m < 1$ için son hızlı gelir. $Z_n$ bir tam sayı olduğundan $\mathbb{P}(Z_n > 0) \le \mathbb{E}[Z_n] = m^n$'dir.

## Tükenme olasılığını hesaplamak

$q$'nun tanımı bir yöntemdir de: $0$'dan başlayın ve hiçbir şey değişmeyene kadar $f$'yi uygulayın (@fig:brp-fixed-point).

::: algorithm alg:brp-extinction (Tükenme olasılığı için yineleme)

```go file=examples/P4/branching/branching.go region=extinction
// Extinction iterates s = f(s) from 0 until a step is below tol.
// It returns the last value and the number of steps.
func Extinction(f func(float64) float64, tol float64) (float64, int) {
    s := 0.0
    for n := 1; ; n++ {
        t := f(s)
        if t-s < tol {
            return t, n
        }
        s = t
    }
}
```
:::

::: lean alg:brp-extinction
:::

$p_0 = \frac14$ ve $p_2 = \frac34$ için $0.3333$ verir ve kesin kök $\frac13$'tür (@exr:brp-one-quarter). Lotka dağılımı için, Lotka'nın makalesindeki değer olan $q = 0.8797$'yi verir. Demek ki her birinin tek bir kurucusu olan 100 addan yaklaşık 88'i, ortalama 1'in üstünde olduğu hâlde, tükenir. İlk adımlar şunlardır:

| $n$ | 1 | 2 | 3 | 5 | 10 | 20 | 50 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(Z_n = 0)$ | 0.4981 | 0.6470 | 0.7187 | 0.7880 | 0.8465 | 0.8728 | 0.8796 |

::: figure fig:brp-fixed-point {fig=p4-brp-fixed-point width=1.0 panels=2}
(a) Lotka dağılımının $f$ üreten fonksiyonu ve köşegen. Adımlar $0$'dan başlar ve iki eğri arasında $q = 0.8797$'deki kesişime tırmanır. (b) Sağ üst köşenin büyütülmüşü: $q$'nun yakınında eğriler arasındaki açıklık incedir, dolayısıyla adımlar kısadır.
:::

Küçük bir adım, sonun yakın olduğu anlamına gelmez. $10^{-3}$ toleransıyla program $0.8737$'de durur ve hata toleransın altı katıdır. $f$ fonksiyonu konvekstir, dolayısıyla $[0, q]$ üzerinde eğimi en çok $c = f'(q)$'dur. Bir adım $s$'den $t = f(s)$'ye giderse $q - t \le c (q - s) = c (q - t) + c (t - s)$'dir. $c < 1$ için bu şunu verir:
$$ 0 \le q - t \le \frac{c}{1 - c} \, (t - s) . $$ {#eq:brp-stop}
Lotka dağılımı için $c = 0.8712$ ve çarpan $6.76$'dır. Kritik $m = 1$ ortalamasında $q = 1$ ve $c = 1$'dir. Orada sınır hiçbir şey söylemez ve yineleme yavaştır. Sonraki kısım onun hızını bulur.

@fig:brp-regimes Poisson dağılımları için $q$'yu gösterir. Eğri, 1 değerinden 1 ortalamasında bir köşeyle ayrılır. 1'in biraz üstünde bir ortalama küçük bir hayatta kalma şansı verir: $1.1$ ortalaması için bu $0.176$'dır.

::: figure fig:brp-regimes {fig=p4-brp-regimes width=0.8}
Poisson yavrular için tükenme olasılığı, $m$ ortalamasının bir fonksiyonu olarak. $m = 1$'e kadar 1'dir. Sonra, $m = 1.5$'te $0.417$'den ve $m = 2$'de $0.203$'ten geçerek azalır.
:::

::: pitfall pit:brp-mean-growth (Ortalama, olasılığı vermez)
$p_0 = 0.9$ ve $p_{20} = 0.1$ olsun. O zaman $m = 2$'dir ve ortalama büyüklük her kuşakta iki katına çıkar. Yine de $q = 0.918$'dir ve bir soy genellikle hemen biter. Ortalaması aynı olan Poisson dağılımı için $q = 0.203$'tür. $p_1 < 1$ ise, $q < 1$ olup olmadığını $m$ ortalaması belirler. $q$'nun değeri dağılımın tamamına bağlıdır.
:::

::: check chk:brp-criticality
1. $p_0 = 0$ ve $p_1 < 1$ olsun. Teorem ve $q$'nun tanımı ne söyler?
2. Kritik üstü bir soyun bugün 10 üyesi vardır ve $q = 0.8797$'dir. Tükenme olasılığı nedir?
3. @thm:brp-criticality teoreminin ispatı $p_1 < 1$'i nerede kullanır?
:::
