---
title: Çözümler
source: content/A4-rings/11-noetherian-rings/solutions.md
source_hash: "88413615"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:noeth-acc
1. $(90) \subsetneq (45) \subsetneq (15) \subsetneq (5) \subsetneq (1)$. $\mathbb{Z}$ içinde kesin bir $(a) \subsetneq (b)$ adımı, $b$'nin $a$'nın öz böleni olduğu anlamına gelir. Bu yüzden en az bir asal çarpanı ortadan kaldırır. $90 = 2 \cdot 3^2 \cdot 5$ sayısının, katlılıkla sayıldığında dört asal çarpanı vardır.
2. $\mathbb{Q}$ bir cisimdir, $\mathbb{Z}/12$ sonludur ve $\mathbb{R}[x]$ bir PID'dir. Bu yüzden bu üçü Noether halkasıdır. $\mathbb{Z}[x_1, x_2, \dots]$ ise @ex:noeth-infinitely-many gereğince Noether halkası değildir.
3. $(n) \subseteq (m)$ ancak ve ancak $m \mid n$ ise geçerlidir. Bu yüzden $(n)$, ancak ve ancak $n$'nin $n$'den farklı ve $m \geq 2$ olan bir böleni yoksa $\mathcal{S}$ içinde maksimaldir. Maksimal elemanlar, $p$ asal olmak üzere $(p)$ idealleridir.
:::

::: answer chk:noeth-modules
1. $(1, 0)$ ve $(0, 1)$ elemanları tarafından üretilir ve $\mathbb{Z}$ Noether halkasıdır. Bu yüzden @prop:noeth-fg-module gereğince Noether modülüdür.
2. Modül Noether modülü değildir: $\mathbb{Z} \subsetneq \tfrac12 \mathbb{Z} \subsetneq \tfrac14 \mathbb{Z} \subsetneq \cdots$ zinciri hiç durmaz. Halka ise Noether halkasıdır. $a/2^k \in J$ ise $a = 2^k \cdot a/2^k \in J \cap \mathbb{Z}$ olur. Böylece $J$, $J \cap \mathbb{Z} = (n)$ tarafından üretilir ve $J = (n)$ olur. Her ideal esastır.
3. $R$-modül olarak $1, x, x^2$ tarafından üretilir. Bu yüzden @prop:noeth-fg-module gereğince bir Noether $R$-modülüdür. İdealleri $R$-alt modüller olduğundan, ideallerin her artan zinciri durur.
:::

::: answer chk:noeth-hilbert
1. $I$'nın her elemanı $2x g + x^2 h$ biçimindedir, yani $x$'in katıdır. Bu yüzden $L_0(I) = (0)$. Birinci dereceden bir eleman $2 g(0) x$ biçimindedir, çünkü diğer terimlerin derecesi en az $2$'dir ya da sadeleşir. Böylece $L_1(I) = (2)$. $x^2$ üreteci $L_2(I) = (1)$ verir.
2. $\mathbb{Z}[x, y]$'nin bir bölüm halkasıdır. $\mathbb{Z}[x, y]$, @cor:noeth-polynomials gereğince Noether halkasıdır ve Noether halkasının bölüm halkası da Noether halkasıdır.
3. $e < N$ olmak üzere $e$ dereceli bir polinomun baş terimini yok etmek için derecesi en çok $e$ olan polinomlar gerekir. $f_{N,j}$ polinomlarının katlarının derecesi en az $N$'dir. @ex:noeth-leading örneğinde $2x + 2$ üreteci, $4$ ve $x^2 + 3$ tarafından üretilen idealde değildir.
:::

::: answer chk:noeth-dickson
1. $x^3 y^2 - x y^5$ içinde $x^3 y^2$ terimi $x^2 y$'nin katıdır ve $x y^5$ terimi $y^4$'ün katıdır. Bu yüzden polinom idealin içindedir. $x^3 y^2 - x y^3$ içinde hiçbir üreteç $x y^3$'ü bölmez. Bu yüzden @lem:noeth-monomial-membership gereğince polinom idealde değildir.
2. $x^3 y^2$, $x^2 y$'nin katıdır ve $x y^3$, $y^3$'ün katıdır. Minimal üreteçler $x^4$, $x^2 y$ ve $y^3$'tür. Standart tek terimliler $1, x, x^2, x^3, y, xy, y^2, x y^2$'dir, yani sekiz tanedir.
3. $x^2 > x y^4 > x y > y^3$.
:::

::: answer chk:noeth-varieties
1. $V(xy, x + y - 2)$, $(2, 0)$ ve $(0, 2)$ noktalarından oluşur. $V(x^2 - y^2)$, $y = x$ ve $y = -x$ doğrularıdır.
2. @prop:noeth-variety-operations gereğince $V(x^2 - y^2) = V(x - y) \cup V(x + y)$ olur ve her doğru indirgenemezdir.
3. $f = x^2 + y^2$. $\mathbb{C}^2$ içinde böyle bir $f$ yoktur. Sabit bir $f$, $\emptyset$ ya da $\mathbb{C}^2$ verir. $f$, $y$'yi $d \geq 1$ dereceyle içeriyorsa $y^d$ katsayısını $c(x)$ diye yazın. $c(x_0) \neq 0$ olan sonsuz sayıdaki $x_0$ için $f(x_0, y)$ polinomunun $\mathbb{C}$ içinde bir kökü vardır. $f$ yalnızca $x$'i içeriyorsa $V(f)$ bir $x = x_0$ doğrusunun tamamını içerir. Her durumda $V(f)$ sonsuzdur.
:::

::: answer chk:noeth-factorization
1. Hayır. Halka bir tamlık bölgesi değildir, çünkü $x$'in $\varepsilon$ sınıfı için $\varepsilon^2 = 0$ olur ve önerme tamlık bölgeleri hakkındadır.
2. @prop:noeth-factorization-exists önermesinin ispatı yalnızca esas idealleri kullanır. $F[x_1, x_2, \dots]$ UFD'sinde esas ideallerin zincirleri durur. Sorudaki zincir ise esas olmayan ideallerden oluşur.
3. $(2, x)$, çünkü $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ bir cisimdir. $(3, x)$ ideali de olur.
:::

::: answer chk:noeth-primary
1. $(12)$ primer değildir, @prop:noeth-primary-z gereğince: $12$'nin $2$ ve $3$ olmak üzere iki asal çarpanı vardır. $(49) = (7^2)$ primerdir.
2. $(72) = (8) \cap (9)$.
3. Radikal $(x, y)$'dir. İdeal primerdir. Bölüm halkasının tabanı $1, x, x^2, y, xy, x^2 y$'dir. Derecesi $4$ olan her tek terimli $x^3$'ün ya da $y^2$'nin katıdır. Bu yüzden bölüm halkasının $(x, y)$ idealinin her $n$ elemanı için $n^4 = 0$ olur. $c \in F$ sıfırdan farklı olmak üzere $c + n$ elemanı tersinirdir ve tersi $c^{-1}(1 - n/c + n^2/c^2 - n^3/c^3)$'tür. Bu yüzden sıfır bölenlerde $c = 0$ olur ve onlar nilpotenttir.
:::

::: answer chk:noeth-artinian
1. $\mathbb{Z}/12 \supsetneq (2) \supsetneq (4) \supsetneq (0)$; eleman sayıları $12$, $6$, $3$ ve $1$'dir. Her kesin adım eleman sayısını $1$'den büyük bir sayıya böler, yani $12 = 2 \cdot 2 \cdot 3$'ün bir asal çarpanını tüketir. Hiçbir zincir üç adımdan uzun değildir.
2. $\mathbb{Q}$, $\mathbb{Z}/8 \times \mathbb{Z}/9$ ve $\mathbb{Q}[x]/(x^3)$ Artin halkalarıdır. $\mathbb{Z}[x]$ değildir: $(2) \supsetneq (4) \supsetneq \cdots$ hiç durmaz.
3. Asal idealler, $\mathbb{Q}[x]$'in $x^2 (x - 1)$'i içeren asal ideallerine karşılık gelir; bunlar $(x)$ ve $(x - 1)$'dir. İki bölüm halkası da $\mathbb{Q}$'dur, yani cisimdir. Bu yüzden iki asal ideal de maksimaldir.
:::

## Alıştırmalar

::: solution exr:noeth-generators-monomial
1. $x^2 y^3$, $x^2 y^2$'nin katıdır. Minimal üreteçler $x^5$, $x^3 y$, $x^2 y^2$ ve $x y^4$'tür.
2. $x^4 y$, $x^3 y$'nin katıdır ve $x y^5$, $x y^4$'ün katıdır. Bu yüzden $x^4 y + x y^5 \in I$. Hiçbir üreteç $x^4$'ü bölmez, bu yüzden @lem:noeth-monomial-membership gereğince $x^4 + x y^5 \notin I$.
3. Hayır: her üreteç $x$'in katıdır. $1, y, y^2, \dots$ tek terimlileri standarttır. Bu yüzden @prop:noeth-standard-basis gereğince $F[x, y]/I$ sonsuz boyutludur.
:::

::: solution exr:noeth-is-noetherian
1. Evet: $\mathbb{Z}[x, y]$'nin bir bölüm halkasıdır (@cor:noeth-polynomials).
2. Hayır, @ex:noeth-infinitely-many gereğince.
3. Evet: $x \mapsto \tfrac13$, $y \mapsto i$ altında $\mathbb{Z}[x, y]$'nin görüntüsüdür, yani $\mathbb{Z}[x, y]$'nin bir bölüm halkasıdır.
4. Evet: sonludur. Aynı zamanda $\mathbb{F}_2[x]$'in bir bölüm halkasıdır.
5. Evet. $J$ sıfırdan farklı bir ideal olsun ve $k$, elemanlarının sadeleşmiş paylarında $2$'nin en küçük üssü olsun. $u$ halkanın bir tersinir elemanı olmak üzere $2^k u$ elemanı $J$ içindedir ve $J$'nin her elemanı $2^k$'nin katıdır. Böylece $J = (2^k)$ olur ve halka bir PID'dir. @exr:noeth-fractions ikinci bir ispat verir.
:::

::: solution exr:noeth-small-varieties
1. $V(x^2 - y^2)$, $y = \pm x$ doğrularıdır. $V(x^2 + y^2)$ orijindir.
2. $V(xy, x - 1) = \{ (1, 0) \}$. $V(xy, x^2 + y^2 - 4)$, $(\pm 2, 0)$ ve $(0, \pm 2)$ olmak üzere dört noktadır.
3. $V(y - x^2, y - 1) = \{ (1, 1), (-1, 1) \}$. $V((y - x^2)(y - 1))$, parabolle $y = 1$ doğrusunun birleşimidir.
:::

::: solution exr:noeth-fractions
1. $R$, $S^{-1}R$'nin bir alt halkasıdır, bu yüzden $J \cap R$, $R$'nin bir idealidir. $a/s \in J$ ise $a = s \cdot (a/s) \in J \cap R$ olur. Tersine, $a \in J \cap R$ ve $s \in S$ ise $a/s = (1/s) \cdot a \in J$ olur.
2. $S^{-1}R$ içindeki $J_1 \subseteq J_2 \subseteq \cdots$ zinciri, $R$ içindeki $J_k \cap R$ zincirini verir ve bu zincir durur. 1. madde gereğince $J_k$, $J_k \cap R$ tarafından belirlenir. Bu yüzden ilk zincir de durur. $\mathbb{Z}_{(p)}$ için $S$'yi $p$ ile aralarında asal tam sayılar, $\mathbb{Z}[\tfrac1n]$ için $n$'nin kuvvetleri alın.
:::

::: solution exr:noeth-minimal-generators
1. $x^2 y^2$, $x^2 y$'nin katıdır. Minimal üreteçler $y^4$, $x y^3$, $x^2 y$ ve $x^3$'tür; merdivenin dört köşesidir.
2. Standart tek terimliler $1, x, x^2, y, xy, y^2, x y^2, y^3$'tür. Böylece @prop:noeth-standard-basis gereğince $\dim F[x, y]/I = 8$.
3. $(x, y)^3 = (x^3, x^2 y, x y^2, y^3)$ ve standart tek terimliler $1, x, y, x^2, xy, y^2$'dir.
:::

::: solution exr:noeth-surjective-injective
1. $\varphi^k(m) = 0$ ise $\varphi^{k+1}(m) = 0$ olur. $M$ bir Noether modülü olduğundan zincir durur: bir $n$ için $\ker \varphi^n = \ker \varphi^{n+1}$.
2. $\varphi^n$ örtendir, bu yüzden bir $m'$ için $m = \varphi^n(m')$ olur. Bu durumda $\varphi^{n+1}(m') = \varphi(m) = 0$, yani $m' \in \ker \varphi^{n+1} = \ker \varphi^n$ ve $m = \varphi^n(m') = 0$.
3. $2$ ile çarpma. Örtendir, çünkü $a/2^k$ sınıfı, $a/2^{k+1}$ sınıfının $2$ katıdır. $\tfrac12$ sınıfı çekirdeğindedir. Modül Noether modülü değildir: $1/2^k$'nin katlarının sınıfları hiç durmayan bir zincir oluşturur.
:::

::: solution exr:noeth-z-x-squared
1. $R$, Noether halkası olan $\mathbb{Z}[x]$'in bir bölüm halkasıdır. Ayrıca $R$, $\mathbb{Z}$-modül olarak $1$ ve $\varepsilon$ tarafından üretilir, bu yüzden bir Noether $\mathbb{Z}$-modülüdür. İdealleri alt modüllerdir.
2. $g = a + b\varepsilon$ olmak üzere $(2, \varepsilon) = (g)$ olduğunu varsayın. $\varepsilon \mapsto 0$ ile tanımlı $R \to \mathbb{Z}$ homomorfizması $(2, \varepsilon)$'u $(2)$'ye ve $(g)$'yi $(a)$'ya örten biçimde gönderir. Bu yüzden $a = \pm 2$. $\varepsilon = g(c + d\varepsilon) = ac + (bc + ad)\varepsilon$ yazın. O zaman $ac = 0$ ile $c = 0$ olur ve $1 = ad = \pm 2d$ imkânsızdır.
3. $R/(\varepsilon) \cong \mathbb{Z}$ bir tamlık bölgesidir, bu yüzden $(\varepsilon)$ asaldır, dolayısıyla primerdir.
:::

::: solution exr:noeth-ideal-of-points
1. Her $f$, $x_i - a_i$ kuvvetlerine açılarak $f(a) + \sum (x_i - a_i) g_i$ biçiminde yazılabilir. Bu yüzden ancak ve ancak $f \in (x_1 - a_1, \dots, x_n - a_n)$ ise $f(a) = 0$ olur. $a$ noktasındaki değerlendirme, $F[x_1, \dots, x_n]$ halkasından $F$ cismine, çekirdeği bu ideal olan örten bir homomorfizmadır. Bu yüzden ideal, @thm:rquo-first-isomorphism gereğince maksimaldir.
2. Her $\{a\} = V(x_1 - a_1, \dots, x_n - a_n)$ noktası bir varyetedir. Sonlu sayıda varyetenin birleşimi, @prop:noeth-variety-operations gereğince bir varyetedir. @prop:noeth-varieties-stop ispatı, her $X$ varyetesi için $V(I(X)) = X$ olduğunu gösterir.
3. $f = xy$ ve $g = x^2 + y^2 - x - y$. $x = 0$ ise $y^2 - y = 0$ olur ve $y = 0$ ise $x^2 - x = 0$ olur.
:::

::: solution exr:noeth-power-series
1. $f = a x^d + \cdots$ ve $g = b x^d + \cdots$, $I$ içindeyse $f - g = (a - b) x^d + \cdots$ ve $rf = ra x^d + \cdots$ da $I$ içindedir. Bu yüzden $L_d$ bir idealdir. $xf = a x^{d+1} + \cdots$ olduğundan $L_d \subseteq L_{d+1}$ olur. Zincir bir $N$'de durur. Her $d \leq N$ için, $I$ içinde, en düşük terimleri $c_{d,j} x^d$ olan $f_{d,1}, \dots, f_{d,k_d}$ elemanlarını seçin; burada $c_{d,j}$ elemanları $L_d$'yi üretir.
2. $f$'nin en düşük terimi $e < N$ olmak üzere $a x^e$ ise $a = \sum_j r_j c_{e,j}$ olur ve $f - \sum_j r_j f_{e,j}$ ifadesinin en düşük terimi daha yüksek bir dereceye geçer. En çok $N$ böyle adımdan sonra, en düşük teriminin derecesi en az $N$ olan bir $g \in I$ elemanına ya da $g = 0$'a ulaşırız.
3. $g$'nin en düşük terimi $e \geq N$ olmak üzere $a x^e$ ise $a \in L_N$ olur, yani $a = \sum_j r_{e,j} c_{N,j}$. $\sum_j r_{e,j} x^{e-N} f_{N,j}$ ifadesini çıkarın ve $e + 1, e + 2, \dots$ için tekrarlayın. $e$ adımı yalnızca derecesi en az $e$ olan katsayıları değiştirir. Bu yüzden $h_j = \sum_{e \geq N} r_{e,j} x^{e-N}$ kuvvet serileri iyi tanımlıdır ve $g - \sum_j h_j f_{N,j}$ ifadesinin her katsayısı $0$'dır. Dolayısıyla $f$, sonlu sayıdaki $f_{d,j}$ tarafından üretilen idealin içindedir.
:::

::: solution exr:noeth-hilbert-contradiction
1. $f_{k+1}$, $I \setminus (f_1, \dots, f_{k-1})$ içindedir ve $f_k$ bu kümenin en küçük dereceli elemanlarından biridir. Bu yüzden $\deg f_k \leq \deg f_{k+1}$. $I$ sonlu üreteçli olmadığından seçimler mümkündür.
2. $R$'nin ideallerinin zinciri durur, bu yüzden bir $k$ için $(a_1, \dots, a_k) = (a_1, \dots, a_{k+1})$ olur. O zaman $a_{k+1} \in (a_1, \dots, a_k)$.
3. $d_j = \deg f_j$ yazın. $g = f_{k+1} - \sum_{j \leq k} r_j x^{d_{k+1} - d_j} f_j$ polinomu $I$ içindedir ve $x^{d_{k+1}}$ katsayısı $a_{k+1} - \sum r_j a_j = 0$'dır. Böylece $\deg g < d_{k+1}$. $g \in (f_1, \dots, f_k)$ ise $f_{k+1}$ de öyledir. Dolayısıyla $g \in I \setminus (f_1, \dots, f_k)$ elemanı $f_{k+1}$'den daha küçük dereceye sahiptir ve bu, $f_{k+1}$'in seçimiyle çelişir.
:::

::: solution exr:noeth-dickson-induction
1. $i_1$, dizinin en küçük değerini aldığı bir indeks olsun. $i_2 > i_1$, $i_1$'den sonraki terimlerin en küçük değerini aldığı bir indeks olsun ve böyle sürsün. Her en küçük değer vardır, çünkü doğal sayıların boş olmayan her kümesinin bir en küçük elemanı vardır. Sonraki bir en küçük değer daha küçük bir terimler kümesi üzerinden alınır, bu yüzden öncekinden küçük olmaz.
2. $n = 1$ için 1. madde, $\alpha(i) \leq \alpha(j)$ olan $i < j$ verir. $n > 1$ için ilk bileşenleri azalmayan bir alt diziye geçin. $n - 1$ için varsayım gereğince, alt dizinin $i < j$ olan iki teriminin son $n - 1$ bileşeni sıralıdır. İlk bileşenleri de sıralıdır.
3. $x^{\alpha(1)}, \dots, x^{\alpha(k)}$ tek terimlileri $I$'yı üretmiyorsa, $I$'nın bir tek terimlisi onların idealinde değildir ve onu $x^{\alpha(k+1)}$ olarak seçeriz. Bu hiç durmazsa, 2. madde gereğince $\alpha(i) \leq \alpha(j)$ olan $i < j$ vardır ve $x^{\alpha(j)}$ önceki tek terimlilerin idealindedir; bu bir çelişkidir. Demek ki $I$'nın sonlu sayıda tek terimlisi onu üretir. Her birini, $M$'nin onu bölen bir tek terimlisiyle değiştirin.
:::

::: solution exr:noeth-subring-not-noetherian
1. Üreteçlerden $a \geq 1$ tanesinin çarpımı, $b$ herhangi bir doğal sayı olmak üzere $x^a y^b$ olur. Tersine, $S$'nin her tek terimlisi üreteçlerin bir çarpımıdır. Böylece $S$'nin tek terimlileri, $1$ ile $a \geq 1$ olan $x^a y^b$ tek terimlileridir ve $S$ bunlar tarafından gerilir.
2. $I_k$'nın bir elemanı $s_j \in S$ olmak üzere $\sum_{j \leq k} s_j x y^j$ biçimindedir. $s_j$'nin tek terimlileri $1$'dir ya da $x$-dereceleri en az $1$'dir. Bu yüzden sağdaki $x$-derecesi $1$ olan tek terimliler $x, xy, \dots, x y^k$ arasındadır ve $x y^{k+1}$ görünmez.
3. $S$, Noether halkası olan $F[x, y]$'nin bir alt halkasıdır ve $S$ Noether halkası değildir.
:::

::: solution exr:noeth-two-decompositions
1. $m \in M$ ise $m^k \in M^k$. $a \notin M$ ise $M$ maksimal olduğundan $M + (a) = R$ olur. Bu yüzden bir $b \in R$ ve $m \in M$ için $ab = 1 - m$. O zaman $ab(1 + m + \dots + m^{k-1}) = 1 - m^k$, yani $a$'nın sınıfı $R/M^k$ içinde tersinirdir. $R/M^k$'nin bir sıfır böleni tersinir değildir, bu yüzden bir $M$ elemanının sınıfıdır ve nilpotenttir. Ayrıca $M^k \neq R$. Böylece $M^k$ primerdir ve radikali $M$'dir.
2. @lem:noeth-monomial-membership gereğince iki tek terimli idealin kesişimi bir tek terimli idealdir ve bir tek terimli, iki idealin her birinden bir üreteç onu bölüyorsa kesişimdedir. $(x)$ ve $(x^2, y)$ için bu tek terimliler $x^2$'nin ya da $xy$'nin katlarıdır. $(x)$ ve $(x^2, xy, y^2)$ için $x^2$, $xy$ ya da $x y^2$'nin katlarıdır, yani yine $x^2$'nin ya da $xy$'nin katlarıdır. $(x)$ ideali asaldır ve $(x, y)$ maksimal olduğundan 1. madde gereğince $(x, y)^2$ primerdir.
3. $x \mapsto x$ ve $y \mapsto y + cx$ ile tanımlı $F[x, y]$ otomorfizması $\sigma$, $(x)$'i $(x)$'e, $(x^2, y)$'yi $(x^2, y + cx)$'e ve $I$'yı $(x^2, xy + cx^2) = I$'ya gönderir. Kesişimleri ve primer idealleri korur. $(x^2, y + cx)$ idealleri farklı $c$ değerleri için farklıdır: $g x^2 + h (y + cx)$ elemanının birinci dereceden terimleri $h(0, 0)(y + cx)$'tir, bu yüzden $x$ ve $c' \neq c$ için $y + c'x$ idealde değildir.
:::

::: solution exr:noeth-hilbert1890
1. $J$, bütün $F_k$ tarafından üretilen ideal olsun. @cor:noeth-polynomials gereğince sonlu sayıda üreteci vardır ve her biri sonlu sayıda $F_k$'nin bir bileşimidir. Görülen en büyük indeks $m$ olsun. O zaman $J = (F_1, \dots, F_m)$ olur ve her $F_k$ onun içindedir.
2. $J$ bir formlar kümesi tarafından üretilsin. Hiçbir sonlu alt küme $J$'yi üretmiyorsa, kümeden $F_1$'i seçin, sonra kümeden $F_{k+1} \notin (F_1, \dots, F_k)$ olacak biçimde $F_{k+1}$'i seçin. Hilbert'in ifadesi $F_{m+1} \in (F_1, \dots, F_m)$ verir; bu bir çelişkidir. Şimdi $J$, $f \in I$ için $f^h$ formları tarafından üretilsin. O zaman $f_i \in I$ olmak üzere $J = (f_1^h, \dots, f_r^h)$. $f \in I$ için $f^h = \sum A_i f_i^h$ yazın ve $x_0 = 1$ koyun. $f^h(1, x_1, \dots, x_n) = f$ olduğundan $f = \sum A_i(1, x_1, \dots, x_n) f_i$ elde ederiz. Böylece $I = (f_1, \dots, f_r)$.
3. $F_k = x_k$ alın. $x_1, \dots, x_m$'i $0$'a gönderen ve diğer değişkenleri sabit tutan homomorfizma $(x_1, \dots, x_m)$ idealini sıfırlar, $x_{m+1}$'i sıfırlamaz.
:::

::: solution exr:noeth-noether1921
1. $P = K \cap L$ olsun ve $K \neq P$, $L \neq P$ olsun. $k \in K \setminus P$ ve $l \in L \setminus P$ seçin. O zaman $kl \in K \cap L = P$ olur ve $P$ asal değildir.
2. $(a) \cap (b) = (\operatorname{lcm}(a, b))$ olduğundan $(0) = (a) \cap (b)$ eşitliği $a = 0$ ya da $b = 0$ gerektirir. $(p^k)$'yı içeren idealler $j \leq k$ için $(p^j)$'dir; bu bir zincirdir, bu yüzden bunlardan ikisinin kesişimi küçük olandır. $n > 1$'in iki asal çarpanı varsa $p \nmid m$ ve $m > 1$ olmak üzere $n = p^k m$ olur ve $(n) = (p^k) \cap (m)$; iki ideal de $(n)$'den büyüktür.
3. @exr:noeth-two-decompositions alıştırmasındaki gibi, iki idealde de bulunan tek terimliler $x^2$, $xy$ ya da $y^2$'nin katlarıdır. Bu yüzden kesişim $(x, y)^2$'dir; bu ideal primerdir ama indirgenemez değildir.
:::

::: solution exr:noeth-lasker1905
1. $(x) \cap (y)$ içindeki tek terimliler $xy$'nin katlarıdır. $(xy) \cap (x^2, y^2)$ içindeki tek terimliler $x^2 y$'nin ya da $x y^2$'nin katlarıdır. $(x)$ ve $(y)$ idealleri asaldır. $F[x, y]/(x^2, y^2)$ içinde, tabanı $1, x, y, xy$ olmak üzere, $(x, y)$ idealinin her $n$ elemanı için $n^3 = 0$ olur ve $c \neq 0$ için $c + n$ elemanı tersinirdir. Böylece $(x^2, y^2)$, $(x, y)$-primerdir.
2. $(x) \cap (y) = (xy)$, $I$ içinde olmayan $xy$'yi içerir. $(x) \cap (x^2, y^2)$, $x^2$'yi içerir ve $(y) \cap (x^2, y^2)$, $y^2$'yi içerir. İkisi de $I$ içinde değildir.
3. $V(x^2 y, x y^2)$, iki eksenin birleşimidir. $(x^2, y^2)$ idealinin varyetesi orijindir; orijin eksenler üzerindedir, bu yüzden varyete bu ideali görmez.
:::

::: solution exr:noeth-compute
1. Minimal üreteçler $x^4$, $y^3$, $z^2$, $x^2 y^2$, $xyz$ ve $x^3 z$'tür. Fonksiyon, $x^2 y^2$'nin katı olan $x^2 y^2 z$'yi eler.
2. Boyut $15$'tir. $z^0$ katmanında $1, x, x^2, x^3, y, xy, x^2 y, x^3 y, y^2, x y^2$ olmak üzere $10$ tek terimli vardır. $z^1$ katmanında $z, xz, x^2 z, yz, y^2 z$ olmak üzere $5$ tek terimli vardır.
3. $yz$ ve $y^2 z$ tek terimlileri çıkar ve $13$ standart tek terimli kalır. $xyz$ üreteci artık $yz$'nin katıdır ve minimal olmaktan çıkar.
:::
