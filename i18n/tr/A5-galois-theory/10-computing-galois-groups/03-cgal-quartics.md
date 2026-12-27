---
title: Dördüncü dereceden polinomlar
source: content/A5-galois-theory/10-computing-galois-groups/03-cgal-quartics.md
source_hash: "b4ea0cd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İndirgenemez bir dördüncü dereceden polinomun grubu, $S_4$'ün geçişli bir alt grubudur. Bu grupların sayısı 3. derecedekinden fazladır ve diskriminant tek başına onları birbirinden ayıramaz. İkinci bir polinom olan kübik rezolvent işin geri kalanını yapar.

## S4'ün geçişli alt grupları

Kökleri $1, 2, 3, 4$ diye numaralayın. Bu bölümde $V_4$, çift transpozisyonlardan oluşan Klein dörtlü grubudur (@def:grp-klein-four): $V_4 = \{e, (12)(34), (13)(24), (14)(23)\}$. Eşleme devir tipini korur, bu yüzden $V_4$, $S_4$'ün normal alt grubudur. Mertebesi 8 olan dihedral grup $D_4$ (@def:grp-dihedral), bir karenin köşeleri üzerinde etki eder. Köşeleri karenin çevresinde sırayla $1, 3, 2, 4$ diye etiketleyin. O zaman $D_4 = \langle (1324), (12) \rangle$ olur ve $C_4 = \langle (1324) \rangle$ onun dönme alt grubudur.

::: proposition prop:cgal-transitive-s4 (S4'ün geçişli alt grupları) {lean="none: the statement is a classification of subgroups of S_4 up to conjugacy, a computation left to a later pass"}
$S_4$'ün geçişli bir alt grubu, aşağıdakilerden tek birine eşleniktir:
$$ S_4 \ (24), \quad A_4 \ (12), \quad D_4 \ (8), \quad C_4 \ (4), \quad V_4 \ (4) . $$
$S_4$, $A_4$ ve $V_4$, $S_4$'te normaldir. $D_4$ ve $C_4$'ün her birinin üç eşleniği vardır.
:::

::: proof
$H$ geçişli olsun. 1'in yörüngesi 4 elemanlıdır, bu yüzden yörünge-sabitleyen teoremi gereğince $4$, $\lvert H\rvert$'yi böler ve $\lvert H\rvert \in \{4, 8, 12, 24\}$ olur.

Mertebe 24 ise $S_4$ elde edilir. Mertebesi 12 olan bir alt grubun indeksi 2'dir, bu yüzden normaldir ve her elemanın karesini içerir. Bir 3-devrin karesi bir 3-devirdir ve sekiz 3-devir $A_4$'ü üretir, bu yüzden alt grup $A_4$'tür. Mertebesi 8 olan bir alt grup bir Sylow 2-alt grubudur. Bunlar birbirine eşleniktir ve $D_4$ bunlardan biridir; üç eşlenik, $\{12 \mid 34\}$, $\{13 \mid 24\}$ ve $\{14 \mid 23\}$ eşleştirmelerini koruyan gruplardır.

Mertebe 4 ise bir devirli grup ya da bir Klein dörtlü grubu elde edilir. Mertebesi 4 olan bir devirli alt grup bir 4-devir ile üretilir. Her 4-devir geçişlidir ve altı tane 4-devir üç alt grup verir, bunlar $C_4$'ün eşlenikleridir. Bir Klein dörtlü grubunda mertebesi 2 olan elemanlar birbiriyle değişmelidir. İki transpozisyon ancak ve ancak ayrık ise birbiriyle değişmelidir ve bir transpozisyon yalnızca bir çift transpozisyonla, kendisini içerenle, değişmelidir. Böylece Klein dörtlü grupları $V_4$ ve $\langle (ab), (cd) \rangle$ biçimindeki üç gruptur. Son üçünün her birinin $\{a, b\}$ ve $\{c, d\}$ diye iki yörüngesi vardır, bu yüzden yalnızca $V_4$ geçişlidir.
:::

## Kübik rezolvent

Köklerin üç eşleştirmesi, parçalanma cisminin üç elemanını verir.

::: definition def:cgal-resolvent-cubic (Kübik rezolvent)
$f = x^4 + ax^3 + bx^2 + cx + d \in K[x]$ polinomunun kökleri $\alpha_1, \dots, \alpha_4$ olsun. Şunları tanımlayalım:
$$ \theta_1 = \alpha_1\alpha_2 + \alpha_3\alpha_4, \qquad \theta_2 = \alpha_1\alpha_3 + \alpha_2\alpha_4, \qquad \theta_3 = \alpha_1\alpha_4 + \alpha_2\alpha_3 . $$
$R = (x - \theta_1)(x - \theta_2)(x - \theta_3)$ polinomuna $f$'nin **kübik rezolvent**i (resolvent cubic) denir.
:::

::: lean def:cgal-resolvent-cubic
:::

Köklerin bir permütasyonu üç eşleştirmeyi permüte eder, dolayısıyla $\theta_i$'leri de permüte eder. Bu yüzden $R$'nin katsayıları köklerde simetriktir ve @cor:splf-symmetric-roots gereğince $K$'dedir. Bunları temel simetrik polinomlarla açınca şu bulunur:
$$ R = x^3 - bx^2 + (ac - 4d)x - (a^2d - 4bd + c^2) . $$
$x^4 + px^2 + qx + r$ için bu, $x^3 - px^2 - 4rx + 4pr - q^2$ olur. Bölüm 8'deki @exr:kumm-lagrange-quartic alıştırması aynı kübikle, aynı köklerle karşılaşmıştı. Orada bu kübik, @thm:kumm-quartic içindeki $\theta_i$'ler için $p - \theta_i$ olarak yazılmıştı.

::: theorem thm:cgal-quartic (Bir dördüncü dereceden polinomun grubu) {lean="none: the case analysis by the resolvent cubic needs the transitive subgroups of S_4, and the proof is left to a later pass"}
$K$'nin karakteristiği 0 olsun ve $f \in K[x]$ monik, indirgenemez bir dördüncü dereceden polinom olsun. Diskriminantı $\Delta$, kübik rezolventi $R$ ve grubu $G$ olsun. O zaman $R$'nin kökleri farklıdır, $\Delta(R) = \Delta$ olur ve:

1. $R$'nin $K$'de kökü yoksa, $\Delta$, $K$'de bir kare ise $G = A_4$, değilse $G = S_4$ olur;
2. $R$, $K$ üzerinde doğrusal çarpanlara parçalanıyorsa $G = V_4$ olur;
3. $R$'nin $K$'de tek bir kökü varsa $G$, $D_4$ ya da $C_4$ olur.
:::

::: proof
$\theta_i$'leri ikişer ikişer çıkarınca şunlar bulunur:
$$ \theta_1 - \theta_2 = (\alpha_1 - \alpha_4)(\alpha_2 - \alpha_3), \quad \theta_1 - \theta_3 = (\alpha_1 - \alpha_3)(\alpha_2 - \alpha_4), \quad \theta_2 - \theta_3 = (\alpha_1 - \alpha_2)(\alpha_3 - \alpha_4) . $$
Sağdaki altı çarpan, işaret farkıyla köklerin altı farkıdır. Bu yüzden karelerin çarpımı $\delta^2$'dir ve $\Delta(R) = \Delta(f) \neq 0$ olur. Özellikle $\theta_i$'ler farklıdır.

Her $\sigma \in S_4$ üç eşleştirmeyi permüte eder ve bu, bir $S_4 \to S_3$ homomorfizması verir. Çekirdeği, her eşleştirmeyi koruyan elemanlardan oluşan $V_4$'tür. $\{12 \mid 34\}$ eşleştirmesinin sabitleyeni $D_4$'tür. $\theta_i$'ler farklı olduğundan, $\sigma \in G$ elemanı $\theta_1$'i ancak ve ancak $\sigma \in D_4$ ise sabit bırakır, üçünü birden ancak ve ancak $\sigma \in V_4$ ise sabit bırakır. Ayrıca $G$ geçişlidir (@prop:ftgt-transitive), dolayısıyla @prop:cgal-transitive-s4 içindeki gruplardan biridir.

1. $K$'de kökü olmayan bir kübik indirgenemezdir, bu yüzden $G$, $\theta_i$'leri geçişli olarak permüte eder. O zaman 3, $\lvert G\rvert$'yi böler, 4 de böler, dolayısıyla $\lvert G\rvert$ 12 ya da 24'tür. Grup $A_4$ ya da $S_4$'tür ve @thm:cgal-discriminant-square karar verir.
2. Her $\theta_i$, $K$'dedir, bu yüzden $G$ üçünü de sabit bırakır ve $G \subseteq V_4$ olur. Geçişlilikten $G = V_4$ çıkar.
3. Kökleri, $\theta_1 \in K$ olacak biçimde numaralayın. O zaman $G$, $\theta_1$'i sabit bırakır, dolayısıyla $G \subseteq D_4$ olur. $\theta_2 \notin K$ olduğundan $G \not\subseteq V_4$ olur. $D_4$'ün mertebesi 4 olan alt grupları $C_4$, $V_4$ ve $\langle (12), (34) \rangle$ gruplarıdır ve sonuncusu geçişli değildir. Böylece $G$, $D_4$ ya da $C_4$'tür.

$K[x]$'ta, $K$'de iki kökü olan bir kübiğin üçüncü kökü de $K$'dedır, çünkü köklerin toplamı $K$'dedır. Böylece üç durum her $R$'yi kapsar.
:::

3\. durum için bir test daha gerekir. $C_4$'te $(1324)^2 = (12)(34)$ elemanı çift permütasyondur, mertebesi 4 olan iki eleman ise tek permütasyondur.

::: proposition prop:cgal-c4-d4 (C4'ü D4'ten ayırmak) {lean="none: the test rests on the case analysis of the group of a quartic, which is left to a later pass"}
@thm:cgal-quartic içindeki 3. durumda $t \in K$, $R$'nin kökü olsun. O zaman $\Delta$, $K$'de bir kare değildir. Bir $u \in K$ elemanına, $u = 0$ ise ya da $u$ veya $u\Delta$, $K$'de bir kare ise iyi deyin. O zaman ancak ve ancak $t^2 - 4d$ ve $a^2 - 4(b - t)$ ikisi de iyi ise $G = C_4$ olur. Bu da ancak ve ancak $f$ polinomu $K(\sqrt\Delta)$ üzerinde çarpanlarına ayrılıyorsa olur.
:::

::: proof
$D_4$ ve $C_4$ birer 4-devir içerdiğinden $G$, $A_4$'ün içinde değildir. Bu yüzden @thm:cgal-discriminant-square gereğince $\Delta$ bir kare değildir ve $K(\sqrt\Delta)$'nın derecesi 2'dir; ayrıca yine @thm:cgal-discriminant-square gereğince $\operatorname{Gal}(L/K(\sqrt\Delta)) = G \cap A_4$ olur. Kökleri $t = \theta_1$ olacak biçimde numaralayın. $\alpha_1\alpha_2, \alpha_3\alpha_4$ çifti ile $\alpha_1 + \alpha_2, \alpha_3 + \alpha_4$ çifti sırasıyla şu polinomların kökleridir:
$$ y^2 - ty + d \quad \text{ve} \quad y^2 + ay + (b - t) , $$
çünkü $\alpha_1\alpha_2 + \alpha_3\alpha_4 = t$, dört kökün çarpımı $d$, toplamı $-a$ ve $(\alpha_1 + \alpha_2)(\alpha_3 + \alpha_4) = b - t$'dir. Bir $u \in K$ elemanı, $K(\sqrt\Delta)$'da ancak ve ancak iyi ise bir karedir: $x, y \in K$ için $(x + y\sqrt\Delta)^2 = u$ ise $2xy = 0$ olur, dolayısıyla $u = x^2$ ya da $u\Delta = (y\Delta)^2$'dir. Tersine, 0 ve kareler karedir ve $u\Delta = s^2$ ise $u = (s/\sqrt\Delta)^2$'dir. Böylece iki ikinci dereceden polinom da $K(\sqrt\Delta)$ üzerinde ancak ve ancak iki diskriminantı da iyi ise parçalanır.

$G = C_4$ ise $G \cap A_4 = \langle (12)(34) \rangle$ olur. Bu grup $\alpha_1\alpha_2$ ve $\alpha_1 + \alpha_2$'yi sabit bırakır, dolayısıyla ikisi de $K(\sqrt\Delta)$'dadır ve iki ikinci dereceden polinom orada parçalanır. Ayrıca $\alpha_1, \alpha_2$, $x^2 - (\alpha_1 + \alpha_2)x + \alpha_1\alpha_2$ polinomunun kökleridir, bu yüzden $K(\sqrt\Delta)$ üzerinde $f$'nin bu ikinci dereceden çarpanı vardır.

$G = D_4$ ise $G \cap A_4 = V_4$ olur ve bu geçişlidir, dolayısıyla @prop:ftgt-transitive gereğince $f$, $K(\sqrt\Delta)$ üzerinde indirgenemezdir. İki ikinci dereceden polinomun da $K(\sqrt\Delta)$ üzerinde parçalandığını varsayın. O zaman $V_4$, $\alpha_1\alpha_2$ ve $\alpha_1 + \alpha_2$'yi sabit bırakır. $(13)(24)$ elemanı bunları $\alpha_3\alpha_4$ ve $\alpha_3 + \alpha_4$'e gönderir, dolayısıyla bunlar ilk ikisine eşittir. O zaman $\{\alpha_1, \alpha_2\}$ ve $\{\alpha_3, \alpha_4\}$ aynı ikinci dereceden polinomun kökleri olur ve bu, köklerin farklı olmasıyla çelişir. Demek ki iki diskriminant birden iyi olamaz.
:::

Testin tamamı @fig:cgal-quartic-table içindeki resme sığar; her yaprakta bir örnek vardır.

::: figure fig:cgal-quartic-table {fig=a5-cgal-quartic-table width=0.95}
İndirgenemez bir dördüncü dereceden $f$ polinomunun grubu, kübik rezolventi $R$ ve diskriminantı $\Delta$ ile bulunur. $R$'nin $K$'deki kök sayısı dalı seçer. Sol dalda $\Delta$ karar verir, orta dalda $G = V_4$'tür. Tek kök varsa, $f$ polinomu $K(\sqrt\Delta)$ üzerinde çarpanlarına ayrılıyorsa $G = C_4$, aksi hâlde $G = D_4$'tür (@prop:cgal-c4-d4).
:::

::: algorithm alg:cgal-quartic (Q üzerinde indirgenemez bir dördüncü dereceden polinomun grubu)
1. Girdi: monik, indirgenemez bir $f = x^4 + ax^3 + bx^2 + cx + d \in \mathbb{Z}[x]$
2. @alg:cgal-discriminant algoritmasıyla $\Delta \gets \Delta(f)$ hesaplayın ve $R \gets$ kübik rezolvent alın
3. $R$'nin rasyonel köklerini bulun; bunlar 0 ya da $R$'nin sıfırdan farklı en düşük dereceli katsayısını bölen tam sayılardır
4. hiç kök yoksa, $\Delta$ bir kare ise $A_4$, değilse $S_4$ döndürün
5. üç kök varsa $V_4$ döndürün
6. tek kök $t$ olsun; $t^2 - 4d$ ve $a^2 - 4(b - t)$ ikisi de iyi ise $C_4$ döndürün
7. aksi hâlde $D_4$ döndürün
:::

`Group` fonksiyonu algoritmayı çalıştırır. Bu noktadan önce $\Delta$'yı hesaplamıştır ve bir kübik için $A_3$ ya da $S_3$ döndürür.

```go file=examples/A5/galoisgroup/galoisgroup.go region=quartic
roots := distinct(ResolventCubic(f))
switch len(roots) {
case 0: // the resolvent cubic is irreducible
    if square {
        return "A4", nil
    }
    return "S4", nil
case 3: // it splits
    return "V4", nil
}
// One rational root t = a1a2 + a3a4: G lies in D4, and G = C4 exactly
// when f factors over Q(sqrt(delta)), that is, when both
// y^2 - t y + d (roots a1a2, a3a4) and y^2 + a y + (b - t)
// (roots a1 + a2, a3 + a4) split over Q(sqrt(delta)).
t := roots[0]
a, b, d := new(big.Rat).SetInt(f.Coeff(3)), new(big.Rat).SetInt(f.Coeff(2)), new(big.Rat).SetInt(f.Coeff(0))
u1 := new(big.Rat).Mul(t, t)
u1.Sub(u1, new(big.Rat).Mul(big.NewRat(4, 1), d)) // t^2 - 4d
u2 := new(big.Rat).Sub(b, t)
u2.Mul(u2, big.NewRat(-4, 1)).Add(u2, new(big.Rat).Mul(a, a)) // a^2 - 4(b - t)
if inQSqrt(u1, delta) && inQSqrt(u2, delta) {
    return "C4", nil
}
return "D4", nil
```

::: example ex:cgal-quartic-groups (Beş dördüncü dereceden polinom, beş grup)
Beşi de $\mathbb{Q}$ üzerinde indirgenemezdir. $x^4 - 2$ ve $x^4 - 4x^2 + 2$ için bu, 2 için Eisenstein ölçütünden gelir; $x^4 - x - 1$ ise @ex:rcc-quartic örneğindeki polinomdur. $x^4 + 1$ için bu @prop:irrt-x4-plus-1 önermesidir. $x^4 + 8x + 12$ polinomunun rasyonel kökü yoktur ve 5 modülünde bir doğrusal çarpan ile indirgenemez bir kübiğin çarpımıdır, dolayısıyla ikinci dereceden çarpanı da yoktur.

| $f$ | $R$ | $\Delta$ | $G$ |
| --- | --- | --- | --- |
| $x^4 - x - 1$ | $x^3 + 4x - 1$, indirgenemez | $-283$ | $S_4$ |
| $x^4 + 8x + 12$ | $x^3 - 48x - 64$, indirgenemez | $331776 = 576^2$ | $A_4$ |
| $x^4 + 1$ | $x(x - 2)(x + 2)$ | $256 = 16^2$ | $V_4$ |
| $x^4 - 4x^2 + 2$ | $(x + 4)(x^2 - 8)$ | $2048 = 2 \cdot 32^2$ | $C_4$ |
| $x^4 - 2$ | $x(x^2 + 8)$ | $-2048$ | $D_4$ |

$x^4 - 4x^2 + 2$ için kök $t = -4$'tür, $t^2 - 4d = 8$ ve $a^2 - 4(b - t) = 0$ olur. Burada $8\Delta = 128^2$'dir, yani ikisi de iyidir ve $G = C_4$'tür. $x^4 - 2$ için kök $t = 0$'dır, $t^2 - 4d = 8$ olur ve ne $8$ ne de $8 \cdot (-2048)$ bir karedir. Böylece $G = D_4$ olur, @sec:ftgt-x4-minus-2 de bunu elle bulmuştu.
:::

$x^4 - 4x^2 + 2$ polinomunun kökleri $\pm\sqrt{2 \pm \sqrt 2}$'dir. $\sqrt{2 + \sqrt 2}\sqrt{2 - \sqrt 2} = \sqrt 2$ olduğundan her kök, diğer köklerin her birinin bir polinomudur. Bu yüzden parçalanma cisminin derecesi 4'tür, $C_4$'ün istediği gibi.

## Grubu S4 olan bir dördüncü dereceden polinomun bütün cisimleri

$x^4 - x - 1$ için grup $S_4$'tür ve temel teorem, onun 30 alt grubunun her biri için bir cisim verir. Eşlenik alt gruplar eşlenik cisimler verir (@prop:ftgt-conjugate-fields), bu yüzden her eşlenik sınıfından bir cisim bütün hikâyeyi anlatır. @fig:cgal-s4-lattices içindeki resim, alt grupların 11 sınıfını, karşılık gelen 11 cismin yanında çizer.

::: figure fig:cgal-s4-lattices {fig=a5-cgal-s4-lattices width=0.95}
Solda: $S_4$'ün alt gruplarının eşlenik sınıfları, her sınıftan bir temsilci ile; yükseklik indeksin logaritmasıyla orantılıdır, bu yüzden $\{1\}$ en üsttedir. Sağda: $f = x^4 - x - 1$ için sabit cisimler; $\alpha_1, \dots, \alpha_4$ onun kökleri, $\theta_1, \theta_2, \theta_3$ ise $R = x^3 + 4x - 1$ polinomunun kökleridir. Geçişli alt gruplar ve cisimleri vurgulu renktedir. Üstteki sınıfın bir üyesi alttaki sınıfın bir üyesinin maksimal alt grubu ise iki sınıf bir çizgiyle birleştirilir.
:::

Cisimlerden bazılarının bu kısımdan gelen adları vardır. $D_4$'ün sabit cismi $\mathbb{Q}(\theta_1)$'dir ve derecesi $[S_4 : D_4] = 3$'tür. $V_4$'ün sabit cismi, $R$'nin parçalanma cismi olan $\mathbb{Q}(\theta_1, \theta_2, \theta_3)$'tür ve derecesi 6'dır. $A_4$'ün sabit cismi $\mathbb{Q}(\sqrt{-283})$'tür. $\alpha_1$'in sabitleyeni olan $S_3$, derecesi 4 olan $\mathbb{Q}(\alpha_1)$ cismini sabit bırakır.

$S_4$'ün mertebesi 24'tür ve bu, 2'nin bir kuvveti değildir. Bu yüzden @thm:ftgt-constructible-2group gereğince, derecesi 4 olduğu hâlde $x^4 - x - 1$ polinomunun hiçbir kökü çizilebilir değildir. Bu, @sec:ftgt-consequences kısmında verilen sözü yerine getirir ve @ex:rcc-quartic örneğini tamamlar. Aynısı, grubu $A_4$ ya da $S_4$ olan her dördüncü dereceden polinom için geçerlidir ve grubu $D_4$, $C_4$ ya da $V_4$ olan hiçbiri için geçerli değildir.

::: check chk:cgal-quartics
1. $x^4 + 4x^2 + 2$ polinomunun kübik rezolventini ve grubunu bulun.
2. İndirgenemez olduğunda $x^4 + bx^2 + d$ polinomunun grubunun $D_4$'ün içinde olduğunu gösterin. ($R$'nin bir kökünü bulun.)
3. $S_4$'ün geçişli alt gruplarından hangileri $A_4$'ün içindedir?
:::
