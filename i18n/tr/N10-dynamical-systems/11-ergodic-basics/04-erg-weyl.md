---
title: Eşit dağılım
source: content/N10-dynamical-systems/11-ergodic-basics/04-erg-weyl.md
source_hash: "8591c3ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:erg-rotation içinde $x = 0$ alın. $n\alpha \bmod 1$ noktaları çemberi düzgün biçimde doldurur. @fig:erg-rotation bunu altın oranlı $\alpha$ için gösteriyor. On nokta çemberi $0.0557$, $0.0902$ ve $0.1459$ olmak üzere üç farklı uzunlukta yaylara böler ve en uzun yay, öbür ikisinin toplamıdır. İki yüz nokta ise $0.0031$, $0.0050$ ve $0.0081$ uzunluğunda yaylar bırakır. Hiçbir yay ötekilerden çok daha uzun değildir ve çemberin her yayı kendi payına düşen noktaları alır.

::: figure fig:erg-rotation {fig=n10-erg-rotation panels=2 width=1.0}
Çember üzerinde $k\alpha \bmod 1$ noktaları, $\alpha = \frac{\sqrt5 - 1}{2}$. (a)~$k = 0, \ldots, 9$, noktalar $k$ ile etiketlenmiştir. Komşu noktalar arasındaki yaylar $0.0557$, $0.0902$ ve $0.1459$ olmak üzere üç uzunluktadır. (b)~$k = 0, \ldots, 199$. Yayların uzunlukları $0.0031$, $0.0050$ ve $0.0081$'dir.
:::

::: definition def:erg-equidistributed (Eşit dağılımlı dizi)
$[0, 1)$ içindeki bir $x_1, x_2, \ldots$ dizisi her $0 \le a < b \le 1$ için şu koşulu sağlıyorsa bu diziye **eşit dağılımlı** (equidistributed) denir:
$$ \frac{\#\{ n \le N : a \le x_n < b \}}{N} \to b - a \qquad (N \to \infty) . $$
Gerçek bir dizinin kesir kısımları eşit dağılımlı ise dizi $1$ modülünde eşit dağılımlıdır.
:::

::: theorem thm:erg-weyl (Weyl ölçütü)
$[0, 1)$ içindeki $x_1, x_2, \ldots$ dizisi için aşağıdakiler denktir.

1. Dizi eşit dağılımlıdır.
2. Her $\varphi \in C(\mathbb{S})$ için $\frac1N \sum_{n=1}^N \varphi(x_n) \to \int_0^1 \varphi \, dx$.
3. Her $k \ne 0$ tam sayısı için $\frac1N \sum_{n=1}^N e^{2\pi i k x_n} \to 0$.
:::

::: proof
(1)'den (2) çıkar. @thm:heine-cantor gereğince $\varphi$, $[0, 1]$ üzerinde düzgün süreklidir. $\varepsilon > 0$ verilsin. $|x - y| \le 1/m$ iken $|\varphi(x) - \varphi(y)| < \varepsilon$ olacak biçimde bir $m$ seçin. $[j/m, (j+1)/m)$ üzerinde $\varphi(j/m)$'ye eşit olan $g$ basamak fonksiyonu $|\varphi - g| < \varepsilon$ koşulunu sağlar. (1) ve doğrusallık gereğince $g$'nin dizi boyunca ortalamaları $\int_0^1 g \, dx$ değerine yakınsar. Bu değer $\int_0^1 \varphi \, dx$ değerinden en çok $\varepsilon$ uzaktadır. Böylece $\varphi$'nin ortalamaları sonunda $\int_0^1 \varphi \, dx$ değerinden en çok $2\varepsilon$ uzakta kalır.

(2)'den (3) çıkar. (2)'yi, integralleri $0$ olan $\cos 2\pi k x$ ve $\sin 2\pi k x$ fonksiyonlarına uygulayın.

(3)'ten (1) çıkar. (3) ve doğrusallık gereğince (2), her trigonometrik polinom için geçerlidir. @thm:erg-rotation içindeki yoğunluk argümanı bunu her $\varphi \in C(\mathbb{S})$ için genişletir. Şimdi $0 \le a < b \le 1$ ve $\delta > 0$ sabitleyin. Çember üzerinde, kısa yaylarda doğrusal olan ve $g^- \le \mathbf{1}_{[a, b)} \le g^+$ koşulunu sağlayan sürekli $g^-$ ve $g^+$ fonksiyonları vardır. Bunlar şöyle kurulur. $[a, b]$ üzerinde $g^+ = 1$ olsun ve bu aralığa uzaklığı $\ge \delta$ olan yerde $g^+$ sıfır olsun. $[a + \delta, b - \delta]$ üzerinde $g^- = 1$ olsun ve $(a, b)$ dışında $g^-$ sıfır olsun. $b - a \le 2\delta$ ise $g^- = 0$ alın. O zaman $\int g^+ \le b - a + \delta$ ve $\int g^- \ge b - a - 2\delta$ olur. (1)'deki sayma oranı, $g^-$ ve $g^+$ ortalamaları arasında kalır. Dolayısıyla limitleri her $\delta$ için $[b - a - 2\delta, b - a + \delta]$ aralığındadır.
:::

@eq:erg-rotation-sum gereğince, $x_n = n\alpha$ için (3)'teki toplamların mutlak değeri en çok $1/(N |\sin \pi k \alpha|)$ olur. Demek ki her irrasyonel $\alpha$ için $n\alpha$, $1$ modülünde eşit dağılımlıdır. Bohl, Sierpiński ve Weyl teoremi budur. Rasyonel $\alpha = p/q$ için dizi eşit dağılımlı değildir: bütün noktalar $\{0, \frac1q, \ldots, \frac{q-1}q\}$ kümesindedir.

Sonlu bir dizi $[0, 1)$ aralığını ne kadar düzgün doldurur? $x_1, \ldots, x_N$ noktalarının yıldız sapması şudur:
$$ D_N^* = \sup_{0 < t \le 1} \Bigl| \frac{\#\{ n \le N : x_n < t \}}{N} - t \Bigr| . $$ {#eq:erg-discrepancy}
Bir dizi ancak ve ancak $D_N^* \to 0$ ise eşit dağılımlıdır. Sayma fonksiyonu $t$'ye göre monotondur. Bu yüzden sabit bir $m$ için yalnızca $t = j/m$ değerlerini denetlemek yeter; bunun bedeli $1/m$'dir. $D_N^*$ sıralama ile hesaplanır. $x_{(1)} \le \cdots \le x_{(N)}$ sıralanmış noktalar olsun. İki nokta arasında sayım sabittir ve $t$ büyür. Bu yüzden supremuma noktaların kendisinde yaklaşılır:
$$ D_N^* = \max_{1 \le i \le N} \max\Bigl( \frac iN - x_{(i)} , \ x_{(i)} - \frac{i - 1}N \Bigr) . $$ {#eq:erg-sorted}
İçteki her maksimum en az $\frac1{2N}$'dir. Bu yüzden her zaman $D_N^* \ge \frac1{2N}$ olur. Eşitlik, $x_{(i)} = \frac{2i - 1}{2N}$ orta noktaları için sağlanır.

::: algorithm alg:erg-discrepancy (Sıralama ile yıldız sapması)
1. girdi: $[0, 1)$ içinde $x_1, \ldots, x_N$ noktaları
2. bunları $x_{(1)} \le \cdots \le x_{(N)}$ olacak biçimde sıralayın
3. $D \leftarrow 0$ olsun; $i = 1, \ldots, N$ için: $D \leftarrow \max\bigl(D, \frac iN - x_{(i)}, x_{(i)} - \frac{i-1}N\bigr)$
4. $D$ değerini döndürün
:::

`ergodic` paketinin `Discrepancy` fonksiyonu algoritmayı $O(N \log N)$ adımda uygular.

```go file=examples/N10/ergodic/ergodic.go region=discrepancy
s := append([]float64(nil), xs...)
sort.Float64s(s)
n := float64(len(s))
d := 0.0
for i, x := range s { // x is x_(i+1)
    d = math.Max(d, math.Max(float64(i+1)/n-x, x-float64(i)/n))
}
return d
```

Uzun bir boşluk büyük bir sapmaya yol açar. $x_{(i)}$ ile $x_{(i+1)}$ arasındaki $g$ uzunluğunda bir yayda hiç nokta yoksa, @eq:erg-discrepancy içindeki fark yay boyunca $g$ kadar değişir. Dolayısıyla uçlardan birinde en az $g/2$ olur. $0$'dan geçen yay da aynı sınırı verir, çünkü $D_N^* \ge \max(x_{(1)}, 1 - x_{(N)})$. Böylece $D_N^* \ge g_{\max}/2$ olur. Üç uzaklık teoremi (@prop:rotn-three-distance) gereğince, $k = 0, \ldots, N - 1$ için $k\alpha$ noktaları çemberi, uzunlukları en çok üç farklı değer alan yaylara böler. Altın oranlı $\alpha$ ve $N \le 3000$ olan her $N$ için testler bu teoremi ve $D_N^* \ge g_{\max}/2$ eşitsizliğini kontrol eder. Testler ayrıca @eq:erg-sorted eşitliğini $\alpha = \sqrt2$ için tanımla karşılaştırır.

Altın oranlı $\alpha$ ve $k = 0, \ldots, N - 1$ için kod, $N = 10, 10^2, \ldots, 10^5$ değerlerinde $D_N^* = 0.10983$, $0.020776$, $0.0013475$, $0.00029076$ ve $0.000026133$ verir. $N D_N^* / \log N$ oranı $0.19$ ile $0.48$ arasında kalır. $\alpha = \sqrt2$ ve $N = 10^5$ için değer $0.000028207$'dir. @fig:erg-weyl içindeki resimde dizi $0$ yerine $n = 1$'den başlar. Bu durumda altın oranlı $\alpha$ için $N = 10^5$ değerinde $3.01 \times 10^{-5}$ bulunur. Sürekli kesrinin kısmi bölümleri sınırlı olan her $\alpha$ için $D_N^* \le C \log N / N$ sınırı geçerlidir [@kuipers1974, Bölüm 2].

::: figure fig:erg-weyl {fig=n10-erg-weyl panels=1 width=1.0}
$x_1, \ldots, x_N$ dizisinin yıldız sapması $D_N^*$, $N$'ye karşı, logaritmik eksenlerde. Diziler $\alpha = \frac{\sqrt5 - 1}2$ ile $1$ modülünde $n\alpha$ ve $n^2\alpha$ dizileri ve $\sqrt n$ sayılarının kesir kısımlarıdır. Kesikli doğrular $1/N$ ve $1/\sqrt N$'dir. $N = 10^5$ değerinde üç değer $3.01 \times 10^{-5}$, $0.0016006$ ve $0.00316$'dır.
:::

@fig:erg-weyl üç diziyi karşılaştırır. $n^2 \alpha$ dizisi, irrasyonel $\alpha$ için $1$ modülünde eşit dağılımlıdır. Nedenini özetleyelim. Van der Corput eşitsizliği, $|u_n| \le 1$ için $|\frac1N \sum_{n \le N} u_n|^2$ ifadesini, $h \le H$ üzerinden alınan $\frac1N \sum_n u_{n+h} \overline{u_n}$ ortalamalarıyla ve $1/H$ mertebesinde bir terimle sınırlar. $u_n = e^{2\pi i k n^2 \alpha}$ için çarpımlar $e^{2\pi i k (2hn\alpha + h^2 \alpha)}$ olur. Bu, $n$ bakımından doğrusal bir dizidir. Ortalamaları $n\alpha$ durumu gereğince $0$'a yakınsar ve @thm:erg-weyl içindeki (3) koşulu çıkar. Ayrıntılar [@kuipers1974, Bölüm 1] içindedir.

$\sqrt n$ sayılarının kesir kısımları da eşit dağılımlıdır. Bunu ardışık kareler arasındaki bir sayım gösterir (@exr:erg-sqrt-n). @fig:erg-weyl içinde bunların sapması $1/\sqrt N$ gibi düşer ve $\sqrt N D_N^*$ değeri $0.8$ ile $1.1$ arasında kalır. Bu, $n\alpha$ dizisinden çok daha yavaştır. $m^2 \le n < (m + 1)^2$ için $\sqrt n - m$ değerleri $[0, 1)$ aralığını bir kez tarar, ama her tarama $0$'dan başlar. $\lfloor \sqrt N \rfloor$ tane tam kare $0$ noktasında nokta verir. Bu yüzden $D_N^* \ge \lfloor \sqrt N \rfloor / N$ olur ve hesaplanan $D_N^*$, $N = 10, 10^2, \ldots, 10^5$ değerlerinde bu sınıra eşittir. Eşit dağılım, yakınsama hızı hakkında hiçbir şey söylemez.

::: check chk:erg-weyl
1. $0$, $\frac13$, $\frac23$ noktaları için $D_3^*$ değerini @eq:erg-sorted ile hesaplayın.
2. $x_n = \frac1n$ dizisi eşit dağılımlı mıdır? @thm:erg-weyl içindeki 3. koşulu kontrol edin.
3. @eq:erg-sorted neden noktaların birbirinden farklı olmasını gerektirmez?
:::
