---
title: Değişken dönüşümleri ve j-değişmezi
source: content/T4-elliptic-curves/02-group-law/05-glaw-j-invariant.md
source_hash: "f9e5d9aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğrinin birçok Weierstrass denklemi vardır: $y^2 + xy = x^3 - 1$ denklemi $y^2 = x^3 - 27x - 46602$ denklemine dönüşür (@exr:glaw-xy-weierstrass). Bu kısım, denklemin biçimini koruyan değişken dönüşümlerini ve bu dönüşümlerin koruduğu bir niceliği bulur.

## İzin verilebilir dönüşümler

Böyle bir dönüşüm $O$ noktasını ve bu noktadan geçen doğruları korumalıdır. O zaman $x$ ile $y$'nin ağırlıkları, sıfırdan farklı bir $u \in K$ için $u^2$ ve $u^3$ çarpanlarını belirler.

::: definition def:glaw-change (İzin verilebilir değişken dönüşümü)
$K$ üzerinde bir **izin verilebilir değişken dönüşümü** (admissible change of variables) şu biçimde bir değişken değiştirmedir:
$$ x = u^2x' + r , \qquad y = u^3y' + su^2x' + t , $$ {#eq:glaw-change}
burada $u, r, s, t \in K$ ve $u \neq 0$. Bu dönüşüm $[u, r, s, t]$ ile gösterilir.
:::

@eq:glaw-change eşitliğini @eq:glaw-weierstrass denkleminde yerine koyun ve $u^6$'ya bölün. Sonuç, şu katsayılara sahip bir Weierstrass denklemidir:
$$
\begin{aligned} u a_1' &= a_1 + 2s , \\ u^2 a_2' &= a_2 - sa_1 + 3r - s^2 , \\ u^3 a_3' &= a_3 + ra_1 + 2t , \\ u^4 a_4' &= a_4 - sa_3 + 2ra_2 - (t + rs)a_1 + 3r^2 - 2st , \\ u^6 a_6' &= a_6 + ra_4 + r^2a_2 + r^3 - ta_3 - t^2 - rta_1 . \end{aligned}
$$ {#eq:glaw-change-a}
$K$ üzerindeki izin verilebilir dönüşümler bileşke altında bir grup oluşturur.

İzin verilebilir bir dönüşüm doğruları doğrulara götürür ve $O$'yu sabit tutar, bu yüzden bir $E(K) \to E'(K)$ grup izomorfizması verir. $K$ üzerinde izin verilebilir bir dönüşümle birbirine bağlanan iki Weierstrass denklemine *$K$ üzerinde izomorf* denir.

::: example ex:glaw-change-37a (Kondüktörü 37 olan eğri üzerinde bir kaydırma)
$y^2 + y = x^3 - x$ denkleminde $[1, 0, 0, -\tfrac12]$ dönüşümü $a_3' = 0$ ve $a_6' = \tfrac14$ verir. Böylece eğri $y'^2 = x^3 - x + \tfrac14$ olur ve $(0, 0)$ noktası $(0, \tfrac12)$ olur.
:::

## Diskriminant ölçeklenir

::: proposition prop:glaw-delta-scale (Değişmezler nasıl değişir)
$[u, r, s, t]$ izin verilebilir dönüşümü altında şunlar sağlanır:
$$ u^4c_4' = c_4 , \qquad u^6c_6' = c_6 , \qquad u^{12}\Delta' = \Delta . $$
Özellikle ancak ve ancak $\Delta \neq 0$ ise $\Delta' \neq 0$ olur.
:::

::: proof
Her izin verilebilir dönüşüm, bir $[u, 0, 0, 0]$ ölçeklemesinin, bir $[1, r, 0, 0]$ kaydırmasının ve bir $[1, 0, s, t]$ kaymasının bileşkesidir.

Ölçeklemede $a_i' = u^{-i}a_i$ olur ve $c_4$, $c_6$, $\Delta$ niceliklerinin ağırlıkları 4, 6 ve 12'dir.

Kayma $\eta = 2y + a_1x + a_3$ ifadesini korur, dolayısıyla $b_i$'leri korur. Kaydırmada $r$ içeren terimler $c_4$ ve $c_6$'da sadeleşir, sonra $\Delta$ @eq:glaw-identities ile sabit kalır. Bunlar tam sayı katsayılı özdeşliklerdir, bu yüzden her karakteristikte geçerlidir (@exr:glaw-delta-scale).
:::

Karakteristiği 2 ya da 3 olmayan bir cisimde, iki kısa biçim arasındaki izin verilebilir bir dönüşümde @eq:glaw-change-a gereğince $s = 0$, $t = 0$ ve $r = 0$ olur. Yani bu dönüşüm bir ölçeklemedir ve şunlar sağlanır:
$$ a' = u^{-4}a , \qquad b' = u^{-6}b . $$ {#eq:glaw-short-scaling}

## j-değişmezi

Aynı ağırlıktaki iki niceliğin oranı ölçeklemede değişmez ve $c_4^3$ ile $\Delta$'nın ikisinin de ağırlığı 12'dir.

::: definition def:glaw-j-invariant (j-değişmezi)
$E$, $\Delta \neq 0$ olan bir Weierstrass denklemi olsun. **Weierstrass denkleminin j-değişmezi** (j-invariant of the Weierstrass equation) şu niceliktir:
$$ j = \frac{c_4^3}{\Delta} . $$ {#eq:glaw-j}
:::

@prop:glaw-delta-scale gereğince $j' = (u^{-4}c_4)^3/(u^{-12}\Delta) = j$. Yani izomorf eğrilerin j-değişmezi aynıdır. Kısa biçim için şu bulunur:
$$ j = \frac{(-48a)^3}{-16(4a^3 + 27b^2)} = 1728 \, \frac{4a^3}{4a^3 + 27b^2} . $$ {#eq:glaw-j-short}

Bu, N5'in j-değişmezidir. @sec:glaw-formulas kısmındaki gibi $a = -g_2/4$ ve $b = -g_3/4$ alınırsa @eq:glaw-j-short eşitliği $1728 g_2^3/(g_2^3 - 27g_3^2)$ olur. Bu, @def:ell-j-invariant tanımındaki $j(\Lambda)$ değeridir.

Sürekli kullandığımız eğrilerin $j$ değerleri $0$, $1728$ ve $110592/37$'dir (@fig:glaw-j-line). $y^2 + xy = x^3 - 1$ eğrisinin $j$ değeri ise $-1/431$'dir.

::: figure fig:glaw-j-line {fig=t4-glaw-j-line width=0.95}
j-doğrusu. $\mathbb{C}$ üzerindeki her eliptik eğri tek bir $j$ noktası verir ve izomorf eğriler aynı noktayı verir. 0 ve 1728 değerleri işaretlidir: 0'da $y^2 = x^3 + 1$ ile $y^2 = x^3 - 2$ eğrileri, 1728'de $y^2 = x^3 - x$ eğrisi, $110592/37$'de kondüktörü 37 olan eğri.
:::

::: theorem thm:glaw-j-classifies (j-değişmezi, cebirsel kapalı cisim üzerindeki eğrileri sınıflandırır)
$K$, karakteristiği 2 ya da 3 olmayan bir cisim olsun. $K$ üzerinde izomorf olan iki eliptik eğrinin j-değişmezi aynıdır. $K$ cebirsel kapalı ise, $K$ üzerinde j-değişmezi aynı olan iki eliptik eğri $K$ üzerinde izomorftur. Ayrıca her $j_0 \in K$, $K$ üzerinde bir eliptik eğrinin j-değişmezidir.
:::

::: proof
İlk iddia @prop:glaw-delta-scale önermesidir. İkincisi için, @alg:glaw-short-form ile iki eğriyi $y^2 = x^3 + ax + b$ ve $y^2 = x^3 + a'x + b'$ kısa biçimlerine getirin. @eq:glaw-j-short gereğince eşit j-değişmezleri $a^3b'^2 = a'^3b^2$ verir.

$a = 0$ ise $a' = 0$ olur ve @eq:glaw-short-scaling gereğince $u^6 = b/b'$ ile yapılan ölçekleme işe yarar. $j = 1728$ olan $b = 0$ durumunda aynı akıl yürütme $u^4 = a/a'$ ile yapılır. $ab \neq 0$ ise $a'b' \neq 0$ olur ve @exr:glaw-j-classifies ile $u^4 = a/a'$ ve $u^6 = b/b'$ koşullarını sağlayan bir $u$ bulunur.

Verilen bir $j_0$ için: $y^2 = x^3 + 1$ eğrisinin $j$ değeri $0$, $y^2 = x^3 - x$ eğrisinin $j$ değeri $1728$'dir. $j_0 \neq 0, 1728$ için
$$ y^2 + xy = x^3 - \frac{36}{j_0 - 1728}x - \frac{1}{j_0 - 1728} $$
eğrisinin $j$ değeri, $c_4$ ve $\Delta$ hesabının gösterdiği gibi $j_0$'dır.
:::

$\mathbb{Q}$ üzerinde eşit j-değişmezleri yetmez. $E$'nin bir *burgusu* (twist), $K$'nin bir cebirsel kapanışı üzerinde $E$'ye izomorf olan ama $K$ üzerinde izomorf olmayabilen, $K$ üzerinde tanımlı bir eğridir.

::: example ex:glaw-twists-j-zero (j = 0 olan iki eğri)
$E_1 : y^2 = x^3 + 1$ ve $E_2 : y^2 = x^3 - 2$ eğrilerinin ikisinin de $j$ değeri $0$'dır. $\bar{\mathbb{Q}}$ üzerinde $u^6 = -\tfrac12$ ile yapılan ölçekleme, $b = 1$ ve $b' = -2$ için @eq:glaw-short-scaling gereğince $E_1$'i $E_2$'ye götürür. $\mathbb{Q}$ üzerinde hiçbir izin verilebilir dönüşüm bunu yapmaz: böyle bir dönüşüm bir ölçekleme olurdu ve $u^6 \geq 0$ olduğundan $u^6 = -\tfrac12$ denkleminin rasyonel çözümü yoktur. Gruplar da farklıdır: $E_1(\mathbb{Q})$ sonludur, $E_2$ üzerinde $(3, 5)$ ise sonsuz mertebelidir.
:::

$y^2 = x^3 + k$ eğrilerinin hepsinin $j$ değeri $0$'dır ve ikisi $\mathbb{Q}$ üzerinde ancak ve ancak $k$ değerlerinin oranı bir altıncı kuvvet ise izomorftur. Bölüm 11'deki $y^2 = x^3 - n^2x$ kongrüent sayı eğrilerinin hepsinin $j$ değeri $1728$'dir.

## Uzun biçimden kısa biçime

2 ve 3 tersinir olduğunda @sec:glaw-weierstrass kısmındaki yerine koymalar tek bir izin verilebilir dönüşüm oluşturur. $u = 1$ ile $a_4' = -c_4/48$ ve $a_6' = -c_6/864$ olmak üzere $y^2 = x^3 + a_4'x + a_6'$ elde edilir, $u = 1/6$ ise @eq:glaw-short-from-long denklemini verir.

::: algorithm alg:glaw-short-form (Bir Weierstrass denkleminin kısa biçimi)
Girdi: $2, 3 \neq 0$ olan bir $K$ cisminde $a_1, a_2, a_3, a_4, a_6$ katsayıları.
1. $s \gets -a_1/2$; $r \gets -b_2/12$; $t \gets -(a_3 + ra_1)/2$
2. @eq:glaw-change-a ile $[1, r, s, t]$ dönüşümünü uygulayın
3. $y^2 = x^3 + a_4'x + a_6'$ eğrisini ve $[1, r, s, t]$ dönüşümünü döndürün
:::

`examples/T4/ellcurve/invariants.go` içindeki `ShortForm` yöntemi yeni eğriyi ve dönüşümü döndürür. Testleri, genel bir dönüşümün $\Delta$'yı $u^{-12}$ ile çarptığını ve $j$'yi koruduğunu kontrol eder.

::: check chk:glaw-j-invariant
1. $y^2 = x^3 + 17$ eğrisinin j-değişmezi nedir?
2. $y^2 = x^3 + 1$ eğrisini $y^2 = x^3 + 64$ eğrisine götüren izin verilebilir bir dönüşüm bulun.
3. $u^6 = -\tfrac12$ denkleminin neden $\mathbb{C}$'de çözümü var ama $\mathbb{R}$'de yok?
:::
