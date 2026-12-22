---
title: Çözümler
source: content/A5-galois-theory/07-cyclotomic/solutions.md
source_hash: "3213b43e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cycl-roots
1. $\mathbb{C}$ içindeki ilkel sekizinci dereceden kökler $k = 1, 3, 5, 7$ için $e^{2\pi ik/8}$ sayılarıdır, yani $(\pm 1 \pm i)/\sqrt 2$. $\mathbb{F}_{13}$ içinde $5^2 = 25 = -1$ olduğundan 5'in mertebesi 4'tür. İlkel dördüncü dereceden kökler 5 ve $5^3 = 8$'dir.
2. $\mathbb{F}_{17}^\times$ grubu 16 mertebeli devirli bir gruptur, bu yüzden $a^n = 1$ olan $\gcd(n, 16)$ elemanı vardır. Bu, $n = 8$ için 8 kök, $n = 12$ için 4 kök verir. $n = 17$ için $x^{17} - 1 = (x - 1)^{17}$ olduğundan tek kök 1'dir.
3. $\zeta_{10}^2$ ilkel beşinci dereceden bir köktür, bu yüzden $\mathbb{Q}(\zeta_5) \subseteq \mathbb{Q}(\zeta_{10})$. Tersine, $-\zeta_5$ elemanının mertebesi $\operatorname{lcm}(2, 5) = 10$'dur, yani $\mathbb{Q}(\zeta_5)$ içinde ilkel bir onuncu dereceden köktür. Her ilkel onuncu dereceden kök onun bir kuvvetidir.
:::

::: answer chk:cycl-polynomials
1. 15'in bölenleri 1, 3, 5, 15'tir, dolayısıyla
$$ \Phi_{15} = \frac{(x^{15} - 1)(x - 1)}{(x^3 - 1)(x^5 - 1)} = x^8 - x^7 + x^5 - x^4 + x^3 - x + 1 . $$
2. $\Phi_2(1) = 2$, $\Phi_3(1) = 3$, $\Phi_4(1) = 1^2 + 1 = 2$ ve $\Phi_6(1) = 1 - 1 + 1 = 1$.
3. $\mathbb{Z}[x]$ içinde $g$'ye kalanlı bölme, her adımda $g$'nin baş katsayısına bölmeyi gerektirir. Monik bir $g$ için bu 1'e bölmedir ve $\mathbb{Z}$'nin dışına çıkmaz. $g = 2x - 1$ için $x$'in $g$'ye bölümü $1/2$'dir.
:::

::: answer chk:cycl-irreducible
1. @thm:cycl-irreducible gereğince dereceler $\varphi(12) = 4$ ve $\varphi(20) = 8$'dir.
2. $f$ monik ve indirgenemezdir ve $\zeta^p$ onun bir köküdür. $\zeta^p$'nin minimal polinomu $f$'yi böler, bu yüzden $f$'ye eşittir.
3. İki kez. Birincisi, $\zeta^p$ ancak $p \nmid n$ olduğunda ilkel bir $n$. dereceden köktür. İkincisi, $nx^{n-1}$ türevi $\mathbb{F}_p[x]$ içinde ancak $p \nmid n$ olduğunda sıfırdan farklıdır.
:::

::: answer chk:cycl-galois
1. Karmaşık eşlenik alma $\zeta$'yı $\zeta^{-1} = \zeta^{11}$'e götürür, yani bu $\sigma_{11}$'dir. $\{1, 5, 7, 11\}$ grubu devirli değildir: $5^2 = 25$, $7^2 = 49$ ve $11^2 = 121$ sayılarının üçü de 12 modülünde $1$'dir, dolayısıyla grup $V_4$'tür.
2. $\{1, 11\}$ grubu karmaşık eşlenik alma ile üretilir, bu yüzden sabit cisim $\mathbb{Q}(\zeta_{12}) \cap \mathbb{R}$'dir ve derecesi 2'dir. Bu cisim $\zeta + \zeta^{-1} = 2\cos(\pi/6) = \sqrt 3$ sayısını içerir, yani cisim $\mathbb{Q}(\sqrt 3)$'tür.
3. @prop:cycl-compositum gereğince bu cisim $\mathbb{Q}(\zeta_6) = \mathbb{Q}(\sqrt{-3})$'tür, çünkü $\gcd(12, 18) = 6$.
:::

::: answer chk:cycl-periods
1. $(\mathbb{Z}/13\mathbb{Z})^\times$ içindeki 3 mertebeli alt grup $H = \{1, 3, 9\}$'dur, çünkü $3^3 = 27 \equiv 1$. Yan kümeleri $\{1, 3, 9\}$, $\{2, 5, 6\}$, $\{4, 10, 12\}$ ve $\{7, 8, 11\}$'dir. Dört periyot $\zeta + \zeta^3 + \zeta^9$, $\zeta^2 + \zeta^5 + \zeta^6$, $\zeta^4 + \zeta^{10} + \zeta^{12}$ ve $\zeta^7 + \zeta^8 + \zeta^{11}$'dir. @prop:cycl-periods-fixed gereğince her birinin derecesi $e = 4$'tür.
2. $\varphi(51) = 2 \cdot 16 = 32$, bu yüzden 51 kenarlı çokgen çizilebilir. $\varphi(63) = 6 \cdot 6 = 36$, bu yüzden 63 kenarlı çokgen çizilemez. $\varphi(1020) = \varphi(4)\varphi(3)\varphi(5)\varphi(17) = 2 \cdot 2 \cdot 4 \cdot 16 = 256$, bu yüzden 1020 kenarlı çokgen çizilebilir.
3. Madde 2 gereğince, iki ikinci dereceden polinomun sabit terimleri olarak $\xi_0\xi_2 = -1$ ve $\xi_1\xi_3 = -1$'dir. Dolayısıyla dördünün çarpımı $1$'dir.
:::

::: answer chk:cycl-quadratic
1. $p^* = -3, 5, -11, 13$. $\mathbb{Q}(\zeta_{11})$ cisminin kuadratik alt cismi $\mathbb{Q}(\sqrt{-11})$'dir.
2. $\sqrt{-5} = i\sqrt 5$ olduğundan, $i \in \mathbb{Q}(\zeta_4)$ ve $\sqrt 5 \in \mathbb{Q}(\zeta_5)$ için $\sqrt{-5} \in \mathbb{Q}(\zeta_{20})$ olur. $\sqrt{-5} \in \mathbb{Q}(\zeta_n)$ olduğunu varsayalım. @prop:cycl-compositum gereğince $\sqrt{-5}$, $d = \gcd(n, 20)$ için $\mathbb{Q}(\zeta_n) \cap \mathbb{Q}(\zeta_{20}) = \mathbb{Q}(\zeta_d)$ içindedir. $d \neq 20$ ise $d$, 4'ü ya da 10'u böler ve $\mathbb{Q}(\zeta_d)$ cismi $\mathbb{Q}$, $\mathbb{Q}(i)$ ya da $\mathbb{Q}(\zeta_5)$ olur. İlk ikisi $\sqrt{-5}$'i içermez. $\mathbb{Q}(\zeta_5)$'in tek kuadratik alt cismi $\mathbb{Q}(\sqrt 5)$'tir. Demek ki $d = 20$, $20 \mid n$ ve en küçük $n$ 20'dir.
3. Evet. Bu cisim $(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismidir ve grubu değişmeli olan $V_4$'tür. $\sqrt 2 \in \mathbb{Q}(\zeta_8)$ ve $\sqrt 3 = -i\sqrt{-3} \in \mathbb{Q}(\zeta_{12})$ olduğundan cisim $\mathbb{Q}(\zeta_{24})$ içindedir.
:::

::: answer chk:cycl-mod-q
1. 12 modülünde $5^2 = 25 \equiv 1$, yani $e = 2$ ve $\Phi_{12}$, 5 modülünde $4/2 = 2$ tane indirgenemez ikinci dereceden polinomun çarpımıdır. $13 \equiv 1 \pmod{12}$ olduğundan 13 modülünde dört doğrusal çarpana ayrılır.
2. @thm:cycl-mod-q gereğince $q \neq 5$ için $\Phi_5$, ancak ve ancak $q$ sayısı $(\mathbb{Z}/5\mathbb{Z})^\times$ grubunu üretiyorsa, yani $q \equiv 2$ ya da $3 \pmod 5$ ise $q$ modülünde indirgenemezdir. 5 modülünde $\Phi_5 \equiv (x - 1)^4$ olur.
3. 31 asaldır ve $31 = 6 \cdot 5 + 1$. Sonra $\Phi_5(3) = 81 + 27 + 9 + 3 + 1 = 121 = 11^2$ ve $11 = 2 \cdot 5 + 1$.
:::

## Alıştırmalar

::: solution exr:cycl-small-phi
$\Phi_6 = (x^6 - 1)/(\Phi_1\Phi_2\Phi_3) = (x^6 - 1)/((x^3 - 1)(x + 1)) = (x^3 + 1)/(x + 1) = x^2 - x + 1$. Sonra $\Phi_8 = (x^8 - 1)/(x^4 - 1) = x^4 + 1$, çünkü 4'ün bölenleri, 8'in 8 dışındaki bölenleridir. Son olarak, 12'nin 6'yı bölmeyen bölenleri 4 ve 12'dir, dolayısıyla
$$ \Phi_{12} = \frac{x^{12} - 1}{(x^6 - 1)(x^2 + 1)} = \frac{x^6 + 1}{x^2 + 1} = x^4 - x^2 + 1 . $$

$p^k$ için, $p^k$'nın kendisi dışındaki bölenleri $p^{k-1}$'in bölenleridir. Bu yüzden $y = x^{p^{k-1}}$ alınırsa
$$ \Phi_{p^k}(x) = \frac{x^{p^k} - 1}{x^{p^{k-1}} - 1} = \frac{y^p - 1}{y - 1} = \Phi_p(y) . $$
Tek sayı olan $m$ için, $\zeta$ ancak ve ancak $-\zeta$'nın mertebesi $2m$ olduğunda $m$ mertebelidir ve $\varphi(2m) = \varphi(m)$. $m > 1$ tek sayı olduğundan $\varphi(m)$ çift sayıdır ve şunu elde ederiz:
$$ \Phi_m(-x) = \prod (-x - \zeta) = \prod (x + \zeta) = \prod (x - (-\zeta)) = \Phi_{2m}(x) , $$
burada çarpımlar ilkel $m$. dereceden $\zeta$ kökleri üzerinden alınır.
:::

::: solution exr:cycl-degree-15
Derece $\varphi(15) = 8$'dir. @cor:sdp-units-crt gereğince $(\mathbb{Z}/15\mathbb{Z})^\times \cong (\mathbb{Z}/3\mathbb{Z})^\times \times (\mathbb{Z}/5\mathbb{Z})^\times \cong \mathbb{Z}/2 \times \mathbb{Z}/4$. Kuadratik alt cisimler, indeksi 2 olan alt gruplara karşılık gelir. İndeksi 2 olan bir alt grup bütün kareleri içerir ve kareler $\{0\} \times 2\mathbb{Z}/4$ kümesini oluşturur. Buna göre bölüm grubu $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir ve bunun 2 mertebeli üç alt grubu vardır. Demek ki üç tane kuadratik alt cisim vardır. Bunlar $\mathbb{Q}(\sqrt{-3}) = \mathbb{Q}(\zeta_3)$, $\mathbb{Q}(\sqrt 5) \subset \mathbb{Q}(\zeta_5)$ (@exr:cycl-sqrt5) ve $\sqrt{-3}\sqrt 5$ çarpımıyla üretilen $\mathbb{Q}(\sqrt{-15})$'tir.
:::

::: solution exr:cycl-sqrt5
$\zeta^5 = 1$ ile açın:
$$ (1 + 2\zeta + 2\zeta^4)^2 = 1 + 4\zeta + 4\zeta^4 + 4\zeta^2 + 8\zeta^5 + 4\zeta^8 = 9 + 4(\zeta + \zeta^2 + \zeta^3 + \zeta^4) = 9 - 4 = 5 . $$
Demek ki $\sqrt 5 = \pm(1 + 2\zeta + 2\zeta^4)$ sayısı $\mathbb{Q}(\zeta_5)$ içindedir. $(\mathbb{Z}/5\mathbb{Z})^\times$ grubu 4 mertebeli devirli bir gruptur, bu yüzden indeksi 2 olan tek bir alt grubu vardır ve $\mathbb{Q}(\zeta_5)$ cisminin tek bir kuadratik alt cismi vardır. Bu $\mathbb{Q}(\sqrt 5)$'tir. $\sigma_4$ dönüşümü $\zeta$ ile $\zeta^4$'ün yerini değiştirir, bu yüzden $\sqrt 5$'i sabit bırakır. $\sigma_2$ dönüşümü $1 + 2\zeta + 2\zeta^4$ ifadesini $1 + 2\zeta^2 + 2\zeta^3 = -(1 + 2\zeta + 2\zeta^4)$ ifadesine götürür. Dolayısıyla alt grup $\{1, 4\}$'tür.
:::

::: solution exr:cycl-roots-fq
$\mathbb{F}_q$ içindeki $n$. dereceden birim kökler, $a^n = 1$ olan $a \in \mathbb{F}_q^\times$ elemanlarıdır. $\mathbb{F}_q^\times$ grubu $q - 1$ mertebeli devirli bir gruptur (@prop:fab-field-cyclic). $m$ mertebeli devirli bir grupta $a^n = 1$ denkleminin tam olarak $\gcd(n, m)$ çözümü vardır. Dolayısıyla $\mathbb{F}_7$ içinde $\gcd(6, 6) = 6$, $\mathbb{F}_{11}$ içinde $\gcd(6, 10) = 2$ ve $\mathbb{F}_{25}$ içinde $\gcd(6, 24) = 6$ tane altıncı dereceden birim kök vardır.
:::

::: solution exr:cycl-value-at-one
$x^n - 1 = \prod_{d \mid n}\Phi_d$ eşitliğini $\Phi_1 = x - 1$'e bölün ve $x = 1$ alın:
$$ n = \prod_{d \mid n, \ d > 1} \Phi_d(1) . $$
$n = p^k$ için @exr:cycl-small-phi, $\Phi_{p^k}(1) = \Phi_p(1) = p$ verir. Diğer $n$ değerleri için güçlü tümevarım kullanın. $n$'nin $d > 1$ olan bölenlerini gruplayın. $p^a$, $n$ içindeki $p$'nin tam kuvveti olmak üzere her $p$ asalı için $p, \dots, p^a$ bölenleri $p^a$ katkısı yapar. Bütün $p$ asalları üzerinden bu katkılar $n$ eder. $d > 1$ olan diğer her bölenin en az iki farklı asal çarpanı vardır ve $d < n$ için tümevarım $\Phi_d(1) = 1$ verir. Geriye kalan $\Phi_n(1) = 1$'dir.
:::

::: solution exr:cycl-subfields-13
Grup $(\mathbb{Z}/13\mathbb{Z})^\times$'dir. Bu grup 12 mertebeli devirlidir ve üreteci 2'dir, çünkü $2^4 = 16 \equiv 3 \neq 1$ ve $2^6 = 64 \equiv -1$. Her $f \mid 12$ için $f$ mertebeli tek bir alt grubu vardır, dolayısıyla $\mathbb{Q}(\zeta_{13})$ cisminin her $12/f$ derecesi için tek bir alt cismi vardır. $a$ dereceli alt cisim, ancak ve ancak $a \mid b$ olduğunda $b$ dereceli alt cismin içindedir. Yani alt cisimlerin kafesi, 12'nin bölenlerinin kafesidir.

@prop:cycl-periods-fixed gereğince $e$ dereceli alt cisim, $f = 12/e$ uzunluklu bir periyotla üretilir:

- 6\. derece: $\zeta + \zeta^{12}$, $H = \{1, 12\}$ üzerinde;
- 4\. derece: $\zeta + \zeta^3 + \zeta^9$, $\{1, 3, 9\}$ üzerinde;
- 3\. derece: $\zeta + \zeta^5 + \zeta^8 + \zeta^{12}$, $\{1, 5, 8, 12\}$ üzerinde;
- 2\. derece: $a = 1, 3, 4, 9, 10, 12$ kareleri üzerinden $\zeta^a$ toplamı.

$13 \equiv 1 \pmod 4$ olduğundan $p^* = 13$ ve kuadratik alt cisim, @prop:cycl-quadratic-subfield gereğince $\mathbb{Q}(\sqrt{13})$'tür.
:::

::: solution exr:cycl-roots-in-field
$K = \mathbb{Q}(\zeta_n)$ olsun. $n$ tek sayıysa $-\zeta_n$, $K$ içinde ilkel bir $2n$. dereceden köktür. Dolayısıyla $K$, $n$ tek sayı iken $2n$. dereceden kökleri, $n$ çift iken $n$. dereceden kökleri içerir.

Tersine, $\zeta_m \in K$ ve $L = \operatorname{lcm}(m, n)$ olsun. @prop:cycl-compositum gereğince $\mathbb{Q}(\zeta_L) = \mathbb{Q}(\zeta_m)\mathbb{Q}(\zeta_n) = K$, yani $\varphi(L) = \varphi(n)$. Asal çarpanları karşılaştırın. $n$'yi bölen ve $L$ içinde daha yüksek kuvvete sahip bir $p$ asalı $\varphi$'yi en az $p$ ile çarpar. Yeni bir $p$ asalı $\varphi$'yi $(p - 1)p^{j-1}$ ile çarpar ve bu yalnızca $p = 2$ ve $j = 1$ için 1'dir. Dolayısıyla $L = n$ ya da $n$ tek sayı ve $L = 2n$'dir. Her iki durumda da $\zeta_m$ yukarıda sayılan köklerin arasındadır.
:::

::: solution exr:cycl-cubic-7
$(\mathbb{Z}/7\mathbb{Z})^\times$ grubu 6 mertebeli devirlidir, bu yüzden 2 mertebeli tek bir alt grubu vardır: $\{1, 6\}$. Üçüncü dereceden alt cisimler indeksi 3 olan alt gruplara karşılık gelir, yani tek bir tane vardır. $\{1, 6\}$ alt grubu karmaşık eşlenik alma ile üretilir ve sabit cismi $\lambda = \zeta + \zeta^6 = 2\cos(2\pi/7)$ sayısını içerir. @prop:cycl-periods-fixed gereğince bu cisim $\mathbb{Q}(\lambda)$'dır. Grup değişmeli olduğundan alt grup normaldir ve $\mathbb{Q}(\lambda)$ Galois grubu $(\mathbb{Z}/7\mathbb{Z})^\times/\{\pm 1\}$ olan, yani 3 mertebeli devirli olan bir Galois cismidir.

Diğer kökler $\sigma_2(\lambda) = \zeta^2 + \zeta^5 = \lambda^2 - 2$ ve $\sigma_3(\lambda) = \zeta^3 + \zeta^4$'tür. Üç kökün toplamı $\zeta + \dots + \zeta^6 = -1$'dir, dolayısıyla $\zeta^3 + \zeta^4 = -1 - \lambda - (\lambda^2 - 2) = 1 - \lambda - \lambda^2$.
:::

::: solution exr:cycl-phi8-mod-q
Burada $\varphi(8) = 4$ ve $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$ grubunda her karenin değeri 1'dir. Dolayısıyla tek sayı olan bir $q$ asalının 8 modülündeki mertebesi, $q \equiv 1 \pmod 8$ ise $e = 1$, aksi hâlde $e = 2$'dir. @thm:cycl-mod-q gereğince $x^4 + 1$, ilk durumda dört doğrusal çarpanın, ikinci durumda iki indirgenemez ikinci dereceden polinomun çarpımıdır. $q = 2$ için $x^4 + 1 = (x + 1)^4$. Hiçbir durumda $x^4 + 1$ indirgenemez değildir, @exr:ffld-x4-plus-1 alıştırmasında bulunduğu gibi.
:::

::: solution exr:cycl-periods-17-compute
`PeriodPolynomial(17, 8)` sonucu $-4, 1, 1$ verir, yani $x^2 + x - 4$, ve `Periods(17, 8)` $1.5616$ ile $-2.5616$ verir. 4 uzunluklu dört periyot yaklaşık $2.0495$, $0.3442$, $-0.4879$ ve $-2.9057$'dir. Bunlar $x^4 + x^3 - 6x^2 - x + 1$ denklemini sağlar. $\xi_0 + \xi_2 = 1.5616 = \eta_0$ ve $\xi_0\xi_2 = -1$ olduğu, $\xi_1$ ile $\xi_3$ için de aynısının geçerli olduğu kontrol edilir. 2 uzunluklu ilk periyot $\lambda_0 = 1.8649$'dur, yani $8\lambda_0 = 14.9196 = 16\cos(2\pi/17)$. @ex:cycl-gauss-formula örneğindeki iç içe kök aynı değeri verir.

$p = 257$ için 128 uzunluklu iki periyot $7.5156$ ve $-8.5156$'dır, yani $x^2 + x - 64$ denkleminin kökleridir. 64 uzunluklu dört periyot yaklaşık $9.2461$, $1.5842$, $-1.7305$ ve $-10.0998$'dir ve $x^4 + x^3 - 96x^2 - 16x + 256$ denkleminin kökleridir. Birinci ve üçüncünün toplamı $7.5156$, ikinci ve dördüncünün toplamı $-8.5156$'dır. Her çiftin çarpımı $-16$'dır.
:::

::: solution exr:cycl-lean-phi12
Lemma, dereceyi `Nat.totient 12` olarak yeniden yazar ve çekirdek bunu hesaplar.

```lean
example : (Polynomial.cyclotomic 12 ℚ).natDegree = 4 := by
  rw [Polynomial.natDegree_cyclotomic]
  decide
```

`decide` yerine `rfl` taktiği de hedefi kapatır.
:::

::: solution exr:cycl-integer-galois
$K = \mathbb{Q}(\zeta_n)$ cismi $x^n - 1$ polinomunun parçalanma cismidir, bu yüzden $\mathbb{Q}$ üzerinde Galois'dır (@thm:ftgt-galois-equiv). Bir $\sigma$ otomorfizması, $K$ içindeki $n$. dereceden birim kökler grubunu kendisine götürür ve birebirdir. Dolayısıyla $\sigma(\zeta)$, $\zeta$ ile aynı mertebeye sahiptir ve $\sigma$ ilkel $n$. dereceden kökleri permüte eder. Bu yüzden $\Phi_n = \prod (x - \zeta)$ polinomunun çarpanlarını permüte eder ve her katsayıyı sabit bırakır. @thm:ftgt-fundamental gereğince bütün grubun sabit cismi $\mathbb{Q}$'dur, yani $\Phi_n \in \mathbb{Q}[x]$.

Şimdi $x^n - 1 = \Phi_n g$ ve $g = \prod_{d \mid n, d < n} \Phi_d$, $\mathbb{Q}[x]$ içinde moniktir, ayrıca $x^n - 1$, $\mathbb{Z}[x]$ içinde ilkeldir. @prop:pring-irreducible-over-fraction-field gereğince bir $a \in \mathbb{Q}$ için $a\Phi_n \in \mathbb{Z}[x]$ ve $a^{-1}g \in \mathbb{Z}[x]$. Baş katsayıları $a$ ve $a^{-1}$ tam sayıdır, yani $a = \pm 1$ ve $\Phi_n \in \mathbb{Z}[x]$.
:::

::: solution exr:cycl-phi12-direct
Monik $x^4 - x^2 + 1$ polinomunun rasyonel bir kökü, 1'i bölen bir tam sayı olurdu ve $\pm 1$ değeri 1 verir. @prop:pring-irreducible-over-fraction-field gereğince $\mathbb{Z}[x]$ içinde $(x^2 + ax + b)(x^2 + cx + d)$ biçimini dışarıda bırakmak yeter. Katsayıları karşılaştırmak $c = -a$, $a(d - b) = 0$, $b + d - a^2 = -1$ ve $bd = 1$ verir. Böylece $b = d = \pm 1$ ve $a^2 = 1 + b + d$ sayısı 3 ya da $-1$ olur. Hiçbir tam sayı $a$ uymaz, yani $\Phi_{12}$ indirgenemezdir.

$n = 12$ ve $p = 2$ ile 2. adım iki kez bozulur. Birincisi, $\zeta^2$'nin mertebesi 6'dır, bu yüzden $\Phi_{12} = fg$ polinomunun kökü değildir ve $g(\zeta^2) = 0$ sonucu çıkmaz. İkincisi, $12x^{11}$ türevi $\mathbb{F}_2[x]$ içinde 0'dır, bu yüzden @lem:irrt-squarefree bir şey vermez. Gerçekte 2 modülünde $\Phi_{12} \equiv x^4 + x^2 + 1 = (x^2 + x + 1)^2$ olur, yani tekrar eden bir çarpanı vardır.
:::

::: solution exr:cycl-wantzel-tower
$G = (\mathbb{Z}/n\mathbb{Z})^\times$ olsun. Mertebesi $\varphi(n) = 2^k$'dır ve @thm:cycl-galois-group gereğince Galois grubudur. @prop:jh-p-group-series gereğince $|G_i| = 2^{k-i}$ olan $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_k = \{1\}$ alt grupları vardır. $K_i$, $G_i$'nin sabit cismi olsun. @thm:ftgt-fundamental gereğince
$$ \mathbb{Q} = K_0 \subseteq K_1 \subseteq \dots \subseteq K_k = \mathbb{Q}(\zeta_n) , $$
ve $[K_{i+1} : K_i] = [G_i : G_{i+1}] = 2$. Yani her adım ikinci derecedendir. @thm:rcc-tower gereğince $\zeta_n$ çizilebilirdir, düzgün $n$-gen de öyle.
:::

::: solution exr:cycl-fermat-factors
@exr:cycl-small-phi gereğince $\Phi_{2^{m+1}}(x) = \Phi_2(x^{2^m}) = x^{2^m} + 1$, yani $F_m = \Phi_{2^{m+1}}(2)$. $F_m$'nin bir $q$ asal çarpanı tek sayıdır, dolayısıyla $q \nmid 2^{m+1}$ ve @prop:cycl-primes-1-mod-n gereğince $q \equiv 1 \pmod{2^{m+1}}$. $m = 5$ için $641 = 5 \cdot 128 + 1 \equiv 1 \pmod{64}$, öngörüldüğü gibi.

$F_m$ sayıları ikişer ikişer aralarında asaldır. Gerçekten, tümevarımla $F_0F_1 \cdots F_{m-1} = F_m - 2$ olur, bu yüzden $F_j$ ile $F_m$'nin ortak çarpanı 2'yi böler ve bütün $F_m$'ler tek sayıdır. Dolayısıyla $m \geq k - 1$ olan $F_m$ sayılarının asal çarpanları birbirinden farklıdır ve her biri $\equiv 1 \pmod{2^k}$'dır.
:::

::: solution exr:cycl-real-subfield
Karmaşık eşlenik alma, $K = \mathbb{Q}(\zeta_n)$ üzerinde $\sigma_{-1}$'e kısıtlanır. $n \geq 3$ için $\zeta_n$ gerçek değildir, bu yüzden $\sigma_{-1}$'in mertebesi 2'dir. Sabit cismi $K \cap \mathbb{R}$'dir ve @thm:ftgt-fundamental gereğince derecesi $\varphi(n)/2$'dir. Bu cisim $\cos(2\pi/n) = (\zeta_n + \zeta_n^{-1})/2$ sayısını içerir. Sonra $\zeta_n$, $x^2 - 2\cos(2\pi/n)x + 1$ polinomunun köküdür, yani $[K : \mathbb{Q}(\cos(2\pi/n))] \leq 2$. Demek ki $\mathbb{Q}(\cos(2\pi/n)) = K \cap \mathbb{R}$. $\{\pm 1\}$ alt grubu normaldir, bu yüzden $K \cap \mathbb{R}$ cisminin Galois grubu $(\mathbb{Z}/n\mathbb{Z})^\times/\{\pm 1\}$'dir.

Derece, $\varphi(n) = 6$ olduğunda, yani $n = 7, 9, 14, 18$ için 3'tür.
:::

::: solution exr:cycl-gauss-17
Gauss'un $(f, \lambda)$ periyodu, $\zeta^\lambda$'yı içeren $f$ uzunluklu periyottur. $p = 17$ için $(8, 1) = \eta_0$, $(8, 3) = \eta_1$, $(4, 1) = \xi_0$, $(4, 3) = \xi_1$ ve $(2, 1) = \lambda_0$. Onun adımları, @ex:cycl-gauss-formula örneğindeki sırayla çözülen @prop:cycl-periods-17 önermesinin dört maddesidir.

$p = 257$ için $(\mathbb{Z}/257\mathbb{Z})^\times$ grubu $256 = 2^8$ mertebeli devirlidir, bu yüzden sekiz ikinci dereceden adım $\zeta$'ya götürür. 128 uzunluklu iki periyodun toplamı $-1$'dir. Farklarının karesi @prop:cycl-quadratic-subfield gereğince $p^* = 257$'dir, dolayısıyla çarpımları $(1 - 257)/4 = -64$'tür. Yani bunlar $x^2 + x - 64$ denkleminin kökleridir, yani $(-1 \pm \sqrt{257})/2$. 64 uzunluklu dört periyot $x^4 + x^3 - 96x^2 - 16x + 256$ denkleminin kökleridir. Çarpım için $\xi_0$ ve $\xi_2$, $\eta_0$ içindeki 64 uzunluklu iki periyot olsun. Çarpımları $64^2 = 4096$ tane $\zeta$ kuvvetinin toplamıdır. Hiçbir üs 0 değildir, çünkü $-1$, 257 modülünde bir dördüncü kuvvettir. @prop:cycl-periods-17 önermesinin 2. maddesindeki gibi sayarsak, sıfırdan farklı 256 üssün her biri 16 kez görülür. Böylece $\xi_0\xi_2 = 16 \cdot (-1) = -16$ ve aynısı $\eta_1$ içinde de geçerlidir. Bunlar, $\eta_0 = (-1 + \sqrt{257})/2$ olmak üzere $x^2 - \eta_0x - 16$ ve $x^2 - \eta_1x - 16$ denklemlerinin kökleri olarak eşleşir. Değerler @exr:cycl-periods-17-compute alıştırmasındadır.
:::

::: solution exr:cycl-kummer
$\Phi_p(x) = \prod_{a=1}^{p-1}(x - \zeta^a) = 1 + x + \dots + x^{p-1}$ eşitliğinde $x = 1$ alın: $\prod_a (1 - \zeta^a) = p$. $p \nmid a$ için
$$ \frac{1 - \zeta^a}{1 - \zeta} = 1 + \zeta + \dots + \zeta^{a-1} \in \mathbb{Z}[\zeta] . $$
$ab \equiv 1 \pmod p$ olan bir $b$ seçin. O zaman $\zeta = (\zeta^a)^b$ ve tersi $(1 - \zeta)/(1 - \zeta^a) = 1 + \zeta^a + \dots + \zeta^{a(b-1)}$ de $\mathbb{Z}[\zeta]$ içindedir. Dolayısıyla bölüm bir tersinir elemandır, $u_a$ diyelim, ve $u = \prod_a u_a$ ile $p = \prod_a (1 - \zeta)u_a = u(1 - \zeta)^{p-1}$.

$p = 23$ için $47 \equiv 1 \pmod{23}$ asalını alın. @thm:cycl-mod-q gereğince $\Phi_{23}$, 47 modülünde 22 doğrusal çarpana ayrılır. Kummer'in teorisi 47'ye bunların her biri için bir çarpan verir. Ama $\mathbb{Z}[\zeta_{23}]$ içinde normu 47 olan bir eleman yoktur, bu yüzden bu çarpanların hiçbiri halkanın bir elemanı değildir. Bunlar ideal sayılardır ve küpleri halkanın elemanlarıdır. $\mathbb{Z}[\zeta_{23}]$ içindeki indirgenemez elemanlara çarpanlama tek türlü değildir, ideal asal çarpanlara çarpanlama ise tek türlüdür.
:::
