---
title: Karmaşık sayılar üzerindeki her eğri bir simittir
source: content/T4-elliptic-curves/08-complex-tori/02-ctor-uniformization.md
source_hash: "4d599125"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$g_2^3 - 27g_3^2 \neq 0$ koşulunu sağlayan her $g_2, g_3$ ikilisi bir kafesten gelir (@thm:ell-uniformization). N5 bu teoremi ifade eder, G6, Kısım 10.6 ise onu ispatlar. Bu kısım, bu sonucu her Weierstrass denklemine uygular.

## Bir Weierstrass denkleminin kafes biçimi

$E$, Weierstrass katsayıları $[a_1, a_2, a_3, a_4, a_6]$ olan, $\mathbb{C}$ üzerinde bir eliptik eğri olsun (@def:glaw-elliptic-curve). $\eta = 2y + a_1x + a_3$ ile tam kareye tamamlamak $\eta^2 = 4x^3 + b_2x^2 + 2b_4x + b_6$ denklemini verir (@eq:glaw-square). $x = X - b_2/12$ koyun. $X$'in kuvvetlerinde $X^2$'nin katsayısı $-b_2 + b_2 = 0$'dır, $X$'in katsayısı $b_2^2/12 - b_2^2/6 + 2b_4 = -c_4/12$'dir ve sabit terim şudur:
$$ -\frac{4b_2^3}{1728} + \frac{b_2^3}{144} - \frac{b_2b_4}{6} + b_6 = \frac{b_2^3 - 36b_2b_4 + 216b_6}{216} = -\frac{c_6}{216} . $$
Böylece
$$ X = x + \frac{b_2}{12} , \qquad Y = 2y + a_1x + a_3 $$ {#eq:ctor-to-lattice}
yerine koyma işlemi $E$'yi şu kafes biçimine dönüştürür:
$$ Y^2 = 4X^3 - g_2X - g_3 , \qquad g_2 = \frac{c_4}{12} , \quad g_3 = \frac{c_6}{216} . $$ {#eq:ctor-g2-g3}
$27 \cdot 1728 = 46656 = 216^2$ olduğundan @eq:glaw-identities eşitliğinden $g_2^3 - 27g_3^2 = (c_4^3 - c_6^2)/1728 = \Delta \neq 0$ bulunur. Katsayıları $[0, 0, 1, -1, 0]$ olan $y^2 + y = x^3 - x$ için $b_2 = 0$, $b_4 = -2$, $b_6 = 1$, $c_4 = 48$ ve $c_6 = -216$ elde ederiz. Böylece $X = x$, $Y = 2y + 1$ ve
$$ Y^2 = 4X^3 - 4X + 1 , \qquad g_2 = 4 , \quad g_3 = -1 , \quad \Delta = 64 - 27 = 37 . $$ {#eq:ctor-37a}

## Homotetik kafesler ve iki j-değişmezi

::: definition def:ctor-homothetic (Homotetik kafesler)
Bir $c \in \mathbb{C}^\times$ için $\Lambda' = c\Lambda$ ise $\Lambda$ ve $\Lambda'$ kafeslerine **homotetik kafesler** (homothetic lattices) denir.
:::

N5 bu tür kafeslere *benzer* der. $\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$ ile $\Lambda_{\tau'}$ kafesleri ancak ve ancak bir $g \in \mathrm{SL}_2(\mathbb{Z})$ için $\tau' = g\tau$ ise benzerdir (@prop:ell-similar-lattices). $c$ ile çarpma kafesi $\arg c$ kadar döndürür ve $|c|$ oranında uzatır (@fig:ctor-homothety). @eq:ell-scaling gereğince $g_2(c\Lambda) = c^{-4}g_2(\Lambda)$ ve $g_3(c\Lambda) = c^{-6}g_3(\Lambda)$ olur, dolayısıyla $j(c\Lambda) = j(\Lambda)$ bulunur.

::: figure fig:ctor-homothety {fig=t4-ctor-homothety width=0.9}
$y^2 = x^3 - x$ eğrisinin $\varpi = \pi/M(\sqrt2, 1) \approx 2.622058$ ile $\Lambda = \varpi(\mathbb{Z} + \mathbb{Z}i)$ kare kafesi (boş noktalar) ve $y^2 = x^3 + 4x$ eğrisinin kafesi olan $u\Lambda$ ($u = (1 + i)/2$, dolu noktalar). $z \mapsto uz$ dönüşümü $\Lambda$'nın boyalı karesini $45$ derece döndürür ve $|u| = 1/\sqrt2$ oranında küçültür.
:::

::: theorem thm:ctor-j-agree (İki j-değişmezi aynıdır)
$E$, bir Weierstrass denklemi olan, $\mathbb{C}$ üzerinde bir eliptik eğri olsun. $g_2(\Lambda) = c_4/12$ ve $g_3(\Lambda) = c_6/216$ koşullarını sağlayan tek bir $\Lambda$ kafesi vardır. Şu dönüşüm
$$ \psi(z) = \Big( x, \ \frac{\wp'(z) - a_1x - a_3}{2} \Big) , \quad x = \wp(z) - \frac{b_2}{12} , \qquad \psi(0) = O , $$
$\mathbb{C}/\Lambda$'dan $E(\mathbb{C})$'ye birebir örten bir fonksiyon ve bir grup izomorfizmasıdır. Ayrıca $j(\Lambda) = j(E)$ olur.
:::

::: proof
$\Delta \neq 0$ olduğundan @thm:ell-uniformization bu değişmezlere sahip bir kafes verir. @prop:ell-torus-curve ve @eq:ell-group-law gereğince $\Phi(z) = (\wp(z), \wp'(z))$, $\mathbb{C}/\Lambda$'dan @eq:ctor-g2-g3 eğrisine birebir örten bir fonksiyon ve bir izomorfizmadır. $\psi$ ise $\Phi$'nin ardından @eq:ctor-to-lattice dönüşümünün tersinin uygulanmasıdır. Bu yerine koyma projektiftir, $O = [0 : 1 : 0]$ noktasını sabit tutar ve doğruları doğrulara götürür. Bu yüzden @def:glaw-group içindeki grup işlemine uyar. @eq:ell-j gereğince $j(\Lambda) = 1728g_2^3/\Delta = c_4^3/\Delta$ olur ve bu, @eq:glaw-j gereğince $j(E)$'dir.

Teklik. $\Lambda'$ kafesi aynı $g_2$, $g_3$ değerlerine sahip olsun. $\Lambda = \omega_1\Lambda_\tau$ ve $\Lambda' = \omega_1'\Lambda_{\tau'}$ yazarsak $j(\tau) = j(\tau')$ bulunur. O hâlde @thm:ell-uniformization gereğince bir $g \in \mathrm{SL}_2(\mathbb{Z})$ için $\tau' = g\tau$ olur ve @prop:ell-similar-lattices gereğince $\Lambda' = c\Lambda$ olur. O zaman $g_2 = c^{-4}g_2$ ve $g_3 = c^{-6}g_3$ elde edilir. $g_2g_3 \neq 0$ ise $c^2 = 1$ olur ve $-\Lambda = \Lambda$ olduğundan $\Lambda' = \Lambda$ bulunur. $g_3 = 0$ ise $c^4 = 1$ olur. Burada $i\Lambda_i = \Lambda_i$ olduğundan $g_3(\Lambda_i) = -g_3(\Lambda_i) = 0$ çıkar, yani $j(\Lambda_i) = 1728 = j(\Lambda)$ olur. Yukarıdaki gibi $\Lambda$, $\Lambda_i$ ile homotetiktir, dolayısıyla $i\Lambda = \Lambda$ ve $c\Lambda = \Lambda$ olur. $g_2 = 0$ ise $c^6 = 1$ olur. $\rho = e^{2\pi i/3}$ ile $\rho\Lambda_\rho = \Lambda_\rho$ olduğundan $g_2(\Lambda_\rho) = 0$ olur ve $\Lambda$, $\Lambda_\rho$ ile homotetiktir. Altıncı dereceden birim kökler $-\rho$'nun kuvvetleridir, dolayısıyla yine $c\Lambda = \Lambda$ olur.
:::

$\Lambda$'ya $E$'nin kafesi diyoruz ve $P \in E(\mathbb{C})$ ile $\psi(z) = P$ olan $z$ arasında serbestçe geçiş yapıyoruz. $y^2 + y = x^3 - x$ için $\psi(z) = (\wp(z), (\wp'(z) - 1)/2)$ olur.

## İzomorf eğriler

::: proposition prop:ctor-homothetic-iso (İzomorf eğriler homotetik kafeslerden gelir)
$E$ ve $E'$, kafesleri $\Lambda$ ve $\Lambda'$ olan, $\mathbb{C}$ üzerinde eliptik eğriler olsun. Şunlar denktir:

1. $E$ ve $E'$ izin verilebilir bir değişken dönüşümüyle izomorftur;
2. $j(E) = j(E')$;
3. $\Lambda$ ve $\Lambda'$ homotetiktir.

$[u, r, s, t]$ dönüşümü $E$'yi $E'$'ye götürüyorsa $\Lambda' = u\Lambda$ olur.
:::

::: proof
$\mathbb{C}$ karakteristiği 0 olan cebirsel kapalı bir cisim olduğundan 1. ve 2. maddeler @thm:glaw-j-classifies gereğince denktir. @thm:ctor-j-agree gereğince $j(E) = j(\Lambda)$ ve $j(E') = j(\Lambda')$ olur. Homotetik kafeslerin $j$ değeri aynıdır ve yukarıdaki teklik adımı karşıtını gösterir. Son iddia için @prop:glaw-delta-scale, $c_4' = u^{-4}c_4$ ve $c_6' = u^{-6}c_6$ eşitliklerini verir. Bunlar @eq:ell-scaling gereğince $u\Lambda$'nın değişmezleridir. Teklik, $\Lambda' = u\Lambda$ sonucunu verir.
:::

Örneğin $y^2 = x^3 - x$ ve $y^2 = x^3 + 4x$ eğrilerinin ikisinde de $j = 1728$'dir. $x = u^2x'$, $y = u^3y'$ dönüşümü $y^2 = x^3 + ax$ eğrisini $y'^2 = x'^3 + (a/u^4)x'$ eğrisine götürür. $a = -1$'den $4$'e geçmek için $u^4 = -1/4$ gerekir ve $u = (1 + i)/2$ bunu sağlar. Böylece eğriler $\mathbb{Q}(i)$ üzerinde izomorftur ve kafesleri $u$ çarpanı kadar farklıdır (@fig:ctor-homothety). $u^4 < 0$ olan bir gerçek $u$ olmadığından eğriler $\mathbb{R}$ üzerinde izomorf değildir.

## Değişmezleri hesaplamak

@sec:ctor-periods bir eğrinin kafesini bulur. Geri dönüş yolu bir toplamdır. Eisenstein toplamları yavaş yakınsar ama $q = e^{2\pi i\tau}$ cinsinden açılımları hızlı yakınsar [@serre1973, Bölüm VII]. $\omega_1\Lambda_\tau$ kafesi için bunlar şöyle yazılır:
$$ g_2 = \frac{(2\pi/\omega_1)^4}{12}\Big(1 + 240\sum_{n \geq 1}\sigma_3(n)q^n\Big) , \qquad g_3 = \frac{(2\pi/\omega_1)^6}{216}\Big(1 - 504\sum_{n \geq 1}\sigma_5(n)q^n\Big) , $$ {#eq:ctor-q-series}
burada $\sigma_k(n)$, $n$'nin bölenlerinin $k$. kuvvetlerinin toplamıdır.

::: algorithm alg:ctor-invariants (Bir eğrinin ve bir kafesin değişmezleri)
Girdi: bir $[a_1, a_2, a_3, a_4, a_6]$ Weierstrass denklemi ya da bir kafesin $\omega_1, \omega_2$ tabanı.
1. Denklemden: $b_2, b_4, b_6 \gets a_1^2 + 4a_2, \ 2a_4 + a_1a_3, \ a_3^2 + 4a_6$
2. | $c_4 \gets b_2^2 - 24b_4$; $c_6 \gets -b_2^3 + 36b_2b_4 - 216b_6$; $c_4/12$, $c_6/216$ değerlerini döndürün
3. Kafesten: $|\tau| \geq 1$ ve $|\operatorname{Re}\tau| \leq \tfrac12$ olana kadar tabanı indirgeyin, böylece $|q| \leq e^{-\pi\sqrt3} < 0.005$ olur
4. | $n^6|q|^n < 10^{-18}$ olana kadar @eq:ctor-q-series serilerini toplayın
:::

Yaklaşık on iki terim, çift duyarlıklı bir sayının hassasiyetine ulaşır. `torus` paketinde `Invariants` ve `LatticeInvariants` iki yarıyı gerçekleştirir. Testler seriyi N5'teki doğrudan toplamlarla karşılaştırır, $\mathbb{Z} + \mathbb{Z}i$ için $g_3 = 0$ olduğunu kontrol eder ve beş eğri için @sec:ctor-periods içindeki tabanlardan $g_2$, $g_3$ değerlerini $10^{-11}$ hassasiyetle geri bulur.

::: check chk:ctor-uniformization
1. $y^2 = x^3 - 2$ eğrisinin $g_2$, $g_3$, $\Delta$ ve $j$ değerlerini $c_4$ ve $c_6$ değerlerinden bulun.
2. $y^2 = x^3 + 1$ ve $y^2 = x^3 - 2$ eğrilerinin kafesleri homotetik midir? Eğriler hangi cisim üzerinde izomorftur?
3. $\Lambda' = 2i\Lambda$ ise $g_2(\Lambda')$ ve $g_3(\Lambda')$ değerlerini $g_2(\Lambda)$ ve $g_3(\Lambda)$ cinsinden yazın.
:::
