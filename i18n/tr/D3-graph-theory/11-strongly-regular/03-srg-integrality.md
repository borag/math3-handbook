---
title: Tam sayılık koşulu
source: content/D3-graph-theory/11-strongly-regular/03-srg-integrality.md
source_hash: "85ddb829"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ ve $g$ katlılıkları özvektörleri sayar, bu yüzden tam sayıdırlar. @eq:srg-multiplicities içinde bir karekök vardır ve bu, bir parametre kümesi için güçlü bir test verir.

::: theorem thm:srg-integrality (Tam sayılık koşulu) {lean="none: rests on the multiplicities of the eigenvalues"}
$G$, $(n, k, a, c)$ parametreli, $k < n - 1$ olan, bağlantılı bir güçlü düzenli çizge olsun. O zaman şunlardan biri geçerlidir:

1. $f = g$ ve parametreler $(4c + 1, 2c, c - 1, c)$'dir;
2. $\Delta$ bir tam karedir ve $r$ ile $s$ tam sayıdır.
:::

::: proof
$f \ne g$ olsun. @eq:srg-multiplicities gereğince $g - f = (2k + (n - 1)(a - c))/\sqrt\Delta$ sıfırdan farklı bir tam sayıdır, bu yüzden $\sqrt\Delta$ rasyoneldir. Bir tam sayının karekökü ancak ve ancak o tam sayı bir tam kare ise rasyoneldir. Böylece $\sqrt\Delta$ bir tam sayıdır ve $r$ ile $s$, @eq:srg-quadratic denkleminin rasyonel kökleridir. Tam sayı katsayılı bir monik polinomun rasyonel kökü tam sayıdır, bu yüzden $r$ ve $s$ tam sayıdır.

$f = g$ olsun. O zaman $2k + (n - 1)(a - c) = 0$ olur, yani $a - c = -2k/(n - 1)$. $0 < 2k < 2(n - 1)$ olduğundan $a - c$ tam sayısı $-2$ ile $0$ arasındadır ve ikisinden de farklıdır. Demek ki $a - c = -1$ ve $n - 1 = 2k$. Şimdi @eq:srg-relation, $k(k - a - 1) = kc$ biçimini alır, yani $k = a + c + 1 = 2c$. Böylece $a = c - 1$ ve $n = 2k + 1 = 4c + 1$ olur.
:::

::: definition def:srg-conference-graph (Konferans çizgesi)
Bir $c \ge 1$ için $(4c + 1, 2c, c - 1, c)$ parametreli güçlü düzenli bir çizgeye **konferans çizgesi** (conference graph) denir.
:::

::: lean def:srg-conference-graph
:::

$C_5$ döngü çizgesi, $c = 1$ olan konferans çizgesidir ve özdeğerleri $\frac12(-1 \pm \sqrt5)$ irrasyoneldir. @sec:srg-paley kısmında, $p \equiv 1 \pmod 4$ olan her $p$ asalı için bir konferans çizgesi kurulur. @sec:srg-eigenvalues kısmındaki tabloda yer alan diğer bütün çizgelerin özdeğerleri, teoremin dediği gibi tam sayıdır.

Bu koşul, @eq:srg-relation bağıntısını sağlayan pek çok parametre kümesini eler. $(17, 4, 0, 1)$ kümesini alın. Bağıntı geçerlidir, çünkü $4 \cdot 3 = 12 \cdot 1$. Ama $\Delta = 1 + 12 = 13$ bir tam kare değildir ve $f = g$ olması için $k = 8$ gerekir. Demek ki bu parametrelere sahip bir çizge yoktur. $(17, 4, 0, 1)$ parametreli bir çizge, 17 köşeli, 4-düzenli, çevresi 5 ve çapı 2 olan bir çizge olurdu. Böyle bir çizgenin neden olmadığı @sec:srg-moore kısmında görülür.

## Daha fazla koşul

Bazı parametre kümeleri iki testi de geçer, ama yine de bu parametreli bir çizge yoktur. Bu konudaki kitaplarda iki koşul daha vardır [@brouwer2012, Bölüm 9]. Bunları ispatsız veriyoruz.

::: theorem thm:srg-krein (Krein koşulları ve mutlak sınır) {lean="none: needs the Bose-Mesner algebra and its idempotents; the proof is long"}
$G$, $(n, k, a, c)$ parametreli, $0 < c < k < n - 1$ olan ve özdeğerleri $r^f$ ile $s^g$ olan bir güçlü düzenli çizge olsun. O zaman şu eşitsizlikler sağlanır:
$$ (r + 1)(k + r + 2rs) \le (k + r)(s + 1)^2 , \qquad (s + 1)(k + s + 2rs) \le (k + s)(r + 1)^2 , $$ {#eq:srg-krein}
ayrıca $n \le \frac12 f(f + 3)$ ve $n \le \frac12 g(g + 3)$ olur.
:::

$(28, 9, 0, 4)$ kümesi bağıntıyı sağlar, çünkü $9 \cdot 8 = 18 \cdot 4$. Burada $\Delta = 36$ olduğundan $r = 1$ ve $s = -5$, ayrıca $f = 21$ ve $g = 6$. Bunlar tam sayıdır. İkinci Krein eşitsizliği $(-4)(-6) \le 4 \cdot 4$ biçimindedir, yani $24 \le 16$, ve bu yanlıştır.

Testler birlikte bir yöntem verir.

::: algorithm alg:srg-feasible (Bir parametre kümesi için test)
Girdi: dört tam sayı $(n, k, a, c)$.

1. $0 < c < k < n - 1$ ve $0 \le a < k$ değilse, çıktı olarak “hayır” verin
2. $k(k - a - 1) \ne (n - k - 1)c$ ise, çıktı olarak “hayır” verin
3. $t = 2k + (n - 1)(a - c)$ olsun; $t \ne 0$ ise, $\Delta$ bir tam kare değilse ya da $r$, $s$, $f$ ve $g$ tam sayı değilse, çıktı olarak “hayır” verin
4. $r$, $s$, $f$ ve $g$ değerlerini hesaplayın; @eq:srg-krein sağlanmıyorsa ya da $n$ iki mutlak sınırdan birinin üstündeyse, çıktı olarak “hayır” verin
5. çıktı olarak “evet” verin
:::

Testi geçen bir kümeye [olurlu parametre kümesi]{.idx} denir. Test, çizge bağlantılı olsun diye $c > 0$ olduğunu, tümleyeni bağlantılı olsun diye de $c < k$ olduğunu varsayar (@exr:srg-disconnected). `examples/D3/srg` içindeki `Feasible` fonksiyonu bunu uygular:

```go file=examples/D3/srg/srg.go region=feasible
if !(0 < c && c < k && k < n-1 && 0 <= a && a < k) {
    return false, "range"
}
if k*(k-a-1) != (n-k-1)*c {
    return false, "relation"
}
disc := (a-c)*(a-c) + 4*(k-c)
t := 2*k + (n-1)*(a-c) // (g - f) times the square root of disc
if t != 0 {            // not a conference graph: the eigenvalues must be integers
    d, square := isqrt(disc)
    if !square || (a-c+d)%2 != 0 {
        return false, "integrality"
    }
    r, s := (a-c+d)/2, (a-c-d)/2
    if (-k-(n-1)*s)%(r-s) != 0 || (k+(n-1)*r)%(r-s) != 0 {
        return false, "integrality"
    }
}
r, s, f, g := Eigen(p)
const eps = 1e-9
kf := float64(k)
if (r+1)*(kf+r+2*r*s) > (kf+r)*(s+1)*(s+1)+eps || (s+1)*(kf+s+2*r*s) > (kf+s)*(r+1)*(r+1)+eps {
    return false, "krein"
}
if float64(n) > f*(f+3)/2+eps || float64(n) > g*(g+3)/2+eps {
    return false, "absolute"
}
return true, ""
```

$r$ ve $s$ tam sayıları tam sayı karekökünden gelir, bu yüzden 3. adım kayan noktalı sayı kullanmaz. Krein adımı küçük bir toleransla kayan noktalı sayı kullanır, çünkü bir konferans çizgesinin özdeğerleri irrasyoneldir. Testler $n \le 50$ olan 56 olurlu parametre kümesini listeler. Olurlu bir küme için bir çizge bulunmayabilir; notlarda böyle iki küme verilir.

::: check chk:srg-integrality
1. $(21, 10, 4, 5)$ kümesinin @eq:srg-relation bağıntısını sağladığını gösterin ve bunun bir konferans çizgesine mi yoksa tam sayı özdeğerli bir çizgeye mi ait olduğuna karar verin.
2. $(15, 4, 1, 1)$ kümesinin @alg:srg-feasible algoritmasındaki testi geçemediğini gösterin ve hangi adımda takıldığını bulun.
:::
