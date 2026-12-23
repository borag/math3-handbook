---
title: "Çift katlı noktalar"
source: content/G7-algebraic-varieties/06-plane-curves/05-pcrv-double.md
source_hash: "8d7514c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuvvet serileriyle verilen koordinatlar

$y^2 = x^2 + x^3$ düğümünün ve $y^2 = x^2$ doğru çiftinin orijindeki tekilliği aynı olmalıdır. $\operatorname{char} k \ne 2$ ise $1 + x$'in $k[[x]]$ içinde bir karekökü vardır. $X = x\sqrt{1 + x}$ ile düğümün denklemi $y^2 = X^2$ olur. Bu yüzden koordinat olarak kuvvet serilerine izin veririz.

$M = (x, y)$, $k[[x, y]]$'nin maksimal ideali olsun. Tersinir elemanlar, sabit terimi $0$'dan farklı olan kuvvet serileridir. $X, Y \in M$'nin doğrusal kısımları doğrusal bağımsız olsun. O zaman $\varphi(g) = g(X, Y)$ yerine koyması $k[[x, y]]$ halkasının bir otomorfizmasıdır. Gerçekten, üçüncü maddesinin kuvvet serileri için ispatı aynı olan @prop:pcrv-invariant gereğince $\varphi$ her $g$'nin mertebesini korur, dolayısıyla birebirdir. Örtendir: mertebesi en az $j$ olan bir $h$ verildiğinde, derecesi $j$ olan tek terimlilerin bir $g$ doğrusal bileşimi için $h - \varphi(g) \in M^{j + 1}$'dir, çünkü $X$ ve $Y$'nin doğrusal kısımları bağımsızdır. Bunu tekrarlar ve $g$ terimlerini toplarız. Ters dönüşüm de mertebeyi korur, dolayısıyla o da bir yerine koymadır. $\varphi$'ye *formal koordinat değişikliği* deriz.

::: definition def:pcrv-equivalent (Formal denklik)
$f$ ve $g$, $f(p) = 0$ ve $g(q) = 0$ olan sıfırdan farklı polinomlar olsun. $p$ ve $q$'yu orijine taşıyın. $\varphi(f) = ug$ olan bir $\varphi$ formal koordinat değişikliği ve bir $u \in k[[x, y]]$ tersinir elemanı varsa $f$'nin $p$ noktasına ve $g$'nin $q$ noktasına **formal denk tekillikler** (formally equivalent singularities) denir.
:::

::: lean def:pcrv-equivalent
:::

Formal koordinat değişikliklerinin bileşkesi ve tersi alınabildiğinden bu bir denklik bağıntısıdır. @prop:pcrv-invariant gereğince formal denk noktaların katlılıkları aynıdır ve en düşük dereceli kısımları doğrusal bir değişiklik ve sabit bir çarpan farkıyla aynıdır. Demek ki teğet doğrularının sayısı eşittir.

## Tam kareye tamamlama

$\operatorname{char} k \ne 2$ ve $f$'nin orijindeki katlılığı $2$ olsun. $y^2 + by + c$'de $y = u - b/2$ yerine koyması doğrusal terimi yok eder ve $-b/2$ türevin sıfırıdır. Aynısını $k[[x]]$ içindeki katsayılarla yaparız.

::: lemma lem:pcrv-square (Tam kareye tamamlama) {lean="none: the solution a of f_y(x, a(x)) = 0 needs the implicit function theorem for formal power series, which Mathlib does not have"}
$\operatorname{char} k \ne 2$ olsun ve $f \in k[x, y]$'nin orijindeki katlılığı $2$ olsun ve $f$, $c \ne 0$ olan bir $cy^2$ terimi içersin. $f_y = \partial f/\partial y$ olmak üzere $a(0) = 0$ ve $f_y(x, a(x)) = 0$ olan tek bir $a \in k[[x]]$ vardır. Bu $a$ ile
$$ f(x, a(x) + u) = g(x) + e(x, u)\,u^2 , \qquad g(x) = f(x, a(x)) , $$ {#eq:pcrv-square}
eşitliği geçerlidir; burada $g \in k[[x]]$, $0$'dır ya da mertebesi en az $2$'dir ve $e$, $k[[x, u]]$'nun bir tersinir elemanıdır.
:::

::: proof
$A = k[[x]]$ halkası, maksimal ideali $(x)$ olan tam bir yerel halkadır (@prop:acmp-power-series ve @prop:acmp-local). $f_y$'yi $A$ üzerinde $y$'nin bir polinomu olarak görün. $f$'nin katlılığı $2$ olduğundan $f_y$ türevinin sabit terimi yoktur, dolayısıyla $f_y(x, 0) \in (x)$'tir. $f_y$'nin $y$'ye göre türevinin orijindeki değeri $2c \ne 0$'dır. Demek ki @prop:acmp-hensel, $f_y(x, a) = 0$ ve $a \in (x)$ olan tek bir $a \in A$ verir.

$f(x, a + u) \in A[u]$ polinomunu $u$'nun kuvvetlerine göre açın. Sabit terim $g = f(x, a)$'dır ve $u$'nun katsayısı $f_y(x, a) = 0$'dır. Demek ki @eq:pcrv-square bir $e \in A[u]$ ile geçerlidir. $f$'nin bütün terimlerinin derecesi en az $2$'dir ve $a \in (x)$'tir, dolayısıyla $g \in (x^2)$'dir. $x$ modülünde $a = 0$'dır, dolayısıyla $f(0, u) = g(0) + e(0, u)u^2$'dir ve $u^2$'nin katsayısı $e(0, 0) = c$ verir. Demek ki $e$ bir tersinir elemandır.
:::

::: theorem thm:pcrv-double-points (Çift katlı noktalar) {lean="none: Mathlib has no formal implicit function theorem and no Weierstrass preparation in two variables, which the normal forms of double points need"}
$\operatorname{char} k \ne 2$, $f \in k[x, y]$ sıfırdan farklı ve $p$, $m_p(f) = 2$ olan bir nokta olsun.

1. $f$'nin hiçbir katlı çarpanı $p$'de sıfır olmuyorsa, $p$'nin $y^2 = x^{n + 1}$ üzerindeki orijine formal denk olduğu tek bir $n \ge 1$ vardır.
2. $f$'nin katlı bir çarpanı $p$'de sıfır oluyorsa $p$, $y^2 = 0$ üzerindeki orijine formal denktir ve $n \ge 1$ olan $y^2 = x^{n + 1}$ eğrilerinin hiçbirinin üzerindeki orijine formal denk değildir.
:::

::: definition def:pcrv-type ($A_n$ tipleri)
Teoremin birinci durumunda $p$, **$A_n$ tipinde çift katlı nokta** (double point of type $A_n$) ya da $f$'nin bir $A_n$ noktasıdır. $A_2$ tipinde bir noktaya *sivri nokta*, $A_3$ tipinde bir noktaya *değme düğümü* (tacnode) denir.
:::

::: lean def:pcrv-type
:::

@fig:pcrv-double ilk dört tipi gösterir.

::: figure fig:pcrv-double {fig=g7-pcrv-double width=0.95}
$n = 1, 2, 3, 4$ için $y^2 = x^{n + 1}$ eğrileri. $n$ tek sayıysa iki dal vardır, $y = x^{(n + 1)/2}$ ve $y = -x^{(n + 1)/2}$. $n$ çift sayıysa yalnız bir dal vardır.
:::

::: proof
$p$'yi orijine taşıyın. En düşük dereceli $f_2$ kısmı sıfırdan farklı bir kuadratik formdur. Doğrusal bir koordinat değişikliğinden sonra $y^2$'deki katsayısı $0$ değildir. $a$, $g$ ve $e$'yi @lem:pcrv-square lemmasından alın.

*Adım 1: normal formlar.* $x$ ve $a(x) + y$'nin yerine konması bir formal koordinat değişikliğidir ve $f$'yi $g(x) + e(x, y)y^2$'ye taşır. $g = 0$ ise bu, bir tersinir eleman çarpı $y^2$'dir. $g \ne 0$ ise $n + 1 \ge 2$ onun mertebesi olsun ve bir $w \in k[[x]]$ tersinir elemanıyla $g = -wx^{n + 1}$ yazın. O zaman
$$ g + ey^2 = w\,(s^2y^2 - x^{n + 1}) , \qquad s^2 = \frac{e}{w} . $$ {#eq:pcrv-normal}
$e/w$ tersinir elemanının $k[[x, y]]$ içinde bir $s$ karekökü vardır: sabit teriminin $k$'de bir karekökü vardır ve $2 \ne 0$ olduğundan @prop:acmp-hensel, $T^2 - e/w$'nin bu basit kökünü yükseltir. $x$ ve $sy$'nin yerine konması, $y^2 - x^{n + 1}$'i $s^2y^2 - x^{n + 1}$'e taşıyan bir formal koordinat değişikliğidir. Demek ki $p$, $y^2 = x^{n + 1}$ üzerindeki orijine formal denktir.

*Adım 2: $n$ belirlidir.* $r \ge 2$ ile $q = y^2 - x^r$ olsun. $r$'nin, şu koşulu sağlayan en büyük $j$ sayısı olduğunu gösteririz:
$$ q \in (v^2) + M^j \qquad \text{şu kümenin bir elemanı için: } v \in M \setminus M^2 . $$ {#eq:pcrv-invariant-n}
Tersinir elemanlar ve formal koordinat değişiklikleri $M^j$ ve $M \setminus M^2$ kümelerini koruduğundan bu sayı formal denk noktalar için aynıdır. $j = r$ için $v = y$ alın. Şimdi $h \in M^{r + 1}$ ve herhangi bir $c \in k[[x, y]]$ ile $q = cv^2 + h$ olduğunu varsayın. $y$'ye göre türev şudur:
$$ 2y = v\,(2c\,v_y + c_y\,v) + h_y , \qquad h_y \in M^r . $$
Demek ki $h' \in M^r$ ve bir $b$ ile $y = bv + h'$'dür. $r \ge 2$ olduğundan sol tarafın $y$ doğrusal kısmı, $v$'nin doğrusal kısmının $b(0)$ katıdır. Demek ki $b$ bir tersinir elemandır ve $v = b^{-1}(y - h')$'dür. O zaman $v^2 - b^{-2}y^2 \in M^{r + 1}$'dir, çünkü $yh'$ ve $h'^2$ oradadır. Buradan $y^2 - x^r - cb^{-2}y^2 \in M^{r + 1}$ çıkar. Ama sol taraftaki $x^r$ terimini hiçbir terim götüremez. Bu bir çelişkidir.

*Adım 3: katlı çarpanlar.* Önce $h$, $f$'nin $h(p) = 0$ olan katlı bir çarpanı olsun ve $g \ne 0$ olduğunu varsayın. Adım 1 gereğince bir formal koordinat değişikliği ve bir tersinir elemanla çarpma, $f$'yi $r \geq 2$ olan $q = y^2 - x^r$'ye taşır. Bunlar $h$'yi, $q = H^2t$ olan bir $H \in M$'ye taşır. $y$'ye göre türev, $H$'nin $2y$'yi böldüğünü gösterir. Demek ki $2y = Hb$'dir. $y$'nin mertebesi $1$, $H$'ninki en az $1$'dir, dolayısıyla $b$ bir tersinir elemandır. Bu nedenle $y^2$, $q$'yu böler ve $y = 0$, $x^r = 0$ verir; bu bir çelişkidir. Demek ki $g = 0$'dır ve $p$, $y^2 = 0$ üzerindeki orijine formal denktir. Hiçbir $y^2 = x^r$ üzerindeki orijine denk değildir: $y^2$ için @eq:pcrv-invariant-n koşulu bütün $j$'ler için geçerlidir.

Şimdi $f$'nin hiçbir katlı çarpanının $p$'de sıfır olmadığını varsayın. $g \ne 0$ olduğunu göstermeliyiz. $f_0$, $f$'nin $p$'de sıfır olan indirgenemez çarpanlarının çarpımı olsun. O zaman $f_1(p) \ne 0$ ile $f = f_0f_1$'dir ve $f_0$'ın katlı çarpanı yoktur. @prop:pcrv-finite-singular gereğince $f_0$, $\partial f_0/\partial x$, $\partial f_0/\partial y$ polinomlarının yalnızca sonlu sayıda ortak sıfırı vardır. $J$, bunların ürettiği ideal olsun. $c(p) \ne 0$ olan ve $p$'den farklı ortak sıfırlarda sıfır olan bir $c$ polinomu seçin. O zaman $cx$ ve $cy$, $V(J)$ üzerinde sıfırdır. Nullstellensatz gereğince (@thm:nlst-strong) $(cx)^N, (cy)^N \in J$ olan bir $N$ vardır. $c$, $k[[x, y]]$'nin bir tersinir elemanı olduğundan $x^N$ ve $y^N$, $J\,k[[x, y]]$ içindedir.

$g = 0$ olduğunu varsayın. O zaman adım 1, bir $t$ tersinir elemanı ve bir $v \in M \setminus M^2$ elemanıyla $f_0 = tv^2$ verir. Demek ki $v$, $f_0$'ı ve onun iki türevini, dolayısıyla $x^N$ ve $y^N$'yi böler. Bir formal koordinat değişikliği $y$'yi $v$'ye taşır. Demek ki $k[[x, y]]/(v)$, bir tamlık bölgesi olan $k[[x, y]]/(y) \cong k[[x]]$'e izomorftur. Bu tamlık bölgesinde $x^N$ ve $y^N$ $0$'dır, dolayısıyla $x$ ve $y$ $0$'dır. Bu, $M = (v)$ demektir, ama $M/M^2$'nin boyutu $2$'dir. Bu çelişki $g \neq 0$ olduğunu ispatlar.
:::

Bir karekök gerekti ve başka hiçbir kök gerekmedi. Demek ki teorem, karakteristik $n + 1$'i böldüğünde de geçerlidir.

## Tipi okumak

Teğetlerin sayısı bir değişmez olduğundan, bir düğüm $A_1$ tipinde bir noktadır. $n \ge 2$ için tek bir teğet doğru vardır ve $y^2 = x^{n + 1}$'in teğeti, iki kez, $y = 0$'dır.

::: example ex:pcrv-tacnode ($A_3$ tipinde bir nokta)
$\operatorname{char} k \ne 2$ ve $f = y^2 - x^4 - x^5$ olsun. Burada $f_y = 2y$'dir, dolayısıyla $a = 0$'dır ve $g = -x^4(1 + x)$'in mertebesi $4$'tür. Orijin $A_3$ tipinde bir noktadır, yani bir değme düğümüdür. $k[[x, y]]$ içinde denklem $(y - x^2\sqrt{1 + x})(y + x^2\sqrt{1 + x})$ biçiminde çarpanlara ayrılır. $f$, $k[x, y]$ içinde indirgenemez olduğu hâlde, bunlar teğeti aynı olan iki pürüzsüz daldır.

@ex:pcrv-hidden örneğindeki $f = (y - x^2)^2 + y^3$ polinomu için $f_y = 2(y - x^2) + 3y^2$ elde ederiz. Sıfır $a = x^2 - \frac{3}{2}x^4 + \cdots$'tür. O zaman $g = (a - x^2)^2 + a^3 = x^6 + \cdots$'dır ve tip $A_5$'tir.
:::

$\mathbb{R}$ üzerinde $e/w$ tersinir elemanı negatif olabilir ve o zaman karekökü yoktur. Demek ki $n$ tek sayıyken iki gerçek form vardır: $y^2 = x^{n + 1}$ ve $y^2 = -x^{n + 1}$. İkincisinin, @fig:pcrv-real-node içindeki gibi, yalıtılmış bir gerçek noktası vardır.

::: figure fig:pcrv-real-node {fig=g7-pcrv-real-node width=0.8}
$y^2 = x^3 + x^2$ ve $y^2 = x^3 - x^2$'nin düğümleri. İkincisinin teğetleri $y = \pm ix$'tir ve gerçek resim yalnızca yalıtılmış bir nokta gösterir. $\mathbb{C}$ üzerinde iki noktanın da tipi $A_1$'dir.
:::

## Tip için bir program

$x^N$ modülünde hesaplarsak lemma aynı zamanda bir algoritmadır. $\tilde{a} \in (x)$, $x^j$ modülünde $a$ ile çakışsın. $f_y(x, y) - f_y(x, a)$, $y - a$ ile sabit terimi $2c$ olan bir kuvvet serisinin çarpımı olduğundan, $\tilde{a} - f_y(x, \tilde{a})/(2c)$ serisi $x^{j + 1}$ modülünde $a$ ile çakışır.

::: algorithm alg:pcrv-double-type (Bir çift katlı noktanın tipi)
*Girdi:* orijindeki katlılığı $2$ olan bir $f \in k[x, y]$, $\operatorname{char} k \ne 2$ ve bir $N \geq 3$ sayısı. *Çıktı:* $n + 1 < N$ ise $n$ sayısı. Değilse yanıt $0$'dır; bu, $n + 1 \ge N$ olduğu ya da katlı bir çarpanın orijinde sıfır olduğu anlamına gelir.

1. $y^2$'nin katsayısı $0$ ise, bu katsayıyı $0$'dan farklı yapan bir $t \in k$ için $x$'in yerine $x + ty$ koyun. $c$ bu katsayı olsun.
2. $a = 0$ ile başlayın ve $a$'nın yerine $x^N$ modülünde $a - f_y(x, a)/(2c)$ koyun; bunu toplam $N$ kez yapın.
3. $x^N$ modülünde $g = f(x, a)$'yı hesaplayın. $g \ne 0$ ise $\operatorname{ord}(g) - 1$'i, değilse $0$'ı döndürün.
:::

```go file=examples/G7/curves/curves.go region=type
half := inverse(2*f.at(0, 2), p) // f has a term c y^2 with c != 0
fy := f.derivativeY(p)
a := make([]int, prec) // the power series a(x) modulo x^prec
for range prec {
    for i, c := range fy.series(a, p) { // the coefficients of f_y(x, a(x))
        a[i] = mod(a[i]-half*c, p)
    }
}
for i, c := range f.series(a, p) { // the coefficients of f(x, a(x))
    if c != 0 {
        return i - 1
    }
}
return 0
```

$\mathbb{F}_7$ üzerinde $f = (y - x^2)^2 + y^3$ için program $a = x^2 + 2x^4 + \cdots$'ü ve $A_5$ tipini bulur. $\mathbb{F}_7$'de $-\frac{3}{2} = 2$ olduğundan bu, elle yapılan hesapla uyuşur.

::: check chk:pcrv-double
1. $\operatorname{char} k \ne 2$ iken $y^2 = x^2y + x^3$ ve $y^2 = 2x^3y$ üzerindeki orijinin tipini bulun.
2. @def:pcrv-equivalent içindeki $u$ tersinir elemanı teoremin ispatında neden işe yarar?
3. $\operatorname{char} k = 2$ olsun. $xy = 0$ üzerindeki orijinin, $n \ge 1$ olan hiçbir $y^2 = x^{n + 1}$ eğrisi üzerindeki orijine formal denk olmadığını gösterin. Teoremin ispatının hangi adımı bozulur?
:::
