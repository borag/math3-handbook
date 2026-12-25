---
title: "Dışbükey bir fonksiyonun Legendre dönüşümü"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/02-hmec-legendre.md
source_hash: "7cfabbe1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $q$ noktasını sabit tutar ve $L$'ye yalnızca $v$'nin bir fonksiyonu olarak bakarız. $p$'den $v$'ye geri dönmek için $\partial L/\partial v = p$'yi çözmemiz gerekir. $L$, $v$'ye göre dışbükeyse bu denklem bir maksimumun koşuludur ve $L$ yeterince hızlı büyüdüğünde her zaman bir çözümü vardır.

## Dönüşüm

$f \colon \mathbb{R}^n \to \mathbb{R}$, $C^1$ sınıfından olsun. Bu kısımda iki özellik daha varsayıyoruz:

- $f$ kesin [[convex-function-rn|dışbükeydir]]: $v \ne w$ ve $0 < s < 1$ için $f((1 - s)v + sw) < (1 - s)f(v) + sf(w)$;
- $f$ her doğrusal fonksiyondan daha hızlı büyür: $\lvert v\rvert \to \infty$ iken $f(v)/\lvert v\rvert \to \infty$.

::: definition def:hmec-legendre-transform (Dışbükey bir fonksiyonun dönüşümü)
$f$'nin Legendre dönüşümü şu fonksiyondur:
$$ g(p) = \sup_{v \in \mathbb{R}^n} \bigl( p \cdot v - f(v) \bigr) , \qquad p \in \mathbb{R}^n . $$ {#eq:hmec-transform}
:::

::: lean def:hmec-legendre-transform
:::

$n = 1$ için resmi @fig:hmec-legendre veriyor. $p \cdot v - f(v)$ sayısı, $0$'dan geçen $p$ eğimli doğrunun $f$'nin grafiğinden yüksekliğidir. Aralığın en büyük olduğu yeri ararız. Orada grafiğin teğetinin eğimi $p$'dir.

::: figure fig:hmec-legendre {fig=c8-hmec-legendre width=0.72}
$f(v) = \frac14v^4$'ün $p = 1.5$'teki dönüşümü. $pv$ doğrusu, $0$ ile $(4p)^{1/3}$ arasında grafiğin yukarısındadır. Aralık, grafiğin teğetinin doğruya paralel olduğu $v_*$ noktasında en büyüktür. Yüksekliği $g(p)$'dir ve teğet, düşey ekseni $-g(p)$'de keser.
:::

::: proposition prop:hmec-legendre-involution (Dönüşümün dönüşümü)
$f$, $C^1$ sınıfından ve kesin dışbükey olsun ve her doğrusal fonksiyondan daha hızlı büyüsün. $g$ onun Legendre dönüşümü olsun.

1. Her $p$ için supremuma tam olarak bir $v$ noktasında ulaşılır ve bu nokta $\nabla f(v) = p$'nin biricik çözümüdür. Demek ki $\nabla f \colon \mathbb{R}^n \to \mathbb{R}^n$ birebir örtendir ve $p = \nabla f(v)$ için $g(p) = p \cdot v - f(v)$'dir.
2. $g$ fonksiyonu $C^1$ sınıfındandır ve $\nabla g$, $\nabla f$'nin ters dönüşümüdür. İki dönüşüm de süreklidir.
3. $g$ fonksiyonu kesin dışbükeydir, her doğrusal fonksiyondan daha hızlı büyür ve Legendre dönüşümü $f$'dir.
4. $f$ pürüzsüzse ve [[hessian-matrix|Hesse matrisi]] her noktada pozitif tanımlıysa $g$ pürüzsüzdür. $f$'nin $v$'deki ve $g$'nin $p = \nabla f(v)$'deki Hesse matrisleri birbirinin tersidir.
:::

::: proof
1. $p$'yi sabit tutalım. $h(v) = f(v) - p \cdot v$ fonksiyonu süreklidir ve $h(v) \ge \lvert v\rvert\bigl( f(v)/\lvert v\rvert - \lvert p\rvert \bigr) \to \infty$'dur. @prop:ext-coercive-min gereğince bir minimumu vardır; bu, $\nabla f(v) = p$ olan bir noktadadır. $h$'nin minimumu iki noktada olsaydı, $h$ kesin dışbükey olduğundan, tam ortalarındaki değeri daha küçük olurdu. Son olarak $h$ dışbükeydir, dolayısıyla @thm:convex-critical-global gereğince $\nabla h(v) = 0$ olan her $v$ bir minimumdur. Demek ki bu $v$ biriciktir.

2. $\nabla f(v) = p$'nin çözümü için $v(p)$ yazın. Önce $v(p)$'nin sürekli olduğunu gösterelim. $p_j \to p$ ve $v_j = v(p_j)$ olsun. $v_j$ bir minimum olduğundan $f(v_j) - p_j \cdot v_j \le f(0)$'dır. Buradan, $v_j \ne 0$ olduğunda $f(v_j)/\lvert v_j\rvert \le \lvert p_j\rvert + f(0)/\lvert v_j\rvert$ çıkar. $v_j$'ler sınırlı olmasaydı, sol taraf bir alt dizi boyunca $\infty$'a giderdi, sağ taraf ise sınırlı kalırdı. Demek ki sınırlıdırlar. @thm:bolzano-weierstrass-rn gereğince her alt dizinin, bir $w$ limiti olan bir alt dizisi vardır. O zaman $\nabla f$ sürekli olduğundan $\nabla f(w) = p$'dir, dolayısıyla $w = v(p)$'dir. Buradan $v_j \to v(p)$ çıkar.

    Şimdi $v(p)$'yi $p'$ momentumu için, $v(p')$'yü de $p$ için bir aday olarak alın. Bu şunu verir:
    $$ (p' - p) \cdot v(p) \;\le\; g(p') - g(p) \;\le\; (p' - p) \cdot v(p') . $$ {#eq:hmec-squeeze}
    Demek ki $g(p') - g(p) - (p' - p) \cdot v(p)$, $0$ ile $\lvert p' - p\rvert\,\lvert v(p') - v(p)\rvert$ arasındadır. $v(p') \to v(p)$ olduğundan $g$ fonksiyonu türevlenebilirdir ve $\nabla g(p) = v(p)$'dir; bu da süreklidir.

3. $p_0 \ne p_1$ ve $0 < s < 1$ olmak üzere $p = (1 - s)p_0 + sp_1$, ayrıca $v = v(p)$ olsun. O zaman
    $$ g(p) = (1 - s)\bigl( p_0 \cdot v - f(v) \bigr) + s\bigl( p_1 \cdot v - f(v) \bigr) < (1 - s)g(p_0) + sg(p_1) , $$
    çünkü $\nabla f(v)$ hem $p_0$ hem $p_1$ olamaz. Büyüme için $R > 0$ olsun ve $v = Rp/\lvert p\rvert$ alın. O zaman $g(p) \ge R\lvert p\rvert - \max_{\lvert v\rvert \le R}f(v)$'dir, dolayısıyla yeterince büyük bütün $\lvert p\rvert$'ler için $g(p)/\lvert p\rvert > R - 1$'dir. Demek ki 1. ve 2. maddeler $g$ için geçerlidir. $p \cdot v - g(p)$'nin $p$ üzerinden supremumuna $\nabla g(p) = v$ olan yerde, yani $p = \nabla f(v)$'de ulaşılır. Değeri $p \cdot v - \bigl( p \cdot v - f(v) \bigr) = f(v)$'dir.

4. $\nabla f$'nin türevi, tersinir olan Hesse matrisidir. @thm:inverse-function gereğince $\nabla g$ ters dönüşümü pürüzsüzdür ve $p$'deki türevi ters matristir.
:::

::: lean prop:hmec-legendre-involution
:::

::: corollary cor:hmec-young (Young eşitsizliği)
$\mathbb{R}^n$'deki bütün $v$ ve $p$'ler için
$$ p \cdot v \le f(v) + g(p) , $$ {#eq:hmec-young}
ve eşitlik ancak ve ancak $p = \nabla f(v)$ ise geçerlidir.
:::

::: proof
Bu, $g(p)$'nin bir supremum olarak tanımıdır; eşitlik için @prop:hmec-legendre-involution önermesinin 1. maddesi kullanılır.
:::

::: lean cor:hmec-young
:::

::: example ex:hmec-quadratic (Bir kuadratik form)
Pozitif tanımlı bir $W$ matrisiyle $f(v) = \frac12v \cdot Wv$ için $p = Wv$'dir ve
$$ g(p) = p \cdot W^{-1}p - \tfrac12p \cdot W^{-1}p = \tfrac12p \cdot W^{-1}p . $$
Özel olarak $\frac12\lvert v\rvert^2$ kendi dönüşümüdür, $\frac12m\lvert v\rvert^2$'nin dönüşümü $\lvert p\rvert^2/(2m)$'dir ve @eq:hmec-young, $p \cdot v \le \frac12\lvert v\rvert^2 + \frac12\lvert p\rvert^2$ der.
:::

::: example ex:hmec-quartic ($\frac14\lvert v\rvert^4$'ün dönüşümü)
Burada $\nabla f(v) = \lvert v\rvert^2v$'dir. Bu $p$ ise $\lvert p\rvert = \lvert v\rvert^3$ ve $p \cdot v = \lvert v\rvert^4$'tür. Demek ki
$$ g(p) = \lvert v\rvert^4 - \tfrac14\lvert v\rvert^4 = \tfrac34\lvert p\rvert^{4/3} . $$ {#eq:hmec-quartic}
$n = 1$ ve $p = 8$ için $v = 2$ ve $g(8) = 16 - 4 = 12$ elde ederiz. $f$'nin Hesse matrisi $v = 0$'da $0$'dır, dolayısıyla 4. madde uygulanmaz. Gerçekten de $g$, $C^1$ sınıfındandır, ama $n = 1$ için $g''(p) = \frac13p^{-2/3}$, $0$'ın yakınında sınırlı değildir.
:::

$L$ pürüzsüzse ve her $q$'da $W$ Hesse matrisi pozitif tanımlıysa ve $L$, $v$'nin her doğrusal fonksiyonundan daha hızlı büyüyorsa $L$ hiperdüzenlidir. Gerçekten de $\mathbb{F}L$, @eq:hmec-fl-derivative gereğince bir yerel difeomorfizmadır ve 1. madde gereğince birebir örtendir. Potansiyel enerji, her $q$ için, $L$'yi yalnızca bir sabit kadar kaydırır.

## Dönüşüm için Newton yöntemi

$n = 1$ için, artan bir $f'$ fonksiyonuyla $f'(v) = p$'yi çözmemiz gerekir. Newton yöntemi çözümün yakınında hızlıdır. Ama $f = \frac14v^4$ için $v = 0$ başlangıcında $f''(0) = 0$'dır ve Newton adımı tanımlı değildir. Bu yüzden algoritma, çözümü içeren bir aralık tutar ve bir Newton adımı iyi olmadığında aralığı ikiye böler.

::: algorithm alg:hmec-legendre (Legendre dönüşümü)
1. girdi: $n = 1$ için bu kısmın özelliklerini taşıyan $f$, ayrıca $f'$ ve $f''$ ve bir $p$ sayısı
2. $a = -1$ ve $b = 1$ olsun; $f'(a) > p$ olduğu sürece $a$'yı, $f'(b) < p$ olduğu sürece $b$'yi iki katına çıkarın
3. $v = 0$ olsun
4. yineleyin:
5. $\quad$ $r = f'(v) - p$ olsun; $r = 0$ ise 9. adıma gidin
6. $\quad$ $r < 0$ ise $a = v$, aksi hâlde $b = v$ olsun
7. $\quad$ $w = \frac12(a + b)$ olsun; $f''(v) > 0$ ise ve $\lvert r\rvert$ son değerinin en çok yarısıysa, bunun yerine $w$, $[a, b]$'nin $v - r/f''(v)$'ye en yakın noktası olsun
8. $\quad$ bilgisayarın aritmetiğinde $w = v$ ise 9. adıma gidin; aksi hâlde $v = w$ olsun
9. $v$'yi ve $g(p) = pv - f(v)$'yi döndürün
:::

İlk turda $\lvert r\rvert$'nin son değeri yoktur ve bir Newton adımına izin verilir. 2\. adım sona erer, çünkü $f'$ bütün gerçek değerleri alır ve artandır. Kesin aritmetikte $v$ çözüme yakınsar. 7\. adımın aralığı sonsuz kez ikiye böldüğünü varsayalım. O zaman $b - a \to 0$'dır ve çözüm $a$ ile $b$ arasında kalır. Aksi hâlde $\lvert r\rvert$, belli bir turdan başlayarak her turda yarıya iner, dolayısıyla $f'(v) \to p$ ve @prop:hmec-legendre-involution önermesinin 2. maddesi gereğince $v \to (f')^{-1}(p)$'dir. 5-8. adımlar şu koddur:

```go file=examples/C8/phaseflow/phaseflow.go region=legendre
v, last := 0.0, math.Inf(1)
for i := 0; i < 300; i++ {
    r := df(v) - p
    if r == 0 {
        break
    } else if r < 0 {
        a = v
    } else {
        b = v
    }
    w := a + (b-a)/2
    if h := d2(v); h > 0 && math.Abs(r) <= last/2 {
        w = math.Min(math.Max(v-r/h, a), b)
    }
    if w == v {
        break
    }
    v, last = w, math.Abs(r)
}
return v, p*v - f(v)
```

$f = \frac14v^4$ ve $p = 10$ için aralık ilk başta $[-1, 4]$'tür. $v$'nin değerleri $0$, $2$, $2.166667$, $2.154504$ ve $2.154434692$, sonra da, yazılan bütün basamaklarıyla, $\sqrt[3]{10} = 2.154434690$'dır. $f''(0) = 0$ olduğundan ilk adım bir ikiye bölmedir. Değer $g(10) = 16.158260$'tır. $v$'deki bir $\delta$ hatası $pv - f(v)$'yi az değiştirir, çünkü bu fonksiyonun türevi çözümde $0$'dır.

İki değişken için `Legendre2` fonksiyonu, $f(v) - p \cdot v$'yi Hesse matrisiyle yapılan Newton adımlarıyla azaltır. Fonksiyonu yeterince azaltmayan bir adımı kısaltır. Hesse matrisinin pozitif tanımlı olmadığı yerde $p - \nabla f(v)$ boyunca ilerler.

::: check chk:hmec-legendre
1. $\mathbb{R}$ üzerinde $f(v) = \cosh v$'nin dönüşümünü bulun.
2. $pv \le \frac14v^4 + \frac34\lvert p\rvert^{4/3}$ olduğunu göstermek için $f = \frac14v^4$ ile @cor:hmec-young kullanın. $v = 2$ için eşitlik ne zaman geçerlidir?
3. $f(v) = e^v$ fonksiyonu kesin dışbükeydir. $p > 0$, $p = 0$ ve $p < 0$ için $\sup_v(pv - f(v))$ nedir? Hangi varsayım bozulur?
:::
