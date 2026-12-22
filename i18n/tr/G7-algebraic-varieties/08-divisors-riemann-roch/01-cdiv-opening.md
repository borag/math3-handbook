---
title: "Sıfırlar ve kutuplar"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/01-cdiv-opening.md
source_hash: "d4bce05a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğru üzerindeki fonksiyonlar

$t$, $\mathbb{A}^1 \subseteq \mathbb{P}^1$'in koordinatı ve $f \in k(t)$ sıfırdan farklı bir rasyonel fonksiyon olsun. Cebirsel kapalı $k$ cismi üzerinde $f$, bir sabit ile $(t - a)^{n_a}$ çarpanlarının çarpımıdır; burada $n_a$'lar tam sayıdır. $n_a$'ya $f$'nin $a$ noktasındaki mertebesi deriz. $n_a > 0$ ise $f$'nin $a$'da mertebesi $n_a$ olan bir sıfırı vardır. $n_a < 0$ ise $a$'da mertebesi $-n_a$ olan bir kutbu vardır. $\infty = [1 : 0]$ noktasında $u = 1/t$ koordinatını kullanırız. $t - a = u^{-1}(1 - au)$ olduğundan $f$'nin $\infty$'daki mertebesi $-\sum_a n_a$'dır.

Demek ki $\mathbb{P}^1$'in bütün noktalarındaki mertebelerin toplamı $0$'dır: her biri mertebesiyle sayıldığında, bir rasyonel fonksiyonun kutupları kadar sıfırı vardır. @fig:cdiv-opening içindeki fonksiyonda denge için $\infty$ noktası gerekir.

Mertebeleri başka hiçbir şey kısıtlamaz. $\mathbb{P}^1$'in sonlu sayıda noktasını ve bunlar için toplamı $0$ olan tam sayılar seçin. O zaman $(t - a)^{n_a}$'ların, seçilen $a \ne \infty$ noktaları üzerinden çarpımının mertebeleri, $\infty$'da da, bunlardır. Mertebeleri aynı olan iki fonksiyonun oranının mertebesi her yerde $0$'dır. Bu oran bir sabittir.

| Fonksiyon | Sıfırlar | Kutuplar | Mertebelerin toplamı |
| --- | --- | --- | --- |
| $t$ | $0$ | $\infty$ | $1 - 1$ |
| $1/(t^2 - t)$ | iki kez $\infty$ | $0$ ve $1$ | $2 - 1 - 1$ |
| $t^2(t - 2)/(t - 1)$ | iki kez $0$, $2$ | $1$, iki kez $\infty$ | $2 + 1 - 1 - 2$ |

## Bir kübik üzerindeki fonksiyonlar

Şimdi $\operatorname{char} k \ne 2$ olsun ve $C \subseteq \mathbb{P}^2$, $y^2 = x^3 - x$ eğrisinin projektif kapanışı olsun. Denklemi $y^2z = x^3 - xz^2$'dir. $z = 0$ olan tek bir noktası vardır, o da $O = [0 : 1 : 0]$'dır. Öteki noktalar $U = C \setminus \{ O \}$ afin eğrisini oluşturur. $C$ üzerinde, $O$'da mertebesi $1$ olan yalnız bir kutbu olan bir fonksiyon arıyoruz.

*$O$'daki mertebeler.* $y = 1$ afin parçasında eğrinin denklemi $z = x^3 - xz^2$'dir. Karışıklığı önlemek için $x/y$ yerine $w$, $z/y$ yerine $v$ yazarız. O zaman
$$ v \, (1 + wv) = w^3 . $$ {#eq:cdiv-cubic-infinity}
$O$ noktası $w = v = 0$'dır ve $1 + wv$ orada $0$ değildir. Demek ki $v$, $w^3$ ile $O$'da sıfırı ve kutbu olmayan bir fonksiyonun çarpımıdır. $u$'nun $\infty$ yakınında doğru üzerinde bir koordinat olması gibi, $w$ fonksiyonu da $O$ yakınında eğrinin bir koordinatıdır. Demek ki $v$'nin mertebesi $3$ olan bir sıfırı vardır ve
$$ x = \frac{w}{v} , \qquad y = \frac{1}{v} $$ {#eq:cdiv-cubic-orders}
fonksiyonlarının $O$'da sırasıyla mertebesi $2$ ve $3$ olan kutupları vardır.

*Kutupları yalnızca $O$'da olan bütün fonksiyonlar.* $U$ üzerinde regüler olan bir fonksiyon $k[U] = k[x, y]/(y^2 - x^3 + x)$ koordinat halkasındadır (@thm:mrat-affine-regular). Orada $y^2$'nin yerine $x^3 - x$ koyabiliriz. Demek ki böyle her fonksiyon, $P$ ve $Q$ polinomlarıyla $P(x) + yQ(x)$'tir. $P$'nin derecesi $a$ ise $P(x)$'in $O$'da mertebesi, çift sayı olan $2a$'ya eşit olan bir kutbu vardır. $Q$'nun derecesi $b$ ise $yQ(x)$'in mertebesi, tek sayı olan $2b + 3$'e eşit olan bir kutbu vardır. İki mertebe farklıdır, dolayısıyla terimler birbirini götüremez. Fonksiyonun, mertebesi bu iki mertebenin büyüğü olan bir kutbu vardır. Bu hiçbir zaman $1$ değildir.

Demek ki $C$ üzerinde, $O$'da mertebesi $1$ olan bir kutbu olan ve başka kutbu olmayan hiçbir fonksiyon yoktur. Kısım 8.3'te aynısı $C$'nin öteki her noktası için çıkar.

## Neye bağlıdır?

@fig:cdiv-gaps içinde üç eğriyi karşılaştırıyoruz.

::: figure fig:cdiv-gaps {fig=g7-cdiv-gaps width=0.95}
Başka kutbu olmayan fonksiyonların sonsuzdaki noktada sahip olduğu kutup mertebeleri. Doğru üzerinde $n = 0, 1, 2, \dots$ sayılarının hepsi ortaya çıkar. $y^2 = x^3 - x$ üzerinde $1$ mertebesi eksiktir. $\operatorname{char} k \ne 2, 5$ ise $y^2 = x^5 - 1$ üzerinde $1$ ve $3$ mertebeleri eksiktir.
:::

$y^2 = x^5 - 1$ üzerinde $x$ ve $y$ fonksiyonlarının sonsuzdaki biricik noktada mertebesi $2$ ve $5$ olan kutupları vardır ve yukarıdaki akıl yürütme eksik $1$ ve $3$ mertebelerini verir. Eksik mertebelerin *sayısının* noktaya bağlı olmadığını göreceğiz. Bu, eğriye ait bir sayıdır ve ona cins deriz. Doğru için $0$, kübik için $1$ ve üçüncü eğri için $2$'dir.

Resimler hakkında bir söz. $y^2 = x^3 - x$'in gerçek noktaları bir oval ve bir dal oluşturur. Bu resim teğetleri ve kesenleri iyi gösterir. Ama $\mathbb{C}$ üzerindeki noktaların yalnızca birkaçını gösterir, $\overline{\mathbb{F}}_p$ üzerinde ise hiçbir şey göstermez. Bir fonksiyonun sıfırlarını sayarken koordinatları $k$'de olan noktaları sayarız.

::: check chk:cdiv-opening
1. $(t^3 - 1)/t^5$'in $\mathbb{P}^1$'in her noktasındaki mertebesini $k = \mathbb{C}$ için ve karakteristiği $3$ olan bir $k$ cismi için bulun.
2. $0$'da ve $1$'de mertebesi $1$ olan sıfırları, $2$'de mertebesi $2$ olan bir kutbu olan ve $\mathbb{P}^1$ üzerinde başka sıfırı ya da kutbu olmayan fonksiyon hangisidir?
3. $x^2$, $xy$ ve $x^3 - y^2$'nin $y^2 = x^3 - x$'in $O$ noktasındaki mertebeleri nedir?
:::
