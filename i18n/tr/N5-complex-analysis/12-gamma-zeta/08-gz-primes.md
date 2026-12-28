---
title: Sıfırlar ve asallar
source: content/N5-complex-analysis/12-gamma-zeta/08-gz-primes.md
source_hash: "6b93f400"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann'ın makalesi, kritik şeritteki $\zeta$ sıfırlarını asallarla ilişkilendirdi. $\pi(x)$, $p \le x$ olan asalların sayısı olsun. Büyük $x$ için $\pi(x)$, $x / \ln x$'e yakındır. Bu kısım, sıfırlarla ilgili, bu yasayı veren olguyu ispatlar; yasayı ve Riemann hipotezini de ifade eder.

## Re s = 1 doğrusu üzerinde sıfır yoktur

$\operatorname{Re} s > 1$ için yarı düzlem basit bağlantılıdır ve $\zeta$'nın orada sıfırı yoktur, bu yüzden $\zeta$'nın bir logaritması vardır (@cor:cint-log-simply-connected). Euler çarpımı @eq:gz-euler-product ve $-\ln(1 - w) = \sum_{k \ge 1} w^k / k$ serisi bunlardan birini verir:
$$ \log \zeta(s) = \sum_p \sum_{k = 1}^{\infty} \frac{1}{k \, p^{ks}} . $$ {#eq:gz-log-zeta}
Bunun gerçek kısmı $\ln |\zeta(s)|$'dir. $s = \sigma + it$ ile $p^{-kit}$ sayısının gerçek kısmı $\cos(kt \ln p)$'dir.

::: theorem thm:gz-no-zeros-line (Re s = 1 doğrusu üzerinde sıfır yoktur)
Her gerçek $t \ne 0$ için $\zeta(1 + it) \ne 0$.
:::

::: proof
Her gerçek $\phi$ için şu eşitlik geçerlidir:
$$ 3 + 4 \cos \phi + \cos 2\phi = 2 (1 + \cos \phi)^2 \ge 0 . $$
$\sigma > 1$ olsun. @eq:gz-log-zeta denkleminin gerçek kısmını $\sigma$, $\sigma + it$ ve $\sigma + 2it$ noktalarında, $3$, $4$ ve $1$ ağırlıklarıyla alın:
$$ \ln \big| \zeta(\sigma)^3 \zeta(\sigma + it)^4 \zeta(\sigma + 2it) \big| = \sum_p \sum_{k \ge 1} \frac{3 + 4 \cos \phi_{p,k} + \cos 2\phi_{p,k}}{k \, p^{k\sigma}} \ge 0 , $$
burada $\phi_{p,k} = kt \ln p$'dir. Böylece $P(\sigma) = \zeta(\sigma)^3 \zeta(\sigma + it)^4 \zeta(\sigma + 2it)$ çarpımı için $|P(\sigma)| \ge 1$ olur.

$\zeta(1 + it) = 0$ olduğunu varsayın. O zaman $\zeta$'nın $1 + it$ noktasında bir $m \ge 1$ mertebesinden sıfırı vardır ve $1$'e yakın $\sigma$ için $|\zeta(\sigma + it)| \le C (\sigma - 1)$ olur. @thm:gz-zeta-continuation gereğince $1$ yakınında $|\zeta(\sigma)| \le \frac{2}{\sigma - 1}$ olur. $2t \ne 0$ olduğundan $\zeta$, $1 + 2it$ noktasında holomorftur ve $\zeta(\sigma + 2it)$ sınırlı kalır. Dolayısıyla şu eşitsizlik geçerlidir:
$$ |P(\sigma)| \le \frac{8}{(\sigma - 1)^3} \cdot C^4 (\sigma - 1)^4 \cdot C' = 8 C^4 C' (\sigma - 1) , $$
ve bu ifade $\sigma \to 1^+$ iken $0$'a yakınsar. Bu, $|P(\sigma)| \ge 1$ ile çelişir.
:::

::: lean thm:gz-no-zeros-line
:::

## Asal sayı teoremi

::: theorem thm:gz-prime-number (Asal sayı teoremi)
$x \to \infty$ iken şu bağıntı geçerlidir:
$$ \pi(x) \sim \frac{x}{\ln x} , \quad \text{yani,} \quad \lim_{x \to \infty} \frac{\pi(x) \ln x}{x} = 1 . $$
:::

::: lean thm:gz-prime-number
:::

Hadamard [@hadamard1896] ve de la Vallée Poussin [@vallee1896] bunu 1896'da birbirinden bağımsız olarak ispatladı. Her iki ispat da @thm:gz-no-zeros-line sonucuna, $\operatorname{Re} s = 1$ doğrusu yakınında $\zeta$ için bazı sınırlara ve $\zeta'(s)/\zeta(s)$ fonksiyonunun bir kontur integraline dayanır. Analitik sayı teorisi cildi eksiksiz bir ispat verir. $x = 10^6$ için $\pi(x) = 78498$ ve $x / \ln x \approx 72382$ olur, yani oran $1.08$'dir. Oran $1$'e yavaş yakınsar.

## Riemann hipotezi

Riemann, şeritteki ilk sıfırları hesapladı ve hepsinin kritik doğru üzerinde olmasının olası olduğunu yazdı [@riemann1859]. Bu iddiaya **Riemann hipotezi** (Riemann hypothesis) denir: $\zeta$'nın $0 < \operatorname{Re} s < 1$ kritik şeridindeki her sıfırının gerçek kısmı $\frac12$'dir. Aralık 2026 itibarıyla bu iddianın hakemli bir ispatı da hakemli bir çürütmesi de yoktur. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, onu $\zeta$ için ve her sayı cisminin zeta fonksiyonu için ispatladığını öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Doğru üzerinde sonsuz sayıda sıfır bulunduğu bilinir ve hesaplamalar, ilk sıfırlardan $10^{12}$'den fazlasının orada olduğunu kontrol etmiştir.

Kritik doğru üzerinde fonksiyonel denklem gerçek değerli bir fonksiyon verir. $t$ gerçek olmak üzere $s = \frac12 + it$ olsun. @eq:gz-functional-equation gereğince $\Lambda(\frac12 + it) = \Lambda(\frac12 - it) = \overline{\Lambda(\frac12 + it)}$ olur, yani $\Lambda(\frac12 + it)$ gerçektir. Gama çarpanının modülüne bölün. Şu Hardy fonksiyonu gerçek değerli ve süreklidir:
$$ Z(t) = \frac{\pi^{1/4} \, \Lambda(\frac12 + it)}{|\Gamma(\frac14 + \frac{it}{2})|} = e^{i\vartheta(t)} \, \zeta\Big( \frac12 + it \Big) , \quad e^{i\vartheta(t)} = \frac{\pi^{-it/2} \, \Gamma(\frac14 + \frac{it}{2})}{|\Gamma(\frac14 + \frac{it}{2})|} , $$ {#eq:gz-hardy-z}
ayrıca $|Z(t)| = |\zeta(\frac12 + it)|$ olur. $Z$'nin bir aralıkta işaret değiştirdiği her yer, $\zeta$'nın kritik doğru üzerindeki bir sıfırıdır. Bu bölümün açılış resmi, $0 \le t \le 40$ için $|Z(t)|$ fonksiyonunu ve $14.1347$, $21.0220$, $25.0109$, $30.4249$, $32.9351$, $37.5862$ sıfırlarını gösterir.

## Zeta fonksiyonunu hesaplamak

@eq:gz-eta alterne serisi $\operatorname{Re} s > 0$ için yakınsar ama yavaş yakınsar. Borwein [@borwein2000], serinin hızlı yakınsamasını sağlayan ağırlıklar verdi. $n \ge 1$ bir tam sayı olsun ve şu sayıları tanımlayın:
$$ d_k = n \sum_{i = 0}^{k} \frac{(n + i - 1)! \, 4^i}{(n - i)! \, (2i)!} \quad (0 \le k \le n) . $$
O zaman $\operatorname{Re} s \ge \frac12$ için alterne toplam şöyle yazılır:
$$ \sum_{m = 1}^{\infty} \frac{(-1)^{m + 1}}{m^s} = \frac{1}{d_n} \sum_{k = 0}^{n - 1} \frac{(-1)^k (d_n - d_k)}{(k + 1)^s} + e_n(s) , $$
ve $\zeta(s)$ içindeki hata en çok $\frac{2}{(3 + \sqrt8)^n} \cdot \frac{1}{|\Gamma(s)| \, |1 - 2^{1 - s}|}$ kadardır. $1/|\Gamma(\frac12 + it)| = \sqrt{\cosh(\pi t)/\pi}$ olduğundan (@exr:gz-gamma-critical), $n$ değeri $|t|$ ile orantılı büyümelidir.

::: algorithm alg:gz-zeta (Borwein ağırlıklarıyla zeta fonksiyonu)
1. girdi: $s \ne 1$ ve terim sayısı $n$
2. $\operatorname{Re} s < \frac12$ ise:
3. | $\Gamma$ için @alg:gz-lanczos kullanarak $2^s \pi^{s - 1} \sin(\frac{\pi s}{2}) \, \Gamma(1 - s) \, \zeta(1 - s)$ döndürün
4. $d_0, \dots, d_n$ sayılarını, toplamın her terimini bir öncekinden elde ederek hesaplayın
5. $\eta = \sum_{k = 0}^{n - 1} (-1)^k \frac{d_n - d_k}{d_n} (k + 1)^{-s}$ olsun
6. $\eta / (1 - 2^{1 - s})$ döndürün
:::

Adım 3, $s$ ile $1 - s$ yer değiştirilerek yazılmış @eq:gz-asymmetric eşitliğidir. Adım 5 toplamı hesaplar.

```go file=examples/N5/zeta/zeta.go region=eta
d := weights(n)
var sum complex128
for k := 0; k < n; k++ {
    e := complex((d[n]-d[k])/d[n], 0)
    if k%2 == 1 {
        e = -e
    }
    sum += e * cmplx.Pow(complex(float64(k+1), 0), -s)
}
return sum
```

Testler $\zeta(2) = \frac{\pi^2}{6}$, $\zeta(4)$, $\zeta(0) = -\frac12$, $\zeta(-1) = -\frac1{12}$ ve $\zeta(-3) = \frac1{120}$ değerlerini ve $0 < t < 40$ için kritik doğru üzerindeki altı sıfırı kontrol eder. $n = 60$ ile $Z$'nin işaret değiştirdiği yerler $14.13$, $21.02$ ve $25.01$ yakınındadır ve ikiye bölme yöntemi bunları $10^{-9}$ doğrulukla bulur. Bu hesap @exr:gz-hardy-zeros alıştırmasında isteniyor.

::: check chk:gz-primes
1. $3 + 4 \cos \phi + \cos 2\phi = 2 (1 + \cos \phi)^2$ özdeşliğini kontrol edin.
2. @thm:gz-no-zeros-line ispatı $t = 0$ için neden başarısız olur?
3. Hardy fonksiyonu $14.13$ yakınında işaret değiştirir. Bu neden $\zeta$'nın kritik doğru üzerinde, yalnızca yakınında değil, tam üzerinde bir sıfırını verir?
:::
