---
title: İkinci dual
source: content/A2-advanced-linear-algebra/03-duality/03-dual-double-dual.md
source_hash: "901936aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V^{*}$ dual uzayı bir vektör uzayıdır, bu yüzden onun da kendi dual uzayı vardır: $V^{**} = (V^{*})^{*}$, yani $V$'nin **ikinci dual** (double dual) uzayı. Elemanları fonksiyoneller üzerindeki fonksiyonellerdir. Bu uzak bir şey gibi görünür, ama $V$'nin her vektörü doğrudan bir tane verir ve sonlu boyutta elemanların hepsi bu yolla elde edilir.

## Bir vektörde değerlendirme

Bir $v$ vektörü her fonksiyonele verilebilir. “$v$'yi $\varphi$'ye verin” kuralı $\varphi$'nin bir fonksiyonudur.

::: definition def:dual-evaluation-map (Değerlendirme dönüşümü)
$V$ içindeki bir $v$ için $\operatorname{ev}_v \colon V^{*} \to F$ dönüşümü $\operatorname{ev}_v(\varphi) = \varphi(v)$ olsun. Aşağıdaki
$$ E \colon V \to V^{**}, \qquad E(v) = \operatorname{ev}_v $$
dönüşümüne $V$'nin değerlendirme dönüşümü denir.
:::

::: lean def:dual-evaluation-map
:::

$V^{*}$ işlemleri $(\varphi + \psi)(v) = \varphi(v) + \psi(v)$ ve $(c\varphi)(v) = c\,\varphi(v)$ ile tanımlandığından her $\operatorname{ev}_v$, $\varphi$'ye göre doğrusaldır. Yani $\operatorname{ev}_v$, $V^{**}$ içindedir. Her $\varphi$ doğrusal olduğundan $E$ dönüşümü $v$'ye göre doğrusaldır: $\operatorname{ev}_{u + v}(\varphi) = \varphi(u) + \varphi(v)$ ve katlar için de aynısı geçerlidir.

::: proposition prop:dual-evaluation-injective (Değerlendirme dönüşümü birebirdir)
Boyutu ne olursa olsun her $V$ vektör uzayı için $E \colon V \to V^{**}$ değerlendirme dönüşümü birebirdir. Aynı şey şöyle de söylenir: her $v \neq 0$ için $\varphi(v) \neq 0$ olan bir $\varphi$ fonksiyoneli vardır.
:::

::: proof
İki ifade aynı şeyi söyler, çünkü $E(v) = 0$, bütün $\varphi$ için $\varphi(v) = 0$ demektir. $v \neq 0$ olsun. $\{v\}$ kümesi bağımsızdır, bu yüzden @thm:fld-basis-exists gereğince $V$'nin bir tabanının parçasıdır. @thm:fld-free-on-basis gereğince, $v$ üzerinde değeri 1 ve tabanın diğer vektörleri üzerinde değeri 0 olan bir fonksiyonel vardır.
:::

::: lean prop:dual-evaluation-injective
:::

Sonsuz boyutta ispat, bir tabanın varlığı yoluyla Zorn lemmasını kullanır. $V = F[x]$ için seçim gerekmez: sıfırdan farklı bir polinomun sıfırdan farklı bir katsayısı vardır ve onu okuyan fonksiyonel işi görür.

::: theorem thm:dual-double-dual (İkinci dual)
$V$ sonlu boyutluysa $E \colon V \to V^{**}$ değerlendirme dönüşümü bir izomorfizmadır.
:::

::: proof
@thm:dual-basis iki kez uygulanırsa $\dim V^{**} = \dim V^{*} = \dim V$ olur. @prop:dual-evaluation-injective gereğince $E$ birebirdir, yani çekirdeği 0'dır. Rank-sıfırlık teoremiyle görüntüsünün boyutu $\dim V$ olur, dolayısıyla $E$ örtendir.
:::

::: lean thm:dual-double-dual
:::

## Taban gerekmez

Teorem $V \cong V^{**}$ demekten fazlasını söyler. Boyutları sonlu ve eşit olan herhangi iki uzay zaten izomorftur ve $b_i \mapsto \varphi_i$ ile $V \cong V^{*}$ de geçerlidir. Asıl nokta, $E$'nin taban kullanılmadan tanımlanmasıdır, oysa $V \to V^{*}$ dönüşümü böyle değildir. @fig:dual-double-dual içindeki resim üç uzayı ve üç dönüşümü gösteriyor.

::: figure fig:dual-double-dual {fig=a2-dual-double-dual width=0.8}
$V$ uzayı, dual uzayı $V^{*}$ ve ikinci dual uzayı $V^{**}$. Altta yer alan $v \mapsto \operatorname{ev}_v$ dönüşümü hiçbir seçim gerektirmez. Bir tabanı dual tabanına gönderen kesikli $V \to V^{*}$ ve $V^{*} \to V^{**}$ dönüşümleri ise bir taban gerektirir ve taban değişince değişirler.
:::

::: example ex:dual-iso-depends (V'den dualine giden dönüşüm tabana bağlıdır)
$\mathbb{R}^2$'de standart taban $e_1$'i $x$ fonksiyoneline gönderir. Şimdi @ex:dual-skew içindeki $b_1 = (2, 1)$, $b_2 = (1, 1)$ tabanını alın. Dual tabanı $\varphi_1 = x - y$, $\varphi_2 = -x + 2y$'dir. $b_i \mapsto \varphi_i$ dönüşümü $e_1 = b_1 - b_2$ vektörünü $\varphi_1 - \varphi_2 = 2x - 3y$ fonksiyoneline gönderir. Aynı $e_1$ vektörü için iki taban iki farklı fonksiyonel verir.
:::

$E$ ile bu olmaz. $V$'nin herhangi bir $b_1, \dots, b_n$ tabanını, onun $\varphi_1, \dots, \varphi_n$ dual tabanını ve bunun da dual tabanını, yani $V^{**}$'nin bir tabanını alın. Değerlendirme dönüşümü için $E(b_i)(\varphi_j) = \varphi_j(b_i) = \delta_{ij}$ olur, yani $b_i$'yi $V^{**}$'nin bu tabanının $i$. vektörüne gönderir. Bu koordinatlarda matrisi her taban için $I$'dır. Matematikçiler $E$ gibi bir dönüşüme doğal der: bütün izomorfizmalarla değişmelidir. Bu kavramı kategori teorisi kesinleştirir.

Bu yüzden sonlu boyutta $v$ ile $\operatorname{ev}_v$ özdeşleştirilir ve $V^{**} = V$ yazılır. O zaman bir vektör fonksiyoneller üzerinde bir fonksiyoneldir: $v(\varphi) = \varphi(v)$. $V$ ve $V^{*}$ uzayları eşit roller oynar ve $V$ ile $V^{*}$ hakkındaki her ifadenin, rolleri değiştirilmiş bir ayna ifadesi vardır. Sonraki kısımlar bunu sık kullanır.

## Sonsuz boyut

::: proposition prop:dual-double-dual-infinite (Sonsuz boyutta değerlendirme dönüşümü örten değildir)
$V$ sonsuz boyutluysa $E \colon V \to V^{**}$ değerlendirme dönüşümü örten değildir.
:::

::: proof
$(b_i)_{i \in I}$, $V$'nin bir tabanı olsun, $I$ sonsuz olsun ve $\varphi_i$ koordinat fonksiyonelleri olsun. $\sigma$, bütün koordinatların toplamı olsun: $\sigma(v) = \sum_i \varphi_i(v)$. Her $v$'nin yalnızca sonlu sayıda sıfırdan farklı koordinatı vardır, bu yüzden toplam sonludur ve $\sigma$ bir fonksiyoneldir. $\sigma$, $\varphi_i$'lerin gerdiği $U$ içinde değildir. $\varphi_i$'lerin sonlu bir doğrusal bileşimi, sonlu bir kümenin dışındaki her $b_j$ üzerinde 0'dır, oysa $\sigma(b_j) = 1$.

Böylece $(\varphi_i)_{i \in I}$ ailesi $\sigma$ ile birlikte $V^{*}$ içinde bağımsızdır. Onu $V^{*}$'nin bir tabanına genişletin (@thm:fld-basis-exists). @thm:fld-free-on-basis gereğince, öyle bir $\theta \in V^{**}$ vardır ki $\theta(\sigma) = 1$ ve bütün $i$ için $\theta(\varphi_i) = 0$ olur. $\theta = \operatorname{ev}_v$ olduğunu varsayın. O zaman bütün $i$ için $\varphi_i(v) = 0$ olur, yani $v$'nin bütün koordinatları 0'dır ve $v = 0$ bulunur. Ama $\operatorname{ev}_0(\sigma) = 0 \neq 1$. Demek ki $\theta$, $E$'nin görüntüsünde değildir.
:::

::: lean prop:dual-double-dual-infinite
:::

$V = F[x]$ için $\sigma$ fonksiyoneli, @ex:dual-polys-not-basis içindeki $\operatorname{ev}_1$'dir. İspattaki $V^{**}$ elemanı $\theta$ açıkça yazılamaz: Zorn lemmasından gelir. Bu, saf cebirde sonsuz boyutlu uzayların dual uzaylarının tipik bir özelliğidir. Analiz daha küçük bir dual kullanır: normlu bir uzayın sürekli fonksiyonelleri. Analizin birçok uzayında bu dualin ikinci duali yine uzayın kendisidir, ama bu başka bir dual hakkında başka bir teoremdir.

::: check chk:dual-double-dual
1. $V = \mathbb{R}^2$ içinde $v = (1, 2)$ vektörü $V^{**}$ içinde $\operatorname{ev}_v$'yi verir. $\varphi(x, y) = 3x - y$ için $\operatorname{ev}_v(\varphi)$ değerini bulun.
2. @thm:dual-double-dual teoreminin ispatı $V = F[x]$ için neden geçersizdir?
3. $\operatorname{ev}_v + \operatorname{ev}_w = \operatorname{ev}_{v + w}$ doğru mu? Bu, $E$'nin hangi özelliğidir?
:::
