---
title: Çemberin dönüşümleri
source: content/N10-dynamical-systems/01-orbits/06-orb-circle.md
source_hash: "9b44f765"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çemberin bir dönüşümü, uçları yapıştırılmış bir aralığın dönüşümüdür. Onu örten, doğrunun bir dönüşümüyle, yani yükseltmesiyle çalışmak daha kolaydır. Yükseltme her çember dönüşümüne bir tam sayı, yani derecesini verir ve çemberin dönmelerini incelemeyi kolaylaştırır.

## Çember ve yükseltmeleri

Çemberi, $1$ modülünde gerçek sayıların kümesi olan $\mathbb{S} = \mathbb{R}/\mathbb{Z}$ olarak yazarız; $\pi \colon \mathbb{R} \to \mathbb{S}$ izdüşümünü ve şu uzaklığı kullanırız:
$$ d(\pi(x), \pi(y)) = \min_{k \in \mathbb{Z}} |x - y - k| . $$
Yani çemberin uzunluğu $1$'dir ve $d$, kısa yayın uzunluğudur. $\pi(x) \mapsto (\cos 2\pi x, \sin 2\pi x)$ dönüşümü, düzlemin birim çemberi $S^1$ üzerine bir homeomorfizmadır. $\mathbb{S}$ üzerinde sürekli bir fonksiyon, $\mathbb{R}$ üzerinde periyodu $1$ olan sürekli bir fonksiyondur.

::: definition def:orb-lift (Yükseltme)
$f \colon \mathbb{S} \to \mathbb{S}$ sürekli olsun. $f$ için $\pi \circ F = f \circ \pi$ koşulunu sağlayan sürekli bir $F \colon \mathbb{R} \to \mathbb{R}$ dönüşümüne **çember dönüşümünün yükseltmesi** (lift of a circle map) denir.
:::

Yani $F$, $f$'nin değerlerini $1$ modülüne indirmeden gerçek sayılar olarak izler. $R_\alpha$ dönmesinin yükseltmesi $F(x) = x + \alpha$'dır, ikiye katlama dönüşümünün yükseltmesi $F(x) = 2x$'tir. $R_\alpha$'nın yükseltmesi tek değildir: $x + \alpha + 3$ başka bir yükseltmedir.

::: proposition prop:orb-lift-exists (Yükseltmeler vardır)
Sürekli her $f \colon \mathbb{S} \to \mathbb{S}$ dönüşümünün bir yükseltmesi vardır. Herhangi iki yükseltme birbirinden bir tam sayı sabiti kadar farklıdır. Her $F$ yükseltmesi için şu koşulu sağlayan bir $d$ tam sayısı vardır:
$$ F(x + 1) = F(x) + d \qquad (x \in \mathbb{R}) , $$ {#eq:orb-degree}
ve $d$, $f$'nin bütün yükseltmeleri için aynıdır.
:::

::: proof
$e(x) = (\cos 2\pi x, \sin 2\pi x)$ olsun. $s \in [0, 1]$ için $u(s) = e(\tilde f(s))$ alalım. Burada $\tilde f(s)$, $f(\pi(s))$ sınıfındaki herhangi bir gerçek sayıdır. O zaman $u \colon [0, 1] \to S^1$ süreklidir. N4'teki @lem:phpl-lift gereğince $u(s) = (\cos \theta(s), \sin \theta(s))$ olan sürekli bir $\theta \colon [0, 1] \to \mathbb{R}$ vardır. $F_0(s) = \theta(s)/2\pi$ koyalım. O zaman $s \in [0, 1]$ için $\pi(F_0(s)) = f(\pi(s))$ olur. $\pi(0) = \pi(1)$ olduğundan $d = F_0(1) - F_0(0)$ bir tam sayıdır. $j \le x \le j + 1$ için $F(x) = F_0(x - j) + jd$ tanımlayalım. İki formül tam sayılarda aynı değeri verir, dolayısıyla $F$ süreklidir ve $\pi \circ F = f \circ \pi$ olur.

$F$ ve $G$ yükseltmeler ise $\pi(F(x)) = \pi(G(x))$ olur, yani her $x$ için $F(x) - G(x)$ bir tam sayıdır. $\mathbb{R}$ üzerinde tam sayı değerli sürekli bir fonksiyon sabittir. Aynı biçimde $F(x + 1) - F(x)$ de tam sayı değerli sürekli bir fonksiyondur, çünkü $\pi(F(x + 1)) = f(\pi(x + 1)) = f(\pi(x)) = \pi(F(x))$. Dolayısıyla bu bir $d$ sabitidir ve $F$'ye bir sabit eklemek onu değiştirmez.
:::

::: definition def:orb-degree (Derece)
@eq:orb-degree içindeki $d$ tam sayısına $f$'nin derecesi, yani **çember dönüşümünün derecesi** (degree of a circle map) denir ve bu sayı $\deg f$ ile gösterilir.
:::

Derece, $x$ çemberi bir kez dolaşırken $f(x)$'in çemberi kaç kez dolaştığını sayar. Dönmelerin derecesi $1$, ikiye katlama dönüşümünün derecesi $2$, sabit bir dönüşümün derecesi $0$'dır. $f \circ g$'nin bir yükseltmesi $F \circ G$'dir ve $F(G(x + 1)) = F(G(x) + \deg g) = F(G(x)) + \deg f \deg g$ olur, dolayısıyla
$$ \deg(f \circ g) = \deg f \, \deg g , \qquad \deg f^n = (\deg f)^n . $$
Bir $f$ homeomorfizmasının bir $g$ tersi vardır ve $\deg f \deg g = \deg \mathrm{id} = 1$ olur, yani derecesi $1$ ya da $-1$'dir. $x \mapsto -x$ yansımasının derecesi $-1$'dir.

@fig:orb-lift içindeki resim, yükseltmesi doğrusal olmayan ve derecesi $2$ olan bir çember dönüşümünü gösterir. $[0, 1)$ üzerindeki grafiğinin iki kolu vardır ve her kol çemberi bir kez dolaşır. $F'(x) \ge 2 - 0.24\pi > 1$ olduğundan dönüşüm, ikiye katlama dönüşümü gibi her kısa yayı uzatır. Bölüm 4, derecesi $2$ olan böyle bir genişleyen dönüşümün ikiye katlama dönüşümüne eşlenik olduğunu gösterir.

::: figure fig:orb-lift {fig=n10-orb-lift panels=2 width=1.0}
Derecesi $2$ olan bir çember dönüşümü. (a) $[0, 2]$ üzerinde yükseltmesi $F(x) = 2x + 0.12 \sin 2\pi x$, burada $F(x + 1) = F(x) + 2$ ve $F' > 0$. (b) $[0, 1)$ üzerinde $f(x) = F(x) \bmod 1$ dönüşümü: grafiğinin artan iki kolu vardır ve $F$'nin $1$'i geçtiği $x = \frac12$ noktasında kırılırlar.
:::

Derecesi $d \ne 1$ olan bir çember dönüşümünün en az $|d - 1|$ sabit noktası vardır. $f$'nin bir sabit noktası, $F(x) - x \in \mathbb{Z}$ olan bir $x$ noktasıdır. $F(x) - x$ fonksiyonu $[0, 1]$ üzerinde $d - 1$ kadar artar, bu yüzden $[0, 1)$ üzerinde en az $|d - 1|$ tam sayı değeri alır ve her biri farklı bir noktadadır. İkiye katlama dönüşümü için bu, tek sabit nokta olan $0$'ı verir. Derecesi $2^n$ olan $D^n$ için @prop:orb-doubling-periodic içindeki $2^n - 1$ sınırını verir.

## Dönmeler

Rasyonel $\alpha$ için $R_\alpha$ dönmesi başladığı yere geri döner. İrrasyonel $\alpha$ için ise hiçbir zaman dönmez.

::: theorem thm:orb-irrational-rotation (Çemberin dönmeleri)
$R_\alpha$, çemberin $\alpha$ kadar dönmesi olsun.

1. $\alpha = p/q$ ise ($q \ge 1$ ve $p, q$ aralarında asal) her nokta periyodiktir ve asal periyodu $q$'dur.
2. $\alpha$ irrasyonel ise hiçbir nokta periyodik değildir ve her yörünge çemberde yoğundur.
:::

::: proof
Ancak ve ancak $n\alpha$ bir tam sayıysa $R_\alpha^n(x) = x$ olur. Sadeleştirilmiş $\alpha = p/q$ için bu, ancak ve ancak $q$, $n$'yi bölerse geçerlidir; bu da madde 1'i ve madde 2'nin ilk iddiasını ispatlar.

$\alpha$ irrasyonel olsun, $x \in \mathbb{S}$ ve $N \ge 1$ alalım. Çemberi $[j/N, (j + 1)/N)$ biçimindeki $N$ yaya bölelim. Güvercin yuvası ilkesine göre $0 \le n \le N$ için $N + 1$ tane $R_\alpha^n(x)$ noktasından ikisi aynı yaydadır. Bunlar $m < n$ için $R_\alpha^m(x)$ ve $R_\alpha^n(x)$ ise $k = n - m \ge 1$ sayısı $d(R_\alpha^k(x), x) < 1/N$ eşitsizliğini sağlar. $R_\alpha^k = R_{k\alpha}$ bir dönme olduğundan her noktayı aynı $\beta = d(R_\alpha^k(x), x)$ uzaklığı kadar ve hep aynı yönde kaydırır. $k\alpha$ bir tam sayı olmadığı için $\beta > 0$ olur. $x, R_\alpha^k(x), R_\alpha^{2k}(x), \ldots$ noktaları çemberi $\beta < 1/N$ uzunluğunda adımlarla dolaşır, dolayısıyla uzunluğu $1/N$ olan her yayla kesişirler. Bu noktalar $x$'in yörüngesindedir. $N$ keyfî olduğundan yörünge her açık yayla kesişir ve yoğundur.
:::

@fig:orb-rotation içindeki resim, $0$ noktasının altın oran $\alpha = (\sqrt5 - 1)/2$ kadar dönme altındaki yörüngesini gösterir. Noktalar çemberi eşit biçimde doldurur. Her aşamada çemberi en çok üç farklı uzunlukta yaya bölerler. Üç boşluk teoreminin söylediği budur. $300$ nokta için uzunluklar $0.0019$, $0.0031$ ve $0.0050$'dir ve en uzunu diğer ikisinin toplamıdır. İlk $N$ nokta arasındaki en büyük boşluk, $N = 30$, $100$ ve $300$ için $2/N$'den küçüktür. Bölüm 11, yörüngenin her yayda, uzunluğuna eşit bir zaman payı geçirdiğini gösterir.

::: figure fig:orb-rotation {fig=n10-orb-rotation panels=3 width=1.0}
$0$ noktasının çemberin altın oran $\alpha = (\sqrt5 - 1)/2$ kadar dönmesi altındaki yörüngesinin ilk $30$, $100$ ve $300$ noktası. Noktalar $2\pi n\alpha$ açılarında çentikler olarak çizilmiştir. Her aşamada komşu noktalar arasındaki boşluklar en çok üç uzunluk alır ve en büyük boşluk $30$ nokta için $\frac1{10}$'in, $300$ nokta için $\frac1{100}$'ün altındadır.
:::

İkiye katlama dönüşümünün yörüngeleri de yoğun olabilir. Önce uzunluğu $1$ olan, sonra uzunluğu $2$ olan ikili blokları ve böyle devam ederek hepsini art arda yazın. $x$, bu basamaklara sahip sayı olsun: $x = 0.0\,1\,00\,01\,10\,11\,000\ldots$. Her basamak bloğu $x$ içinde görünür, dolayısıyla @eq:orb-doubling-binary gereğince bir $D^n(x)$ yinelemesi istenen herhangi bir blokla başlar. Bu yinelemeler, her $m$ için, her noktaya en çok $2^{-m}$ uzaklığa kadar yaklaşır. Yani ikiye katlama dönüşümünün yoğun bir yörüngesi ve periyodik noktalardan oluşan yoğun bir kümesi vardır. Bölüm 10, bu iki özelliğin, yakın yörüngelerin ayrılmasıyla birlikte kaosu oluşturduğunu gösterir.

::: check chk:orb-circle
1. $f(x) = 3x \bmod 1$ için bir yükseltme ve $f$'nin derecesini bulun. $f$'nin kaç sabit noktası vardır?
2. $\frac{3}{8}$ kadar dönme altında çemberin hangi noktaları periyodiktir ve asal periyotları nedir?
3. $\alpha = \sqrt2$ için $d(R_\alpha^n(0), 0) < \frac1{10}$ olan bir $n$ bulun.
:::
