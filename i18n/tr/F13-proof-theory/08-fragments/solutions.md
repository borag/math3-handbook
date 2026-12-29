---
title: Çözümler
source: content/F13-proof-theory/08-fragments/solutions.md
source_hash: "a7821a92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:frag-opening

1. Evet. Adımda $y$ aynı kalır, dolayısıyla hipotez aynı $y$ için kullanılır. Bedeli, tümevarım formülünde sınırsız bir $\forall y$ niceleyicisidir. İspat o zaman gereksiz yere daha güçlü bir aksiyom kullanır.
2. 1, 3, 5, 7 ve 9 yerlerinde. Sonuncusu $A(2, 4) = A(1, 9) = 11$'i verir.
3. Bir teoremin niceleyicileri tümevarım formülünün niceleyicileri değildir. $x$'i parametre olarak sabitleyin, $y + x = x + y$'yi $y$ üzerinde tümevarımla ispatlayın ve sonunda iki $\forall$'yi öne koyun.
:::

::: answer chk:frag-principles

1. $\exists y \, (x = y + y)$ biçimi gereği $\Sigma_1$'dedir, dolayısıyla bütün $n \ge 2$ için $\Sigma_n$'de ve $\Pi_n$'dedir. Sınırlı formül bütün sınıflardadır. İkisi denktir, dolayısıyla birincisi $\mathsf{I}\Sigma_0$'da $\Pi_1$'dir de.
2. Adım 1'de formül, $\neg A$ $\Pi_n$'de olmak üzere $\forall y < x \, \neg A(y)$'dir. $\Pi_n$'nin önündeki sınırlı bir $\forall$, $\Pi_n$'de kalır. Adım 4'te $\neg A$ $\Sigma_n$'dedir ve burada niceleyicinin $\exists$'in arkasına geçmesi gerekir.
3. $A(x)$ bir $x \le a$ için yanlışsa $\theta(x, \vec{y})$ olan bir $\vec{y}$ yoktur. O zaman $\theta$ için koleksiyon aksiyomunun hipotezi sağlanmaz ve aksiyom hiçbir şey söylemez.
:::

::: answer chk:frag-isigma-one

1. $1562 = 7 \cdot 223 + 1 = 13 \cdot 120 + 2 = 19 \cdot 82 + 4$. Kalanlar 1, 2 ve 4'tür.
2. $n$'ye kadar olan bütün sayıların $d$'yi böldüğü adım 3'te kullanılır: $d = e \cdot g$'den $m_i$'nin $m_j$ modülüne göre tersini elde ederiz. $d$'nin büyük olması adım 4'te kullanılır: $y$ değeri $m_k$ böleninden küçüktür, dolayısıyla kendi kalanına eşittir.
3. Eski $d$, eski değerler ve eski uzunluk için seçilmişti. Yeni değer kendi yerindeki bölenden büyük olabilir. Demek ki yeni bir $d$, onunla birlikte de yeni bir $c$ gerekir.
:::

::: answer chk:frag-free-cut

1. Yalnızca sonuncusu. İlk ikisi $\Sigma_1$'de ve $\Pi_1$'de, dolayısıyla $\Phi_1$'dedir. Tümel evetleme $\wedge$ ile başlar ve içinde niceleyiciler vardır, dolayısıyla bir $\Sigma_1$ formülüne denk olduğu hâlde biçimi gereği iki sınıfın hiçbirinde değildir.
2. Formülü $\Phi$'nin dışında olan bir kesmenin indirgenmesi, onun parçalarıyla kesmeler yapabilir. Bir parça $\Phi$'deyse onun bütün parçaları da oradadır ve $\Phi$ üzerindeki rank 0'a kadar iner. Bu, sonda da kullanılır: $\Phi$'nin bir formülünün üstündeki bütün formüller $\Phi$'dedir.
3. $y$ yerine 0 ve $\bar{1}$ konmuş öncül, $\Gamma, \neg A(0), A(\bar{1})$ ve $\Gamma, \neg A(\bar{1}), A(\bar{2})$'yi verir. $A(\bar{1})$ üzerinde bir kesme $\Gamma, \neg A(0), A(\bar{2})$'yi verir.
:::

::: answer chk:frag-parsons

1. $5, 10, 20, 40$ ile $h(3, 5) = 40$'tır. Lemma satır 4'ün sekuentinden söz eder: $\neg P(0, 5)$ doğrudur, dolayısıyla tikel evetleme sağlanır ve 40 hakkında hiçbir şey iddia edilmez.
2. $g_j$ bir tanıksa kesme formülü için $B(g)$ formülü yanlış olabilir. O zaman ikinci öncül $\neg B(g)$ ile sağlanır ve $h_j(\dots, g)$ herhangi bir sayı olabilir. Demek ki onu her zaman alamayız.
3. $y$ değişkenli $y \le t \rightarrow B(y, h(y, v))$ için. Niceleyicisi yoktur.
4. Testlerde. $\forall w \, B(y, v, w)$'ye karar veremeyiz, dolayısıyla iki tanık arasında seçim yapamayız ve sondaki tümevarımın bir niceleyicisi olurdu.
:::

::: answer chk:frag-consistency

1. Bir tümevarım aksiyomunun formülü herhangi bir $\Sigma_n$ formülü olabilir. İspat, kodlarıyla, hepsinden birden söz eder. Bunun için, kodlanmış bir $\Sigma_n$ formülünün doğru olduğunu söyleyen ortak bir formüle ihtiyacı vardır.
2. Tümevarım kuralı durumu $\mathrm{Tr}_{\Sigma_n}$ için $\Sigma_n$ tümevarımını kullanır. $d$ üzerindeki tümevarım, $\Pi_{n + 1}$ olan $V(d)$ içindir. Bu, $\mathsf{I}\Sigma_{n + 1}$'i gerektirir.
3. O zaman çok niceleyicili formüller kesme formülü olarak geçer. Hiçbir $\mathrm{Tr}$ doğruluk formülü tek başına hepsini kapsamaz ve $V(d)$ yazılamazdı.
4. Birinci cümle şu demektir: her $n$ için $\mathsf{PA}$'da bir ispat vardır. Bunu dışarıdan görürüz ve ispatlar farklıdır. $\mathsf{PA}$, “bütün $n$'ler için $\mathsf{I}\Sigma_n$ tutarlıdır” tek cümlesini ispatlamaz ve sonuç bunu gerektirirdi.
:::

::: answer chk:frag-functions

1. $\mathsf{I}\Sigma_3$, çünkü $e_1 = \omega^\omega < \omega^{\omega + 1} < e_2$'dir.
2. $t_0 = \omega \cdot 3$, $t_1 = \omega^3$, $t_2 = 2^{\omega^3} = \omega^{\omega^2}$ ve $t_3 = \omega^{\omega^{\omega^2}}$.
3. İki parçasının yüksekliği $\gamma$ olan bir kesmede indirgeme doğal toplamı verir. $\gamma = 1$ ile $2^1 \oplus 2^1 = 4 = 2^2$ olurdu. Bu, $2^2$'den küçük değildir, dolayısıyla ordinaller, $o(h) = 2$ olan $\mathsf{E} h$'den parçasına düşmezdi.
4. O zaman $c = n + 2$'dir, $n + 1$ tane $\mathsf{E}$ sembolü gerekir ve $t_{n + 1}$ yüksekliğini elde ederiz. Sınır $\alpha < e_n$ olur; bu bir üstel fazladır.
:::

::: answer chk:frag-outlook

1. Sonlucu yöntemlerin $\mathsf{PRA}$'nın yöntemleri olduğu. “Sonlucu” kesin olarak tanımlanmamıştır ve bir teorem yalnızca kesin kavramlardan söz edebilir.
2. O, bir koşullu önermeyi ispatlar. $\mathsf{I}\Sigma_1$'in tutarlılığı için $\mathrm{Con}_{\mathsf{PRA}}$ gerekirdi ve $\mathsf{PRA}$ bunu ispatlamaz.
3. Hayır. Tam olması bir $\Pi_2$ cümlesidir. $n = 1$ ile @thm:frag-paris-friedman gereğince o zaman $\mathsf{I}\Sigma_1$ de onu ispatlardı; bu, @ex:frag-ackermann ile çelişir.
:::

::: answer chk:frag-computing

1. $\forall z \, B$ için $s = 2, p = 1$'dir. $\exists y$ ile $s = 2, p = 3$ elde ederiz. Sınırlı $\forall$ ikisini de korur ve $0 < 2 \le 3$ olduğundan $c = 2$'yi gerektirir.
2. Test 64 ikiliye bakar, iddia ise bütün sayılar içindir. $\mathsf{PRA}$'da bir ispat, yarıya bölmenin eşitliklerini ve bir tümevarımı kullanır.
3. Yanlış sekuentler türetilebilirdi. Yan formül olarak $y = 0$'ı, $A(z)$ olarak $z = 0$'ı alın. $y = 0, \neg (y = 0), S(y) = 0$ öncülü bütün $y$'ler için doğrudur. $t = \bar{1}$ ile kural $y = 0, \neg (0 = 0), \bar{1} = 0$'ı verirdi. Bu, $y = 1$ için yanlıştır.
:::

## Alıştırmalar

::: solution exr:frag-six-classes

1. $\Sigma_1$ ve $\Pi_2$. $y \le x$ sınırıyla sınırlı bile olur, ama bu bir kural değil, formülle ilgili bir olgudur.
2. $\Pi_2$ ve $\Sigma_3$.
3. $\Sigma_2$ ve $\Pi_3$, çünkü değilleme sınıfların yerlerini değiştirir.
4. $\Sigma_2$ ve $\Pi_2$. Formül $\forall y \, \neg \theta \vee \exists z \, \eta$'dır ve iki niceleyiciden herhangi birini önce taşıyabiliriz.
5. $\Sigma_1$ için koleksiyonla $\Pi_1$, onsuz $\Sigma_2$.
6. $\Pi_1$ ve $\Sigma_2$. Koleksiyon gerekmez.
:::

::: solution exr:frag-zero-plus
*$0 + x = x$, $x$ üzerinde tümevarım.* $0 + 0 = 0$ birinci eşitliktir. $0 + x = x$ ise $0 + S(x) = S(0 + x) = S(x)$.

*$S(y) + x = S(y + x)$, $y$ parametresiyle $x$ üzerinde tümevarım.* $x = 0$ için iki yan da $S(y)$'dir. Eşitlik $x$ için sağlanıyorsa
$$ S(y) + S(x) = S(S(y) + x) = S(S(y + x)) = S(y + S(x)) . $$
İki tümevarım formülü de eşitliktir.
:::

::: solution exr:frag-power-three
$$ \exists c \, \exists d \, \bigl( \beta(c, d, 0) = 1 \wedge \forall i < x \; \beta(c, d, S(i)) = \beta(c, d, i) + \beta(c, d, i) + \beta(c, d, i) \wedge \beta(c, d, x) = y \bigr) $$
$d = 6$ için bölenler 7, 13 ve 19'dur. $484 = 7 \cdot 69 + 1 = 13 \cdot 37 + 3 = 19 \cdot 25 + 9$'dur, dolayısıyla dizi 1, 3, 9 ile başlar.
:::

::: solution exr:frag-omega-three
$e_0 = \omega$, $e_1 = \omega^\omega$, $e_2 = \omega^{\omega^\omega}$ ve $e_3$ ile karşılaştırır, @thm:frag-classification teoremini kullanırız. $F_{\omega \cdot 3}$, $\omega \le \omega \cdot 3 < \omega^\omega$ olduğundan $\mathsf{I}\Sigma_2$'dedir, $\mathsf{I}\Sigma_1$'de değildir. $F_7$, $\mathsf{I}\Sigma_1$'dedir. $F_{\omega^5 + 7}$, $\mathsf{I}\Sigma_2$'dedir, daha önce değildir. $\omega^{\omega^\omega}$ indisi $e_2$'dir, dolayısıyla $F_{\omega^{\omega^\omega}}$, $\mathsf{I}\Sigma_4$'ü gerektirir.
:::

::: solution exr:frag-least-pi
Formüle $D(x)$ deyin. $\Sigma_1$'dir, çünkü $\exists w$'den sonraki parça sınırlıdır. $D(0)$, $w = 0$ ile sağlanır. $D(x)$'in $w$ ile sağlandığını varsayalım. O zaman her $y < x$ için $\neg A(y)$. $A(x)$ doğru olsaydı $x$, $A$'yı sağlayan en küçük sayı olurdu. Demek ki $A(x)$ yanlıştır ve $\neg \theta(x, z)$ olan bir $z$ vardır. $w$ ile $z$'nin büyük olanı $S(x)$ için iyidir. Tümevarımla $D(S(a))$ sağlanır. Demek ki $\neg A(a)$; bu bir çelişkidir.

$w$ sınırı tümevarım boyunca taşınır. Demek ki koleksiyon elle yapılmıştır.
:::

::: solution exr:frag-two-bounds

1. $\exists u \le b \, \exists y \, \theta$ parçası $\exists y \, \exists u \le b \, \theta$'ya denktir. $\exists y$'den sonraki formül sınırlıdır. $\Sigma_1$ için koleksiyon gereğince bütünü şuna denktir:
$$ \exists w \; \forall x \le a \; \exists y \le w \; \exists u \le b \; \theta(x, u, y) . $$

2. $u \le 2$'yi olabildiğince büyük seçebiliriz. En küçük tanıklar $x = 0$ için $y = 0$, $x = 1$ için $u = 1$ ile $y = 0$, $x = 2$ için $y = 2$ ve $x = 3$ için $y = 7$'dir. Demek ki $w = 7$.
:::

::: solution exr:frag-pigeonhole-map
@lem:frag-coding gereğince bütün $x \le a$'lar için $\theta(x, \beta(c, d, x))$ olan $c, d$ vardır. $\mathrm{Inj}(c, d, m)$, bütün $x \le m$'ler için $\beta(c, d, x) < m$ ve bütün $x < x' \le m$'ler için $\beta(c, d, x) \ne \beta(c, d, x')$ olduğunu söylesin. Bu sınırlıdır. $\forall c \, \forall d \; \neg \mathrm{Inj}(c, d, m)$'yi $m$ üzerinde tümevarımla ispatlarız. Bu bir $\Pi_1$ formülüdür ve $\mathsf{I}\Sigma_1$, @thm:frag-induction-least gereğince $\Pi_1$ tümevarımını ispatlar.

$m = 0$ için 0 yerindeki değer 0'dan küçük olurdu. Şimdi $\mathrm{Inj}(c, d, S(m))$'nin sağlandığını varsayalım. $v \le m$, son yer olan $S(m)$'deki değer olsun. $x \le m$ yerlerindeki değerleri değiştirin: $m$ olmayan her değeri koruyun, $m$ değerinin yerine $v$ koyun. $v = m$ ise $m$ değeri $x \le m$ yerlerinde geçmez ve hiçbir şey değişmez. $v < m$ ise $v$ değeri yalnızca son yerde kullanılmıştı, dolayısıyla yeni değerler yine farklıdır. İki durumda da $m$'den küçüktürler. @lem:frag-coding gereğince yeni dizinin bir $c', d'$ kodu vardır. Demek ki $\mathrm{Inj}(c', d', m)$ sağlanır; bu, hipotezle çelişir.

$m = a$ için $c, d$'nin birebir olmadığı çıkar. Demek ki iki sayının değeri aynıdır.
:::

::: solution exr:frag-power-total

1. $\exists y \, P(x, y)$ formülü, öndeki üç niceleyici birleştirildikten sonra $\Sigma_1$'dir. $x = 0$ için bir tek 1 elemanı olan diziyi kodlayın. $c, d$, değeri $y$ olmak üzere $x$ için kodlar olsun. @lem:frag-coding lemmasını, $i \le S(x)$ için şu $\Sigma_1$ formülüne uygularız:
$$ \bigl( i \le x \wedge z = \beta(c, d, i) \bigr) \vee \bigl( i = S(x) \wedge z = y + y \bigr) $$
Lemma, dizisinin $x$'e kadar elemanları aynı, sonraki elemanı $y + y$ olan $c', d'$'yi verir. Demek ki $P(S(x), y + y)$.

2. Evet. $T$ ilkel özyinelemelidir, dolayısıyla bu @cor:frag-primitive-recursive sonucudur. Doğrudan: madde 1 gereğince $2^z$ fonksiyonu $\mathsf{I}\Sigma_1$'de tanımlıdır ve @lem:frag-recursion, $h(i, z) = 2^z$ ile uygulanabilir. Tümevarım, bir $\Sigma_1$ formülü olan “$T(0), \dots, T(x)$ dizisinin bir kodu vardır” içindir. Kule $2^x$'ten çok daha hızlı büyür, ama daha çok niceleyici gerektirmez.
:::

::: solution exr:frag-power-parity
$R(y)$, $y$'nin 3'e bölümünden kalanın 1 olduğunu söylesin. Bu sınırlıdır. $\mathsf{I}\Sigma_1$, $P(x, y)$ olan tam olarak bir $y$ bulunduğunu ispatlar. Demek ki
$$ \exists y \, \bigl( P(x, y) \wedge R(y) \bigr) \; \leftrightarrow \; \forall y \, \bigl( P(x, y) \rightarrow R(y) \bigr) . $$
Sol yan $\Sigma_1$, sağ yan $\Pi_1$'dir. Demek ki $E$, $\mathsf{I}\Sigma_1$'de $\Delta_1$'dir.

$R'(y)$, kalanın 2 olduğunu söylesin ve $E'(x)$, $\exists y \, ( P(x, y) \wedge R'(y) )$ olsun. “$x$ çift sayıdır ve $E(x)$ ya da $x$ tek sayıdır ve $E'(x)$” formülü için $x$ üzerinde tümevarım kullanın. Bu formül $\Sigma_1$'dir. $2^0 = 1$ olduğundan $E(0)$ sağlanır. $y$'nin kalanı 1 ise $y + y$'nin kalanı 2'dir. $y$'nin kalanı 2 ise $y + y$'nin kalanı 4'ün kalanıdır, yani 1'dir. Adım budur. $y$ biricik olduğundan $E(x)$ ve $E'(x)$ birlikte sağlanmaz. Demek ki $E(x)$ yalnızca çift $x$ için sağlanır.
:::

::: solution exr:frag-one-cut
2'ye bölmenin bölümü için $\lfloor x / 2 \rfloor$ yazın. Birinci sekuent için $g_v(x) = g_u(x) = \lfloor x / 2 \rfloor$ alın: $x$ çift sayıysa $g_v$, $x$ tek sayıysa $g_u$ bir tanıktır. İkinci sekuent için $h_w(x, v) = v \cdot S(x)$ alın, çünkü $v + v = x$, $v \cdot S(x) + v \cdot S(x) = x \cdot S(x)$'i gerektirir.

Sonuç $\exists u \, ( S(u + u) = x ), \exists w \, ( w + w = x \cdot S(x) )$'tir. $u$'lu formül yalnızca birinci öncülde geçer, dolayısıyla $f_u(x) = \lfloor x / 2 \rfloor$'dir. $w$'li formül yalnızca ikinci öncülde geçer, dolayısıyla $f_w(x) = \lfloor x / 2 \rfloor \cdot S(x)$'tir.

$x = 6$ için tanık olmayan $f_u = 3$'ü ve $21 + 21 = 42 = 6 \cdot 7$ olduğundan bir tanık olan $f_w = 21$'i elde ederiz. $x = 5$ için $S(2 + 2) = 5$ olduğundan bir tanık olan $f_u = 2$'yi ve $24 \ne 30$ olduğundan tanık olmayan $f_w = 12$'yi elde ederiz. Her $x$ için en az biri iyidir.
:::

::: solution exr:frag-own-consistency
İkinci eksiklik teoremini @thm:hilp-second biçimiyle kullanın. Üç şeye ihtiyacımız vardır. $\mathsf{I}\Sigma_1$'in aksiyomlarının ilkel özyinelemeli bir listesi vardır, çünkü bir cümlenin bir $\Sigma_1$ formülü için bir tümevarım aksiyomu olup olmadığına karar verilebilir. @thm:frag-pra-in-isigma gereğince $\mathsf{PRA}$'yı içerir. Ayrıca tutarlıdır, çünkü bütün aksiyomları $\mathbb{N}$'de doğrudur.

$n = 1$ ile @thm:frag-consistency ispatında serbest kesmeler $\mathsf{I}\Sigma_1$'de kaldırılabilir ve doğruluk formülü oradadır. $d$ üzerindeki tümevarım bozulur. $V(d)$ bir $\Pi_2$ formülüdür ve $\mathsf{I}\Sigma_1$'de yalnızca $\Sigma_1$ ve $\Pi_1$ için tümevarım vardır.
:::

::: solution exr:frag-pa-no-fragment
$n \ge 1$ olsun. @thm:frag-consistency gereğince $\mathsf{I}\Sigma_{n + 1}$, dolayısıyla $\mathsf{PA}$ da $\mathrm{Con}_{\mathsf{I}\Sigma_n}$'yi ispatlar, $\mathsf{I}\Sigma_n$ ise ispatlamaz. $n = 0$ için $n = 1$'deki cümleyi alın, çünkü $\mathsf{I}\Sigma_0$, $\mathsf{I}\Sigma_1$'den daha azını ispatlar. Cümle $\Pi_1$'dir. Sınırlı bir formülün önündeki bir $\forall \vec{y}$ değişken listesinin yerine $\forall x \, \forall \vec{y} \le x$ konabilir. Demek ki cümle $\forall x \, \theta(x)$ biçiminde olabilir.
:::

::: solution exr:frag-boolean-least
@prop:frag-signs gereğince ilkel özyinelemeli fonksiyonlar için semboller kullanabiliriz. $\operatorname{bit}(s, x)$, $s$'nin $2^x$ basamağındaki rakamı olsun.

1. $Q(s)$, $\forall x \le a \, ( \operatorname{bit}(s, x) = 1 \rightarrow A(x) )$ olsun. @lem:frag-bounded ve @thm:frag-collection teoreminin 1. maddesi gereğince $\mathsf{I}\Sigma_n$'de $\Sigma_n$'dir. $Q(0)$ sağlanır. $Q(s)$ olan en büyük $s < 2^{a + 1}$'i ararız. @thm:frag-induction-least gereğince, $z \ge 1$ ve $Q(2^{a + 1} - z)$ olan bir en küçük $z \le 2^{a + 1}$ vardır. O zaman en büyük olan $s = 2^{a + 1} - z$'dir. Bir $x \le a$ $A(x)$'i sağlıyor ve $x$'teki rakam 0 ise $s + 2^x$ daha büyüktür, $2^{a + 1}$'in altındadır ve $Q$ onun için sağlanır. Bu bir çelişkidir. Demek ki $s$ iddia edildiği gibidir.
2. $B(a)$'yı varsayalım. $A_1, \dots, A_k$ ve $a$ için $s_1, \dots, s_k$ sayılarını alın. $x \le a$ için $B$'de $A_i(x)$ yerine $\operatorname{bit}(s_i, x) = 1$ koyun. Elde edilen $B^*(x)$'te niceleyici yoktur ve bütün $x \le a$'lar için $B(x)$'e denktir. $B^*(a)$ sağlanır. Demek ki niceleyicisiz bir formül için tümevarımla, $B^*(x)$ olan bir en küçük $x$ vardır. En çok $a$'dır ve $B(x)$ olan en küçük sayıdır.
:::

::: solution exr:frag-finite-extension
$n \ge 1$, $\sigma$ $\Sigma_n$'de olacak biçimde olsun. $\mathsf{I}\Sigma_{n + 1} + \sigma$'da akıl yürütürüz. $\mathsf{I}\Sigma_n + \sigma$'nın $0 = 1$'i ispatladığını varsayalım. O zaman $\mathsf{I}\Sigma_n$, $\Pi_n$'de olan $\neg \sigma$'yı ispatlar. @thm:frag-free-cut teoreminin 1. maddesi gereğince $\neg \sigma$'nın, $\Phi_n$ için serbest kesmesi olmayan bir türetimi vardır. Bütün formülleri $\Phi_n$'dedir, çünkü her biri $\neg \sigma$'nın, bir kesme formülünün ya da bir aksiyomun veya bir tümevarımın esas formülünün bir parçasıdır. @thm:frag-consistency ispatının 2. adımı gereğince bu $d$ türetimi için $V(d)$ sağlanır. Demek ki $\mathrm{Tr}(\neg \sigma)$ ve @lem:frag-truth lemmasının 5. maddesi gereğince $\neg \sigma$ sağlanır. Bu, $\sigma$ aksiyomuyla çelişir. Demek ki $\mathsf{I}\Sigma_n + \sigma$ tutarlıdır.

Şimdi sonlu bir $F$ aksiyom listesinin $\mathsf{PA} + \sigma$ ile aynı teoremleri verdiğini varsayalım. $F$'deki cümlelerin ispatları sonlu sayıda tümevarım aksiyomu kullanır. Demek ki $\sigma$ $\Sigma_n$'de olacak ve $\mathsf{I}\Sigma_n + \sigma$ $F$'nin tamamını ispatlayacak biçimde bir $n \ge 1$ vardır. O zaman $\mathsf{PA} + \sigma$'nın bütün teoremlerini ve, birinci parça gereğince, bunların arasında kendi tutarlılığını ispatlar. @thm:hilp-second gereğince tutarsız olurdu. Ama aksiyomları $\mathbb{N}$'de doğrudur.
:::

::: solution exr:frag-pi-one-gap
$n = 1$ ile @thm:frag-consistency gereğince $\mathrm{Con}_{\mathsf{I}\Sigma_1}$. $\mathsf{B}\Sigma_2$ onu ispatlamaz: cümle aynı zamanda $\Pi_3$'tür, dolayısıyla @thm:frag-paris-friedman gereğince $\mathsf{I}\Sigma_1$ onu ispatlardı.

Ackermann fonksiyonunun tam olması da bir fark gösterir, ama bu bir $\Pi_2$ cümlesidir. Her $\forall x \, \theta(x)$ $\Pi_1$ cümlesi yalnızca bir testin her zaman geçildiğini söyler ve içinde büyüyebilecek bir fonksiyon yoktur. Demek ki büyüme, teorileri $\Pi_2$ cümleleri için ayırır, tutarlılık ise onları $\Pi_1$ cümleleri için bile ayırır.
:::

::: solution exr:frag-pra-no-induction

1. $g$ iki argümanlı bir sembolse $g(f_1(a), f_2(a))$, $f(x) = g(f_1(x), f_2(x))$ fonksiyonu için $f(a)$'dır. Aynısı başka argüman sayıları için de geçerlidir ve sabitler, sabit fonksiyonların değerleridir. $\mathsf{PRA}$'nın tanımlayıcı eşitlikleri, $N$'de bütün elemanlar için doğru olan niceleyicisiz formüllerdir, dolayısıyla $M$'de doğrudurlar. $A(y, \vec{z})$ niceleyicisiz bir formül olsun ve $M$'deki bir $\vec{z}$ ve $b$ için $A(0, \vec{z})$'nin sağlandığını, $A(b, \vec{z})$'nin sağlanmadığını varsayalım. $A(y, \vec{z})$ sağlanıp $A(S(y), \vec{z})$ sağlanmayacak biçimdeki en küçük $y < b$'yi veren ilkel özyinelemeli bir $m(b, \vec{z})$ fonksiyonu vardır. Bu, $\mathbb{N}$'de, dolayısıyla $N$'de doğrudur. $m(b, \vec{z})$ sayısı $M$'dedir ve tümevarımın adımı orada bozulur. Demek ki $A$ için tümevarım $M$'de sağlanır.
2. Bir hesaplama kendi değerini içerir ve bir kod, içindeki sayılardan küçük değildir. Sabit bir $e$ için $f_e$ fonksiyonu, başlangıç fonksiyonlarından sonlu sayıda bileşke ve özyinelemeyle kurulur. Hesaplamasının bir kodu aynı adımlar boyunca kurulur, dolayısıyla $x$'in ilkel özyinelemeli bir fonksiyonudur.
3. $k$ bir sayı terimi olsun. $t_0(a), \dots, t_k(a)$ sayılarının en büyüğü $M$'dedir ve $w$ için iyidir. Şimdi $C(a)$'nın $M$'deki bir $w$ ile sağlandığını varsayalım. O zaman bir $g$ sembolü için $w = g(a)$'dır. $g(x) + 1$ fonksiyonu ilkel özyinelemelidir, dolayısıyla bir $e$ sayısı için $f_e$'dir ve $e \le a$'dır. Demek ki $T(e, a, w)$ sağlanır ve madde 2 gereğince $g(a) + 1 = f_e(a) \le w = g(a)$ elde ederiz; bu bir çelişkidir.
4. $\mathsf{PRA}$'nın dilinde $\forall e \le k \, T(e, a, w)$ parçası bir eşitliktir, dolayısıyla $C(k)$, $a$ parametresiyle, $\Sigma_1$'dir. $C(0)$ sağlanır. Madde 3'teki akıl yürütme, bütün sayı terimlerinin üstündeki her $k$ için işler. Demek ki $M$'de $C(k)$ yalnızca $k$ sayı terimleri için sağlanır ve bunların hepsi için sağlanır; o zaman $C(k)$, $C(S(k))$'yi gerektirir. Ama $C(a)$ sağlanmaz. Demek ki $C$ için tümevarım $M$'de sağlanmaz ve $\mathsf{PRA}$ onu ispatlamaz. Parsons teoremi $\Pi_2$ cümlelerinden söz eder. $C$ için tümevarım aksiyomunda, parametresi için $\forall$ ile, daha çok niceleyici değişimi vardır.
:::

::: solution exr:frag-third-program
$x = 0$ için bölüm $w = 0$'dır. $v$, $y$ için bölüm olsun. $S(y) < 3 \cdot S(v)$ ise $v$, $S(y)$ için de bölümdür. Değilse $S(y) = 3 v + 3$'tür ve bölüm $S(v)$'dir. Demek ki birinci durumda $g(y, v) = v$, ikincisinde $g(y, v) = S(v)$'dir. Fonksiyon $h(0) = 0$ ve $h(S(y)) = g(y, h(y))$'dir.

Türetim, `examples/F13/fragments/proofs.go` içindeki `Third` fonksiyonudur. İki yaprak, her biri bir $\exists$ kuralıyla, iki durumdur ve kesme $S(y) < 3 \cdot S(v)$ formülü üzerindedir. Bu kesmede program birinci tanığın iyi olup olmadığını test eder, değilse öbürünü alır. $x = 0, \dots, 7$ için tanıklar 0, 0, 0, 1, 1, 1, 2, 2'dir ve $x = 100$ için 33 elde ederiz. Paketin testi bütün $x < 200$'leri $\lfloor x / 3 \rfloor$ ile karşılaştırır.
:::

::: solution exr:frag-lean-least
İspat, @thm:frag-induction-least ispatının 1. adımıdır. Bir en küçük sayı bulunmadığını varsayalım. O zaman “$x$'in altındaki hiçbir $y$, $A$'yı sağlamaz” yüklemi tümevarımla ispatlanır.

```lean
import Mathlib.Data.Nat.Basic
import Mathlib.Data.Set.Basic

theorem least_of_induction (Γ : Set (ℕ → Prop))
    (neg : ∀ P ∈ Γ, (fun x => ¬ P x) ∈ Γ)
    (below : ∀ P ∈ Γ, (fun x => ∀ y < x, P y) ∈ Γ)
    (ind : ∀ P ∈ Γ, P 0 → (∀ x, P x → P (x + 1)) → ∀ x, P x)
    {A : ℕ → Prop} (hA : A ∈ Γ) (h : ∃ x, A x) :
    ∃ x, A x ∧ ∀ y < x, ¬ A y := by
  by_contra no
  obtain ⟨a, ha⟩ := h
  have all := ind _ (below _ (neg A hA))
    (fun y hy => absurd hy (Nat.not_lt_zero y))
    (fun x hx y hy => by
      rcases Nat.lt_succ_iff_lt_or_eq.mp hy with hlt | rfl
      · exact hx y hlt
      · exact fun hy => no ⟨y, hy, hx⟩)
  exact all (a + 1) a (Nat.lt_succ_self a) ha
```

$\Sigma_1$ için değilleme altında kapalı olma koşulu sağlanmaz: bir $\Sigma_1$ formülünün değillemesi $\Pi_1$'dir. İspattaki yüklem o zaman $\Pi_1$'dir ve $\Pi_1$ tümevarımı gerekir. @thm:frag-induction-least onu, iddianın sağlanmadığı yerden aşağı inerek, $\Sigma_1$ tümevarımından ispatlar.
:::
