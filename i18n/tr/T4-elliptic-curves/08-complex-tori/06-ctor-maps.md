---
title: Simitler arasındaki dönüşümler
source: content/T4-elliptic-curves/08-complex-tori/06-ctor-maps.md
source_hash: "bdb5a661"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $f : \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$ dönüşümü, her $z$ için $f(z + \Lambda) = F(z) + \Lambda'$ olacak biçimde bir $F$ tam fonksiyonu tarafından üretiliyorsa ona *holomorf* diyoruz. Yerel holomorf dönüşümler böyle bir $F$'ye yükseltilir, ama biz bunu tanım olarak alıyoruz.

::: theorem thm:ctor-maps (Simitlerin dönüşümleri)
$f : \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$ dönüşümü holomorf olsun ve $f(0) = 0$ sağlasın. O zaman $\alpha\Lambda \subseteq \Lambda'$ olacak ve $\Lambda'$ modülünde $f(z) = \alpha z$ olacak biçimde tek bir $\alpha \in \mathbb{C}$ vardır. Tersine, böyle her $\alpha$ bir holomorf dönüşüm verir. $\alpha \neq 0$ ise $f$ örten bir homomorfizmadır ve $\alpha^{-1}\Lambda'/\Lambda$ çekirdeğinin mertebesi $[\Lambda' : \alpha\Lambda]$'dır.
:::

::: proof
$F$, $f$'yi üretsin. $\omega \in \Lambda$ için $z \mapsto F(z + \omega) - F(z)$ fonksiyonu sürekli ve değerleri ayrık $\Lambda'$ kümesinde olduğundan sabittir. Dolayısıyla $F'(z + \omega) = F'(z)$ olur. Yani $F'$, $\Lambda$ için kutupsuz bir eliptik fonksiyondur ve @thm:ell-liouville-constant gereğince sabittir. Böylece $F(z) = \alpha z + \beta$ olur ve $f(0) = 0$ koşulu $\beta \in \Lambda'$ verir. Bu durumda her $\omega \in \Lambda$ için $\alpha\omega = F(\omega) - F(0) \in \Lambda'$ olur. $\alpha$ ve $\alpha'$ aynı $f$'yi veriyorsa her $z$ için $(\alpha - \alpha')z \in \Lambda'$ olur, dolayısıyla $\alpha = \alpha'$ olur. Karşıt yön açıktır.

$\alpha \neq 0$ ise $f$ toplamsal ve örtendir, çekirdeği de $\alpha^{-1}\Lambda'/\Lambda$'dır. $\alpha$ ile çarpma, çekirdeği $\Lambda'/\alpha\Lambda$ üzerine götürür. $\alpha\Lambda$'nın $\Lambda'$ içindeki rankı 2 olduğundan bu küme sonludur.
:::

Temel paralelkenarların alanları karşılaştırılırsa $[\Lambda' : \alpha\Lambda] = |\alpha|^2 A(\Lambda)/A(\Lambda')$ bulunur. Burada $A(\Lambda)$, $\Lambda$'nın bir temel paralelkenarının alanıdır. $\Phi$ aracılığıyla her $f$, $O \mapsto O$ olan bir $E_\Lambda \to E_{\Lambda'}$ dönüşümüne dönüşür. Böyle bir dönüşüm rasyonel fonksiyonlarla verilir ve Bölüm 9 bu dönüşümlere izojeni der [@silverman2009, Teorem VI.4.1]. Bu kısmı ispatlamıyoruz. $\alpha\Lambda = \Lambda'$ olduğunda dönüşüm bir izomorfizmadır ve @prop:ctor-homothetic-iso önermesine geri döneriz.

## n ile çarpma

$\alpha = n$ için teorem $[n]$ dönüşümünü verir; çekirdeği, @thm:ctor-torsion içindeki gibi, mertebesi $n^2$ olan $E[n]$'dir.

::: proposition prop:ctor-multiplication-n (n ile çarpma)
$n \geq 1$ için $\wp(nz) = R_n(\wp(z))$ olacak biçimde derecesi $n^2$ olan bir $R_n$ rasyonel fonksiyonu vardır. $y^2 = x^3 + ax + b$ kısa Weierstrass denklemi için, kafes biçiminde $X = x$ alınırsa $R_n = \phi_n/\psi_n^2$ olur.
:::

::: proof
$\wp(nz)$ fonksiyonu $\Lambda$ için eliptik bir fonksiyondur ve çift fonksiyondur. @thm:ell-rational-in-wp gereğince bu fonksiyon $R_1(\wp) + \wp'R_2(\wp)$ biçimindedir. $z$ ve $-z$ üzerinden ortalama almak tek fonksiyon olan kısmı yok eder, dolayısıyla $\wp(nz) = R_n(\wp(z))$ olur. $R_n = A/B$ yazalım. Bu kesir en sade biçimde olsun ve dereceleri $a$ ile $b$ olsun. Her $c$ için $\wp - c$ fonksiyonunun, katlılıkla sayıldığında, iki sıfırı vardır. Dolayısıyla $R_n(\wp)$ fonksiyonunun $B(\wp)$'nin sıfırlarında $2b$ kutbu vardır ve $a > b$ ise $0$'da mertebesi $2(a - b)$ olan bir kutbu vardır. Toplamda $2\max(a, b)$ kutbu vardır. Öte yandan $\wp(nz)$ fonksiyonunun, $\tfrac1n\Lambda/\Lambda$ kümesinin $n^2$ noktasının her birinde iki katlı bir kutbu vardır. Buradan $\max(a, b) = n^2$ çıkar. Kısa biçim için @prop:tors-division-recursion önermesinin 3. maddesi, $P, nP \neq O$ olan $P$'lerin yoğun kümesinde $x(nP) = \phi_n/\psi_n^2$ verir. Dolayısıyla iki rasyonel fonksiyon aynıdır. Bölüm 3 bu maddeyi $n = 2$ için ispatlar ve genel durumda kaynak gösterir.
:::

## Ek dönüşümler

$\alpha \notin \mathbb{Z}$ için $\alpha\Lambda \subseteq \Lambda$ olduğunu varsayalım. Ölçekleme böyle $\alpha$'ların kümesini değiştirmez, bu yüzden $\Lambda = \mathbb{Z} + \mathbb{Z}\tau$ alalım. $a, b, c, d$ tam sayılar olmak üzere $\alpha = a + b\tau$ ve $\alpha\tau = c + d\tau$ yazalım. O zaman şu eşitlik vardır:
$$ \alpha\begin{pmatrix}1\\ \tau\end{pmatrix} = \begin{pmatrix}a & b\\ c & d\end{pmatrix}\begin{pmatrix}1\\ \tau\end{pmatrix} , $$
yani $\alpha$, bir tam sayı matrisinin özdeğeridir ve $T^2 - (a + d)T + (ad - bc)$ polinomunun köküdür. $\alpha \notin \mathbb{Z}$ olduğundan $b \neq 0$ olur, dolayısıyla $\tau = (\alpha - a)/b$ olur. $\tau \notin \mathbb{R}$ olduğundan $\alpha \notin \mathbb{R}$ olur. Demek ki $\alpha$ bir sanal kuadratik tam sayıdır ve $\tau$, $\mathbb{Q}(\alpha)$ içinde yer alır. Dolayısıyla çoğu kafes için böyle $\alpha$'lar yalnızca tam sayılardır.

İki kafeste bu tür ek dönüşümler vardır.

1. $y^2 = x^3 - x$ eğrisinin $\Lambda = \varpi(\mathbb{Z} + \mathbb{Z}i)$ kare kafesi için $i\Lambda = \Lambda$ olur. @eq:ell-scaling eşitliğinden $\wp(iz) = -\wp(z)$ ve $\wp'(iz) = i\wp'(z)$ bulunur. $X = x$ ve $Y = 2y$ ile bu, eğrinin $(x, y) \mapsto (-x, iy)$ otomorfizmasıdır.
2. $\rho = e^{2\pi i/3}$ olmak üzere $\mathbb{Z} + \mathbb{Z}\rho$ altıgen kafesi için $\rho\Lambda = \Lambda$ olur. Bu kafesin eğrisinde $g_2 = 0$ olduğundan eğri bir $y^2 = x^3 + b$ biçimindedir ve $\wp(\rho z) = \rho\wp(z)$, $\wp'(\rho z) = \wp'(z)$ eşitlikleri $(x, y) \mapsto (\rho x, y)$ verir.

Bu dönüşümlerin izomorfizma olması gerekmez. Kare kafeste $\alpha = 1 + i$ için çekirdek $(1 + i)^{-1}\Lambda/\Lambda$'nın mertebesi $|1 + i|^2 = 2$'dir. Sıfırdan farklı elemanı $\varpi(1 + i)/2$ olduğundan çekirdek $\{O, (0, 0)\}$ kümesidir. İki kafes arasında, $\Lambda = (1 - i)u\Lambda \subseteq u\Lambda$ olduğundan, $\alpha = 1$ dönüşümü $\mathbb{C}/\Lambda$'yı, @fig:ctor-homothety içindeki $u = (1 + i)/2$ için $\mathbb{C}/u\Lambda$ üzerine götürür. Bu, $y^2 = x^3 - x$ eğrisinden $y^2 = x^3 + 4x$ eğrisi üzerine derecesi 2 olan bir dönüşümdür ve çekirdeği yine $\{O, (0, 0)\}$ kümesidir. Kafesinde ek dönüşümler bulunan eğrilerin karmaşık çarpımı vardır; bu, Bölüm 10'un konusudur.

::: check chk:ctor-maps
1. $\Lambda = \mathbb{Z} + \mathbb{Z}i$ için hangi $\alpha$ değerleri izomorfizma olan $\mathbb{C}/\Lambda \to \mathbb{C}/\Lambda$ holomorf dönüşümlerini verir?
2. $R_2$'nin derecesi nedir ve $y^2 = x^3 + ax + b$ için $R_2$ nedir?
3. $\Lambda = \mathbb{Z} + \mathbb{Z}\sqrt2\,i$ olduğunda hangi $\alpha$ için $\alpha\Lambda \subseteq \Lambda$ olur?
:::
