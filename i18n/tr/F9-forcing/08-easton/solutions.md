---
title: Çözümler
source: content/F9-forcing/08-easton/solutions.md
source_hash: "7c390283"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:east-opening
1. Birinci ve dördüncü liste. $(1, 3, 2, 5)$ listesinde değerler azalır. $(1, 2, \omega, \omega + 1)$ listesinde $\aleph_2$'deki değerin kofinalitesi $\aleph_0$'dır. Dördüncü listede $\operatorname{cf}(\aleph_{\omega_2}) = \aleph_2 > \aleph_1$ olur ve sonraki iki değer düzenlidir ve yeterince büyüktür.
2. $\aleph_{\omega_1 \cdot 2}$'nin kofinalitesi $\aleph_1$'dir. Bu yüzden yasalar onu $2^{\aleph_0}$ için dışlamaz, kofinalite yasası ise onu $2^{\aleph_1}$ için dışlar.
3. Sıra yasası gereğince $2^{\aleph_0} \le \aleph_5$. Bu yüzden değer $\aleph_1, \dots, \aleph_5$ kardinallerinden biridir. Yasalar bunların hiçbirini dışlamaz.
4. $2^{\aleph_0} = 2^{\aleph_1}$ olmak üzere $\kappa = \aleph_0$ ve $\lambda = \aleph_1$ alın. $\aleph_0$'daki yasa kofinalitenin en az $\aleph_1$ olduğunu, $\aleph_1$'deki yasa ise en az $\aleph_2$ olduğunu verir. Örneğin ortak değer $\aleph_{\omega_1}$ değildir.
:::

::: answer chk:east-one
1. $\operatorname{cf}(\lambda) = \aleph_1$. Bu yüzden $2^{\aleph_0} = \aleph_{\omega_1}$, $2^{\aleph_1} = \aleph_{\omega_1 + 1}$ ve $2^{\aleph_{\omega_1}} = \aleph_{\omega_1 + 1}$.
2. Her antizincirin büyüklüğü en çok $\kappa$'dır ve $\kappa \le \mu$.
3. @thm:pcar-add-subsets gereğince kardinaller korunur ve $2^{\aleph_1} \ge \aleph_\omega$. Kofinalite yasası $\aleph_\omega$'yı dışlar, bu yüzden $2^{\aleph_1} \ge \aleph_{\omega + 1}$. $M$'de kısmi sıralı kümenin en çok $\aleph_\omega^{\aleph_1} = \aleph_{\omega + 1}$ elemanı vardır ve @prop:cof-gch-powers gereğince $\aleph_{\omega + 1}^{\aleph_1} = \aleph_{\omega + 1}$. Bu yüzden @prop:pcar-power-bound, $2^{\aleph_1} \le \aleph_{\omega + 1}$ verir.
:::

::: answer chk:east-two
1. Yalnızca $\omega_3$. $M[G_0]$'da $2^{<\omega_2} = 2^{\aleph_1} = \aleph_3$ olur. Kısmi sıralı küme $\omega_2$-kapalıdır, bu yüzden $\omega_1$ ve $\omega_2$ korunur. İlk satırı $2^{\omega_1}$'deki $\aleph_3$ fonksiyonun hepsini $\omega_2$ adımda listeler, bu yüzden $\omega_3$'ün büyüklüğü $\aleph_2$ olur. $\omega_4$-zincir koşulu geri kalanları korur.
2. $2^{\aleph_2} = \aleph_3$. İspattaki gibi $M[G_0]$'daki sınırı kullanırız, bu kez $\omega_4$ ile. Orada $\aleph_5^{\aleph_4} = 2^{\aleph_4} = \aleph_5$ olur. Bu yüzden kötü modelde $\mathcal{P}(\omega_4)$'ün en çok $|\omega_5|$ elemanı vardır ve $\omega_5$ bu modelin üçüncü sayılamaz kardinalidir.
3. İki adım yeter: önce $\operatorname{Fn}(\omega_4 \times \omega_1, 2, \omega_1)$, sonra $\operatorname{Fn}(\omega_2 \times \omega, 2)$. Birinci adımdan sonra $2^{\aleph_1} = 2^{\aleph_2} = \aleph_4$ olur. İkinci adımda sayılar $\aleph_2^{\aleph_0} = \aleph_2$ ve $\aleph_2^{\aleph_1} = \aleph_2^{\aleph_2} = \aleph_4$'tür.
4. $\aleph_7^{\aleph_1} = \aleph_7 \cdot \aleph_6 \cdot \aleph_5^{\aleph_1} = \aleph_7$, çünkü $\aleph_5^{\aleph_1} = (2^{\aleph_1})^{\aleph_1} = \aleph_5$.
:::

::: answer chk:east-lemma
1. “Bir değer” kısmında özyinelemenin sayılabilir bir $\zeta$ aşamasında durması gerekmez. Birinci koordinatların antizincirinin büyüklüğü $\aleph_1$ olabilir ve o zaman $\mathbb{Q}$'da ikinci koordinatlar için bir alt sınır bulunması gerekmez.
2. Evet. $M[G \times H]$'de $\omega$'dan $\omega_1^M$ üzerine örten bir fonksiyon, lemmanın 2. maddesi gereğince $M[G]$'de olurdu. $\mathbb{P}$'nin ccc özelliği bunu dışlar.
3. Evet. $\lambda = \aleph_0$ olsun ve $\mathbb{P}_1$'in jenerik fonksiyonunun bir satırını alın. Bu, $M[H]$'de olan ve $M$'de olmayan, $\omega_1$'den 2'ye bir fonksiyondur. $M[G]$'de olsaydı, @thm:pcar-product gereğince $M[G] \cap M[H] = M$ içinde olurdu.
4. Bütün dizinin bir alt sınırını hiçbir zaman kullanmayız. Her $\xi < \lambda^+$ adımında daha önceki koşulların bir sınırını kullanırız. İki $\eta < \xi$ indisi için $q_\xi$ koşulu yeter.
:::

::: answer chk:east-product
1. Tanımsız bir $p(\kappa)$ ile $p(\kappa) = \emptyset$ arasındaki fark dışında, bir koşul $\mathbb{P}_0 \times \mathbb{P}_1$'de bir ikilidir. Destekler sonludur, bu yüzden hepsine izin vardır.
2. Hiçbiri değildir. $\aleph_\omega$'nın kofinalitesi $\aleph_0$'dır. $\aleph_{\omega_n}$'nin kofinalitesi $\aleph_n$'dir ve bunun $\aleph_n$'den büyük olması gerekir.
3. Koordinatları $\aleph_0$ ve $\aleph_1$'dir, kısmi sıralı kümeleri de $\operatorname{Fn}(\omega_2 \times \omega, 2)$ ve $\operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)$'dir. $\aleph_2$-zincir koşulunu sağlar.
4. $\operatorname{Fn}(E(\lambda) \times \lambda, 2, \lambda)$ kısmi sıralı kümesi $\lambda^+$-kapalı değildir. $\xi < \lambda$ için $p_\xi$, $\eta < \xi$ olan bütün $(0, \eta)$ noktalarında 0 değerini alsın. $\lambda$ uzunluğundaki bu dizinin alt sınırı yoktur, çünkü bir sınırın $\lambda$ elemanı olurdu.
:::

::: answer chk:east-theorem
1. $2^{\aleph_1} = \aleph_2$, çünkü $\aleph_2$ kardinali $\aleph_1$'den büyüktür, düzenlidir ve en az $E(\aleph_0)$'dır. $\aleph_3$ için, en az $\aleph_{\omega_3}$ olan ve kofinalitesi $\aleph_3$'ten büyük olan bir kardinal gerekir. Bu $\aleph_{\omega_3 + 1}$'dir. $2^{\aleph_4}$ de aynı kardinaldir.
2. $\kappa \in \operatorname{dom}(E)$ için $\nu = E(\kappa)$ eşitliği. Bu eşitlik, $\mu \le \kappa$ için $E(\kappa) \ge E(\mu)$ olmasını kullanır.
3. Evet, örneğin $\mathbb{P}_E$ sonsuzsa $\theta = |\mathbb{P}_E|^+$ ile. Bu kadar büyük bir $\theta$, daha küçük kardinalleri korumaya yardım etmez.
4. Kısmi sıralı küme $\aleph_{\omega + 1}$-kapalıdır. Bu yüzden @thm:pcar-closed gereğince hiçbir $\aleph_n$ yeni bir alt küme kazanmaz ve $\aleph_{\omega + 1}$ dahil, ona kadar hiçbir kardinal kaybolmaz.
:::

::: answer chk:east-class
1. Bir $\tau$ adının değerinin rankı en çok $\tau$'nun rankıdır ve bu, $M$'nin bir ordinalidir. $g$ kümesi, $M$'nin bütün $\beta$ ordinalleri için $(n, \beta)$ ikilileri içerir. Bu yüzden rankı $M$'nin her ordinalinden büyüktür.
2. Daha Adım 1 başarısız olur. $G \cap \operatorname{Fn}(\omega, \alpha)$ kümesi $\operatorname{Fn}(\omega, \alpha)$ üzerinde bir jenerik filtre değildir, çünkü $g(n) \ge \alpha$ olan bir $n$ vardır ve $G \cap \operatorname{Fn}(\omega, \alpha)$'nın hiçbir elemanı $n$'deki değeri belirlemez. Bir küme ile kapalı bir sınıfa ayıran bir kesim yoktur.
3. Her koşul $M$'nin bir elemanıdır, bu yüzden $M$'de bir kümedir. Tanım kümesi $M$'nin bir öz sınıfı olan bir fonksiyon $M$'nin elemanı değildir.
:::

::: answer chk:east-singular
1. Bütün $2^{\aleph_n}$ değerleri $\aleph_{\omega + 3}$'tür. Bu, $\aleph_\omega$'nın üstünde düzenli bir kardinaldir. Bu yüzden $2^{\aleph_\omega} = \aleph_{\omega + 3}$.
2. Burada $\rho = \aleph_{\omega_1}$'dir ve kofinalitesi $\aleph_1$'dir. Bu yüzden $2^{\aleph_{\omega_1}} = \aleph_{\omega_1 + 1}$.
3. $f(\alpha) < \kappa_{r(\alpha)}$ olan bir $r(\alpha) < \alpha$ bulmak için. Bunun için $\kappa_\alpha$, daha önceki $\kappa_\beta$'ların supremumu olmalıdır.
4. Hayır. Supremumu $\aleph_{\omega_1}$ olan sürekli artan bir dizide, $\alpha$ limit olduğunda $\kappa_\alpha$ kardinalleri limit kardinaldir. Bu yüzden $\kappa_\alpha$'nın ardıl kardinal olduğu yerler durağan bir küme değildir.
:::

::: answer chk:east-computing
1. $\aleph_\omega$ tekildir. $2^{\aleph_n}$ değerlerinin supremumu $\aleph_{\omega + 1}$'dir, bu yüzden $\sigma = \omega + 1$. Kofinalitesi $\aleph_\omega$'dan büyüktür, bu yüzden $\pi = \omega + 1$. $3 \le \omega + 1$ olduğundan cevap $\aleph_{\omega + 1}$'dir.
2. $\aleph_0$ ve $\aleph_3$.
3. Sıra yasası. Birinci kural $2^{\aleph_3} = \aleph_6$ verir ve $\aleph_5 < \aleph_6$.
4. Yalnızca $\alpha = 0$ ve $\alpha = \omega$ için. Değerler $\aleph_1$ ve $\aleph_{\omega + 1}$'dir. $1 \le n < \omega$ için, $n \ge 2$ ise Adım 4 $\aleph_n^{\aleph_0} = \aleph_n$ verir, Adım 3 ise $\aleph_1^{\aleph_0} = 2^{\aleph_0} = \aleph_1$ verir.
:::

## Alıştırmalar

::: solution exr:east-second-value
Yasalar, en az $\aleph_4$ olan ve kofinalitesi en az $\aleph_2$ olan bir değer ister. $\aleph_4$, $\aleph_5$ ve $\aleph_{\omega + 1}$ kardinalleri düzenlidir ve yeterince büyüktür, ayrıca $\operatorname{cf}(\aleph_{\omega_2}) = \aleph_2$. Bu yüzden bu dördüne izin vardır. $\aleph_3$ kardinali çok küçüktür, $\aleph_\omega$ ve $\aleph_{\omega_1}$'in kofinaliteleri ise $\aleph_0$ ve $\aleph_1$'dir. Genel olarak izin verilen değerler, $\operatorname{cf}(\nu) \ge \aleph_2$ olan $\nu \ge \aleph_4$ kardinalleridir.
:::

::: solution exr:east-omega-one
$\operatorname{cf}(\aleph_{\omega_1}) = \aleph_1 > \aleph_0$, bu yüzden kofinalite yasası $\aleph_0$'da sağlanır ve sıra yasası tek bir değer hakkında hiçbir şey söylemez. $\aleph_\alpha$, $\alpha < \omega_1$ olmak üzere tekil olsun. O zaman $\alpha$ sayılabilir bir limit ordinaldir, bu yüzden $\operatorname{cf}(\aleph_\alpha) = \operatorname{cf}(\alpha) = \omega$. Demek ki daha küçük hiçbir tekil kardinal mümkün değildir. $2^{\aleph_1}$ için yasalar en az $\aleph_{\omega_1}$ olan bir değer ve en az $\aleph_2$ olan bir kofinalite ister. Böyle en küçük kardinal $\aleph_{\omega_1 + 1}$'dir.
:::

::: solution exr:east-cube
$\aleph_2^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_2$. Hausdorff formülü $\aleph_3^{\aleph_0} = \aleph_3 \cdot \aleph_2^{\aleph_0} = \aleph_3$ verir. Aynı biçimde $\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0}$. Tümevarımla, bütün $n \ge 2$ için $\aleph_n^{\aleph_0} = \aleph_n$.
:::

::: solution exr:east-bad-tables
Plan 1, 2 ve 4 Easton fonksiyonu değildir.

1. Kofinalite yasası $\aleph_1$'de sağlanmaz, çünkü $\operatorname{cf}(\aleph_{\omega_1}) = \aleph_1$.
2. $\operatorname{cf}(\aleph_{\omega_n}) = \aleph_n$, bu yüzden yasa hiçbir $\aleph_n$'de sağlanmaz. $n = 0$ için değer $\aleph_\omega$'dır.
3. $\operatorname{cf}(\aleph_{\omega_{n + 1}}) = \aleph_{n + 1} > \aleph_n$ ve değerler artar. Bu yüzden bu bir Easton fonksiyonudur.
4. $\operatorname{cf}(\aleph_{\omega_5 + \omega}) = \aleph_0$, bu yüzden yasa $\aleph_{\omega + 1}$'de sağlanmaz.
:::

::: solution exr:east-upper-values
1. $\operatorname{cf}(\lambda) = \aleph_4$. $2^{\aleph_0} = \aleph_1$ ve $2^{\aleph_1} = \aleph_2$ olur. $\mu = \aleph_2$ ve $\mu = \aleph_3$ için $\lambda$'nın kofinalitesi $\mu$'den büyüktür, bu yüzden $2^\mu = \aleph_{\omega_4}$. $\aleph_4 \le \mu < \aleph_{\omega_4}$ için $2^\mu = \aleph_{\omega_4 + 1}$ olur. $\mu \ge \aleph_{\omega_4}$ için $2^\mu = \mu^+$ olur ve $\mu = \aleph_{\omega_4}$ için bu da $\aleph_{\omega_4 + 1}$'dir.
2. $\mu < \kappa$ için ve $\mu \ge \lambda$ için teorem $2^\mu = \mu^+$ verir. $\kappa \le \mu < \lambda$ olsun. $\mu^+ = \lambda$ ise $\lambda$ düzenlidir ve $\operatorname{cf}(\lambda) > \mu$. Bu yüzden $2^\mu = \lambda = \mu^+$. $\mu^+ \ne \lambda$ ise $\mu^+ < \lambda \le 2^\mu$.
:::

::: solution exr:east-equal-powers
$\operatorname{Fn}(\omega_2 \times \omega, 2)$ alın; bu, $\kappa = \aleph_0$ ve $\lambda = \aleph_2$ ile @thm:east-one durumudur. $\aleph_2$'nin kofinalitesi $\aleph_0$'dan ve $\aleph_1$'den büyüktür. Bu yüzden $2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$. Evet, birebir örten bir fonksiyon vardır, çünkü bu modelde her iki kümenin de büyüklüğü $\aleph_2$'dir.
:::

::: solution exr:east-strict
1. $E(\aleph_0) = \aleph_2$ ve $E(\aleph_1) = \aleph_3$ olsun. Bu bir Easton fonksiyonudur. @thm:east-easton gereğince $2^{\aleph_0} = \aleph_2 < \aleph_3 = 2^{\aleph_1}$ olan bir model vardır.
2. $\kappa = \aleph_0$ ile @thm:east-one gereğince $\operatorname{cf}(\lambda) > \aleph_0$ gerekir ve o zaman $2^{\aleph_0} = \lambda$. $\lambda = \aleph_1$ için CH doğrudur. $\lambda > \aleph_1$ için, $\operatorname{cf}(\lambda) > \aleph_1$ ise $2^{\aleph_1} = \lambda$, $\operatorname{cf}(\lambda) = \aleph_1$ ise $2^{\aleph_1} = \lambda^+$ olur. Demek ki kullanılacak olanlar, kofinalitesi $\aleph_1$ olan $\lambda > \aleph_1$ kardinalleridir. En küçüğü $\aleph_{\omega_1}$'dir. Bu, $2^{\aleph_0} = \aleph_{\omega_1}$ ve $2^{\aleph_1} = \aleph_{\omega_1 + 1}$ verir.
:::

::: solution exr:east-size
1. @thm:east-easton ispatı, $\nu = E(\lambda)$ olmak üzere $|\mathbb{P}_E^{\le \lambda}| \le \nu$ olduğunu gösterir. $\alpha < E(\lambda)$ için $p_\alpha$'nın tanım kümesi $\{\lambda\}$ ve değeri $p_\alpha(\lambda) = \{((\alpha, 0), 0)\}$ olsun. Bunlar $E(\lambda)$ tane farklı koşuldur.
2. *Üst sınır.* Bir koşul, $2^{\aleph_0} = \aleph_1$ kümeden biri olan desteğiyle ve parçalarıyla belirlenir. $\aleph_n$'deki parça, büyüklüğü $\aleph_{n + 2}$ olan bir kümenin elemanıdır. Bu yüzden en çok $\aleph_1 \cdot \aleph_\omega^{\aleph_0}$ koşul vardır ve GCH gereğince bu $\aleph_{\omega + 1}$'dir. *Alt sınır.* Burada sayılamaz düzenli limit kardinal yoktur, bu yüzden her desteğe izin vardır. $h(n) < \omega_{n + 2}$ olan her $h$ fonksiyonu için $p_h(\aleph_n) = \{((h(n), 0), 0)\}$ olsun. Bu $h$'lerin sayısı $\prod_n \aleph_{n + 2}$'dir. @thm:cof-konig gereğince bu, $\sum_n \aleph_{n + 1} = \aleph_\omega$'dan büyüktür.
:::

::: solution exr:east-constant
1. Bütün $n \in \omega$ için $E(\aleph_n) = \aleph_{\omega + 1}$ olsun. Fonksiyon sabittir ve $\aleph_{\omega + 1}$ düzenlidir ve her $\aleph_n$'den büyüktür. Bu yüzden bu bir Easton fonksiyonudur ve @thm:east-easton modeli verir. $\aleph_{\omega + 1}$ kardinali düzenlidir ve tanım kümesinde değildir. Kuvveti, kofinalitesi $\aleph_{\omega + 1}$'den büyük olan en küçük $\nu > \aleph_{\omega + 1}$'dir. Bu $\aleph_{\omega + 2}$'dir.
2. $2^{<\aleph_\omega} = \aleph_{\omega + 1} = 2^{\aleph_0}$. @eq:east-singular-power gereğince $2^{\aleph_\omega} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_{\omega + 1}$ elde ederiz. Bunun için model hakkında hiçbir bilgi gerekmez.
:::

::: solution exr:east-strong-limit
$\kappa$, kofinalitesi $\omega_1$ olan bir limit kardinaldir. Tekilse @thm:east-silver, $2^\kappa = \kappa^+$ verir. Tekildir: düzenli bir $\kappa$, $\omega_1$ olurdu ve bu güçlü limit kardinal değildir. @thm:cof-power-cof gereğince $\kappa^+ \le \kappa^{\aleph_1} \le \kappa^\kappa = 2^\kappa = \kappa^+$ olur.

$\omega$'dan $\kappa$'ya bir fonksiyon sınırlıdır, çünkü $\operatorname{cf}(\kappa) > \omega$. Bu yüzden $\kappa^{\aleph_0} \le \sum_{\alpha < \kappa} |\alpha|^{\aleph_0}$. Her terim, sonsuz bir $\mu < \kappa$ için en çok $2^{\mu}$'dür, dolayısıyla $\kappa$'dan küçüktür. Bu yüzden toplam en çok $\kappa$'dır.
:::

::: solution exr:east-konig-check
Önce, $\operatorname{cf}(\aleph_\pi) > \aleph_\beta$. Adım 2.1'de değer, Adım 1'den geçmiş olan tablodan bir değerdir ya da bu özelliği taşıyacak şekilde seçilmiş bir kardinaldir. Adım 2.2'de değer, bu özelliği taşıyan $\aleph_\sigma$'dır ya da $\sigma \ge \beta$ olmak üzere düzenli $\aleph_{\sigma + 1}$ kardinalidir.

- *Cevabı Adım 3 verir.* O zaman $\alpha \le \pi$ ve cevap $\pi$'dir. $\operatorname{cf}(\aleph_\pi) > \aleph_\beta = \operatorname{cf}(\aleph_\alpha)$ olur, bu yüzden $\pi \ne \alpha$. Dolayısıyla $\pi > \alpha$.
- *Cevabı Adım 4 verir.* Burada $\aleph_\beta = \operatorname{cf}(\aleph_\alpha)$, $\operatorname{cf}(\aleph_\alpha)$'dan küçük değildir. Bu yüzden cevap $\alpha + 1$'dir.
:::

::: solution exr:east-gimel
1. Düzenli $\kappa$ için $\kappa^{\operatorname{cf}(\kappa)} = \kappa^\kappa = 2^\kappa$ olur.
2. @eq:east-singular-power gereğince $2^\kappa = \rho^{\operatorname{cf}(\kappa)}$ olur. Birinci durumda $\mu \ge \operatorname{cf}(\kappa)$ ve $2^\mu = \rho$ olan bir $\mu < \kappa$ alın. O zaman $\rho^{\operatorname{cf}(\kappa)} = 2^\mu = \rho$. İkinci durumda $\rho$, uzunluğu $\operatorname{cf}(\kappa)$ olan kofinal bir dizi için $2^{\kappa_\alpha}$ değerlerinin supremumudur ve bu değerlerin hiçbiri değildir. Bu yüzden $\operatorname{cf}(\rho) = \operatorname{cf}(\kappa)$ ve $2^\kappa = \rho^{\operatorname{cf}(\rho)}$.

$\kappa$ üzerinde tümevarımla bu, $2^\kappa$'yı gimel fonksiyonundan verir: $\kappa$'ya geldiğimizde bütün $\mu < \kappa$ için $2^\mu$'yü biliriz, bu yüzden $\rho$'yu ve hangi durumda olduğumuzu da biliriz.
:::

::: solution exr:east-count-lists
1. `examples/F9/easton` içindeki `Allowed` programı bir listeyi test eder ve `Lists(4, 6)` bütün $6^4 = 1296$ listeyi dolaşır. 90 liste bulur.
2. $\aleph_0, \dots, \aleph_{n + 1}$ için son indisi $v$ olan iyi bir liste, son indisi $u \le v$ olan iyi bir listeden gelir ve ikinci yasa $v > n + 1$ olmasını ister. Bu yüzden $v > n + 1$ ise $a_{n + 1}(v) = \sum_{u \le v} a_n(u)$, değilse $a_{n + 1}(v) = 0$. İlk satır $a_0(v) = 1$'dir.

| $v$ | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $a_0(v)$ | 1 | 1 | 1 | 1 | 1 | 1 |
| $a_1(v)$ | 0 | 2 | 3 | 4 | 5 | 6 |
| $a_2(v)$ | 0 | 0 | 5 | 9 | 14 | 20 |
| $a_3(v)$ | 0 | 0 | 0 | 14 | 28 | 48 |

Son satırın toplamı $14 + 28 + 48 = 90$'dır.
:::

::: solution exr:east-inaccessible
1. $E$'nin tanım kümesi $\{\theta\}$ ve değeri $E(\theta) = \theta^{++}$ olsun. Değer düzenlidir ve $\theta$'dan büyüktür. Bu yüzden bu bir Easton fonksiyonudur. @thm:east-easton gereğince kardinaller ve kofinaliteler korunur ve $M[G]$'de $2^\theta = \theta^{++}$ olur. Kısmi sıralı küme $M$'de $\theta$-kapalıdır. Bu yüzden $\mu < \theta$ kardinallerinin yeni alt kümesi yoktur ve $2^\mu = \mu^+$, $M$'deki gibi doğrudur. Dolayısıyla GCH $\theta$'da bozulur ve altında hiçbir yerde bozulmaz. $\theta$ kardinali hâlâ düzenli, sayılamaz ve güçlü limit kardinaldir, bu yüzden erişilemezdir. $\mu < \theta$, $M[G]$'de erişilemez olsun. O zaman $\mu$, $M$'de düzenlidir ve $\eta < \mu$ için $2^\eta < \mu$, $M$'de de doğrudur. Bu yüzden $\mu$, $M$'de erişilemez olurdu. Bu olanaksızdır ve $\theta$ ilk erişilemez kardinaldir.
2. Evet. Kardinaller ve kofinaliteler korunur, bu yüzden $\theta$, $M[G]$'de düzenli ve sayılamazdır. $\mu < \theta$ olsun. O zaman $\mu \le \kappa < \theta$ olan düzenli bir $\kappa$ vardır ve $2^\mu \le 2^\kappa = \kappa^{++} < \theta$. Bu yüzden $\theta$ güçlü limit kardinaldir. $E$'nin tanım kümesinde değildir. Teoremin 3. maddesi gereğince $2^\theta$, $\operatorname{cf}(\nu) > \theta$ olan ve bütün düzenli $\kappa < \theta$ için $\nu \ge \kappa^{++}$ olan en küçük $\nu > \theta$'dır. Bu $\theta^+$'dır.
:::

::: solution exr:east-class-countable
1. $\alpha > 0$, $M$'nin bir ordinali ve $g_\alpha(n) = \bigcup G(\alpha, n)$ olsun. $(\alpha, n)$'de tanımlı olan koşullar yoğundur. Bu yüzden $g_\alpha$, $\omega$'dan $\alpha$'ya bir fonksiyondur. $\gamma < \alpha$ için, en az bir $n$ için $p(\alpha, n) = \gamma$ olan $p$ koşulları yoğundur. Bu yüzden $g_\alpha$, $\alpha$ üzerine örtendir. $M[G]$'dedir, çünkü $(n, \gamma)$'nın adı ile $\{((\alpha, n), \gamma)\}$ koşulundan oluşan bütün ikililerin kümesi onun için bir addır. $M[G]$'nin ordinalleri $M$'nin ordinalleridir, çünkü bir adın değerinin rankı en çok adın rankıdır.
2. $\mathbb{P}_\beta$, $\operatorname{dom}(p) \subseteq \beta \times \omega$ olan bütün $p \in \mathbb{P}$'lerin kümesi olsun. Bu, $M$'de bir kümedir. $D \in M$, $\mathbb{P}_\beta$'da yoğun olsun. $\beta \times \omega$'ya kısıtlaması $D$'de olan bütün $p \in \mathbb{P}$'lerin sınıfı $\mathbb{P}$'de yoğundur ve tanımlanabilirdir. Bu yüzden $G$ bu sınıfla kesişir ve $G_\beta$, $D$ ile kesişir. Böylece $G_\beta$, $M$ üzerinde $\mathbb{P}_\beta$'da jeneriktir ve @thm:fnam-zfc gereğince $M[G_\beta]$ bir ZFC modelidir. Bir $\tau \in M$ adı bir kümedir. Bu yüzden onun içindeki ve içindeki adların içindeki bütün koşullar aynı $\mathbb{P}_\beta$'dadır ve $\tau$'nun değeri $M[G_\beta]$'dadır. Bu yüzden $M[G] = \bigcup_\beta M[G_\beta]$.
3. $X \in M[G]$'nin, $\omega$'nın $M[G]$'de olan bütün alt kümelerinin kümesi olduğunu varsayalım. O zaman en az bir $\beta$ için $X \in M[G_\beta]$. Bu model geçişkendir, bu yüzden $X$'in bütün elemanları $M[G_\beta]$'dadır. $\delta$, $M[G_\beta]$'nın ilk sayılamaz ordinali olsun. 1. madde gereğince $M[G]$'de $\omega$'dan $\delta$ üzerine örten bir $g_\delta$ fonksiyonu vardır. $R$, $g_\delta(m) < g_\delta(n)$ olan bütün $(m, n)$ ikililerinin kümesi olsun. $M$'de $\omega \times \omega$ ile $\omega$ arasında birebir örten bir fonksiyonla $R$'yi $\omega$'nın bir alt kümesi olarak kodlarız. Kod $M[G]$'dedir, bu yüzden $X$'tedir ve $R \in M[G_\beta]$. $M[G_\beta]$'da $R$ bağıntısı $\omega$'dan bir ordinal üzerine örten bir fonksiyon verir. Ne $(m, n)$ ne de $(n, m)$ $R$'de ise $m$ ile $n$'yi özdeşleştiririz ve $n$'yi öncüllerinin sıra tipine göndeririz. Bu, $g_\delta$ fonksiyonudur. Bu yüzden $\delta$, $M[G_\beta]$'da sayılabilirdir ve bu bir çelişkidir.
:::

::: solution exr:east-silver-two
$\kappa = \aleph_{\omega_1}$, $\theta = \omega_1$ ve $\kappa_\alpha = \aleph_\alpha$ olsun. Dizi süreklidir ve bütün $\mu < \kappa$ için $2^\mu < \kappa$.

*Lemma.* $F$, $f(\alpha) \in A_\alpha$ olan $f$ fonksiyonlarının hemen hemen ayrık bir ailesi olsun ve $S = \{\alpha < \theta : |A_\alpha| \le \kappa_\alpha^{++}\}$ durağan olsun. O zaman $|F| \le \kappa^{++}$.

*İspat.* $\alpha \in S$ için $A_\alpha \subseteq \kappa_\alpha^{++}$ varsayabiliriz. $F_{f, T}$ ve $F_f$'yi @lem:east-next-values ispatındaki gibi tanımlarız. $\alpha \in T$ için, $g \in F_{f, T}$ olmak üzere $g(\alpha) \le f(\alpha)$ değerleri, büyüklüğü en çok $\kappa_\alpha^+$ olan bir kümede bulunur. Bu yüzden o lemma $|F_{f, T}| \le \kappa^+$ verir ve $|F_f| \le 2^\theta \cdot \kappa^+ = \kappa^+$. $|F| > \kappa^{++}$ olduğunu varsayalım ve $F' \subseteq F$'nin büyüklüğü $\kappa^{++}$ olsun. O zaman $\bigcup_{f \in F'} F_f$'nin büyüklüğü en çok $\kappa^{++}$'dır ve dışında bir $g \in F$ vardır. Her $f \in F'$ için $\{\alpha \in S : g(\alpha) \le f(\alpha)\}$ kümesi durağan değildir. Bu yüzden durağan bir küme üzerinde $f(\alpha) < g(\alpha)$ olur ve $f \in F_g$. Dolayısıyla $\kappa^{++} = |F'| \le |F_g| \le \kappa^+$ olur ve bu bir çelişkidir.

*Sonuç.* $X \subseteq \kappa$ için $f_X(\alpha) = X \cap \kappa_\alpha$ fonksiyonları hemen hemen ayrıktır. $\alpha$'daki değerleri, büyüklüğü $\aleph_{\alpha + 2} = \kappa_\alpha^{++}$ olan $\mathcal{P}(\kappa_\alpha)$'dadır. Bu yüzden $2^\kappa \le \kappa^{++} = \aleph_{\omega_1 + 2}$.
:::

::: solution exr:east-increasing
1. $B_0 \subseteq B_1 \subseteq \dots$ ve $|B_n| \le \aleph_n$ olacak şekilde $B = \bigcup_n B_n$ yazın. $g(0) = 0$ olsun ve $n \ge 1$ için $g(n)$, bütün $f \in B_{n - 1}$ üzerinden $f(n) + 1$'in supremumu olsun. Bunlar, düzenli $\omega_n$ kardinalinin altında en çok $\aleph_{n - 1}$ ordinaldir, bu yüzden $g(n) < \omega_n$. $f \in B_m$ ise bütün $n > m$ için $f \in B_{n - 1}$. Bu yüzden bütün $n > m$ için $f(n) < g(n)$.
2. $\xi$ üzerinde özyineleme kullanırız. $\xi < \omega_{\omega + 1}$ olmak üzere, bütün $\eta < \xi$ için $f_\eta$ verilmiş olsun. $B = \{f_\eta : \eta < \xi\}$ kümesinin en çok $\aleph_\omega$ elemanı vardır. 1. madde, bütün $\eta < \xi$ için $f_\eta <^* f_\xi$ olan bir $f_\xi$ fonksiyonu verir.
3. $|\Pi| \le \aleph_\omega^{\aleph_0} \le 2^{\aleph_\omega} = \aleph_{\omega + 1}$. $(h_\xi)_{\xi < \omega_{\omega + 1}}$, gerekirse tekrarlarla, $\Pi$'nin bütün elemanlarının bir listesi olsun. 2. maddede $B = \{f_\eta : \eta < \xi\} \cup \{h_\xi\}$ alırız. O zaman her $\xi$ için $h_\xi <^* f_\xi$.
4. $(f_\xi)$ Shelah'ın dizisi olsun ve $|C| \le \aleph_\omega$ olduğunu varsayalım. Her $h \in C$ için $h <^* f_{\xi(h)}$ olan bir $\xi(h)$ seçin. $\aleph_{\omega + 1}$ kardinali düzenlidir, bu yüzden öyle bir $\xi < \omega_{\omega + 1}$ vardır ki bütün $h \in C$ için $\xi(h) \le \xi$ olur. $C$'nin seçimi gereğince $f_\xi <^* h$ olan bir $h \in C$ vardır. O zaman $f_\xi <^* h <^* f_{\xi(h)}$ olur ve $f_{\xi(h)}$ ya $f_\xi$'dir ya da $<^* f_\xi$ olur. Bu yüzden $f_\xi <^* f_\xi$ ve bu olanaksızdır. Shelah'ın kitabı [@shelah1994], dizinin varlığını ve böyle çarpımlar hakkında çok daha fazlasını ispatlar.
:::

::: solution exr:east-lean
```lean
import Mathlib.SetTheory.Cardinal.Cofinality.Ordinal

open Cardinal Ordinal

theorem law_of_order {κ μ : Cardinal} (h : κ ≤ μ) :
    (2 : Cardinal) ^ κ ≤ 2 ^ μ :=
  power_le_power_left two_ne_zero h

theorem law_of_cofinality {κ : Cardinal} (h : ℵ₀ ≤ κ) :
    κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two

example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have h1 := law_of_cofinality le_rfl
  rw [h, ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0] at h1
  exact lt_irrefl _ h1
```

Mathlib'de bütün kardinallerin tipi `Cardinal`'dır. Kofinalite fonksiyonu `cof` bir ordinal alır, bu yüzden `.ord.cof` yazarız; burada `ord`, büyüklüğü $2^\kappa$ olan ilk ordinali verir. Sıra yasası Mathlib'in bir lemmasıdır, kofinalite yasası da öyledir. İkincisinin koşulu $\kappa$'nın sonsuz olmasıdır. Son iddia için $2^{\aleph_0} = \aleph_\omega$ olduğunu varsayarız. O zaman `h1`, $\aleph_0 < \operatorname{cf}(2^{\aleph_0})$ der ve sağ tarafı yeniden yazarız: `ord_aleph` onu $\omega_\omega$'nın kofinalitesine, `cof_omega` $\omega$'nın kofinalitesine, `cof_omega0` ise $\aleph_0$'a dönüştürür. Böylece `h1`, $\aleph_0 < \aleph_0$ olur.
:::
