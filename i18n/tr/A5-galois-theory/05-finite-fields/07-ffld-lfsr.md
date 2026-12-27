---
title: Kaydırma yazmaçları ve 256 elemanlı cisim
source: content/A5-galois-theory/05-finite-fields/07-ffld-lfsr.md
source_hash: "4eaa5d71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu cisimler donanımın içine yerleştirilmiştir. Kayan ve geri besleme yapan bir bit sırası, yani doğrusal geri beslemeli kaydırma yazmacı, $\mathbb{F}_2[x]/(f)$ içinde $x$'in kuvvetlerini hesaplar. 256 elemanlı cisim baytları bir cisme dönüştürür ve AES şifresi bu cisimde hesap yapar.

## Doğrusal geri beslemeli kaydırma yazmaçları

::: definition def:ffld-lfsr (Doğrusal geri beslemeli kaydırma yazmacı)
$f = x^n + c_{n-1}x^{n-1} + \dots + c_1x + c_0 \in \mathbb{F}_2[x]$ olsun. Geri besleme polinomu $f$ olan **doğrusal geri beslemeli kaydırma yazmacı**nın (linear feedback shift register) $s_0, \dots, s_{n-1}$ diye adlandırılan $n$ hücresi vardır ve her hücre bir bit tutar. Bir adım, $(s_0, \dots, s_{n-1})$ durumunu şu duruma çevirir:
$$ (c_0s_{n-1},\ s_0 + c_1s_{n-1},\ s_1 + c_2s_{n-1},\ \dots,\ s_{n-2} + c_{n-1}s_{n-1}) . $$
:::

::: lean def:ffld-lfsr
:::

Her bit bir hücre yukarı çıkar. Üst hücreden çıkan bit, $c_i = 1$ olan $i$ hücrelerine eklenir. Donanımda bu, bir flip-flop sırası ve birkaç XOR kapısıdır.

Cebir, $x$ ile çarpmadır. Durumu, $\mathbb{F}_2[x]/(f)$ içindeki $s = s_0 + s_1x + \dots + s_{n-1}x^{n-1}$ sınıfı olarak okuyun. O zaman
$$ xs = s_0x + \dots + s_{n-2}x^{n-1} + s_{n-1}x^n , $$
olur ve $-1 = 1$ olduğu için $f$ modülünde $x^n = c_0 + c_1x + \dots + c_{n-1}x^{n-1}$ eşitliği geçerlidir. Yani yazmacın bir adımı $s \mapsto xs$ dönüşümüdür ve $k$ adım sonra durum $x^ks$ olur. @fig:ffld-lfsr içindeki resim, adımın $(s_0, s_1, s_2, s_3) \mapsto (s_3, s_0 + s_3, s_1, s_2)$ olduğu $x^4 + x + 1$ yazmacını gösterir.

::: figure fig:ffld-lfsr {fig=a5-ffld-lfsr width=0.95}
Üstte: hücreleri $s_0, \dots, s_3$ olan $f = x^4 + x + 1$ yazmacı. $s_3$ biti $s_0$'a döner ve $s_1$'e eklenir. Altta: 1 sınıfı olan $1000$ durumundan başlayan on beş durum, $s_0s_1s_2s_3$ biçiminde yazılmış. $k$ adım sonraki durum $f$ modülünde $x^k$'dir, yazmaç her sıfırdan farklı durumdan bir kez geçer ve 15 adım sonra $1000$'a döner.
:::

::: proposition prop:ffld-lfsr-period (Bir yazmacın periyodu) {lean="none: the statement needs the order of x in F_2[x]/(f) and the period of a register, and the proof is left to a later pass"}
$f \in \mathbb{F}_2[x]$ polinomunun derecesi $n$ ve $f(0) = 1$ olsun.

1. $x$ sınıfı $\mathbb{F}_2[x]/(f)$ içinde tersinirdir. $1$ durumundan başlayan yazmaç ilk kez $e$ adım sonra bu duruma döner. Burada $e$, $x$'in mertebesidir.
2. $f$ indirgenemezse sıfırdan farklı her durumun periyodu $e$'dir ve $e$, $2^n - 1$'i böler.
3. Ancak ve ancak $f$ indirgenemezse ve $x$, $\mathbb{F}_{2^n}^\times$ grubunu üretiyorsa periyot $2^n - 1$ olur ve yazmaç sıfırdan farklı bütün durumlardan geçer.
:::

::: proof
1. $c_0 = 1$ olduğu için bölüm halkasında $x(x^{n-1} + c_{n-1}x^{n-2} + \dots + c_1) = f - 1 \equiv 1$ olur, yani $x$ tersinirdir. Halka sonludur, bu yüzden $x$'in sonlu bir $e$ mertebesi vardır. $k$ adım sonra $1$ durumu $x^k$ olur. Bu, ancak ve ancak $e$, $k$'yi bölüyorsa $1$'dir.
2. $f$ indirgenemezse bölüm halkası $\mathbb{F}_{2^n}$ cismidir. $s \neq 0$ için $x^ks = s$ eşitliği ancak ve ancak $x^k = 1$ ise geçerlidir, bu yüzden $s$'nin periyodu $e$'dir. Lagrange teoremine göre $e$, $\lvert\mathbb{F}_{2^n}^\times\rvert = 2^n - 1$'i böler.
3. Durumlar $2^n$ elemanlı bir küme oluşturur ve $0$, $0$ olarak kalır. Bu yüzden $2^n - 1$ periyodu, 1'in yörüngesinin sıfırdan farklı her durumu içerdiği anlamına gelir. O zaman sıfırdan farklı her sınıf $x$'in bir kuvvetidir, yani tersinirdir ve bölüm halkası bir cisimdir. Dolayısıyla $f$ indirgenemezdir ve $x$ tersinir elemanlar grubunu üretir. Karşıt yön, $e = 2^n - 1$ için madde 2'dir.
:::

::: algorithm alg:ffld-lfsr (Bir yazmacın tek adımı)
1. $t \gets s_{n-1}$, yazmaçtan çıkan bit
2. $i = 0, \dots, n - 1$ için: $s'_i \gets s_{i-1} - t\,f_i$, burada $s_{-1} = 0$ ve $f_i$, $f$ içindeki $x^i$'nin katsayısıdır
3. $s'$ değerini döndürün
:::

```go file=examples/A5/gf/gf.go region=lfsr
top := s[n-1] // the cell that leaves the register
next := make([]int, n)
for i := range n {
    prev := 0
    if i > 0 {
        prev = s[i-1] // each cell moves up by one
    }
    next[i] = ((prev-top*f.Coeff(i))%p + p) % p // x^n = -(f_0 + ... ) feeds back
}
return next
```

Paket her $\mathbb{F}_p$ üzerinde çalışır, bu yüzden $t f_i$ çıkarılır. Burada $f_i$, $f$ içindeki $x^i$'nin katsayısıdır. $\mathbb{F}_2$ üzerinde çıkarma toplamadır ve $-f_i = c_i$ olur.

::: example ex:ffld-lfsr-four (Uzunluğu dört olan bütün yazmaçlar)
$f(0) = 1$ olan dördüncü dereceden geri besleme polinomları, $x^4 + ax^3 + bx^2 + cx + 1$ biçimindeki sekiz polinomdur. 1 durumundan başlayan periyotları $x$'in mertebeleridir (@fig:ffld-lfsr-period). Yalnızca $x^4 + x + 1$ ve $x^4 + x^3 + 1$ en büyük periyot olan 15'e ulaşır. İndirgenemez $x^4 + x^3 + x^2 + x + 1$ polinomunun periyodu 5'tir, çünkü @pit:ffld-generator-words tuzağındaki gibi $x^5 - 1$'i böler. Diğerleri indirgenebilirdir. Örneğin $x^4 + x^2 + 1 = (x^2 + x + 1)^2$ polinomunun periyodu 6'dır.
:::

::: figure fig:ffld-lfsr-period {fig=a5-ffld-lfsr-period width=0.95}
$f = x^4 + ax^3 + bx^2 + cx + 1$ biçimindeki sekiz geri besleme polinomu için periyot, yani $x$'in $f$ modülündeki mertebesi, $\mathbb{F}_2$ üzerindeki çarpanlarıyla birlikte. İndirgenemez $x^4 + x + 1$ ve $x^4 + x^3 + 1$ polinomlarının periyodu 15'tir. $(x + 1)(x^3 + x^2 + 1)$ ve $(x + 1)(x^3 + x + 1)$ çarpımlarının periyodu 7'dir. $(x^2 + x + 1)^2$ ve $(x + 1)^2(x^2 + x + 1)$ polinomlarının periyodu 6'dır. İndirgenemez $x^4 + x^3 + x^2 + x + 1$ polinomunun periyodu 5, $(x + 1)^4$ polinomunun periyodu 4'tür.
:::

Uzunluğu 64 olan ve $f$ iyi seçilmiş bir yazmacın periyodu $2^{64} - 1$'dir ve çıkış bitleri birçok teste göre rastgele görünür. Golomb'un kitabı [@golomb1967] bu dizileri inceler. Bir yazmaç tek başına zayıf bir şifredir, çünkü $2n$ çıkış biti, doğrusal cebirle $f$'yi belirler. Ama yazmaçlar ucuzdur ve birçok protokolün sağlama toplamlarında ve karıştırıcılarında yer alır.

## AES'in cismi

Daemen ve Rijmen'in [@daemen2002] tasarladığı AES şifresi baytlar üzerinde çalışır. Bir $b_7b_6\dots b_0$ baytı, $b_7x^7 + \dots + b_1x + b_0$ sınıfını temsil eder. Bu sınıf şu cismin elemanıdır:
$$ \mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1) . $$
Baytların toplamı bit düzeyinde XOR'dur. $x$ ile çarpmak için baytı bir bit sola kaydırın. Üstten bir bit düşerse $x^4 + x^3 + x + 1$ ekleyin, bu onaltılık sistemde $\texttt{1B}$ baytıdır. O zaman bir $ab$ çarpımı, $b$'nin 1 olan $k$ bitleri üzerinden $x^ka$ kaydırmalarının toplamıdır.

::: algorithm alg:ffld-arith (AES cisminde baytların çarpımı)
1. $r \gets 0$
2. $b \neq 0$ iken:
3. | $b$'nin son biti 1 ise: $r \gets r + a$
4. | $a \gets xa$, bir kaydırmayla ve bir bit düştüyse $\texttt{1B}$ ile XOR uygulayarak
5. | $b \gets$ $b$'nin bir bit sağa kaydırılmış hâli
6. $r$ değerini döndürün
:::

```go file=examples/A5/gf/gf.go region=aesmul
for b != 0 {
    if b&1 == 1 {
        r ^= a // add a x^k when the bit k of b is 1
    }
    hi := a & 0x80
    a <<= 1 // a times x
    if hi != 0 {
        a ^= AESPoly & 0xFF // x^8 = x^4 + x^3 + x + 1
    }
    b >>= 1
}
```

AES standardı $\texttt{57} \cdot \texttt{83} = \texttt{C1}$ kontrolünü verir. Sıfırdan farklı bir baytın tersi $a^{254}$'tür, çünkü @prop:ffld-roots-xq gereğince $a^{255} = 1$ olur. Örneğin $\texttt{53}^{-1} = \texttt{CA}$. AES'in yerine koyma adımı bu tersi alır, sonra $\mathbb{F}_2$ üzerinde bir afin dönüşüm uygular. Ters alma doğrusaldan çok uzaktır ve amacı da budur (@fig:ffld-aes).

::: figure fig:ffld-aes {fig=a5-ffld-aes width=0.65}
$\mathbb{F}_{256}$ cismindeki terslerin tablosu, 16 satır 16 sütunluk bir ızgara olarak. $h$ satırı ve $l$ sütunundaki hücre, onaltılık sistemde yüksek yarısı $h$ ve alçak yarısı $l$ olan baytın tersine göre gölgelendirilmiştir ve 0, 0'a gider. Çerçeveli hücre $\texttt{53}$'tür ve tersi $\texttt{CA}$'dır. Gölgeler hiçbir örüntü göstermez.
:::

$x^8 + x^4 + x^3 + x + 1$ polinomu, Rabin testinin doğruladığı gibi indirgenemezdir, ama $x$, $\mathbb{F}_{256}^\times$ grubunu üretmez: mertebesi 51'dir. $x + 1$ elemanı, yani $\texttt{03}$ baytı bir üreteçtir ve yazılımlar çoğu zaman $\texttt{03}$ tabanına göre logaritma tablolarıyla çarpar.

::: check chk:ffld-lfsr
1. $x^4 + x + 1$ yazmacını $1000$ durumundan beş adım çalıştırın ve durumun $x^5 = x^2 + x$ olduğunu kontrol edin.
2. $x^3 + x + 1$ yazmacının periyodu kaçtır? $x^3 + x^2 + x + 1$ yazmacının periyodu kaçtır?
3. AES cisminde $\texttt{02} \cdot \texttt{80}$ ve $\texttt{03} \cdot \texttt{03}$ çarpımlarını hesaplayın.
:::
