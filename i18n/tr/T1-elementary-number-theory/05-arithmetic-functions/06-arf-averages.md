---
title: Aritmetik fonksiyonların toplamları
source: content/T1-elementary-number-theory/05-arithmetic-functions/06-arf-averages.md
source_hash: "71a87cc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\tau(n)$ değerleri sıçrayıp durur (@fig:arf-opening), ama toplamları düzenlidir. Bu kısım şu toplamların büyüklüğünü bulur:
$$
D(x) = \sum_{n \leq x} \tau(n) \qquad \text{ve} \qquad \Phi(x) = \sum_{n \leq x} \varphi(n)
$$
Bunu her $x \geq 1$ gerçek sayısı için, hata üzerinde açık sınırlarla yaparız. Toplamlar, $1 \leq n \leq x$ koşulunu sağlayan $n$ tam sayıları üzerinden alınır. Kullanacağımız araçlar, toplama sırasını değiştirmek ve bir integralle karşılaştırmaktır.

## Bölen problemi

$D(x)$ toplamı, $de \leq x$ koşulunu sağlayan $(d, e)$ pozitif tam sayı ikililerini sayar: her $n \leq x$, $de = n$ olan $\tau(n)$ ikiliyle katkıda bulunur. Bunlar, $de = x$ hiperbolü üzerindeki ve altındaki kafes noktalarıdır. Onları sütun sütun sayın. Sabit bir $d \leq x$ için olası $e$ değerleri $1, \dots, \lfloor x/d \rfloor$ olur. Böylece şu bulunur:
$$
D(x) = \sum_{d \leq x} \Big\lfloor \frac{x}{d} \Big\rfloor .
$$
Şimdi $\lfloor x/d \rfloor$, $x/d$ sayısından $[0, 1)$ içindeki bir sayı çıkarılmış hâlidir. Bu yüzden $D(x)$, $x$ ile $H(x) = \sum_{n \leq x} 1/n$ harmonik toplamının çarpımına yakındır.

::: lemma lem:arf-harmonic (Harmonik toplam)
Her $x \geq 1$ gerçek sayısı için $\ \log x < H(x) \leq 1 + \log x$ olur.
:::

::: proof
$m = \lfloor x \rfloor$ olsun. $1/t$ azalan olduğundan her $n \geq 1$ için $1/n > \int_n^{n+1} dt/t$ ve $n \geq 2$ için $1/n < \int_{n-1}^{n} dt/t$ olur. $n \leq m$ üzerinden toplayınca şunlar elde edilir:
$$
H(x) > \int_1^{m+1} \frac{dt}{t} = \log(m + 1) > \log x , \qquad H(x) \leq 1 + \int_1^m \frac{dt}{t} = 1 + \log m \leq 1 + \log x .
$$
:::

::: theorem thm:arf-divisor-sum (Bölen fonksiyonunun toplamı)
Her $x \geq 1$ gerçek sayısı için
$$
x \log x - x < D(x) \leq x \log x + x .
$$
Yani $n \leq x$ için $\tau(n)$ değerlerinin ortalaması olan $D(x)/x$, $\log x$ sayısından 1'den az farklıdır.
:::

::: proof
$0 \leq \theta_d < 1$ olmak üzere $\lfloor x/d \rfloor = x/d - \theta_d$ yazın. O zaman $D(x) = x H(x) - \sum_{d \leq x} \theta_d$ olur ve $\theta_d$ toplamı $[0, x)$ içindedir. @lem:arf-harmonic gereğince $D(x) \leq x H(x) \leq x \log x + x$ ve $D(x) > x H(x) - x > x \log x - x$ bulunur.
:::

$x$ hata sınırı kabadır. Dirichlet 1849'da daha iyi bir sayım buldu [@dirichlet1849]. $de \leq x$ bölgesi $d$ ve $e$ bakımından simetriktir ve her noktada $d \leq \sqrt{x}$ ya da $e \leq \sqrt{x}$ geçerlidir. Bu yüzden eksenlere yakın iki şeridi saymak ve örtüştükleri kareyi çıkarmak yeterlidir; @fig:arf-hyperbola içindeki resme bakın.

::: proposition prop:arf-hyperbola (Hiperbol yöntemi)
$x \geq 1$ ve $s = \lfloor \sqrt{x} \rfloor$ olsun. O zaman
$$
D(x) = 2 \sum_{d \leq s} \Big\lfloor \frac{x}{d} \Big\rfloor - s^2 .
$$
:::

::: proof
$A$, $de \leq x$ ve $d \leq s$ olan $(d, e)$ ikililerinin kümesi, $B$ ise $e \leq s$ olanların kümesi olsun. $d > s$ ve $e > s$ ise $d, e \geq s + 1 > \sqrt{x}$ ve $de > x$ olur. Dolayısıyla her ikili $A$ içinde ya da $B$ içindedir ve $D(x) = |A| + |B| - |A \cap B|$ olur. Sütun sütun sayınca $|A| = \sum_{d \leq s} \lfloor x/d \rfloor$ ve simetriden $|B| = |A|$ olur. $d, e \leq s$ olan bir ikili için $de \leq s^2 \leq x$ olduğundan $A \cap B$, $s^2$ noktalı $\{1, \dots, s\}^2$ karesinin tamamıdır.
:::

Bu sayma hilesine **hiperbol yöntemi** (hyperbola method) denir. $D(x)$ değerini $x$ yerine yaklaşık $\sqrt{x}$ adımda hesaplar. Ayrıca daha keskin bir tahmin verir. $d \leq s$ üzerindeki toplamda tam değerlerden gelen hata $x$'ten değil, $s \leq \sqrt{x}$ sayısından küçüktür ve @lem:arf-harmonic lemmasının daha ince bir biçimiyle Dirichlet şu sonucu elde etti:
$$
D(x) = x \log x + (2\gamma - 1) x + R(x), \qquad |R(x)| \leq C \sqrt{x} ,
$$
burada $C$ bir sabittir. $\gamma = 0.5772\ldots$, $H(x) - \log x$ farkının limiti olan Euler sabitidir (@sec:arf-link-limits). @exr:arf-dirichlet-divisor alıştırması ayrıntıları ister, @fig:arf-tau-average içindeki resim de sonucu gösterir.

::: figure fig:arf-hyperbola {fig=t1-arf-hyperbola width=0.5}
$de \leq 30$ koşulunu sağlayan 111 kafes noktası. Burada $s = 5$. $d \leq 5$ şeridi (mavi ve koyu) $30 + 15 + 10 + 7 + 6 = 68$ nokta içerir, $e \leq 5$ şeridi (turuncu ve koyu) de 68 nokta içerir ve ikisi $5 \times 5$ karesini (koyu) paylaşır. Yani $D(30) = 2 \cdot 68 - 25 = 111$.
:::

::: figure fig:arf-tau-average {fig=t1-arf-tau-average width=0.85}
$x \leq 1000$ için $(D(x) - x \log x)/x$ niceliği. @thm:arf-divisor-sum gereğince $-1$ ile 1 arasındadır. Gerçekte $2\gamma - 1 = 0.1544\ldots$ değeri (kesikli çizgi) yakınına yerleşir ve salınımlar $1/\sqrt{x}$ gibi küçülür.
:::

$R(x)$ ne kadar küçük yapılabilir? $C\sqrt{x}$ sınırı birçok kez düşürüldü ve $\theta$ sayısı $1/3$'ün biraz altında olan $x^{\theta}$ kuvvetlerine indi. Hardy 1916'da $1/4$'ün altındaki hiçbir üssün geçerli olmadığını ispatladı. En iyi üs bilinmiyor ve onu bulmak Dirichlet bölen problemidir. $\sqrt{x}$ ile verilen tahminin ispatı [@hardy2008, Kısım 18.2] içindedir.

## Euler fonksiyonunun toplamı

$\varphi$ için ana terim Möbius ters çevirmesinden gelir. N1'den iki olgu kullanırız: $\sum_{d \geq 1} \mu(d)/d^2$ serisi mutlak yakınsaktır ve
$$
\sum_{d=1}^{\infty} \frac{\mu(d)}{d^2} = \frac{6}{\pi^2} .
$$
İkinci olgu, Euler'in bir sonucu olan $\sum_{m \geq 1} 1/m^2 = \pi^2/6$ eşitliğinden çıkar. İki mutlak yakınsak seriyi çarpın ve $md = n$ olan terimleri bir araya getirin; $1/n^2$ katsayısı $\sum_{d \mid n} \mu(d) = \varepsilon(n)$ olur, dolayısıyla çarpım 1'dir.

::: proposition prop:arf-phi-sum (Euler fonksiyonunun toplamı)
Her $x \geq 1$ gerçek sayısı için
$$
\Big| \Phi(x) - \frac{3}{\pi^2} x^2 \Big| \leq x (2 + \log x) .
$$
:::

::: proof
@prop:arf-phi-mobius gereğince $\varphi(n) = \sum_{de = n} \mu(d) \, e$ olur. $n \leq x$ üzerinden toplayın ve sabit bir $d$ için terimleri bir araya getirin; o zaman $e$, $1, \dots, \lfloor x/d \rfloor$ değerlerini alır:
$$
\Phi(x) = \sum_{d \leq x} \mu(d) \sum_{e \leq x/d} e = \sum_{d \leq x} \mu(d) \, \frac{\lfloor y_d \rfloor (\lfloor y_d \rfloor + 1)}{2}, \qquad y_d = \frac{x}{d} .
$$
$0 \leq \theta < 1$ olmak üzere $\lfloor y \rfloor = y - \theta$ yazın. O zaman $\lfloor y \rfloor (\lfloor y \rfloor + 1)/2 = y^2/2 + E$ olur, burada $E = y(1 - 2\theta)/2 + (\theta^2 - \theta)/2$ ve $y \geq 1$ için $|E| \leq y/2 + 1/8 \leq y$ olur. Buradan şu bulunur:
$$
\Phi(x) = \frac{x^2}{2} \sum_{d \leq x} \frac{\mu(d)}{d^2} + E', \qquad |E'| \leq \sum_{d \leq x} \frac{x}{d} \leq x (1 + \log x) ,
$$
burada son eşitsizlik @lem:arf-harmonic lemmasından gelir. Son olarak $m = \lfloor x \rfloor$ olsun. Kuyruk için $\big| \sum_{d > m} \mu(d)/d^2 \big| \leq \sum_{d > m} \frac{1}{d(d-1)} = \frac{1}{m} \leq \frac{2}{x}$ sağlanır. Dolayısıyla kısmi toplamı $6/\pi^2$ ile değiştirmek ana terimi en çok $\frac{x^2}{2} \cdot \frac{2}{x} = x$ kadar değiştirir.
:::

Böylece $\Phi(x)$, $x \log x$ mertebesinde bir hataya kadar $3x^2/\pi^2$ değerine eşittir ve $n \leq x$ üzerinde $\varphi(n)/n$ değerlerinin ortalaması $6/\pi^2$ sayısına yakındır. Gerçek hata çok daha küçüktür: $x \leq 1000$ için $0.7x$ değerinin altında kalır.

## Aralarında asal ikililer

İki tam sayının aralarında asal olma olasılığı nedir? $C(N)$, $1 \leq a, b \leq N$ ve $\gcd(a, b) = 1$ olan $(a, b)$ ikililerinin sayısı olsun. Sabit bir $b$ için $b$ ile aralarında asal olan $a \leq b$ değerlerinin sayısı $\varphi(b)$'dir ve $a = b$ yalnızca $b = 1$ için olur. Böylece $a \leq b$ olan ikililerin sayısı $\Phi(N)$'dir, $a \geq b$ olanların sayısı da öyledir ve yalnızca $(1, 1)$ ikisinde de bulunur:
$$
C(N) = 2 \Phi(N) - 1 .
$$
@prop:arf-phi-sum gereğince $C(N)/N^2$, $6/\pi^2 = 0.6079\ldots$ sayısından en çok $(5 + 2\log N)/N$ kadar farklıdır. Yani $\{1, \dots, N\}^2$ içinden rastgele seçilen bir ikili, $6/\pi^2$ sayısına yakın bir olasılıkla, yaklaşık $\%61$ olasılıkla aralarında asaldır. @fig:arf-coprime-grid içindeki resim $N = 40$ durumunu gösterir: $C(40) = 979$ ikili, yani $\%61.2$.

::: figure fig:arf-coprime-grid {fig=t1-arf-coprime-grid width=0.5}
$1 \leq a, b \leq 40$ olan her aralarında asal $(a, b)$ ikilisi için bir nokta: 1600 noktanın 979'u. Çift sayıların satırları ve sütunları yalnızca tek sayı olan eşlerini tutar ve köşegen, $(1, 1)$ dışında boştur.
:::

::: check chk:arf-averages
1. $D(10)$ değerini @sec:arf-functions içindeki tablodan hesaplayın, sonra @prop:arf-hyperbola ile yeniden hesaplayın.
2. @thm:arf-divisor-sum teoremindeki sınırları $x = 10$ için kontrol edin.
3. $\Phi(10)$ ve $C(10)$ değerlerini hesaplayın ve $C(10)/100$ değerini $6/\pi^2$ ile karşılaştırın.
:::
