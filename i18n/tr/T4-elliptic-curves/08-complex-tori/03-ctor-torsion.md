---
title: Karmaşık sayılar üzerinde burulma
source: content/T4-elliptic-curves/08-complex-tori/03-ctor-torsion.md
source_hash: "e67d8769"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simit üzerinde mertebesi $n$'yi bölen bir nokta, $nz \in \Lambda$ olan bir $z$'dir. Bu, $\mathbb{C}$ üzerinde $E[n]$'yi, bölme polinomlarının köklerini ve bir Galois etkisini verir.

## E[n] grubu

::: theorem thm:ctor-torsion (Karmaşık sayılar üzerinde burulma)
$E$, $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ kafesine sahip $\mathbb{C}$ üzerinde bir eliptik eğri olsun ve $n \geq 1$ olsun. O zaman $\psi$, $\tfrac1n\Lambda/\Lambda$ kümesini $E[n]$ üzerine götürür ve
$$ E[n] \cong \mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z} , $$
olur; taban $P_1 = \psi(\omega_1/n)$, $P_2 = \psi(\omega_2/n)$ noktalarıdır.
:::

::: proof
$\psi$ bir grup izomorfizması olduğundan, $\psi(z) \in E[n]$ olması ancak ve ancak $z \in \tfrac1n\Lambda$ ise gerçekleşir. $(a\omega_1 + b\omega_2)/n$ noktası ancak ve ancak $n \mid a$ ve $n \mid b$ ise $\Lambda$ içinde yer alır. Böylece $(a, b) \mapsto aP_1 + bP_2$, $(\mathbb{Z}/n\mathbb{Z})^2$ kümesinden $E[n]$ üzerine bir izomorfizmadır.
:::

@thm:ctor-j-agree gereğince bu, $\mathbb{C}$ üzerindeki her eğri için geçerlidir (@fig:ctor-torsion).

::: figure fig:ctor-torsion {fig=t4-ctor-torsion width=0.9}
$y^2 + y = x^3 - x$ eğrisinin periyot dikdörtgeninde yer alan, $0 \leq a, b \leq 2$ için dokuz nokta $(a\omega_1 + b\omega_2)/3$. Dolu üç nokta $0$, $\omega_1/3$ ve $2\omega_1/3$, $E[3]$'ün gerçek noktalarını verir: $O$ ve dal üzerindeki iki nokta. Boş altı nokta, koordinatları karmaşık olan noktaları verir.
:::

## Mertebesi 2 olan noktalar

::: proposition prop:ctor-half-periods (Mertebesi 2 olan noktalar yarım periyotlardır)
$E$, $\mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ kafesine sahip $\mathbb{C}$ üzerinde bir eliptik eğri olsun. Şunları alın:
$$ e_1 = \wp\big(\tfrac{\omega_1}{2}\big) , \qquad e_2 = \wp\big(\tfrac{\omega_1 + \omega_2}{2}\big) , \qquad e_3 = \wp\big(\tfrac{\omega_2}{2}\big) . $$
Mertebesi 2 olan noktalar, üç yarım periyodun $\psi$ altındaki görüntüleridir. $e_i$ değerleri $4X^3 - g_2X - g_3$ polinomunun farklı kökleridir ve noktalar için $x = e_i - b_2/12$ ve $2y + a_1x + a_3 = 0$ olur.
:::

::: proof
@thm:ctor-torsion gereğince $E[2]$, $\tfrac12\Lambda/\Lambda$ kümesinin $\psi$ altındaki görüntüsüdür. Yarım periyotlarda $\wp' = 0$ olur ve $\wp$ değerleri @eq:ell-roots gereğince köklerdir. @eq:ctor-to-lattice içinde $X = \wp(z)$ ve $Y = \wp'(z) = 0$ olur.
:::

Bunlar N5'in adlarıdır. Dikdörtgen bir kafes için $e_1 > e_2 > e_3$ olur; bu, Bölüm 2'deki sıranın tersidir. $y^2 + y = x^3 - x$ için @eq:ctor-37a ile $X = x$ ve $4X^3 - 4X + 1$ kübiği elde edilir. Kökleri şunlardır:
$$ e_1 \approx 0.837565 , \qquad e_2 \approx 0.269594 , \qquad e_3 \approx -1.107160 . $$
Mertebesi 2 olan noktalar $(e_i, -\tfrac12)$ noktalarıdır (@fig:ctor-half-periods). Kübik, $\pm 1, \pm\tfrac12, \pm\tfrac14$ noktalarında sırasıyla $1, 1, -\tfrac12, \tfrac52, \tfrac1{16}, \tfrac{31}{16}$ değerlerini alır, bu yüzden rasyonel kökü yoktur ve $E(\mathbb{Q})[2] = \{O\}$ olur.

::: figure fig:ctor-half-periods {fig=t4-ctor-half-periods width=0.95}
Solda: $y^2 + y = x^3 - x$ eğrisinin periyot dikdörtgeni ve yarım periyotlar $\omega_1/2$, $(\omega_1 + \omega_2)/2$, $\omega_2/2$; bunlar, $\wp$ fonksiyonunun orada aldığı $e_1$, $e_2$, $e_3$ değerleriyle etiketlenmiştir. Sağda: $4X^3 - 4X + 1$ grafiği ve kökleri $e_3 < e_2 < e_1$, eşleşen renklerle.
:::

## Simit üzerinde bölme polinomları

$E$, $\mathbb{C}$ üzerinde $y^2 = x^3 + ax + b$ olsun; böylece $X = x$, $Y = 2y$, $g_2 = -4a$ ve $g_3 = -4b$ olur. $\wp - \wp(w)$ fonksiyonunun mertebesi 2'dir, dolayısıyla @thm:ell-zeros-poles gereğince sıfırları yalnızca $\pm w$ noktalarıdır. Bu yüzden $\wp(z) = \wp(w)$ olması ancak ve ancak $z \equiv \pm w$ ise gerçekleşir.

::: proposition prop:ctor-division-product (Çarpım olarak bölme polinomları)
$E$, $\mathbb{C}$ üzerinde $y^2 = x^3 + ax + b$ olsun ve $n \geq 2$ olsun. $S_n$, $\tfrac1n\Lambda/\Lambda$ kümesinin $\tfrac12\Lambda/\Lambda$ dışında kalan sınıflarının, işaret farkıyla seçilmiş temsilcilerinden oluşan bir küme olsun. Tek sayı olan $n$ için $\#S_n = (n^2 - 1)/2$ ve $\psi_n = n\prod_{z \in S_n}(x - \wp(z))$ olur. Çift sayı olan $n$ için $\#S_n = (n^2 - 4)/2$ ve $\psi_n = y\,g_n$ olur; burada $g_n = n\prod_{z \in S_n}(x - \wp(z))$. Çarpanlar farklıdır.
:::

::: proof
$z \equiv -z$ olan bir sınıf $\tfrac12\Lambda$ içinde yer alır. Tek sayı olan $n$ için böyle bir sınıf yalnızca $0$'dır, çift sayı olan $n$ için dört tanedir. Dolayısıyla diğer sınıflar $(n^2 - 1)/2$ ya da $(n^2 - 4)/2$ tane $\{z, -z\}$ çifti oluşturur ve $z \in S_n$ için $\wp(z)$ değerleri farklıdır. $z \in S_n$ için $P = \psi(z) \neq O$ noktası, @prop:tors-division-recursion önermesinin 2. maddesi gereğince $\psi_n(P) = 0$ sağlar; Bölüm 3 bunu yalnızca $n \leq 3$ için ispatlar, daha büyük $n$ için ise kaynak gösterir. Çift sayı olan $n$ için @prop:ell-distinct-roots gereğince $y(P) = \tfrac12\wp'(z) \neq 0$ olur, dolayısıyla $g_n(\wp(z)) = 0$ olur. @prop:tors-division-recursion önermesinin 1. maddesi gereğince $\psi_n$ ya da $g_n$ polinomunun derecesi $\#S_n$ ve baş katsayısı $n$'dir; bu da çarpımı zorunlu kılar.
:::

$y^2 = x^3 - x$ eğrisini alın; Bölüm 3'ten $\psi_3 = 3x^4 - 6x^2 - 1$ olur. Kafesi $\varpi(\mathbb{Z} + \mathbb{Z}i)$ biçimindedir ve $\varpi = \pi/M(\sqrt2, 1) \approx 2.622058$ olur (@sec:ell-integrals). $S_3 = \{\varpi/3, i\varpi/3, \varpi(1 + i)/3, \varpi(1 - i)/3\}$ alın. @eq:ell-scaling gereğince $\wp(iz) = -\wp(z)$ olur ve şu değerler elde edilir:
$$ \wp(\varpi/3) = \sqrt{1 + 2/\sqrt3} \approx 1.467890 , \qquad \wp(\varpi(1 \pm i)/3) = \mp i\sqrt{2/\sqrt3 - 1} \approx \mp 0.393320\,i , $$
çünkü $x^2 = 1 \pm 2/\sqrt3$ değerleri $3x^4 - 6x^2 - 1 = 0$ denklemini çözer. Gerçek kök $-\wp(\varpi/3)$ için $x^3 - x < 0$ olur, bu yüzden Bölüm 3'teki mertebesi 3 olan iki gerçek noktayı yalnızca $\wp(\varpi/3)$ verir.

## Galois etkisi

$K \subseteq \mathbb{C}$ üzerinde bir $E$ için $K(E[n])$, $E[n]$ noktalarının koordinatlarıyla $K$ üzerinde üretilen cisim olsun.

::: proposition prop:ctor-galois-torsion (Burulma üzerinde Galois etkisi)
$E$, $K \subseteq \mathbb{C}$ cismi üzerinde bir eliptik eğri olsun ve $n \geq 2$ olsun. O zaman $K(E[n])/K$ sonlu ve Galois'dır. Galois grubundaki her $\sigma$, $E[n]$ üzerinde $\sigma(x, y) = (\sigma(x), \sigma(y))$ ile bir grup otomorfizması olarak etki eder. $P_1, P_2$ tabanıyla
$$ \rho_n(\sigma) = \begin{pmatrix} a & b \\ c & d \end{pmatrix} , \qquad \sigma(P_1) = aP_1 + cP_2 , \quad \sigma(P_2) = bP_1 + dP_2 , $$
matrisi, birebir bir $\rho_n \colon \operatorname{Gal}(K(E[n])/K) \to \mathrm{GL}_2(\mathbb{Z}/n\mathbb{Z})$ homomorfizması tanımlar.
:::

::: proof
$y^2 = f(x)$ kısa biçimine geçiş $K$ üzerinde doğrusaldır, bu yüzden bunu kullanabiliriz. Tek sayı olan $n$ için $F = \psi_n$, çift sayı olan $n$ için $F = fg_n$ olsun. @prop:ctor-division-product gereğince kökleri $E[n] \setminus \{O\}$ noktalarının $x$-koordinatlarıdır. $n \geq 4$ için bu, @prop:tors-division-recursion önermesinin kaynak gösterilen kısmına dayanır. $G(T) = F(T)\prod_{F(x_0) = 0}(T^2 - f(x_0))$ olsun. Çarpım, $F$'nin köklerinde simetriktir, dolayısıyla @cor:splf-symmetric-roots gereğince $G \in K[T]$ olur. Kökleri $E[n]$ noktalarının koordinatlarıdır, bu yüzden $K(E[n])$, $K$ üzerinde bir parçalanma cismidir; $K$'nin karakteristiği 0 olduğundan @thm:ftgt-galois-equiv gereğince Galois'dır.

Her $\sigma$, $a$ ve $b$'yi sabit bırakır ve @prop:glaw-formulas formüllerinin katsayıları $K$ içindedir. Dolayısıyla $\sigma(P + Q) = \sigma(P) + \sigma(Q)$ olur ve $\sigma$, $E[n]$'yi kendi içine, tersi $\sigma^{-1}$ olacak biçimde götürür. O zaman $\rho_n(\sigma\tau) = \rho_n(\sigma)\rho_n(\tau)$ olur. $\rho_n(\sigma) = 1$ ise $\sigma$, $K(E[n])$'nin üreteçlerini sabit bırakır, dolayısıyla $\sigma = 1$ olur.
:::

Böylece $[K(E[n]) : K]$, $\#\mathrm{GL}_2(\mathbb{Z}/n\mathbb{Z})$'yi böler; asal $n = p$ için bu sayı $(p^2 - 1)(p^2 - p)$'dir. $n = 2$ için bu $6$'dır ve $\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z}) \cong S_3$, mertebesi 2 olan üç noktayı permüte eder. $\mathbb{Q}$ üzerindeki üç eğri, olası durumların aralığını gösterir.

- $y^2 = x^3 - x$ için $0, \pm1$ kökleri rasyoneldir ve $\rho_2$ aşikârdır.
- $y^2 = x^3 - 2$ için $\mathbb{Q}(E[2]) = \mathbb{Q}(\sqrt[3]2, e^{2\pi i/3})$ cisminin derecesi 6'dır (@prop:ftgt-s3), dolayısıyla $\rho_2$ örtendir.
- $y^2 + y = x^3 - x$ için $\mathbb{Q}(E[2])$, indirgenemez olan $4x^3 - 4x + 1$ polinomunun parçalanma cismidir. $x^3 - x + \tfrac14$ polinomunun diskriminantı $-4(-1)^3 - 27 \cdot \tfrac1{16} = \tfrac{37}{16}$'dır ve bir kare değildir. @thm:cgal-cubic gereğince grup $S_3$'tür ve $\rho_2$ örtendir.

::: check chk:ctor-torsion
1. $\mathbb{C}$ üzerinde bir eliptik eğrinin mertebesi tam olarak 5 olan kaç noktası vardır?
2. $\mathbb{Q}$ üzerinde bir eğrinin mertebesi 2 olan bir rasyonel noktası var. $\rho_2$'nin görüntüsü neden $\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z})$'nin tamamı olamaz?
3. $y^2 + y = x^3 - x$ için $\mathbb{Q}(E[2])$ cismi $\mathbb{R}$ içinde yer alır. Bu cisme kısıtlanan karmaşık eşlenik almanın $\rho_2$ altındaki görüntüsü nedir?
:::
