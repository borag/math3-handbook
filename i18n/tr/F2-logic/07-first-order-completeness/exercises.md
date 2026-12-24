---
title: Alıştırmalar
source: content/F2-logic/07-first-order-completeness/exercises.md
source_hash: "ce3c83e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:henk-closed-terms {level=1}
Her dilde derinliği en çok $2$ olan kapalı terimlerin sayısını bulun ve derinliği en çok $1$ olanları listeleyin.

1. Bir $c$ sabit sembolünden ve tekli bir $f$ fonksiyon sembolünden oluşan $\{c, f\}$.
2. İki sabit sembolünden ve ikili bir $g$ fonksiyon sembolünden oluşan $\{a, b, g\}$.
3. Tekli bir fonksiyon sembolünden ve tekli bir bağıntı sembolünden oluşan $\{f, P\}$. $\exists x \, P(x)$ cümlesinin $\mathcal{L}_1$ aşamasındaki tanığı nedir ve $\mathcal{L}_1$ hangi kapalı terimlere sahiptir?
:::

::: exercise exr:henk-two-constants {level=1}
$\mathcal{L}' = \{a, b, f\}$ olsun. Burada $a$ ve $b$ sabit sembolleri, $f$ tekli bir fonksiyon sembolüdür. $T = \{f(a) = b\}$ olsun. $\sim_T$ bağıntısının sınıflarını ve $f^{\mathfrak{A}_T}$ fonksiyonunu tarif edin. $\mathfrak{A}_T$, $T$'nin bir modeli midir? $T$'nin bir modelini ve sağlamlığı kullanarak $T \nvdash a = b$ olduğunu gösterin.
:::

::: exercise exr:henk-two-derivations {level=1}
Bölüm 3'teki kurallarla $\neg (\alpha \to \beta) \vdash \alpha$ ve $\neg (\alpha \to \beta), \beta \vdash \bot$ türetimlerini yazın. Bunlardan hangisi RAA kullanır?
:::

::: exercise exr:henk-not-model {level=1}
$\{c, P\}$ dilinde $T = \{\exists x \, P(x), \neg P(c)\}$ teorisinin terim modelini bulun. Bunun $T$'nin bir modeli olmadığını gösterin. @sec:henk-statement kısmındaki planın hangi adımı atlanmıştır?
:::

::: exercise exr:henk-witness-tree {level=2}
@lem:henk-one-witness lemmasının ispatındaki $\chi \vdash \bot$ türetimini, $\varphi = P(x)$ ve $\chi = \forall y \, \neg (\exists x \, P(x) \to P(y))$ için bir ağaç olarak yazın. ${\exists}\mathrm{E}$ adımını işaretleyin ve koşulunu kontrol edin.
:::

::: exercise exr:henk-numerals {level=2}
$\mathcal{L}' = \{0, S\}$ olsun. Burada $0$ bir sabit sembolü, $S$ tekli bir fonksiyon sembolüdür. Boş teorinin terim modelinin $(\mathbb{N}, 0, n \mapsto n + 1)$ ile izomorf olduğunu gösterin. Sonra $\mathbb{N}$'de doğru olan ve $\{S(S(0)) = 0\}$ teorisinin terim modelinde yanlış olan bir $\mathcal{L}'$ cümlesi bulun.
:::

::: exercise exr:henk-witness-semantic {level=2}
$\mathfrak{B}$, $\mathcal{L}$ dilinde bir $T$ teorisinin modeli olsun. $\mathfrak{B}$'nin, $T \cup W$'nin modeli olan bir $\mathfrak{B}^{+}$ $\mathcal{L}^{+}$ yapısına genişletilebileceğini gösterin. Tanıkların yorumlarını aşama aşama tanımlayın. İspat nerede seçim yapar? Bu argüman, henüz bir modelini bilmediğimiz bir teori için @thm:henk-witness-conservative teoremini neden ispatlamaz?
:::

::: exercise exr:henk-no-witness {level=2}
$\{c, P\}$ dilinde $\mathfrak{B}$'nin evreni $\{0, 1\}$ olsun, $c^{\mathfrak{B}} = 0$ ve $P^{\mathfrak{B}} = \{1\}$ olsun. $T^{*}$, $\mathfrak{B}$'de doğru olan cümlelerin kümesi olsun. $T^{*}$'ın maksimal tutarlı bir teori olduğunu, $\exists x \, P(x) \in T^{*}$ olduğunu ve her kapalı $t$ terimi için $P(t) \notin T^{*}$ olduğunu gösterin. Yani $T^{*}$ bir Henkin teorisi değildir.
:::

::: exercise exr:henk-equational {level=2}
$E$, en az bir sabit sembolü olan ve bağıntı sembolü içermeyen bir dilde kapalı denklemlerden oluşan bir küme olsun. $\mathfrak{A}_E$ terim modelinin $E$'nin bir modeli olduğunu gösterin. Tamlık teoremini kullanmadan, kapalı $t$ ve $u$ terimleri için $E \models t = u$ olmasının $E \vdash t = u$ olmasını gerektirdiği sonucuna varın. Kapalı bir denklem yerine $\forall x \, (f(x) = x)$ cümlesi alınınca bu argüman neden bozulur?
:::

::: exercise exr:henk-compute {level=2 compute=true}
examples/F2/termmodel içindeki `Closure` ile $E = \{f^3(c) = c, f^5(c) = c\}$ için sınıfları derinlik $5$'te, ikili bir $g$ ile $E = \{g(a, b) = a, g(a, a) = b\}$ için sınıfları $1$ ve $3$ derinliklerinde hesaplayın. İlk çağrı derinlik $3$'te neden hata verir? Sonra $E$'yi ve iki kapalı $t$ ile $u$ terimini alan, $d$'yi bu terimlerin en büyük derinliği olarak seçen ve @prop:henk-closure-correct ile $E \vdash t = u$ olup olmadığına karar veren bir fonksiyon yazın. Olumsuz bir cevap için fonksiyon `Structure` ile kurulan yapıyı döndürsün; examples/F2/fol içindeki `Value` ile bu yapının, $t = u$'nun yanlış olduğu bir $E$ modeli olduğunu kontrol edin.
:::

::: exercise exr:henk-truth-lemma-fails {level=3}
$T^{*}$, @exr:henk-no-witness alıştırmasındaki teori olsun. $\mathfrak{A}_{T^{*}}$ terim modelini tarif edin ve @thm:henk-truth-lemma teoreminin ispatında bu model için bozulan durumu bulun. $\sigma \in T^{*}$ ve $\mathfrak{A}_{T^{*}} \not\models \sigma$ olacak şekilde bir $\sigma$ cümlesi, ayrıca $\tau \notin T^{*}$ ve $\mathfrak{A}_{T^{*}} \models \tau$ olacak şekilde bir $\tau$ cümlesi bulun.
:::

::: exercise exr:henk-compactness {level=3}
$\mathcal{L}$ sayılabilir olsun.

1. Sonlu alt kümelerinin her biri tutarlı olan bir teorinin tutarlı olduğunu ispatlayın.
2. @cor:henk-strong-completeness sonucunu kullanarak kompaktlık teoremini ispatlayın: bir $T$ teorisinin her sonlu alt kümesinin bir modeli varsa $T$'nin bir modeli vardır.
3. Bir $T$ teorisinin her $n$ için en az $n$ elemanlı bir modeli olsun. $T$'nin sonsuz bir modeli olduğunu gösterin. @prop:fol-at-least-n önermesindeki $\lambda_n$ cümlelerini kullanın.
:::

::: exercise exr:henk-no-equality {level=3}
Formüllerde eşitlik sembolü olmasın ve kurallar, ${=}\mathrm{I}$ ile ${=}\mathrm{E}$ olmadan Bölüm 6'daki kurallar olsun. Bu hesap için model varlığı teoremini, evreni kapalı terimlerin kümesinin kendisi olan (bölüm almadan) bir terim modeliyle ispatlayın. Bu bölümün hangi adımları kısalır? Bu terim modelinin evreninin her zaman sonsuz olduğunu gösterin. Bir elemanlı bir modeli olan, $\{P\}$ dilindeki $\{\forall x \, \forall y \, (P(x) \leftrightarrow P(y))\}$ teorisi için bile bu doğrudur. Eşitlik içermeyen hiçbir cümle, bir yapının en çok bir elemanı olduğunu neden söyleyemez?
:::

::: exercise exr:henk-free-variables {level=3}
Bir $\Gamma$ formül kümesi için $\Gamma \models \varphi$, $\Gamma$'nın her formülünü sağlayan her yapının ve atamanın $\varphi$'yi de sağladığı anlamına gelir. Sayılabilir bir dil için $\Gamma \models \varphi$ olmasının $\Gamma \vdash \varphi$ olmasını gerektirdiğini ispatlayın. $\Gamma$'da ya da $\varphi$'de serbest olan her $x$ değişkenini yeni bir $c_x$ sabitiyle değiştirin, @thm:henk-completeness teoremini uygulayın ve @cor:henk-new-constant sonucuyla geri dönün.
:::

::: exercise exr:henk-henkin {level=4 source=henkin1949}
[@henkin1949] kaynağındaki ispatı okuyun ve oradaki tanık kurulumunu @def:henk-witness ile karşılaştırın. Sonra şu çeşidi ispatlayın. $\mathcal{L}$'ye yeni sabitlerden oluşan bir $d_0, d_1, d_2, \dots$ listesi ekleyin ve daha büyük dilin cümlelerini $\sigma_0, \sigma_1, \dots$ diye listeleyin. $T_{n + 1}$'i $T_n$'den @thm:henk-lindenbaum teoremindeki gibi kurun. Ayrıca $\sigma_n = \exists x \, \varphi$ eklendiğinde, $T_n$'de de $\varphi$'de de geçmeyen ilk $d_k$ için $\varphi[d_k/x]$ cümlesini de ekleyin. $T_0$, $\mathcal{L}$ içindeyken böyle bir $d_k$'nin var olduğunu, her $T_n$'nin tutarlı olduğunu ve birleşimin maksimal tutarlı bir Henkin teorisi olduğunu gösterin.
:::

::: exercise exr:henk-godel {level=4 source=godel1930}
[@godel1930] kaynağındaki ispat prenex biçimdeki formüllerle çalışır. Aşağıdaki durumu bu tarzda ispatlayın. $\sigma = \forall x \, \exists y \, \varphi(x, y)$ olsun. Burada $\varphi$ niceleyici, fonksiyon sembolü ve eşitlik sembolü içermez; dil bağıntı sembolleri ve bir $c$ sabiti içerir ve $t_0 = c$ yazılır. Her $n$ için $\varphi(t_0, t_1) \wedge \varphi(t_1, t_2) \wedge \cdots \wedge \varphi(t_{n - 1}, t_n)$ niceleyicisiz cümlesinin sağlanabilir olduğunu varsayın. Burada $t_1, t_2, \dots$ yeni sabitlerdir. $\sigma$'nın bir modeli olduğunu, Bölüm 4'teki kompaktlık teoremiyle (@thm:psc-compactness), atomik cümleleri önerme değişkeni olarak okuyarak ve evreni $\{t_0, t_1, t_2, \dots\}$ alarak gösterin. Genel durum için makaleyi okuyun.
:::

::: exercise exr:henk-hintikka {level=4 source=smullyan1968}
$\mathcal{L}'$, en az bir sabit sembolü olan ve eşitlik sembolü içermeyen bir dil olsun. $\mathcal{L}'$ cümlelerinden oluşan bir $H$ kümesi aşağıdaki özelliklere sahipse ona *Hintikka kümesi* denir. $\bot \notin H$ ve hiçbir atomik cümle, değillemesiyle birlikte $H$'de değildir. $\neg \neg \sigma \in H$ ise $\sigma \in H$. $\sigma \wedge \tau \in H$ ise $\sigma \in H$ ve $\tau \in H$; $\neg (\sigma \wedge \tau) \in H$ ise $\neg \sigma \in H$ ya da $\neg \tau \in H$. $\sigma \vee \tau \in H$ ise $\sigma \in H$ ya da $\tau \in H$; $\neg (\sigma \vee \tau) \in H$ ise $\neg \sigma \in H$ ve $\neg \tau \in H$. $\sigma \to \tau \in H$ ise $\neg \sigma \in H$ ya da $\tau \in H$; $\neg (\sigma \to \tau) \in H$ ise $\sigma \in H$ ve $\neg \tau \in H$. $\exists x \, \varphi \in H$ ise bir $t$ kapalı terimi için $\varphi[t/x] \in H$; $\neg \forall x \, \varphi \in H$ ise bir $t$ kapalı terimi için $\neg \varphi[t/x] \in H$. $\forall x \, \varphi \in H$ ise her $t$ kapalı terimi için $\varphi[t/x] \in H$; $\neg \exists x \, \varphi \in H$ ise her $t$ kapalı terimi için $\neg \varphi[t/x] \in H$. [@smullyan1968] kitabındaki gibi Hintikka lemmasını ispatlayın: her Hintikka kümesinin, evreni kapalı terimlerin kümesi olan bir modeli vardır. @thm:henk-truth-lemma ile karşılaştırın: doğruluk lemmasının ispatı maksimal tutarlı bir Henkin teorisinin hangi özelliklerini kullanır ve bunlardan hangileri bir Hintikka kümesinde yoktur?
:::
