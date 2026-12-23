---
title: "Çözümler"
source: content/T2-algebraic-number-theory/06-class-group/solutions.md
source_hash: "aaf2ed6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fcls-opening
1. $-d$ sütunlarındaki $1$ değerleri $d = 2, 3, 7, 11, 19, 43$'tedir.
2. $6 = 2 \cdot 3 = -(\sqrt{-6})^2$. Normlar $4$, $9$ ve $6$'dır. Normu $2$ ya da $3$ olan bir eleman, çözümü olmayan $x^2 + 6y^2 = 2$ ya da $3$ denklemini çözerdi. Demek ki $2$, $3$ ve $\sqrt{-6}$ indirgenemezdir.
3. $1^2 + 26 = 3^3$ çözümünü. Burada $(1 + \sqrt{-26})$, esas olmayan bir idealin üçüncü kuvvetidir, dolayısıyla mertebesi $3$ olan bir sınıf vardır ve $3$, $h_K = 6$'yı böler.
:::

::: answer chk:fcls-finite
1. $\mathbb{Q}(\sqrt{-11})$ için $d_K = -11$ ve $M_K = \frac2\pi\sqrt{11} = 2.111\ldots$'dir. $\frac12(1 + \sqrt{-11})$'in $t^2 - t + 3$ polinomunun $2$ modülünde kökü yoktur, dolayısıyla $2$ atıldır ve normu $2$ olan ideal yoktur. Demek ki $\mathcal{O}_K$ sınırın altındaki biricik idealdir. $\mathbb{Q}(\sqrt{13})$ için $M_K = \frac12\sqrt{13} = 1.802\ldots < 2$'dir.
2. O zaman $\mathfrak{c}$, $c^{-1}$ sınıfındadır. Her sınıf bir sınıfın tersidir, dolayısıyla $c$ bütün sınıfları dolaşırken $c^{-1}$ de dolaşır. Demek ki küçük idealler yine her sınıfa rastlar.
3. Mertebe $4$'ü ve $6$'yı böler, dolayısıyla $2$'yi böler. $1$ ya da $2$'dir.
:::

::: answer chk:fcls-by-hand
1. Hem $2$ hem $\omega$, $\mathfrak{p}_2$'dedir, dolayısıyla $2 + \omega \in \mathfrak{p}_2$'dir. Norm $4 + 2 + 6 = 12$'dir. Sayı $2$'ye bölünmez, dolayısıyla $\mathfrak{p}_2^2$ onun idealini böler, $\mathfrak{p}_2'$ ise bölmez. $2 + \omega = 3 - (1 - \omega)$ olduğundan sayı $\mathfrak{p}_3'$'ndedir. Demek ki $(2 + \omega) = \mathfrak{p}_2^2\mathfrak{p}_3'$ olur. Sınıf, olması gerektiği gibi, $c^2 \cdot c = c^3 = 1$'dir.
2. Sayı $\mathfrak{p}_3$'tedir ve $3$'e bölünmez. Demek ki $(1 + \sqrt{10}) = \mathfrak{p}_3^2$ olur.
3. $(5) = \mathfrak{p}_5\mathfrak{p}_{25}$'ten $[\mathfrak{p}_{25}] = [\mathfrak{p}_5]^{-1} = c^{-1} = c^2$ elde ederiz.
:::

::: answer chk:fcls-machine
1. İkinci üreteç birincinin $-2$ katıdır, dolayısıyla birinci üreteç $G$'yi üretir ve $3 \cdot (-2) = -6$'dan $G \cong \mathbb{Z}/6$ çıkar. Mertebesi $2$ olan eleman $(3, 0)$'dır. Mertebesi $3$ olan elemanlar $(2, 0)$ ve onun tersidir. Demek ki $\mathfrak{p}_1^3$ ile $\mathfrak{p}_1^2$'nin esas olmadığını göstermeliyiz. $(2, 1)$ bir bağıntı olduğundan $\mathfrak{p}_1^2$'nin yerini $\mathfrak{p}_2$ alabilir.
2. Sınıf sayısı $12$'yi böler, dolayısıyla $1$, $2$, $3$, $4$, $6$ ya da $12$'dir. Başka bir ispat olmadan bunların hiçbiri dışlanmaz.
3. $\operatorname{Cl}(K)$, $G$'nin bir bölüm grubudur ve aşikâr grubun biricik bölüm grubu aşikârdır.
:::

::: answer chk:fcls-equations
1. $30$'a kadar $3a^2 \pm 1$ biçimindeki sayılar $2, 4, 11, 13, 26, 28$'dir. $4$ ve $28$ sayıları karesiz değildir, $11 \equiv 3 \pmod 4$'tür ve $26$'nın sınıf sayısı $6$'dır. Demek ki cevap $d = 2$ ve $d = 13$'tür.
2. İki kez kullanılır. Tam sayılar halkası yalnızca karesiz $d$ için $\mathbb{Z}[\sqrt{-d}]$'dir. Ayrıca her iki çarpanı da bölen, tek sayı olan bir asalın karesi $d$'yi bölerdi.
3. Halka, $h_K = 1$ olan $\mathbb{Z}[i]$'dir. Önceki gibi $y$ tek sayıdır ve çarpanlar aralarında asaldır. Birimler artık $\pm1$ ve $\pm i$'dir ve hepsi küptür, çünkü $i = (-i)^3$'tür. Demek ki yine $b(3a^2 - b^2) = 1$ olur. $b = 1$ için $3a^2 = 2$ elde ederiz, bu ise imkânsızdır. $b = -1$ için $3a^2 = 0$ elde ederiz. Demek ki $a = 0$'dır ve biricik çözüm $(0, 1)$'dir.
:::

::: answer chk:fcls-s-integers
1. $\mathcal{O}_{K,S} = \mathbb{Z}[\frac16]$, yani paydalarının $2$ ve $3$ dışında asal çarpanı olmayan kesirlerdir. Birimler $a, b \in \mathbb{Z}$ olmak üzere $\pm2^a3^b$'dir.
2. $S = \{\mathfrak{p}_3\}$, çünkü $[\mathfrak{p}_3]$ sınıf grubunu üretir (@ex:fcls-minus-14). $\mathfrak{p}_2$'nin sınıfının mertebesi $2$'dir ve bu sınıf, mertebesi $4$ olan grubu üretmez. Gerçekten de $S = \{\mathfrak{p}_2\}$ için $\mathfrak{p}_3$ esas olmaz. Bir üreteç, bir $k$ tam sayısı için $\mathfrak{p}_3\mathfrak{p}_2^k$'yi esas yapardı, ama onun sınıfı $c^{1 + 2k} \neq 1$'dir.
3. Evet. Bu, $S = \{\mathfrak{p}_3, \mathfrak{p}_3'\}$ için olan halkadır ve $[\mathfrak{p}_3] = [\mathfrak{p}_2]$ sınıf grubunu üretir, çünkü $\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$'tir.
:::

::: answer chk:fcls-second-proof
1. $C = 1 + 1 = 2$, dolayısıyla $m = 2$ ve $T = 4$'tür. Ama $\mathbb{Z}[i]$'de norma göre kalanlı bölme vardır, dolayısıyla $T = 1$ olabilir.
2. $t$ sayısı $a$'ya bağlıdır. Bütün $a \in \mathfrak{a}$ için işe yarayan tek bir tam sayıya ihtiyacımız vardır ve $T!$, her $t \leq T$'nin bir katıdır.
3. $ta - wb \in \mathfrak{a}$ adımında $w$ çarpanı, yalnızca $\mathbb{Z}$'nin bir tam sayısı değil, $\mathcal{O}_K$'nin herhangi bir elemanıdır.
:::

## Alıştırmalar

::: solution exr:fcls-minus-7
Burada $d_K = -7$ ve $M_K = \frac2\pi\sqrt7 = 1.684\ldots < 2$'dir. Demek ki normu en çok $M_K$ olan biricik ideal $\mathcal{O}_K$'dir ve @thm:fcls-finite gereğince $h_K = 1$ olur.
:::

::: solution exr:fcls-minus-6
$\mathcal{O}_K = \mathbb{Z}[\sqrt{-6}]$, $d_K = -24$ ve $M_K = \frac2\pi\sqrt{24} = 3.118\ldots$'dir. $2$ ve $3$ asalları $d_K$'yi böler, dolayısıyla dallanırlar ve üreteçler $\mathfrak{p}_2 = (2, \sqrt{-6})$ ile $\mathfrak{p}_3 = (3, \sqrt{-6})$'nın sınıflarıdır.

*Bağıntılar.* $\mathfrak{p}_2^2 = (2)$ ve $\mathfrak{p}_3^2 = (3)$. $\sqrt{-6}$ sayısının normu $6$'dır ve bu sayı her iki asaldadır, dolayısıyla $(\sqrt{-6}) = \mathfrak{p}_2\mathfrak{p}_3$ olur. Demek ki $[\mathfrak{p}_3] = [\mathfrak{p}_2]$ ve $h_K \leq 2$'dir.

*Mertebe daha küçük değildir.* $\mathfrak{p}_2$'nin bir $x + y\sqrt{-6}$ üreteci için $x^2 + 6y^2 = 2$ olur. Bu, $y = 0$ ve $x^2 = 2$ olmasını zorunlu kılar, bu ise imkânsızdır. Demek ki $h_K = 2$'dir.
:::

::: solution exr:fcls-minus-two
$2$ sayısı karesizdir ve $2 \not\equiv 3 \pmod 4$'tür. $\mathbb{Q}(\sqrt{-2})$'nin sınıf sayısı $1$'dir, çünkü $M_K < 2$'dir. Ayrıca $2 = 3 \cdot 1^2 - 1$, dolayısıyla $a = 1$'dir. O zaman $y = 1 + 2 = 3$ ve $x = \pm1(1 - 6) = \mp5$ olur. Başka çözüm yoktur.

T1'deki ispat, ideallerin yerinde sayılar olan aynı ispattır. $\mathbb{Z}[\sqrt{-2}]$ halkasında tek türlü çarpanlama geçerlidir, dolayısıyla bir küpün aralarında asal olan çarpanları, birim çarpanlar farkıyla, küptür ve $\mathfrak{a}$'lı adıma gerek yoktur. $b(3a^2 - 2b^2) = 1$ denklemi aynıdır.
:::

::: solution exr:fcls-minus-163
Burada $d_K = -163$ ve $M_K = \frac2\pi\sqrt{163}$'tür. $163 < 169$ ve $\pi > 3$ olduğundan $M_K < \frac23 \cdot 13 < 9$ olur. Demek ki normu en çok $8$ olan asalları bulmak yeter. Bunlar $2$, $3$, $5$ ve $7$'nin üstündedir. $\omega = \frac12(1 + \sqrt{-163})$'ün minimal polinomu $t^2 - t + 41$'dir. $t = 0, 1, 2, 3, 4, 5, 6$ için değerleri $41, 41, 43, 47, 53, 61, 71$'dir. Hiçbiri $2$, $3$, $5$ ya da $7$'ye bölünmez. Demek ki polinomun bu asallar modülünde kökü yoktur ve bu asallar atıldır (@thm:ramk-kummer-dedekind). Normları $4$, $9$, $25$ ve $49$'dur. Normu en çok $8$ olan biricik asal, $(2)$ esas idealidir. @prop:fcls-generators gereğince $h_K = 1$'dir.
:::

::: solution exr:fcls-generators
1. $c$ bir sınıf olsun. @thm:fcls-finite gereğince $\mathcal{O}_K$'nin $\operatorname{N}\mathfrak{c} \leq M_K$ olan bir $\mathfrak{c}$ idealini içerir. $\mathfrak{q}_i$'ler asal olmak üzere $\mathfrak{c} = \mathfrak{q}_1\cdots\mathfrak{q}_r$ yazın; $\mathfrak{c} = \mathcal{O}_K$ için $r = 0$'dır. Norm çarpımsaldır ve her $\operatorname{N}\mathfrak{q}_i$ pozitif bir tam sayıdır. Demek ki $\operatorname{N}\mathfrak{q}_i \leq \operatorname{N}\mathfrak{c} \leq M_K$'dir ve her $\mathfrak{q}_i$, $\mathfrak{p}_j$'lerden biridir. Demek ki $c = [\mathfrak{q}_1]\cdots[\mathfrak{q}_r]$, $[\mathfrak{p}_j]$ sınıflarının bir çarpımıdır.
2. Kesirli ideallerden $\operatorname{Cl}(K)$'ye giden sınıf dönüşümü bir homomorfizmadır, dolayısıyla sol taraf $\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k}$'nin sınıfıdır. Bir kesirli idealin sınıfı ancak ve ancak ideal, $\alpha \in K^\times$ ile $(\alpha)$ ise $1$'dir (@def:dede-class-group).
:::

::: solution exr:fcls-minus-21
$-21 \equiv 3 \pmod 4$ olduğundan $\mathcal{O}_K = \mathbb{Z}[\sqrt{-21}]$, $d_K = -84$ ve $M_K = \frac2\pi\sqrt{84} = 5.834\ldots$'tür. $2$ ve $3$ asalları, $\mathfrak{p}_2 = (2, 1 + \sqrt{-21})$ ve $\mathfrak{p}_3 = (3, \sqrt{-21})$ ile, dallanır. $-21 \equiv 2^2 \pmod 5$ olduğundan $5$ asalı $\mathfrak{p}_5 = (5, 2 + \sqrt{-21})$ ve $\mathfrak{p}_5' = (5, 2 - \sqrt{-21})$ asallarına parçalanır.

*Bağıntılar.* $\mathfrak{p}_2^2 = (2)$ ve $\mathfrak{p}_3^2 = (3)$. $2 + \sqrt{-21}$ sayısının normu $25$'tir, sayı $\mathfrak{p}_5$'tedir ve $5$'e bölünmez. Demek ki $(2 + \sqrt{-21}) = \mathfrak{p}_5^2$ ve $[\mathfrak{p}_5'] = [\mathfrak{p}_5]^{-1} = [\mathfrak{p}_5]$ olur. $3 + \sqrt{-21}$ sayısının normu $30$'dur. Demek ki ideali $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $5$'in üstündeki iki asaldan birinin çarpımıdır. Demek ki $[\mathfrak{p}_5] = [\mathfrak{p}_2][\mathfrak{p}_3]$'tür. Grup $1$, $[\mathfrak{p}_2]$, $[\mathfrak{p}_3]$ ve $[\mathfrak{p}_2\mathfrak{p}_3]$'ten oluşur ve bütün kareler $1$'dir.

*Mertebe daha küçük değildir.* $x^2 + 21y^2$'nin $21$'in altındaki değerleri $0, 1, 4, 9, 16$ kareleridir. Demek ki $2$, $3$ ve $6$ birer norm değildir ve $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $\mathfrak{p}_2\mathfrak{p}_3$ esas değildir. Demek ki dört sınıf birbirinden farklıdır ve grup $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir.
:::

::: solution exr:fcls-minus-47
$\omega^2 - \omega + 12 = 0$, $\operatorname{N}(x + y\omega) = x^2 + xy + 12y^2$ ve $M_K = \frac2\pi\sqrt{47} = 4.364\ldots$'tür. $t^2 - t + 12$ polinomu $2$ modülünde ve $3$ modülünde $t(t - 1)$'dir, dolayısıyla her iki asal da parçalanır. Üreteçler $2$ ve $3$'ün üstündeki asalların sınıflarıdır ve aynı asal sayının üstündeki iki asalın sınıfları birbirinin tersidir.

*Bağıntılar.* $\operatorname{N}(\omega) = 12$. $\omega$ sayısı $2$'ye bölünmez, dolayısıyla $2$'nin üstündeki iki asaldan yalnızca biri $(\omega)$'yı böler. Demek ki $2$'nin üstündeki bir $\mathfrak{q}$ asalı ve $3$'ün üstündeki bir $\mathfrak{r}$ asalı ile $(\omega) = \mathfrak{q}^2\mathfrak{r}$ olur. Demek ki $[\mathfrak{r}] = [\mathfrak{q}]^{-2}$'dir ve $c = [\mathfrak{q}]$ grubu üretir. Sonra, $\operatorname{N}(4 + \omega) = 16 + 4 + 12 = 32$'dir ve $4 + \omega$, $2$'ye bölünmez. Demek ki $(4 + \omega)$, $2$'nin üstündeki bir asalın beşinci kuvvetidir ve $c^5 = 1$'dir.

*Mertebe daha küçük değildir.* $\mathfrak{q}$ esas ise $x^2 + xy + 12y^2 = 2$, yani $(2x + y)^2 + 47y^2 = 8$ olur. Demek ki $y = 0$ ve $4x^2 = 8$'dir, bu ise imkânsızdır. Demek ki $c \neq 1$'dir. $5$ bir asal olduğundan $c$'nin mertebesi $5$'tir.
:::

::: solution exr:fcls-minus-146
$146 = 2 \cdot 73$ sayısı karesizdir ve $146 \equiv 2 \pmod 4$'tür. $16$ sınıf sayısı $3$'e bölünmez. Demek ki @thm:fcls-cubes uygulanır. $146 = 3 \cdot 49 - 1$, dolayısıyla $a = 7$'dir. O zaman $y = 49 + 146 = 195$ ve $x = \pm7(49 - 438) = \mp2723$ olur. Demek ki tam sayı çözümler $(\pm2723, 195)$'tir. Kontrol: $2723^2 + 146 = 7\,414\,729 + 146 = 7\,414\,875 = 195^3$.
:::

::: solution exr:fcls-cbrt-2
$\theta = \sqrt[3]{2}$ olsun. $2 \not\equiv \pm1 \pmod 9$ olduğundan tam sayılar halkası $\mathbb{Z}[\theta]$'dır ve $d_K = -108$'dir (@prop:nrmd-pure-cubic). Tek bir karmaşık gömme çifti vardır, dolayısıyla şu geçerlidir:
$$ M_K = \frac4\pi \cdot \frac{6}{27}\sqrt{108} = 2.940\ldots . $$
Sınıra kadar olan biricik asal sayı $2$'dir ve $x^3 - 2 \equiv x^3 \pmod 2$'dir. Demek ki $(2) = (2, \theta)^3 = (\theta)^3$ olur ve normu en çok $2$ olan biricik asal, $(\theta)$ esas idealidir. Demek ki $h_K = 1$'dir.
:::

::: solution exr:fcls-sqrt-82
1. $\mathcal{O}_K = \mathbb{Z}[\sqrt{82}]$, $d_K = 328$ ve $M_K = \frac12\sqrt{328} = 9.055\ldots$'tir. $2$ asalı dallanır. $82 \equiv 1 \pmod 3$ olduğundan $3$ asalı $\mathfrak{p}_3$ ve $\mathfrak{p}_3' = (3, 1 - \sqrt{82})$ asallarına parçalanır. $82 \equiv 2 \pmod 5$ ve $82 \equiv 5 \pmod 7$ kare olmadığından $5$ ve $7$ atıldır; normları $25$ ve $49$'dur. Demek ki üreteçler $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $\mathfrak{p}_3'$'nün sınıflarıdır ve $[\mathfrak{p}_3'] = [\mathfrak{p}_3]^{-1}$'dir.

 $1 + \sqrt{82}$ sayısının normu $-81$'dir. Bu sayı $\mathfrak{p}_3$'tedir ve $3$'e bölünmez, dolayısıyla $(1 + \sqrt{82}) = \mathfrak{p}_3^4$ olur. $10 + \sqrt{82} = 9 + (1 + \sqrt{82})$ sayısının normu $18$'dir. O da $\mathfrak{p}_3$'tedir ve $3$'e bölünmez, dolayısıyla $(10 + \sqrt{82}) = \mathfrak{p}_2\mathfrak{p}_3^2$ olur. Demek ki $[\mathfrak{p}_2] = [\mathfrak{p}_3]^{-2}$'dir. Demek ki $[\mathfrak{p}_3]$ grubu üretir ve dördüncü kuvveti $1$'dir.
2. $\mathfrak{p}_3^2$'nin esas olmadığını göstermek yeter. Normu $n = 9$'dur. $\varepsilon = 9 + \sqrt{82} = 18.05\ldots$ sayısının normu $81 - 82 = -1$'dir, dolayısıyla bu sayı bir birimdir. $\mathfrak{p}_3^2$ esas ise $2\lvert y\rvert\sqrt{82} < 2\sqrt{9\varepsilon}$ olan bir $\gamma = x + y\sqrt{82}$ üreteci vardır. Demek ki $\lvert y\rvert < \sqrt{9 \cdot 18.06/82} < 1.41$ ve $y \in \{-1, 0, 1\}$ olur. $y = \pm1$ için $x^2 = 82 \pm 9$, yani $91$ ya da $73$ gerekir, bunlar ise kare değildir. $y = 0$ için $x^2 = 9$ ve $\gamma = \pm3$ elde ederiz. Ama $(3) = \mathfrak{p}_3\mathfrak{p}_3'$, $\mathfrak{p}_3^2$'den farklıdır. Demek ki $\mathfrak{p}_3^2$ esas değildir, $[\mathfrak{p}_3]$'ün mertebesi $4$'tür ve $\operatorname{Cl}(K)$, mertebesi $4$ olan devirli bir gruptur.
3. $3$ elemanının normu $9$'dur. Demek ki $x^2 - 82y^2 = 9$ denkleminin tam sayılarda bir çözümü vardır ve dolayısıyla her sayı modülünde bir çözümü vardır. Norm, $3$'ün başka bir ideali ürettiğini göremez.
:::

::: solution exr:fcls-hurwitz
$\omega_1, \dots, \omega_n$ bir tam taban, $C$ @eq:fcls-hurwitz-constant içindeki gibi, $m \geq C$ bir tam sayı ve $T = m^n$ olsun. $\gamma = a/b \in K$ koyun.

*Güvercin yuvası.* $k = 0, 1, \dots, m^n$ için $k\gamma = w_k + \rho_k$ yazın; burada $w_k \in \mathcal{O}_K$'nin koordinatları $k\gamma$'nın koordinatlarının tam kısımlarıdır ve $0 \leq r_{k,i} < 1$ rasyonel sayıları ile $\rho_k = \sum_i r_{k,i}\omega_i$'dir. $(r_{k,1}, \dots, r_{k,n})$ noktası $[0, 1)^n$ küpündedir. Bu küpü, kenarı $1/m$ olan ve $\prod_i[j_i/m, (j_i + 1)/m)$ biçimindeki $m^n$ küpe bölün. $m^n + 1$ nokta vardır, dolayısıyla bunlardan ikisi, $k < l$ için olanlar, aynı küçük küptedir. $t = l - k$ ve $w = w_l - w_k$ koyun. O zaman $1 \leq t \leq m^n = T$ olur ve şu geçerlidir:
$$ t\gamma - w = \rho_l - \rho_k = \sum_i s_i\omega_i \quad \text{ve} \quad \lvert s_i\rvert < \frac1m . $$

*Norm.* $K$'nin $\mathbb{C}$ içine her $\sigma$ gömmesi için şu olur:
$$ \lvert\sigma(t\gamma - w)\rvert \leq \sum_i\lvert s_i\rvert\,\lvert\sigma(\omega_i)\rvert < \frac1m\sum_i\lvert\sigma(\omega_i)\rvert \leq \frac Cm \leq 1 . $$
Ortadaki eşitsizlik kesindir, çünkü bütün $i$'ler için $\sigma(\omega_i) \neq 0$'dır. Norm $n$ eşleniğin çarpımıdır (@prop:nrmd-embeddings), dolayısıyla $\lvert\operatorname{N}(t\gamma - w)\rvert < 1$ olur. $\lvert\operatorname{N}(b)\rvert$ ile çarpar ve $\lvert\operatorname{N}(ta - wb)\rvert < \lvert\operatorname{N}(b)\rvert$ elde ederiz. $T$ sayısı $a$ ve $b$'ye değil, yalnızca tabana bağlıdır.
:::

::: solution exr:fcls-all-principal
Sonlu değişmeli $\operatorname{Cl}(K)$ grubu devirli grupların bir çarpımıdır. Demek ki $\mathcal{O}_K$'nin, sınıflarının mertebeleri $m_1\cdots m_r = h_K$ olmak üzere $m_1, \dots, m_r$ olan $\mathfrak{a}_1, \dots, \mathfrak{a}_r$ idealleri vardır ve her sınıf bir $\prod_i[\mathfrak{a}_i]^{k_i}$ çarpımıdır. $\alpha_i \in \mathcal{O}_K$ ile $\mathfrak{a}_i^{m_i} = (\alpha_i)$ olsun. $K$'ye $\mathbb{C}$'nin bir alt cismi olarak bakar, $x^{m_i} - \alpha_i$'nin $\mathbb{C}$'de bir $\beta_i$ kökünü seçer ve $L = K(\beta_1, \dots, \beta_r)$ koyarız. Her adımda derece en çok $m_i$'dir, dolayısıyla $[L : K] \leq m_1\cdots m_r = h_K$ olur.

*$\mathfrak{a}_i$ idealleri.* @thm:idfn-ideal-numbers gereğince $\mathfrak{a}_i\mathcal{O}_{K(\beta_i)} = \beta_i\mathcal{O}_{K(\beta_i)}$ ve dolayısıyla $\mathfrak{a}_i\mathcal{O}_L = \beta_i\mathcal{O}_L$ olur. Nedenini yineleyelim. $\mathcal{O}_L$'de $(\mathfrak{a}_i\mathcal{O}_L)^{m_i} = \alpha_i\mathcal{O}_L = (\beta_i\mathcal{O}_L)^{m_i}$'dir. $L$'nin her $\mathfrak{P}$ asalı için üsler $m_iv_{\mathfrak{P}}(\mathfrak{a}_i\mathcal{O}_L) = m_iv_{\mathfrak{P}}(\beta_i)$'yi sağlar. $m_i$'yi sadeleştiririz ve tek türlü çarpanlama gereğince yalnızca kuvvetleri değil, ideallerin kendileri eşittir.

*Bütün idealler.* $\mathfrak{a}$, $\mathcal{O}_K$'nin bir ideali olsun. Sıfır ideali esastır. $\mathfrak{a}$ sıfır ideali değilse $\alpha \in K^\times$ ve $k_i \geq 0$ ile $\mathfrak{a} = \alpha\prod_i\mathfrak{a}_i^{k_i}$ olur. Demek ki $\mathfrak{a}\mathcal{O}_L = \alpha\prod_i\beta_i^{k_i}\mathcal{O}_L$ esastır. Üreteç $\mathcal{O}_L$'dedir, çünkü ideal $\mathcal{O}_L$'nin içindedir.
:::

::: solution exr:fcls-fails-26
1. $a = 3$, dolayısıyla $y = 9 + 26 = 35$ ve $x = \pm3(9 - 78) = \mp207$'dir. Gerçekten, $207^2 + 26 = 42\,849 + 26 = 42\,875 = 35^3$ olur.
2. Sınıf sayısı $6$'dır ve $3 \mid 6$'dır, dolayısıyla $3 \nmid h_K$ varsayımı geçersizdir. $(1, 3)$ çifti için ilk adımlar doğrudur: $\operatorname{N}\mathfrak{a} = 3$ ile $(1 + \sqrt{-26}) = \mathfrak{a}^3$ olur. Yanlış cümle “Demek ki $\mathfrak{a}$ esastır” cümlesidir. Bir $u + v\sqrt{-26}$ üretecinin normu $u^2 + 26v^2 = 3$ olurdu, bu ise imkânsızdır. Demek ki $[\mathfrak{a}]$'nın mertebesi $3$'tür.
3. Bu cümleden önceki adımlar sınıf sayısını kullanmaz. Demek ki her çözüm $(x + \sqrt{-d}) = \mathfrak{a}^3$ ve $[\mathfrak{a}]^3 = 1$ verir. $[\mathfrak{a}] = 1$ ise ispatın geri kalanı uygulanır ve çözüm @eq:fcls-cubes-solution ile verilir. Demek ki başka her çözüm için $[\mathfrak{a}] \neq 1$'dir ve mertebesi $3$'tür.
:::

::: solution exr:fcls-zeta-11
1. $p \neq 11$ için $p$'nin üstündeki asalların $f$ kalan sınıfı derecesi, $p$'nin $11$ modülündeki mertebesidir (@thm:ramk-cyclotomic). $10$'u böler. $f = 1$ ise $p \equiv 1 \pmod{11}$'dir. $58$'e kadar böyle biricik asal $23$'tür, çünkü $12$, $34$, $45$ ve $56$ asal değildir. $f = 2$ ise $p \equiv -1 \pmod{11}$ ve $p^2 \leq 58$, dolayısıyla $p \leq 7$'dir ve böyle bir asal yoktur. $f \geq 5$ ise $p^f \leq 58$'den $p = 2$ ve $f = 5$ çıkar, çünkü $2^{10}$ ve $3^5$ fazla büyüktür. Ama $2^5 = 32 \equiv -1 \pmod{11}$'dir, dolayısıyla $2$'nin mertebesi $10$'dur. $11$'in üstünde, normu $11$ olan tek bir $(1 - \zeta)$ asalı vardır. $23$'ün üstünde, hepsinin normu $23$ olan on asal vardır.
2. $r_1, r_2, r_3$, $f = x^3 + x + 1$'in kökleri olsun. Norm, $k = 1, \dots, 10$ için $f(\zeta^k)$'lerin çarpımıdır. Demek ki şu geçerlidir:
$$ \operatorname{N}(1 + \zeta + \zeta^3) = \prod_{k=1}^{10}\prod_{j=1}^3(\zeta^k - r_j) = \prod_{j=1}^3\frac{r_j^{11} - 1}{r_j - 1} , $$
çünkü $\prod_k(r - \zeta^k) = (r^{11} - 1)/(r - 1)$'dir ve $10$ çift sayıdır. Paydaların çarpımı $\prod_j(r_j - 1) = -f(1) = -3$'tür. $s_j = r_j^{11}$ olsun. $r^3 = -r - 1$'den, $P_n = \sum_jr_j^n$ kuvvet toplamları, $P_0 = 3$, $P_1 = 0$ ve $P_2 = -2$ ile, $P_{n+3} = -P_{n+1} - P_n$'yi sağlar. Yukarı doğru giderek $P_{11} = 0$, aşağı doğru giderek $P_{-11} = -67$ buluruz. $s_j$'lerin çarpımı $(r_1r_2r_3)^{11} = -1$'dir. Demek ki $\sum_{i<j}s_is_j = s_1s_2s_3\sum_js_j^{-1} = 67$ olur ve şu geçerlidir:
$$ \prod_j(s_j - 1) = s_1s_2s_3 - \sum_{i<j}s_is_j + \sum_js_j - 1 = -1 - 67 + 0 - 1 = -69 . $$
Demek ki norm $-69/-3 = 23$'tür.
3. Normu bir asal sayı olan bir ideal asaldır. Demek ki $(1 + \zeta + \zeta^3)$, $23$'ün üstündeki asallardan biridir. Galois grubu $23$'ün üstündeki asalları geçişli olarak permüte eder (@thm:ramk-transitive) ve esas idealleri esas ideallere gönderir. Demek ki on asalın hepsi esastır. $11$'in üstündeki asal da esastır. Demek ki @prop:fcls-generators önermesinin bütün üreteçleri aşikârdır ve $h_K = 1$'dir.
:::

::: solution exr:fcls-nagell
1. $D \equiv 7 \pmod 8$, dolayısıyla $-D \equiv 1 \pmod 8$'dir. Demek ki $\alpha$, $K$'nin bir tam sayısıdır. Normu $(1 + D)/4 = 2^m$'dir. $\alpha$'nın $1, \alpha$ tabanındaki koordinatları $0$ ve $1$'dir, dolayısıyla $\alpha$, $2$'ye bölünmez. $2$ asalı parçalanır: $(2) = \mathfrak{p}\mathfrak{p}'$ (@prop:ramk-quadratic). $(\alpha)$'nın bütün asal çarpanları $2$'nin üstündedir ve iki asalın ikisi birden bulunmaz, çünkü öyle olsaydı $2$, $\alpha$'yı bölerdi. Demek ki $(\alpha)$ bunlardan birinin, diyelim ki $\mathfrak{p}$'nin, bir kuvvetidir ve norm, üssün $m$ olduğunu gösterir.
2. 1\. madde gereğince $[\mathfrak{p}]$'nin $k$ mertebesi $m$'yi böler. $k < m$ olduğunu varsayın ve $\beta = \frac12(x + y\sqrt{-D})$ ile $\mathfrak{p}^k = (\beta)$ olsun. O zaman $x^2 + Dy^2 = 4 \cdot 2^k = 2^{k+2} \leq 2^{m+1}$ olur. Ama $D = 2^{m+2} - 1 > 2^{m+1}$, dolayısıyla $y = 0$'dır ve $\beta = x/2$ bir rasyonel tam sayıdır. O zaman $(\beta) = \mathfrak{p}^k$, $\mathfrak{p}'^k$ eşleniğine eşittir. $\mathfrak{p} \neq \mathfrak{p}'$ ve $k \geq 1$ olduğundan bu, tek türlü çarpanlamayla çelişir. Demek ki mertebe $m$'dir. Yarım tam sayılar burada önemlidir: $\alpha$'nın kendisi $\mathbb{Z}[\sqrt{-D}]$'de değildir ve $\beta$'nın denkleminin sağ tarafında $4 \cdot 2^k$ vardır.
3. Cisimler $\mathbb{Q}(\sqrt{-15})$, $\mathbb{Q}(\sqrt{-31})$ ve $\mathbb{Q}(\sqrt{-127})$'dir. Demek ki $2 \mid h_K$, $3 \mid h_K$ ve $5 \mid h_K$'dir ve sınıf sayıları en az $2$, $3$ ve $5$'tir. Bunlar doğru değerlerdir. Her durumda $2$'nin üstündeki asal sınıf grubunu üretir. Daha büyük $m$ için sınıf sayısı $m$'nin, $m$'den farklı bir katı olabilir. $m = 6$ için $\mathbb{Q}(\sqrt{-255})$ cisminin sınıf sayısı $12$'dir.
:::

::: solution exr:fcls-cohen-lenstra
1. Çarpım, ilk çarpanı $1 - \frac1p$'den küçüktür, dolayısıyla $c_p > \frac1p$ olur. Öteki sınır için $x_k = p^{-k}$, $P_n = \prod_{k \leq n}(1 - x_k)$ ve $g_n = P_n - (1 - x_1 - \dots - x_n)$ olsun. O zaman $g_1 = 0$ ve $g_n = g_{n-1} + x_n(1 - P_{n-1}) > g_{n-1}$ olur. Demek ki $g_n$'nin limiti pozitiftir ve $c_p < \sum_{k \geq 1}p^{-k} = \frac{1}{p - 1}$ olur. Çarpım hızlı yakınsar. $p = 3$ için $k = 8$'e kadar olan çarpanlar $c_3 = 0.440$ verir. Aynı yolla $c_5 = 0.240$ ve $c_7 = 0.163$ olur.
2. `Classes` fonksiyonu ya da Bölüm 8'in indirgenmiş formları aşağıdaki sayıları verir.

| $\lvert d_K\rvert$ için sınır | Cisimler | $3 \mid h_K$ | $5 \mid h_K$ | $7 \mid h_K$ |
| --- | --- | --- | --- | --- |
| $10^3$ | $305$ | $84$, yani $0.275$ | $52$, yani $0.170$ | $30$, yani $0.098$ |
| $10^4$ | $3043$ | $1041$, yani $0.342$ | $617$, yani $0.203$ | $411$, yani $0.135$ |
| $3 \cdot 10^4$ | $9125$ | $3290$, yani $0.361$ | $1942$, yani $0.213$ | $1236$, yani $0.135$ |
| sanı | | $0.440$ | $0.240$ | $0.163$ |

 Paylar hâlâ sanıdaki değerlerin altındadır ve $10^3$'ten $10^4$'e üçü de büyür. Bu, sanıyla çelişmez, ama bir ispat da değildir.
3. $D = \lvert d_K\rvert$ olsun ve $p$, $d_K$'yi bölen en küçük asal sayı olsun. $p$ dallanır, dolayısıyla normu $p$ olan bir $\mathfrak{p}$ asalı ile $(p) = \mathfrak{p}^2$ olur. $\mathfrak{p}$'nin esas olmadığını gösteririz. O zaman $[\mathfrak{p}]$'nin mertebesi $2$'dir ve $h_K$ çift sayıdır. Bir $\frac12(x + y\sqrt{d_K})$ üreteci $x^2 + Dy^2 = 4p$ verirdi. $y = 0$ durumu imkânsızdır, çünkü $4p$ bir kare değildir. Demek ki $D \leq 4p$'dir. $q > p$, $d_K$'nin bir başka asal böleni olsun. $p = 2$ ise $d_K$, $q \geq 3$ olmak üzere $4q$'nun bir katıdır, dolayısıyla $D \geq 12 > 8$ olur. $p \geq 3$ ise $q \geq 5$, dolayısıyla $D \geq pq \geq 5p > 4p$ olur. Her iki durum da $D \leq 4p$ ile çelişir.

 Demek ki $p = 2$ için davranışı $d_K$'nin asal bölenlerinin sayısı belirler ve sınıf sayısı çift sayı olan cisimlerin payı $1$'e yakınsar. Sanı, sınıf grubunun, böyle bir kuralın açıklamadığı kısmı hakkındadır.
:::

::: solution exr:fcls-compute
Program, @alg:fcls-class-group içindeki `Group`'tur; grup sonlu olana ve mertebesi `Classes`'ın verdiği mertebe olana kadar iki katına çıkan bir arama büyüklüğüyle çağrılır. $243$ cisim vardır: $122$ sanal cisim ($d = -1$ ile birlikte) ve $121$ gerçek cisim. Aşağıdaki $37$ durum dışında bütün gruplar devirlidir.

| Grup | $d$ |
| --- | --------- |
| $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $-195$, $-190$, $-177$, $-133$, $-130$, $-102$, $-93$, $-85$, $-78$, $-70$, $-57$, $-42$, $-33$, $-30$, $-21$, $130$, $170$, $195$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/4$ | $-154$, $-145$, $-141$, $-138$, $-114$, $-77$, $-69$, $-66$, $-65$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/6$ | $-186$, $-182$, $-174$, $-170$, $-129$, $-110$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/8$ | $-185$, $-161$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$ | $-165, -105$ |

Mertebeler Bölüm 8'in indirgenmiş formlarıyla, `quadratic` paketinin `ClassNumber` fonksiyonunda kontrol edilir. İki programın ortak kodu yoktur ve $243$ cismin hepsinde uyuşurlar. `classgroup` paketinin `TestTable` testi bunu yineler.
:::

::: solution exr:fcls-lean
```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.RingTheory.PrincipalIdealDomain

/-- Every element of the ideal `(2, 1 + √-5)` has an even sum of coordinates. -/
lemma even_of_mem (z : ℤ√(-5)) (hz : z ∈ Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩}) :
    Even (z.re + z.im) := by
  rcases Ideal.mem_span_pair.mp hz with ⟨a, b, rfl⟩
  refine ⟨a.re + a.im + b.re - 2 * b.im, ?_⟩
  simp
  ring

example : ¬ (Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩}).IsPrincipal := by
  rintro ⟨g, hg⟩
  have hgI : g ∈ Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩} := by
    rw [hg]; exact Submodule.mem_span_singleton_self g
  have h2 : (2 : ℤ√(-5)) ∈ Submodule.span (ℤ√(-5)) {g} := by
    rw [← hg]; exact Ideal.subset_span (by simp)
  have h1 : (⟨1, 1⟩ : ℤ√(-5)) ∈ Submodule.span (ℤ√(-5)) {g} := by
    rw [← hg]; exact Ideal.subset_span (by simp)
  obtain ⟨u, hu⟩ := Submodule.mem_span_singleton.mp h2
  obtain ⟨v, hv⟩ := Submodule.mem_span_singleton.mp h1
  -- the norms: N(u) N(g) = 4 and N(v) N(g) = 6
  have n2 := congrArg Zsqrtd.norm hu
  have n1 := congrArg Zsqrtd.norm hv
  simp only [smul_eq_mul, Zsqrtd.norm_mul] at n2 n1
  have e2 : Zsqrtd.norm (2 : ℤ√(-5)) = 4 := rfl
  have e1 : Zsqrtd.norm (⟨1, 1⟩ : ℤ√(-5)) = 6 := rfl
  rw [e2] at n2
  rw [e1] at n1
  have hn : ∀ z : ℤ√(-5), Zsqrtd.norm z = z.re ^ 2 + 5 * z.im ^ 2 := by
    intro z; simp [Zsqrtd.norm_def]; ring
  rw [hn, hn] at n2 n1
  have hev := even_of_mem g hgI
  obtain ⟨k, hk⟩ := hev
  -- the norm of g divides 2, so it is 1 or 2
  have hg1 : g.re ^ 2 + 5 * g.im ^ 2 ∣ 2 := by
    have a : g.re ^ 2 + 5 * g.im ^ 2 ∣ 4 := ⟨u.re ^ 2 + 5 * u.im ^ 2, by linarith⟩
    have b : g.re ^ 2 + 5 * g.im ^ 2 ∣ 6 := ⟨v.re ^ 2 + 5 * v.im ^ 2, by linarith⟩
    have := dvd_sub b a
    norm_num at this
    exact this
  have hpos : 0 ≤ g.re ^ 2 + 5 * g.im ^ 2 := by positivity
  have hle := Int.le_of_dvd (by norm_num) hg1
  have him : g.im = 0 := by nlinarith [sq_nonneg g.re, sq_nonneg g.im]
  rw [him] at hg1 hle hk
  have hre : g.re ^ 2 ≤ 2 := by simpa using hle
  have : g.re = 1 ∨ g.re = -1 ∨ g.re = 0 := by
    have : -1 ≤ g.re ∧ g.re ≤ 1 := by constructor <;> nlinarith
    omega
  rcases this with h | h | h <;> simp [h] at hg1 hk <;> omega
```

Lemma, idealdeki her $x + y\sqrt{-5}$ için $x + y$'nin çift sayı olduğunu söyler. $g$ ideali üretiyorsa $\operatorname{N}(g)$, iki üretecin $4$ ve $6$ normlarını böler, dolayısıyla $2$'yi böler. $x^2 + 5y^2 \leq 2$'den $y = 0$ ve $\lvert x\rvert \leq 1$ elde ederiz. O zaman $x + y$'nin çift sayı olması $x = 0$ verir ve $0$, $2$'yi bölmez.
:::
