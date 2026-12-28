---
title: Riemann toplamları
source: content/N1-calculus/10-riemann-integral/07-ri-riemann-sums.md
source_hash: "ad3473a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alt ve üst toplamlar, $f$ fonksiyonunun her parçadaki infimumunu ve supremumunu gerektirir. Çoğu fonksiyon için bunları hesaplamak zordur. Bir bilgisayar ya da bir değer tablosu olan biri bunun yerine her parçada $f$ fonksiyonunun tek bir değerini alır. Bu, Riemann'ın 1854'te integrale kendi verdiği biçimdir.

::: definition def:riemann-sum (Riemann toplamı)
$P = \{x_0, \dots, x_n\}$, $[a, b]$ aralığının bir bölüntüsü olsun. Her parçadan birer tane olmak üzere seçilen $t_k \in [x_{k-1}, x_k]$ noktalarına etiket denir. $P$ bölüntüsü ve $t = (t_1, \dots, t_n)$ etiketleri birlikte bir **etiketli bölüntü** (tagged partition) oluşturur. $f$ fonksiyonunun bu etiketli bölüntü için **Riemann toplamı** (Riemann sum) şudur:
$$ S(f, P, t) = \sum_{k=1}^{n} f(t_k) \, \Delta x_k . $$
:::

::: lean def:riemann-sum
:::

Her $k$ için $m_k \le f(t_k) \le M_k$ olduğundan her Riemann toplamı alt toplamla üst toplamın arasında kalır:
$$ L(f, P) \le S(f, P, t) \le U(f, P) . $$ {#eq:ri-riemann-between}
Artan bir fonksiyonda etiket olarak sol uçlar alt toplamı, sağ uçlar üst toplamı verir. Genel olarak alt toplamın bir Riemann toplamı olması gerekmez, çünkü infimum bir fonksiyon değeri olmak zorunda değildir. @fig:ri-riemann-sum-tags, tek bir bölüntü için dört Riemann toplamını gösteriyor.

::: figure fig:ri-riemann-sum-tags {fig=n1-riemann-sum-tags width=1}
$f(x) = 0.6 + 1.2x - 0.35x^2$ fonksiyonu, $[0, 3]$ aralığında beş eşit parçayla. Her dikdörtgenin yüksekliği, grafik üzerindeki nokta olan etiketteki $f(t_k)$ değeridir. (a) Sol uçlar, (b) sağ uçlar, (c) orta noktalar, (d) etiketler parçaların $0.15$, $0.8$, $0.45$, $0.9$, $0.3$ kesirlerinde. İntegral $4.05$'tir ve dört toplam $3.8520$, $4.1220$, $4.0815$ ve $3.9950$'dir.
:::

Dört toplam birbirinden farklıdır ama dördü de Bölüm 11'in hesapladığı $4.05$ integralinden en çok $0.2$ uzaktadır. En yakın olan, $0.0315$ hatayla orta nokta toplamıdır. $[0, 1]$ aralığında $x^2$ için ve $n$ eşit parçayla orta nokta toplamı şudur:
$$ \frac1n \sum_{k=1}^{n} \Big( \frac{k - \tfrac12}{n} \Big)^2 = \frac13 - \frac{1}{12 n^2} , $$
ve Go programının testleri bunu $n \le 40$ için kontrol eder. Hatası $1/n^2$ gibi azalır, alt ve üst toplamların hatası ise $1/n$ gibi azalır. Farkı Bölüm 13 açıklar.

Riemann toplamlarının “parçalar küçüldükçe integrale yakınsadığını” söyleyebilmek için parçaların büyüklüğünü ölçen bir niceliğe ihtiyacımız var.

::: definition def:mesh (İncelik)
Bir $P$ bölüntüsü için **incelik** (mesh), en geniş parçasının genişliğidir:
$$ \operatorname{mesh}(P) = \max \{ \Delta x_k : k = 1, \dots, n \} . $$
:::

::: lean def:mesh
:::

Bir inceltmenin inceliği daha büyük olmaz. $n$ eşit parçalı bölüntünün inceliği $(b - a)/n$'dir. Küçük bir incelik, tek bir bölüntü için küçük bir farktan daha güçlü bir koşuldur: parçaların nerede olurlarsa olsunlar hepsinin kısa olmasını ister.

::: theorem thm:riemann-sums-converge (Riemann toplamları integrale yakınsar)
$f$, $[a, b]$ aralığında sınırlı olsun ve $I$ bir gerçek sayı olsun. Aşağıdakiler denktir.

1. $f$ fonksiyonu $[a, b]$ aralığında integrallenebilirdir ve $\int_a^b f = I$ olur.
2. Her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki, $\operatorname{mesh}(P) < \delta$ olan her $P$ bölüntüsü ve her $t$ etiket seçimi için $|S(f, P, t) - I| < \varepsilon$ olur.
:::

::: proof
Önce 1'in 2'yi gerektirdiğini gösterelim. $\varepsilon > 0$ olsun. @thm:riemann-criterion gereğince $U(f, P_0) - L(f, P_0) < \varepsilon/2$ olan bir $P_0 = \{y_0, \dots, y_N\}$ bölüntüsü vardır. $[a, b]$ üzerinde $|f(x)| \le B$ olacak biçimde bir $B > 0$ sınırı alalım ve şunu koyalım:
$$ \delta = \frac{\varepsilon}{8NB} . $$
$P$, $\operatorname{mesh}(P) < \delta$ olan bir bölüntü olsun ve $P' = P \cup P_0$ olsun. $U(f, P)$ ile $U(f, P')$ toplamlarını karşılaştıralım. $P$'nin, uçları hariç içinde $P_0$'a ait nokta bulunmayan bir parçası $P'$'nin de bir parçasıdır ve iki toplamda aynı terimi verir. $P$'nin içinde $P_0$'a ait noktalar bulunan bir parçası $P'$'de daha küçük parçalara bölünür. Bu parçanın $U(f, P)$ içindeki $M_k \Delta x_k$ terimi ile $U(f, P')$ içindeki küçük parçalarının terimleri toplamı, ikisi de $[-B \Delta x_k, B \Delta x_k]$ aralığında kalır. Dolayısıyla en çok $2B \Delta x_k < 2B\delta$ kadar farklıdırlar. $P$'nin bir parçasının içinde yalnızca $P_0$'ın $N - 1$ iç noktası $y_1, \dots, y_{N-1}$ bulunabilir ve her nokta en çok bir parçanın içindedir. Bu yüzden $P$'nin en çok $N - 1$ parçası bölünür. Buradan şu çıkar:
$$ U(f, P) < U(f, P') + 2NB\delta \le U(f, P_0) + 2NB\delta , $$
burada ikinci adım için @lem:ri-refinement kullanılır. Aynı biçimde $L(f, P) > L(f, P_0) - 2NB\delta$ olur. Çıkaralım:
$$ U(f, P) - L(f, P) < U(f, P_0) - L(f, P_0) + 4NB\delta < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
@prop:ri-lower-le-upper ve @eq:ri-riemann-between gereğince hem $I$ hem de $S(f, P, t)$, $[L(f, P), U(f, P)]$ aralığında yer alır. Böylece $|S(f, P, t) - I| < \varepsilon$ olur.

Şimdi 2'nin 1'i gerektirdiğini gösterelim. $\varepsilon > 0$ olsun, $\delta$ değerini 2'deki gibi alalım ve $\operatorname{mesh}(P) < \delta$ olan bir $P$ bölüntüsü seçelim. Her parçada $M_k - \varepsilon/(b - a)$ sayısı değerlerin bir üst sınırı değildir. Bu yüzden $f(t_k) > M_k - \varepsilon/(b - a)$ olan bir $t_k$ etiketi vardır (@prop:reals-sup-approx). Bu etiketler için şu olur:
$$ S(f, P, t) > \sum_{k=1}^{n} \Big( M_k - \frac{\varepsilon}{b - a} \Big) \Delta x_k = U(f, P) - \varepsilon , $$
dolayısıyla $U(f, P) < S(f, P, t) + \varepsilon < I + 2\varepsilon$ bulunur. İnfimumlara yakın etiketlerle aynı biçimde $L(f, P) > I - 2\varepsilon$ olur. Böylece $U(f, P) - L(f, P) < 4\varepsilon$ olur ve $f$, @thm:riemann-criterion gereğince integrallenebilirdir. İntegrali, her $\varepsilon > 0$ için $[L(f, P), U(f, P)] \subseteq (I - 2\varepsilon, I + 2\varepsilon)$ aralığında yer alır, yani integral $I$'dır.
:::

::: lean thm:riemann-sums-converge
:::

Teorem şunu söyler: alt ve üst toplamlarla verilen Darboux tanımı ile küçük incelikli etiketli toplamlarla verilen Riemann tanımı aynı integrallenebilir fonksiyonları ve aynı integralleri verir. İlk biçim ispatlar için, ikinci biçim hesaplar için daha kolaydır. Dizilerle şöyle ifade edilir.

::: corollary cor:ri-riemann-sequence (Riemann toplamlarının limitleri)
$f$, $[a, b]$ aralığında integrallenebilir olsun ve $(P_n, t^{(n)})$, $\operatorname{mesh}(P_n) \to 0$ olan etiketli bölüntüler olsun. O zaman $S(f, P_n, t^{(n)}) \to \int_a^b f$ olur. Özel olarak, eşit parçalar ve etiket olarak sağ uçlar için şu olur:
$$ \lim_{n \to \infty} \frac{b - a}{n} \sum_{k=1}^{n} f\Big( a + k \, \frac{b - a}{n} \Big) = \int_a^b f . $$
:::

::: proof
$\varepsilon > 0$ olsun ve @thm:riemann-sums-converge içinden $\delta$ değerini alalım. $\operatorname{mesh}(P_n) \to 0$ olduğundan, $n \ge N$ için $\operatorname{mesh}(P_n) < \delta$ olan bir $N$ vardır. O zaman $|S(f, P_n, t^{(n)}) - \int f| < \varepsilon$ olur.
:::

::: lean cor:ri-riemann-sequence
:::

Sonuç, bazı toplam limitlerini integrale çevirir. Püf noktası, toplamı bir Riemann toplamı olarak görmektir.

::: example ex:ri-limit-of-sum (İntegral olarak bir limit)
$\lim_{n \to \infty} \sum_{k=1}^{n} \frac{k^2}{n^3}$ limitini bulun. Terimi $\frac1n \big( \frac kn \big)^2$ olarak yazın. Bu, $[0, 1]$ aralığında $x^2$ fonksiyonunun, $n$ eşit parça ve etiket olarak sağ uçlarla Riemann toplamıdır. Dolayısıyla limit $\int_0^1 x^2 \, dx = \tfrac13$ olur.

Aynı biçimde şu olur:
$$ \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} = \frac1n \sum_{k=1}^{n} \frac{1}{1 + k/n} \to \int_0^1 \frac{dx}{1 + x} = \int_1^2 \frac{dt}{t} . $$
$1/(1 + x)$ fonksiyonu sürekli olduğundan limit vardır. Bölüm 11, bu integralin $\ln 2 \approx 0.693$ olduğunu gösterir. Bölüm 16, $\ln$ fonksiyonunu geliştirir.
:::

::: pitfall pit:ri-one-sequence
Etiketleri sabit tutulan tek bir bölüntü dizisi boyunca Riemann toplamlarının yakınsaklığı, integrallenebilirliği ispatlamaz. @sec:ri-not-integrable içindeki Dirichlet fonksiyonunda eşit parçalar ve etiket olarak sağ uçlar alınırsa bütün etiketler rasyoneldir ve her toplam 1'dir, yani toplamlar yakınsar. Başka etiketler başka limitler verir. @thm:riemann-sums-converge içindeki madde 2, küçük incelikli bütün bölüntüleri ve bütün etiketleri ister.
:::

::: check chk:ri-riemann-sums
1. $f(x) = x^2$ fonksiyonunun $[0, 2]$ aralığında, $P = \{0, \tfrac12, 1, 2\}$ bölüntüsü ve etiket olarak orta noktalarla Riemann toplamını hesaplayın.
2. $\{0, 0.1, 0.5, 0.6, 1\}$ bölüntüsünün inceliği nedir? İnceliği $0.2$ olan bir inceltmesini verin.
3. $\lim_{n \to \infty} \sum_{k=1}^{n} \frac{n + k}{n^2}$ limitini bir integral olarak yazın ve hesaplayın.
:::
