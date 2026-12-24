---
title: Oluklama
source: content/G9-differential-topology/11-immersions-h-principle/05-hpri-corrugation.md
source_hash: "0a724d67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ilmeğin ortalaması doğrudur. Türevi ilmek boyunca ilerleyen bir dönüşümü nasıl yaparız? Dönüşüme küçük bir dalga ekleriz ve dalgayı hızlı ilerletiriz.

## İki eğimli bir fonksiyon

::: example ex:hpri-zigzag (Verilen bir fonksiyonun yakınında $1$ ve $-1$ eğimleri)
$f \colon [0, 1] \to \mathbb{R}$, $|f'| < 1$ olan bir $C^1$ fonksiyon olsun. $f$'nin yakınında, eğimi her zaman $1$ ya da $-1$ olan parçalı doğrusal bir $f_N$ fonksiyonu arıyoruz. Ortalama değer teoremi gereğince her $[i/N, (i + 1)/N]$ aralığında $f$ fonksiyonu, $|\sigma| < 1$ olmak üzere $\sigma/N$ kadar büyür. $f_N$, $f(i/N)$ değerinden başlasın. Aralığın $(1 + \sigma)/2N$ uzunluğundaki ilk kısmında $1$ eğimiyle yukarı çıkar, $(1 - \sigma)/2N$ uzunluğundaki geri kalanında aşağı iner. Toplamda $\sigma/N$ kadar büyür, bu yüzden bütün $i$ için $f_N(i/N) = f(i/N)$ olur.

Her $x$ için, en çok $1/2N$ uzaklıkta bir $i/N$ noktası vardır. Her iki fonksiyon da $x$ ile $i/N$ arasında en çok bu uzaklık kadar değişir. Bu yüzden $|f_N - f| \leq 1/N$ olur. $f_N$ fonksiyonu $f$'ye istediğimiz kadar yakındır, ama türevi $f'$'ye hiç yakın değildir. Türevinin kısa bir aralık üzerindeki *ortalaması* $f'$'ye yakındır.

Burada türev $1$ ile $-1$ arasında sıçrar. $\{1, -1\}$ kümesi bağlantılı değildir, bu yüzden pürüzsüz bir fonksiyon bunu yapamaz. $\mathbb{R}^2$ içinde birim çember bağlantılıdır ve pürüzsüz dalgalar mümkündür.
:::

## Formül

Sonraki kısımdaki kullanım için parametrelere izin veriyoruz. $U \subseteq \mathbb{R}^d \times \mathbb{R}^m$ açık olsun, noktaları $q = (p, x)$ ile gösterilsin ve $f \colon U \to \mathbb{R}^n$ pürüzsüz olsun. $x_i$ yönündeki türev için $\partial_i$ yazarız. Bir $j \in \{1, \dots, m\}$ yönünü sabit tutalım. Her $q \in U$ için $\gamma_q$, $\mathbb{R}^n$ içinde, $(q, s)$'ye pürüzsüz biçimde bağlı olan ve ortalaması şu olan bir ilmek olsun:
$$ \overline{\gamma_q} = \partial_j f(q) . $$ {#eq:hpri-mean}
$\chi \colon U \to [0, 1]$ pürüzsüz olsun. Bir $N$ doğal sayısı için şöyle tanımlayalım:
$$ f_N(q) = f(q) + \frac{\chi(q)}{N} \, \Gamma(q, N x_j) , \qquad \Gamma(q, u) = \int_0^u \bigl( \gamma_q(s) - \partial_j f(q) \bigr) \, ds . $$ {#eq:hpri-corrugation}
Bu, Theillière'in formülüdür [@theilliere2022]. $f_N$'nin $f$'den $j$ yönünde *oluklama* ile elde edildiğini söyleriz.

::: proposition prop:hpri-corrugation (Oluklama) {lean="none: Mathlib has the derivatives and the integrals that the proof uses, but no corrugation; the Lean project on the sphere eversion has it outside of Mathlib"}
$K \subset U$ kompakt olsun. $c_0 = \max |\chi(q) \Gamma(q, u)|$ ve $1 \leq i \leq m$ için $c_i = \max |\partial_i (\chi \Gamma)(q, u)|$ diyelim; burada maksimumlar $q \in K$ ve $u \in [0, 1]$ üzerinden alınır. O hâlde bütün $q \in K$ ve bütün $N \geq 1$ için şunlar doğrudur:

1. $|f_N(q) - f(q)| \leq c_0 / N$;
2. her $i \neq j$ için $|\partial_i f_N(q) - \partial_i f(q)| \leq c_i / N$;
3. $\bigl| \partial_j f_N(q) - \bigl( (1 - \chi(q)) \, \partial_j f(q) + \chi(q) \, \gamma_q(N x_j) \bigr) \bigr| \leq c_j / N$.
:::

::: proof
@eq:hpri-corrugation içindeki integrand, $s$'ye göre $1$ periyotludur ve @eq:hpri-mean gereğince ortalaması $0$'dır. Bu yüzden bütün $q \in U$ için $\Gamma(q, u + 1) = \Gamma(q, u)$ olur ve aynısı $\partial_i \Gamma$ türevleri için de doğrudur. Demek ki $[0, 1]$ üzerindeki maksimumlar bütün $u \in \mathbb{R}$ için sınırdır. Bu, birinci iddiayı verir. $\frac{1}{N} (\chi\Gamma)(q, N x_j)$ ifadesinin bir $i \neq j$ yönündeki türevi $\frac{1}{N} \partial_i(\chi\Gamma)(q, N x_j)$ olur. Bu, ikinci iddiayı verir. $j$ yönünde zincir kuralı bir terim daha verir ve bu terimde $N$ çarpanı sadeleşir:
$$ \partial_j f_N = \partial_j f + \frac{1}{N} \partial_j(\chi\Gamma)(q, N x_j) + \chi(q) \bigl( \gamma_q(N x_j) - \partial_j f(q) \bigr) . $$
Bu, üçüncü iddiadır.
:::

Demek ki $\chi = 1$ olan yerde $j$ yönündeki türev, $1/N$ mertebesinde bir hata farkıyla, $\gamma_q$ ilmeği boyunca ilerler. Öbür türevler ve dönüşümün kendisi istediğimiz kadar az değişir. $\chi = 0$ olan yerde hiçbir şey değişmez. $\chi$'nin $0$ ile $1$ arasında olduğu yerde türev, $\partial_jf(q)$ ile ilmeğin bir noktası arasındaki doğru parçasının bir noktasına yakındır. Bu nokta, izin verilen türevlerin $\Omega$ kümesinin dışında kalabilir. Sonraki kısımda bununla ilgilenmemiz gerekir.

Yöntemin daha eski biçimi $f_N$ yerine, $f$'nin $x_j = 0$'daki değeri artı $\int_0^{x_j} \gamma_{(\dots, s, \dots)}(Ns) \, ds$ ifadesini alır. O zaman hatalar bir periyot boyunca birbirini götürmez ve birikir. @eq:hpri-corrugation içinde sınırlı $\Gamma$ fonksiyonu $N$'ye bölünür ve uzun bir aralık üzerinde integral almak gerekmez.

## İnce bir tüpte uzun bir eğri

::: example ex:hpri-long-curve (Üç kat uzun)
$c \colon S^1 \to \mathbb{R}^2$, birim teğet vektörü $T(s)$ ve birim normal vektörü $n(s)$ olan regüler bir kapalı eğri olsun ve bütün $s$ için $\ell > |c'(s)|$ olsun. $c$'nin yakınında, sabit $\ell$ hızına sahip bir eğri arıyoruz. Türev, yarıçapı $\ell$ olan çemberde kalmalıdır. Şu ilmekleri kullanırız:
$$ \gamma_s(u) = \ell \Bigl( \cos\bigl( \alpha(s) \cos 2\pi u \bigr) T(s) + \sin\bigl( \alpha(s) \cos 2\pi u \bigr) n(s) \Bigr) , $$ {#eq:hpri-bessel-loop}
Bu ilmekler çemberin bir yayı üzerinde ileri geri salınır. Ortalamanın $n$ boyunca bileşeni $0$'dır, çünkü $u$'nun $1/2$ kadar kaydırılması sinüsün işaretini değiştirir. Bu yüzden $\overline{\gamma_s} = \ell J(\alpha(s)) \, T(s)$ olur; burada $J$ şudur:
$$ J(\alpha) = \int_0^1 \cos(\alpha \cos 2\pi u) \, du . $$
Bu, $J_0$ Bessel fonksiyonudur. $J(0) = 1$ olur ve $0 < \alpha < \pi$ için $J'(\alpha) < 0$ olur, çünkü $0 < |y| \leq 1$ için $y \sin(\alpha y) > 0$ olur. $J$'nin ilk sıfırı $\alpha \approx 2.4048$'dir. Bu yüzden $J(\alpha(s)) = |c'(s)|/\ell$ olan pürüzsüz bir $\alpha(s)$ vardır ve @eq:hpri-mean sağlanır.

$c(s) = e^{2\pi i s}$ birim çemberi için $\ell = 6\pi$ alın. O zaman $J(\alpha) = 1/3$ ve $\alpha \approx 1.8114$ olur. Oluklanmış $c_N$ eğrisinin uzunluğu yaklaşık olarak $6\pi \approx 18.850$'dir, yani çemberin uzunluğunun üç katıdır. Bir program uzunluğu ve çembere olan en büyük uzaklığı hesaplar:

| $N$ | $c_N$'nin uzunluğu | en büyük $\lvert c_N - c \rvert$ |
| --- | --- | --- |
| $10$ | 18.870 | 0.370 |
| $30$ | 18.852 | 0.123 |
| $100$ | 18.850 | 0.037 |

Uzaklık yaklaşık $3.7/N$'dir. @prop:hpri-corrugation gereğince uzunluktaki hata en çok $1/N$ mertebesindedir ve burada daha da küçüktür. @fig:hpri-corrugation eğrileri gösteriyor.
:::

::: figure fig:hpri-corrugation {fig=g9-hpri-corrugation width=1.0}
Kesikli çizilen birim çemberin yakınında, uzunlukları neredeyse aynı olan üç eğri. (a) $N = 10$. (b) $N = 30$. (c) $N = 100$. Dalgalar küçülür ama eğimleri küçülmez.
:::

$c_N$ eğrileri çembere yakınsar ama uzunlukları çemberin uzunluğuna yakınsamaz. Demek ki bir eğrinin uzunluğu, noktaların uzaklığı bakımından eğriye sürekli biçimde bağlı değildir. Türeve bağlıdır.

::: pitfall pit:hpri-c0 (Uzaklıkta yakın olmak türevde yakın olmak değildir)
@prop:hpri-corrugation içindeki $f_N$ dönüşümleri $f$'ye düzgün yakınsar. $j$ yönündeki türev, ilmekler sabit olmadıkça yakınsamaz. “$f_N$, $f$'ye yakındır” gibi bir önerme, bunun hangi topolojide olduğunu söylemelidir. Bu bölümde bu, değerlerin uzaklığı anlamına gelir.
:::

::: check chk:hpri-corrugation
1. $\mathbb{R}$ üzerinde $f = 0$, $\chi = 1$ ve $\gamma(s) = \cos 2\pi s$ olsun. $f_N$'yi ve $c_0$'ı hesaplayın.
2. $n = 1$ olsun ve bütün $\gamma_q$ ilmeklerinin değerlerini $(0, \infty)$ içinde aldığını varsayın. @eq:hpri-mean, $f$ hakkında ne söyler?
3. @ex:hpri-zigzag içindeki $f_N$ fonksiyonu süreksiz ilmeklerden elde edilir. Bunlar hangi ilmeklerdir ve $0 \leq u \leq 1$ için $\Gamma(q, u)$ nedir?
:::
