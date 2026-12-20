---
title: Büyüme hızlarını karşılaştırmak
source: content/D1-discrete-mathematics/16-asymptotics/03-comparing-growth.md
source_hash: "d48e03f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Algoritmaların çalışma süreleri birkaç tür fonksiyondan oluşur: logaritmalar, kuvvetler, üstel fonksiyonlar ve faktöriyeller. Bu kısım onları sıraya koyar. Tablo, saniyede $10^9$ adım yapan bir makinede bu sıranın uygulamada ne anlama geldiğini gösteriyor.

| adım | $n = 10$ | $n = 100$ | $n = 1000$ | $n = 10^6$ |
|:--|--:|--:|--:|--:|
| $\log_2 n$ | 3 ns | 7 ns | 10 ns | 20 ns |
| $n$ | 10 ns | 100 ns | 1 µs | 1 ms |
| $n \log_2 n$ | 33 ns | 664 ns | 10 µs | 20 ms |
| $n^2$ | 100 ns | 10 µs | 1 ms | 17 dakika |
| $n^3$ | 1 µs | 1 ms | 1 s | 32 yıl |
| $2^n$ | 1 µs | $4 \cdot 10^{13}$ yıl | $3 \cdot 10^{284}$ yıl | çok daha uzun |

Burada ns bir nanosaniyedir, yani $10^{-9}$ saniye. µs bir mikrosaniyedir, yani $10^{-6}$ saniye. Daha hızlı bir makine her değeri bir sabite böler. Bu, genel durumu değiştirmez: $2^n$ adımlı bir algoritma, hangi makinede olursa olsun $n = 100$ için işe yaramaz.

## Daha yavaş ve daha hızlı

Bir fonksiyonun ötekinden çok daha hızlı büyüdüğünü söylemek için limitle ilgili tek bir kavram kullanırız. Her $\delta > 0$ gerçek sayısı için, her $n \ge n_0$ için $|u(n)| < \delta$ olacak biçimde bir $n_0$ varsa $u(n)$ dizisi *0'a yakınsar* ve bunu $u(n) \to 0$ diye yazarız. N1 limitleri genel olarak inceler; burada yalnızca bu duruma ihtiyacımız var. Büyük $n$ için $g(n) \ne 0$ olmak üzere, $f(n)/g(n) \to 0$ ise $g$'nin $f$'den daha hızlı büyüdüğünü söyleriz.

$g$, $f$'den daha hızlı büyüyorsa $f(n) = O(g(n))$ olur: $\delta = 1$ alın, o zaman büyük $n$ için $|f(n)| < |g(n)|$ olur. Ama $g(n)$, $O(f(n))$ değildir. Gerçekten, $n \ge n_1$ için $|g(n)| \le C |f(n)|$ olsaydı, bu $n$ değerleri için $|f(n)/g(n)| \ge 1/C$ olurdu. Bu da $\delta = 1/C$ alındığında $f(n)/g(n) \to 0$ ile çelişir.

::: proposition prop:growth-hierarchy (Büyüme sırası)
$k \ge 1$ bir tam sayı ve $c > 1$ bir gerçek sayı olsun. O zaman

1. $n^k / c^n \to 0$: her üstel fonksiyon, her kuvvetten daha hızlı büyür;
2. $c^n / n! \to 0$ ve $n! / n^n \to 0$;
3. $(\log_2 n)^k / n \to 0$: logaritmanın her kuvveti $n$'den daha yavaş büyür.

Dolayısıyla
$$ \log_2 n, \quad n, \quad n \log_2 n, \quad n^2, \quad n^3, \quad 2^n, \quad 3^n, \quad n!, \quad n^n $$
listesinde her fonksiyon, kendinden öncekinden daha hızlı büyür.
:::

::: proof
İspatı @exr:asy-growth-proof alıştırmasına bırakıyoruz.
:::

::: lean prop:growth-hierarchy
:::

@exr:asy-growth-proof alıştırmasının yöntemi, her gerçek $\varepsilon > 0$ için $(\log_2 n)^k / n^{\varepsilon} \to 0$ olduğunu da gösterir: madde 3'te, madde 1'i $c = 2^{\varepsilon}$ ile kullanın. Bu, N1'in tanımladığı gerçek üslü kuvvetleri kullanır. Demek ki logaritma, ne kadar küçük olursa olsun her pozitif kuvvetten daha yavaş büyür. @fig:growth-curves içindeki eğriler listeyi küçük $n$ için gösterir. Küçük $n$ için sıra farklı olabilir, $2^3 < 3^2$ bunu gösterir; önerme yalnızca büyük $n$ hakkındadır.

## Logaritmalar

Farklı tabanlardaki logaritmalar bir sabit çarpanla birbirinden ayrılır: $\log_a n = \log_b n / \log_b a$. Dolayısıyla $a, b > 1$ olan her taban için $\log_a n = \Theta(\log_b n)$ olur ve tabanı yazmadan $O(\log n)$ deriz. Üssün içinde taban önemlidir: $2^{\log_2 n} = n$, oysa $2^{\log_4 n} = \sqrt{n}$.

Doğal logaritma $\ln$, $e \approx 2.718$ tabanına göre logaritmadır. Analizden onun hakkında iki olguyu kullanırız: $\ln$ artandır ve
$$ 1 - \frac{1}{y} \le \ln y \le y - 1 \qquad \text{şu değerlerin her biri için: } y > 0 . $$ {#eq:asy-ln-bounds}

::: proposition prop:harmonic-log (Harmonik sayılar)
Her $n \ge 1$ için, $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ harmonik sayısı şu eşitsizliği sağlar:
$$ \ln(n + 1) \le H_n \le 1 + \ln n . $$
Dolayısıyla $H_n = \Theta(\log n)$ ve $H_n = \ln n + O(1)$.
:::

::: proof
$k \ge 1$ olsun ve $y = (k+1)/k$ alalım. O zaman $y - 1 = 1/k$ ve $1 - 1/y = 1/(k+1)$ olur, bu yüzden @eq:asy-ln-bounds şunu verir:
$$ \frac{1}{k+1} \le \ln(k+1) - \ln k \le \frac{1}{k} . $$
$k = 1, \dots, n$ için sağdaki eşitsizlikleri toplayın. Logaritma farklarının toplamı, ardışık terimler birbirini götürerek $\ln(n+1) - \ln 1 = \ln(n+1)$ olur; yani $\ln(n+1) \le H_n$. $k = 1, \dots, n - 1$ için soldaki eşitsizlikleri toplayın. Bu, $H_n - 1 \le \ln n$ verir.
:::

Örneğin $H_{10^6}$, $\ln(10^6 + 1) \approx 13.82$ ile $1 + 13.82 = 14.82$ arasındadır. Değeri yaklaşık 14.39'dur. Bölüm 15'te kupon toplayıcının ortalama $n H_n$ kutuya ihtiyaç duyduğunu bulmuştuk; yani bu sayı $n \ln n + O(n)$'dir. $\sum_{k=1}^n 1/k$ gibi bir toplam, bir algoritma $k$. turunda $n/k$ adım yaptığında da ortaya çıkar: toplam $n H_n = \Theta(n \log n)$ olur.

## Faktöriyeller

$n!$ ne kadar hızlı büyür? @prop:growth-hierarchy önermesinin 2. maddesi onu üstel fonksiyonlarla $n^n$ arasına yerleştirir. Algoritmalar için logaritması daha önemlidir, çünkü Kısım 7 sıralamanın yaklaşık $\log_2 n!$ karşılaştırma gerektirdiğini gösterir. Bir üst sınır kolaydır: $n! \le n^n$, dolayısıyla $\log_2 n! \le n \log_2 n$. Aynı büyüme hızında bir alt sınır en büyük çarpanlardan gelir: $n!$ içindeki $n, n-1, \dots, n - \lceil n/2 \rceil + 1$ biçimindeki $\lceil n/2 \rceil$ çarpanın hepsi en az $n/2$'dir. Böylece $n \ge 2$ için $n! \ge (n/2)^{n/2}$ olur ve şu elde edilir:
$$ \tfrac{n}{2} \log_2 \tfrac{n}{2} \le \log_2 n! \le n \log_2 n . $$ {#eq:asy-log-factorial}
$n \ge 4$ için $\frac{n}{2} \log_2 \frac{n}{2} = \frac{n}{2} (\log_2 n - 1) \ge \frac{n}{4} \log_2 n$ olduğundan, bu $\log_2 n! = \Theta(n \log n)$ verir.

Analiz çok daha keskin bir sonuç verir, Stirling formülünü [@stirling1730]: $n! / \bigl( \sqrt{2 \pi n} \, (n/e)^n \bigr)$ oranı 1'e yakınsar. Dolayısıyla $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$. İspatı analiz gerektirir ve bu bölüm onu kullanmaz.

::: check chk:asy-growth
1. Büyüme hızına göre sıralayın: $n^2$, $\sqrt{n}$, $(1.01)^n$, $n^{100}$, $\log_2 n$, $n!$.
2. Tabloya göre, $n^2$ adımlı bir algoritmanın bir saniyede bitmesi için $n$ en çok ne kadar büyük olabilir? $2^n$ adımlı bir algoritma için?
3. @prop:harmonic-log önermesini $n = 1, 2, 3$ için kontrol edin. $\ln 2 \approx 0.693$, $\ln 3 \approx 1.099$ ve $\ln 4 \approx 1.386$ değerlerini kullanın.
:::
