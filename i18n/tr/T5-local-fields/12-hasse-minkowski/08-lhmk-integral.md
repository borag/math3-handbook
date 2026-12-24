---
title: "Tam sayılar üzerinde formlar"
source: content/T5-local-fields/12-hasse-minkowski/08-lhmk-integral.md
source_hash: "63e3437c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hasse ve Minkowski'nin teoremi bir cisim üzerindeki formlar içindir. Tam sayılar için geriye doğru ne kalır? Şimdi “her yerde”, $\mathbb{R}$ üzerinde ve $\mathbb{Z}_p$ halkaları üzerinde demektir. Elemanları bir $R$ halkasında olan tersinir bir matris birini ötekine götürüyorsa, katsayıları tam sayı olan iki form $R$ üzerinde denktir. İkili formlar için en küçük örnekler T2'dedir.

::: proposition prop:lhmk-genus-example (Her yerde denk, tam sayılar üzerinde değil) {lean="none: the proof needs the local equivalence of forms over the p-adic integers, which this library has not stated yet"}
Şu formlar
$$ f = x^2 + xy + 6y^2 \quad \text{ve} \quad g = 2x^2 + xy + 3y^2 $$
$\mathbb{R}$ üzerinde ve her $p$ asalı için $\mathbb{Z}_p$ üzerinde denktir. $\mathbb{Q}$ üzerinde denktirler. $\mathbb{Z}$ üzerinde denk değildirler.
:::

::: proof
İki formun da T2 anlamındaki diskriminantı $b^2 - 4ac = 1 - 24 = -23$'tür. Bu, determinantın $-4$ katıdır.

*$\mathbb{Z}$ üzerinde.* $f$ formu $1$ değerini alır. $8g = (4x + y)^2 + 23y^2$'dir. $g(x, y) = 1$ ise $y = 0$ ve $16x^2 = 8$'dir ve bu olanaksızdır. Demek ki $g$, $1$ değerini almaz ve formlar denk değildir.

*$\mathbb{R}$ üzerinde.* İki form da pozitif tanımlıdır.

*$\mathbb{Z}_p$ üzerinde.* $g(2, -1) = 8 - 2 + 3 = 9$ ve $g(1, -1) = 2 - 1 + 3 = 4$'tür. $p \neq 3$ için $e = (2, -1)$ ve $u = 3$ olsun. $p = 3$ için $e = (1, -1)$ ve $u = 2$ olsun. İki durumda da $\mathbb{Z}_p$'nin bir $u$ birimi ile $g(e) = u^2$'dir. $e$ ilkel olduğundan $\mathbb{Z}_p^2$'nin, determinantı $1$ olan bir $(e, e')$ tabanı vardır. $(u^{-1}e, ue')$ tabanının determinantı da $1$'dir. Bu tabanda $g$ şu biçimdedir:
$$ X^2 + \beta XY + \gamma Y^2 , \qquad \beta^2 - 4\gamma = -23 , \qquad \beta, \gamma \in \mathbb{Z}_p . $$
Şimdi $\beta - 1$, $2\mathbb{Z}_p$'dedir: tek sayı olan $p$ için bu bir koşul değildir, $p = 2$ için ise $\beta^2 = 4\gamma - 23$ sayısı tek sayıdır. $X$ yerine $X - \frac{\beta - 1}2Y$ koyuyoruz. Yeni ortadaki katsayı $1$'dir. Diskriminant hâlâ $-23$'tür, dolayısıyla son katsayı $6$'dır. Bu, $f$'dir.

*$\mathbb{Q}$ üzerinde.* Bu, @thm:lhmk-equivalence teoreminden çıkar. Doğrudan, $g\left(\frac12, -\frac12\right) = 1$'dir. Demek ki $g$, $\mathbb{Q}$ üzerinde $1$'i temsil eder ve $u = 1$ ve bir rasyonel taban ile yapılan akıl yürütme işler.
:::

Demek ki $\mathbb{Z}$ üzerindeki bir formun iki tür arkadaşı vardır. Sınıfı, $\mathbb{Z}$ üzerinde ona denk olan formlardan oluşur. [[genus-of-forms|Cinsi]], $\mathbb{R}$ üzerinde ve her $\mathbb{Z}_p$ üzerinde ona denk olan formlardan oluşur. T2'de bir ikili formun cinsini karakterlerle tanımladık (@def:qfld-genus). Temel bir diskriminant için bu aynıdır: karakterler, $p \mid d$ asalları için, bir formun $\mathbb{Z}_p$ üzerinde hangi birimleri temsil ettiğini söyler. @thm:qfld-genus gereğince, $d$'yi $t$ asal bölüyorsa $2^{t - 1}$ cins vardır. $d = -23$ için yalnız bir cins vardır. T2 yalnızca determinantı $1$ olan değişken değişimlerine izin verir ve o zaman cinsin üç sınıfı vardır: $f$'nin, $g$'nin ve $2x^2 - xy + 3y^2$'nin sınıfları. $y \mapsto -y$ değişimi $g$'yi son forma götürür. Demek ki bizim tanımımızla iki sınıf vardır: $f$'nin ve $g$'nin sınıfları.

::: example ex:lhmk-genus-values (Cins, değerler hakkında ne bilir)
$p \neq 23$, tek sayı olan ve $\left(\frac p{23}\right) = 1$ olan bir asal olsun. O zaman @cor:qfld-genus-primes gereğince $p$, $f$'nin ya da $g$'nin bir değeridir. Hangisinin olduğunu hiçbir denklik söylemez. Böyle ilk asallar şunlardır:
$$ 3, 13, 29, 31, 41, 47, 59, 71, 73, 101 , $$
ve bunların arasında yalnızca $59 = f(5, 2)$ ve $101 = f(1, 4)$, $f$'nin değerleridir. T6'nın sınıf cismi teorisi nedenini verir: $f$, $p$ değerini ancak ve ancak $x^3 - x - 1$'in $p$ modülünde üç kökü varsa alır.
:::

$\mathbb{Q}$ üzerinde iki form aynıdır ve böyle her asal, $\mathbb{Q}$ üzerinde $f$'nin bir değeridir. Paydalar her zaman kaldırılamaz. @lem:lhmk-davenport-cassels içinde yakın noktalar üzerine koşul bunu olanaklı kılar ve $f$ onu sağlamaz.

Teorem tam sayılar hakkında ne söyler? Üç olgu anımsanmaya değer.

- $\mathbb{Q}$ üzerindeki bir sıfır, ortak bir paydayla çarptıktan sonra, $\mathbb{Z}$ üzerinde bir sıfırdır. Demek ki sıfırlar sorusu için hiçbir fark yoktur.
- $Q$, $\mathbb{R}$ üzerinde ve her $\mathbb{Z}_p$ üzerinde $a$'yı temsil ediyorsa $Q$'nun cinsindeki bir form $\mathbb{Z}$ üzerinde $a$'yı temsil eder. Bunu ispatsız ifade ediyoruz. Cinsin tek bir sınıfı varsa $Q$'nun kendisi temsil eder. $x^2 + y^2 + z^2$ için durum böyledir.
- Bir cinsin yalnızca sonlu sayıda sınıfı vardır. Rankı en az $3$ olan belirsiz işaretli formlar için çoğu zaman tek bir sınıfı vardır. Tanımlı formlar için sınıf sayısı diskriminantla ve rankla büyür.

::: pitfall pit:lhmk-genus (Üç tür denklik)
$\mathbb{Z}$ üzerinde denk olmak, bütün $\mathbb{Z}_p$'ler ve $\mathbb{R}$ üzerinde denk olmayı, bu da $\mathbb{Q}$ üzerinde denk olmayı gerektirir. Bu iki gerektirmeden hiçbiri tersine çevrilemez. Birinci gerektirme için bunu $f$ ve $g$ formları gösterir. İkincisi için $x^2 + y^2$ ve $x^2 + 4y^2$'yi alın. $\mathbb{Q}$ üzerinde denktirler, ama $\mathbb{Z}_2$ üzerinde birinci formun matrisinin determinantı $1$, ikincininkinin determinantı $4$'tür.
:::

::: check chk:lhmk-integral
1. $x^2 + 5y^2$ ve $2x^2 + 2xy + 3y^2$'nin diskriminantlarının aynı olduğunu gösterin. $\mathbb{Q}$ üzerinde denk midirler?
2. $x^2 + xy + 6y^2$'nin $3$ değerini aldığı bir rasyonel vektör bulun.
3. $x^2 + xy + 6y^2 = 2$, $\mathbb{Z}_2$'de çözülebilir mi? $\mathbb{Z}$'de çözülebilir mi?
:::
