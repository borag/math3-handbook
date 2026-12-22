---
title: Alıştırmalar
source: content/T4-elliptic-curves/10-complex-multiplication/exercises.md
source_hash: "477914fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cmul-forms-twenty {level=1}
@def:cmul-reduced tanımını kullanarak diskriminantı $-20$ olan indirgenmiş formları listeleyin ve $h(-20)$ değerini bulun. $\tau_f$ köklerini $F$ temel bölgesinde çizin.
:::

::: exercise exr:cmul-sqrt-minus-three {level=1}
$\mathcal{O} = \mathbb{Z}[\sqrt{-3}]$ olsun. (a) Diskriminantını ve $\mathbb{Z}[\omega]$ içindeki kondüktörünü bulun. (b) Tersinir elemanlarını bulun ve $\mathbb{Z}[\omega]$'nın altı tersinir elemanıyla karşılaştırın. (c) $\tau_f = \sqrt{-3}$ olan indirgenmiş $f$ formunu bulun ve $h(-12) = 1$ olduğunu gösterin.
:::

::: exercise exr:cmul-j-i {level=1}
$\tau = i$ noktasında $q = e^{-2\pi} \approx 0.0018674427$ olur. @eq:cmul-q-expansion eşitliğinin sonraki katsayıları $c_4 = 20\,245\,856\,256$ ve $c_5 = 333\,202\,640\,600$'dür. $1/q, 744, c_1q, \dots, c_5q^5$ terimlerinin yedisini tek tek ekleyin ve kısmi toplamları $j(i) = 1728$ ile karşılaştırın.
:::

::: exercise exr:cmul-primary {level=1}
$p = 5$ ve $p = 17$ için $p = A^2 + B^2$ olan bütün $(A, B)$ çiftlerini listeleyin. $B$'nin çift sayı ve $A + B \equiv 1 \pmod 4$ olduğu çiftleri seçin. @thm:cmul-gaussian-count içindeki $a_p = 2A$ değerini, $y^2 = x^3 - x$ eğrisinin $\mathbb{F}_p$ üzerindeki noktalarının Legendre sembolleriyle yapılan sayımıyla kontrol edin.
:::

::: exercise exr:cmul-lean-i-four {level=1 lean=true}
$y^2 = x^3 - x$ eğrisinin $[i]$ otomorfizması simit üzerinde $z \mapsto iz$ olarak etki eder. `Complex.I_sq` ve `norm_num` kullanarak Lean'de `Complex.I ^ 4 = 1` ve `Complex.I ^ 2 ≠ 1` olduğunu ispatlayın. Buradan $[i]$ otomorfizmasının, $E$'nin otomorfizma grubundaki mertebesinin 4 olduğu sonucunu çıkarın.
:::

::: exercise exr:cmul-h-twenty-three {level=2}
(a) Diskriminantı $-23$ olan indirgenmiş formların $[1, 1, 6]$, $[2, 1, 3]$ ve $[2, -1, 3]$ olduğunu, dolayısıyla $h(-23) = 3$ olduğunu gösterin. (b) $[2, 1, 3]$ ve $[2, -1, 3]$ formlarının köklerinin $j$ değerlerinin karmaşık eşlenik olduğunu ve $[1, 1, 6]$ formunun kökünün $j$ değerinin gerçek olduğunu gösterin. (c) $H_{-23}$ polinomunun kökleri yaklaşık olarak $-3\,493\,225.69997$ ve $737.84998 \pm 1764.0189i$'dir. Bunların toplamının, $x^2$ katsayısının işareti değiştirilmiş hâli olan $-3\,491\,750$ sayısına yakın olduğunu kontrol edin.
:::

::: exercise exr:cmul-omega {level=2}
$E$, $\mathbb{C}$ üzerinde $y^2 = x^3 + 1$ eğrisi olsun ve $\operatorname{End}(E) = \mathbb{Z}[[\omega]]$ olsun. (a) $[\omega]$'nın dualinin $[\omega]^2 = -1 - [\omega]$ olduğunu gösterin. (b) (a) şıkkını kullanarak @eq:cmul-omega-degree için ikinci bir ispat verin. (c) Derecesi 3 olan altı endomorfizmayı bulun ve hepsinin çekirdeğinin $\{O, (0, 1), (0, -1)\}$ olduğunu gösterin.
:::

::: exercise exr:cmul-a-thirteen {level=2}
$13 = 3^2 + 2^2$ eşitliğini kullanarak $E : y^2 = x^3 - x$ için $a_{13}$ ve $\#E(\mathbb{F}_{13})$ değerlerini tahmin edin. Noktaları Legendre sembolleriyle sayın ve listeleyin. Her $P$ noktası için $2P \in \{O, (0, 0)\}$ olduğunu kontrol edin.
:::

::: exercise exr:cmul-lattice-x3-plus-1 {level=2}
$\Lambda$, $y^2 = x^3 + 1$ eğrisinin @thm:ctor-j-agree ile verilen kafesi olsun. (a) $g_2(\Lambda) = 0$ ve $g_3(\Lambda) = -4$ olduğunu gösterin. (b) $\omega\Lambda$ kafesinin aynı $g_2$ ve $g_3$ değerlerine sahip olduğunu gösterin ve $\omega\Lambda = \Lambda$ sonucunu çıkarın. (c) $c \in \Lambda$, mutlak değeri en küçük olan sıfırdan farklı bir eleman olsun. Her karmaşık sayının $\mathbb{Z}[\omega]$'nın bir noktasına uzaklığının en çok $1/\sqrt{3}$ olduğunu kullanarak $\Lambda = c(\mathbb{Z} + \mathbb{Z}\omega)$ olduğunu gösterin.
:::

::: exercise exr:cmul-seven-isogeny {level=2}
@prop:cmul-j-values ispatındaki gibi $x_0 = (-7 + \sqrt{-7})/2$, $A = 3x_0$ ve $B = 3x_0^2 - 35$ olsun. (a) $x_0^2 + 7x_0 + 14 = 0$ olduğunu gösterin ve $A$ ile $B$'yi $u + v\sqrt{-7}$ biçiminde bulun. (b) @prop:isog-two-isogeny içindeki görüntü eğrisinin $A' = -2A$ ve $B' = A^2 - 4B$ değerlerini bulun. (c) Görüntü eğrisinin $j = -3375$ değerine sahip olduğunu gösterin.
:::

::: exercise exr:cmul-compute {level=2 compute=true}
(a) `J` fonksiyonunu 200 bit ile $[1, 1, 41]$ formu üzerinde çalıştırın ve sonucu $-640\,320^3$ ile karşılaştırın. Sanal kısım ne kadar büyüktür? (b) `Hilbert` fonksiyonunu $-100 \le D \le -3$ olan her diskriminant için 200 bit ile çalıştırın. Hangi $D$'nin derecesi en büyüktür, hangisinin katsayısı en büyüktür? (c) O $D$ için `Hilbert` fonksiyonunun başarılı olduğu, $32k$ bit biçimindeki en küçük duyarlığı bulun.
:::

::: exercise exr:cmul-reduced-unique-proof {level=3}
@thm:cmul-reduced-unique içindeki tekliği, @prop:ell-fundamental-domain önermesinin ikinci iddiasını kullanmadan ispatlayın. (a) İndirgenmiş bir $f = [a, b, c]$ formu için $f(x, y) \ge (a - |b| + c)\min(x^2, y^2)$ olduğunu gösterin. (b) $a$'nın, $f$'nin aralarında asal tam sayı çiftlerinde aldığı en küçük değer olduğu sonucunu çıkarın. (c) $f' = f \circ g$ indirgenmiş olsun ve $g \in \mathrm{SL}_2(\mathbb{Z})$ olsun. Önce $a < c$ iken, sonra $a = c$ iken $f' = f$ olduğunu gösterin.
:::

::: exercise exr:cmul-orders-proof {level=3}
@thm:cmul-orders teoreminin 1. maddesini ispatlayın. $x, y \in \mathbb{Q}$ olmak üzere $\alpha = x + y\sqrt{-d}$ yazın ve tam sayı olan iz ile normun $2x$ ve $2y$'yi tam sayı yapmaya zorladığını gösterin. Sonra durumları $-d \bmod 4$ değerine göre ayırın.
:::

::: exercise exr:cmul-gaussian-factor {level=3}
@thm:cmul-gaussian-count içinde $\varphi \equiv 1$ denkliğinin $2 + 2[i]$ modülünde geçerli olduğuna ilişkin ikinci bir ispat verin. (a) $\ker(1 + [i]) = \{O, (0, 0)\}$ olduğunu gösterin. (b) $\ker(2 + 2[i])$ çekirdeğinin ispattaki 8 noktalı $H$ alt grubu olduğunu ve $2 + 2[i]$ dönüşümünün ayrılabilir olduğunu gösterin. (c) @lem:isog-factor lemmasını $1 - \varphi$ üzerine uygulayın ve $A$ ile $B$ üzerindeki denklikleri çıkarın.
:::

::: exercise exr:cmul-real-boundary {level=3}
(a) $k = 2, 3$ için $g_k(\bar{\Lambda}) = \overline{g_k(\Lambda)}$ olduğunu gösterin ve $j(-\bar\tau) = \overline{j(\tau)}$ sonucunu çıkarın. (b) $j$'nin sanal eksen üzerinde ve $F$'nin bütün sınırı üzerinde gerçek olduğunu gösterin. Yay üzerinde $-\bar\tau = -1/\tau$ eşitliğini kullanın. (c) Tersine, $j(\tau)$ gerçek olan bir $\tau \in F$ alın. @thm:ell-uniformization teoremini ve @prop:ell-fundamental-domain önermesinin ikinci iddiasını kullanarak $\tau$'nun $F$'nin sınırı üzerinde ya da sanal eksen üzerinde olduğunu gösterin.
:::

::: exercise exr:cmul-eisenstein-proof {level=3}
@prop:cmul-eisenstein-count önermesindeki denklikler için ikinci bir ispat verin. (a) İspatta bulunan 12 noktanın $\ker 2(1 - [\omega])$ çekirdeğini oluşturduğunu ve $2(1 - [\omega])$ dönüşümünün ayrılabilir olduğunu gösterin. (b) @lem:isog-factor lemmasını $1 - \varphi$ üzerine uygulayın ve $\varphi \equiv 1$ denkliğinin $2(1 - [\omega])$ modülünde geçerli olduğunu çıkarın. (c) Bunu, $a$ tek sayı, $b$ çift sayı ve $a + b \equiv 1 \pmod 3$ biçimine çevirin.
:::

::: exercise exr:cmul-gauss1801 {level=4 source=gauss1801}
Gauss formları $ax^2 + 2bxy + cy^2$ biçiminde yazdı, determinantını $b^2 - ac$ aldı ve onları [@gauss1801] eserinin V. kısmında inceledi. (a) $\gcd(a, 2b, c) = 1$ olan, determinantı $-n$ olan formlarının, bizim orta katsayısı çift sayı olan, diskriminantı $-4n$ olan ilkel formlarımız olduğunu gösterin. (b) Diskriminantı $-4n$ olan her formun orta katsayısının çift sayı olduğunu, dolayısıyla Gauss'un determinant $-n$ için sınıf sayısının $h(-4n)$ olduğunu gösterin. (c) Gauss, her sınıf sayısının yalnızca sonlu sayıda determinant için ortaya çıktığını sanı olarak ileri sürdü. @eq:cmul-class-one-list listesinden $h(-4n) = 1$ olan $n \le 100$ değerlerini bulun.
:::

::: exercise exr:cmul-heegner1952 {level=4 source=heegner1952}
$p \equiv 3 \pmod 4$ ve $p \ge 7$ olan bir asal sayı $p$ olsun ve $k = (p + 1)/4$ olsun. (a) $h(-p) = 1$ olduğunu varsayın. $0 \le x \le k - 2$ için $x^2 + x + k$ değerinin asal olduğunu gösterin. $\ell$, bileşik bir değerin asal çarpanı ise $[\ell, 2x + 1, (x^2 + x + k)/\ell]$ formunu düşünün. (b) Tersine, $h(-p) > 1$ ise $0 \le x \le k - 2$ aralığında bileşik bir değer bulunduğunu gösterin. (c) Heegner, @thm:cmul-class-one teoremini 1952'de ispatladı ve Stark 1967'de bağımsız bir ispat buldu [@stark1967]. Teoremi kullanarak böyle bütün $p$ değerlerini bulun ve $0 \le x \le 39$ için $x^2 + x + 41$ değerinin asal olduğunu kontrol edin.
:::

## Konuşalım

1. $\alpha \notin \mathbb{Z}$ çarpanı olan bir kafesin neden ikinci dereceden bir denklemi sağlayan bir $\tau$ değeri vardır? @fig:cmul-opening ile açıklayın.
2. $j(\tau_f)$ değerleri analitik bir seriyle bulunur, ama yine de cebirsel tam sayılardır. Kısım 10.5'in hangi adımları analiz, hangileri cebir kullanır?
3. Öğretin: @fig:cmul-gaussian ile her $p \equiv 1 \pmod 4$ için $y^2 = x^3 - x$ eğrisinin $a_p$ değerinin neden tek sayı olan bir sayının iki katı olduğunu açıklayın.
4. Proje: `Hilbert` ile $h(D) = 2$ ve $|D| \le 100$ olan bütün $D$ değerleri için $H_D$ polinomunu hesaplayın. Her birini birkaç $p$ asalı modülünde çarpanlarına ayırın ve $p$ modülündeki kökleri Atkin ve Morain'in eğrileriyle ilişkilendirin.
