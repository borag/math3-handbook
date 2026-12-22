---
title: Alıştırmalar
source: content/T4-elliptic-curves/02-group-law/exercises.md
source_hash: "3aceb02b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:glaw-double-three-five {level=1}
$y^2 = x^3 - 2$ eğrisi üzerinde, @eq:glaw-short-add ile $P = (3, 5)$ için $2P$ noktasını hesaplayın. Noktanın eğri üzerinde olduğunu kontrol edin.
:::

::: exercise exr:glaw-37a-inverse {level=1}
$y^2 + y = x^3 - x$ eğrisi üzerinde $(2, -3)$ noktasının tersini bulun. Her iki noktanın da eğri üzerinde olduğunu kontrol edin.
:::

::: exercise exr:glaw-delta-32a {level=1}
$y^2 = x^3 - x$ için $b_2$, $b_4$, $b_6$, $b_8$, $c_4$, $c_6$, $\Delta$ ve $j$ değerlerini hesaplayın. Gerçek noktalarının resmi kaç bileşenden oluşur?
:::

::: exercise exr:glaw-collinear-sum {level=1}
$E(K)$ içindeki üç $P$, $Q$, $R$ noktasının, katlılıklarıyla sayıldığında, ancak ve ancak $P + Q + R = O$ ise aynı doğru üzerinde olduğunu gösterin. Buradan $P * Q = -(P + Q)$ olduğunu çıkarın.
:::

::: exercise exr:glaw-lean-delta {level=1 lean=true}
Mathlib'de bir $R$ halkası üzerindeki Weierstrass denklemi bir `WeierstrassCurve R` ile verilir ve diskriminantı `WeierstrassCurve.Δ`, @def:glaw-discriminant tanımındaki gibi tanımlanır. $\mathbb{Q}$ üzerinde $y^2 = x^3 - x$ eğrisini tanımlayın ve tanımları açıp `norm_num` çağırarak diskriminantının 64 olduğunu ispatlayın.
:::

::: exercise exr:glaw-37a-multiples {level=2}
$y^2 + y = x^3 - x$ eğrisi üzerinde $P = (0, 0)$ olsun. @ex:glaw-37a-multiples içindeki $2P = (1, 0)$ ve $3P = (-1, -1)$ noktalarından başlayarak @prop:glaw-formulas ile $4P$, $5P$ ve $6P$ noktalarını hesaplayın.
:::

::: exercise exr:glaw-xy-weierstrass {level=2}
$y^2 + xy = x^3 - 1$ denklemini, tam kareye ve tam küpe tamamlayarak $Y^2 = X^3 - 27c_4X - 54c_6$ biçimine getirin. Diskriminantını ve j-değişmezini hesaplayın ve $\Delta$ değerinin @prop:glaw-delta-scale önermesinin öngördüğü çarpanla değiştiğini kontrol edin.
:::

::: exercise exr:glaw-j-zero-f7 {level=2}
$\mathbb{F}_7$ üzerinde $j = 0$ olan bütün eliptik eğrileri, $\mathbb{F}_7$ üzerinde izomorfizma farkıyla bulun. Bunların $b \in \{1, \dots, 6\}$ için $y^2 = x^3 + b$ eğrileri olduğunu gösterin ve her birinin noktalarını sayın.
:::

::: exercise exr:glaw-order-f5 {level=2}
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde, katlarını hesaplayarak $(0, 1)$ noktasının mertebesinin 9 olduğunu gösterin. Sonra yeni bir hesap yapmadan $(2, 1)$ ve $(3, 4)$ noktalarının mertebelerini bulun.
:::

::: exercise exr:glaw-flex-order-three {level=2}
$E$, $K$ üzerinde bir eliptik eğri olsun ve $P \in E(K)$, $P \neq O$ olsun. $P$ noktasının ancak ve ancak $3P = O$ ise bir büküm olduğunu gösterin. $y^2 = x^3 + 1$ eğrisinin rasyonel bükümlerini bulun ve iddiayı @prop:glaw-e1-z6 ile kontrol edin.
:::

::: exercise exr:glaw-sum-cubes-26 {level=2}
$26 = 3^3 + (-1)^3$ olduğundan $u^3 + v^3 = 26$ kübiğinin $(3, -1)$ rasyonel noktası vardır. Bu noktayı @prop:glaw-fermat-cubic içindeki modele taşıyın, orada iki katını alın ve geri taşıyın. 26'nın iki pozitif rasyonel sayının küplerinin toplamı olduğunu gösterin.
:::

::: exercise exr:glaw-assoc-thousand {level=2 compute=true}
$y^2 = x^3 - 2$ eğrisi üzerinde $P = (3, 5)$ noktasının $-10 \le k \le 10$ için $kP$ katlarından 1000 rastgele $A$, $B$, $C$ üçlüsü alın. $(A + B) + C = A + (B + C)$ eşitliğini kesin rasyonel aritmetikle kontrol edin. $30P$ noktasının $x$ koordinatının kesir çizgisinin üstünde ve altında onluk yazılışta kaç basamağı vardır?
:::

::: exercise exr:glaw-cayley-bacharach-distinct {level=3}
$K$, $2 \neq 0$ olan bir cisim olsun. $F_1$ ve $F_2$, $K$ üzerinde ortak çarpanı olmayan ve $\mathbb{P}^2(K)$ içindeki dokuz farklı noktada birlikte sıfır olan kübik formlar olsun. (a) Dokuz noktadan hiçbir dördünün bir doğru üzerinde olmadığını gösterin. (b) Hiçbir yedisinin bir konik üzerinde olmadığını gösterin. (b) maddesinde $\overline{K}$ cismine geçin ve @prop:cubc-bezout-conic önermesini kullanın. (c) Bu noktalardan sekizinden geçen her kübiğin dokuzuncudan da geçtiği sonucuna varın.
:::

::: exercise exr:glaw-delta-scale {level=3}
@prop:glaw-delta-scale önermesini ispatlayın. (a) Her değişimi bir kaydırma, bir kayma ve bir ölçeklemeye ayırarak yazın. (b) Her birinde $b_i$ değerlerinin nasıl değiştiğini hesaplayın. (c) Her karakteristikte $c_4$, $c_6$ ve $\Delta$ için kuralları çıkarın.
:::

::: exercise exr:glaw-j-classifies {level=3}
@thm:glaw-j-classifies teoreminin ispatını tamamlayın: cebirsel kapalı bir $K$ üzerinde, j-değişmezi aynı olan ve $ab \neq 0$ olan kısa biçimler için $u^4 = a/a'$ ve $u^6 = b/b'$ olacak şekilde bir $u$ bulun. Sonra $ab \neq 0$ iken bu önermenin $\mathbb{Q}$ üzerinde geçersiz olduğunu bir örnekle gösterin.
:::

::: exercise exr:glaw-real-circles {level=3}
$E$, $\mathbb{R}$ üzerinde $y^2 = x^3 + ax + b$ eğrisi olsun. $E(\mathbb{R})$ grubunun $\mathbb{R}/\mathbb{Z}$ ya da $\mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ olduğunu ispatlayın. (a) $E$ eğrisinin $\Lambda$ kafesinin $\bar\Lambda = \Lambda$ koşulunu sağladığını gösterin. (b) Gerçek noktaların $\bar z - z \in \Lambda$ olan $z$ değerlerinden geldiğini gösterin. (c) $\Lambda$ dikdörtgensel olduğunda ve olmadığında $\mathbb{C}/\Lambda$ içindeki bu alt grubu bulun. (d) İki durumu $\Delta$ değerinin işaretiyle eşleştirin.
:::

::: exercise exr:glaw-poincare {level=4 source=poincare1901}
Poincaré, bir kübiğin herhangi bir rasyonel noktasını başlangıç noktası olarak kullandı. $E$, sıfırı $O$ olan ve $\mathbb{Q}$ üzerinde tanımlı bir eliptik eğri olsun ve $T \in E(\mathbb{Q})$ olsun. (a) $P \oplus Q = T * (P * Q)$ tanımının $E(\mathbb{Q})$ kümesini sıfırı $T$ olan değişmeli bir grup yaptığını gösterin. (b) $P \oplus Q = P + Q - T$ olduğunu ve $P \mapsto P - T$ dönüşümünün $(E(\mathbb{Q}), \oplus)$ grubundan $(E(\mathbb{Q}), +)$ grubuna bir izomorfizma olduğunu gösterin. (c) Grubun yapısının sıfırın seçimine bağlı olmadığı sonucuna varın.
:::

::: exercise exr:glaw-nagell {level=4 source=nagell1928}
$C$, büküm olmayan bir $P$ rasyonel noktası bulunan tekil olmayan bir kübik olsun. (a) $P$ noktasındaki teğetin $C$ eğrisini $Q \neq P$ olan bir rasyonel noktada kestiğini gösterin. (b) Koordinatları $Q = [0 : 1 : 0]$ olacak şekilde seçin ve $F = y^2L + yM + N$ olduğunu gösterin; burada $L$, $M$, $N$, $x$ ve $z$ cinsinden sırasıyla 1, 2 ve 3 dereceli formlardır. (c) $G = M^2 - 4LN$ dördüncü dereceden olmak üzere $4LF = (2Ly + M)^2 - G$ olduğunu ve $G$ formunun, $Q$ ile $P$ noktalarından geçen doğruya karşılık gelen $\mathbb{P}^1$ noktasında sıfır olduğunu gösterin. (d) $\eta^2 = g(x)$ olsun; burada $g$, basit bir $r$ rasyonel köküne sahip bir dördüncü derece polinomdur. $x = r + 1/t$ dönüşümünün bunu $t$ cinsinden bir kübiğe çevirdiğini gösterin ve bu kübiği Weierstrass biçimine getirin.
:::
