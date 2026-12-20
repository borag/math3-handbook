---
title: Çözümler
source: content/A5-galois-theory/02-splitting-fields/solutions.md
source_hash: "38ba67da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:splf-roots
1. $\mathbb{F}_2$ üzerinde $x^2 + 1 = (x + 1)^2$ olduğundan parçalanır. $\mathbb{F}_3$ üzerinde $0, 1, 2$ noktalarında $1, 2, 2$ değerlerini alır, yani kökü yoktur ve parçalanmaz. $\mathbb{F}_5$ üzerinde $2^2 = 4 = -1$ olduğundan $x^2 + 1 = (x - 2)(x - 3)$ parçalanır.
2. $\mathbb{Q}$ üzerinde: $(x^2 - 2)(x^2 + 2)$. $\mathbb{Q}(\sqrt 2)$ üzerinde: $(x - \sqrt 2)(x + \sqrt 2)(x^2 + 2)$. $\mathbb{Q}(\sqrt 2, i)$ üzerinde: $(x - \sqrt 2)(x + \sqrt 2)(x - i\sqrt 2)(x + i\sqrt 2)$. Yalnızca son cisim üzerinde parçalanır.
3. $f = ax^2 + bx + c$ ise köklerin toplamı $-b/a$ olduğundan diğer kök $-b/a - \alpha$ olur.
:::

::: answer chk:splf-kronecker
1. Karakteristik 2'de kare alma toplamlara uyar, bu yüzden $(\beta^2)^3 + \beta^2 + 1 = (\beta^3 + \beta + 1)^2 = 0$.
2. İndirgenemez çarpanlar $x^2 - 2$ ve $x^3 - 2$'dir, bu yüzden ilk adımın derecesi 2 ya da 3'tür.
3. Dört doğrusal çarpanın herhangi bir çarpımı, örneğin $(x - 1)(x - 2)(x - 3)(x - 4)$.
:::

::: answer chk:splf-splitting
1. $x^4 - 5x^2 + 6 = (x^2 - 2)(x^2 - 3)$ olur ve parçalanma cismi 4. dereceden $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismidir.
2. $x^3 - 1 = (x - 1)(x^2 + x + 1)$ polinomunun parçalanma cismi $\mathbb{Q}(\omega)$, $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ polinomunun parçalanma cismi $\mathbb{Q}(i)$'dir. İkisinin de derecesi 2'dir.
3. Hayır: $\pi$ gerçek sayıdır ve $\mathbb{Q}$ üzerinde aşkındır. Evet: $a + bi$, $x^2 - 2ax + a^2 + b^2 \in \mathbb{R}[x]$ polinomunun köküdür.
4. $1.532^2 = 2.347$ ve $2.347 - 2 = 0.347$.
:::

::: answer chk:splf-extend
1. Dört tane, $x^4 - 2$ polinomunun her karmaşık kökü için bir tane. Bunlardan ikisinin görüntüsü $\mathbb{R}$ içindedir, yani $\sqrt[4]{2}$'yi $\pm\sqrt[4]{2}$'ye gönderenler.
2. $f^\sigma = x^2 + ix - 1$.
3. İki tane: $\mathbb{F}_4 = \mathbb{F}_2(\alpha)$ ve $x^2 + x + 1$ minimal polinomunun $\mathbb{F}_4$ içinde $\alpha$ ve $\alpha + 1$ diye iki kökü vardır.
:::

::: answer chk:splf-unique
1. $f$, $L$ üzerinde parçalanır ve $L = K(\alpha_1, \dots, \alpha_n) \subseteq K(\alpha)(\alpha_1, \dots, \alpha_n) \subseteq L$. Yani $L$, $K(\alpha)$ üzerinde $f$'nin kökleriyle üretilir.
2. İki tane: birim dönüşüm ve $\sqrt 2 \mapsto -\sqrt 2$. $(x^2 - 2)^2$ polinomunun kökleri farklı olmasa da $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}] = 2$ sınırına ulaşılır. Eşitlik için köklerin farklı olması yeter ama gerekli değildir.
3. İki tane: birim dönüşüm ve $\alpha \mapsto \alpha + 1$.
:::

::: answer chk:splf-automorphisms
1. Birim dönüşüm ve karmaşık eşlenik alma $a + bi \mapsto a - bi$.
2. $\rho^2(\theta) = \omega^2\theta$, dolayısıyla $\rho^2(\theta^2) = \omega^4\theta^2 = \omega\sqrt[3]{4}$. Ayrıca $\rho(\omega\theta) = \omega^2\theta$ ve $\kappa\rho(\omega\theta) = \kappa(\omega^2\theta) = \omega\theta$.
3. Hayır. $2 = \sqrt 2 \cdot \sqrt 2$ sayısını $2\sqrt 2 \cdot 2\sqrt 2 = 8$'e gönderirdi, oysa $2$'yi sabit bırakır.
:::

::: answer chk:splf-symmetric
1. $x^2y + xy^2 = xy(x + y) = e_1e_2$.
2. $p_1 = e_1 = 0$, $p_2 = e_1p_1 - 2e_2 = 2$ ve $p_3 = e_1p_2 - e_2p_1 + 3e_3 = 3$.
3. $\operatorname{Res}(x^2 - 1, x^2 - 4) = g(1)g(-1) = (-3)(-3) = 9$.
4. Hayır: $y$ ile $z$'nin yerini değiştirmek $x^2 + y^2 + z^2 - xz$ verir.
:::

## Alıştırmalar

::: solution exr:splf-x2-x-1
$\mathbb{Q}$ üzerinde kökler $\omega$ ve $\omega^2 = \bar\omega$'dır, bu yüzden parçalanma cismi 2. dereceden $\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$ cismidir. $\mathbb{F}_2$ üzerinde parçalanma cismi 2. dereceden $\mathbb{F}_4$ cismidir (@ex:splf-kronecker-f2). $\mathbb{F}_3$ üzerinde $-2 = 1$ olduğundan $(x - 1)^2 = x^2 - 2x + 1 = x^2 + x + 1$ olur. Yani polinom $\mathbb{F}_3$ üzerinde çift katlı 1 köküyle parçalanır.
:::

::: solution exr:splf-two-quadratics
$(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismi 4. dereceden $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismidir. $(x^2 - 2)(x^2 - 8)$ için kökler $\pm\sqrt 2$ ve $\pm 2\sqrt 2$'dir ve hepsi $\mathbb{Q}(\sqrt 2)$ içindedir, bu yüzden derece 2'dir. İkinci çarpan bir şey eklemez, çünkü $8 = 2 \cdot 2^2$ sayısı 2'den bir kare çarpanıyla ayrılır.
:::

::: solution exr:splf-sum-squares
$x^2 + y^2 + z^2$ için baş terim $x^2$, $b = (2, 0, 0)$ verir ve $x^2 + y^2 + z^2 - e_1^2 = -2e_2$ olur. Yani $x^2 + y^2 + z^2 = e_1^2 - 2e_2$. $x^2y^2 + x^2z^2 + y^2z^2$ için baş terim $x^2y^2$ olup $a = (2, 2, 0)$ ve $b = (0, 2, 0)$ olur. $e_2^2 = \sum x^2y^2 + 2xyz(x + y + z)$ olduğundan cevap $e_2^2 - 2e_1e_3$'tür.

$x^3 - 4x^2 + x + 6$ için $e_1 = 4$ ve $e_2 = 1$ olduğundan köklerin kareleri toplamı $16 - 2 = 14$'tür. $-1, 2, 3$ kökleriyle: $1 + 4 + 9 = 14$.
:::

::: solution exr:splf-aut-quadratic
Bir $\mathbb{Q}$-otomorfizma $\sqrt d$'yi $x^2 - d$ polinomunun bir köküne, yani $\pm\sqrt d$'ye gönderir. $\mathbb{Q}(\sqrt d)$, $x^2 - d$ polinomunun parçalanma cismidir, derecesi 2'dir ve kökleri farklıdır; bu yüzden @thm:splf-aut-bound gereğince iki seçim de otomorfizma verir. Bunlar birim dönüşüm ve $a + b\sqrt d \mapsto a - b\sqrt d$ dönüşümüdür. Aynı biçimde $\mathbb{F}_4$, $\mathbb{F}_2$ üzerinde $x^2 + x + 1$ polinomunun parçalanma cismidir ve $\alpha, \alpha + 1$ farklı kökleri vardır, bu yüzden $\operatorname{Aut}(\mathbb{F}_4/\mathbb{F}_2)$ iki elemanlıdır. $\beta \mapsto \beta^2$ dönüşümü çarpımlara uyar, $2 = 0$ olduğundan toplamlara da uyar. Sonlu bir küme üzerinde bire bir olduğundan bire bir örtendir. $\alpha$'yı $\alpha^2 = \alpha + 1$'e gönderir, yani birim dönüşümden farklı olan elemandır.
:::

::: solution exr:splf-x4-minus-2
1. $x^4 - 2$, 2'de Eisenstein ölçütüyle indirgenemezdir, bu yüzden $[\mathbb{Q}(\delta) : \mathbb{Q}] = 4$. $\mathbb{Q}(\delta)$ cismi $\mathbb{R}$ içindedir, $i$ ise değildir; bu yüzden $x^2 + 1$, $i$'nin $\mathbb{Q}(\delta)$ üzerindeki minimal polinomudur. Kule yasası gereğince derece $4 \cdot 2 = 8$'dir.
2. $x^4 - 2$ polinomunun kökleri farklıdır, bu yüzden @thm:splf-aut-bound gereğince $\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 8$. Her $\sigma$, $\delta$'yı $x^4 - 2$ polinomunun bir köküne, $i$'yi $x^2 + 1$ polinomunun bir köküne gönderir ve bu değerler $\sigma$'yı belirler (@prop:splf-roots-permuted). $4 \cdot 2 = 8$ ikili vardır, bu yüzden her ikili ortaya çıkar.
3. Karenin iki köşesi, oranları $\pm i$ ise komşudur. $\gamma'/\gamma = \pm i$ ise $\sigma(\gamma')/\sigma(\gamma) = \sigma(\pm i) = \pm i$ olur. Yani $\sigma$ komşu köşeleri komşu bırakır ve karenin bir simetrisi gibi etki eder. Bu, mertebesi 8 olan $D_4$ grubuna bire bir bir homomorfizma verir, dolayısıyla izomorfizmadır. Dönme $\delta \mapsto i\delta$, $i \mapsto i$ dönüşümüdür ve karmaşık eşlenik alma bir yansımadır.
:::

::: solution exr:splf-x6-minus-1
$x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1)$ ve kökleri $\pm 1$, $\omega, \omega^2$ ve $-\omega, -\omega^2$'dir. Hepsi $\mathbb{Q}(\omega)$ içindedir ve parçalanma cismi $\omega$'yı içerir. Yani parçalanma cismi 2. dereceden $\mathbb{Q}(\omega)$ cismidir.

$x^6 + 3$ için $\gamma = \sqrt[6]{3}\,e^{\pi i/6}$ olsun. O zaman $\gamma^6 = 3e^{\pi i} = -3$ ve $\gamma^3 = \sqrt 3\, i = \sqrt{-3}$. Yani $\omega = (-1 + \sqrt{-3})/2$ sayısı $\mathbb{Q}(\gamma)$ içindedir, altıncı dereceden bütün birim kökler $\pm 1, \pm\omega, \pm\omega^2$ de öyle. $x^6 + 3$ polinomunun kökleri $\gamma$'nın bunlarla çarpımlarıdır, bu yüzden parçalanma cismi $\mathbb{Q}(\gamma)$ cismidir. $x^6 + 3$, 3'te Eisenstein ölçütüyle indirgenemez olduğundan derecesi 6'dır. Bir kök altısını da verir.
:::

::: solution exr:splf-aut-fourth-root
$\delta = \sqrt[4]{2}$ olsun. Bir $\mathbb{Q}$-otomorfizma $\delta$'yı $x^4 - 2$ polinomunun $\mathbb{Q}(\delta) \subset \mathbb{R}$ içindeki bir köküne, yani $\pm\delta$'ya gönderir. @thm:splf-extension ile $\alpha' = -\delta$ alınırsa, $\delta \mapsto -\delta$ olan bir $\mathbb{Q}(\delta) \to \mathbb{Q}(-\delta) = \mathbb{Q}(\delta)$ izomorfizması vardır. Yani grubun mertebesi 2'dir. $\delta \mapsto -\delta$ otomorfizması $a + b\delta + c\delta^2 + d\delta^3$ ifadesini $a - b\delta + c\delta^2 - d\delta^3$'e gönderir. Dolayısıyla bu otomorfizmanın sabit bıraktığı elemanlar tam olarak $\mathbb{Q}(\delta^2) = \mathbb{Q}(\sqrt 2)$ cismini oluşturur.
:::

::: solution exr:splf-f2-cubic
1. $x^3 + x + 1$, 0'da ve 1'de 1 değerini alır, yani $\mathbb{F}_2$ içinde kökü yoktur. Kökü olmayan bir kübik indirgenemezdir, bu yüzden $[L : \mathbb{F}_2] = 3$ ve $L$'nin $2^3 = 8$ elemanı vardır. @ex:splf-kronecker-f2 gereğince $\beta$, $\beta^2$ ve $\beta^4 = \beta^2 + \beta$ kökleri farklıdır ve $L$ içindedir. Yani $L$ parçalanma cismidir.
2. $\phi$ çarpımlara uyar, karakteristik 2'de $(a + b)^2 = a^2 + b^2$ olduğundan toplamlara da uyar. Bire birdir, dolayısıyla bire bir örtendir ve 0 ile 1'i sabit bırakır. $L^\times$ grubunun mertebesi 7'dir, bu yüzden $\gamma \neq 0$ için $\gamma^7 = 1$ ve her $\gamma$ için $\phi^3(\gamma) = \gamma^8 = \gamma$. $\phi(\beta) = \beta^2 \neq \beta$ olduğundan $\phi$'nin mertebesi 3'tür. @thm:splf-aut-bound gereğince grubun mertebesi en çok 3'tür, bu yüzden grup $\{1, \phi, \phi^2\}$ olur.
:::

::: solution exr:splf-newton-cubes
$p_1 = e_1$ ve $p_2 = e_1^2 - 2e_2$ ile şu bulunur:
$$ p_3 = e_1p_2 - e_2p_1 + 3e_3 = e_1^3 - 3e_1e_2 + 3e_3 , $$
@ex:splf-sum-cubes içindeki gibi. Sonra şu bulunur:
$$ p_4 = e_1p_3 - e_2p_2 + e_3p_1 - 4e_4 = e_1^4 - 4e_1^2e_2 + 4e_1e_3 + 2e_2^2 - 4e_4 . $$
$n = 3$ için $e_4 = 0$ alın.
:::

::: solution exr:splf-resultant-sextic
`examples` modülündeki bir program bunu yapar:

```text
f := poly.New(-2, 0, 1)
g := symmetric.Bivariate{poly.New(-3, 0, 0, 1), poly.New(0, 0, -3), poly.New(0, 3), poly.New(-1)}
h, err := symmetric.ResultantY(f, g)
```

Program, $y^0$'dan $y^6$'ya katsayıları $1, -36, 12, -6, -6, 0, 1$ olarak yazar; bu, `TestResultantSum` testidir. $\alpha = \sqrt 2$ ve $\beta = \sqrt[3]{3}$ ile @prop:splf-resultant-sum gereğince $h$ moniktir ve $\gamma = \sqrt 2 + \sqrt[3]{3}$ onun bir köküdür. @ex:fext-sqrt2-cbrt3 gereğince $\gamma$'nın $\mathbb{Q}$ üzerindeki derecesi 6'dır. $\gamma$'nın minimal polinomu $h$'yi böler ve derecesi $h$'ninkiyle aynıdır, bu yüzden $h$'ye eşittir. Bu, @exr:fext-sqrt2-cbrt3-minpoly içindeki polinomdur ve $h$ indirgenemezdir, çünkü bir minimal polinom indirgenemezdir. Resültant, $y$'nin 7 değerinin her biri için 5 boyutlu bir determinant gerektirdi ve $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$ içinde hiç aritmetik gerektirmedi.
:::

::: solution exr:splf-lean-algebraic
Teorem iki cismi açık argüman olarak alır:

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L] :
    Algebra.IsAlgebraic K L := by
  exact Algebra.IsAlgebraic.of_finite K L
```

Bir parçalanma cismi @prop:splf-degree-bound gereğince sonludur, bu yüzden @sec:splf-splitting içinde söylendiği gibi cebirsel bir genişlemedir.
:::

::: solution exr:splf-extension-count
$L_k = K(\gamma_1, \dots, \gamma_k)$ olsun, yani $L_0 = K$ ve $L_r = L$. $k$ üzerinde tümevarımla, $K$'yi sabit bırakan en çok $[L_k : K]$ tane $L_k \to M$ homomorfizması olduğunu gösteririz. $k = 0$ için bir tane vardır. Her $\rho \colon L_k \to M$ homomorfizması kısıtlanınca $L_{k-1}$ üzerinde bir homomorfizma verir. Bir $\rho_0 \colon L_{k-1} \to M$ homomorfizmasını sabitleyin; bu, $\rho_0(L_{k-1})$ görüntüsüne bir izomorfizmadır. $m$, $\gamma_k$'nın $L_{k-1}$ üzerindeki minimal polinomu olsun. @thm:splf-extension gereğince $\rho_0$'ın $L_k = L_{k-1}(\gamma_k)$ cismine genişlemeleri, $m^{\rho_0}$ polinomunun $M$ içindeki farklı köklerine karşılık gelir. Yani bunlardan en çok $\deg m = [L_k : L_{k-1}]$ tane vardır. Dolayısıyla $L_k$ için sayı, kule yasası gereğince en çok $[L_{k-1} : K][L_k : L_{k-1}] = [L_k : K]$ olur.
:::

::: solution exr:splf-uniqueness-tower
1. $f$, $L$ üzerinde parçalanır ve $L = K(\alpha_1, \dots, \alpha_n) \subseteq E(\alpha_1, \dots, \alpha_n) \subseteq L$.
2. $\sigma(E)$ görüntüsü $K$ ile $L$ arasında bir cisimdir, bu yüzden 1. madde gereğince $L$, hem $E$ hem $\sigma(E)$ üzerinde $f$'nin parçalanma cismidir. $f$'nin katsayıları $K$ içinde olduğundan $f^\sigma = f$. Şimdi $\sigma \colon E \to \sigma(E)$ izomorfizmasına, $L$'yi iki rolde de alarak @thm:splf-uniqueness uygulayın.
3. Burada $E = \mathbb{Q}(\sqrt[3]{2})$ ve $[L : E] = 2$. $x^3 - 2$ polinomunun kökleri farklıdır, bu yüzden @thm:splf-uniqueness içindeki 3. madde tam olarak iki genişleme verir. @prop:splf-cbrt2-s3 içindeki gösterimle bunlar $\rho$ ve $\rho\kappa$'dır.
:::

::: solution exr:splf-symmetric-induction
$n = 1$ için $x_1$ değişkenli her polinom, $e_1 = x_1$ cinsinden bir polinomdur. $n \geq 2$ olsun. Simetrik bir polinomun her homojen kısmı simetriktir, bu yüzden $p$'yi $d$ dereceli homojen alabiliriz ve $d$ üzerinde tümevarım yaparız. $d = 0$ durumu açıktır.

1. $x_1, \dots, x_{n-1}$ değişkenlerinin bir permütasyonu $p$'yi sabit bırakır ve $x_n = 0$ koyma işlemiyle yer değiştirebilir, bu yüzden $\bar p$ simetriktir. $k < n$ için $\bar e_k$ polinomları $n - 1$ değişkendeki temel simetrik polinomlardır ve $\bar e_n = 0$. $n$ üzerinde tümevarımla $\bar p = \bar q(\bar e_1, \dots, \bar e_{n-1})$ olur ve $\bar q$ içinde yalnızca ağırlığı $d$ olan terimleri tutarak $\bar q(e_1, \dots, e_{n-1})$'nin $d$ dereceli homojen olduğunu varsayabiliriz.
2. $r = p - \bar q(e_1, \dots, e_{n-1})$ simetriktir ve $d$ dereceli homojendir; $x_n = 0$ koymak $\bar p - \bar p = 0$ verir. Yani $r$'nin her tek terimlisi $x_n$ içerir. $r$ simetrik olduğundan her tek terimli her $x_i$'yi içerir, bu yüzden $r = e_n r'$. $r'$ polinomu simetriktir: $e_n\,\pi r' = \pi r = r = e_n r'$ ve $e_n$ sıfır bölen değildir.
3. $r'$ sıfırdır ya da $d - n < d$ dereceli homojendir, bu yüzden tümevarımla $e_k$ polinomlarının bir polinomudur. O zaman $p = \bar q(e_1, \dots, e_{n-1}) + e_n r'$ de öyledir.
:::

::: solution exr:splf-degree-divides
$n$ üzerinde tümevarımla, her $K$ cismi ve $n$ dereceli her $f \in K[x]$ için parçalanma cismi $L$'nin $[L : K] \mid n!$ sağladığını ispatlarız. $n = 1$ için $L = K$. $n \geq 2$ olsun.

$f$ indirgenemez ise $\alpha \in L$ bir kök olsun. O zaman $[K(\alpha) : K] = n$ ve $L$, $K(\alpha)$ üzerinde $n - 1$ dereceli $f/(x - \alpha)$ polinomunun parçalanma cismidir. Tümevarımla $[L : K(\alpha)]$, $(n - 1)!$'i böler, bu yüzden $[L : K]$, $n \cdot (n - 1)! = n!$'i böler.

$f = gh$ ve $\deg g = k$, $1 \le k < n$ ise $E \subseteq L$, $K$ üzerinde $g$'nin kökleriyle üretilen cisim olsun. Bu, $g$'nin parçalanma cismidir, bu yüzden $[E : K] \mid k!$. $L$ ise $E$ üzerinde $h$'nin kökleriyle üretilir, yani $E$ üzerinde $h$'nin parçalanma cismidir ve $[L : E] \mid (n - k)!$. Dolayısıyla $[L : K]$, $k!\,(n - k)!$'i böler; bu da $n!$'i böler, çünkü $\binom{n}{k}$ binom katsayısı bir tam sayıdır.
:::

::: solution exr:splf-sylvester
1. $\gamma = \alpha_i = \beta_j$ olsun. $u = g/(x - \gamma)$ ve $v = -f/(x - \gamma)$ polinomlarının dereceleri $n - 1$ ve $m - 1$'dir, ikisi birden sıfır değildir ve $uf + vg = 0$ eşitliğini sağlarlar. $S$'nin satırları $x^{n-1}f, \dots, f$ ve $x^{m-1}g, \dots, g$ polinomlarının katsayı vektörleridir. Bu yüzden $u$ ve $v$'nin katsayıları satırlar arasında sıfırdan farklı bir doğrusal bağımlılık verir ve $\det S = 0$.
2. $\mathbb{Q}$ üzerinde $\det S$, $\alpha_i$ ve $\beta_j$ cinsinden bir polinomdur ve $\alpha_i = \beta_j$ olduğunda sıfır olur. Bu yüzden $\alpha_i$ değişkeninde çarpan teoremiyle $\alpha_i - \beta_j$ onu böler. $mn$ tane $\alpha_i - \beta_j$ çarpanı indirgenemezdir ve hiçbir ikisi birbirinin ilişkili elemanı değildir, bu yüzden çarpımları $\det S$'yi böler.
3. $S$'nin $r$. satır ve $c$. sütundaki elemanı, $f$'nin satırları için köklerde $c - r$ dereceli bir katsayıdır; $g$'nin satırları için $c - (r - n)$ dereceli bir katsayıdır. Bu yüzden $\det S$ açılımındaki her çarpımın derecesi $\sum_c c - \sum_{r < n} r - \sum_{r < m} r$ olur ve bu $mn$'dir. $\prod(\alpha_i - \beta_j)$ çarpımının derecesi de $mn$'dir, bu yüzden $c$ bir sabit olmak üzere $\det S = c\prod(\alpha_i - \beta_j)$. Her $\alpha_i = 0$ olduğunda $f = x^m$ olur ve $S$'nin ilk $n$ satırı birim vektörlerdir. O zaman $\det S$, köşegeninde $b_0$ olan bir üçgensel bloğun determinantıdır ve bu $b_0^m = (-1)^{mn}(\beta_1 \cdots \beta_n)^m$'dir. Çarpım da aynı değeri alır ve sıfır değildir, bu yüzden $c = 1$. Baş katsayıları $a$ ve $b$ olan $f$ ve $g$ için iki taraf da $a^nb^m$ çarpanını kazanır.
:::

::: solution exr:splf-lagrange
1. $\alpha_1 \to \alpha_2 \to \alpha_3 \to \alpha_1$ 3-devri $t$'yi $\alpha_2 + \omega\alpha_3 + \omega^2\alpha_1 = \omega^2 t$'ye, $t'$'yi $\omega t'$'ye gönderir. $\alpha_2$ ile $\alpha_3$'ün yerini değiştirince $t$ ile $t'$ yer değiştirir. Bunlar $S_3$'ü üretir, bu yüzden her permütasyon $t$'yi $\omega^k t$ ya da $\omega^k t'$'ye, $t^3$'ü de $t^3$ ya da $t'^3$'e gönderir.
2. $\omega + \omega^2 = -1$ ile açmak $tt' = \sum\alpha_i^2 - \sum_{i<j}\alpha_i\alpha_j = p_2 - e_2 = e_1^2 - 3e_2 = -3p$ verir. $e_1 = 0$ olduğundan $t + t' = 2\alpha_1 - \alpha_2 - \alpha_3 = 3\alpha_1$. Bu yüzden şu bulunur:
$$ t^3 + t'^3 = (t + t')^3 - 3tt'(t + t') = 27\alpha_1^3 + 27p\alpha_1 = 27(\alpha_1^3 + p\alpha_1) = -27q . $$
3. $t^3$ ve $t'^3$'ün toplamı $-27q$, çarpımı $(tt')^3 = -27p^3$'tür. Yani bunlar $z^2 + 27qz - 27p^3$ polinomunun kökleridir ve $\alpha_1 = (t + t')/3$, burada $t = \sqrt[3]{t^3}$ ve $t' = -3p/t$. Lagrange'ın gözlemi şuydu: $t^3$ ifadesi $S_3$ altında yalnızca iki değer alır, bu yüzden $K$ üzerinde ikinci dereceden bir denklemi sağlar. Bölüm 8 bunu köklerle çözüm yöntemine dönüştürür.
:::

::: solution exr:splf-newton-arithmetica
1. Toplam $p_m - e_1p_{m-1} + \dots + (-1)^ne_np_{m-n} = 0$ ve $p_0 = n$'dir. $m = n$ için son terim $(-1)^n n\,e_n$'dir ve $m > n$ için $k > n$ olan $e_k$'li terimler sıfırdır. Bu, $p_m$ için özdeşliktir.
2. $x_{m+1} = \dots = x_n = 0$ koymak her $e_k$ ve $p_k$'yı $x_1, \dots, x_m$ içinde aynı polinoma çevirir ve $k > m$ için $e_k$'yı 0'a çevirir. Böylece $P$, $m$ değişkende $p_m$ için özdeşliğe dönüşür ve bu, $n = m$ ile 1. madde gereğince 0 olur.
3. $P \neq 0$ simetrik ve derecesi $m < n$ olsun ve $c\,x^a$, $c \neq 0$ olan bir terim olsun. $x^a$ içinde en çok $m$ değişken geçer. Bir permütasyon bunları $x_1, \dots, x_m$ içine taşır ve $P$ aynı $c$ katsayısıyla permüte edilmiş terimi içerir. $x_{m+1}, \dots, x_n$'i 0 yapmak bu terimi korur, bu yüzden sonuç 0 değildir.
4. $e = (6, 11, 6)$ ve $p_2, p_3, p_4 = 14, 36, 98$ ile: $p_5 = 6 \cdot 98 - 11 \cdot 36 + 6 \cdot 14 = 276$ ve $p_6 = 6 \cdot 276 - 11 \cdot 98 + 6 \cdot 36 = 794$. Doğrudan, $1 + 32 + 243 = 276$ ve $1 + 64 + 729 = 794$.
:::
