---
title: Çözümler
source: content/F3-set-theory/05-ordinal-arithmetic/solutions.md
source_hash: "4fa8cec3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:oar-addition
1. $2 + \omega = \omega$, $\omega + 2$ zaten normal biçimdedir ve $(\omega + 2) + \omega = \omega + (2 + \omega) = \omega \cdot 2$.
2. Örneğin $\alpha = \omega + 1$ ve $\beta = \omega + 2$: hem $\alpha + \omega$ hem $\beta + \omega$, $\omega \cdot 2$ olur. $n \ge 1$ olmak üzere birbirinden farklı herhangi iki $\omega \cdot n + k$ ve $\omega \cdot n + k'$ ordinali aynı biçimde işe yarar.
3. $\omega$'nın ilk kopyasını $[0, \tfrac{1}{2})$ içinde $\tfrac{1}{2} \bigl( 1 - \tfrac{1}{n + 1} \bigr)$ noktalarına, ikincisini $[\tfrac{1}{2}, 1)$ içine çizin. İkinci kopyanın ilk noktası olan $(1, 0)$ noktasının altında ilk kopyanın tamamı vardır ve hemen altında hiçbir nokta yoktur. Bu nokta $\omega$ ordinalini gösterir.
:::

::: answer chk:oar-multiplication
1. $3 \cdot \omega = \omega$, $\omega \cdot 3 = \omega + \omega + \omega$ ve $(\omega \cdot 3) \cdot \omega = \omega \cdot (3 \cdot \omega) = \omega \cdot \omega = \omega^2$.
2. $\omega \cdot (\omega + 2) = \omega \cdot \omega + \omega \cdot 2 = \omega^2 + \omega \cdot 2$.
3. $(\omega + 2) \cdot 3 = (\omega + 2) + (\omega + 2) + (\omega + 2)$. Ortadaki her $2 + \omega$, $\omega$ olur, bu yüzden sonuç $\omega \cdot 3 + 2$'dir.
:::

::: answer chk:oar-exponentiation
1. $3^\omega = \sup_n 3^n = \omega$, $3^{\omega + 1} = 3^\omega \cdot 3 = \omega \cdot 3$ ve $1 + \omega = \omega$ olduğundan $\omega^{1 + \omega} = \omega^\omega$.
2. $f(0) = 1$, $f(1) = 7$ ve $f(2) = 4$ olan fonksiyon, yani $(k_0, k_1, k_2) = (1, 7, 4)$.
3. @prop:oar-exp-laws içindeki madde 3 gereğince $(\omega^\omega)^\omega = \omega^{\omega \cdot \omega} = \omega^{\omega^2}$.
:::

::: answer chk:oar-division
1. $\omega \cdot 7 + 4 = \omega \cdot 2 \cdot 3 + (\omega + 4)$, dolayısıyla $q = 3$ ve $r = \omega + 4 < \omega \cdot 2$. Ayrıca $(\omega + 1) \cdot \omega^2 = (\omega + 1) \cdot \omega \cdot \omega = \omega^2 \cdot \omega = \omega^3$, dolayısıyla $q = \omega^2$ ve $r = 0$.
2. $\omega + \omega^2 = \omega^2$ olduğundan $\omega^2 - \omega = \omega^2$. Ayrıca $(\omega^2 + \omega) - \omega^2 = \omega$.
3. Hayır: $\xi < \omega^2$ ise $\xi + \omega < \omega^2$ ve $\xi \ge \omega^2$ ise $\xi + \omega > \omega^2$. Yine hayır: $\xi + 1$ bir ardıl ordinaldir ve $\omega^2$ bir limit ordinaldir.
:::

::: answer chk:oar-cantor-normal-form
1. $\omega \cdot 2 + 3 + \omega = \omega \cdot 2 + \omega = \omega \cdot 3$. Ayrıca $(\omega^2 + 1) \cdot \omega = \omega^{2 + 1} = \omega^3$; bunu @lem:oar-normal-arith içindeki madde 3'ten ya da doğrudan $\sup_n (\omega^2 \cdot n + 1)$ olarak görebilirsiniz.
2. $100 = 81 + 18 + 1 = 3^4 + 3^2 \cdot 2 + 1$.
3. $\omega^\omega = (2^\omega)^\omega = 2^{\omega \cdot \omega} = 2^{\omega^2}$, katsayısı $1$ olan tek terim.
:::

::: answer chk:oar-computing
1. Baştaki üsler $\omega < \omega + 1$ olduğundan $\omega^\omega \cdot 2 + 1 < \omega^{\omega + 1}$. Ayrıca ikinci terimde $1 > 0$ olduğundan $\omega^3 \cdot 5 + \omega > \omega^3 \cdot 5 + 7$.
2. $\omega \cdot 2 + 1$ terimi soğurulur: toplam $\omega^3 + \omega^2 \cdot 4 + 3$ olur. Çarpım için $(\omega + 1)^2 = (\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$ ve sonra $(\omega^2 + \omega + 1) \cdot (\omega + 1) = \omega^3 + \omega^2 + \omega + 1$.
3. Evet: bu sonlu bir ağaçtır, dolayısıyla @prop:oar-epsilon-zero gereğince $\varepsilon_0$'ın altındadır. Hayır: $\omega^{\varepsilon_0 + 1} = \varepsilon_0 \cdot \omega > \varepsilon_0 + 1$.
:::

::: answer chk:oar-goodstein
1. $100 = 3^4 + 3^2 \cdot 2 + 1$ ve $4 = 3 + 1$, dolayısıyla $100 = 3^{3 + 1} + 3^2 \cdot 2 + 1$. O zaman $o_3(100) = \omega^{\omega + 1} + \omega^2 \cdot 2 + 1$ ve $B_3(100) = 4^{4 + 1} + 4^2 \cdot 2 + 1 = 1057$.
2. $2 = 2^1$ sayısı $3$'e artırılır, dolayısıyla $g_1 = 2$, sonra $g_2 = 1$ ve $g_3 = 0$. Ordinaller $\omega$, $2$, $1$, $0$'dır.
3. $g_3 = 60 = 5^2 \cdot 2 + 5 \cdot 2$ sayısı $6^2 \cdot 2 + 6 \cdot 2 = 84$'e artırılır, dolayısıyla $g_4 = 83 = 6^2 \cdot 2 + 6 + 5$. $6$ teriminin bir kopyası $5 = 6 - 1$ basamağına dönüştü ve ordinal $\omega^2 \cdot 2 + \omega \cdot 2$ değerinden $\omega^2 \cdot 2 + \omega + 5$ değerine düştü.
:::

## Alıştırmalar

::: solution exr:oar-compute-sums
1. $3 + \omega + 5 = \omega + 5$.
2. $\omega + 3 + \omega^2 = \omega^2$.
3. $(\omega + 1) + (\omega + 1) = \omega + (1 + \omega) + 1 = \omega \cdot 2 + 1$.
4. $2 \cdot \omega = \omega$ olduğundan $2 \cdot \omega \cdot 3 = \omega \cdot 3$.
5. $\omega \cdot 2 \cdot \omega = \omega \cdot (2 \cdot \omega) = \omega^2$.
6. $(\omega \cdot 2 + 1) \cdot 2 = \omega \cdot 2 + 1 + \omega \cdot 2 + 1 = \omega \cdot 4 + 1$.
7. @lem:oar-normal-arith içindeki madde 3 gereğince $(\omega + 5) \cdot \omega = \omega^2$.
8. Soldan dağılma özelliğiyle $\omega \cdot (\omega + 5) = \omega^2 + \omega \cdot 5$.
:::

::: solution exr:oar-normal-forms
1. İlk iki terim soğurulduğundan $\omega \cdot 3 + \omega^2 \cdot 2 + \omega^3 + 4 = \omega^3 + 4$. @lem:oar-normal-arith içindeki madde 2 gereğince $(\omega^2 + \omega + 1) \cdot 3 = \omega^2 \cdot 3 + \omega + 1$. $(\omega + 2)^2 = (\omega + 2) \cdot \omega + (\omega + 2) \cdot 2 = \omega^2 + \omega \cdot 2 + 2$. Ayrıca $\omega^{1 + \omega} = \omega^\omega$, $\omega^{\omega + 1}$ tarafından soğurulur, dolayısıyla sonuncusu $\omega^{\omega + 1}$'dir.
2. $2^{\omega + 3} = 2^\omega \cdot 2^3 = \omega \cdot 8$ ve $2^{\omega \cdot 2 + 1} = (2^\omega)^2 \cdot 2 = \omega^2 \cdot 2$.
3. $\omega + 5 = 2^\omega + 2^2 + 2^0$.
:::

::: solution exr:oar-which-equalities
1. Sağlanmaz: $1 + \omega = \omega \ne \omega + 1$.
2. Sağlanmaz: $(1 + 1) \cdot \omega = \omega$, ama $1 \cdot \omega + 1 \cdot \omega = \omega \cdot 2$.
3. Sağlanır: @prop:oar-mul-laws içindeki madde 3.
4. Sağlanmaz: $(2 \cdot 2)^\omega = 4^\omega = \omega$, ama $2^\omega \cdot 2^\omega = \omega^2$.
5. Sağlanır: @prop:oar-exp-laws içindeki madde 2.
6. Sağlanmaz: $1 + \omega = 2 + \omega$.
7. Aynı örnekle sağlanmaz: $1 < 2$, ama $1 + \omega = 2 + \omega$.
8. Sağlanır: $\alpha^2 = \alpha^{1 + 1} = \alpha^1 \cdot \alpha = \alpha \cdot \alpha$.
:::

::: solution exr:oar-order-pictures
1. $\omega + 3$.
2. $3 + \omega = \omega$.
3. Önce birinci koordinata göre sıralanırsa küme, $3$'lük $\omega$ tane bloktur ve tipi $3 \cdot \omega = \omega$ olur. Önce ikinci koordinata göre sıralanırsa $\mathbb{N}$'nin $3$ kopyasıdır ve tipi $\omega \cdot 3$ olur.
4. Her $m$ için $m - \tfrac{1}{n}$ noktaları $[m - 1, m)$ aralığını $\omega$'nın bir kopyası olarak doldurur ve kopyalar birbirini izler. Tip $\omega \cdot \omega = \omega^2$'dir.
5. @prop:oar-mul-type iki kez uygulanarak ya da $F(3, \omega)$ ile @prop:oar-finite-support kullanılarak $\omega^3$ bulunur.
6. Sonlu kümelerin gösterge fonksiyonları, @eq:oar-finite-support sıralamasıyla $F(\omega, 2)$ kümesini oluşturur. Dolayısıyla @prop:oar-finite-support gereğince tip $2^\omega = \omega$'dır. Başka bir deyişle $A \mapsto \sum_{a \in A} 2^a$, $\mathbb{N}$ üzerine bir izomorfizmadır.
:::

::: solution exr:oar-left-cancellation
1. $\beta \ne \gamma$ ise, diyelim $\beta < \gamma$, madde 3 gereğince $\alpha + \beta < \alpha + \gamma$, dolayısıyla $\alpha + \beta \ne \alpha + \gamma$. $\alpha > 0$ için @prop:oar-mul-laws içindeki madde 4 aynı biçimde $\alpha \cdot \beta < \alpha \cdot \gamma$ verir.
2. Ancak ve ancak $\xi < \omega$ ise $\xi + \omega = \omega$ olur. $\xi = n$ için toplam $\sup_m (n + m) = \omega$ olur. $\xi \ge \omega$ için toplam en az $\omega + \omega > \omega$ olur. Sonra, ancak ve ancak $1 \le \xi < \omega$ ise $\xi \cdot \omega = \omega$ olur: $0 \cdot \omega = 0$, $n \ge 1$ için $n \cdot \omega = \sup_m n \cdot m = \omega$ ve $\xi \ge \omega$ için $\xi \cdot \omega \ge \omega \cdot \omega > \omega$.
3. $1 + \omega = 2 + \omega$ ve $1 \cdot \omega = 2 \cdot \omega$, oysa $1 \ne 2$.
:::

::: solution exr:oar-omega-plus-one-squared
1. Soldan dağılma özelliği ve @lem:oar-normal-arith içindeki madde 3 gereğince $(\omega + 1)^2 = (\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$. Bu, $\omega^2 + \omega \cdot 2 + 1$ ordinalinden küçüktür: ikinci terimler $\omega < \omega \cdot 2$.
2. Aynı biçimde $(\omega + 1)^{n + 1} = (\omega + 1)^n \cdot \omega + (\omega + 1)^n = \omega^{n + 1} + (\omega + 1)^n$, dolayısıyla tümevarımla $(\omega + 1)^n = \omega^n + \omega^{n - 1} + \dots + \omega + 1$. @lem:oar-normal-bound gereğince $\omega^n \le (\omega + 1)^n < \omega^{n + 1}$. $\omega$ bir limit ordinal olduğundan $(\omega + 1)^\omega = \sup_n (\omega + 1)^n$ ve bu, $\sup_n \omega^n = \omega^\omega$ ile $\sup_n \omega^{n + 1} = \omega^\omega$ arasında kalır.
3. $(\omega + 1)^{\omega + 1} = (\omega + 1)^\omega \cdot (\omega + 1) = \omega^\omega \cdot \omega + \omega^\omega = \omega^{\omega + 1} + \omega^\omega$.
:::

::: solution exr:oar-absorption
1. $\omega^\gamma \le \beta$ olduğundan @thm:oar-division içindeki madde 1 $\beta = \omega^\gamma + \delta$ verir. O zaman birleşme özelliği ve @lem:oar-absorb gereğince $\alpha + \beta = (\alpha + \omega^\gamma) + \delta = \omega^\gamma + \delta = \beta$.
2. $\alpha \cdot \omega \le \beta$ olsun ve $\beta = \alpha \cdot \omega + \delta$ yazalım. O zaman $\alpha + \alpha \cdot \omega = \alpha \cdot (1 + \omega) = \alpha \cdot \omega$, dolayısıyla $\alpha + \beta = \beta$. Tersine, $\alpha + \beta = \beta$ olsun. O zaman tümevarımla her $n$ için $\alpha \cdot n + \beta = \beta$: $\alpha \cdot (n + 1) + \beta = \alpha \cdot n + (\alpha + \beta) = \alpha \cdot n + \beta$. Dolayısıyla @prop:oar-add-laws içindeki madde 6 gereğince $\alpha \cdot n \le \beta$ ve $\alpha \cdot \omega = \sup_n \alpha \cdot n \le \beta$.
:::

::: solution exr:oar-two-to-omega
1. $\omega$ bir limit ordinal olduğundan $2^\omega = \sup_n 2^n$. Her $2^n$ bir doğal sayıdır ve $2^n \ge n$, dolayısıyla supremum $\omega$'dır. Aynı argüman $n^\omega = \sup_m n^m$ için de işe yarar.
2. $2^{\omega + 1} = 2^\omega \cdot 2 = \omega \cdot 2$. $2^{\omega \cdot 2} = 2^{\omega + \omega} = 2^\omega \cdot 2^\omega = \omega^2$. $4^\omega = \omega$.
3. $(2^2)^\omega = 4^\omega = \omega$ ve $2^{2 \cdot \omega} = 2^\omega = \omega$ birbirine eşittir, $2^{\omega \cdot 2} = \omega^2$ ise farklıdır. @prop:oar-exp-laws içindeki madde 3, çarpanlar üslerin sırasında olmak üzere $(2^2)^\omega = 2^{2 \cdot \omega}$ verir.
:::

::: solution exr:oar-no-right-division
1. $\xi < \omega$ ise $\xi + \omega = \omega$. $\xi \ge \omega \cdot 2$ ise $\xi + \omega > \omega \cdot 2$. $\omega \le \xi < \omega \cdot 2$ olan $\xi$ ordinalleri soldan çıkarma ile $\omega + n$ biçimindedir ve $(\omega + n) + \omega = \omega + (n + \omega) = \omega \cdot 2$.
2. Baştaki üssü $\beta_1$ olan $\xi \ge 1$ için @lem:oar-normal-arith içindeki madde 3 $\xi \cdot \omega = \omega^{\beta_1 + 1}$ verir. Oysa $\omega^1 < \omega \cdot 2 < \omega^2$ ve $\beta \mapsto \omega^\beta$ kesin artandır, dolayısıyla $\omega \cdot 2$, $\omega$'nın bir kuvveti değildir.
3. $q$ bir doğal sayıysa $q \cdot 2 + r$ de öyledir. $q \ge \omega$ ise @prop:oar-mul-laws içindeki madde 6 gereğince $q \cdot 2 + r \ge \omega \cdot 2 > \omega$.
:::

::: solution exr:oar-compute-goodstein
1. $2$'nin dizisi $2, 2, 1, 0$ ve ordinalleri $\omega, 2, 1, 0$'dır. $3$'ün dizisi $3, 3, 3, 2, 1, 0$ ve ordinalleri $\omega + 1, \omega, 3, 2, 1, 0$'dır.
2. Terimler $4, 26, 41, 60, 83, 109, 139, 173, 211, 253, 299, 348$'dir. $11$ tabanında $g_9 = 253 = 11^2 \cdot 2 + 11$ ve ordinali $\omega^2 \cdot 2 + \omega$'dır. $12$ tabanında $g_{10} = 299 = 12^2 \cdot 2 + 11$ ve ordinali $\omega^2 \cdot 2 + 11$'dir. Son basamak $g_0 = 2^2$, $g_3 = 60$ ve $g_9 = 253$ terimlerinde $0$'dır. Bunların her birinden sonra bir sonraki terim, daha yüksek bir terimden tabanın bir kopyasını alır ve son basamak yeniden tabanın bir eksiğinden başlar.
3. Terimler $5, 27, 255, 467, 775$'tir. Ordinalleri $\omega^\omega + 1$, $\omega^\omega$, $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 3$, $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 2$ ve $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 1$'dir. Örneğin $255 = 4^4 - 1 = 4^3 \cdot 3 + 4^2 \cdot 3 + 4 \cdot 3 + 3$.
:::

::: solution exr:oar-division-least
1. $\beta \ge 1$ olduğundan @prop:oar-mul-laws içindeki madde 6 $\beta \cdot (\alpha + 1) \ge 1 \cdot (\alpha + 1) > \alpha$ verir. Dolayısıyla $\alpha < \beta \cdot \xi$ olan $\xi \le \alpha + 1$ ordinallerinin kümesi boş değildir ve bir en küçük elemanı $\xi_0$ vardır; bu, bütün bu tür $\xi$ ordinallerinin en küçüğüdür.
2. $\beta \cdot 0 = 0 \le \alpha$, dolayısıyla $\xi_0 \ne 0$. $\xi_0$ bir limit ordinal olsaydı, her $\xi < \xi_0$ için $\beta \cdot \xi \le \alpha$ olduğundan @prop:oar-mul-laws içindeki madde 8 $\beta \cdot \xi_0 = \sup_{\xi < \xi_0} \beta \cdot \xi \le \alpha$ verirdi.
3. $\xi_0$'ın seçimine göre $\beta \cdot q \le \alpha < \beta \cdot (q + 1) = \beta \cdot q + \beta$. @thm:oar-division içindeki madde 1 gereğince bir $r$ için $\alpha = \beta \cdot q + r$. $r \ge \beta$ olsaydı, @prop:oar-add-laws içindeki madde 3 gereğince $\alpha \ge \beta \cdot q + \beta$ olurdu. Dolayısıyla $r < \beta$.
:::

::: solution exr:oar-change-of-base
1. @prop:oar-exp-laws içindeki madde 2 ve 3 gereğince $2^{\omega \cdot \eta + n} = (2^\omega)^\eta \cdot 2^n = \omega^\eta \cdot 2^n$.
2. $\delta_i$ azaldığı için $\eta_i$ bölümleri artmaz, dolayısıyla eşit olan $\eta_i$ değerleri yan yana durur. Soldan dağılma özelliği, $\omega^\eta \cdot 2^{n_1} + \dots + \omega^\eta \cdot 2^{n_j}$ grubunu $\omega^\eta \cdot (2^{n_1} + \dots + 2^{n_j})$ biçimine getirir. Katsayı $0$'ın üstünde bir doğal sayıdır ve farklı grupların $\eta$ değerleri kesin azalır, dolayısıyla sonuç bir normal biçimdir.
3. Üsler $\omega \cdot (\omega + 3) + 1$, $\omega \cdot \omega + 4$, $\omega \cdot 1 + 2$ ve $\omega \cdot 1 + 0$ biçiminde bölünür. Terimler $\omega^{\omega + 3} \cdot 2$, $\omega^\omega \cdot 16$, $\omega \cdot 4$ ve $\omega$'dır. Dolayısıyla normal biçim $\omega^{\omega + 3} \cdot 2 + \omega^\omega \cdot 16 + \omega \cdot 5$ olur.
4. İki normal biçim farklı olsun. O zaman biri ötekinin öz bir başlangıç parçasıdır ya da bir indekste ilk kez ayrılırlar. Her durumda @prop:oar-normal-compare önermesi, bir ordinalin ötekinden küçük olduğunu söyler, dolayısıyla eşit değillerdir.
:::

::: solution exr:oar-weak-goodstein
1. $b = k + 2$ olsun. $b$ yerine $b + 1$ yazmak basamakları değiştirmez, dolayısıyla ordinal $\sigma = \sum_i \omega^{e_i} \cdot d_i$ olarak kalır. $1$ çıkarmak, son terim olan $(b + 1)^{e} \cdot d$ terimini değiştirir. $e = 0$ ise $d$ basamağı bir azalır, ordinal de öyle. $e > 0$ ise terim $(b + 1)^e \cdot (d - 1) + b \cdot (b + 1)^{e - 1} + \dots + b \cdot (b + 1) + b$ olur ve ordinali $\omega^e \cdot (d - 1) + \omega^{e - 1} \cdot b + \dots + b < \omega^e \cdot d$ olur. Her iki durumda da ordinal düşer ve hepsi $\omega^\omega$'nın altındadır. Azalan bir ordinal dizisi sonludur, dolayısıyla bir $h_k$ değeri $0$ olur.
2. Dizi $4, 8, 9, 10, 11, 11, 11, 11, 11, 11, 11, 10, 9, \dots, 1, 0$'dır. Ordinalleri $\omega^2$, $\omega \cdot 2 + 2$, $\omega \cdot 2 + 1$, $\omega \cdot 2$, sonra $\omega + 5$'ten başlayıp $11$ tabanındaki $h_9 = 11$ teriminde $\omega$'ya inen ordinaller, ardından $11, 10, \dots, 0$'dır. Böylece $h_{21} = 0$.
3. Zayıf dizide $e_i$ üsleri hiç değişmez, dolayısıyla ordinallerin üsleri doğal sayıdır ve ordinaller $\omega^\omega$'nın altındadır. Kalıtsal dizide üsler de artırılır ve onlar da ordinal olur. Her yükseklikte kuleler ortaya çıkar, örneğin $2^{2^{\cdot^{\cdot^{2}}}}$ sayısının $e_n$ ordinali gibi, dolayısıyla $\varepsilon_0$'ın tamamına ihtiyaç vardır.
:::

::: solution exr:oar-epsilon-countable
1. $\alpha \oplus \beta$ kümesi iki sayılabilir kümenin birleşimidir ve $\alpha \otimes \beta$ iki sayılabilir kümenin çarpımıdır. İkisi de F1'e göre sayılabilirdir.
2. $F(\beta, \alpha)$ içindeki bir fonksiyon, $f(x) \ne 0$ olan $(x, f(x))$ ikililerinin sonlu kümesiyle, yani sayılabilir $\beta \times \alpha$ kümesinin sonlu bir alt kümesiyle verilir. Sayılabilir bir kümenin sonlu alt kümeleri sayılabilir bir küme oluşturur. Dolayısıyla @prop:oar-finite-support gereğince $\alpha^\beta$ sayılabilirdir.
3. $e_0 = \omega$ sayılabilirdir ve 2. madde ile tümevarıma göre $e_{n + 1} = \omega^{e_n}$ sayılabilirdir.
4. $\alpha < \varepsilon_0$ için bir $s(\alpha)$ dizgisini özyinelemeyle tanımlayın: $s(0)$, $0$ simgesidir ve normal biçimdeki $\alpha$ için $s(\alpha)$, her $c_i$ onlu yazımla olmak üzere $(s(\beta_1), c_1; \dots; s(\beta_k), c_k)$ dizgisidir. @prop:oar-epsilon-zero gereğince $\beta_i < \alpha$ olduğundan özyineleme anlamlıdır. @thm:oar-cantor-normal-form teoremindeki teklik ve tümevarımla $s$ birebirdir. Sonlu bir alfabe üzerindeki dizgiler önce uzunluğa, sonra sözlük sırasına göre listelenebilir, dolayısıyla seçim yapılmadan sayılabilir bir küme oluştururlar. Madde 3 tek başına bunu vermez, çünkü sayılabilir kümelerin sayılabilir bir birleşimi genel olarak sayılabilir seçim ister (Bölüm 7).
:::

::: solution exr:oar-normal-product
1. $\beta'_i > 0$ olan $\omega^{\beta_1 + \beta'_i} \cdot c'_i$ terimlerinin üsleri, @prop:oar-add-laws içindeki madde 3 gereğince kesin azalır ve hepsi $\beta_1 = \beta_1 + 0$ üssünün üstündedir. Son terim $\alpha \cdot c'_m$, $\omega^{\beta_1} \cdot (c_1 c'_m) + \rho$ biçimindedir ve üsleri en çok $\beta_1$'dir. Dolayısıyla terimler yazıldığı gibi normal biçimdedir ve baştaki üs $\beta_1 + \beta'_1$'dir. $\alpha'$ bir doğal sayı olduğunda bu $\beta_1 + 0$ olur.
2. Tümevarımla: $\alpha^{n + 1} = \alpha^n \cdot \alpha$ ordinalinin baştaki üssü $\beta_1 \cdot n + \beta_1 = \beta_1 \cdot (n + 1)$'dir.
3. $\alpha \ge \omega$ ise $\beta_1 \ge 1$. 2. madde ve @lem:oar-normal-bound gereğince $\omega^{\beta_1 \cdot n} \le \alpha^n < \omega^{\beta_1 \cdot n + 1} \le \omega^{\beta_1 \cdot (n + 1)}$. Supremum alınırsa, @prop:oar-exp-laws içindeki madde 7 ve @prop:oar-mul-laws içindeki madde 8 gereğince $\alpha^\omega = \sup_n \omega^{\beta_1 \cdot n} = \omega^{\beta_1 \cdot \omega}$. Böylece $(\omega^2 + 1)^\omega = \omega^{2 \cdot \omega} = \omega^\omega$ ve $(\omega^\omega + \omega)^\omega = \omega^{\omega \cdot \omega} = \omega^{\omega^2}$.
:::

::: solution exr:oar-cantor-paper
Bir özet. Cantor, ordinal sayıların toplamını ve çarpımını, iyi sıralı kümelerin toplamı ve çarpımı üzerinden tanımlar [@cantor1897]; bunları sıra tipleri için 1895'te tanımlamıştı [@cantor1895]. Toplam, @def:oar-ordered-sum tanımındaki gibi, birinci kümenin ardından ikinci kümenin gelmesidir. Bu makalede çarpılanı solda, çarpanı sağda yazar, biz de öyle yapıyoruz, dolayısıyla $\omega \cdot 2$, $\omega$'nın iki kez alınmasıdır. 1883 tarihli önceki çalışması ters sırayı kullanmıştı. Kuvvetler ve normal biçim üzerine paragrafları ikinci sayı sınıfının sayılarını, yani sayılabilir ordinalleri ele alır ve 19. paragraf bunların her birini, @thm:oar-cantor-normal-form teoremindeki gibi, $\omega$ tabanında yazar. 20. paragraf epsilon sayılarını, yani $\omega^\xi = \xi$ denkleminin çözümlerini ve bunların en küçüğü olan $\varepsilon_0$'ı ele alır. Bizim teorimiz yalnızca sayılabilir ordinalleri değil, bütün ordinalleri kapsar, çünkü sonlu ötesi özyineleme (Bölüm 4) işlemleri hepsi için aynı anda tanımlar.
:::

::: solution exr:oar-goodstein-paper
Rathjen'in anlatımına [@rathjen2015] dayanan bir özet. Kısıtlı ordinal teoremi, $\varepsilon_0$'ın altındaki kesin azalan her ordinal dizisinin sonlu olduğunu söyler. Goodstein bunun, doğal sayılar hakkında bir önermeye denk olduğunu ispatladı [@goodstein1944]: kalıtsal yazımda taban değiştirerek ve çıkararak kurulan dizilerin $0$'a ulaştığı. @def:oar-goodstein tanımındaki diziler bu türdendir. @thm:oar-goodstein teoreminin ispatı ordinallerden sayılara giden yöndür: $0$'a ulaşmayan bir dizi, $\varepsilon_0$'ın altında sonsuz bir azalan dizi verirdi. Gentzen, Peano aritmetiğinin tutarlılığını $\varepsilon_0$'a kadar sonlu ötesi tümevarımla ispatlamıştı [@gentzen1936], bu yüzden bu tümevarımın yalnızca sayılardan söz eden bir biçimi ilgi çekiciydi. Goodstein makalesine ilk başta Gentzen'in teoremine atıfla ad vermişti.
:::

::: solution exr:oar-kirby-paris
Bir özet. Kirby ve Paris, “her Goodstein dizisi $0$'a ulaşır” önermesinin Peano aritmetiğinde ifade edilebildiğini ama ispatlanamadığını gösterdi [@kirby1982]. İspatları aritmetiğin standart olmayan modellerini kullanır. Hidra oyununda bir oyuncu sonlu bir ağacın başlarını keser ve ağaç her kesimden sonra yeni başlar çıkarır. Her ağaç $\varepsilon_0$'ın altında bir ordinali gösterir ve her kesim onu düşürür, dolayısıyla her oyun biter. Kirby ve Paris bu olgunun da Peano aritmetiğinde ispatlanamayacağını gösterir. @thm:oar-goodstein teoremiyle bir çelişki yoktur: bizim ispatımız ZF içinde işler; ZF, $\varepsilon_0$'ın iyi sıralı olduğunu ispatlayabilir ve böylece Peano aritmetiğinden fazlasını ispatlar.
:::
