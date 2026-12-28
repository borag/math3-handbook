---
title: "Rüzgâr yönlü şema"
source: content/N9-partial-differential-equations/02-transport-characteristics/08-pfo-upwind.md
source_hash: "112e1b0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@alg:pfo-characteristics eğrileri izler. Bu cildin denklemlerinin çoğunun böyle eğrileri yoktur ve orada bir ızgara üzerinde hesap yapılır. Bir ızgara yönteminin nasıl işlediğini ve nasıl başarısız olabileceğini öğrenmek için en iyi yer taşıma denklemidir, çünkü kesin çözümü biliyoruz.

$n = 1$ ve $b > 0$ hızı sabit olsun. Uzayda bir $h > 0$ adımı ve zamanda bir $\tau > 0$ adımı alın. $U_j^k$, $t_k = k\tau$ anında $x = jh$ noktasında hesaplanan değer ve $U_j^0 = g(jh)$ olsun. Rüzgâr soldan eser. Demek ki $jh$'deki yeni değer, $jh$'deki ve onun soldaki $(j - 1)h$ komşusundaki, yani rüzgârın geldiği yandaki komşusundaki eski değerleri kullanmalıdır. $u_t$ ve $u_x$'in yerine fark bölümlerini koyun:
$$ \frac{U_j^{k+1} - U_j^k}{\tau} + b \, \frac{U_j^k - U_{j-1}^k}{h} = 0 . $$

::: definition def:pfo-upwind (Rüzgâr yönlü şema)
$\lambda = \frac{b\tau}{h}$ sayısına **Courant sayısı** (Courant number) denir. $b > 0$ ile $u_t + bu_x = 0$ için **rüzgâr yönlü şema** (upwind scheme) şudur:
$$ U_j^{k+1} = (1 - \lambda) U_j^k + \lambda U_{j-1}^k , \qquad U_j^0 = g(jh) \qquad (j \in \mathbb{Z}, \; k \ge 0) . $$ {#eq:pfo-upwind}
:::

::: lean def:pfo-upwind
:::

Courant sayısı, rüzgârın bir zaman adımında aldığı, $h$ uzunluğundaki hücrelerle ölçülen yoldur. $0 \le \lambda \le 1$ için yeni değer, iki eski değerin $1 - \lambda$ ve $\lambda$ ağırlıklarıyla bir ortalamasıdır. Bunun geometrik bir nedeni vardır. Kesin çözüm, $jh$'deki değeri eski zamanın $jh - b\tau = (j - \lambda)h$ noktasından alır. $0 \le \lambda \le 1$ için bu nokta iki ızgara noktasının arasındadır ve şema oradaki değeri doğrusal interpolasyonla okur.

::: theorem thm:pfo-upwind (Rüzgâr yönlü şemanın yakınsaklığı) {lean="none: this library has only the bounds of the computed values, not the error bound"}
$b > 0$, $h > 0$ ve $\tau > 0$ olsun ve $\lambda = \frac{b\tau}{h}$ olmak üzere $0 < \lambda \le 1$ olsun. $g$, $\mathbb{R}$ üzerinde sınırlı bir fonksiyon olsun.

1. Hesaplanan bütün değerler $\inf g \le U_j^k \le \sup g$'yi sağlar.
2. $g \in C^2(\mathbb{R})$, $\mathbb{R}$ üzerinde $|g''| \le M$ ve $u(x, t) = g(x - bt)$ olsun. O zaman bütün $j \in \mathbb{Z}$ ve $k \ge 0$ için şu geçerlidir:
$$ \big| U_j^k - u(jh, t_k) \big| \le \tfrac12 (1 - \lambda) \, b \, t_k M h . $$ {#eq:pfo-upwind-error}
Demek ki $t_k \le t_{\max}$ zamanlarında hata, $C = \frac12 b M t_{\max}$ ile en çok $C(\tau + h)$'dir. $\lambda = 1$ için şema kesindir.
:::

::: proof
Plan: sınırları tümevarımla gösteririz, sonra bir adımın kesin çözümde yaptığı hatayı buluruz, sonra da bu hataları toplarız.

Adım 1, maksimum ilkesi. Bütün $j$'ler için $m \le U_j^k \le m'$ ise, böyle iki değerin ortalaması olan $U_j^{k+1}$, $[m, m']$ içindedir. $m = \inf g$ ve $m' = \sup g$ ile $k$ üzerinde tümevarım 1. maddeyi verir. Aynı yolla, $E_j^k$ sayıları $|r_j^k| \le r$ ile $E_j^{k+1} = (1 - \lambda)E_j^k + \lambda E_{j-1}^k + r_j^k$'yi sağlıyorsa şu geçerlidir:
$$ \sup_j |E_j^{k+1}| \le \sup_j |E_j^k| + r . $$ {#eq:pfo-stability}

Adım 2, bir adımın hatası. $u_j^k = u(jh, t_k)$ ve $y = jh - bt_k$ olsun. O zaman $u_j^k = g(y)$, $u_{j-1}^k = g(y - h)$ ve $u_j^{k+1} = g(y - \lambda h)$ olur. $y - z = \lambda h$ ve $(y - h) - z = -(1 - \lambda)h$ olmak üzere $z = y - \lambda h$ noktasında Taylor formülü gereğince şu elde edilir:
$$ \begin{aligned} g(y) &= g(z) + \lambda h g'(z) + \tfrac12 \lambda^2 h^2 g''(z_1) , \\ g(y - h) &= g(z) - (1 - \lambda) h g'(z) + \tfrac12 (1 - \lambda)^2 h^2 g''(z_2) . \end{aligned} $$
$1 - \lambda$ ve $\lambda$ ile çarpıp toplayın. $g'(z)$'li terimler sadeleşir ve şu elde edilir:
$$ \big| (1 - \lambda) u_j^k + \lambda u_{j-1}^k - u_j^{k+1} \big| \le \tfrac12 \lambda (1 - \lambda) \big( \lambda + (1 - \lambda) \big) h^2 M = \tfrac12 \lambda (1 - \lambda) h^2 M . $$

Adım 3, toplam. $E_j^k = U_j^k - u_j^k$ hatası, $r = \frac12 \lambda(1 - \lambda)h^2 M$ ile Adım 1'in indirgeme bağıntısını sağlar ve $E_j^0 = 0$'dır. @eq:pfo-stability gereğince $\sup_j |E_j^k| \le kr$ olur. $k\lambda h = kb\tau = bt_k$ olduğundan bu, @eq:pfo-upwind-error eşitsizliğidir. $1 - \lambda \le 1$ ve $h \le \tau + h$ olduğundan $C$'li sınır çıkar.
:::

İspatın, bir ızgara yöntemi için her yakınsaklık ispatında geri gelen iki parçası vardır. Şema kesin çözüm için neredeyse sağlanır (Adım 2) ve hataları büyütmez (Adım 1). İkinci parça şemanın kararlılığıdır ve $\lambda \le 1$ orada kullanılmıştır.

Kararlılık $\lambda > 1$ için bozulur. $U_j^0 = (-1)^j \varepsilon$ alın. O zaman $U_{j-1}^0 = -U_j^0$ olur ve her adım $1 - 2\lambda < -1$ ile çarpar. Büyüklüğü $\varepsilon$ olan bir hata $(2\lambda - 1)^k \varepsilon$ gibi büyür. $\lambda = 1.5$ ve $50$ adımla çarpan $2^{50} \approx 10^{15}$'tir, dolayısıyla yuvarlama hataları sonucu yok eder.

## Merkezi şema

Neden iki komşuyu da kullanmayalım? $\frac{U_{j+1} - U_{j-1}}{2h}$ merkezi fark bölümü $u_x$'e tek yanlı fark bölümünden daha iyi yaklaşır ve şuna götürür:
$$ U_j^{k+1} = U_j^k - \frac{\lambda}{2} \big( U_{j+1}^k - U_{j-1}^k \big) . $$ {#eq:pfo-centered}

::: proposition prop:pfo-centered (Merkezi şema büyür)
$\lambda > 0$ ve $\theta \in \mathbb{R}$ olsun. $U_j^0 = e^{ij\theta}$ ise @eq:pfo-centered $U_j^k = (1 - i\lambda \sin \theta)^k e^{ij\theta}$ verir ve şu geçerlidir:
$$ |U_j^k| = \big( 1 + \lambda^2 \sin^2 \theta \big)^{k/2} . $$
$U_j^0 = \cos \frac{j\pi}{2}$ sınırlı verileri için değerler $\sup_j |U_j^k| \ge \frac{1}{\sqrt2} (1 + \lambda^2)^{k/2}$'yi sağlar.
:::

::: proof
$U_j = e^{ij\theta}$ için $U_{j+1} - U_{j-1} = (e^{i\theta} - e^{-i\theta}) U_j = 2i \sin \theta \, U_j$ olur. Demek ki bir adım $1 - i\lambda \sin \theta$ ile çarpar ve bunun modülü $(1 + \lambda^2 \sin^2 \theta)^{1/2}$'dir. Şema gerçek katsayılı ve doğrusaldır, dolayısıyla $\theta = \frac\pi2$ ile gerçek kısımlar için $U_j^k = \operatorname{Re} \big( (1 - i\lambda)^k i^j \big)$ elde ederiz. $j = 0$ ve $j = 1$ için bu, işaret farkıyla, $(1 - i\lambda)^k$'nin gerçek ve sanal kısmıdır. İkisinden büyük olanı en az $\frac{1}{\sqrt2} |1 - i\lambda|^k$'dir.
:::

::: lean prop:pfo-centered
:::

Demek ki hiçbir sabit Courant sayısı işe yaramaz: $\sin \theta \ne 0$ olan her dalga büyür ve sabit bir zaman için adımların $k = \frac{t}{\tau}$ sayısı, $h \to 0$ iken sonsuza ıraksar. Türevin daha iyi bir yaklaşımı işe yaramaz bir şema verdi. @fig:pfo-upwind içindeki resim iki şemayı da bir basamak üzerinde gösteriyor.

::: figure fig:pfo-upwind {fig=n9-pfo-upwind width=0.95}
Bir basamak, Courant sayısı $0.8$ iken, $10$ zaman adımından sonra sağa ilerlemiştir. Çizgi kesin çözümdür. (a) Rüzgâr yönlü şema $0$ ile $1$ arasında kalır ve basamağı birkaç hücreye yayar. (b) Merkezi şema $3.16$ ve $-1.18$ değerlerine ulaşır.
:::

::: algorithm alg:pfo-upwind (Sonlu bir ızgarada rüzgâr yönlü şema)
1. girdi: başlangıç değerlerinin bir $U_0, \dots, U_m$ listesi (burada $U_0$ soldan içeri akan sabit değerdir), $\lambda \in [0, 1]$ Courant sayısı ve bir $K$ adım sayısı
2. $K$ kez yineleyin: $j = m, m - 1, \dots, 1$ için $U_j = (1 - \lambda) U_j + \lambda U_{j-1}$ olsun
3. $U_0, \dots, U_m$ değerlerini döndürün
:::

Döngü sağdan sola çalışır. O zaman $U_j$ hesaplanırken $U_{j-1}$ hâlâ eski değerdir ve bir liste yeter.

```go file=examples/N9/transport/transport.go region=upwind
for k := 0; k < steps; k++ {
    for j := len(v) - 1; j > 0; j-- {
        v[j] = (1-lambda)*v[j] + lambda*v[j-1]
    }
}
return v
```

$g(x) = e^{-4x^2}$ tümseği için $M = 8$'dir. $b = 1$, $\lambda = 0.8$ ve $t = 1$ ile $h = \frac{1}{20}, \frac{1}{40}, \frac{1}{80}$ için en büyük hatalar $0.0377$, $0.0194$ ve $0.0099$'dur. @eq:pfo-upwind-error sınırları $0.04$, $0.02$ ve $0.01$'dir. Hata $h$ ile birlikte yarıya iner: şemanın mertebesi $1$'dir.

## Courant sayısı ve bir değerin gördüğü veriler

$\lambda \le 1$ koşulunun, şemanın formülüne bağlı olmayan bir nedeni vardır. Hesaplanan $U_j^k$ değeri yalnızca $j - k \le i \le j$ olan $g(ih)$ verilerini kullanır. Kesin değer $g(jh - bt_k)$'dir ve $jh - bt_k = (j - k\lambda)h$'dir. $\lambda > 1$ için bu nokta, şemanın kullandığı bütün verilerin solunda kalır. $g$'yi bu noktanın yakınında değiştirebiliriz: kesin çözüm değişir, hesaplanan değer değişmez. Demek ki $\lambda > 1$ olduğunda bu komşuları kullanan hiçbir şema bütün pürüzsüz veriler için yakınsayamaz. Bu, Courant, Friedrichs ve Lewy'nin koşuludur [@courant1928]. Koşul gereklidir ama yeterli değildir, çünkü merkezi şema onu $\lambda \le 1$ için sağlar ve yine de başarısız olur (@exr:pfo-courant1928).

$b < 0$ için rüzgâr sağdan gelir ve rüzgâr yönlü şema $U_{j-1}^k$ yerine $U_{j+1}^k$'yi kullanır. İki işareti de alan bir $b(x)$ hızı için yan, her ızgara noktasında seçilir.

::: check chk:pfo-upwind
1. $b = 2$ ve $h = 0.1$ olsun. @thm:pfo-upwind hangi zaman adımlarına izin verir?
2. $j \le 0$ için $U_j^0 = 1$ ve $j > 0$ için $U_j^0 = 0$ olan basamak verileri üzerinde $\lambda = \frac12$ ile iki rüzgâr yönlü adım yapın.
3. $\lambda = 1$ ile rüzgâr yönlü şema neden kesindir ve bu, değişen bir $b(x)$ hızı için neden pek işe yaramaz?
:::
