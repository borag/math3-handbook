---
title: Hesaplamak
source: content/F8-model-theory/04-quantifier-elimination/09-qelm-computing.md
source_hash: "ca3c24fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:qelm-presburger teoreminin ispatı zaten bir programdır. Bu kısım onu yazar, elle ve Go ile çalıştırır ve ne kadar sürdüğünü sorar.

## Üçlerin ve beşlerin toplamları

::: example ex:qelm-combinations (3'lük ve 5'lik pullar)
Hangi $c$ sayıları, $x, y \geq 0$ tam sayılarıyla $3x + 5y$ biçimindedir? İki niceleyiciyi de şu formülden eleriz:
$$ \exists y \, \exists x \, (0 \leq x \wedge 0 \leq y \wedge 3x + 5y = c) . $$
$y$'yi sabit tutalım. $x = (c - 5y) / 3$ sayısı negatif olmayan bir tam sayı olmalıdır. Dolayısıyla $\exists x$'ten $0 \leq y \wedge 5y \leq c \wedge D_3(c - 5y)$ elde edilir. $c - 5y$ ile $c + y$'nin farkı $6y$ olduğundan son parça $D_3(c + y)$'ye denktir. Şimdi $y$'nin bir alt sınırı, $-1 < y$, ve bir böleni, $3$, vardır. Bir $y$ çözümü varsa, @lem:qelm-test-points lemmasındaki gibi, $0, 1, 2$ arasında da bir çözüm vardır. Sonuç şudur:
$$ \bigl( 0 \leq c \wedge D_3(c) \bigr) \vee \bigl( 5 \leq c \wedge D_3(c + 1) \bigr) \vee \bigl( 10 \leq c \wedge D_3(c + 2) \bigr) . $$
Üç parçada $c$'nin $3$ modülünde kalanları $0$, $2$ ve $1$'dir. Demek ki $2$ dışında ve $1$, $4$ ve $7$ dışında bütün $c \geq 0$ sayıları mümkündür.
:::

## Algoritma

::: algorithm alg:qelm-cooper (Bir niceleyicinin Cooper elemesi)
Girdi: bir $x$ değişkeni ve $\mathcal{L}_{\mathbb{Z}}$'nin niceleyicisiz bir $\varphi$ formülü. Çıktı: $T_{\mathbb{Z}}$ modülünde $\exists x \, \varphi$'ye denk olan niceleyicisiz bir formül.

1. Değillemeleri içeri taşıyın ve $D_m$'nin önündekiler dışında kaldırın. $=$ ve $\neq$ yerine eşitsizlikler koyun.
2. $l$, $x$'in katsayılarının en küçük ortak katı olsun. $x$ içeren her atomik formülü, $x$'in katsayısı $l$ olacak biçimde çarpın. $lx$ yerine $x$ yazın ve $\wedge \, D_l(x)$ ekleyin.
3. $\Delta$, $D_m(x + t)$ ve $\neg D_m(x + t)$ parçalarındaki bütün $m$'lerin en küçük ortak katı olsun. $B$, $t < x$ parçalarındaki $t$ terimlerinin kümesi olsun. $\varphi_{-\infty}$'u oluşturun.
4. $r = 1, \dots, \Delta$ için $\varphi_{-\infty}(r)$'yi ve her $t \in B$ için $\varphi(t + r)$'yi yazın.
5. Bu $\Delta \cdot (1 + \lvert B \rvert)$ formülün tikel evetlemesini döndürün.
:::

Sonuç doğrudur: @thm:qelm-presburger teoreminin ispatı gereğince 1. ve 2. adımlar denk bir formül verir, 3-5. adımlar ise @lem:qelm-test-points lemmasıdır. Formülün, tümel evetlemelerin bir tikel evetlemesi olması gerekmez, çünkü lemma $\wedge$ ve $\vee$ ile kurulan her formüle izin verir. Bu, bir formülü çok daha uzun yapabilen bir adımdan kurtarır.

@fig:qelm-cooper içinde sekiz test noktası sonsuz sayıda tam sayının yerini tutar.

::: figure fig:qelm-cooper {fig=f8-qelm-cooper width=0.95}
$\bigl( (2 < x \wedge x < 6) \vee 9 < x \bigr) \wedge D_4(x)$ için test noktaları. Burada $\Delta = 4$ ve $B = \{2, 9\}$'dur. Formül, kalın parçalarda $4$'ün katı olan $x$'lere izin verir. Algoritma $2$'den sonraki dört tam sayıyı ve $9$'dan sonraki dört tam sayıyı test eder ve $4$ ile $12$'yi bulur. Resim, burada $\bot$ olan $\varphi_{-\infty}$'un dört testini göstermez. Sağdaki parça sonsuza kadar sürer.
:::

`presburger` paketinde bir formülün yalnızca $0 < s$ ve $D_m(s)$ atomik parçaları ve ikincinin değillemesi vardır. `Normal` fonksiyonu 2. adımı yapar, `Points` $\Delta$ ve $B$'yi bulur, `Far` ise $\varphi_{-\infty}$'u oluşturur. Gerisi kısadır.

```go file=examples/F8/presburger/qelm_cooper.go region=cooper
f = Normal(x, f)
delta, lower := Points(x, f)
far := Far(x, f)
var parts []Formula
for r := int64(1); r <= delta; r++ {
    parts = append(parts, far.Sub(x, Num(r)))
    for _, b := range lower {
        parts = append(parts, f.Sub(x, b.Plus(Num(r))))
    }
}
return Any(parts...)
```

Bir cümle için en içteki niceleyiciyle başlayın ve $\forall x$'i $\neg \exists x \, \neg$ olarak yazın. Sonunda hiçbir değişken kalmaz ve doğruluk değeri hesaplanabilir. Program, @ex:qelm-combinations örneğinde eksik olan $c \geq 0$ sayılarının yalnızca $1, 2, 4, 7$ olduğunu doğrular. Bunu bütün $c$'ler için söyleyen cümleye karar verir, dolayısıyla bu, birçok durumun test edilmesinden fazlasıdır.

## Süre

Bir niceleyici, formülün $\Delta \cdot (1 + \lvert B \rvert)$ kopyasını gerektirir ve $\Delta$ büyük olabilir. İlk $n$ tane $p_i$ asalı için $y_i < p_i x$ parçalarından oluşan formülde $\Delta = p_1 \cdots p_n \geq 2^n$ olur (@exr:qelm-steps). Sonraki niceleyici bu daha uzun formülle başlar. Daha iyi bir program zaman kazandırabilir, ama bütün programlar için bir sınır vardır. Fischer ve Rabin bunu, yalnızca $+$ ve $=$ ile doğal sayılar için ispatladı.

::: theorem thm:qelm-fischer-rabin (Fischer ve Rabin, yalnızca ifade)
Şu özelliği olan bir $c > 0$ sabiti vardır. $(\mathbb{N}, +)$ içinde hangi cümlelerin doğru olduğuna karar veren herhangi bir algoritma alın. O zaman bir $n_0$ vardır ve her $n > n_0$ için, algoritmanın $2^{2^{cn}}$'den çok adıma ihtiyaç duyduğu, uzunluğu $n$ olan bir cümle vardır.
:::

İspat [@fischer1974] kaynağındadır ve bu kitabın hiçbir ispatı teoremi kullanmaz. @cor:qelm-pr-complete gereğince böyle bir algoritma vardır. Yazarlar, sınırın belirlenimsiz algoritmalar için de geçerli olduğunu belirtir. $(\mathbb{R}, +)$ için $2^{cn}$ sınırını ispatlarlar. Demek ki bir teori karar verilebilir olup yine de uzun cümleler için erişilemez kalabilir. $\mathbb{N}$ içinde doğru olan, $+$ ve $\cdot$ içeren cümleler için ise hiçbir algoritma yoktur (@cor:inc-church).

::: check chk:qelm-computing

1. Algoritmayı $\exists x \, (y < 2x \wedge 2x < z)$'ye uygulayın. $l$, $\Delta$ ve $B$ nedir, sonuç nedir?
2. $B$ boş olduğu için $\varphi_{-\infty}$'un gerekli olduğu bir formül verin.
3. Algoritma alt sınırların yerine üst sınırları kullanabilir mi?
:::
