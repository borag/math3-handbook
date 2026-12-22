---
title: Sabit ve periyodik noktalar
source: content/N10-dynamical-systems/01-orbits/03-orb-periodic.md
source_hash: "2f489c9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En basit yörüngeler, başladıkları yere geri dönenlerdir. Bir sabit nokta yerinde kalır, bir periyodik nokta ise sonlu sayıda adımdan sonra geri döner. Bu kısım, ikiye katlama dönüşümünün ve çadır dönüşümünün periyodik noktalarını grafiklerinden, elle ve bir programla sayar.

## Periyodik noktalar

::: definition def:orb-periodic-point (Periyodik nokta)
$f \colon X \to X$ ve $n \ge 1$ olsun. $f^n(x) = x$ ise $x$ noktasına $n$ periyotlu **periyodik nokta** (periodic point) denir. $x$ için böyle en küçük $n$ sayısına **asal periyot** (prime period) denir. Sabit nokta, $1$ periyotlu bir periyodik noktadır. Bir $m \ge 0$ için $f^m(x)$ periyodikse $x$ noktasına **sonunda periyodik nokta** (eventually periodic point) denir.
:::

Sabit noktaların kümesini $\operatorname{Fix}(f)$ ile, $n$ periyotlu periyodik noktaların kümesini $\operatorname{Per}_n(f) = \operatorname{Fix}(f^n)$ ile yazarız. $n$ periyotlu bir nokta $2n, 3n, \ldots$ periyotlarına da sahiptir. Bu yüzden tek başına “periyot” bir sayıyı belirlemez, “asal periyot” belirler. Asal periyodu $n$ olan bir periyodik noktanın yörüngesi $n$ noktalı bir kümedir. Buna dönüşümün bir $n$-çevrimi ya da bir periyodik yörüngesi deriz. Çevrimin her noktası aynı asal periyotla periyodiktir.

::: lemma lem:orb-prime-period
$x$ noktasının asal periyodu $k$ olsun. O zaman ancak ve ancak $k$, $n$'yi bölerse $f^n(x) = x$ olur; ayrıca $x, f(x), \ldots, f^{k - 1}(x)$ noktaları birbirinden farklıdır.
:::

::: proof
$n = qk$ ise @eq:orb-iterates gereğince $f^n(x) = (f^k)^q(x) = x$ olur. Tersine, $f^n(x) = x$ olsun ve $n = qk + r$, $0 \le r < k$ yazalım. O zaman $x = f^n(x) = f^r(f^{qk}(x)) = f^r(x)$ olur, bu yüzden $k$'nin seçimi gereğince $r = 0$ bulunur. $0 \le i < j < k$ için $f^i(x) = f^j(x)$ olsaydı, $f^{k - j}$ uygulandığında $0 < k - (j - i) < k$ olmak üzere $f^{k - (j - i)}(x) = x$ çıkardı. Bu imkânsızdır.
:::

Böylece asal periyodu $n$ olan noktaların sayısı, $n$'nin bölenleri $d$ için $|\operatorname{Per}_d(f)|$ sayılarından çıkar. $P_n$, asal periyodu $n$ olan noktaların sayısı ise lemma şunu verir:
$$ |\operatorname{Per}_n(f)| = \sum_{d \mid n} P_d , $$ {#eq:orb-divisor-sum}
ve $n$ değerlerini sırayla alarak $P_n$ sayılarını bulabiliriz: $P_n$, $|\operatorname{Per}_n(f)|$ sayısından $d \mid n$, $d < n$ olan $P_d$ sayılarının çıkarılmasıyla bulunur. Sayı teorisindeki Möbius ters çevirme formülü çözümü tek bir toplam olarak yazar: $P_n = \sum_{d \mid n} \mu(n/d) |\operatorname{Per}_d(f)|$.

## İkiye katlama dönüşümü

$D^n$ dönüşümünün grafiği periyodik noktalarını bir bakışta gösterir. @eq:orb-iterates gereğince $D^n(x) = 2^n x \bmod 1$ olur. $0 \le j < 2^n$ olmak üzere her $[j/2^n, (j + 1)/2^n)$ aralığında grafik, eğimi $2^n$ olan ve $0$'dan $1$'e yükselen bir doğru parçasıdır. Her parça $y = x$ köşegeniyle en çok bir kez kesişir ve sonuncusu dışında hepsi onunla bir kez kesişir (@fig:orb-doubling).

::: proposition prop:orb-doubling-periodic (İkiye katlama dönüşümünün periyodik noktaları)
$[0, 1)$ üzerindeki $D$ ikiye katlama dönüşümünün $n$ periyotlu tam olarak $2^n - 1$ periyodik noktası vardır; bunlar şu noktalardır:
$$ \frac{k}{2^n - 1} , \qquad k = 0, 1, \ldots, 2^n - 2 . $$
$D$ dönüşümünün periyodik noktaları, $[0, 1)$ içinde paydası tek sayı olan rasyonel sayılardır ve $[0, 1)$ içinde yoğundurlar. Sonunda periyodik noktalar rasyonel sayılardır.
:::

::: proof
$D^n(x) = x$ ise bir $k$ tam sayısı için $2^n x - x = k$ olur, yani $x = k/(2^n - 1)$ ve $0 \le x < 1$ koşulu $0 \le k \le 2^n - 2$ verir. Böyle her $k$ bir periyodik nokta verir ve farklı $k$ değerleri farklı noktalar verir.

Her $k/(2^n - 1)$ sayısının paydası tek sayıdır. Tersine, $q$ tek sayı olmak üzere $x = p/q$ olsun. O zaman $2$ sayısı $q$ modülünde tersinirdir ve Euler teoremi gereğince $n = \varphi(q)$ için $2^n \equiv 1 \pmod q$ olur. Böylece $q$ sayısı $2^n - 1$ sayısını böler ve $x$ sayısı $k/(2^n - 1)$ biçimindedir. Sabit bir $n$ için $k/(2^n - 1)$ noktaları birbirinden $1/(2^n - 1)$ uzaklıktadır, bu yüzden periyodik noktalar yoğundur.

Rasyonel bir noktanın yörüngesi, paydası aynı olan kesirlerin sonlu kümesinde kalır, bu yüzden sonunda periyodiktir. Sonunda periyodik bir $x$ noktası için bir $m$ ve $j$ ile $D^m(x) = 2^m x - j$ rasyoneldir, dolayısıyla $x$ rasyoneldir.
:::

@eq:orb-divisor-sum gereğince ikiye katlama dönüşümünün asal periyodu $n$ olan noktalarının sayıları $P_1 = 1$, $P_2 = 3 - 1 = 2$, $P_3 = 7 - 1 = 6$, $P_4 = 15 - 1 - 2 = 12$, $P_5 = 30$ ve $P_6 = 63 - 1 - 2 - 6 = 54$'tür. Bunları $n$'ye bölmek çevrim sayılarını verir: $1, 1, 2, 3, 6, 9$. İki $3$-çevrimi $\{ \frac17, \frac27, \frac47 \}$ ve $\{ \frac37, \frac67, \frac57 \}$ kümeleridir. İkili gösterimde $n$ periyotlu periyodik noktalar, basamakları $n$ uzunluğunda bir bloğu tekrarlayan sayılardır; örneğin $\frac17 = 0.\overline{001}$ ve @eq:orb-doubling-binary bloğu kaydırır. Bölüm 8 bu resmin üzerine kurulur.

::: figure fig:orb-doubling {fig=n10-orb-doubling panels=3 width=1.0}
$[0, 1)$ üzerinde $D$ ikiye katlama dönüşümünün, $D^2$'nin ve $D^3$'ün grafikleri ve köşegen (kesik çizgi). $D^n$ grafiğinin eğimi $2^n$ olan $2^n$ kolu vardır ve grafik köşegenle $2^n - 1$ noktada, yani $k / (2^n - 1)$ noktalarında kesişir: $1$, $3$ ve $7$ kez.
:::

## Doğrusal parçalarla saymak

Çadır dönüşümü süreklidir ve grafiği iki doğru parçasından oluşur. $T^n$ grafiği $2^n$ doğru parçasından oluşur ve her biri $2^{-n}$ uzunluğundaki bir aralıkta $0$'dan $1$'e yükselir ya da $1$'den $0$'a düşer. Her biri köşegenle tek bir noktada kesişir, bu yüzden $T$ dönüşümünün $n$ periyotlu $2^n$ periyodik noktası vardır. Bu, $D$ dönüşümünden bir fazladır, çünkü $T$ için son parça da köşegenle kesişir. $n = 1$ için bu noktalar $0$ ve $\frac23$, $n = 2$ için $0, \frac25, \frac23, \frac45$ noktalarıdır.

Aynı sayım, bir aralığın sürekli ve parçalı doğrusal her $f$ dönüşümü için işler. $f$ dönüşümünün bir *doğrusal parçası* (lap), $f$ dönüşümünün doğrusal olduğu maksimal bir aralıktır. Bir parça üzerinde $f(x) - x$ fonksiyonu doğrusaldır, bu yüzden tek bir sıfırı vardır, ya da hiç yoktur, ya da bütün parça üzerinde sıfırdır. Sıfırlar, kesin rasyonel aritmetikle, parçaların uçlarındaki $f(x) - x$ işaretlerinden bulunur. $f^n$ yinelemeleri yine parçalı doğrusaldır. $f^n$ dönüşümünün köşeleri, $f^{n-1}$ dönüşümünün köşeleri ile $f^{n-1}$ dönüşümünün $f$ dönüşümünün bir köşesine gönderdiği noktalar arasındadır.

::: algorithm alg:orb-periodic-count (Parçalı doğrusal bir dönüşümün periyodik noktaları)
1. girdi: bir aralığın sürekli ve parçalı doğrusal bir $f$ dönüşümü; grafiğinin rasyonel koordinatlı köşeleri $(X_i, Y_i)$, $0 \le i \le m$, ile verilir; ayrıca bir $N$ sayısı
2. $n = 1, \ldots, N$ için:
3. $\quad$ $n > 1$ ise bileşke alın: $g \leftarrow f \circ g$, köşeleri $g$ dönüşümünün köşeleri ve $g$ dönüşümünün bir $X_i$ değerini kestiği noktalardır; değilse $g \leftarrow f$
4. $\quad$ $(u_i, v_i)$, $g$ grafiğinin köşeleri olsun ve $d_i \leftarrow v_i - u_i$ alın
5. $\quad$ her köşe için: $d_i = 0$ ve $d_{i+1} = 0$ ise hata vererek durun, çünkü bir parçanın tamamı sabittir; $d_i = 0$ ise $u_i$ noktasını sayın; $d_i d_{i+1} < 0$ ise $u_i + d_i (u_{i+1} - u_i)/(d_i - d_{i+1})$ sıfırını sayın
6. $\quad$ $c_n = |\operatorname{Per}_n(f)|$ sayısını bildirin
7. $c_1, \ldots, c_N$ sayılarını ve @eq:orb-divisor-sum ile asal periyodu $n$ olan noktaların $P_n$ sayılarını döndürün
:::

`iterate` paketindeki `PL` tipinin `FixedPoints` yöntemi, adım 5'i Go dilinin `math/big` paketindeki rasyonel sayılarla uygular.

```go file=examples/N10/iterate/iterate.go region=fixed
n := len(m.X)
d := make([]*big.Rat, n)
for i := range m.X {
    d[i] = new(big.Rat).Sub(m.Y[i], m.X[i])
}
var out []*big.Rat
for i := 0; i < n; i++ {
    if d[i].Sign() == 0 {
        if i+1 < n && d[i+1].Sign() == 0 {
            return nil, ErrInfinite
        }
        out = append(out, m.X[i])
    }
    if i+1 < n && d[i].Sign()*d[i+1].Sign() < 0 {
        // x = X[i] + d_i (X[i+1] - X[i]) / (d_i - d_{i+1})
        t := new(big.Rat).Sub(m.X[i+1], m.X[i])
        t.Mul(t, d[i])
        t.Quo(t, new(big.Rat).Sub(d[i], d[i+1]))
        out = append(out, t.Add(t, m.X[i]))
    }
}
return out, nil
```

Çadır dönüşümü için testler, $n \le 10$ olmak üzere $T^n$ dönüşümünün $2^n$ parçası ve $n$ periyotlu $2^n$ periyodik noktası olduğunu, asal periyodu $1$'den $6$'ya olan noktaların sayılarının $2, 2, 6, 12, 30, 54$ olduğunu doğrular. Bunlar ikiye katlama dönüşümünün sayılarıdır; yalnızca $n = 1$ için $T$ dönüşümünün fazladan sabit noktası $\frac23$ görünür. Testler, eğimleri $\pm\frac32$ ve yüksekliği $\frac34$ olan daha alçak çadırın, yani $x \mapsto \frac32 \min(x, 1 - x)$ dönüşümünün periyodik noktalarını da sayar. Karesinin $4$ parçası ve $4$ sabit noktası vardır: $0, \frac{6}{13}, \frac35, \frac{9}{13}$. Bunlar $0$ ve $\frac35$ sabit noktaları ile $\{ \frac{6}{13}, \frac{9}{13} \}$ $2$-çevrimidir.

::: check chk:orb-periodic
1. $D$ dönüşümünün asal periyodu $3$ olan altı noktasını sıralayın ve çevrimlere ayırın.
2. $D$ dönüşümünün asal periyodu $7$ olan kaç çevrimi vardır?
3. $\frac25$ ve $\frac45$ noktalarının çadır dönüşümünün bir $2$-çevrimi olduğunu gösterin.
:::
