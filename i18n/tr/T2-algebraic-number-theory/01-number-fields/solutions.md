---
title: "Çözümler"
source: content/T2-algebraic-number-theory/01-number-fields/solutions.md
source_hash: "2d170fe0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nfld-opening
1. $(3 + \sqrt{-26})^3 = 27 + 27\sqrt{-26} - 9 \cdot 26 - 26\sqrt{-26} = -207 + \sqrt{-26}$. Normu $207^2 + 26 = 35^3$'tür, dolayısıyla $x = 35$, $y = \pm 207$ verir.
2. $35 = 5 \cdot 7 = (3 + \sqrt{-26})(3 - \sqrt{-26})$. Dört sayının normları $25$, $49$, $35$ ve $35$'tir. Bunlardan birinin, ne bir birim ne de onunla ilişkili olan bir çarpanının normu $5$ ya da $7$'dir. Ama $a^2 + 26b^2$ yalnızca $0, 1, 4, 9, 16, 25, 26, \dots$ değerlerini alır ve hiçbir zaman $5$ ya da $7$ değildir. Demek ki dördü de indirgenemezdir.
3. $a^2 + cb^2 = 3$ olmasına ihtiyacımız vardır. $b = 0$ ile bu olanaksızdır. Demek ki $c \leq 3$'tür; $c = 2$, $1 + 2$ ile, $c = 3$ ise $0 + 3$ ile olur. $c = 1$ için $a^2 + b^2 = 3$ gerekirdi, bunun çözümü yoktur. Cevap $c = 2$ ve $c = 3$'tür.
:::

::: answer chk:nfld-fields
1. Hayır. $\sqrt 2$'nin derecesi $2$'dir ve bunun $3$'ü bölmesi gerekirdi.
2. $\theta^5 = \theta^3\theta^2 = 2\theta^2$. $\theta^3 = 2$'den $\theta^{-1} = \theta^2/2$ elde ederiz.
3. $u = 2 \cdot 1$ olduğundan $1$ ve $u = 2$'nin vektörleri bağımlıdır. Demek ki $k = 1$'dir ve algoritma $x - 2$ döndürür.
:::

::: answer chk:nfld-integers
1. $\sqrt 7/2$'nin minimal polinomu $x^2 - \tfrac74$'tür, dolayısıyla bir tam sayı değildir. $(3 + \sqrt{-7})/2$, $x^2 - 3x + 4$'ün bir köküdür, dolayısıyla bir tam sayıdır. $(1 + i)/\sqrt 2$'nin karesi $i$'dir, dolayısıyla $x^4 + 1$'in bir köküdür ve bir tam sayıdır.
2. $(1 + \sqrt{-5})(1 - \sqrt{-5}) = 6$ idealin içindedir.
3. $b\theta^2 = (b\theta)\theta = (b + 3)\theta = b\theta + 3\theta = 3 + 3\theta + b$.
:::

::: answer chk:nfld-embeddings
1. Eşlenikler $1 + \sqrt 2$ ve $1 - \sqrt 2$'dir. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde dört $\sigma_i(1 + \sqrt 2)$ sayısı, her biri iki kez olmak üzere, aynı iki eşleniktir.
2. Cismin derecesi $4$'tür ve $i$'nin gerçek bir görüntüsü yoktur. Demek ki $r_1 = 0$ ve imza $(0, 2)$'dir.
3. $r_1 + 2r_2 = 5$ eşitliği $(5, 0)$, $(3, 1)$ ve $(1, 2)$'yi verir.
:::

::: answer chk:nfld-basis
1. Hayır. $\gamma = (\sqrt 2 + \sqrt 6)/2$'nin karesi $2 + \sqrt 3$'tür, dolayısıyla $\gamma$, $x^4 - 4x^2 + 1$'in bir köküdür ve bir tam sayıdır. Listeye göre koordinatları $0, \tfrac12, 0, \tfrac12$'dir ve bunların bazıları $\mathbb{Z}$'nin içinde değildir.
2. Grup olarak $\mathcal{O}_K \cong \mathbb{Z}^3$'tür, dolayısıyla bölüm halkasının $2^3 = 8$ elemanı vardır.
3. $1, a + bi$'yi $1, i$ tabanında yazan matrisin determinantı $b$'dir. Demek ki $b = \pm 1$'dir ve $a$ herhangi bir tam sayıdır.
:::

::: answer chk:nfld-house
1. $\gamma = (1 + \sqrt 5)/2$'nin eşlenikleri $\gamma$ ve $(1 - \sqrt 5)/2 = -1/\gamma$'dır. Demek ki ev $\gamma$'dır. $1/\gamma$'nın eşlenikleri $1/\gamma$ ve $-\gamma$'dır, dolayısıyla onun evi de $\gamma$'dır.
2. Sınır $\lvert a_1 \rvert \leq 3/2$'dir, dolayısıyla liste $x - 1$, $x$, $x + 1$'dir. Hepsi testi geçer ve algoritma $1, 0, -1$ döndürür.
3. Hayır. $\alpha$ ile eşleniğinin toplamı $\tfrac12$, çarpımı ise $1$'dir. $x^2 - \tfrac12x + 1$ minimal polinomu $\mathbb{Z}[x]$'in içinde değildir, dolayısıyla $\alpha$ bir tam sayı değildir, oysa her birim kök bir tam sayıdır.
:::

::: answer chk:nfld-roots-of-unity
1. $\varphi(m)$, $4$'ü bölmelidir. Mertebeler $1, 2, 3, 4, 5, 6, 8, 10, 12$'dir.
2. İlk cevap gereğince $w_K$'nin olanaklı çift değerleri $2, 4, 6, 8, 10, 12$'dir. $i \notin K$ olduğundan $4 \nmid w_K$ ve $\sqrt{-3} \notin K$ olduğundan $3 \nmid w_K$ olur. $\zeta_5 \notin K$ olduğundan $5 \nmid w_K$ olur. Demek ki $w_K = 2$'dir.
3. $9$ tek sayıdır, dolayısıyla $w_K = 18$'dir.
:::

## Alıştırmalar

::: solution exr:nfld-golden
$\alpha = (1 + \sqrt 5)/2$ olsun. Eşleniğiyle toplamı ve çarpımı $1$ ve $(1 - 5)/4 = -1$'dir, dolayısıyla $\alpha$, $x^2 - x - 1$'in bir köküdür. İrrasyoneldir, dolayısıyla bu onun minimal polinomudur ve $\alpha$ bir tam sayıdır. $\beta = (1 + \sqrt 3)/2$ için toplam $1$, çarpım ise $(1 - 3)/4 = -\tfrac12$'dir. $x^2 - x - \tfrac12$ minimal polinomunun, $\mathbb{Z}$'nin içinde olmayan bir katsayısı vardır, dolayısıyla @prop:nfld-minimal-polynomial gereğince $\beta$ bir tam sayı değildir.
:::

::: solution exr:nfld-inverse
$\theta = \sqrt[3]{2}$ olsun. $x^3 + 1 = (x + 1)(x^2 - x + 1)$ ve $\theta^3 = 2$'den $(1 + \theta)(1 - \theta + \theta^2) = 3$ elde ederiz. Demek ki ters $\tfrac13 - \tfrac13\sqrt[3]{2} + \tfrac13\sqrt[3]{4}$'tür.
:::

::: solution exr:nfld-signature-fourth
$x^4 - 2$ polinomu $2$'de Eisenstein ölçütü gereğince indirgenemezdir. Kökleri $\pm\sqrt[4]{2}$ ve $\pm i\sqrt[4]{2}$'dir. Demek ki gömmeler $\theta = \sqrt[4]{2}$'yi bu dört sayıya gönderir, yani $k = 0, 1, 2, 3$ için $u(\theta) \mapsto u(i^k\theta)$'dır. İki kök gerçektir, öteki ikisi ise bir karmaşık çifttir. İmza $(2, 1)$'dir.
:::

::: solution exr:nfld-norm-six
$-2 \equiv 2 \pmod 4$ olduğundan tam sayılar, normu $a^2 + 2b^2$ olan $a + b\sqrt{-2}$ sayılarıdır. $b = 0$ için $a^2 \leq 6$, dolayısıyla $a = 0, \pm 1, \pm 2$ gerekir. $b = \pm 1$ için $a^2 \leq 4$, dolayısıyla yine $a = 0, \pm 1, \pm 2$ gerekir. $\lvert b \rvert \geq 2$ için norm en az $8$'dir. Demek ki $15$ sayı vardır. $0$ normu bir kez, $1$, $2$ ve $4$ normlarının her biri iki kez, $3$ ve $6$ normlarının her biri ise dört kez ortaya çıkar. Düzlemde bunlar, yarıçapı $\sqrt 6$ olan çemberin içinde, beşer noktalı üç satır oluşturur.
:::

::: solution exr:nfld-minpoly
1. $c$, $m_\alpha$'nın en sade biçimde yazılmış katsayılarının en küçük ortak paydası olsun. O zaman $cm_\alpha \in \mathbb{Z}[x]$ olur. Bir $p$ asalının onun bütün katsayılarını böldüğünü varsayalım. O zaman $p$, $c$ baş katsayısını böler ve $(c/p)m_\alpha$, $\mathbb{Z}[x]$'in içindedir; bu, $c$'nin seçimiyle çelişir. Demek ki $cm_\alpha$ ilkeldir. $g$ ve $m_\alpha$ monik olduğundan $h$ polinomu da moniktir ve aynı argüman $e$'yi verir.
2. Gauss lemması gereğince $(cm_\alpha)(eh) = ce \cdot g$ ilkeldir. Ama $g \in \mathbb{Z}[x]$ olduğundan $ce$, $ce \cdot g$'nin bütün katsayılarını böler. Demek ki $ce = 1$ ve $c = 1$, yani $m_\alpha \in \mathbb{Z}[x]$ olur. Önermenin öteki yönü tanımdır.
:::

::: solution exr:nfld-square-root
1. $u$, $\mathcal{O}_K$ üzerindeki monik $x^2 - a$ polinomunun bir köküdür, dolayısıyla $\mathcal{O}_K$ üzerinde tamdır. $K$ yerine $K(u)$ cismi için @prop:nfld-fractions önermesinin 3. maddesi gereğince bir tam sayıdır: $a$, $\mathcal{O}_{K(u)}$'nun içindedir.
2. $u^2 - 1 = \sqrt 2$, dolayısıyla $(u^2 - 1)^2 = 2$ olur ve $u$, $x^4 - 2x^2 - 1$'in bir köküdür. Kökler $x^2 = 1 \pm \sqrt 2$'yi sağlar. $+$ işareti için gerçek ve irrasyoneldirler, $-$ işareti için gerçek değildirler, dolayısıyla $\mathbb{Q}$ üzerinde doğrusal bir çarpan yoktur. İkinci dereceden bir çarpan ya karmaşık çifti ya da iki gerçek kökü içerir. Bu köklerin çarpımları $\sqrt 2 - 1$ ve $-1 - \sqrt 2$'dir, bunlar irrasyoneldir. Demek ki polinom indirgenemezdir. İmza $(2, 1)$'dir.
3. $u$, $a = u^2 \in \mathcal{O}_K$ olmak üzere $x^2 - a$'nın bir köküdür, dolayısıyla bu 1. maddedir. $2u$ için iddia yanlıştır: $u = \tfrac12$ için $2u = 1$'dir.
:::

::: solution exr:nfld-roots-sqrt2-i
$\zeta_8 = (1 + i)/\sqrt 2$ sayısı $K = \mathbb{Q}(\sqrt 2, i)$'nin içindedir. Ayrıca $\zeta_8^2 = i$ ve $\zeta_8 + \zeta_8^{-1} = \sqrt 2$'dir, dolayısıyla $K = \mathbb{Q}(\zeta_8)$ olur. @ex:nfld-cyclotomic-w gereğince $w_K = 8$'dir ve birim kökler $\zeta_8$'in kuvvetleri, yani $\pm 1$, $\pm i$ ve $(\pm 1 \pm i)/\sqrt 2$'dir.
:::

::: solution exr:nfld-infinitely-many-primes
1. $\mathfrak{p}$ sıfırdan farklı bir asal ideal olsun. @prop:nfld-fractions gereğince pozitif bir $m$ tam sayısı içerir ve $m \neq 1$'dir. İdeal asaldır, dolayısıyla $m$'nin bir $p$ asal çarpanını içerir. İkinci bir $q$ asal sayısını içerseydi $1 = sp + tq$'yu içerirdi.
2. $\mathbb{Z} \subseteq \mathcal{O}_K$ genişlemesi tamdır. Her $p$ asal sayısı için $\mathcal{O}_K$'nin $\mathfrak{p} \cap \mathbb{Z} = (p)$ olan bir $\mathfrak{p}$ asal ideali vardır. Farklı $p$'ler farklı idealler verir ve sonsuz sayıda asal sayı vardır.
3. $\mathcal{O}_K/\mathfrak{p}$ bir tamlık bölgesidir ve @cor:nfld-ideal-rank gereğince sonludur. Sonlu bir tamlık bölgesinde $a \neq 0$ ile çarpma birebirdir, dolayısıyla örtendir ve $a$'nın bir tersi vardır. Demek ki bölüm halkası bir cisimdir.
:::

::: solution exr:nfld-subring
1. $\alpha \in S$ olsun. O zaman $\mathbb{Z}[\alpha] \subseteq S$'dir ve $S$, $K$'nin sonlu üreteçli bir $\mathbb{Z}$-modülü olan bir alt halkasıdır. A7, @thm:intx-integral-criteria gereğince $\alpha$, $\mathbb{Z}$ üzerinde tamdır. $\mathcal{O}_K$ halkasının kendisi @thm:nfld-integral-basis gereğince sonlu üreteçlidir, dolayısıyla böyle halkaların en büyüğüdür.
2. $a_1/2^{k_1}, \dots, a_r/2^{k_r}$, $\mathbb{Z}[\tfrac12]$'nin elemanları olsun ve $k$, $k_i$'lerin en büyüğü olsun. Bunların tam sayı katsayılı her toplamı $2^{-k}\mathbb{Z}$'nin içindedir. $2^{-k-1}$ sayısı ise onun içinde değildir.
:::

::: solution exr:nfld-denominator
1. $c\alpha^d + c_1\alpha^{d-1} + \dots + c_d = 0$'ı $c^{d-1}$ ile çarpın. Bu, $(c\alpha)^d + c_1(c\alpha)^{d-1} + cc_2(c\alpha)^{d-2} + \dots + c^{d-1}c_d = 0$ verir; bu, katsayıları tam sayı olan monik bir denklemdir.
2. $k\alpha$'yı bir cebirsel tam sayı yapan $k$ tam sayıları $\mathbb{Z}$'nin bir idealini oluşturur, çünkü $\mathcal{O}_K$ bir halkadır. Onu $m$ üretir ve $c$'yi içerir, dolayısıyla $m \mid c$ olur. $\alpha$'nın minimal polinomu, $b_i = c_i/c$ olmak üzere $m_\alpha = x^d + b_1x^{d-1} + \dots + b_d$'dir. $m\alpha$'nınkinin katsayıları $m^ib_i$'dir ve bunlar @prop:nfld-minimal-polynomial gereğince $\mathbb{Z}$'nin içindedir. Demek ki $m^db_i = m^{d-i}m^ib_i \in \mathbb{Z}$, yani her $i$ için $c \mid m^dc_i$ olur. $c, c_1, \dots, c_d$ sayılarının en büyük ortak böleni $1$'dir, dolayısıyla $1$ onların bir bileşimidir ve $c \mid m^d$ olur.
3. İlkel polinom $8x^2 - 1$'dir, dolayısıyla $c = 8$'dir. $m\alpha = m/\sqrt 8$ sayısının karesi $m^2/8$'dir ve bu sayı ancak ve ancak $8 \mid m^2$ ise bir tam sayıdır. Demek ki $m = 4$ ve $4\alpha = \sqrt 2$'dir. Burada $4 \mid 8$ ve $8 \mid 16$ olur.
:::

::: solution exr:nfld-roots-of-unity
1. $k \geq 1$ olan bir $p^k$ asal kuvveti için $\varphi(p^k)^2/p^k = p^{k-2}(p - 1)^2$ olur. Tek sayı olan $p$ için bu en az $(p - 1)^2/p > 1$'dir. $p = 2$ için $2^{k-2}$'dir; bu, $k \geq 2$ için en az $1$'dir ve $k = 1$ için $\tfrac12$'dir. $\varphi(m)^2$ de $m$ de çarpımsaldır, dolayısıyla $\varphi(m)^2/m \geq \tfrac12$ olur.
2. $\zeta \in K$'nin mertebesi $m$ olsun. O zaman $\varphi(m) = [\mathbb{Q}(\zeta) : \mathbb{Q}]$, $n$'yi böler, dolayısıyla $\sqrt{m/2} \leq n$ ve $m \leq 2n^2$ olur. Demek ki $\mu_K$, sonlu sayıda $m$ için $x^m - 1$'in köklerinin kümesi içindedir ve sonludur. $K^\times$'in sonlu bir alt grubu olarak devirlidir (A3, @prop:fab-field-cyclic). Üretecinin mertebesi $w_K$'dir, dolayısıyla $w_K \leq 2n^2$ olur.
3. $w_K$ çift sayıdır ve $\varphi(w_K) \mid 4$'tür, dolayısıyla $w_K \in \{2, 4, 6, 8, 10, 12\}$ olur. $\mathbb{Q}(\zeta_8)$, $\mathbb{Q}(\zeta_{10})$ ve $\mathbb{Q}(\zeta_{12})$ cisimlerinin derecesi $4$'tür ve @ex:nfld-cyclotomic-w gereğince bunlar için sırasıyla $w_K = 8, 10, 12$'dir. Tümüyle gerçek $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismi için $w_K = 2$'dir. $\mathbb{Q}(i, \sqrt 5)$ ve $\mathbb{Q}(\sqrt{-3}, \sqrt 5)$ cisimleri için $w_K = 4$ ve $w_K = 6$'dır. Birincisi için $w_K$, $4$'ün bir katıdır, dolayısıyla $4$, $8$ ya da $12$'dir. $8$ ya da $12$ için cisim $\mathbb{Q}(\zeta_8)$ ya da $\mathbb{Q}(\zeta_{12})$ olurdu ve $\sqrt 2$'yi ya da $\sqrt 3$'ü içerirdi. $\mathbb{Q}(i, \sqrt 5)$'teki gerçek sayılar $\mathbb{Q}(\sqrt 5)$ cismini oluşturur; bu cisim ikisini de içermez. İkincisi için $w_K$, $6$ ya da $12$'dir ve $12$ için cisim yine $\sqrt 3$'ü içerirdi.
:::

::: solution exr:nfld-two-cos
$\beta \in \mathbb{C}$, eşleniklerden biri olan bir $\alpha \in \mathbb{C}$ için $x^2 - \alpha x + 1$'in bir kökü olsun. O zaman $\beta \neq 0$'dır ve $\beta$, $\mathbb{Q}(\alpha)$'nın tam sayıları üzerinde tamdır, dolayısıyla bir cebirsel tam sayıdır. $L = \mathbb{Q}(\beta)$ olsun; $\alpha = \beta + 1/\beta$'yı içerir. $L$'nin bir $\sigma$ gömmesi için $\sigma(\beta)$ sayısı $x^2 - \sigma(\alpha)x + 1$'in bir köküdür ve $\sigma(\alpha)$, $\alpha$'nın bir eşleniğidir, dolayısıyla gerçektir ve $[-2, 2]$'nin içindedir. $\lvert \sigma(\alpha) \rvert < 2$ ise iki kök, çarpımı $1$ olan bir karmaşık çifttir, dolayısıyla mutlak değerleri $1$'dir. $\sigma(\alpha) = \pm 2$ ise her iki kök $\pm 1$'dir. Demek ki $\beta$'nın bütün eşleniklerinin mutlak değeri $1$'dir. @thm:nfld-kronecker gereğince $\beta$ bir birim köktür, $r \in \mathbb{Q}$ olmak üzere $\beta = e^{\pi ir}$'dir ve $\alpha = \beta + \overline{\beta} = 2\cos(r\pi)$ olur.

Tersine, $\beta = e^{\pi ir}$ olmak üzere $\alpha = 2\cos(r\pi) = \beta + \beta^{-1}$ olsun. İki terim de birim köktür, dolayısıyla $\alpha$ bir cebirsel tam sayıdır. $\mathbb{Q}(\beta)$'nın bir gömmesi $\beta$'yı bir $\eta$ birim köküne, $\alpha$'yı ise $\eta + \eta^{-1} = 2\operatorname{Re}\eta \in [-2, 2]$ sayısına gönderir.
:::

::: solution exr:nfld-plastic
1. Rasyonel bir kök $\pm 1$ olurdu, oysa $f(1) = f(-1) = -1$'dir. Demek ki kübik $f$ indirgenemezdir. $3x^2 - 1$ türevi $\pm 1/\sqrt 3$'te sıfırdır. Yerel maksimum $-1/\sqrt 3$'tedir ve değeri $\tfrac{2}{3\sqrt 3} - 1 < 0$'dır. Demek ki $f$, $(-\infty, 1/\sqrt 3]$ üzerinde negatiftir ve bundan sonra artar. Yalnız bir gerçek $\rho$ kökü vardır ve $f(1) = -1 < 0 < 5 = f(2)$, $1 < \rho < 2$ verir. Gerçekten de $\rho \approx 1.3247$'dir.
2. Öteki kökler bir $\eta, \overline{\eta}$ çiftidir. Üç kökün çarpımı $1$'dir, dolayısıyla $\lvert \eta \rvert^2 = 1/\rho < 1$ olur.
3. $t_k = \rho^k + \eta^k + \overline{\eta}^k$, $\mathbb{Q}(\rho)$'nun bir tam sayısının izidir, dolayısıyla $\mathbb{Z}$'nin içindedir (A7, @lem:intx-trace-integral). $\rho^k$'nin $t_k$'ye uzaklığı en çok $2\lvert \eta \rvert^k = 2\rho^{-k/2}$'dir ve $0$'a yakınsar.
:::

::: solution exr:nfld-resultant-sum
1. $\alpha_i$'ler ve $\beta_j$'ler $f$ ve $g$'nin kökleri olsun. A5, @prop:splf-resultant-sum gereğince $h(y) = \prod_{i,j}(y - \alpha_i - \beta_j)$ moniktir, derecesi $\deg f \cdot \deg g$'dir ve $\alpha + \beta$ onun bir köküdür. Katsayıları, $\alpha_i$'lerin ve $\beta_j$'lerin $\mathbb{Z}$ üzerindeki polinomlarıdır; $\alpha_i$'lere göre ve $\beta_j$'lere göre simetriktirler. Simetrik polinomlar teoremi $\mathbb{Z}$ halkası üzerinde geçerlidir (A5, @thm:splf-symmetric-fundamental). Demek ki her katsayı, $f$ ve $g$'nin katsayılarının $\mathbb{Z}$ üzerindeki bir polinomudur ve bunlar @prop:nfld-minimal-polynomial gereğince $\mathbb{Z}$'nin içindedir. Bu argüman $\mathcal{O}_K$'nin bir halka olduğunu kullanmaz.
2. $y = \sqrt 2 + \sqrt[3]{2}$ ise $(y - \sqrt 2)^3 = 2$, yani $y^3 + 6y - 2 = \sqrt 2(3y^2 + 2)$ olur. Bu denklemin, $\sqrt 2 \mapsto -\sqrt 2$ altındaki eşleniğiyle çarpımı $(y^3 + 6y - 2)^2 - 2(3y^2 + 2)^2 = 0$'dır. Demek ki şu geçerlidir:
$$ h(y) = y^6 - 6y^4 - 4y^3 + 12y^2 - 24y - 4 . $$
3. $\prod_{i,j}(y - \alpha_i\beta_j)$'yi alın. Moniktir ve $\alpha\beta$ onun bir köküdür. Katsayıları $\alpha_i$'lere göre ve $\beta_j$'lere göre simetriktir ve bunların $\mathbb{Z}$ üzerindeki polinomlarıdır, dolayısıyla 1. madde sözcüğü sözcüğüne uygulanır.
:::

::: solution exr:nfld-smallest-house
1. $x^n - 2$ polinomu Eisenstein ölçütü gereğince indirgenemezdir ve köklerinin mutlak değeri $2^{1/n}$'dir. Demek ki derecesi $n$ ve evi $2^{1/n} > 1$ olan bir tam sayı vardır. @thm:nfld-bounded gereğince derecesi $n$ ve evi en çok $2^{1/n}$ olan sonlu sayıda tam sayı vardır. Bunların $1$'den büyük evlerinin en küçüğü $M_n$'dir.
2. $n = 1$ için evler $0, 1, 2, \dots$'dir, dolayısıyla $M_1 = 2$'dir. $\alpha$'nın derecesi $2$, eşleniği $\alpha'$ ve evi $H > 1$ olsun. $\lvert \alpha\alpha' \rvert \geq 2$ ise $H^2 \geq 2$ olur. Değilse, sıfırdan farklı bir tam sayı olduğundan $\alpha\alpha' = \pm 1$ olur. Bir karmaşık çift için $\lvert \alpha \rvert^2 = 1$ olurdu, dolayısıyla $\alpha$ ve $\alpha'$ gerçektir ve mutlak değerleri $H$ ve $1/H$'dir. $\lvert \alpha + \alpha' \rvert$ rasyonel tam sayısı $H + 1/H$ ya da $H - 1/H$'dir. Birinci durumda $2$'den büyüktür, dolayısıyla en az $3$'tür ve $H > 2$ olur. İkinci durumda pozitiftir, dolayısıyla $H \geq 1 + 1/H$ ve $H \geq (1 + \sqrt 5)/2 > \sqrt 2$ olur. Demek ki $M_2 \geq \sqrt 2$'dir ve 1. madde eşitliği verir.
3. $(1 + 1/n)^n \geq 2$ olduğundan $M_n \leq 2^{1/n} \leq 1 + 1/n$ olur. Dimitrov'un sınırı ve $e^t \geq 1 + t$, $M_n \geq 2^{1/(4n)} \geq 1 + (\log 2)/(4n)$ verir. Demek ki $n(M_n - 1)$, $(\log 2)/4$ ile $1$ arasında bulunur. Alt sınırın ispatı bu kitabın ötesindedir.
4. $B = 3/2$ ile @alg:nfld-bounded, $x^3 + x^2 - 1$ ve $x^3 - x^2 + 1$'in kökleri için $M_3 \approx 1.1510$ olduğunu gösterir. Bu, $2^{1/3} \approx 1.2599$'dan küçüktür. $\rho$, $x^3 - x - 1$'in gerçek kökü ise $1/\rho$, $x^3 + x^2 - 1$'in bir köküdür ve ev $\sqrt\rho$'dur.
:::

::: solution exr:nfld-four-squares
1. Gerçek bir $\sigma$ gömmesi için $\sigma(\sum \beta_i^2) = \sum \sigma(\beta_i)^2 \geq 0$ olur. Değer $0$ değildir, çünkü toplam $0$ değildir ve $\sigma$ birebirdir.
2. $2 \pm \sqrt 2$ eşlenikleri pozitiftir. $a, b \in \mathbb{Z}$ olan bir $(a + b\sqrt 2)^2 = a^2 + 2b^2 + 2ab\sqrt 2$ karesinde $\sqrt 2$'nin katsayısı çift sayıdır, bir kareler toplamında da öyledir. $2 + \sqrt 2$'deki katsayı $1$'dir. $\mathbb{Q}(\sqrt 2)$ içinde şu geçerlidir:
$$ \Bigl(\frac{\sqrt 2}{2}\Bigr)^2 + \Bigl(\frac{2 + \sqrt 2}{2}\Bigr)^2 = \frac{2 + 6 + 4\sqrt 2}{4} = 2 + \sqrt 2 . $$
3. $\mathbb{Q}$'nun biricik gömmesi gerçektir, dolayısıyla tümüyle pozitif bir eleman, $a, b \geq 1$ olmak üzere pozitif bir $a/b = ab/b^2$ kesridir. Lagrange teoremi gereğince $c_i$ tam sayılarıyla $ab = \sum_{i=1}^4 c_i^2$, dolayısıyla $a/b = \sum_i (c_i/b)^2$ olur.
4. $\mathbb{Q}(i)$'nin gerçek gömmesi yoktur, dolayısıyla koşul boştur ve teorem her elemanın dört karenin toplamı olduğunu söyler. Burada iki kare yeter: $z = \bigl(\tfrac{z+1}{2}\bigr)^2 - \bigl(\tfrac{z-1}{2}\bigr)^2 = \bigl(\tfrac{z+1}{2}\bigr)^2 + \bigl(\tfrac{i(z-1)}{2}\bigr)^2$. Genel teorem Siegel'in makalesindedir.
:::

::: solution exr:nfld-compute
Örnek programın `Bounded` fonksiyonu $1$. dereceden $3$, $2$. dereceden $9$ ve $3$. dereceden $28$ polinom bulur. Demek ki, biri $0$ olmak üzere, $3 + 18 + 84 = 105$ tam sayı vardır. $3$. derecede sınırlar $\lvert a_1 \rvert \leq 4$, $\lvert a_2 \rvert \leq 6$ ve $\lvert a_3 \rvert \leq 3$'tür ve program $9 \cdot 13 \cdot 7 = 819$ polinomu test eder. Derecesi $3$ olan hiçbir tam sayının evi $1$ değildir; bu, @thm:nfld-kronecker ile uyuşur: hiçbir $m$ için $\varphi(m) = 3$ değildir. $1$'den büyük en küçük ev yaklaşık $1.1510$'dur ve $x^3 + x^2 - 1$ ile $x^3 - x^2 + 1$'in köklerine aittir.
:::

::: solution exr:nfld-lean
```lean
import Mathlib.NumberTheory.NumberField.Basic

open NumberField in
example (x : 𝓞 ℚ) : ∃ n : ℤ, (x : ℚ) = n := by
  obtain ⟨n, hn⟩ := IsIntegrallyClosed.isIntegral_iff.mp x.isIntegral_coe
  exact ⟨n, by simpa using hn.symm⟩
```

İlk satır, $\mathbb{Z}$ üzerinde tam olmayı, $\mathbb{Q}$ içindeki görüntüsü `x` olan bir `n` tam sayısına dönüştürür. İkinci satır bu görüntüyü `n`'nin alışılmış tip dönüşümü (cast) olarak yeniden yazar.
:::
