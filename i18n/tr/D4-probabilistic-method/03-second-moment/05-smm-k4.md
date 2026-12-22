---
title: "K_4'ün eşiği"
source: content/D4-probabilistic-method/03-second-moment/05-smm-k4.md
source_hash: "eb799cdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi açılıştaki soruyu yanıtlıyoruz. $X$, $G(n, p)$ içindeki $K_4$ kopyalarının sayısı, yani altı ayrıtının hepsi bulunan 4 köşeli kümelerin sayısı olsun. Bir $S$ 4-kümesi için $A_S$, $S$'nin bir $K_4$ oluşturması olayı olsun. O zaman $\mathbb{P}(A_S) = p^6$ ve
$$ \mu = \mathbb{E} X = \binom{n}{4} p^6 . $$ {#eq:smm-k4-mean}
Beklenen değer $n^4 p^6 = (p \, n^{2/3})^6$ mertebesindedir. Dolayısıyla $p \ll n^{-2/3}$ olduğunda 0'a yakınsar, $p \gg n^{-2/3}$ olduğunda sonsuza ıraksar. Burada $p \ll q$, $p/q \to 0$ demektir; $p \gg q$ ise $p/q \to \infty$ demektir. Birinci duruma birinci moment, ikinci duruma ikinci moment karar verir.

## Teorem

::: theorem thm:smm-k4-threshold ($K_4$'ün eşiği) {lean="none: needs copies of `K_4` in `G(n, p)` and their variance; the proof is long"}
$X$, $p = p(n)$ olmak üzere $G(n, p)$ içindeki $K_4$ kopyalarının sayısı olsun.

1. $p \, n^{2/3} \to 0$ ise yüksek olasılıkla $X = 0$ olur.
2. $p \, n^{2/3} \to \infty$ ise yüksek olasılıkla $X > 0$ olur ve olasılıkta $X / \mathbb{E} X \to 1$ olur.
:::

::: proof
1. @eq:fmm-first-moment ve @eq:smm-k4-mean gereğince $\mathbb{P}(X > 0) \le \mu \le n^4 p^6 / 24 = (p \, n^{2/3})^6 / 24 \to 0$ olur.

2. $p \le 1$ ve $n \ge 8$ alabiliriz. @prop:smm-variance-indicators önermesini, $S \ne T$ ve $\lvert S \cap T \rvert \ge 2$ olduğunda $S \sim T$ olan bağıntıyla kullanırız. $\lvert S \cap T \rvert \le 1$ ise $A_S$ ve $A_T$ ayrık ayrıt kümelerine bağlıdır, dolayısıyla bağımsızdır (@fig:smm-delta).

$\lvert S \cap T \rvert = 2$ ise birleşim $6 + 6 - 1 = 11$ ayrıt kaplar. Böyle bir sıralı ikili seçmek için $S$'yi, sonra iki ortak köşeyi $\binom{4}{2} = 6$ yolla, sonra da $T$'nin $S$ dışındaki iki köşesini $\binom{n - 4}{2}$ yolla seçin. $\lvert S \cap T \rvert = 3$ ise birleşim $6 + 6 - 3 = 9$ ayrıt kaplar ve böyle $\binom{n}{4} \cdot 4 \cdot (n - 4)$ ikili vardır. Dolayısıyla
$$ \Delta = \binom{n}{4} \Bigl( 6 \binom{n - 4}{2} p^{11} + 4 (n - 4) \, p^9 \Bigr) . $$
$\mu^2 = \binom{n}{4}^2 p^{12}$'ye böler ve $\binom{n}{4} = n(n - 1)(n - 2)(n - 3)/24$ eşitliğini kullanırız:
$$ \frac{\Delta}{\mu^2} = \frac{72 (n - 4)(n - 5)}{n (n - 1)(n - 2)(n - 3) \, p} + \frac{96 (n - 4)}{n (n - 1)(n - 2)(n - 3) \, p^3} \le \frac{72}{n^2 p} + \frac{96}{(n - 3)^3 p^3} . $$ {#eq:smm-k4-ratio}
Birinci terim için $n (n - 4)(n - 5) \le (n - 1)(n - 2)(n - 3)$'tür, çünkü fark $3n^2 - 9n - 6 \ge 0$'dır. İkinci terim için $n - 4 \le n$'dir.

Şimdi $c = p \, n^{2/3} \to \infty$ olsun. O zaman $n^2 p = c \, n^{4/3} \to \infty$ ve $(n - 3)^3 p^3 \ge (np/2)^3 = c^3 n / 8 \to \infty$ olur. Ayrıca $\mu \ge (n - 3)^4 p^6 / 24 \ge c^6 / 384 \to \infty$ olur. @prop:smm-variance-indicators gereğince $\mathbb{P}(X = 0) \le 1/\mu + \Delta/\mu^2 \to 0$ olur. $\operatorname{Var} X / \mu^2$ üzerindeki aynı sınır ve @eq:smm-concentration, olasılıkta $X / \mu \to 1$ olduğunu verir.
:::

Demek ki $n^{-2/3}$, “bir $K_4$ içerir” özelliği için bir eşiktir. Bunun üstünde, hemen hemen her çizgenin yaklaşık $\binom{n}{4} p^6$ kopyası vardır. $p = c \, n^{-2/3}$'te @eq:smm-k4-ratio içindeki iki terim de 0'a yakınsar, dolayısıyla $\Delta = o(\mu^2)$ eşikte bile geçerlidir. Orada sınır yalnızca $\mu$ sınırlı kaldığı için başarısız olur.

@fig:smm-k4, eşik yakınındaki $\mathbb{P}(X > 0)$'ı $n$'nin üç değeri için gösteriyor. Üç eğri birbirine yakındır, dolayısıyla olasılık esas olarak $c = p \, n^{2/3}$'e bağlıdır.

::: figure fig:smm-k4 {fig=d4-smm-k4 width=1}
$n = 50$, 100 ve 200 ve $c = 0.5, 0.75, \dots, 3$ için, $p = c \, n^{-2/3}$ ile örneklenen 200 $G(n, p)$ çizgesinden bir $K_4$ içerenlerin oranı. Oranlar $c = 1$ yakınında 0'dan $c = 2.5$ yakınında 1'e yükselir. Kesikli eğri $1 - \exp(-c^6/24)$'tür (tohum 5).
:::

$c$ sabit olmak üzere $p = c \, n^{-2/3}$'te sayım dağılımda, beklenen değeri $c^6/24$ olan bir Poisson dağılımına yakınsar; dolayısıyla bir $K_4$ bulunması olasılığı $1 - e^{-c^6/24}$'e, yani kesikli eğriye yakınsar. Bölüm 4 bu limiti ifade eder, Bölüm 9 da ispatlar.

## Öteki küçük çizgeler

Aynı argüman, $v$ köşeli ve $e \ge 1$ ayrıtlı herhangi bir sabit $H$ çizgesi için işler. $H$'nin $K_n$ içindeki bir kopyası, $H$'ye izomorf bir alt çizgedir. $a_H$, $H$'nin otomorfizmalarının sayısı olmak üzere $n (n - 1) \cdots (n - v + 1) / a_H$ kopya vardır. Dolayısıyla $H$'nin $G(n, p)$ içindeki kopyalarının sayısı $X_H$'nin beklenen değeri
$$ \mathbb{E} X_H = \frac{n (n - 1) \cdots (n - v + 1)}{a_H} \, p^e , $$ {#eq:smm-xh-mean}
olur ve bu $n^v p^e$ mertebesindedir. $p \ll n^{-v/e}$ olduğunda 0'a yakınsar, dolayısıyla o zaman yüksek olasılıkla $X_H = 0$ olur. $K_4$ için $v/e = 4/6 = 2/3$'tür. Bir üçgen için $v/e = 1$'dir ve @exr:smm-triangle-threshold, $n^{-1}$'in eşik olduğunu ispatlar. $H$'nin bir parçası $H$'nin kendisinden daha yoğun olduğunda eşik $n^{-v/e}$'den büyüktür ve @sec:smm-limits bir örnek verir.

## Kopyaları sayma

Bütün 4-kümeler üzerinden bir sayım $\binom{n}{4}$ adım alır; daha hızlı bir sayım komşuları izler.

::: algorithm alg:smm-count-k4 ($K_4$ kopyalarını sayma)
1. her $u$ köşesi ve $u$'nun her $v > u$ komşusu için: $C$, $u$ ile $v$'nin ortak $w > v$ komşularının kümesi olsun
2. her $w \in C$ için: $C$ içinde $w$'ye komşu olan $x > w$ köşelerinin sayısını toplama ekleyin
3. toplamı döndürün
:::

$u < v < w < x$ olan her $\{u, v, w, x\}$ kopyası bir kez, en küçük köşesi $u$'da, sonra $v$'de, sonra $w$'de sayılır. `CountK4` programı her köşenin komşularını bir bit kümesi olarak tutar, dolayısıyla iki köşenin ortak komşuları tek bir bit düzeyinde VE işlemidir.

```go file=examples/D4/secondmoment/secondmoment.go region=count-k4
total := 0
for u := 0; u < g.N; u++ {
    for _, v := range members(above(g.adj[u], u)) {
        c := above(and(g.adj[u], g.adj[v]), v)
        for _, w := range members(c) {
            total += count(above(and(c, g.adj[w]), w))
        }
    }
}
return total
```

Test, $K_9$'un $\binom{9}{4} = 126$ kopyası olduğunu ve bu sayımın 20 rastgele çizgede bütün 4-kümeler üzerinden yapılan sayımla uyuştuğunu kontrol eder.

::: check chk:smm-k4
1. $n = 1000$ için hangi $p$'de $\mathbb{E} X = 1$ olur? $p$'yi $n^{-2/3}$'ün bir katı olarak verin.
2. @thm:smm-k4-threshold teoreminin ispatında $\lvert S \cap T \rvert = 1$ olan ikililer neden $\Delta$'nın dışında bırakılır?
3. $p = n^{-1/2}$ olduğunda @eq:smm-k4-ratio içindeki hangi terim daha büyüktür?
:::
