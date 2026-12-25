---
title: Düzenli homotopi
source: content/G9-differential-topology/11-immersions-h-principle/02-hpri-regular.md
source_hash: "6c2d32d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi daldırmalar birbirine taşınabilir? Düzlemdeki kapalı eğriler için cevabı bir tam sayı verir, uzaydaki kapalı eğriler için ise hiçbir engel yoktur.

## İki tanım

Bu bölümde $M$, boyutu $m$ olan bir manifold, $N$ ise boyutu $n$ olan bir manifolddur; her ikisinin de sınırı yoktur.

::: definition def:hpri-regular-homotopy (Düzenli homotopi) {lean="none: Mathlib has immersions of manifolds, but no homotopies through immersions"}
$f_0, f_1 \colon M \to N$ daldırmalar olsun. $f_0$'dan $f_1$'e bir [[smooth-homotopy|pürüzsüz homotopi]] $H \colon M \times \mathbb{R} \to N$ verilsin. Her $t \in [0, 1]$ için $H_t$ bir daldırma ise $H$'ye $f_0$'dan $f_1$'e bir **düzenli homotopi** (regular homotopy) denir. Bu durumda $f_0$ ve $f_1$ daldırmalarına *düzenli homotop* denir.
:::

Pürüzsüz homotopilerde olduğu gibi, yalnızca $[0, 1]$ içindeki zamanlar önemlidir. @eq:pou-step ile verilen $h$ basamağını kullanarak $H_t$ yerine $H_{h(3t - 1)}$ koyarız. Yeni homotopi $t \leq 1/3$ için ve $t \geq 2/3$ için sabittir. Bu yüzden iki düzenli homotopi birleştirilip bir homotopi yapılabilir ve düzenli homotop olmak bir denklik bağıntısıdır.

Bir daldırmanın diferansiyeli, her lif üzerinde birebir olan bir [[bundle-homomorphism|demet homomorfizması]] $TM \to TN$'dir. Şimdi onun bir diferansiyel olduğunu unutalım.

::: definition def:hpri-formal-immersion (Biçimsel daldırma) {lean="none: Mathlib has no type of the injective bundle maps between two tangent bundles"}
Pürüzsüz bir $f \colon M \to N$ dönüşümü ile $f$ üzerinde pürüzsüz bir $A \colon TM \to TN$ demet homomorfizmasından oluşan ve $A_x \colon T_xM \to T_{f(x)}N$ dönüşümlerinin hepsi birebir olan bir $(f, A)$ ikilisine, $M$'nin $N$ içine bir **biçimsel daldırma**sı (formal immersion) denir. $A = df$ ise bu ikiliye *holonom* denir.

Biçimsel daldırmaların bir *homotopisi*, biçimsel daldırmalardan oluşan ve $(x, t)$'ye pürüzsüz bağlı olan bir $(f_t, A_t)$, $0 \leq t \leq 1$, ailesidir.
:::

Holonom biçimsel daldırmalar, daldırmalardır. Bir $H$ düzenli homotopisi, biçimsel daldırmaların $(H_t, dH_t)$ homotopisini verir. Karşıtı bu bölümün konusudur: biçimsel daldırmaların $df_0$'dan $df_1$'e bir homotopisi, bir düzenli homotopi verir mi? Soru yalnızca $m \leq n$ için anlamlıdır, çünkü $m > n$ için birebir bir doğrusal $T_xM \to T_yN$ dönüşümü yoktur. @fig:hpri-formal holonom olmayan bir biçimsel daldırma gösteriyor. @lem:hpri-smoothing, homotopilerin yalnızca sürekli olmasının bir fark yaratmadığını gösterecek.

::: figure fig:hpri-formal {fig=g9-hpri-formal width=1.0}
Bir yüzeyin uzay içine biçimsel bir daldırması. (a) $A_x(T_xM)$ düzlemleri yüzeyin teğet düzlemleridir: ikili holonomdur. (b) Aynı dönüşüm, başka bir düzlem alanıyla. Her düzlem teğet düzlemin dışına döndürülmüştür, ama $T_xM \to \mathbb{R}^3$ dönüşümü hâlâ birebirdir.
:::

## Dönme sayısı

Düzlemin bir noktasını karmaşık sayı olarak yazarız ve $S^1 = \mathbb{R}/\mathbb{Z}$ alırız. Buna göre regüler bir kapalı eğri, bir $S^1 \to \mathbb{C}$ daldırmasıdır; başka bir deyişle $c(s + 1) = c(s)$ ve $c'(s) \neq 0$ koşullarını sağlayan pürüzsüz bir $c \colon \mathbb{R} \to \mathbb{C}$ fonksiyonudur. Bu eğrinin *teğet ilmeği* $c'/|c'| \colon S^1 \to S^1$ ilmeğidir.

Yolların yükseltilmesi gereğince (@prop:fgrp-path-lifting) şu eşitliği sağlayan sürekli bir $u \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu vardır:
$$ c'(s) = |c'(s)| \, e^{i u(s)} . $$ {#eq:hpri-angle}
$u$ fonksiyonu pürüzsüzdür, çünkü $u \mapsto e^{iu}$ çember üzerine örten bir yerel difeomorfizmadır. Bu fonksiyon $2\pi\mathbb{Z}$ içindeki bir sabit farkıyla biriciktir. Ona $c$'nin bir *açısı* deriz.

::: definition def:hpri-turning (Dönme sayısı) {lean="none: Mathlib has no degree of a loop in the circle and no turning number"}
Regüler bir $c$ kapalı eğrisinin *dönme sayısı*, teğet ilmeğinin [[loop-degree|derecesi]]dir. Yani $c$'nin bir $u$ açısı için şu tam sayıdır:
$$ \operatorname{tn}(c) = \frac{u(1) - u(0)}{2\pi} $$ {#eq:hpri-turning}
:::

::: proposition prop:hpri-turning (Dönme sayısının özellikleri) {lean="none: Mathlib has no turning number"}
$c$, bir açısı $u$ olan regüler bir kapalı eğri olsun.

1. Her $s$ için $u(s + 1) - u(s) = 2\pi \operatorname{tn}(c)$ olur. Bu yüzden $\operatorname{tn}(c)$ taban noktasına bağlı değildir.
2. $\bar{c}(s) = c(-s)$ eğrisi ve $c$'nin bir doğruya göre ayna görüntüsü $c^*$ için $\operatorname{tn}(\bar{c}) = \operatorname{tn}(c^*) = -\operatorname{tn}(c)$ olur.
3. Düzenli homotop eğrilerin dönme sayıları aynıdır.
:::

::: proof
1. $c'$ fonksiyonunun periyodu $1$ olduğundan, sürekli $u(s + 1) - u(s)$ fonksiyonu değerlerini $2\pi\mathbb{Z}$ içinde alır. Bu yüzden sabittir ve $s = 0$'da değeri $2\pi \operatorname{tn}(c)$'dir. Başka bir açı $u$'dan bir sabit kadar farklıdır ve bu sabit sadeleşir.

2. $\bar{c}'(s) = -c'(-s)$ olduğundan $u(-s) + \pi$, $\bar{c}$'nin bir açısıdır. Bu açı $u(-1) - u(0) = -2\pi \operatorname{tn}(c)$ kadar değişir. Bir doğruya göre yansıma, $a = e^{i\alpha}$ olmak üzere $z \mapsto a \bar{z} + b$ biçimindedir. Bu yüzden $\alpha - u$, $c^*$'ın bir açısıdır.

3. Bir $c_t$ düzenli homotopisi için $(s, t) \mapsto c_t'(s) / |c_t'(s)|$ dönüşümü çemberdeki ilmeklerin bir homotopisidir. Bu yüzden derece sabittir (@lem:fgrp-degree-homotopy).
:::

::: example ex:hpri-turning (Dönme sayıları)
$k \neq 0$ için $e^{2\pi i k s}$ eğrisi çemberin çevresini $|k|$ kez dolanır; $k < 0$ ise bunu negatif yönde yapar. Türevi $2\pi i k \, e^{2\pi i k s}$ olduğundan dönme sayısı $k$'dir. Özel olarak, çemberin ve ters yönlü çemberin dönme sayıları $1$ ve $-1$'dir. @prop:hpri-turning gereğince düzlemdeki hiçbir düzenli homotopi çemberin içini dışına çevirmez.

$c(s) = \bigl( \sin 2\pi s, \sin 4\pi s \bigr)$ sekiz eğrisi için $c'(s) = 2\pi (\cos 2\pi s, 2\cos 4\pi s)$ olur. $\cos 2\pi s = 0$ ise $\cos 4\pi s = -1$ olur, bu yüzden $c$ regülerdir. Ayrıca $c'(-s) = c'(s)$ olur. Bu yüzden $u(-s) - u(s)$ sabittir ve $s = 0$'da değeri $0$'dır. Bu, $u(1/2) = u(-1/2)$ verir ve dönme sayısı $0$'dır. @fig:hpri-turning dört farklı dönme sayısına sahip eğriler gösteriyor.
:::

::: figure fig:hpri-turning {fig=g9-hpri-turning width=1.0}
Teğet yönlerinden bazılarıyla birlikte dört regüler kapalı eğri ve her eğrinin altında, $u / 2\pi$ açısı olarak teğet ilmeği. (a) Sekiz eğrisinin dönme sayısı $0$'dır. (b) Bir ovalin dönme sayısı $1$'dir. (c) Küçük bir iç ilmeği olan bir eğrinin dönme sayısı $2$'dir. (d) Negatif yönlü bir çemberin dönme sayısı $-1$'dir.
:::

## Düzlemdeki eğriler

::: theorem thm:hpri-whitney-graustein (Whitney-Graustein teoremi) {lean="none: Mathlib has no turning number and no regular homotopy"}
Düzlemdeki iki regüler kapalı eğri, ancak ve ancak dönme sayıları aynı ise düzenli homotoptur.
:::

@ex:hpri-turning gereğince her $k$ tam sayısı için dönme sayısı $k$ olan bir eğri vardır. Buna göre **Whitney-Graustein teoremi** (Whitney-Graustein theorem), regüler kapalı eğrilerin sınıflarının tam sayılara karşılık geldiğini söyler.

::: proof
*Plan.* Yönlerden biri @prop:hpri-turning ile verilir. Öbür yön için her iki eğriyi de bir normal biçime getiririz. Sonra iki *açıyı* bir doğru parçasıyla birleştirir ve eğrileri integral alarak buluruz. Periyodik bir fonksiyonun integrali, ortalaması $0$ olmadıkça periyodik değildir, bu yüzden ortalamayı çıkarırız. Bunun türevi $0$ yapmadığını göstermeliyiz.

*Normal biçim.* $c$, uzunluğu $L$ ve dönme sayısı $k$ olan regüler bir eğri olsun. Aşağıdaki homotopiler düzenlidir.

- $c$'yi $1$'den $1/L$'ye kadar olan sayılarla çarpın. Artık uzunluk $1$'dir.
- $\sigma(s) = \int_0^s |c'|$ olsun. Bu, $\mathbb{R}$'nin $\sigma(s + 1) = \sigma(s) + 1$ eşitliğini sağlayan bir difeomorfizmasıdır. $\varphi_r(s) = (1 - r) s + r \sigma^{-1}(s)$ fonksiyonlarının türevleri pozitiftir ve $\varphi_r(s + 1) = \varphi_r(s) + 1$ olur. Bu yüzden $c \circ \varphi_r$, $0 \leq r \leq 1$, $c$'den $|c'| = 1$ olan bir eğriye bir düzenli homotopidir.
- Taban noktasını değiştirin: $0 \leq r \leq 1$ ve sabit bir $b$ sayısı için $c(s + rb)$. Sonra $c$'yi döndürün ve öteleyin.

Son iki hareket sayesinde $c(0) = 0$ ve $u(0) = 0$ olmak üzere $c'(s) = e^{iu(s)}$ olduğunu varsayabiliriz. $k = 0$ ise $u$ açısının periyodu $1$'dir. Bu durumda yeni taban noktasını, $u$'nun maksimumunu aldığı bir nokta olarak seçeriz. Döndürmeden sonra $u(0) = 0$ ve $u \leq 0$ olur.

*Homotopi.* $c_0$ ve $c_1$, aynı $k$ dönme sayısına ve $u_0$ ile $u_1$ açılarına sahip, normal biçimde eğriler olsun. $0 \leq r \leq 1$ için şunları tanımlayalım:
$$ u_r = (1 - r) u_0 + r u_1, \qquad m_r = \int_0^1 e^{i u_r(s)} \, ds, \qquad c_r(s) = \int_0^s \bigl( e^{i u_r(\sigma)} - m_r \bigr) \, d\sigma . $$ {#eq:hpri-wg}
$u_r(s + 1) = u_r(s) + 2\pi k$ olduğundan $e^{iu_r}$ fonksiyonunun periyodu $1$'dir. İntegrali alınan fonksiyonun periyodu $1$, ortalaması $0$'dır, bu yüzden $c_r$'nin periyodu $1$'dir. $c_r$, $(r, s)$'ye göre pürüzsüzdür. $r = 0$ için $m_0 = \int_0^1 c_0' = 0$ olur, bu yüzden @eq:hpri-wg yeniden $c_0$'ı ve aynı şekilde $c_1$'i verir.

*$u_r$ fonksiyonu sabit değildir.* $k \neq 0$ için bu, $u_r(1) - u_r(0) = 2\pi k$ eşitliğinden çıkar. $k = 0$ olsun ve $u_r$'nin sabit olduğunu varsayalım. O zaman $u_r = u_r(0) = 0$ olur. $(1 - r) u_0$ ve $r u_1$ fonksiyonlarının her ikisi de $\leq 0$'dır, bu yüzden her ikisi de $0$'dır. $1 - r$ ve $r$ sayılarından en az biri $0$ değildir, bu yüzden her yerde $u_0 = 0$ ya da her yerde $u_1 = 0$ olur. Açısı bu olan eğri $c_i(s) = s$'dir ve kapalı değildir. Bu bir çelişkidir.

*$c_r$ eğrisi regülerdir.* $|m_r| < 1$ olduğunu gösterelim. O zaman $c_r'(s) = e^{iu_r(s)} - m_r \neq 0$ olur. $m_r = |m_r| e^{i\alpha}$ yazalım. O zaman şu elde edilir:
$$ |m_r| = \int_0^1 \operatorname{Re} \bigl( e^{i(u_r(s) - \alpha)} \bigr) \, ds = \int_0^1 \cos \bigl( u_r(s) - \alpha \bigr) \, ds . $$
İntegrali alınan sürekli fonksiyon en çok $1$'dir. Her yerde $1$ değildir, çünkü öyle olsaydı $u_r$ bütün değerlerini $\alpha + 2\pi\mathbb{Z}$ içinde alırdı ve sabit olurdu. Bu yüzden integral $1$'den küçüktür.
:::

$k = 0$ için taban noktasının seçimi önemlidir. Bu seçim olmadan $u_1 = -u_0$ olabilir ve o zaman $u_{1/2} = 0$ ve $c_{1/2}' = 0$ olur.

## Uzaydaki eğriler

$\mathbb{R}^3$ içindeki regüler bir $c$ kapalı eğrisi için teğet ilmek $S^2$ küresinde yatar. $S^2$'deki bir ilmeğin derecesi yoktur, bu yüzden hiçbir engel beklemeyiz.

::: proposition prop:hpri-space-curves (Uzaydaki kapalı eğriler) {lean="none: Mathlib has no regular homotopy"}
$\mathbb{R}^3$ içindeki herhangi iki regüler kapalı eğri düzenli homotoptur.
:::

::: proof
Son ispattaki gibi, $i = 0, 1$ için $|c_i'| = 1$ ve $c_i(0) = \mathbf{0}$ olduğunu varsayabiliriz. $T_i = c_i' \colon S^1 \to S^2$ teğet ilmeklerinin ortalaması $\int_0^1 T_i = \mathbf{0}$'dır. Bu yüzden sabit değildirler.

*Sabit olmayan ilmeklerden oluşan bir yol.* $S^1$'in her noktası $T_i$'nin bir kritik noktasıdır. Bu yüzden Sard teoremi gereğince (@thm:pou-sard) her iki görüntü de $S^2$ içinde sıfır ölçülüdür ve her ikisinin de dışında kalan bir $q$ noktası vardır. $q$'dan stereografik izdüşüm bir $\psi \colon S^2 \setminus \{q\} \to \mathbb{R}^2$ difeomorfizmasıdır. $a_i = \psi \circ T_i$ olsun. $j = 1, 2, 3$ için $e_j(s) = (\cos 2\pi j s, 0)$ olsun. $(1 - r) a_i + r e_j$ ilmeklerinden birinin sabit olduğunu varsayalım. O zaman $r \neq 0$ olur ve bir $\mu \neq 0$ sayısıyla $e_j' = \mu a_i'$ olur. $e_1', e_2', e_3'$ fonksiyonlarının hiçbir ikisi orantılı değildir, bu yüzden her $i$ için bu durum en çok bir $j$ için ortaya çıkar. Demek ki bu durumun ne $a_0$ için ne de $a_1$ için ortaya çıktığı bir $j$ vardır. $a_0$'dan $e_j$'ye ve $e_j$'den $a_1$'e doğru parçaları boyunca gideriz ve iki parçayı $e_j$'de $h$ basamağıyla pürüzsüz olarak birleştiririz. Bu, $\psi^{-1}$ ile birlikte $S^2$'deki ilmeklerin pürüzsüz bir $T_r$, $0 \leq r \leq 1$, ailesini verir. Bu aile $T_0$'da başlar, $T_1$'de biter ve hiçbir sabit ilmek içermez.

*İntegral alma.* $m_r = \int_0^1 T_r$ ve $c_r(s) = \int_0^s (T_r - m_r)$ olsun. Önceki gibi $c_r$'nin periyodu $1$'dir. $m_r \neq \mathbf{0}$ ise $|m_r|$, $\langle T_r(s), m_r / |m_r| \rangle$ fonksiyonunun ortalamasıdır. Bu fonksiyon en çok $1$'dir ve her yerde $1$ değildir, çünkü $T_r$ sabit değildir. Bu yüzden $|m_r| < 1$ ve $c_r' = T_r - m_r \neq \mathbf{0}$ olur. $m_0 = m_1 = \mathbf{0}$ olduğundan aile, verilen iki eğriyi birleştirir.
:::

## Küre üzerindeki eğriler

Küre üzerinde düzlem resmi yanıltır. Daha çok yer vardır, çünkü bir eğri arkadan dolaşabilir. Ama sayılacak yeni bir şey de vardır.

::: example ex:hpri-sphere-curves (Küre üzerindeki bir çemberin iki yönü)
Enlem çemberleri
$$ c_h(s) = \bigl( \sqrt{1 - h^2} \cos 2\pi s, \ \sqrt{1 - h^2} \sin 2\pi s, \ h \bigr), \qquad -1 < h < 1, $$
$S^2$ üzerinde regüler eğrilerdir. $h$'yi ekvatorun üzerinden geçirerek $1/2$'den $-1/2$'ye götürün. Sonra küreyi birinci eksen çevresinde $\pi$ açısıyla döndürün. Bu dönüşüm $(x, y, z)$'yi $(x, -y, -z)$'ye gönderir. Sonuç $c_{1/2}(-s)$'dir. Demek ki küre üzerinde çember ile ters yönlü çember düzenli homotoptur. Düzlemde değildirler.

*Bir değişmez.* $S^2$ üzerindeki regüler bir $c$ kapalı eğrisi için $v = c'/|c'|$ olsun ve $\Phi_c(s) \in SO(3)$, sütunları $c(s)$, $v(s)$ ve $c(s) \times v(s)$ olan matris olsun. Bu, $SO(3)$ içinde bir ilmektir. @thm:lgp-su2-so3 içindeki $\rho \colon S^3 \to SO(3)$ örtüsü $q$ ile $-q$'yu aynı dönmeye gönderir. $\Phi_c$'yi $S^3$ içinde bir $\tilde{\Phi}$ yoluna yükseltin (@lem:lgp-lifting). O zaman bir $\varepsilon(c) = \pm 1$ işaretiyle $\tilde{\Phi}(1) = \varepsilon(c) \tilde{\Phi}(0)$ olur. Öbür yükseltme $-\tilde{\Phi}$'dir ve işareti aynıdır. Bir $c_t$ düzenli homotopisi için $\Phi_{c_t}(s)$ matrisleri $(s, t)$'ye sürekli bağlıdır. Bunlar kare üzerinde sürekli bir dönüşüme yükselir, bu yüzden işaret değişemez.

*Düzlemden gelen bir eğri için değer.* $\psi \colon \mathbb{R}^2 \to S^2 \setminus \{q\}$ bir stereografik izdüşümün tersi olsun. $c$, düzlemde bir açısı $u$ ve dönme sayısı $k$ olan regüler bir kapalı eğri olsun. $\varepsilon(\psi \circ c) = (-1)^k$ olduğunu gösterelim. $0 < t \leq 1$ olmak üzere $\psi(tc)$ eğrileri regülerdir. Birim teğet vektörleri $v_t = d\psi_{tc}(c') / |d\psi_{tc}(c')|$'dir ve bu formül $t = 0$ için de anlamlıdır. Bu yüzden $\Phi_{\psi(tc)}$ ilmekleri $t = 0$'a sürekli olarak genişler. Limitin birinci sütunu $x_0 = \psi(\mathbf{0})$'dır. İkinci sütun, $d\psi_{\mathbf{0}}(e^{iu(s)})$ vektörünün uzunluğuna bölümüdür. $\psi$ açıları koruduğundan bu vektör, sabit bir birim vektörün $x_0$ çevresinde $u(s)$ ya da $-u(s)$ açısıyla döndürülmüşüdür. Bu yüzden limit ilmek, sabit bir $\Phi$ matrisiyle $R(x_0, \pm u(s)) \, \Phi$'dir. @thm:lgp-su2-so3 teoreminin 2. maddesi gereğince bu ilmek şuna yükselir:
$$ \bigl( \cos \tfrac{u(s)}{2} \pm \sin \tfrac{u(s)}{2} \, x_0 \bigr) \, q_0 . $$
$s = 0$'dan $s = 1$'e giderken $u/2$ sayısı $k\pi$ kadar artar, bu yüzden çarpan işaretini $k$ kez değiştirir. Bu, $(-1)^k$ verir.

*Sekiz eğrisi.* Küre üzerinde çemberin işareti $-1$, sekiz eğrisinin işareti $+1$'dir. Bu yüzden küre üzerinde bile düzenli homotop değildirler. @exr:hpri-sphere-two-classes bu işaretin yegâne değişmez olduğunu gösterir.
:::

::: check chk:hpri-regular
1. $c(s) = e^{2\pi i s} + \frac{1}{4} e^{6 \pi i s}$ eğrisinin dönme sayısı kaçtır? Önce $c$'nin regüler olduğunu gösterin.
2. @thm:hpri-whitney-graustein teoreminin ispatında $c_0$ çember, $c_1$ de başka bir taban noktasıyla aynı çember olsun. Normal biçimde $c_r$ nedir?
3. @prop:hpri-space-curves önermesinin ispatı düzlemdeki eğriler için nerede başarısız olur?
:::
