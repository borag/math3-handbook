---
title: Değişmez çemberler
source: content/N10-dynamical-systems/12-area-preserving/05-apm-kam.md
source_hash: "b9218a1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:apm-birkhoff, standart dönüşümün $K = 0.8$ için silindirin bir bandına yakından bakıyor. İki eğri bandı baştan başa geçer ve dönüşüm onları farklı miktarlarda döndürür. İkisinin arasında, tek bir periyodik yörüngenin çevresinde üç adadan oluşan bir zincir durur. Zincirin boşluklarında ikinci bir periyodik yörünge vardır.

::: figure fig:apm-birkhoff {fig=n10-apm-birkhoff panels=1 width=1.0}
$1.2 \le r \le 3.2$ bandında $K = 0.8$ için standart dönüşüm. $r$'nin $2.1$ ile $2.7$ arasındaki $13$ değeri için $(\pi, r)$ noktasından başlayan yörüngeler $3000$ adım boyunca izlenmiştir. $r = 2.1$ ve $r = 2.7$ noktalarından başlayan yörüngeler (vurgulu), dönme sayıları $0.291$ ve $0.425$ olan değişmez çemberleri doldurur. Dolu noktalar, $\theta = \pi$ üzerinden geçen $1/3$ tipindeki yörüngedir. Rezidüsü $0.15$'tir ve üç adanın merkezlerinde bulunur. Boş noktalar, $\theta = 0$ üzerinden geçen $1/3$ tipindeki yörüngedir. Rezidüsü $-0.15$'tir ve adaların birleştiği yerdedir.
:::

Silindirin bir dönüşümünün **değişmez çember**i (invariant circle), silindirin çevresini bir kez dolanan ve dönüşümün kendi üzerine taşıdığı kapalı bir eğridir. $r = c$ eğrileri $T_0$'ın değişmez çemberleridir. Birkhoff, bir burulma dönüşümünün değişmez çemberinin sürekli bir fonksiyonun $r = g(\theta)$ grafiği olduğunu ispatladı [@meiss1992]. Dönüşümün bu çembere kısıtlaması çemberin bir homeomorfizmasıdır, bu yüzden tur cinsinden ölçülen bir $\rho$ dönme sayısı vardır (@def:rotn-rotation-number).

## Poincaré-Birkhoff teoremi

İki değişmez çemberin arasında dönüşüm adım başına bir çemberi $1/3$ turdan az, öbürünü fazla döndürür. Poincaré 1912'de bunun, aralarında $1/3$ tipinde periyodik yörüngeler gerektirdiğini ileri sürdü [@poincare1912] ve Birkhoff bunu bir yıl sonra ispatladı [@birkhoff1913a].

::: remark rem:apm-poincare-birkhoff (Poincaré-Birkhoff teoremi)
$F$, her sınır çemberini kendi üzerine eşleyen, $\mathbb{S} \times [a, b]$ dairesel halkasının alan koruyan bir homeomorfizması olsun. Bir yükseltmenin $r = a$ üzerindeki noktaları $\theta$'nın azalma yönünde, $r = b$ üzerindeki noktaları $\theta$'nın artma yönünde hareket ettirdiğini varsayın. O zaman $F$'nin en az iki sabit noktası vardır.
:::

İspatı bir burulma dönüşümü için özetleyelim. Her $\theta = c$ radyal doğru parçası üzerinde $\theta' - \theta$ yer değiştirmesi $r$ ile birlikte negatif bir değerden pozitif bir değere büyür, bu yüzden tek bir $(c, g(c))$ noktasında sıfır olur. Bu noktaların oluşturduğu $C$ eğrisi dairesel halkayı dolanır ve $F$ onun her noktasını radyal olarak hareket ettirir. Yani $F(C)$ de bir $r = \tilde g(\theta)$ grafiğidir. $r = a$ ile $C$ arasındaki bölge, $r = a$ ile $F(C)$ arasındaki bölgeye aynı alanla gider. Bu yüzden $g - \tilde g$ fonksiyonunun bir tur üzerindeki integrali $0$'dır. Özdeş olarak sıfır değilse işaret değiştirir, dolayısıyla en az iki sıfırı vardır ve her sıfır bir sabit noktadır.

Teorem, $-2\pi p$ kadar kaydırılmış $F^q$'ya uygulanınca, dönme sayıları $p/q$'nun iki yanında olan değişmez çemberler arasındaki her bantta $p/q$ tipinde yörüngeler verir. Burulma dönüşümleri için Birkhoff en az iki yörünge buldu [@katok1995]. @fig:apm-birkhoff içindeki resimde bunlar, @sec:apm-twist kısmında $W$'nin bir minimumu ve bir eyeri olarak bulunan yörüngelerdir. Demek ki dönme sayısı rasyonel olan değişmez çemberler enderdir: adalardan oluşan zincirlere ayrılırlar. Dönme sayısı irrasyonel olan çemberler, bu sayı kesirlerle kötü yaklaşılıyorsa varlığını sürdürür.

## Kolmogorov, Arnold ve Moser teoremi

İrrasyonel bir $\omega$ sayısı şu koşulu sağlıyorsa $\omega$, $c > 0$ ve $\nu \ge 2$ sabitleriyle Diofant koşulunu sağlar:
$$ \Big| \omega - \frac{p}{q} \Big| \ge \frac{c}{q^\nu} \qquad \text{şu tam sayıların her biri için: } p \text{ ve } q \ge 1 . $$ {#eq:apm-diophantine}
Altın sayı $\omega = (\sqrt5 - 1)/2$ bu koşulu $\nu = 2$ ile sağlar. $q \le 1000$ için $q^2 |\omega - p/q|$ değerinin en küçüğü $q = 1$ noktasında $0.381966$'dır. $q = 2, 3, 5, 8, 13$ Fibonacci paydaları için değerler $0.472136$, $0.437694$, $0.450850$, $0.445825$ ve $0.447744$'tür ve bu değerler $1/\sqrt5 = 0.447214$ değerine yakınsar.

::: theorem thm:apm-kam (Standart dönüşüm için KAM teoremi)
$\omega \in (0, 1)$ sayısı Diofant koşulunu sağlasın. Öyle bir $K_0 > 0$ vardır ki $|K| < K_0$ için $T_K$ standart dönüşümünün, $g$ gerçek analitik olmak üzere, $r = g(\theta)$ biçiminde bir değişmez çemberi vardır ve $T_K$ bu çember üzerinde $2\pi\omega$ kadar dönmeye eşleniktir.
:::

Kolmogorov teoremi analitik Hamilton fonksiyonlu akışlar için duyurdu [@kolmogorov1954] ve Arnold ispatladı [@arnold1963]. Moser, dairesel halkanın burulma dönüşümleri için olan sürümü ispatladı [@moser1962]. $K \to 0$ iken teoremin çemberleri, alanı $0$'a giden bir parça dışında sınırlı bir bandın tamamını doldurur [@meiss1992]. Bu yüzden küçük $K$ için çoğu yörünge, @fig:apm-standard içindeki $K = 0.5$ durumunda olduğu gibi düzenlidir.

## Son değişmez çember

Greene, dönme sayısı $\omega$ olan bir çember için bir bilgisayarın uygulayabileceği bir test buldu [@greene1979]. $p/q$, $\omega$'nın en iyi yaklaşımlarını dolaşsın. Altın sayı için bunlar Fibonacci oranlarıdır. $\theta = \pi$ üzerinden geçen $p/q$ tipindeki yörüngenin rezidüsü şudur:
$$ R = \frac{2 - \operatorname{tr} M}{4} , \qquad M = DT_K^q \text{ yörüngenin bir noktasında} . $$ {#eq:apm-residue}
@prop:apm-trace gereğince yörünge, $0 < R < 1$ iken eliptik, $R < 0$ ya da $R > 1$ iken hiperboliktir. `symplectic` paketinin `Residue` fonksiyonu, `PeriodicOrbit` ile bulunan yörüngeden bunu hesaplar:

| $p/q$ | $K = 0.93$ | $K = 0.95$ | $K = 0.9716$ | $K = 1$ |
|---|---|---|---|---|
| $3/5$ | $0.194$ | $0.216$ | $0.242$ | $0.2799$ |
| $8/13$ | $0.1379$ | $0.1829$ | $0.2465$ | $0.3617$ |
| $21/34$ | $0.05366$ | $0.1128$ | $0.2484$ | $0.6875$ |
| $55/89$ | $0.004404$ | $0.03101$ | $0.2487$ | $3.776$ |
| $144/233$ | $6.262 \times 10^{-6}$ | $0.001038$ | $0.2477$ | $388$ |
| $233/377$ | $9 \times 10^{-9}$ | $3.471 \times 10^{-5}$ | $0.2466$ | $4.004 \times 10^{4}$ |

Greene ölçütü şunu söyler: rezidüler $0$'a yakınsıyorsa çember vardır, sınırsız büyüyorsa çember kırılmıştır. Kritik değerin yakınında rezidüler $0.25$'e yakın kalır. Tablo üç davranışı da gösterir ve Greene kritik değeri $K \approx 0.9716$ olarak buldu. @fig:apm-opening içinde, $K = 0.97$ için $377/610$ tipindeki yörüngenin rezidüsü $0.08$'dir ve altın çemberin yakınında bulunur. Ölçüt çok sayıda kanıtla desteklenir ama genel olarak ispatlanmamıştır. MacKay ve Percival, $K > 63/64$ için $T_K$'nin değişmez çemberi olmadığını ispatladı [@mackay1985]. Bu sonuç, Mather'in $K > 4/3$ sınırını iyileştirir [@mather1984]. Kritik değerin üstünde hiçbir çember silindiri baştan başa geçmez ve bir yörünge $r$ yönünde sınırsız tırmanabilir.

::: check chk:apm-kam
1. $T_0$'ın hangi değişmez çemberlerinin dönme sayısı $\frac13$'dir? Bu çemberler periyodik noktalardan mı oluşur?
2. Hiçbir rasyonel sayının @eq:apm-diophantine koşulunu neden sağlamadığını açıklayın.
3. $T_K$'nin $(0, 0)$ sabit noktasının, $0/1$ tipinde bir yörünge olarak görüldüğünde, rezidüsünü bulun.
:::
