---
title: "Eliptik eğrinin L-fonksiyonu"
source: content/T4-elliptic-curves/12-bsd-modularity/02-bsdm-l-function.md
source_hash: "2ab2dca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:bsdm-np-over-p çarpanları iyi asalları kullanır. Bir L-fonksiyonu için kötü asallarda da bir çarpan ve her birinin ne kadar kötü olduğunun bir ölçüsü, yani kondüktör gerekir.

## Kötü asallarda indirgeme

$E$ minimal bir Weierstrass denklemiyle verilsin (@sec:tors-reduction) ve $p$, $p \mid \Delta$ olan bir asal olsun. İndirgenmiş kübik $\tilde{E}$'nin yalnızca bir tekil noktası vardır; bu, Bölüm 1'deki gibi, iki teğeti olan bir düğüm ya da bir teğeti olan bir sivri noktadır. Üç durum vardır.

- *Parçalanan çarpımsal indirgeme*: iki teğeti $\mathbb{F}_p$ üzerinde tanımlı olan bir düğüm.
- *Parçalanmayan çarpımsal indirgeme*: teğetleri $\mathbb{F}_{p^2}$ üzerinde tanımlı olan ama $\mathbb{F}_p$ üzerinde tanımlı olmayan bir düğüm.
- *Toplamsal indirgeme*: bir sivri nokta.

Minimal bir denklem ve $p \mid \Delta$ için indirgeme ancak ve ancak $p \nmid c_4$ ise çarpımsaldır [@silverman2009, Bölüm VII]. Kötü bir asalda da $a_p = p + 1 - \#\tilde{E}(\mathbb{F}_p)$ yazarız; burada sayım tekil noktayı ve sonsuzdaki noktayı içerir. Tekil olmayan noktalar bir grup oluşturur [@silverman2009, Bölüm III]. Bu grup, parçalanan durumda $\mathbb{F}_p^\times$ grubuna, parçalanmayan durumda $\mathbb{F}_{p^2}^\times$ içindeki normu 1 olan elemanların grubuna, toplamsal durumda $\mathbb{F}_p$ grubuna izomorftur. Bu grupların $p - 1$, $p + 1$ ve $p$ elemanı vardır. Tekil noktayı eklemek, üç durumda sırasıyla
$$ a_p = 1 , \qquad a_p = -1 , \qquad a_p = 0 $$ {#eq:bsdm-bad-ap}
verir.

37a ve $p = 37$ için $v = 2y + 1$ ile tam kareye tamamlayın. Denklem $v^2 = 4x^3 - 4x + 1$ olur ve 37 modülünde
$$ 4x^3 - 4x + 1 \equiv 4(x - 5)^2(x + 10) , $$
olur; $-300 \equiv -4$ ve $1000 \equiv 1$ olduğundan sağ tarafı açmak bunu gösterir. Demek ki tekil nokta $(x, v) = (5, 0)$'dır. $u = x - 5$ ile denklem $v^2 = 4u^2(u + 15)$ olur. Düğümün yakınında $v^2 \approx 60u^2$ olur, bu yüzden teğetler $v = \pm\sqrt{60}\,u$'dur. Şimdi $60 \equiv 23$ ve $(23/37) = (37/23) = (14/23) = (2/23)(7/23) = 1 \cdot (-1) = -1$ olur. Teğetler $\mathbb{F}_{37}$ üzerinde tanımlı değildir, indirgeme parçalanmayandır ve $a_{37} = -1$ olur.

11a3 ve $p = 11$ için aynı adımlar $v^2 = 4x^3 - 4x^2 + 1 \equiv 4(x - 8)^2(x - 7)$ ve $u = x - 8$ ile $v^2 = 4u^2(u + 1)$ verir. $v = \pm 2u$ teğetleri $\mathbb{F}_{11}$ üzerinde tanımlıdır, bu yüzden indirgeme parçalanandır ve $a_{11} = 1$ olur.

$y^2 = x^3 - x$ için $\Delta = 64 = 2^6$ olur. $v_2(\Delta) < 12$ olduğundan denklem 2'de minimaldir. 2 modülünde tekil nokta $(1, 0)$'dır ve $x = X + 1$ ile denklem $y^2 = X^3 + 3X^2 + 2X \equiv X^3 + X^2$ olur. Karakteristik 2'de bu, sivri noktası olan $(y + X)^2 = X^3$ denklemidir. Demek ki 2'deki indirgeme toplamsaldır. $\mathbb{F}_2$ üzerindeki noktaları $(0, 0)$, $(1, 0)$ ve $O$'dur ve $a_2 = 2 + 1 - 3 = 0$ olur.

## Kondüktör

::: definition def:bsdm-conductor (Kondüktör)
$E$, $\mathbb{Q}$ üzerinde, minimal bir Weierstrass denklemi olan bir eliptik eğri olsun. Her $p$ asalı için, $E$ eğrisinin $p$ asalında iyi indirgemesi varsa $f_p = 0$, çarpımsal indirgemesi varsa $f_p = 1$, toplamsal indirgemesi varsa ve $p \ge 5$ ise $f_p = 2$ olsun. $p = 2$ ya da $p = 3$ asalındaki toplamsal indirgeme için $f_p \ge 2$, Tate algoritmasının verdiği üstür [@cremona1997, Bölüm 3]. $E$ eğrisinin **kondüktör**ü (conductor) şudur:
$$ N = \prod_p p^{f_p} . $$
:::

$N$'yi bölen asallar kötü asallardır. Toplamsal indirgemesi olmayan, yani $N$'si karesiz olan bir eğriye *yarı kararlı* denir. $p \in \{2, 3\}$ durumunu yalnızca bir örnekte kullanıyoruz.

37a için $c_4 = 48$ ve $37 \nmid 48$ olur, bu yüzden 37'deki indirgeme çarpımsaldır ve $N = 37$ olur. Aynı şekilde 11a3 için $c_4 = 16$ ve $N = 11$, 389a için $c_4 = 112$ ve $N = 389$, 5077a için $c_4 = 336$ ve $N = 5077$ olur. Bu dört eğri yarı kararlıdır. $y^2 = x^3 - x$ eğrisinin yalnızca 2'de toplamsal indirgemesi vardır ve Tate algoritması $f_2 = 5$ verir, bu yüzden kondüktörü $N = 32$'dir [@cremona1997]. Aşağıdaki fonksiyonel denklem her kondüktörü sayısal olarak kontrol eder.

## Yerel çarpanlar

::: proposition prop:bsdm-local-factor (Yerel çarpanlar)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri ve $p$ bir asal olsun. $a_1 = 1$ alın. $E$ eğrisinin $p$ asalında iyi indirgemesi varsa $k \ge 1$ için $a_{p^{k + 1}} = a_p a_{p^k} - p\,a_{p^{k - 1}}$, kötü indirgemesi varsa $a_{p^k} = a_p^k$ tanımlayın. O zaman, $T$'nin kuvvet serileri olarak,
$$ \sum_{k \ge 0} a_{p^k} T^k = \frac{1}{1 - a_p T + pT^2} \quad (p \nmid N) , \qquad \sum_{k \ge 0} a_{p^k} T^k = \frac{1}{1 - a_p T} \quad (p \mid N) . $$ {#eq:bsdm-local-factor}
Ayrıca iyi bir asalda $|a_{p^k}| \le (k + 1)p^{k/2}$, kötü bir asalda $|a_{p^k}| \le 1$ olur.
:::

::: proof
İyi bir asalda seriyi $1 - a_pT + pT^2$ ile çarpın. Sabit terim 1, $T$'nin katsayısı $a_p - a_p = 0$ ve $k \ge 1$ için $T^{k + 1}$'in katsayısı $a_{p^{k + 1}} - a_p a_{p^k} + p\,a_{p^{k - 1}} = 0$ olur. Kötü bir asalda seri geometriktir ve @eq:bsdm-bad-ap gereğince $|a_p| \le 1$ olur.

İyi bir asaldaki sınır için $u_k = a_{p^k}/p^{k/2}$ ve $c = a_p/(2\sqrt{p})$ alın. O zaman $u_0 = 1$, $u_1 = 2c$ ve $u_{k + 1} = 2c\,u_k - u_{k - 1}$ olur. Hasse sınırı gereğince $|c| \le 1$ olur ve $|c| = 1$ olsaydı $a_p^2 = 4p$ olurdu; $4p$ bir kare olmadığından bu imkânsızdır. Demek ki $0 < \theta < \pi$ olmak üzere $c = \cos\theta$ olur. $\sin((k + 2)\theta) + \sin(k\theta) = 2\sin((k + 1)\theta)\cos\theta$ olduğundan $\sin((k + 1)\theta)/\sin\theta$ sayıları aynı özyinelemeyi sağlar ve ilk iki terimleri $u_0$ ve $u_1$'dir. Bu yüzden $u_k = \sin((k + 1)\theta)/\sin\theta$ olur. $\sin((m + 1)\theta) = \sin(m\theta)\cos\theta + \cos(m\theta)\sin\theta$ eşitliğinden $|\sin((m + 1)\theta)| \le |\sin(m\theta)| + |\sin\theta|$ ve tümevarımla $|\sin((k + 1)\theta)| \le (k + 1)|\sin\theta|$ elde ederiz. Demek ki $|u_k| \le k + 1$ olur.
:::

@exr:bsdm-local-factor-roots, sınır için $1 - a_pT + pT^2$ polinomunun kökleri üzerinden ikinci bir ispat verir.

## L-fonksiyonu

::: definition def:bsdm-l-function (Eliptik eğrinin L-fonksiyonu)
$E$, $\mathbb{Q}$ üzerinde kondüktörü $N$ olan bir eliptik eğri olsun. $a_{p^k}$ sayıları @prop:bsdm-local-factor içindeki gibi olmak üzere, $n = \prod p^{k_p}$ için $a_n = \prod a_{p^{k_p}}$ alın. $E$ eğrisinin **L-fonksiyonu** (L-function) şudur:
$$ L(E, s) = \sum_{n \ge 1} \frac{a_n}{n^s} = \prod_{p \nmid N} \frac{1}{1 - a_p p^{-s} + p^{1 - 2s}} \prod_{p \mid N} \frac{1}{1 - a_p p^{-s}} . $$ {#eq:bsdm-l-function}
:::

Bu bölümde $a_n$ her zaman $L(E, s)$ fonksiyonunun bir katsayısıdır, bir Weierstrass denkleminin katsayısı değildir. Katsayılar çarpımsaldır: $\gcd(m, n) = 1$ olduğunda $a_{mn} = a_m a_n$ olur. $a_4 = a_2^2 - 2 = 2$, $a_8 = a_2a_4 - 2a_2 = 0$ ve $a_9 = a_3^2 - 3 = 6$ olduğundan 37a için ilk on katsayı $1, -2, -3, 2, -2, 6, -1, 0, 6, 4$'tür. $T = p^{-s}$ ile @eq:bsdm-local-factor, çarpımın $p$'deki çarpanının $a_{p^k}p^{-ks}$ terimlerinin toplamı olduğunu gösterir. $s = 1$ noktasında iyi bir asaldaki çarpan, @eq:bsdm-np-over-p gereğince, $p/N_p$'dir.

::: proposition prop:bsdm-convergence (L-fonksiyonunun yakınsaklığı)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. @eq:bsdm-l-function içindeki seri $\operatorname{Re} s > 3/2$ için mutlak, her $\operatorname{Re} s \ge \sigma_0 > 3/2$ yarı düzlemi üzerinde düzgün yakınsar. Toplamı $L(E, s)$, $\operatorname{Re} s > 3/2$ üzerinde holomorftur ve orada, $X \to \infty$ iken $p \le X$ asalları üzerinden kısmi çarpımların limitidir.
:::

::: proof
$d(n)$, $n$'nin bölenlerinin sayısı olsun; o zaman $d(p^k) = k + 1$ olur ve $d$ çarpımsaldır. @prop:bsdm-local-factor her asalda $|a_{p^k}| \le d(p^k)p^{k/2}$ verir, bu yüzden çarpımsallık gereğince $|a_n| \le d(n)\sqrt{n}$ olur. Gerçek $t > 1$ için $\zeta(t)^2 = \sum_{m, k} (mk)^{-t} = \sum_n d(n)n^{-t}$ olur, çünkü her $n$, her $m$ böleni için bir kez ortaya çıkar. $\operatorname{Re} s = \sigma \ge \sigma_0 > 3/2$ olsun. O zaman $|a_n n^{-s}| \le d(n) n^{1/2 - \sigma_0}$ olur ve bu sınırların toplamı $\zeta(\sigma_0 - 1/2)^2 < \infty$ olur. M-testi gereğince seri yarı düzlem üzerinde mutlak ve düzgün yakınsar. Her terim bir tam fonksiyondur, bu yüzden toplam, N5'teki gibi, Weierstrass'ın düzgün limitler hakkındaki teoremi gereğince holomorftur.

Çarpım için bir $p$ asalı sabitleyin. $|T| < p^{-1/2}$ için $\sum_k a_{p^k}T^k$ serisi, $(k + 1)p^{k/2}|T|^k$ sınırı gereğince mutlak yakınsar. $1 - a_pT + pT^2$ ya da $1 - a_pT$ ile çarpımı, @prop:bsdm-local-factor ispatındaki gibi, 1'dir. $|p^{-s}| = p^{-\sigma} < p^{-1/2}$ olduğundan, @eq:bsdm-l-function içindeki her çarpan mutlak yakınsak $\sum_k a_{p^k}p^{-ks}$ toplamıdır. Bu toplamları $p \le X$ asalları için çarpın ve @thm:gz-euler-product ispatındaki gibi açın. Asal çarpanlarının hepsi en çok $X$ olan her $n$ bir kez ortaya çıkar ve çarpımsallık gereğince katsayısı $a_n$'dir. Demek ki kısmi çarpım $\sum_{n \in S_X} a_n n^{-s}$ olur; burada $S_X$ böyle $n$'lerin kümesidir. Bunun $L(E, s)$ ile farkı en çok $\sum_{n > X} |a_n| n^{-\sigma}$ olur ve bu, 0'a yakınsar.
:::

@exr:bsdm-convergence-product, çarpımın yakınsadığının ikinci bir ispatını verir.

@fig:bsdm-euler-product içindeki resimde çarpımlar $s = 2$'de hızla durulur. $s = 1.5$'te, @prop:bsdm-convergence önermesinin kapsamının ötesinde olsa da, yine yakınsıyor gibi görünürler. $s = 1$'de bunlar, kötü çarpan dışında, Kısım 12.1'deki $1/P_E(X)$ sayılarıdır ve 0'a doğru kayarlar.

::: figure fig:bsdm-euler-product {fig=t4-bsdm-euler-product width=0.85}
37a için $L(E, s)$ fonksiyonunun $p \le X$ asalları üzerinden kısmi Euler çarpımları, $s = 2$, $s = 1.5$ ve $s = 1$ noktalarında, $10$ ile $10^5$ arasındaki 17 sınır $X = 10^{k/4}$ için, $\log_{10} X$'e karşı. Kesikli doğrular, fonksiyonel denklemden bulunan $L(E, 2) = 0.3816$ ve $L(E, 1.5) = 0.1840$ değerlerini işaretler. $s = 1$ noktasında çarpımlar $L(E, 1) = 0$ değerine doğru düşer ve $X = 10^5$'te $0.0106$'ya ulaşır.
:::

## Fonksiyonel denklem

$s = 1$ noktasına ulaşmak için, N5'te $\zeta$ için olduğu gibi, bir gama çarpanı $L(E, s)$ fonksiyonunu tamamlar.

::: theorem thm:bsdm-continuation (Analitik devam ve fonksiyonel denklem)
$E$, $\mathbb{Q}$ üzerinde kondüktörü $N$ olan bir eliptik eğri olsun.
$$ \Lambda(E, s) = \Bigl(\frac{\sqrt{N}}{2\pi}\Bigr)^s \Gamma(s) L(E, s) , \qquad \operatorname{Re} s > 3/2 , $$
fonksiyonu, $s$'nin bir tam fonksiyonuna genişler. Şu eşitliği sağlayan bir $w(E) \in \{1, -1\}$ işareti vardır:
$$ \Lambda(E, s) = w(E)\,\Lambda(E, 2 - s) \quad \text{şu değerlerin her biri için: } s \in \mathbb{C} . $$ {#eq:bsdm-functional-equation}
:::

Bu teoremi ispatlamıyoruz. Kısım 12.4'ün gösterdiği gibi, Kısım 12.5'teki modülerlik teoreminden çıkar. $w(E)$ işaretine $E$ eğrisinin **kök numarası** (root number) denir. $\Gamma(s)$ fonksiyonunun sıfırı olmadığından $L(E, s)$ de bir tam fonksiyondur.

Teoremin, şu teta serisi cinsinden denk bir biçimi vardır:
$$ g(t) = \sum_{n \ge 1} a_n e^{-2\pi nt/\sqrt{N}} , \qquad t > 0 . $$
$|a_n| \le d(n)\sqrt{n} \le n^2$ olduğundan seri yakınsar ve $t \to \infty$ iken $g(t) = e^{-2\pi t/\sqrt{N}} + O(e^{-4\pi t/\sqrt{N}})$ olur. $\operatorname{Re} s > 3/2$ için gama integrali, $c > 0$ olduğunda $\int_0^\infty e^{-ct}t^{s - 1}\,dt = \Gamma(s)c^{-s}$ verir. $c = 2\pi n/\sqrt{N}$ alınıp $n$ üzerinden toplanırsa
$$ \Lambda(E, s) = \int_0^\infty g(t)\,t^{s - 1}\,dt , $$ {#eq:bsdm-mellin}
olur; $\sum_n |a_n|\Gamma(\sigma)(2\pi n/\sqrt{N})^{-\sigma}$ sonlu olduğundan toplam ile integral yer değiştirir. Şimdi $w = \pm 1$ olmak üzere
$$ g(1/t) = w\,t^2 g(t) \quad \text{şu değerlerin her biri için: } t > 0 , $$ {#eq:bsdm-theta-identity}
olduğunu varsayın. @eq:bsdm-mellin integralinin $(0, 1)$ üzerindeki kısmında $t = 1/u$ alın. O zaman $\int_0^1 g(t)t^{s - 1}\,dt = \int_1^\infty g(1/u)u^{-s - 1}\,du = w\int_1^\infty g(u)u^{1 - s}\,du$ ve
$$ \Lambda(E, s) = \int_1^\infty g(t)\bigl(t^{s - 1} + w\,t^{1 - s}\bigr)\,dt . $$ {#eq:bsdm-lambda-integral}
$g$ üstel olarak azaldığından bu integral her $s$ için yakınsar ve bir tam fonksiyondur. $s$ yerine $2 - s$ koymak onu $w$ ile çarpar; bu, @eq:bsdm-functional-equation eşitliğidir. Demek ki @eq:bsdm-theta-identity, $w(E) = w$ ile teoremi gerektirir. Tersine teorem, $\Lambda(E, s)$ fonksiyonunun düşey şeritlerde sınırlı olmasıyla birlikte, Mellin ters dönüşümü gereğince @eq:bsdm-theta-identity eşitliğini gerektirir [@diamond2005, Bölüm 5].

`examples/T4/lseries` paketinin `Residual` fonksiyonu @eq:bsdm-theta-identity eşitliğini $t = 1.2$'de test eder. Doğru kondüktör ve işaret için $|g(1/t) - w\,t^2 g(t)|/|g(1/t)|$, $10^{-10}$'dan küçüktür. $N/2$ ya da $2N$ için iki işarette de $10^{-3}$'ten büyüktür. Bu, kondüktörlerle tutarlıdır ($N/2$ ve $2N$'yi eler) ve aşağıdaki kök numaralarını verir.

| Eğri | $N$ | $w(E)$ |
|---|---|---|
| 11a3, $y^2 + y = x^3 - x^2$ | 11 | $+1$ |
| $y^2 = x^3 - x$ | 32 | $+1$ |
| 37a, $y^2 + y = x^3 - x$ | 37 | $-1$ |
| 389a, $y^2 + y = x^3 + x^2 - 2x$ | 389 | $+1$ |
| 5077a, $y^2 + y = x^3 - 7x + 6$ | 5077 | $-1$ |

::: check chk:bsdm-l-function
1. 37a için $a_{25}$ ve $a_{27}$ sayılarını bulun.
2. $y^2 + y = x^3 - x^2$ yarı kararlı mıdır? $y^2 = x^3 - x$?
3. $t \to \infty$ iken $g(t)$ neden her eğri için $e^{-2\pi t/\sqrt{N}}$ gibi davranır?
:::
