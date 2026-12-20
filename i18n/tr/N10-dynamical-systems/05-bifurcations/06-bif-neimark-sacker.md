---
title: Neimark-Sacker çatallanması
source: content/N10-dynamical-systems/05-bifurcations/06-bif-neimark-sacker.md
source_hash: "331692fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemsel bir dönüşümün sabit noktasının hiperbolikliği yitirmesinin üçüncü yolu, birim çemberi geçen $\lambda, \bar\lambda$ karmaşık çarpanı çiftidir. Bu, Hopf çatallanmasının dönüşümler için karşılığıdır, ancak bir farkla. Doğan şey değişmez bir kapalı eğridir ve dönüşümün bu eğri üzerindeki hâli, yörüngeleri periyodik ya da yoğun olabilen bir çember homeomorfizmasıdır. Dolayısıyla çatallanmadan sonraki dinamiği Bölüm 6'daki dönme sayısı belirler.

::: definition def:bif-neimark-sacker (Neimark-Sacker çatallanması)
$f(x, \mu)$, $\mathbb{R}^2$'nin dönüşümlerinden oluşan bir aile olsun ve $p(\mu)$ sabit noktasının çarpanları $0 < \theta(\mu) < \pi$ için $\rho(\mu) e^{\pm i\theta(\mu)}$ olsun. $\rho(\mu_0) = 1$ ise ve şu koşul sağlanıyorsa aile $\mu_0$'da bir **Neimark-Sacker çatallanması** (Neimark-Sacker bifurcation) gösterir. $\mu_0$'ın bir yanında $p(\mu)$ çevresinde değişmez bir kapalı eğri vardır ve $\mu \to \mu_0$ iken bu eğri $p(\mu_0)$'a büzülür. Öbür yanda $p(\mu_0)$ yakınında böyle bir eğri yoktur.
:::

## Normal biçim

Doğrusal kısmın $z \mapsto \lambda z$ olduğu $z$ karmaşık koordinatını kullanın. @sec:bif-normal-forms içindeki gibi ikinci değişken, $\bar\lambda$ çarpanlı $\bar z$'dir. $\lambda_0 = e^{i\theta_0}$, $\mu_0$'daki çarpan olsun. $z$ denklemindeki bir $z^p \bar z^q$ tek terimlisi, $\lambda_0 = \lambda_0^p \bar\lambda_0^q = \lambda_0^{p - q}$ olduğunda, yani $\lambda_0^{p - q - 1} = 1$ olduğunda rezonanttır. $p = q + 1$ için bu her zaman sağlanır, dolayısıyla $z|z|^2$ rezonanttır, tıpkı Hopf çatallanmasında olduğu gibi. $2$. ve $3$. dereceden öbür tek terimliler için $p - q - 1$ sayısı $\pm 1$, $\pm 2$, $-3$ ve $-4$'ten biridir. Bu yüzden şu koşul sağlanırsa
$$ \lambda_0^k \ne 1 \qquad \text{şu değerler için: } k = 1, 2, 3, 4 , $$ {#eq:bif-strong-resonance}
hepsi yok edilebilir ve dönüşüm şu biçimi alır:
$$ z \mapsto \lambda(\mu) z + c_1(\mu) \, z|z|^2 + O(|z|^4) . $$ {#eq:bif-ns-normal}
Dışarıda bırakılan $1$, $-1$, $e^{\pm 2\pi i/3}$ ve $\pm i$ çarpanlarına **güçlü rezonans** (strong resonance) denir. Kutupsal koordinatlarda $z = re^{i\varphi}$ için normal biçim şunu verir:
$$ r \mapsto \rho(\mu) r + d(\mu) r^3 + O(r^4) , \qquad \varphi \mapsto \varphi + \theta(\mu) + O(r^2) , $$ {#eq:bif-ns-polar}
burada $d(\mu) = \operatorname{Re}(\bar\lambda c_1)/\rho(\mu)$ olup $\mu = 0$'da $\operatorname{Re}(\bar\lambda_0 c_1)$'e eşittir. Bu, $|\lambda z + c_1 z|z|^2| = |\lambda| r \, \big| 1 + (c_1/\lambda) r^2 \big|$ eşitliğinden gelir.

::: theorem thm:bif-neimark-sacker (Neimark-Sacker çatallanması)
$f(x, \mu)$, $f(0, \mu) = 0$ olan, $0$'daki çarpanları $\rho(0) = 1$ ve $\rho'(0) \ne 0$ olmak üzere $\rho(\mu) e^{\pm i\theta(\mu)}$ olan, $\mathbb{R}^2$'nin dönüşümlerinden oluşan $C^\infty$ bir aile olsun. $\lambda_0 = e^{i\theta(0)}$ sayısının @eq:bif-strong-resonance koşulunu sağladığını ve @eq:bif-ns-polar içinde $d(0) \ne 0$ olduğunu varsayın. O zaman $\rho'(0)\mu/d(0) < 0$ olan küçük $\mu$ için $f_\mu$ dönüşümünün $0$ yakınında tek bir değişmez kapalı eğrisi vardır. Bu eğri $0$'ı çevreler, ondan $\sqrt{|\mu|}$ mertebesinde bir uzaklıktadır ve $d(0) < 0$ ise yakındaki yörüngeleri çeker, $d(0) > 0$ ise iter. Öbür işaretten küçük $\mu \ne 0$ için $0$ yakınında değişmez bir kapalı eğri yoktur.
:::

İspat [@kuznetsov2004, Kısım 4.6 ve 4.7] içindedir; sonucu Neimark duyurmuş [@neimark1959], Sacker ise tezinden çıkardığı bir makalede ispatlamıştır [@sacker1965]. Fikir @eq:bif-ns-polar içinde görülür. $O(r^4)$ terimleri olmasaydı yarıçap açıya bağlı olmazdı ve $r \mapsto \rho r + d r^3$ dönüşümünün $r^2 = (1 - \rho)/d$ sabit noktası olurdu; bu nokta $\rho - 1$ ile $d$ zıt işaretliyse pozitiftir. Bu yarıçaplı çember değişmezdir ve dönüşüm onu $\theta(\mu) + O(r^2)$ kadar döndürür. $O(r^4)$ terimleri $r$'yi $\varphi$'ye bağlar. İspatın işi, bir kapalı eğrinin, $r = R(\varphi)$ eğrileri uzayında bir büzülme dönüşümünün sabit noktası olarak, @sec:stm-graph-transform içindeki grafik dönüşümü ruhuyla korunduğunu göstermektir. Hopf çatallanmasının aksine Poincaré dönüşümüyle kısa bir ispat yoktur: bir ışına dönüş, farklı noktalar için farklı sayıda adım alır.

## Eğri üzerindeki hareket

Dönüşüm değişmez eğriyi kendine gönderir ve yönünü korur, dolayısıyla $\varrho_\mu$ dönme sayılı, Bölüm 6 anlamında bir çember homeomorfizmasıdır (@def:rotn-rotation-number). Çatallanma yakınında $\varrho_\mu$, dönüşümün döndüğü yöne göre $\theta(0)/2\pi$'ye ya da $1 - \theta(0)/2\pi$'ye yakındır. $\varrho_\mu$ irrasyonelse $f_\mu$ dönüşümünün eğri üzerinde periyodik noktası yoktur (@thm:rotn-rational) ve kısıtlama Denjoy teoreminin (@thm:rotn-denjoy) uygulanabileceği kadar pürüzsüzse eğri üzerindeki her yörünge bütün eğriye yayılır. $\varrho_\mu = p/q$ ise eğri $q$ periyotlu çevrimler taşır; tipik olarak biri çeken, biri eyer tipindedir ve eğri üzerindeki öbür yörüngeler çeken çevrimlere yaklaşır. $\mu$ çatallanmadan uzaklaştıkça dönme sayısı değişir ve her rasyonel değerde $\mu$'nün bir aralığı boyunca kilitlenir. İki parametreli bir ailede bu aralıklar, @def:rotn-tongue içindeki Arnold dilleri gibi bölgeler doldurur. Bu bölgeler, çarpanların $\rho$ modülünün $1$ olduğu eğriden, $\theta/2\pi = p/q$ olan noktalarda çıkarak büyür. @eq:bif-strong-resonance içindeki güçlü rezonanslar $q \le 4$ olan dillerdir. Eğriye yakın yerlerde o kadar geniştirler ki teoremin resmi orada geçerli olmaz.

::: example ex:bif-delayed-logistic (Gecikmeli lojistik dönüşüm)
[@kuznetsov2004, Kısım 4.7] içinde incelenen, gecikmeli bir nüfus modeli şudur:
$$ (x, y) \mapsto \big( y, \, \mu y (1 - x) \big) , $$
yani kalabalıklık teriminin bir önceki nesilden alındığı lojistik dönüşüm. $\mu > 1$ için $p = 1 - 1/\mu$ olmak üzere $(p, p)$ sabit noktası vardır ve oradaki Jacobi matrisi şudur:
$$ \begin{pmatrix} 0 & 1 \\ -\mu p & \mu(1 - p) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 1 - \mu & 1 \end{pmatrix} . $$
Karakteristik polinomu $\lambda^2 - \lambda + (\mu - 1)$ biçimindedir. $\mu > \frac54$ için çarpanlar karmaşıktır ve $|\lambda|^2 = \det = \mu - 1$ olur. Dolayısıyla birim çemberi $\mu = 2$'de geçerler; burada $\rho(\mu) = \sqrt{\mu - 1}$, $\rho'(2) = \frac12$ ve $\lambda^2 - \lambda + 1 = 0$ eşitliği $\lambda_0 = e^{\pm i\pi/3}$ verir. $\lambda_0^6 = 1$ olsa da $k \le 4$ için $\lambda_0^k \ne 1$ olduğundan @eq:bif-strong-resonance koşulu sağlanır. Sayısal olarak, $\mu$ değeri $2$'nin biraz üstündeyken $(p, p)$ yakınındaki yörüngeler değişmez bir eğriye yaklaşır; yani $d(0) < 0$'dır ve çatallanma süperkritiktir (@fig:bif-neimark-sacker). Yörüngeler $(p, p)$ çevresinde saat yönünde döner. Saat yönünde ölçülen adım başına dönüş oranı, $\mu = 2$'de $\theta_0/2\pi = \frac16$ yakınındadır; $\mu = 2.02$'de $0.1648$, $\mu = 2.05$'te $0.1618$ ve $\mu = 2.1$'de $0.1561$'dir. @def:rotn-rotation-number içindeki saat yönünün tersi kuralında dönme sayısı, $1$ eksi bu orandır. $2.18 \le \mu \le 2.2$ aralığında oran $\frac17$'de kilitlenir ve orada yörüngeler eğri üzerindeki periyodu $7$ olan çeken bir çevrime yaklaşır.
:::

::: figure fig:bif-neimark-sacker {fig=n10-bif-neimark-sacker panels=3 width=1.0}
$(x, y) \mapsto (y, \mu y(1 - x))$ gecikmeli lojistik dönüşümü. (a) $\mu = 1.95$ için $(p, p)$ sabit noktasının (artı işareti) yakınındaki bir noktanın yörüngesi onun çevresinde döner ve ona yaklaşır. (b) $\mu = 2.1$ için $(p, p)$ yakınındaki bir noktanın ve daha uzaktaki bir noktanın (gri) yörüngeleri değişmez eğriye (vurgu rengi) içeriden ve dışarıdan yaklaşır. (c) Eğri üzerindeki hareketin dönme sayısı, $\mu$'ye göre, saat yönünde adım başına dönüş olarak: $\frac16$'dan azalır ve $2.19$ çevresindeki bir $\mu$ aralığında $\frac17$'de kalır.
:::

::: check chk:bif-neimark-sacker
1. $z \mapsto (1 + \mu) e^{2\pi i/5} z$ doğrusal dönüşümü için $\mu$, $0$'ı geçerken ne olur? Değişmez bir kapalı eğri var mıdır?
2. Bir ailenin çarpanları birim çemberi $\pm i$'de geçiyor. @thm:bif-neimark-sacker içindeki hangi koşul sağlanmaz?
3. Gecikmeli lojistik dönüşümde $(p, p)$'deki çarpanlar hangi $\mu$ değerinde karmaşık olur ve $\mu = 2.1$'de modülleri kaçtır?
:::
