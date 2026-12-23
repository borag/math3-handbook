---
title: "Çözümü hesaplamak"
source: content/N9-partial-differential-equations/05-heat-equation/09-pht-schemes.md
source_hash: "3bd64644"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir açık şema

Uçları soğuk bir çubuk için basit bir integral yoktur, dolayısıyla bir ızgara üzerinde hesap yaparız. Problem şudur:
$$ u_t = u_{xx} \ \text{ şurada: } (0, 1) \times (0, T] , \qquad u(0, t) = u(1, t) = 0 , \qquad u(x, 0) = g(x) . $$ {#eq:pht-rod}
$N \ge 2$ olmak üzere $h = \frac1N$ uzaydaki adım, $\tau > 0$ da zamandaki adım olsun. Bölüm 2'deki gibi $U_j^k$, $t_k = k\tau$ anında $x = jh$ noktasında hesaplanan değerdir. Burada $0 \le j \le N$, $U_j^0 = g(jh)$ ve $U_0^k = U_N^k = 0$'dır. $u_t$'nin yerine geleceğe doğru bir fark bölümü, $u_{xx}$'in yerine de $t_k$ anındaki ikinci farkı koyun:
$$ \frac{U_j^{k+1} - U_j^k}{\tau} = \frac{U_{j-1}^k - 2U_j^k + U_{j+1}^k}{h^2} . $$
$\lambda = \frac{\tau}{h^2}$ sayısıyla bu, *açık şemadır*:
$$ U_j^{k+1} = \lambda U_{j-1}^k + (1 - 2\lambda) U_j^k + \lambda U_{j+1}^k , \qquad 0 < j < N . $$ {#eq:pht-explicit}
$\lambda \le \frac12$ ise yeni değer, ağırlıkları $\ge 0$ ve ağırlıklarının toplamı $1$ olan, üç eski değerin bir ortalamasıdır. Demek ki bunların en küçüğü ile en büyüğü arasındadır. Bu, şema için bir maksimum ilkesidir. $\lambda > \frac12$ ise $1 - 2\lambda$ ağırlığı negatiftir.

::: proposition prop:pht-explicit (Açık şema)
1. $\lambda \le \frac12$ ise bütün değerler $\min(0, \min_j U_j^0) \le U_j^k \le \max(0, \max_j U_j^0)$'ı sağlar.
2. $u$, @eq:pht-rod problemini çözsün ve $u_t$, $u_{tt}$ ve $u$'nun $x$'e göre mertebesi en çok $4$ olan türevleri, $|u_{tt}| \le M$ ve $|u_{xxxx}| \le M$ ile, $[0, 1] \times [0, T]$ üzerinde sürekli olsun. $\lambda \le \frac12$ ise şu geçerlidir:
$$ \max_j \big| U_j^k - u(jh, t_k) \big| \le t_k M \Big( \frac\tau2 + \frac{h^2}{12} \Big) , \qquad t_k \le T . $$ {#eq:pht-scheme-error}
3. Bütün doğru üzerinde, $j \in \mathbb{Z}$ ile, $U_j^0 = (-1)^j$ verileriyle şema $U_j^k = (1 - 4\lambda)^k (-1)^j$ verir. $\lambda > \frac12$ için bu değerler $k \to \infty$ iken sınırsızdır.
:::

::: lean prop:pht-explicit
:::

@exr:pht-explicit ispatı ister. Kesin çözüm şemayı her adımda küçük bir hata farkıyla sağlar ve maksimum ilkesi gereğince bu hatalar yalnızca toplanır.

$u_{tt} = u_{xxxx}$ olduğundan aynı $M$ sınırı ikisi için de yeter. $\tau = \lambda h^2$ ile hata, başlangıca kadar pürüzsüz olan çözümler için, $h^2$ mertebesindedir.

Şu koşul bir uzay boyutuna aittir:
$$ \tau \le \frac{h^2}{2} $$ {#eq:pht-parabolic-condition}
$\mathbb{R}^n$'deki bir ızgara üzerinde aynı şema için ortadaki noktanın ağırlığı $1 - 2n\lambda$'dır, dolayısıyla koşul $\tau \le \frac{h^2}{2n}$'dir. $h$, $10$'a bölünürse $\tau$, $100$'e bölünmelidir. Taşıma denklemi için $b\tau \le h$ yetiyordu. $\tau$, $h$ ile orantılı olsaydı şemanın bütün $h$'ler için hızı sonlu olurdu, ama denklemin sonlu bir hızı yoktur.

::: example ex:pht-schemes (Neredeyse aynı adım)
$N = 20$ alın; başlangıç $0.3 \le jh \le 0.7$ için $1$, başka yerlerde $0$ olsun. $\lambda = 0.45$ ile $20$ adımdan sonra değerler $0$ ile $0.709$ arasındadır. $\lambda = 0.55$ ile $-1.48$ ile $2.73$ arasındadır, $40$ adımdan sonra ise $-68.8$ ile $70.5$ arasındadır. @fig:pht-schemes ikisini de gösteriyor.

Bu ızgarada en hızlı büyüyen desen, $j$'deki her adımda işaret değiştiren $\sin \frac{(N-1)j\pi}{N}$'dir. Şema onu her adımda $1 - 4\lambda \cos^2 \frac{\pi}{2N} = -1.1865$ ile çarpar ve $1.1865^{20} = 30.6$'dır.
:::

::: figure fig:pht-schemes {fig=n9-pht-schemes width=0.95}
$N = 20$ ile @eq:pht-explicit açık şeması, $20$ adımdan sonra; başlangıç $0.3 \le x \le 0.7$ üzerinde $1$, başka yerlerde $0$'dır (ince çizgi). (a) $\lambda = 0.45$. (b) $\lambda = 0.55$. İki resmin düşey ölçekleri farklıdır.
:::

## Bir kapalı şema

İkinci fark yeni $t_{k+1}$ anında alınırsa zamandaki adım serbest olur:
$$ -\lambda U_{j-1}^{k+1} + (1 + 2\lambda) U_j^{k+1} - \lambda U_{j+1}^{k+1} = U_j^k , \qquad 0 < j < N , $$ {#eq:pht-implicit}
burada $U_0^{k+1} = U_N^{k+1} = 0$'dır. Bu, *kapalı şemadır*. Şimdi her adım $N - 1$ doğrusal denklem çözer.

::: proposition prop:pht-implicit (Kapalı şema) {lean="none: needs the invertibility of the tridiagonal matrix of the implicit scheme and the error bound of the scheme, a long computation not done here"}
Her $\lambda > 0$ için @eq:pht-implicit denklemlerinin tek bir çözümü vardır ve @prop:pht-explicit önermesinin 1 ve 2. maddeleri, aynı @eq:pht-scheme-error sınırıyla, kapalı şema için geçerlidir.
:::

::: proof
$W_0, \dots, W_N$, $W_0 = W_N = 0$ olan ve şunu sağlayan sayılar olsun:
$$ -\lambda W_{j-1} + (1 + 2\lambda) W_j - \lambda W_{j+1} = r_j \qquad (0 < j < N) . $$
$W_i$, $W_j$ sayılarının en büyüğü olsun. $0 < i < N$ ise $(1 + 2\lambda) W_i = r_i + \lambda W_{i-1} + \lambda W_{i+1} \le r_i + 2\lambda W_i$'dir, dolayısıyla $W_i \le r_i$'dir. Buradan şu çıkar:
$$ \max_j W_j \le \max(0, \max_j r_j) , \qquad \max_j |W_j| \le \max_j |r_j| , $$ {#eq:pht-implicit-maximum}
burada ikinci sınır, $W$ ve $-W$ için birinciden çıkar. Bütün $r_j = 0$ ise $W = 0$'dır. Demek ki kare doğrusal sistemin $0$ sağ tarafı için $0$'dan başka çözümü yoktur ve her sağ taraf için tek bir çözümü vardır. $W = U^{k+1}$, $r = U^k$ için birinci sınır, ve $-W$ için aynısı, $k$ üzerinde tümevarımla 1. maddeyi verir.

Hata için $u_j^k = u(jh, t_k)$ olsun. Taylor formülü gereğince, $|\varrho_j| \le M \big( \frac\tau2 + \frac{h^2}{12} \big)$ olan ve şunu sağlayan sayılar vardır:
$$ \frac{u_j^{k+1} - u_j^k}{\tau} = \frac{u_{j-1}^{k+1} - 2u_j^{k+1} + u_{j+1}^{k+1}}{h^2} + \varrho_j . $$
Gerçekten de sol tarafın $u_t(jh, t_{k+1})$'den farkı en çok $\frac\tau2 M$'dir. Sağ taraftaki kesrin $u_{xx}(jh, t_{k+1})$'den farkı en çok $\frac{h^2}{12} M$'dir (@prop:hder-five-point aynı kestirimi içerir). O zaman $E_j^k = U_j^k - u_j^k$ hatası, sağ tarafta $E_j^k - \tau\varrho_j$ ile @eq:pht-implicit denklemlerini sağlar ve @eq:pht-implicit-maximum gereğince şu geçerlidir:
$$ \max_j |E_j^{k+1}| \le \max_j |E_j^k| + \tau M \Big( \frac\tau2 + \frac{h^2}{12} \Big) . $$
$E^0 = 0$ olduğundan tümevarım $\max_j |E_j^k| \le k\tau M\big( \frac\tau2 + \frac{h^2}{12} \big)$ verir ve $k\tau = t_k$'dir.
:::

Her denklemde en çok üç bilinmeyen vardır. Soldan sağa gidin ve $U_j^{k+1}$'i $d_j + c_j U_{j+1}^{k+1}$ olarak yazın. Sonra $U_N^{k+1} = 0$ olan sağdan geri dönün. Bir adımın işi, açık şemadaki gibi, $N$ ile orantılıdır.

::: algorithm alg:pht-schemes (Isı denklemi için iki şema)
Girdi: başlangıçtaki $U_0, \dots, U_N$ değerleri, $\lambda = \frac{\tau}{h^2}$ ve adımların sayısı. Çıktı: bu adımlardan sonraki değerler. Uç değerler değişmez. Her adımda şu ikisinden birini yapın.

1. Açık: $0 < j < N$ olan bütün $U_j$'lerin yerine aynı anda $\lambda U_{j-1} + (1 - 2\lambda) U_j + \lambda U_{j+1}$'i koyun.
2. Kapalı: $c_0 = 0$ ve $d_0 = U_0$ alın. $j = 1, \dots, N - 1$ için $p = 1 + 2\lambda - \lambda c_{j-1}$, $c_j = \frac{\lambda}{p}$ ve $d_j = \frac{U_j + \lambda d_{j-1}}{p}$ olsun. Sonra $j = N - 1, \dots, 1$ için $U_j$'nin yerine $d_j + c_j U_{j+1}$'i koyun.
:::

```go file=examples/N9/heat/heat.go region=explicit
// Explicit does the given number of steps of the explicit scheme with
// lambda = tau/h^2, and keeps the two end values.
func Explicit(u []float64, lambda float64, steps int) []float64 {
    u = append([]float64(nil), u...)
    next := append([]float64(nil), u...)
    for ; steps > 0; steps-- {
        for j := 1; j < len(u)-1; j++ {
            next[j] = lambda*u[j-1] + (1-2*lambda)*u[j] + lambda*u[j+1]
        }
        u, next = next, u
    }
    return u
}
```

```go file=examples/N9/heat/heat.go region=implicit
// Implicit does the same with the implicit scheme. Each step solves the
// linear system by elimination from the left and substitution from the right.
func Implicit(u []float64, lambda float64, steps int) []float64 {
    u = append([]float64(nil), u...)
    n := len(u) - 1
    c := make([]float64, n)
    for ; steps > 0; steps-- {
        for j := 1; j < n; j++ {
            d := 1 + 2*lambda - lambda*c[j-1]
            c[j] = lambda / d
            u[j] = (u[j] + lambda*u[j-1]) / d
        }
        for j := n - 1; j > 0; j-- {
            u[j] += c[j] * u[j+1]
        }
    }
    return u
}
```

## Mertebeler

İki şemayı da $g(x) = \sin \pi x$ ve $t = 0.2$'deki $u = e^{-\pi^2 t} \sin \pi x$ çözümüyle test edin. Burada $M = \pi^4$'tür. Sayılar, ızgara noktaları üzerindeki en büyük hatalardır.

| $N$ | açık, $\tau = 0.4 h^2$ | kapalı, $\tau = 0.4 h^2$ | kapalı, $\tau = h$ |
|---|---|---|---|
| $10$ | $3.18 \cdot 10^{-3}$ | $7.64 \cdot 10^{-3}$ | $1.17 \cdot 10^{-1}$ |
| $20$ | $7.91 \cdot 10^{-4}$ | $1.92 \cdot 10^{-3}$ | $6.26 \cdot 10^{-2}$ |
| $40$ | $1.97 \cdot 10^{-4}$ | $4.79 \cdot 10^{-4}$ | $3.25 \cdot 10^{-2}$ |
| $80$ | $4.93 \cdot 10^{-5}$ | $1.20 \cdot 10^{-4}$ | $1.66 \cdot 10^{-2}$ |

$\tau = 0.4 h^2$ ile, $h$ yarıya inince hatalar dörtte birine iner: $h$'ye göre mertebe $2$'dir. $\tau = h$ ile kapalı şema $N = 80$ için $3200$ yerine yalnızca $16$ adım gerektirir. Kararlı kalır, ama hata $\tau$ mertebesindedir ve yalnızca yaklaşık yarıya iner.

::: example ex:pht-sixth (Şanslı bir adım)
Açık şema için hatanın iki parçasının işaretleri zıttır. Taylor formülü gereğince bir adımın hatasının $\tau$'ya bölümü, $\frac\tau2 u_{tt} - \frac{h^2}{12} u_{xxxx}$ artı daha küçük terimlerdir ve $u_{tt} = u_{xxxx}$'tir. $\tau = \frac{h^2}{6}$ ise iki terim birbirini götürür. $\lambda = \frac16$ ile program $N = 10$ için $4.99 \cdot 10^{-6}$, $N = 20$ için $3.10 \cdot 10^{-7}$ hatasını bulur. Çarpan şimdi $16$'dır, dolayısıyla $h$'ye göre mertebe $4$'tür.
:::

::: check chk:pht-schemes
1. $h = 0.01$ ile açık şema, hangi $\tau$ adımları için @prop:pht-explicit kapsamındadır? $t = 1$'e kadar kaç adım gerektirir?
2. $N = 4$, $\lambda = \frac12$ ve $0, 0, 1, 0, 0$ başlangıcıyla elle bir açık adım yapın. Sonra $\lambda = 1$ ile bir adım yapın.
3. @prop:pht-implicit önermesinin ispatında uçların $0$'da olduğu nerede kullanılır?
:::
