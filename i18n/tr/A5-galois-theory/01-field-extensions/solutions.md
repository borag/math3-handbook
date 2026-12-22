---
title: Çözümler
source: content/A5-galois-theory/01-field-extensions/solutions.md
source_hash: "47e98eb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fext-examples
1. $1 + \sqrt 2$ ile çarpın: $1/(1 - \sqrt 2) = (1 + \sqrt 2)/(1 - 2) = -1 - \sqrt 2$.
2. $(\sqrt 2 + \sqrt 3)^2 = 5 + 2\sqrt 6$ ve $(\sqrt 2 + \sqrt 6)\sqrt 3 = \sqrt 6 + \sqrt{18} = 3\sqrt 2 + \sqrt 6$.
3. $(1 + \theta)^3 = 1 + 3\theta + 3\theta^2 + \theta^3 = 3 + 3\theta + 3\theta^2$.
4. $1 + 1 = 0$ ve $\alpha^2 = \alpha + 1$ olduğu için $(\alpha + 1)^2 = \alpha^2 + 1 = \alpha$. Ayrıca $\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$, bu yüzden $\alpha^{-1} = \alpha + 1$.
:::

::: answer chk:fext-extensions
1. Hayır, çünkü $i$ gerçek sayı değildir. Evet: bu küme, cisim işlemleri altında kapalı olan $\mathbb{C}$'nin bir alt kümesidir.
2. İkisi de 1'dir ve taban $1$'dir.
3. $\mathbb{F}_4/\mathbb{F}_2$.
4. $E$ kesişimi, $\mathbb{Q}$ ile $\mathbb{Q}(\sqrt 2)$ arasında bir cisimdir. Bu yüzden $\mathbb{Q}(\sqrt 2)$'nin 1 ya da 2 boyutlu bir alt uzayıdır. Boyut 2 olsaydı $E = \mathbb{Q}(\sqrt 2)$ olurdu ve $\sqrt 2 \in \mathbb{Q}(\sqrt 3)$ çıkardı. Bunu @exr:fext-sqrt6-sqrt3 dışarıda bırakır. Demek ki $E$'nin boyutu 1'dir ve $E = \mathbb{Q}$.
:::

::: answer chk:fext-adjoin
1. $\sqrt 6 = \sqrt 2 \cdot \sqrt 3$ sol tarafta bulunur ve $\sqrt 3 = \sqrt 6/\sqrt 2$ sağ tarafta bulunur. Yani her cisim, ötekinin üreteçlerini içerir.
2. Evet. @prop:fext-sqrt2-sqrt3 ispatı, $\sqrt 3$ yerine $-\sqrt 3$ konularak da işler, çünkü $\mathbb{Q}(\sqrt 2, -\sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$.
3. $\mathbb{R}(i) = \mathbb{C}$, çünkü her $a + bi$ sayısı $a$, $b$ ve $i$ ile kurulur.
:::

::: answer chk:fext-algebraic
1. $\mathbb{Q}$ üzerinde bu polinom $x^2 - 5$'tir ve rasyonel kökü yoktur. $\mathbb{Q}(\sqrt 5)$ üzerinde $x - \sqrt 5$'tir.
2. 5, çünkü $x^5 - 3$, $p = 3$ için Eisenstein ölçütüyle indirgenemezdir.
3. Evet: $\sqrt 2$, $x^2 - 2$'nin köküdür. Evet: $\pi$, katsayıları $\mathbb{Q}(\pi^2)$ içinde olan $x^2 - \pi^2$ polinomunun köküdür.
4. $x^4 - 2$, $p = 2$ için Eisenstein ölçütüyle indirgenemezdir, bu yüzden derece 4'tür ve taban $1$, $\sqrt[4]{2}$, $\sqrt 2$, $\sqrt[4]{8}$'dir.
:::

::: answer chk:fext-compute
1. $(1 + \theta)^2 = 1 + 2\theta + \theta^2$ ve $\theta^4 = \theta \cdot \theta^3 = 2\theta$.
2. $N(\theta^2) = N(\theta)^2 = 4$. $1, \theta, \theta^2$ tabanında $\theta^2$ ile çarpmanın görüntüleri $\theta^2$, $2$ ve $2\theta$'dir. Bu yüzden matrisin köşegeni sıfırdır ve $\operatorname{Tr}(\theta^2) = 0$. Ayrıca $\theta^2$'nin minimal polinomu $x^3 - 4$'tür.
3. $N(3 + 4i) = 9 + 16 = 25$. $\beta = 2 + i$ elemanı için $\beta^2 = 4 + 4i - 1 = 3 + 4i$ ve $N(\beta)^2 = 5^2 = 25$.
:::

::: answer chk:fext-tower
1. Hayır. @cor:fext-degree-divides gereğince derecesi 6'yı böler ve 4, 6'yı bölmez.
2. $\mathbb{Q}(\sqrt[4]{2})$ cisminin derecesi 4'tür ve gerçek sayılardan oluşur. Bu yüzden $i \notin \mathbb{Q}(\sqrt[4]{2})$ ve $x^2 + 1$ onun üzerinde indirgenemezdir. Derece $4 \cdot 2 = 8$'dir.
3. $\sqrt 8 = 2\sqrt 2$, bu yüzden $\mathbb{Q}(\sqrt 8) = \mathbb{Q}(\sqrt 2)$ ve bileşik cisim, derecesi 2 olan $\mathbb{Q}(\sqrt 2)$'dir.
:::

::: answer chk:fext-finite-algebraic
1. $\sqrt 3$ ve $\sqrt[4]{5}$ elemanlarının dereceleri 2 ve 4'tür. Bu yüzden @thm:fext-algebraic-subfield gereğince derece en çok 8'dir.
2. Evet. $\alpha^3 = 2 + \sqrt 5$ ise $(\alpha^3 - 2)^2 = 5$ olur, yani $\alpha$, $x^6 - 4x^3 - 1$'in köküdür.
3. Evet: bu küme $\overline{\mathbb{Q}} \cap \mathbb{R}$'dir, yani $\mathbb{C}$'nin iki alt cisminin kesişimidir. $\mathbb{Q}$ üzerinde sonlu değildir, çünkü her $n$ için $n$ dereceli $\sqrt[n]{2}$ elemanını içerir. Bu, @pit:fext-algebraic-not-finite içindeki durumun aynısıdır.
:::

## Alıştırmalar

::: solution exr:fext-sqrt5-i
$\mathbb{Q}(\sqrt 5)$ cisminin derecesi 2'dir ve gerçek sayılardan oluşur. Bu yüzden $i \notin \mathbb{Q}(\sqrt 5)$ ve $x^2 + 1$ onun üzerinde indirgenemezdir. Kule yasası derece 4'ü verir ve taban $1, \sqrt 5, i, i\sqrt 5$'tir. Derecesi 2 olan üç ara cisim $\mathbb{Q}(\sqrt 5)$, $\mathbb{Q}(i)$ ve $\mathbb{Q}(i\sqrt 5) = \mathbb{Q}(\sqrt{-5})$'tir.
:::

::: solution exr:fext-minpoly-1-sqrt3
$\alpha = 1 + \sqrt 3$ için $(\alpha - 1)^2 = 3$ eşitliği $\alpha^2 - 2\alpha - 2 = 0$ verir. $\alpha$ irrasyonel olduğu için $x^2 - 2x - 2$ polinomunun rasyonel kökü yoktur, yani bu polinom minimal polinomdur. $\beta = (1 + \sqrt 3)/2$ için $(2\beta - 1)^2 = 3$ eşitliği $\beta^2 - \beta - \tfrac12 = 0$ verir, bu yüzden $m_\beta = x^2 - x - \tfrac12$. $\mathbb{Q}(\sqrt 3)$ üzerinde $1 + \sqrt 3$ elemanı cismin içindedir, bu yüzden minimal polinomu $x - 1 - \sqrt 3$'tür.
:::

::: solution exr:fext-inverse-2-sqrt3
$1/(2 + \sqrt 3) = (2 - \sqrt 3)/(4 - 3) = 2 - \sqrt 3$ ve $1/(1 - 2\sqrt 3) = (1 + 2\sqrt 3)/(1 - 12) = -\tfrac{1}{11} - \tfrac{2}{11}\sqrt 3$. Paydalar olan $1$ ve $-11$, $N(2 + \sqrt 3) = 4 - 3$ ve $N(1 - 2\sqrt 3) = 1 - 12$ normlarıdır.
:::

::: solution exr:fext-sqrt6-sqrt3
Rasyonel $a$ ve $b$ için $(a + b\sqrt 6)^2 = 2$ olduğunu varsayın. O zaman $a^2 + 6b^2 + 2ab\sqrt 6 = 2$ olur. $\sqrt 6$ irrasyonel olduğu için $ab = 0$ çıkar. $b = 0$ ise $a^2 = 2$ olur. $a = 0$ ise $6b^2 = 2$ ve $(3b)^2 = 3$ olur. İkisi de olanaksızdır. $\sqrt 3$ ile aynı hesap $a^2 = 2$ ya da $3b^2 = 2$ verir, yani $(3b)^2 = 6$, bu da yine olanaksızdır. Demek ki $\mathbb{Q}(\sqrt 2)$, öbür ikisinden farklıdır. $\mathbb{Q}(\sqrt 3) = \mathbb{Q}(\sqrt 6)$ olsaydı $\sqrt 2 = \sqrt 6/\sqrt 3$ onun içinde olurdu, ilk adım bunu dışarıda bırakmıştı.
:::

::: solution exr:fext-pi-ring
$1/\pi = f(\pi)$ olduğunu varsayın. O zaman $\pi f(\pi) - 1 = 0$ olur, yani $\pi$, $xf(x) - 1$ polinomunun köküdür. Sabit terimi $-1$ olduğu için bu polinom sıfır değildir. Bu, $\pi$'nin aşkın olmasıyla çelişir. Demek ki $1/\pi \in \mathbb{Q}(\pi)$ elemanı $\mathbb{Q}[\pi]$ içinde değildir.
:::

::: solution exr:fext-sqrt23-minpoly
1. @prop:fext-sqrt2-sqrt3 gereğince $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve bunun derecesi 4'tür. @thm:fext-degree-minpoly gereğince minimal polinomun derecesi 4'tür. Monik $x^4 - 10x^2 + 1$ polinomunun kökü $\sqrt 2 + \sqrt 3$'tür ve derecesi 4'tür, yani minimal polinom budur.
2. Rasyonel bir kök, 1'i bölen bir tam sayı olurdu ve $f(\pm 1) = -8 \neq 0$. $\mathbb{Z}[x]$ içinde $f = (x^2 + ax + b)(x^2 + cx + d)$ olduğunu varsayın. $x^3$ katsayısı $c = -a$ verir ve $bd = 1$ eşitliği $b = d = \pm 1$ verir. $x$ katsayısı $a(d - b) = 0$'dır ve $x^2$ katsayısı $b + d - a^2 = -10$'dur. Bu yüzden $a^2 = 10 \pm 2$, yani 12 ya da 8 olur ve ikisi de kare değildir.

$\mathbb{Q}(\sqrt 2)$ üzerinde $f = (x^2 - 1)^2 - 8x^2 = (x^2 - 2\sqrt 2x - 1)(x^2 + 2\sqrt 2x - 1)$.
:::

::: solution exr:fext-sqrt2-sqrt3-not-iso
Bir halka homomorfizması $\varphi$, $1$'i sabit bırakır, bu yüzden her rasyonel sayıyı da sabit bırakır. O zaman $\varphi(\sqrt 2)^2 = \varphi(2) = 2$ olur, yani $\varphi(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$ içinde 2'nin bir karekökü olur. @exr:fext-sqrt6-sqrt3 gereğince böyle bir sayı yoktur.
:::

::: solution exr:fext-cbrt2-sqrt2
Cisim, dereceleri 3 ve 2 olan $\mathbb{Q}(\sqrt[3]{2})$ ve $\mathbb{Q}(\sqrt 2)$ cisimlerini içerir. Bu yüzden @prop:fext-compositum-degree gereğince derecesi 6'dır. $\rho = \sqrt[6]{2}$ olsun. O zaman $\rho^2 = \sqrt[3]{2}$ ve $\rho^3 = \sqrt 2$ olur, tersine $\rho = \sqrt 2/\sqrt[3]{2}$. Yani iki cisim eşittir. $\rho$'nun minimal polinomu $x^6 - 2$'dir ve $p = 2$ için Eisenstein ölçütüyle indirgenemezdir. Derecenin 6 olması bunu doğrular.
:::

::: solution exr:fext-norm-cubic
Görüntüler $\beta \cdot 1 = a + b\theta + c\theta^2$, $\beta\theta = 2c + a\theta + b\theta^2$ ve $\beta\theta^2 = 2b + 2c\theta + a\theta^2$'dir. Bu yüzden
$$ \mu_\beta = \begin{pmatrix} a & 2c & 2b \\ b & a & 2c \\ c & b & a \end{pmatrix}, $$
ve izi $3a$'dır. İlk satıra göre açınca şu bulunur:
$$ a(a^2 - 2bc) - 2c(ab - 2c^2) + 2b(b^2 - ac) = a^3 + 2b^3 + 4c^3 - 6abc . $$
$1 + \theta$ için bu $1 + 2 = 3$, $1 + \theta + \theta^2$ için $1 + 2 + 4 - 6 = 1$ eder. @eq:fext-cbrt-inverse gereğince $(1 + \theta + \theta^2)(\theta - 1) = 1$ olur. Bu yüzden iki normun çarpımı $N(1) = 1$'dir ve $N(\theta - 1) = -1 + 2 = 1$.
:::

::: solution exr:fext-norm-conjugates
1. Çarpanları ikişer ikişer gruplayın: $(x - \sqrt 2 - \sqrt 3)(x + \sqrt 2 + \sqrt 3) = x^2 - 5 - 2\sqrt 6$ ve $(x - \sqrt 2 + \sqrt 3)(x + \sqrt 2 - \sqrt 3) = x^2 - 5 + 2\sqrt 6$. Çarpımları $(x^2 - 5)^2 - 24 = x^4 - 10x^2 + 1$'dir.
2. $\mathbb{C}$ üzerinde $m_\alpha = \prod (x - \alpha_i)$. Sabit terimi $(-1)^n\alpha_1 \cdots \alpha_n$ ve $x^{n-1}$ katsayısı $-(\alpha_1 + \dots + \alpha_n)$'dir. @prop:fext-norm-multiplicative içindeki 4. kural iki formülü de verir.
3. $\theta = \sqrt 2 + \sqrt 3$ için $1 + \theta$ elemanı $\mathbb{Q}(\sqrt 2, \sqrt 3)$'ü üretir ve minimal polinomu, kökleri $1 \pm \sqrt 2 \pm \sqrt 3$ olan $m_\theta(x - 1)$'dir. 2. madde gereğince normu bu köklerin çarpımıdır ve bu çarpım $m_\theta(-1) = 1 - 10 + 1 = -8$'dir.
:::

::: solution exr:fext-sqrt2-cbrt3-minpoly
$r = \sqrt 2$ ve $c = \sqrt[3]{3}$ yazın. O zaman $r^2 = 2$ ve $c^3 = 3$ olur. $1, c, c^2, r, rc, rc^2$ tabanında $\gamma = r + c$ elemanının kuvvetleri şöyledir:

| kuvvet | $1$ | $c$ | $c^2$ | $r$ | $rc$ | $rc^2$ |
|---|---|---|---|---|---|---|
| $\gamma^0$ | 1 | 0 | 0 | 0 | 0 | 0 |
| $\gamma^1$ | 0 | 1 | 0 | 1 | 0 | 0 |
| $\gamma^2$ | 2 | 0 | 1 | 0 | 2 | 0 |
| $\gamma^3$ | 3 | 6 | 0 | 2 | 0 | 3 |
| $\gamma^4$ | 4 | 3 | 12 | 12 | 8 | 0 |
| $\gamma^5$ | 60 | 20 | 3 | 4 | 15 | 20 |
| $\gamma^6$ | 17 | 90 | 60 | 120 | 24 | 18 |

İlk altı satır bağımsızdır, çünkü $\gamma$'nın derecesi 6'dır (@ex:fext-sqrt2-cbrt3). Son satır $6\gamma^4 + 6\gamma^3 - 12\gamma^2 + 36\gamma - 1$'dir: ilk sütunda $24 + 18 - 24 - 1 = 17$ olur ve öbür sütunlar da aynı biçimde tutar. Bu yüzden $m_\gamma = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1$. O zaman $N(\gamma) = m_\gamma(0) = 1$ ve $m_\gamma$ içinde $x^5$ terimi olmadığı için $\operatorname{Tr}(\gamma) = 0$. Paketin `TestSqrt2PlusCbrt3` testi polinomu kontrol eder.
:::

::: solution exr:fext-lean-tower
Hedefi önce sağdan sola okunan kule yasasıyla, sonra da iki hipotezle yeniden yazın:

```lean
example (F K L : Type*) [Field F] [Field K] [Field L] [Algebra F K] [Algebra K L] [Algebra F L]
    [IsScalarTower F K L] (h1 : Module.finrank F K = 2) (h2 : Module.finrank K L = 3) :
    Module.finrank F L = 6 := by
  rw [← Module.finrank_mul_finrank F K L, h1, h2]
```

Hedef `2 * 3 = 6` olur ve `rw` bunu hesaplayarak kapatır. Bu önerme, $K = \mathbb{Q}(\sqrt 2)$ ile @ex:fext-sqrt2-cbrt3 örneğini ve @ex:fext-cbrt2-omega örneğindeki $\mathbb{Q}(\omega)$ üzerinden geçen kuleyi kapsar. Mathlib'de `finrank`, sonsuz boyutlu bir uzay için 0'dır. Bu yüzden hipotezler adımların sonlu olduğunu da söyler.
:::

::: solution exr:fext-simple-structure-direct
1. Her $f(\alpha)$, $r(\alpha)$'ya eşittir; burada $r$, $f$'nin $m$ ile bölümünden kalandır ve derecesi $n$'den küçüktür. Bu yüzden $i < n$ için $\alpha^i$ elemanları gerer. $\sum_{i<n} c_i\alpha^i = 0$ biçiminde bir bağımlılık, derecesi $n$'den küçük ve kökü $\alpha$ olan bir polinomdur. $m$'nin minimalliği gereğince bu polinom sıfırdır.
2. $f(\alpha) \neq 0$ olsun. O zaman $m \nmid f$ olur ve $m$ indirgenemez olduğu için $\gcd(m, f) = 1$. Bu yüzden bazı $s, t \in K[x]$ için $sm + tf = 1$ olur ve $t(\alpha)f(\alpha) = 1$.
3. 2\. madde gereğince $K[\alpha]$, $K$'yi ve $\alpha$'yı içeren bir cisimdir, bu yüzden $K(\alpha) \subseteq K[\alpha]$. Öbür kapsama da doğrudur, çünkü $K$'yi ve $\alpha$'yı içeren bir cisim her $f(\alpha)$'yı içerir. 1. madde gereğince $[K(\alpha) : K] = n$.
:::

::: solution exr:fext-sum-module
1. $\alpha \cdot \alpha^i\beta^j = \alpha^{i+1}\beta^j$. $i + 1 < d$ için bu, listedeki bir çarpımdır. $i + 1 = d$ için $m_\alpha(\alpha) = 0$ eşitliğiyle $\alpha^d$'yı $1, \dots, \alpha^{d-1}$ elemanlarının bir bileşimi olarak yazın. Aynısı $\beta$ için de işler.
2. $\gamma V = (\alpha + \beta)V \subseteq \alpha V + \beta V \subseteq V$. Bu yüzden $v \mapsto \gamma v$, boyutu en çok $de$ olan $V$'nin bir doğrusal dönüşümüdür.
3. Cayley-Hamilton teoremi gereğince $V$ üzerinde $\chi(\mu_\gamma) = 0$ olur. Şimdi $\chi(\mu_\gamma) = \mu_{\chi(\gamma)}$ ve bunu $1 \in V$ elemanına uygulamak $\chi(\gamma) = 0$ verir. $\chi$ polinomu monik olduğu için sıfır değildir.
4. Burada $V = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve taban $1, \sqrt 2, \sqrt 3, \sqrt 6$'dır. @prop:fext-operator-minpoly gereğince $\chi$, $\mu_\gamma$'nın $\mathbb{Q}(\gamma)$ üzerindeki karakteristik polinomudur ve bu $m_\gamma = x^4 - 10x^2 + 1$'dir.
:::

::: solution exr:fext-prime-degree
1. $E$ bir ara cisimse $[E : K]$, $p$'yi böler, yani 1 ya da $p$'dir. Birinci durumda $E = K$ olur. İkincisinde $[L : E] = 1$ ve $E = L$ olur.
2. $K(\alpha)$ bir ara cisimdir ve $K$'den farklıdır, bu yüzden $L$'dir.
3. $E$ içinde $x^3 - 2$'nin bir kökü $\alpha$ olsaydı, $x^3 - 2$ indirgenemez olduğu için $\alpha$'nın $\mathbb{Q}$ üzerindeki derecesi 3 olurdu. O zaman 3, $[E : \mathbb{Q}] = 2$ değerini bölerdi.
:::

::: solution exr:fext-norm-tower
1. Tabanı $e_1\ell_1, \dots, e_s\ell_1, e_1\ell_2, \dots, e_s\ell_r$ olarak sıralayın. $a_{ki} \in K$ için $\beta e_i = \sum_k a_{ki}e_k$ ise $\beta e_i\ell_j = \sum_k a_{ki}e_k\ell_j$ olur. Yani $j$. bloğun vektörleri, aynı bloğun bileşimlerine gider ve matris, $\beta$'nın $E$ üzerindeki $A = (a_{ki})$ matrisidir.
2. Matris, $A$'nın $r$ kopyasından oluşan bir blok köşegen matristir. Determinantı $(\det A)^r$ ve izi $r\operatorname{tr} A$'dır.
3. $N_{\mathbb{Q}(\sqrt 2)/\mathbb{Q}}(\sqrt 2) = 0^2 - 2 \cdot 1^2 = -2$ ve 2. madde gereğince $r = 2$ ile $N_{\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}}(\sqrt 2) = (-2)^2 = 4$. $\mathbb{Q}(\sqrt 2)$'den kendisine giden dönüşümde $\sqrt 2$'nin matrisi $1 \times 1$ boyutlu $(\sqrt 2)$ matrisidir.
:::

::: solution exr:fext-quadratic
1. $\beta \in L \setminus K$ alın. O zaman $L = K(\beta)$ ve $m_\beta = x^2 + bx + c$. $\alpha = \beta + b/2$ koyun, bunun için $2 \neq 0$ gerekir. O zaman $\alpha^2 = b^2/4 - c = d \in K$ ve $L = K(\alpha)$. $e \in K$ için $d = e^2$ ise $\alpha = \pm e \in K$ olur, bu yanlıştır.
2. $d/d' = e^2$ ise $\sqrt d = \pm e\sqrt{d'}$ olur ve cisimler eşittir. Tersine $\sqrt d = u + v\sqrt{d'}$ olsun. Karesini almak $d = u^2 + v^2d' + 2uv\sqrt{d'}$ verir, bu yüzden $uv = 0$. $v = 0$ ise $d = u^2$ bir kare olur, bu yanlıştır. Demek ki $u = 0$ ve $d/d' = v^2$.
3. Karakteristiği 2 olan bir cisimde $(a + b)^2 = a^2 + b^2$ olur, bu yüzden $x \mapsto x^2$ dönüşümü $\mathbb{F}_4$ üzerinde birebirdir. $0$ ve $1$'in kareleri $0$ ve $1$'dir. Bu yüzden $\mathbb{F}_4 \setminus \mathbb{F}_2$ içindeki hiçbir elemanın karesi $\mathbb{F}_2$ içinde değildir.
:::

::: solution exr:fext-kronecker
1. @thm:fext-simple-structure gereğince, $x^3 - 2$'nin her $\rho$ kökü için $t \mapsto \rho$ dönüşümüyle $\mathbb{Q}[x]/(x^3 - 2) \cong \mathbb{Q}(\rho)$ olur. $L_0 \to \mathbb{C}$ bir homomorfizması $\mathbb{Q}$'yu sabit bırakır, bu yüzden $t$'nin görüntüsüyle belirlenir ve bu görüntü $x^3 - 2$'nin bir köküdür. Üç kök vardır.
2. Her $\mathbb{Q}(\omega^k\sqrt[3]{2})$ cismi, 1. maddedeki dönüşümlerden birinin görüntüsüdür, bu yüzden $L_0$'a izomorftur. Yalnızca $\sqrt[3]{2}$ gerçektir ve $\mathbb{Q}(\omega\sqrt[3]{2})$, $\mathbb{R}$ içinde değildir.
3. $L_0$ içinde bir kök, $L_0$ içinde derecesi 2 olan bir cisim üretirdi ve 2, 3'ü bölmez. Bu yüzden $x^2 + x + 1$, $L_0$ üzerinde indirgenemezdir ve $L_0[y]/(y^2 + y + 1)$, $L_0$ üzerinde derecesi 2 olan, yani $\mathbb{Q}$ üzerinde derecesi 6 olan bir cisimdir. Bu cisimde $y$'nin sınıfı $s$ ise $t$, $st$ ve $s^2t$ sınıflarının üçü de $x^3 - 2$'nin köküdür.
:::

::: solution exr:fext-steinitz
1. $K$ sonsuzdur ve ara cisimlerin sayısı sonludur, bu yüzden bazı $c \neq c'$ için $K(\alpha + c\beta) = K(\alpha + c'\beta) = E$ olur. O zaman $E$, $(\alpha + c\beta) - (\alpha + c'\beta) = (c - c')\beta$ elemanını, dolayısıyla $\beta$'yı, sonra da $\alpha = (\alpha + c\beta) - c\beta$ elemanını içerir. Yani $E = L$.
2. Sonlu bir $L/K$ genişlemesi, bir tabanla $K(\alpha_1, \dots, \alpha_r)$ biçimindedir. Her $K(\alpha_1, \dots, \alpha_i)$ bir ara cisimdir, bu yüzden onun da sonlu sayıda ara cismi vardır. Tümevarımla $K(\alpha_1, \dots, \alpha_{r-1}) = K(\theta')$ olur ve 1. maddeyi $K(\theta', \alpha_r)$ cismine uygulamak $\theta$'yı verir.
3. $c = 1$ işler. Paketin `TestOmega` testi, $\sqrt[3]{2} + \omega$ elemanının minimal polinomunun derecesinin 6 olduğunu bulur. Bu yüzden $\mathbb{Q}(\sqrt[3]{2} + \omega)$ cisminin derecesi 6'dır ve cismin tamamıdır.
:::
