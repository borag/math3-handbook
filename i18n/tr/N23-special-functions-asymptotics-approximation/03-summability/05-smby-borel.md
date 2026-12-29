---
title: "Borel yöntemi"
source: content/N23-special-functions-asymptotics-approximation/03-summability/05-smby-borel.md
source_hash: "05829bc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanımın iki biçimi

$n! = \int_0^\infty e^{-t} t^n \, dt$ formülü $a_n = \int_0^\infty e^{-t} \frac{a_n t^n}{n!} \, dt$ verir. Toplam ile integralin sırasını değiştirebilseydik serinin toplamı $\int_0^\infty e^{-t} \sum \frac{a_n t^n}{n!} \, dt$ olurdu. Iraksak bir seri için bu değişiklik yanlıştır. Ama yeni integral yine de yakınsayabilir, çünkü $n!$'e bölmek terimleri küçültür. Borel bu sayıyı bir toplamın tanımı olarak kullandı.

::: definition def:smby-borel (Borel toplamı) {lean="none: Mathlib has no Borel summation"}
$\sum a_n$ öyle bir seri olsun ki
$$ a(t) = \sum_{n=0}^{\infty} \frac{a_n t^n}{n!} $$
serisi bütün $t \ge 0$ için yakınsasın. Şu limit varsa seri *Borel toplanabilirdir*:
$$ s = \lim_{T \to \infty} \int_0^T e^{-t} a(t) \, dt $$ {#eq:smby-borel}
$s$ sayısına serinin **Borel toplamı** (Borel sum) denir.
:::

Bütün $t \ge 0$ için yakınsayan bir kuvvet serisi bütün karmaşık $t$'ler için yakınsar, dolayısıyla $a(t)$ bir tam fonksiyondur.

Kısmi toplamlarla çalışan ikinci bir biçim vardır. $S(t) = \sum_{n \ge 0} \frac{s_n t^n}{n!}$ olsun. $a(t)$ bütün $t$'ler için yakınsıyorsa bu seri de öyledir. Çünkü o zaman her $R > 1$ için $\frac{|a_n|}{n!} \le C_R R^{-n}$ olan bir $C_R$ vardır ve
$$ \frac{|s_n|}{n!} \le \sum_{j=0}^{n} \frac{j!}{n!} \, C_R R^{-j} \le C_R R^{-n} \sum_{j=0}^{n} \frac{R^{n-j}}{(n - j)!} \le C_R e^R R^{-n} , $$
çünkü $\frac{j!}{n!} \le \frac{1}{(n - j)!}$'dir. Borel yönteminin *üstel biçimi*, $t \to \infty$ iken $e^{-t} S(t) \to s$ oluyorsa $\sum a_n$'ye $s$ toplamını verir. Bu, kısmi toplamların bir ortalamasıdır. $e^{-t} \frac{t^n}{n!}$ ağırlıkları Poisson dağılımının ağırlıklarıdır ve ağırlığın çoğu $n = t$ yakınındadır.

İki biçim arasında nasıl bir ilişki vardır? $S' - S$'de $\frac{t^n}{n!}$'nin katsayısı $s_{n+1} - s_n = a_{n+1}$'dir ve bu, $a'$'deki katsayıdır da. Dolayısıyla
$$ \frac{d}{dt} \big( e^{-t} S(t) \big) = e^{-t} \big( S'(t) - S(t) \big) = e^{-t} a'(t) . $$ {#eq:smby-borel-derivative}
0'dan $T$'ye kadar integral alırız ve sağ tarafa kısmi integrasyon uygularız. $s_0 = a_0$ olduğundan bu şunu verir:
$$ e^{-T} S(T) = e^{-T} a(T) + \int_0^T e^{-t} a(t) \, dt . $$ {#eq:smby-borel-forms}
Demek ki iki biçim arasındaki fark $e^{-T} a(T)$'dir. İntegral için $I(T)$ yazın. O zaman $I'(T) = e^{-T} a(T)$'dir ve üstel biçim $E = I + I'$ hakkındadır.

- $E(T) \to s$ ise $I(T) \to s$ olur. Bunu görmek için $I + I' = E$ denklemini $I(0) = 0$ ile çözün. Çözüm $I(T) = e^{-T} \int_0^T e^t E(t) \, dt$'dir. $e^{t - T}$ ağırlıkları pozitiftir, integralleri $1 - e^{-T} \to 1$'dir ve her sabit $[0, T_0]$ aralığının ağırlığı 0'a yakınsar. Demek ki $I(T)$'nin limiti aynıdır.
- Karşıtı yanlıştır. Bir tam fonksiyon olan $a(t) = e^t \sin(e^t)$ için $I(T) = \int_0^T \sin(e^t) \, dt = \int_1^{e^T} \frac{\sin u}{u} \, du$ yakınsar. Ama $e^{-T} a(T) = \sin(e^T)$'nin limiti yoktur, dolayısıyla $E$'nin de yoktur.

Demek ki integral biçimi daha çok seriyi toplar ve üstel biçimle hiçbir zaman çelişmez. Burada “Borel toplanabilir” sözü her zaman integral biçimini anlatır.

::: theorem thm:smby-borel-regular (Borel yöntemi düzenlidir) {lean="none: Mathlib has no Borel summation"}
$\sum a_n$, $s$ toplamıyla yakınsasın. O zaman $a(t)$ bütün $t$'ler için yakınsar, $T \to \infty$ iken $e^{-T} S(T) \to s$ olur ve seri $s$'ye Borel toplanabilirdir.
:::

::: proof
$a_n$ terimleri sınırlıdır, dolayısıyla $a(t)$ bütün $t$'ler için yakınsar. $T_m \to \infty$ pozitif sayılardan oluşan bir dizi olsun. $a_{mn} = e^{-T_m} \frac{T_m^n}{n!}$ matrisinin elemanları pozitif, satır toplamları 1'dir. Sabit $n$ için elemanlar $m \to \infty$ iken 0'a yakınsar. @thm:smby-silverman-toeplitz gereğince matris düzenlidir, dolayısıyla $e^{-T_m} S(T_m) \to s$ olur. Bu her $(T_m)$ dizisi için geçerlidir, o hâlde $T \to \infty$ iken $E(T) = e^{-T} S(T) \to s$ olur. Yukarıdaki ilk madde gereğince $I(T) \to s$'dir.
:::

::: remark rem:smby-borel-shift (İntegral biçimi kararlı değildir)
@eq:smby-borel-derivative gereğince $e^{-T} S(T) - a_0 = \int_0^T e^{-t} a'(t) \, dt$'dir ve $a'(t) = \sum a_{n+1} \frac{t^n}{n!}$, $a_1 + a_2 + \cdots$ serisine aittir. Demek ki $\sum a_n$'nin üstel biçimde toplamı ancak ve ancak ilk terimi atılmış serinin Borel toplamı $s - a_0$ ise $s$'dir. Bu yüzden Borel toplanabilir bir serinin önüne her zaman yeni bir terim koyabiliriz. Ama ilk terimi her zaman atamayız: $e^t \sin(e^t)$'nin serisi, bunu yaparsak Borel toplamını yitirir.
:::

## Geometrik seri

::: proposition prop:smby-borel-geometric (Geometrik serinin Borel toplamı) {lean="none: Mathlib has no Borel summation"}
$z \in \mathbb{C}$ olsun. $\sum_{n \ge 0} z^n$ serisi ancak ve ancak $\operatorname{Re} z < 1$ ise Borel toplanabilirdir ve o zaman Borel toplamı $\frac{1}{1 - z}$'dir. Üstel biçim seriyi aynı $z$'ler için toplar.
:::

::: proof
Burada $a(t) = \sum \frac{(zt)^n}{n!} = e^{zt}$'dir. $z = 1$ için integral $I(T) = T$'dir ve limiti yoktur. $z \ne 1$ için
$$ I(T) = \int_0^T e^{(z - 1) t} \, dt = \frac{1 - e^{(z - 1) T}}{1 - z} . $$
$\operatorname{Re} z < 1$ ise $e^{(z-1)T} \to 0$'dır ve limit $\frac{1}{1 - z}$'dir. $\operatorname{Re} z > 1$ ise $|e^{(z-1)T}| \to \infty$'dur. $\operatorname{Re} z = 1$ ve $z \ne 1$ ise $e^{(z-1)T}$ birim çember üzerinde $|z - 1| > 0$ sabit hızıyla döner ve limiti yoktur.

@eq:smby-borel-forms gereğince üstel biçim için $E(T) = I(T) + e^{(z-1)T}$'dir. $\operatorname{Re} z < 1$ için limiti aynıdır. $E$'nin bir limiti varsa $I$'nın da vardır, dolayısıyla başka hiçbir $z$ olanaklı değildir.
:::

$1 + z + z^2 + \cdots$ serisi yalnızca $|z| < 1$ için yakınsar ve Abel yöntemi onu $|z| \le 1$, $z \ne 1$ için toplar. Borel yöntemi seriyi bir yarı düzlemde toplar. Bu yarı düzlemde toplam her zaman $\frac{1}{1 - z}$ holomorf devamının değeridir. @fig:smby-regions bu kümeyi, @sec:smby-euler kısmındaki bir Euler yönteminin diskiyle birlikte gösterir.

::: figure fig:smby-regions {fig=n23-smby-regions width=0.78}
Yöntemlerin $\sum z^n$ geometrik serisini topladığı yerler. Olağan yakınsaklık: $|z| < 1$ açık diski (koyu). @sec:smby-euler kısmındaki $(E, 2)$ ortalamaları: $|z + 2| < 3$ açık diski (açık renk). Borel yöntemi: düşey doğrunun solundaki $\operatorname{Re} z < 1$ yarı düzlemi. Üçünün de sınırında, toplamın kutbu olan $z = 1$ noktası vardır.
:::

::: example ex:smby-borel-powers (1 - 2 + 4 - 8 + ... serisi)
$z = -2$ için Borel toplamı $\frac13$'tür; doğrusal ve kararlı bir kuralın verebileceği tek değer budur. $T$'ye kadar integral $\frac13 (1 - e^{-3T})$'dir. $T = 2$'de şimdiden $0.33251$'dir, $T = 5$'te ise hata $1.0 \cdot 10^{-7}$'dir. Abel yöntemi bu seriyi toplamaz, çünkü $\sum (-2)^n x^n$, $x > \frac12$ için ıraksar.
:::

## Faktöriyeller gibi büyüyen bir seri

Yöntem $x > 0$ için $1 - x + 2! \, x^2 - 3! \, x^3 + \cdots$ ile ne yapar? Bu seri her $x$ için ıraksar. Burada
$$ a(t) = \sum_{n=0}^{\infty} (-1)^n (xt)^n = \frac{1}{1 + xt} \qquad \text{yalnızca şunlar için: } 0 \le t < \frac1x . $$
$t \ge \frac1x$ için $a(t)$ serisi ıraksar. Demek ki $\sum (-1)^n n! \, x^n$, @def:smby-borel gereğince Borel toplanabilir *değildir*. Ama $\frac{1}{1 + xt}$ fonksiyonu $[0, \infty)$'un tamamının yakınında holomorftur ve $a(t)$'nin tek devamıdır. Onu kullanırsak şu sayıyı elde ederiz:
$$ S(x) = \int_0^\infty \frac{e^{-t}}{1 + xt} \, dt . $$ {#eq:smby-factorial}
Örneğin $S(1) = 0.5963473623$'tür; Euler'in $1 - 1 + 2 - 6 + 24 - \cdots$ serisine iliştirdiği sayı budur. Bu, $a(t)$'nin pozitif eksen boyunca bir devamıyla, daha geniş anlamda Borel yöntemidir. Onu Bölüm 5 inceler. Orada $S(x)$, asimptotik serisi ıraksak olan bir fonksiyonun ilk örneğidir ve daha geniş yöntem fonksiyonu serisinden yeniden bulur.

::: pitfall pit:smby-borel-continuation (Hangi yöntemi kullandığınızı söyleyin)
Birçok metin daha geniş yönteme de “Borel toplaması” der. $\sum (-1)^n n! \, x^n$ için “Borel toplanabilir mi?” sorusunun cevabı bu seçime bağlıdır. @def:smby-borel ile cevap hayırdır.
:::

::: check chk:smby-borel
1. $\sum_{n \ge 0} (-1)^n (n + 1)$ serisinin Borel toplamını $a(t)$'den bulun ve Abel toplamıyla karşılaştırın.
2. $\sum_{n \ge 0} i^n$ Borel toplanabilir midir? $\sum_{n \ge 0} (1 + i)^n$ Borel toplanabilir midir?
3. $a(t) = e^t \sin(e^t)$ için $e^{-T} S(T)$'yi, bir limite yakınsayan bir terim farkıyla hesaplayın ve üstel biçimin neden bir toplam vermediğini söyleyin.
:::
