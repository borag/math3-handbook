---
title: "Hesaplama"
source: content/N13-harmonic-analysis/06-multipliers/09-hml-computing.md
source_hash: "070c94b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar $\mathcal{M}_p$'deki bir norm için bir alt sınır verebilir: her $f$ fonksiyonu $\lVert T_m f \rVert_p / \lVert f \rVert_p$ oranını verir. Kuvvet yöntemi (@alg:hip-norm) oranı büyük olan fonksiyonları bulur. Onu simidin, $M^n$ tane $x = \frac jM$ noktası olan bir ızgarası üzerinde çalıştırırız; orada $L^p$'deki norm, ızgara üzerindeki ortalamanın normudur. $y \ne 0$ için $D_p(y)$, $c > 0$ ve $\lVert u \rVert_{p'} = 1$ olan $u = c \, |y|^{p-2} y$ fonksiyonu olsun. Hölder eşitsizliğinde eşitliği o verir.

::: algorithm alg:hml-lower-bound (Bir çarpan normu için alt sınır)
1. girdi: bir $p \ge 2$ çift tam sayısı, bütün $i$'ler için $|k_i| \le N$ olmadıkça $0$ olan $m(k)$ sayıları, bir $M > pN$ ızgara boyutu, ızgara üzerinde $Tx \ne 0$ olan bir $x$ başlangıcı ve adımların $s$ sayısı
2. $T$, ızgara üzerinde $x$'in ayrık Fourier dönüşümünü $m(k)$, $-\frac M2 \le k_i < \frac M2$, ile çarpan operatör olsun ve $T^*$, $\overline{m(k)}$ ile aynı operatör olsun
3. $s$ kez yineleyin: $u = D_p(Tx)$ ve sonra $x = D_{p'}(T^* u)$ olsun
4. $D$, $pD < M$ olan en büyük tam sayı olsun ve $P = \sum_k c_k e_k$ olsun; burada $c_k$, $|k_i| \le D$ için $x$'in ayrık dönüşümünün katsayılarıdır
5. ızgara üzerinde hesaplanan $\lVert TP \rVert_p / \lVert P \rVert_p$'yi döndürün
:::

```go file=examples/N13/multipliers/multipliers.go region=lower
y := g.Apply(m, x)
for s := 0; s < steps; s++ {
    u := Dual(y, p)
    x = Dual(g.Apply(adj, u), q)
    y = g.Apply(m, x)
}
```

Sayı neyi sınırlar? Adım 3'teki oranlar $T$'nin ızgara üzerindeki normu için alt sınırlardır ve @prop:hip-power gereğince hiç azalmazlar. Ama ızgara üzerindeki norm simit üzerindeki norm değildir ve ondan büyük olabilir. Adım 4 ve 5 bunu onarır.

::: proposition prop:hml-lower-bound (Sonuç gerçek bir alt sınırdır) {lean="none: new; Mathlib has no multipliers on Lp"}
$p$ bir çift tam sayı olsun ve $P \ne 0$, frekansları $|k_i| \le D$ olan bir trigonometrik polinom olsun; burada $pD < M$ ve $N \le D$'dir. O zaman $|P|^p$ ve $|\tilde T_m P|^p$'nin ızgara üzerindeki ortalamaları $\mathbb{T}^n$ üzerindeki integralleridir. Demek ki @alg:hml-lower-bound sonucu en çok $\tilde T_m$'nin $L^p(\mathbb{T}^n)$ üzerindeki normudur. $m(k)$'ler, $\mathbb{Z}^n$'nin noktalarında sürekli olan bir $m \in \mathcal{M}_p(\mathbb{R}^n)$ fonksiyonunun değerleriyse sonuç en çok $\lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^n)}$'dir.
:::

::: proof
$p$ çift sayı olduğundan $|P|^p = (P \overline P)^{p/2}$ bir trigonometrik polinomdur ve frekansları $|k_i| \le pD < M$'yi sağlar. $e_k$'nin ızgara üzerindeki ortalaması, bütün $k_i$'ler $M$'ye bölünüyorsa $1$, yoksa $0$'dır. Bizim aralığımızda yalnızca $k = 0$, $M$'ye bölünür. Demek ki $|P|^p$'nin ızgara üzerindeki ortalaması onun $0$'daki katsayısıdır, bu da integralidir. Aynısı $\tilde T_m P$ için de geçerlidir. Son iddia @thm:hml-transference teoremidir.
:::

$n = 2$, $p = 4$ ve $|k_i| \le N$ karesi ile $|k| \le N$ diski üzerindeki toplamları alırız. Tablo, $M = 16N$ ve $D = 4N - 1$ ile $20$ adımdan sonraki sonuçları içerir.

| $N$ | son oran, kare | sonuç, kare | son oran, disk | sonuç, disk |
| --- | --- | --- | --- | --- |
| $2$ | $1.2301$ | $1.2009$ | $1.2025$ | $1.1971$ |
| $4$ | $1.3198$ | $1.3062$ | $1.3409$ | $1.3336$ |
| $8$ | $1.4041$ | $1.3889$ | $1.4883$ | $1.4790$ |

Adım 3'ün son oranı yalnızca ızgara üzerindeki norm için bir alt sınırdır. Kare için bütün sonuçlar, @cor:hml-square-sums gereğince $N_4^2 = \cot^2 \frac\pi8 = 5.8284$'ün altındadır. Disk için $m$, $|\xi|^2 < N^2 + \frac12$'nin, tam sayı noktalarında sürekli olan gösterge fonksiyonu olsun. Kural 4 gereğince bu $m$'nin $\mathcal{M}_4(\mathbb{R}^2)$'deki normu $N$'ye bağlı değildir. Demek ki disk için bütün sonuçlar tek ve aynı sayının, birim disk için olan normun alt sınırlarıdır. @fig:hml-lower-bound bunların $N = 32$'de hâlâ büyüdüğünü gösteriyor. Yuvarlama hataları bir yana, tablo yalnızca bu sayının en az $1.479$ olduğunu gösterir. Fefferman onun sonsuz olduğunu ispatladı [@fefferman1971] ve Bölüm 12 onun ispatını içerir.

::: figure fig:hml-lower-bound {fig=n13-hml-lower-bound width=0.7}
Düzlemde $p = 4$ için, disk ve kare üzerindeki kısmi toplamlar için @alg:hml-lower-bound sonuçları, logaritmik ölçekteki $N$'ye göre. Disk için değerler, $N$ her iki katına çıktığında yaklaşık aynı miktarda artar.
:::

::: pitfall
Büyüyen bir alt sınır, bir normun sonsuz olduğunun ispatı değildir. Yöntem normun çok altındaki bir değerde de durabilir, çünkü oranın birçok yerel en büyük değeri olabilir. Üst sınırlar için teoremlere ihtiyacımız vardır.
:::

::: check chk:hml-computing
1. @prop:hml-lower-bound içinde $p$ neden çift sayı olmalıdır? $pD < M$ nerede kullanılır?
2. $p = 2$ olsun. Kuvvet yöntemi hangi sayıyı bulur ve hangi başlangıçlar için başarısız olur?
3. Hızlı Fourier dönüşümüyle, bir adım $n$ boyutta kaç işlem gerektirir?
:::
