---
title: "Yüklemsel bir aklın ulaşabildiği"
source: content/F13-proof-theory/11-predicativity/07-pdic-gamma.md
source_hash: "2a00a06c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzeyler dilinde her $\beta$ ordinali için bir düzey vardır. Hangi ordinallerin var olduğunu bize kim söyler? Bir kişinin kümeleri yalnızca düzey düzey kabul ettiğini varsayalım. $\beta$ düzeyine tırmanmak için bu kişinin $\beta$'nın bir iyi sıralama olduğunu bilmesi gerekir, yoksa $\beta$ boyunca verilen tanımlar yine de bir döngüye girebilir. Ama “boş olmayan her kümenin bir ilk elemanı vardır” bütün kümelerden söz eder. Demek ki tırmanış, bir düzeyin ne zaman kullanılabileceğini söyleyen bir kural gerektirir.

## Yalnızca ispatlanmış olan

G. Kreisel böyle bir kural önerdi: *Bir ordinali bir düzey olarak ancak, onun bir iyi sıralama olduğunu o ana kadar elinizde olan düzeylerle ispatladıktan sonra kullanın.* Buna *özerklik* denir. Tırmanan kişi merdiveni de kurmak zorundadır.

Bu fikrin basit bir modelini önceki kısmın türetimleriyle inceliyoruz. Bir $\vdash^{\alpha}_{\rho} \Gamma$ türetimi ordinalleri iki yerde kullanır. $\alpha$ yüksekliği, sonsuz ağacının ne kadar ileriye kadar iyi temelli olduğunu söyler. $\rho$ sınırı, hangi düzeyleri kullanabileceğini söyler, çünkü düzeyi $\beta \ge 1$ olan bir kesme formülünün rankı en az $\omega \cdot \beta$'dır. Demek ki kesmelerdeki bütün $\beta$ düzeyleri için $\omega \cdot \beta < \rho$'dur. İki ordinale de önceden ulaşılmış olmasını isteriz.

$\sqsubset$, ilkel özyinelemeli bir sayı kümesinin ilkel özyinelemeli doğrusal bir sıralaması olsun. @eq:gent-ti içindeki $\mathrm{TI}_\sqsubset(X)$ formülü, $\sqsubset$ boyunca tümevarımın $X$ kümesi için işe yaradığını söyler ve burada $X$ serbesttir: Düzeyi ne olursa olsun, herhangi bir kümeyi temsil eder.

::: definition def:pdic-reachable (Ulaşılabilir ordinaller) {lean="none: planned in math3-lean for a calculus as an inductive type"}
*Ulaşılabilir* ordinallerin kümesi, şu iki özelliği taşıyan en küçük ordinal kümesidir:

1. her $\alpha < \varepsilon_0$ ordinali onun içindedir;
2. yukarıdaki gibi bir $\sqsubset$ için $\vdash^{\alpha}_{\rho} \mathrm{TI}_\sqsubset(X)$ ise ve $\alpha$ ile $\rho$ onun içindeyse, $\sqsubset$'nin tipi ve daha küçük bütün ordinaller onun içindedir.
:::

Madde 2'de $\sqsubset$ sıralamasının bir tipi vardır. Gerçekten, @thm:pdic-predicative-elimination gereğince kesmesiz bir türetim vardır. Son formülü olan $\mathrm{TI}_\sqsubset(X)$'te küme niceleyicisi yoktur, dolayısıyla içindeki hiçbir formülde yoktur ve bu, Bölüm 4'ün bir türetimidir. Demek ki $\mathrm{TI}_\sqsubset(X)$ her $X$ kümesi için doğrudur. @prop:gent-ti-truth gereğince $\sqsubset$ bağıntısı iyi temellidir.

Bu tanım bu kitap için yapılmıştır. Kreisel'in fikrini korur ve birçok şeyi dışarıda bırakır: Bir kişinin sonsuz dallı bir türetime *nasıl* varacağını sormaz. Literatürün sistemleri aşağıda gelir. $\varepsilon_0$'ın altındaki ordinallerle başlarız, çünkü Peano aritmetiği onların her biri için tümevarımın işe yaradığını ispatlar (@thm:gent-lower).

*Birinci adım.* $\prec$, $\varepsilon_0$'ın altındaki kodların sıralaması olsun. @exr:pdic-epsilon-reachable alıştırmasında $\mathrm{TI}_\prec(X)$'in, yüksekliği $\omega \cdot 4$'ün altında olan bir türetimini bulursunuz; bütün kesme rankları $\omega + 1$'in altındadır. Düzeyi 0 olan kümeleri ve $\forall X^1$ niceleyicisini kullanır. Yükseklik ve ranklar için sınır $\varepsilon_0$'ın altındadır, dolayısıyla $\varepsilon_0$ ulaşılabilirdir. $\mathsf{PA}$'nın kendisinde oraya varamazdık. Kümeler üzerinde tek bir niceleyici yetti.

## Bütün adımlar için bir sınır

::: theorem thm:pdic-gamma-upper (Γ₀'ın altında olan Γ₀'ın altında kalır) {lean="none: planned in math3-lean for a calculus as an inductive type"}
Ulaşılabilir her ordinal $\Gamma_0$'dan küçüktür.
:::

::: proof
$\Gamma_0$'ın altındaki bütün ordinallerin kümesi özellik 1'i taşır, çünkü $\varepsilon_0 = \varphi_1(0) < \Gamma_0$'dır. Özellik 2'yi taşıdığını gösteririz. O zaman iki özelliği de taşıyan en küçük küme onun bir parçasıdır.

$\alpha, \rho < \Gamma_0$ ve $\vdash^{\alpha}_{\rho} \mathrm{TI}_\sqsubset(X)$ olsun.

1. *Kesmeleri kaldırın.* $\rho \le \omega^{\rho} = 0 + \omega^{\rho}$'dur. Demek ki @thm:pdic-predicative-elimination, $\beta = 0$ ve $\gamma = \rho$ ile, $\eta = \varphi_{\rho}(\alpha)$ olmak üzere $\vdash^{\eta}_{0} \mathrm{TI}_\sqsubset(X)$ verir. @prop:pdic-gamma-closed gereğince $\eta < \Gamma_0$'dır.
2. *Kümeler gitmiştir.* Kesmesiz bir türetimde bir öncüldeki her formül, sonuçtaki bir formülün bir parçasıdır ya da bir parçanın bir örneğidir. $\mathrm{TI}_\sqsubset(X)$ formülünde küme niceleyicisi yoktur. Demek ki hiçbir yerde küme niceleyicisi geçmez ve elimizde Bölüm 4'ün hesabında bir türetim vardır.
3. *Tipi okuyun.* $P$, $\mathrm{Prog}_\sqsubset(X)$ formülü olsun. @lem:gent-inversion gereğince her $n$ sayısı için $\vdash^{\eta}_{0} \neg P, X(n)$ elde ederiz. $k = 0$ ve $\beta = 0$ ile @thm:gent-boundedness, $n$'nin sıralamadaki yerinin $2^{\eta}$'nın altında olduğunu söyler. Bu, bütün $n$ için geçerlidir, dolayısıyla $\sqsubset$'nin tipi en çok $2^{\eta} \le \omega^{\eta} = \varphi_0(\eta)$'dır. @prop:pdic-gamma-closed gereğince bu yine $\Gamma_0$'ın altındadır.
:::

Veblen fonksiyonları adım 1 ve 3'te devreye girer. Düzeyler indisi, yükseklik argümanı verir ve $\varphi$'nin $\Gamma_0$'ın altındaki ordinaller üzerinde hiçbir kullanımı $\Gamma_0$'ın dışına götürmez.

Yukarıdaki birinci adımda, @ex:pdic-heights örneğinin sonundaki, teoremin iki kullanımını, $\omega$'nın yerinde $\alpha > \omega$ ile alın. Bunlar $\varphi_1(\omega^{\alpha})$ yüksekliğini verir. Bu, $\varepsilon_0$'ın çok üstündedir. Demek ki tip için sınır sıkı değildir, ama tırmanışta hiçbir şey sıkı bir sınır gerektirmez.

## Feferman'ın ve Schütte'nin sistemleri

Bir kişi sonlu ispatlar yazar. Bir kodla verilen bir $\alpha$ ordinali için, $\beta \le \alpha$ olan $X^{\beta}$ değişkenleriyle bir $\mathsf{RA}_{\alpha}$ teorisi vardır. Burada $\beta = 0$'a da izin verilir. Aksiyomlar, her türden kümelerin belirli tanımlar altında kapalı olduğunu söyler. En küçük modelde $X^{\beta}$, @sec:pdic-ramified kısmındaki gibi, düzeyi $\beta$'nın altında olan kümeleri temsil eder ve hiçbir $X^0$ kümesi yoktur. Ama aksiyomlar daha büyük topluluklar için de geçerlidir. Demek ki $X^0$ için ispatlanan şey, sonradan kabul edilen her düzeyin kümeleri için kullanılabilir.

Şimdi bir ordinal 0'dan şu kuralla elde ediliyorsa ona *yüklemsel olarak ispatlanabilir* diyelim. $\alpha$ yüklemsel olarak ispatlanabilir olsun ve $\mathsf{RA}_{\alpha}$, hesaplanabilir doğrusal bir sıralama için boş olmayan her $X^0$ kümesinin bir ilk elemanı olduğunu ispatlasın. O zaman bu sıralamanın tipi yüklemsel olarak ispatlanabilirdir. Bu, Feferman'ın ifade ettiği biçimiyle, Kreisel'in kuralıdır [@feferman2005].

::: theorem thm:pdic-gamma-lower (Feferman ve Schütte: kesin limit) {lean="none: stated without proof"}
Yüklemsel olarak ispatlanabilir olmayan ilk ordinal $\Gamma_0$'dır.
:::

Bu burada ispatlanmaz. S. Feferman [@feferman1964] ve K. Schütte [@schutte1965] onu birbirinden bağımsız olarak buldu ve Schütte'nin kitabının Bölüm VIII'inde eksiksiz bir anlatım vardır [@schutte1977]. Bir yarısı, yukarıdaki gibi bir kesme elemesidir. Öbür yarısı, her $\alpha < \Gamma_0$ için, sistemlerin içinde daha ileri giden bir ispat gerektirir. @exr:pdic-epsilon-numbers böyle bir ispatın bizim modelimiz için nasıl olduğunu gösterir: Bu ispat $\varphi_2(0)$'ın altındaki bütün ordinallere ulaşır. Modelimiz için, $\Gamma_0$'ın altındaki her ordinalin ulaşılabilir olduğunu iddia etmiyoruz.

::: theorem thm:pdic-atr (ATR₀'ın ordinali) {lean="none: stated without proof"}
$\mathsf{ATR}_0$'ın ispat teorisi ordinali $\Gamma_0$'dır.
:::

Bu da burada ispatlanmaz. M. Rathjen ile W. Sieg'in derleme makalesindeki Teorem 5.10'dur [@rathjensieg2024] ve @sec:soar-five kısmındaki tablonun $\mathsf{ATR}_0$ satırıdır. $\mathsf{ATR}_0$'ın yüklemsel bir teori olduğunu söylemez. Aksiyomu bütün iyi sıralamalardan söz eder ve “iyi sıralama” bütün kümelerden söz eder. Teoremin söylediği, teorinin bu türden sıralamalar için, bütün yüklemsel sistemlerin birlikte ispatladığı kadarını ispatladığıdır.

## Bir teorem ve bir tez

@thm:pdic-gamma-lower belirli sistemler hakkında bir teoremdir. “Yüklemsel matematik $\Gamma_0$'da biter” başka türden bir cümledir. Bu sistemlerin, doğal sayılar verilmişse, *yüklemsel* sözcüğünün anlamını yakaladığını söyler. Hesaplanabilir fonksiyonların Turing makinelerininkiler olduğunu hiçbir ispatın karara bağlamadığı gibi, bunu da hiçbir ispat karara bağlayamaz. Yalnızca gerekçeler verilebilir.

Feferman'ın derleme makalesi [@feferman2005], kavramın tarihini Russell ve Poincaré'den başlayarak anlatır ve tezden yana gerekçeler verir. Aynı fikir için düzeylersiz yapılmış, limiti aynı olan başka sistemlerin de adını verir. N. Weaver teze karşı çıkar. $\Gamma_0$'ın “yüklemselcilikle hiçbir ilgisi olmadığını” ve yüklemsel yollarla daha büyük ordinallere ulaşılabileceğini söyler [@weaver2005]. Metni arXiv'dedir; oraya ilk kez 2005'te gönderilmiş, son kez 2009'da değiştirilmiştir. Sayfa hiçbir derginin adını vermez (28 Aralık 2026). Bu kitap taraf tutmaz. İspatladığı şey, tanımladığımız model için @thm:pdic-gamma-upper teoremidir.

::: check chk:pdic-gamma

1. $\alpha = \varepsilon_0$'a ve $\rho = \omega$'ya ulaşılmış olsun. $\gamma = 1$ alırsanız @thm:pdic-gamma-upper ispatı $\sqsubset$'nin tipi için hangi sınırı verir?
2. $\alpha$ ve $\rho$ ulaşılabilir olmak üzere $\vdash^{\alpha}_{\rho} \forall X^1 \, \mathrm{TI}_\sqsubset(X^1)$ olduğunu varsayın. $\sqsubset$'nin tipi neden ulaşılabilirdir?
3. Birinin, ulaşılabilir her ordinalin $\varphi_3(0)$'ın altında olduğunu gösterdiğini varsayın. Bu, @thm:pdic-gamma-lower ile çelişir miydi?
:::
