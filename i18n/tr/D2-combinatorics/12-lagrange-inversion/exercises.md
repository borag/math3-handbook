---
title: Alıştırmalar
source: content/D2-combinatorics/12-lagrange-inversion/exercises.md
source_hash: "7d173702"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lgi-motzkin-iteration {level=1}
$T = x(1 + T^2)$ olsun.

1. @eq:lgi-iteration yinelemesiyle $T$'nin katsayılarını $x^7$'ye kadar bulun.
2. Aynı katsayıları @eq:lgi-lagrange ile yeniden bulun ve $[x^{2m+1}] \, T = C_m$ ile $[x^{2m}] \, T = 0$ olduğunu gösterin.
3. $T$ hangi düzlem ağaçlarını sayar?
:::

::: exercise exr:lgi-fuss-small {level=1}
1. @def:lgi-fuss-catalan ile $n \le 5$ için $C^{(3)}_n$ sayılarını ve $n \le 4$ için $C^{(4)}_n$ sayılarını hesaplayın.
2. 2 iç düğümü olan 3 üçlü ağacı çizin. Ayrıca $m = 4$ olan ve 2 iç düğümü olan 4 ağacı çizin.
3. $C^{(2)}_n = C_n$ ve $C^{(1)}_n = 1$ olduğunu kontrol edin. $m = 1$ durumu hangi ağaçları sayar?
:::

::: exercise exr:lgi-rooted-small {level=1}
1. $\{1, 2, 3\}$ üzerindeki 9 köklü etiketli ağacı çizin ve $3^{3-1} = 9$ eşitliğini kontrol edin.
2. $[4]$ üzerindeki 64 köklü etiketli ağacın kaçının kökü 1'dir? Kaçının kökünün üç çocuğu vardır?
3. $T = x e^T$ serisinin ilk dört katsayısını @eq:lgi-iteration ile bulun ve $n^{n-1}/n!$ ile karşılaştırın.
:::

::: exercise exr:lgi-inverses {level=1 compute=true}
Her serinin bileşke tersi için ilk dört sıfırdan farklı katsayıyı, $\phi(w) = w/F(w)$ alarak @thm:lgi-lagrange-inversion ile bulun.

1. $F(w) = \sin w$.
2. $F(w) = \log(1 + w)$. Sonucu $e^x - 1$ ile karşılaştırarak kontrol edin.
3. $F(w) = w e^{-w^2}$.
:::

::: exercise exr:lgi-powers {level=2}
$P$, düzlem ağaçlarının serisi olsun: $P = x/(1 - P)$.

1. $[x^n] \, P^k$ değerini @eq:lgi-powers ile bulun ve $P^2$'nin $x^5$'e kadar olan katsayılarıyla kontrol edin.
2. $P - P^2 = x$ olduğunu, dolayısıyla $P = (1 - \sqrt{1 - 4x})/2$ olduğunu ispatlayın. Sonra $k = 2$ için $[x^n] \, P^k$ değerini $P^2 = P - x$ eşitliğinden yeniden bulun.
3. Uzunluğu $2n$ olan bir Dyck yolu, adımlarının bazılarında 0 yüksekliğine döner. Tam olarak $k$ kez dönen yolları $k$ düzlem ağacından oluşan dizilerle eşleyin ve sayılarını bulun.
:::

::: exercise exr:lgi-leaves {level=2}
1. $n$ düğümlü ve $j$ yapraklı düzlem ağaçlarını saymak için @thm:lgi-lagrange-inversion teoremini $\phi(w) = u + w/(1 - w)$ ile kullanın. Burada $u$ bir yaprağı işaretler.
2. $n \ge 2$ için sayının $\frac{1}{n} \binom{n}{j} \binom{n - 2}{j - 1}$ olduğunu ve bunun @def:smb-narayana içindeki $N(n - 1, j)$'ye eşit olduğunu gösterin.
3. Aynı sayıyı, $n = 5$ için @eq:lgi-degrees ile derece dizileri üzerinden toplayarak bulun.
:::

::: exercise exr:lgi-forests-count {level=2 compute=true}
1. Kökleri tam olarak 1 ve 2 olan, $\{1, 2, 3\}$ üzerindeki ormanları listeleyin ve @thm:lgi-forests içindeki $k n^{n-k-1}$ değerini kontrol edin.
2. Bütün köklere bağlanan yeni bir $0$ köşesi ekleyerek, $[n]$ üzerindeki bütün köklü ormanların sayısının $(n + 1)^{n-1}$ olduğunu ispatlayın.
3. Aynı sayıyı $e^{T(x)}$ serisinden @eq:lgi-burmann ile bulun.
:::

::: exercise exr:lgi-abel-small {level=2}
1. @eq:lgi-abel eşitliğini $n = 1$ ve $n = 2$ için elle kontrol edin.
2. @eq:lgi-abel içinde $a = 1$ ve $b = 0$ alın ve $n = 3$ için iki tarafı da fonksiyon sayısı olarak okuyun.
3. $e^{aT} e^{bT} = e^{(a+b)T}$ çarpımından ikinci Abel özdeşliğini türetin: $\sum_k \binom{n}{k} (k + a)^{k-1}(n - k + b)^{n-k-1} = \frac{a + b}{ab}(n + a + b)^{n-1}$.
:::

::: exercise exr:lgi-degree-counts {level=2}
1. 10 düğümlü düzlem ağaçlarından kaçında iki çocuklu 3 düğüm, bir çocuklu 3 düğüm ve 4 yaprak vardır?
2. $[8]$ üzerindeki etiketli ağaçlardan kaçının dereceleri bu sırayla $3, 3, 2, 2, 1, 1, 1, 1$'dir?
3. $[n]$ üzerindeki etiketli ağaçlardan kaçı yoldur? Cevabınızı, derecesi 1 olan köşeler üzerinden toplayarak @eq:lgi-labelled-degrees ile kontrol edin.
:::

::: exercise exr:lgi-schroeder {level=2 compute=true}
Her düğümün ya hiç çocuğu olmadığı ya da en az iki çocuğu olduğu düzlem ağaçlarını ele alın.

1. @prop:lgi-lukasiewicz ile, $j \ge 2$ yapraklı ve $i$ diğer düğümlü böyle ağaçların sayısının $\frac{1}{i + j} \binom{i + j}{i} \binom{j - 2}{i - 1}$ olduğunu gösterin.
2. $j \le 6$ için $j$ yapraklı böyle ağaçların sayısını hesaplayın. Bunlar küçük Schröder sayılarıdır: $1, 1, 3, 11, 45, 197$.
:::

::: exercise exr:lgi-cycle-lemma-proof {level=3}
@thm:lgi-lagrange-powers teoremini devir lemmasıyla ve @thm:lgi-plane-trees-degrees teoremini kullanmadan ispatlayın. Ağırlığı $\phi_{c_1} \cdots \phi_{c_n}$ ve toplamı $n - k$ olan $(c_1, \dots, c_n)$ kelimelerini döndürme sınıflarına ayırın ve her sınıftaki orman kelimelerini @prop:lgi-lukasiewicz ile sayın.
:::

::: exercise exr:lgi-residue-powers {level=3}
1. Lagrange-Bürmann formülünü @eq:lgi-burmann, @thm:lgi-lagrange-inversion teoreminin ispatındaki gibi, formal rezidülerle doğrudan ispatlayın.
2. İkinci biçimi @eq:lgi-burmann-second ispatlayın: $[x^n] \, H(T)/(1 - x\phi'(T)) = [w^n] \, H(w)\phi(w)^n$.
3. 2\. maddeyi kullanarak $\sum_n \binom{2n}{n} x^n = 1/\sqrt{1 - 4x}$ olduğunu gösterin.
:::

::: exercise exr:lgi-labelled-proof {level=3}
@thm:lgi-labelled-degrees teoremini $n$ üzerinde tümevarımla ispatlayın. Bir $d_i$ değeri 1'dir; bunun $d_n = 1$ olduğunu varsayın. $n$ yaprağını çıkarın, komşusu üzerinden toplayın ve multinom katsayılarının indirgeme bağıntısını kullanın. İspatı D1'deki Prüfer eşlemesiyle karşılaştırın.
:::

::: exercise exr:lgi-dwass-proof {level=3}
1. @thm:lgi-dwass teoremini $k = 1$ için, üreteç fonksiyonlar olmadan, soy ağacının Łukasiewicz kelimesini kullanarak devir lemmasıyla ispatlayın.
2. $p_0 = 1 - p$, $p_2 = p$ olan yavru dağılımı için $\mathbb{P}(N = 2m + 1)$ değerini bulun ve seriyi toplayarak $\mathbb{P}(N < \infty) = \min\bigl(1, (1 - p)/p\bigr)$ olduğunu gösterin.
3. $\lambda < 1$ olan Poisson dağılımı için $\mathbb{P}(N = n)$ değerinin $n^{-3/2} (\lambda e^{1 - \lambda})^n$ gibi azaldığını gösterin.
:::

::: exercise exr:lgi-lagrange-paper {level=4 source=lagrange1770b}
Lagrange serisini 1770'te, $\alpha$ yakınındaki bir $x$ kökü için $\alpha - x + \varphi(x) = 0$ denklemini çözmek amacıyla buldu. Makalesinin ilk kısmını okuyun. Formülünü, kökün bir $\psi(x)$ fonksiyonu için @thm:lgi-burmann teoremindeki gösterimle yeniden yazın ve $u - e \sin u = M$ Kepler denklemine uygulayarak $u$'yu $e^3$ mertebesine kadar bulun.
:::

::: exercise exr:lgi-raney {level=4 source=raney1960}
G. N. Raney devir lemmasını ispatladı ve onu Lagrange formülünü ispatlamak için kullandı. Makalesini okuyun ve onun fonksiyonel bileşke örüntülerinin bu bölümdeki Łukasiewicz kelimelerine nasıl karşılık geldiğini açıklayın. $B_m = 1 + x B_m^m$ olan $B_m(x)$ serileri için özdeşliğini ispatlayın: $B_m^r$ kuvvetlerinin katsayıları $\frac{r}{mn + r}\binom{mn + r}{n}$'dir.
:::

::: exercise exr:lgi-gessel {level=4 source=gessel2016}
I. Gessel'in derleme makalesi, Lagrange ters çevirmesinin pek çok biçimini ve ispatını bir araya getirir. Çok değişkenli formülle ilgili kısmı okuyun. Bunu, düğümleri kırmızı ya da mavi olan düzlem ağaçlarını saymak için kullanın. Bu ağaçlarda kırmızı bir düğümün yalnızca mavi çocukları vardır, mavi bir düğümün çocukları ise iki renkten herhangi birinde olabilir.
:::

::: exercise exr:lgi-lambert-branches {level=4 source=corless1996}
R. M. Corless ve ortak yazarları Lambert W fonksiyonunu adlandırdı ve kullanımlarını bir araya getirdi. Dallar ve seri üzerine kısımlarını okuyun. $W(x)$'in 0'daki serisinin $\lvert x \rvert < 1/e$ için yakınsadığını ispatlayın ve $W$'nin $x = -1/e$ dal noktası yakınındaki serisini, $p = \sqrt{2(ex + 1)}$ kuvvetlerinde $p^3$'e kadar bulun.
:::

::: exercise exr:lgi-progeny {level=4 source=dwass1969}
Dwass'ın makalesini ve Otter'ın 1949 tarihli makalesini [@otter1949] okuyun. Sonlu bir $\sigma^2 > 0$ varyansı olan ve $d > 1$ olmak üzere bir $d\mathbb{Z}$ kafesi üzerinde yoğunlaşmamış kritik bir yavru dağılımı için @eq:lgi-critical eşitliğini yerel limit teoreminden ispatlayın. Sonra, tükenme koşuluna bağlı, $p_0 > 0$ olan kritik üstü bir sürecin, yavru olasılık üreten fonksiyonu $\phi(qw)/q$ olan kritik altı bir süreç olduğunu gösterin. Burada $q$ tükenme olasılığıdır.
:::
