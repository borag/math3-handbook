---
title: Korunumlu sistemlerde kaos
source: content/N10-dynamical-systems/12-area-preserving/07-apm-chaos.md
source_hash: "4b07eff7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:stm-homoclinic içindeki zorlanmış sarkaç $\theta'' + \sin\theta = 0.2\cos t$ için Hamilton fonksiyonu $H = \frac12 v^2 - \cos\theta - 0.2\,\theta\cos t$ ifadesidir. Burada $v = \theta'$ alınır ve fonksiyon $t$ bakımından $2\pi$ periyotludur. @sec:apm-liouville gereğince Poincaré dönüşümü alanı korur. $(\pi, 0)$ yakınındaki eyerin çarpanları yaklaşık $531$ ve $1/531$'dir. Bunların çarpımı, @thm:apm-eigenvalues teoreminin istediği gibi $1$'dir. Eyerin kararlı ve kararsız eğrileri transversal olarak kesişir (@thm:stm-melnikov) ve Smale-Birkhoff teoremi (@thm:hors-smale-birkhoff) her homoklinik noktanın yakınına bir at nalı yerleştirir. @fig:stm-tangle içindeki resimde ardışık kesişimler arasındaki loblar gerilir ve katlanır. Dönüşüm alanı koruduğu için her lobun alanı, görüntüsünün alanına eşittir.

Demek ki alan koruyan bir dönüşümde iki tür yörünge yan yana bulunabilir. Kararlı bir eliptik noktanın yakınında değişmez çemberler, düzenli hareketin adalarını çevreler. Bunların çevresinde hiperbolik yörüngelerin homoklinik yumakları kaotik bir deniz oluşturur. Bu denizde yörüngeler gezinir ve birbirine yakın yörüngeler üstel hızla ayrılır. @fig:apm-standard standart dönüşüm için bu karışımı gösterir: $K = 0.5$ için silindirin büyük kısmı düzenlidir, $K = 0.97$ için adalar ve deniz silindiri paylaşır, $K = 2$ için deniz silindirin yarısından fazlasını kaplar.

## Hénon-Heiles sistemi

Hénon ve Heiles, bir galaksinin düzlemindeki bir yıldızın hareketini şu Hamilton fonksiyonuyla incelediler [@henon1964]:
$$ H = \tfrac12 (p_x^2 + p_y^2) + \tfrac12 (x^2 + y^2) + x^2 y - \tfrac13 y^3 . $$ {#eq:apm-henon-heiles}
@ex:apm-oscillators örneğindeki iki osilatörde olduğu gibi, $H$ dışında ikinci bir ilk integralin olup olmadığını sordular. $H = E$ seviye kümesinde, $p_x > 0$ olmak üzere $x = 0$ düzlemi bir kesittir ve $p_x$ orada $y$ ile $p_y$ tarafından belirlenir. @thm:apm-poincare-section gereğince Poincaré dönüşümü $dy \, dp_y$ alanını korur. İkinci bir integral olsaydı her yörünge bir eğri üzerinde dururdu. Küçük $E$ için baktıkları her yerde eğriler buldular. $E = 1/8$ için @fig:apm-henon-heiles, adaların çevresindeki eğrileri ve kaotik yörüngelerin doldurduğu bir denizi gösterir. Resim, ikinci bir integralin var olmadığını düşündüren bir işarettir.

::: figure fig:apm-henon-heiles {fig=n10-apm-henon-heiles panels=1 width=1.0}
Hénon-Heiles sisteminin $1/8$ enerjisinde, $(y, p_y)$ koordinatlarıyla $x = 0$, $p_x > 0$ kesiti. $29$ yörünge, her biri $1500$ kesişimle, adım $0.04$ olan Runge-Kutta yöntemiyle çizildi ve enerji $10^{-5}$ doğrulukla korundu. Koyu: adaların çevresindeki değişmez eğriler üzerinde duran $19$ düzenli yörünge. Açık: sınır eğrisinin içindeki hücrelerin $0.45$'inden fazlasını kaplayan $10$ kaotik yörünge.
:::

@def:hors-henon-map tanımındaki Hénon dönüşümünün determinantı $-b$'dir ve $b = -1$ olduğunda alanı korur. O zaman düzlemin kuadratik, alan koruyan bir dönüşümüdür ve bunun gibi bir Poincaré dönüşümünün modelidir. Uygun $a$ değerleri için o da adalar ve bir deniz gösterir.

## Arnold difüzyonu

İki serbestlik derecesinde enerji seviyesinin boyutu $3$'tür. KAM teoreminin değişmez simitlerinin kesitleri @thm:apm-kam teoremindeki gibi eğrilerdir ve bu simitlerin boyutu $2$'dir. Simitler seviyeyi böler, bu yüzden iki simidin arasındaki bir yörünge sonsuza dek orada kalır. $n \ge 3$ serbestlik derecesinde seviyenin boyutu $2n - 1$, simitlerin boyutu $n$'dir ve bu boyut seviyeyi bölmeye yetmez. Arnold 1964'te, yörüngelerin simitler arasındaki boşluklardan geçerek uzun bir yol sürüklendiği bir örnek verdi; bu olaya bugün Arnold difüzyonu denir [@meiss1992]. Güneş sisteminin kararlılığı bu çerçevededir ve C20, Yerin ve Göğün Matematiği kitabının konusudur.

::: check chk:apm-chaos
1. İki serbestlik dereceli bir Hamilton sisteminin Poincaré dönüşümü, çarpanları $2$ ve $3$ olan hiperbolik bir sabit noktaya neden sahip olamaz?
2. $b = -1$ iken Hénon dönüşümünün alanı ve yönlendirmeyi koruduğunu gösterin.
3. @fig:apm-billiard-phase içindeki yörüngelerden hangileri kaotiktir?
:::
