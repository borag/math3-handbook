---
title: Alıştırmalar
source: content/F2-logic/06-first-order-deduction/exercises.md
source_hash: "cafd571f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fnd-derive-basic {level=1}
Her iddia için bir türetim verin ve ${\forall}\mathrm{I}$ ile ${\exists}\mathrm{E}$ kurallarının her adımının koşulunu kontrol edin.

1. $\forall x \, (P(x) \wedge Q(x)) \vdash \forall x \, P(x) \wedge \forall x \, Q(x)$
2. $\forall x \, P(x) \wedge \forall x \, Q(x) \vdash \forall x \, (P(x) \wedge Q(x))$
3. $\exists x \, P(x) \vee \exists x \, Q(x) \vdash \exists x \, (P(x) \vee Q(x))$
4. $\forall x \, (P(x) \to Q(c)) \vdash \exists x \, P(x) \to Q(c)$
:::

::: exercise exr:fnd-find-fault {level=1}
Aşağıdaki ağaçların her biri bir koşulu bozar. Adımı ve koşulu bulun, sonra açık varsayımları sağlayan ama sonucu sağlamayan bir yapı ve bir atama verin.

1. $\forall x \, \exists y \, R(x, y)$ formülünden, $y$ terimiyle ${\forall}\mathrm{E}$ kuralı $\exists y \, R(y, y)$ sonucunu verir.
2. $[x = c]^1$ varsayımından ${\forall}\mathrm{I}$ kuralı $\forall x \, (x = c)$ sonucunu verir, sonra ${\to}\mathrm{I}^1$ kuralı $x = c \to \forall x \, (x = c)$ sonucunu verir ve ${\forall}\mathrm{I}$ kuralı $\forall x \, (x = c \to \forall x \, (x = c))$ sonucunu verir.
3. $\forall x \, (P(x) \vee Q(x))$ formülünden ${\forall}\mathrm{E}$ kuralı $P(x) \vee Q(x)$ sonucunu verir. $[P(x)]^1$ durumunda ${\forall}\mathrm{I}$ ve ${\vee}\mathrm{I}$ kuralları $\forall x \, P(x) \vee \forall x \, Q(x)$ sonucunu verir, $[Q(x)]^2$ durumu da aynıdır ve ${\vee}\mathrm{E}^{1,2}$ kuralı $\forall x \, P(x) \vee \forall x \, Q(x)$ sonucuna varır.
:::

::: exercise exr:fnd-exists-forall {level=1}
$\vdash \exists x \, (x = x)$ ve $\forall x \, \forall y \, R(x, y) \vdash \exists x \, \exists y \, R(y, x)$ iddialarını türetin. Her iddia için, evrenin boş olmadığı olgusunu kullanan adımı verin ve iddianın boş bir evren için neden yanlış olduğunu söyleyin.
:::

::: exercise exr:fnd-equality-basic {level=1}
Her iddiayı türetin ve ${=}\mathrm{E}$ kuralının her adımının $\varphi$ formülünü verin.

1. $\forall x \, (f(x) = x) \vdash f(f(c)) = c$
2. $P(c), \forall x \, (P(x) \to x = e) \vdash c = e$
3. $\vdash \forall x \, \forall y \, (x = y \to y = x)$
:::

::: exercise exr:fnd-negation-laws {level=2}
@prop:fnd-quantifier-negation önermesinin 2. ve 4. maddelerini RAA kullanmadan türetin. Sonra $\forall x \, \varphi \vdash \neg \exists x \, \neg \varphi$ iddiasını RAA olmadan, $\neg \exists x \, \neg \varphi \vdash \forall x \, \varphi$ iddiasını RAA ile türetin.
:::

::: exercise exr:fnd-exists-monotone {level=2}
$\vdash \forall x \, (\varphi \to \psi) \to (\forall x \, \varphi \to \forall x \, \psi)$ ve $\vdash \forall x \, (\varphi \to \psi) \to (\exists x \, \varphi \to \exists x \, \psi)$ iddialarını türetin. Sonra $(\exists x \, P(x) \to \exists x \, Q(x)) \to \forall x \, (P(x) \to Q(x))$ için bir karşı model verin.
:::

::: exercise exr:fnd-equality-rules {level=2}
$t$ ve $u$, $\varphi$ içinde $x$ için yerine konabilir olsun.

1. $t = u \vdash \varphi[t/x] \leftrightarrow \varphi[u/x]$ iddiasını türetin.
2. $\exists x \, \forall y \, (y = x) \vdash \forall x \, \forall y \, (x = y)$ iddiasını türetin.
3. $\forall x \, \forall y \, (f(x) = f(y) \to x = y), \ f(c) = f(e) \vdash c = e$ iddiasını türetin.
:::

::: exercise exr:fnd-countermodel {level=2}
Bir karşı modelle hiçbir türetimin bulunmadığını gösterin.

1. $\nvdash \forall y \, \exists x \, R(x, y) \to \exists x \, \forall y \, R(x, y)$; evreni doğal sayılar olan ve @fig:fnd-exchange içindeki resimdekinden farklı bir yapıyla.
2. $\nvdash \forall x \, (P(x) \vee Q(x)) \to \forall x \, P(x) \vee \forall x \, Q(x)$
3. $\nvdash \exists x \, P(x) \to \forall x \, P(x)$
4. $\nvdash \forall x \, \exists y \, (f(y) = x) \to \forall x \, \forall y \, (f(x) = f(y) \to x = y)$
:::

::: exercise exr:fnd-inverse-unique {level=2}
$y = y \cdot e = y \cdot (x \cdot z) = (y \cdot x) \cdot z = e \cdot z = z$ zincirini izleyerek $\mathrm{G1}, \mathrm{G2} \vdash \forall x \, \forall y \, \forall z \, ((y \cdot x = e \wedge x \cdot z = e) \to y = z)$ iddiasını türetin. ${=}\mathrm{E}$ kuralının her adımının $\varphi$ formülünü verin. Türetim G1, G2 ve G3 aksiyomlarından hangisini kullanmaz?
:::

::: exercise exr:fnd-prenex-derive {level=2}
$x$, $\psi$ içinde serbest olmayan bir değişken olsun. İddiaları her iki yönde türetin ve hangi yönlerin RAA gerektirdiğini söyleyin.

1. $\forall x \, \varphi \wedge \psi \vdash \forall x \, (\varphi \wedge \psi)$
2. $\exists x \, \varphi \to \psi \vdash \forall x \, (\varphi \to \psi)$
3. $\psi \to \exists x \, \varphi \vdash \exists x \, (\psi \to \varphi)$

@lem:fol-prenex-rules lemmasındaki adımlarla karşılaştırın.
:::

::: exercise exr:fnd-compute {level=2 compute=true}
@prop:fnd-quantifier-negation önermesinin 3. maddesinin, @prop:fnd-exchange önermesinin ve @prop:fnd-group-identity önermesinin türetimlerini @sec:fnd-checking kısmındaki metin biçiminde yazın ve examples/F2/nd içindeki `CheckFO` ile kontrol edin. Sonra bir türetim için @prop:fnd-check önermesindeki $q$ sayısını hesaplayan bir fonksiyon yazın. Her türetimde bir değişkeni, bir koşul bozulacak şekilde değiştirin ve denetleyicinin mesajını okuyun.
:::

::: exercise exr:fnd-soundness-rules {level=3}
@thm:fnd-soundness ispatındaki anlamda hangi kuralların doğruluğu koruduğuna karar verin. İspatlayın ya da bir karşı örnek verin.

1. $\varphi$ içinde bulunmayan bir $y$ için, $\forall x \, \varphi$ formülünden $\forall y \, \varphi[y/x]$ sonucunu çıkarın.
2. Yeni bir değişkenle ${\exists}\mathrm{E}$: $\exists x \, \varphi$ formülünden ve $[\varphi[y/x]]$ varsayımından $\psi$ sonucuna giden bir türetimden $\psi$ sonucunu çıkarın. Burada $y$, $\varphi$ içinde $x$ için yerine konabilirdir ve $\psi$ içinde, $\exists x \, \varphi$ içinde ve ikinci öncülün başka hiçbir açık varsayımında serbest değildir.
3. $\psi$ üzerindeki koşul olmadan ${\exists}\mathrm{E}$: $x$, ikinci öncülün başka hiçbir açık varsayımında serbest değildir, ama $\psi$ içinde serbest olabilir.
:::

::: exercise exr:fnd-deduction-free {level=3}
Bir $\Gamma$ formül kümesi için $\Gamma^{\forall}$, üyelerinin evrensel kapanışlarından oluşan küme olsun ve $\Gamma^{\forall} \vdash \varphi$ olduğunda $\Gamma \vdash_{\mathrm{G}} \varphi$ yazın. Bu tanım her varsayımı evrensel kapanışı olarak okur.

1. $P(x) \vdash_{\mathrm{G}} \forall x \, P(x)$ ve $\nvdash_{\mathrm{G}} P(x) \to \forall x \, P(x)$ olduğunu gösterin. Demek ki çıkarım teoremi $\vdash_{\mathrm{G}}$ için doğru değildir.
2. Her $\sigma$ cümlesi için $\Gamma \cup \{\sigma\} \vdash_{\mathrm{G}} \varphi$ ancak ve ancak $\Gamma \vdash_{\mathrm{G}} \sigma \to \varphi$ ise doğrudur; bunu ispatlayın.
3. İspatlayın: $\Gamma \vdash_{\mathrm{G}} \varphi$ ise, $\Gamma$ içindeki her üyeyi bütün atamalar altında sağlayan her yapı $\varphi$ formülünü de bütün atamalar altında sağlar.
:::

::: exercise exr:fnd-renaming {level=3}
1. @prop:fnd-renaming önermesini ispatlayın.
2. İspatlayın: $\vdash \varphi \leftrightarrow \psi$ ise, $\vdash \forall x \, \varphi \leftrightarrow \forall x \, \psi$ ve $\vdash \exists x \, \varphi \leftrightarrow \exists x \, \psi$ olur.
3. Formüller üzerinde tümevarımla, bir formül içindeki bağlı bir değişkeni @prop:fol-renaming önermesindeki gibi yeniden adlandırmanın, $\vdash \varphi \leftrightarrow \varphi'$ olan bir $\varphi'$ formülü verdiği sonucuna varın.
:::

::: exercise exr:fnd-drinker-intuitionistic {level=3}
Sezgici bir birinci mertebeden türetim RAA kullanmaz. $\{D\}$ dili için şu *Kripke modelini* alın: $w_0 \leq w_1$ dünyaları vardır, $w_0$'ın evreni $\{a\}$, $w_1$'in evreni $\{a, b\}$ kümesidir; atomik olgular $w_0$'da ve $w_1$'de $D(a)$'dır ve başka olgu yoktur. Zorlama şöyle tanımlanır. Bir $w$ dünyası, $D(d)$ bu dünyada bir olgu olduğunda $D(d)$ formülünü zorlar ve bunu $w \Vdash D(d)$ yazarız. $\varphi$ formülünü zorlayan her $w' \geq w$ dünyası $\psi$ formülünü de zorluyorsa, $w$ dünyası $\varphi \to \psi$ formülünü zorlar. $w' \geq w$ olan her dünya, $w'$ dünyasının evrenindeki her $d$ için $\varphi(d)$ formülünü zorluyorsa, $w$ dünyası $\forall y \, \varphi$ formülünü zorlar. $w$, kendi evrenindeki bir $d$ için $\varphi(d)$ formülünü zorluyorsa $\exists x \, \varphi$ formülünü zorlar. Sezgici mantık kitapları, sezgici bir türetimi olan bir cümlenin her Kripke modelinin her dünyasında zorlandığını ispatlar; bunu verilmiş kabul edin. $w_0$ dünyasının içici formülünü zorlamadığını ve dolayısıyla onun sezgici bir türetiminin olmadığını gösterin. $w_0$ dünyası $\neg \neg \exists x \, (D(x) \to \forall y \, D(y))$ formülünü zorlar mı?
:::

::: exercise exr:fnd-hilbert {level=3}
Birinci mertebeden mantık için bir Hilbert sisteminin formülleri $\to$, $\bot$, $\forall$ ve $=$ ile kurulur. Aksiyomları, bu formüller için @def:pnd-hilbert-system tanımındaki H1, H2 ve H3 ile şu dört aksiyomdur. (Q1), $\varphi$ içinde $x$ için yerine konabilir olan $t$ için $\forall x \, \varphi \to \varphi[t/x]$ formülüdür. (Q2), $\psi$ içinde serbest olmayan $x$ için $\forall x \, (\psi \to \varphi) \to (\psi \to \forall x \, \varphi)$ formülüdür. (E1) $x = x$ formülüdür ve (E2), $\varphi$ içinde $z$ için yerine konabilir olan $x$ ve $y$ için $x = y \to (\varphi[x/z] \to \varphi[y/z])$ formülüdür. İki kuralı modus ponens ve $\varphi$ formülünden hiçbir koşul olmadan $\forall x \, \varphi$ sonucunu çıkaran genelleme kuralıdır.

1. Her aksiyomu doğal çıkarımda türetin.
2. İspatlayın: $\vdash_{\mathrm{H}} \varphi$ ise $\vdash \varphi$.
3. $P(x) \vdash_{\mathrm{H}} \forall x \, P(x)$ ve $P(x) \nvdash \forall x \, P(x)$ olduğunu gösterin.
4. $\vdash_{\mathrm{H}}$ için çıkarım teoremini şu biçimde ispatlayın: bir $\sigma$ cümlesi için $\Gamma \cup \{\sigma\} \vdash_{\mathrm{H}} \varphi$ ise $\Gamma \vdash_{\mathrm{H}} \sigma \to \varphi$.
:::

::: exercise exr:fnd-gentzen {level=4 source=gentzen1935}
[@gentzen1935] kaynağındaki hesapta serbest ve bağlı değişkenler, $a, b, \dots$ ve $x, y, \dots$ olarak yazılan iki ayrık listeden gelir. Hesabımızın şu çeşidini alın: ${\forall}\mathrm{I}$ kuralı $\varphi$ formülünden $\forall x \, \varphi[x/a]$ sonucunu çıkarır; burada $a$ özdeğişkeni $\forall x \, \varphi[x/a]$ içinde ve öncülün hiçbir açık varsayımında bulunmaz; ${\exists}\mathrm{E}$ kuralı da aynı biçimde değişir.

1. Çeşidin ${\forall}\mathrm{I}$ ve ${\exists}\mathrm{E}$ kurallarının her adımının, @prop:fnd-renaming yardımıyla bizim hesabımızın birkaç adımıyla değiştirilebileceğini gösterin.
2. Cümleler için bizim hesabımızda $\Gamma \vdash \sigma$ olmasının, çeşitte de aynı iddiayı verdiğini gösterin.
3. Bir türetimdeki her formül, sonucun ya da açık bir varsayımın bir $\chi$ alt formülünün bir $\chi[t_1/x_1, \dots]$ örneği ise türetim alt formül özelliğine sahiptir. @prop:fnd-exchange önermesinin türetiminin bu özelliğe sahip olduğunu, @fig:fnd-drinker içindeki resimdeki türetimin ise sahip olmadığını kontrol edin.
:::

::: exercise exr:fnd-vandalen {level=4 source=vandalen2013}
Eşitlik kurallarını [@vandalen2013] kaynağındakilerle karşılaştırın. ${=}\mathrm{E}_{\mathrm{at}}$, yalnızca atomik $\varphi$ formülleri için ${=}\mathrm{E}$ kuralı olsun. ${=}\mathrm{I}$ ve ${=}\mathrm{E}_{\mathrm{at}}$ kurallarının, bu bölümün öbür kurallarıyla birlikte, ${=}\mathrm{E}$ kuralının her örneğini türettiğini ispatlayın. $\varphi$ üzerinde tümevarım kullanın ve bir niceleyicide $t$ ile $u$ terimlerini yakalanmadan uzak tutmak için @prop:fnd-renaming önermesini kullanın.
:::
