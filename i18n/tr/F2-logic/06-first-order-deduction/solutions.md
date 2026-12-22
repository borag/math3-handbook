---
title: Çözümler
source: content/F2-logic/06-first-order-deduction/solutions.md
source_hash: "9dac2de4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi kontrol edin

::: answer chk:fnd-forall
1. $[\forall x \, P(x)]^1$ varsayımını yapın. $f(c)$ terimiyle ${\forall}\mathrm{E}$ kuralı $P(f(c))$ verir ve ${\to}\mathrm{I}^1$ kuralı iddiayı verir. $f(c)$ teriminde değişken yoktur, bu yüzden yerine konabilir.
2. Evet, $\forall x \, R(x, x)$ varsayımından bir türetim. ${\forall}\mathrm{E}$ kuralı $y$ terimini kullanır ve $y$ açık varsayımda serbest değildir, bu yüzden $y$ üzerinde ${\forall}\mathrm{I}$ kuralı uygulanabilir.
3. $y$ terimi, $\exists y \, R(x, y)$ içinde $x$ için yerine konabilir değildir. $R$'nin $<$ olarak okunduğu $\mathbb{N}$ içinde varsayım doğru, $\exists y \, (y < y)$ ise yanlıştır.
:::

::: answer chk:fnd-exists
1. $\exists x \, R(x, c)$ için: $\varphi = R(x, c)$ ve $t = c$. $\exists x \, R(x, x)$ için: $\varphi = R(x, x)$ ve $t = c$. İkisinde de $\varphi[c/x] = R(c, c)$.
2. $[\forall y \, R(x, y)]^1$ varsayımıyla ${\exists}\mathrm{E}$ kullanın. $x$ terimiyle ${\forall}\mathrm{E}$ kuralı $R(x, x)$ verir ve $\varphi = R(x, x)$ ile $t = x$ için ${\exists}\mathrm{I}$ kuralı $\exists x \, R(x, x)$ verir. Bunda $x$ bağlıdır ve yan türetimde başka açık varsayım yoktur.
3. Hayır. ${\exists}\mathrm{E}$ kuralının kapattığı varsayım $\varphi$'nin kendisidir, burada $P(x) \wedge Q(x)$, $P(z) \wedge Q(z)$ değil. $z$'yi kullanmak için önce @prop:fnd-renaming ile $\exists z \, (P(z) \wedge Q(z))$ türetin.
:::

::: answer chk:fnd-equality
1. ${=}\mathrm{I}$ kuralı $f(f(x)) = f(f(x))$ verir. $x = y$ ve $z$ işaretli $f(f(x)) = f(f(z))$ formülüyle ${=}\mathrm{E}$ kuralı $f(f(x)) = f(f(y))$ verir. İkinci iddia için @prop:fnd-equality-derived önermesinin 2. maddesi $t = v$ verir, 1. maddesi $v = t$ verir.
2. $z$ işaretiyle: $R(x, z)$ formülü $R(x, y)$ verir, $R(z, z)$ formülü $R(y, y)$ verir. $R(z, x)$ formülü ise bunun yerine $R(y, x)$ verir.
3. ${=}\mathrm{I}$ kuralı $x = x$ verir. $\varphi = (x = y)$ ve $y$ yerine $x$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists y \, (x = y)$ verir, $x$ üzerinde ${\forall}\mathrm{I}$ kuralı açık varsayım olmadan iddiayı verir.
:::

::: answer chk:fnd-practice
1. $x$ terimiyle iki kez ${\forall}\mathrm{E}$ kuralı $R(x, x)$ verir ve ${\forall}\mathrm{I}$ kuralı $\forall x \, R(x, x)$ verir. İkinci iddia için $[R(x, x)]^1$ ile ${\exists}\mathrm{E}$ kullanın: $\varphi = R(x, y)$ ve $y$ yerine $x$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists y \, R(x, y)$ verir, $x$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists x \, \exists y \, R(x, y)$ verir.
2. $\mathrm{RAA}^1$, ${\forall}\mathrm{I}$ kuralının üstündedir ve $\neg \varphi$'yi kapatır. Yani $\neg \varphi$, ${\forall}\mathrm{I}$ kuralının öncülünde açık değildir ve orada tek açık varsayım $\neg \exists x \, \neg \varphi$ olur. Bunda $x$ bağlıdır.
3. Yeni aksiyom, ${\forall}\mathrm{E}$ kuralının tek adımıyla $y \cdot e = y$ verir ve ${\wedge}\mathrm{E}$ adımı ortadan kalkar. Geri kalan aynıdır.
:::

::: answer chk:fnd-soundness
1. Son adım: tümevarım hipotezi, tanık $a$ için $s(x \mid a)$ altında $P(x)$ verir. $x$, $P(x)$ içinde serbest olduğundan çakışma lemması bunu $s$'ye taşımaz. $P = \{0\}$ ve $s(x) = 1$ ile $\exists x \, P(x)$ varsayımı sağlanır ve $P(x)$ sağlanmaz.
2. $\{0, 1\}$ evreni, $P = \{0\}$ ve $s(x) = 1$.
3. Yerine koyma lemması yerine konabilir terimler ister. Koşul olmazsa @sec:fnd-equality kısmındaki örnek, doğru öncüller ve yanlış sonuç $\forall y \, P(y)$ verir.
:::

::: answer chk:fnd-theories
1. $\exists x \, \neg P(x)$ üzerinde $[\neg P(x)]^1$ ile ${\exists}\mathrm{E}$: ${\forall}\mathrm{E}$ kuralı $P(x)$ verir ve ${\to}\mathrm{E}$ kuralı $\bot$ verir. Sonra ${\exists}\mathrm{E}^1$ kuralı $\bot$ sonucunu verir. Bunda $x$ serbest değildir.
2. Tutarlıdır, çünkü iki elemanlı her yapı bir modeldir (@cor:fnd-consistent-if-model). $\forall x \, \forall y \, (x = y)$ cümlesini türetmez, çünkü bu cümle aynı modelde yanlıştır.
3. $T \vdash \sigma$ ise $\neg \sigma$ ile ${\to}\mathrm{E}$ kuralı $T \cup \{\neg \sigma\} \vdash \bot$ verir. Tersine, $\neg \sigma$ cümlesi için @thm:fnd-deduction, $T \vdash \neg \sigma \to \bot$ verir ve RAA, $T \vdash \sigma$ verir.
:::

::: answer chk:fnd-checking
1. `(allI {∀y ∃x R(x, y)} (exE 1 {∃x R(x, y)} (hyp 0 {∃x ∀y R(x, y)}) (exI {∃x R(x, y)} (allE {R(x, y)} (hyp 1 {∀y R(x, y)})))))`
2. Kökte, bir yaprağa uğramadan önce: `nd: exE on x breaks the eigenvariable condition: x is free in the conclusion P(x)`.
3. $P(x)$ ve $P(y)$ için $y$ terimi. $R(x, x)$ ve $R(c, y)$ için terim yoktur: $x$'in iki yeri için $c$ ve $y$ gerekir.
:::

## Alıştırmalar

::: solution exr:fnd-derive-basic
1. Varsayımdan, $x$ terimiyle ${\forall}\mathrm{E}$ ve ${\wedge}\mathrm{E}$ kuralları $P(x)$ verir, ${\forall}\mathrm{I}$ kuralı $\forall x \, P(x)$ verir. Aynısı $Q$ için de yapılır ve ${\wedge}\mathrm{I}$ ikisini birleştirir. Açık varsayım bir cümledir.
2. ${\wedge}\mathrm{E}$ ve ${\forall}\mathrm{E}$ kuralları $P(x)$ ve $Q(x)$ verir, ${\wedge}\mathrm{I}$ kuralı $P(x) \wedge Q(x)$ verir ve varsayım bir cümle olduğundan ${\forall}\mathrm{I}$ uygulanabilir.
3. Varsayım üzerinde ${\vee}\mathrm{E}$. İlk durumda $[P(x)]^2$ ile ${\exists}\mathrm{E}$: ${\vee}\mathrm{I}$ kuralı $P(x) \vee Q(x)$ verir ve $x$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists x \, (P(x) \vee Q(x))$ verir. Bunda $x$ bağlıdır. İkinci durum aynıdır.
4. $[\exists x \, P(x)]^1$ varsayımını yapın ve $[P(x)]^2$ ile ${\exists}\mathrm{E}$ kullanın: ${\forall}\mathrm{E}$ kuralı $P(x) \to Q(c)$ verir ve ${\to}\mathrm{E}$ kuralı $Q(c)$ verir. $x$ değişkeni, $Q(c)$ içinde ve diğer açık varsayım $\forall x \, (P(x) \to Q(c))$ içinde serbest değildir. Sonra ${\to}\mathrm{I}^1$.
:::

::: solution exr:fnd-find-fault
1. $y$ terimi, $\exists y \, R(x, y)$ içinde $x$ için yerine konabilir değildir. Karşı model: $R$'nin $<$ olarak okunduğu $\mathbb{N}$.
2. İlk ${\forall}\mathrm{I}$ adımı: $x = c$ açıktır ve $x$ onda serbesttir. Sonuç bir cümledir. $c = 0$ ile $\{0, 1\}$ içinde, $x = 0$ için yanlıştır.
3. İlk durumdaki ${\forall}\mathrm{I}$ adımı: $P(x)$ orada açıktır. Karşı model: $P = \{0\}$ ve $Q = \{1\}$ ile $\{0, 1\}$.
:::

::: solution exr:fnd-exists-forall
${=}\mathrm{I}$ kuralı $x = x$ verir ve $x$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists x \, (x = x)$ verir. İkinci iddia için $z$ terimiyle iki kez ${\forall}\mathrm{E}$ kuralı $R(z, z)$ verir. $\varphi = R(y, z)$ ve $y$ yerine $z$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists y \, R(y, z)$ verir. $\varphi = \exists y \, R(y, x)$ ve $x$ yerine $z$ terimiyle ${\exists}\mathrm{I}$ kuralı iddiayı verir. Burada ilk terim $y$ olamaz, çünkü $\forall y \, R(x, y)$ içinde $x$ için yerine konabilir değildir. İki iddiada da ${\exists}\mathrm{I}$ adımı bir değişkeni eleman olarak kullanır. Boş bir evrende her $\exists$ cümlesi yanlış, her $\forall$ cümlesi doğrudur.
:::

::: solution exr:fnd-equality-basic
1. $f(c)$ ve $c$ terimleriyle ${\forall}\mathrm{E}$ kuralı $f(f(c)) = f(c)$ ve $f(c) = c$ verir. $f(c) = c$ ve $\varphi = (f(f(c)) = x)$ ile ${=}\mathrm{E}$ kuralı $f(f(c)) = c$ verir.
2. $c$ terimiyle ${\forall}\mathrm{E}$ ve $P(c)$ ile ${\to}\mathrm{E}$ kuralları $c = e$ verir. ${=}\mathrm{E}$ adımı gerekmez.
3. $[x = y]^1$ varsayımını yapın. @prop:fnd-equality-derived önermesinin 1. maddesi, $\varphi = (z = x)$ ile $y = x$ verir. Sonra ${\to}\mathrm{I}^1$ ve açık varsayım olmadan $y$ ve $x$ üzerinde ${\forall}\mathrm{I}$.
:::

::: solution exr:fnd-negation-laws
Madde 2: $[\forall x \, \varphi]^1$ varsayımını yapın ve $\exists x \, \neg \varphi$ üzerinde $[\neg \varphi]^2$ ile ${\exists}\mathrm{E}$ kullanın. ${\forall}\mathrm{E}$ kuralı $\varphi$ verir ve ${\to}\mathrm{E}$ kuralı $\bot$ verir. Sonra ${\to}\mathrm{I}^1$. Madde 4: $[\exists x \, \varphi]^1$ varsayımını yapın, $[\varphi]^2$ ile ${\exists}\mathrm{E}$ kullanın. ${\forall}\mathrm{E}$ kuralı $\neg \varphi$ verir, ${\to}\mathrm{E}$ kuralı $\bot$ verir, sonra ${\to}\mathrm{I}^1$. İkisinde de $\bot$ içinde serbest değişken yoktur ve öbür açık varsayım $x$'in bağlı olduğu bir formüldür. $\forall x \, \varphi \vdash \neg \exists x \, \neg \varphi$, varsayımlarının yerleri değiştirilmiş madde 2'dir. Son iddia için $[\neg \varphi]^1$ üzerinde RAA, @prop:fnd-quantifier-negation önermesinin 1. maddesindeki gibi $\neg \exists x \, \neg \varphi$'den $\varphi$ verir ve ${\forall}\mathrm{I}$ gelir.
:::

::: solution exr:fnd-exists-monotone
$[\forall x \, (\varphi \to \psi)]^1$ ve $[\forall x \, \varphi]^2$ varsayımlarını yapın. İki kez ${\forall}\mathrm{E}$ ve ${\to}\mathrm{E}$ kuralları $\psi$ verir. $x$ iki varsayımda da bağlı olduğundan ${\forall}\mathrm{I}$ kuralı $\forall x \, \psi$ verir. Sonra ${\to}\mathrm{I}^2$ ve ${\to}\mathrm{I}^1$. İkinci iddia için $[\forall x \, (\varphi \to \psi)]^1$ ve $[\exists x \, \varphi]^2$ varsayımlarını yapın ve $[\varphi]^3$ ile ${\exists}\mathrm{E}$ kullanın. ${\forall}\mathrm{E}$, ${\to}\mathrm{E}$ ve ${\exists}\mathrm{I}$ kuralları $\exists x \, \psi$ verir. $x$ bunda ve 1. varsayımda bağlıdır. Karşı model: $P = \{0, 1\}$ ve $Q = \{0\}$ ile $\{0, 1\}$. O zaman $\exists x \, Q(x)$ doğrudur, yani öncül sağlanır, ve $P(1) \to Q(1)$ sağlanmaz.
:::

::: solution exr:fnd-equality-rules
1. $[\varphi[t/x]]^1$ varsayımıyla ${=}\mathrm{E}$ kuralı $\varphi[u/x]$ verir, sonra ${\to}\mathrm{I}^1$. Öbür yön için @prop:fnd-equality-derived önermesinin 1. maddesi $u = t$ verir ve ${=}\mathrm{E}$ aynı biçimde işler. Sonra ${\wedge}\mathrm{I}$.
2. $[\forall y \, (y = x)]^1$ ile ${\exists}\mathrm{E}$. $u$ ve $v$ terimleriyle ${\forall}\mathrm{E}$ kuralı $u = x$ ve $v = x$ verir ve @prop:fnd-equality-derived, $u = v$ verir. Hiçbiri varsayımda serbest olmadığından $v$ ve $u$ üzerinde ${\forall}\mathrm{I}$ uygulanabilir ve $\forall u \, \forall v \, (u = v)$ verir. Bunda $x$ serbest değildir. ${\exists}\mathrm{E}^1$ sonrasında yeniden adlandırma (@prop:fnd-renaming, iki kez) $\forall x \, \forall y \, (x = y)$ verir. ${\exists}\mathrm{E}$ içinde $x$ üzerinde ${\forall}\mathrm{I}$ koşulu bozardı.
3. $c$ ve $e$ terimleriyle ${\forall}\mathrm{E}$ kuralı $f(c) = f(e) \to c = e$ verir ve ${\to}\mathrm{E}$ uygulanır.
:::

::: solution exr:fnd-countermodel
1. $R(x, y)$'nin $x > y$ olarak okunduğu $\mathbb{N}$: her $y$ için $y + 1 > y$ olur ve hiçbir $x$ için $x > x$ olmaz.
2. $P = \{0\}$ ve $Q = \{1\}$ ile $\{0, 1\}$.
3. $P = \{0\}$ ile $\{0, 1\}$.
4. $f(0) = 0$ ve $n \geq 1$ için $f(n) = n - 1$ olan $\mathbb{N}$: her $x$ için $x = f(x + 1)$ olur ve $f(0) = f(1)$ iken $0 \neq 1$. Sonlu bir evrende evrene örten her fonksiyon birebirdir, bu yüzden karşı model sonsuz olmalıdır.
:::

::: solution exr:fnd-inverse-unique
$[y \cdot x = e \wedge x \cdot z = e]^1$ varsayımını yapın. G2 ve ${\forall}\mathrm{E}$ kuralları $y \cdot e = y$ ve $e \cdot z = z$ verir, G1 ise $(y \cdot x) \cdot z = y \cdot (x \cdot z)$ verir. $w$ işaretiyle ${=}\mathrm{E}$ adımları şunlardır: $(y \cdot x) \cdot z = y \cdot w$ içinde $x \cdot z = e$, bu $(y \cdot x) \cdot z = y \cdot e$ verir. $w \cdot z = y \cdot e$ içinde $y \cdot x = e$, bu $e \cdot z = y \cdot e$ verir. $e \cdot z = w$ içinde $y \cdot e = y$, bu $e \cdot z = y$ verir. $w = y$ içinde $e \cdot z = z$, bu $z = y$ verir. Simetri $y = z$ verir. Sonra ${\to}\mathrm{I}^1$ ve üç kez ${\forall}\mathrm{I}$. Açık varsayımlar G1 ve G2 cümledir. G3 kullanılmaz.
:::

::: solution exr:fnd-prenex-derive
1. Soldan sağa: ${\wedge}\mathrm{E}$, ${\forall}\mathrm{E}$, ${\wedge}\mathrm{I}$ ve ${\forall}\mathrm{I}$. Varsayımda serbest $x$ olmadığı için uygulanabilir. Sağdan sola: ${\forall}\mathrm{E}$ ve ${\wedge}\mathrm{E}$ kuralları $\varphi$ ve $\psi$ verir, sonra $\varphi$ üzerinde ${\forall}\mathrm{I}$. RAA yoktur.
2. Soldan sağa: $[\varphi]^1$ varsayımını yapın, ${\exists}\mathrm{I}$ ve ${\to}\mathrm{E}$ kuralları $\psi$ verir, ${\to}\mathrm{I}^1$ gelir ve $x$, $\exists x \, \varphi \to \psi$ içinde serbest olmadığı için ${\forall}\mathrm{I}$ uygulanır. Sağdan sola, @exr:fnd-derive-basic alıştırmasının 4. maddesinin genel biçimidir. RAA yoktur.
3. Soldan sağa RAA gerekir. $\psi$ için üçüncü hâlin olmazlığını kullanın. $\psi$ ise $\exists x \, \varphi$ olur ve $[\varphi]$ ile ${\exists}\mathrm{E}$, kapatma olmadan ${\to}\mathrm{I}$ ile $\psi \to \varphi$ verir, sonra ${\exists}\mathrm{I}$. $\neg \psi$ ise $[\psi]$, $\bot$ ve $\varphi$ verir, yani $\psi \to \varphi$ olur ve $x$ terimiyle ${\exists}\mathrm{I}$ uygulanır. Bu, evrenin boş olmamasını kullanır. Sağdan sola: $[\psi \to \varphi]$ ile ${\exists}\mathrm{E}$, sonra $[\psi]$ ile ${\to}\mathrm{E}$ ve ${\exists}\mathrm{I}$. RAA yoktur.

Bunlar @lem:fol-prenex-rules lemmasındaki adımların türetim olarak yazılmış hâlidir.
:::

::: solution exr:fnd-compute
Madde 3, `(allI {∀x ¬P(x)} (impI 1 {¬P(x)} (impE {⊥} (hyp 0 {¬∃x P(x)}) (exI {∃x P(x)} (hyp 1 {P(x)})))))` biçimindedir. Öbür ikisi paketin test dosyasındadır. $q$ fonksiyonu bir özyinelemedir: $q(D)$, öncüllerin $q$ değerlerinin en büyüğüdür ve `allI` ya da `exE` adımında $1$ artar. Değerler $1$, $2$ ve $1$'dir. Bozulmuş bir koşul için madde 3'teki `impI` adımını çıkarın: `(allI {∀x ⊥} (impE {⊥} (hyp 0 {¬∃x P(x)}) (exI {∃x P(x)} (hyp 1 {P(x)}))))` içinde $P(x)$ yaprağı açıktır ve denetleyici şunu bildirir: `nd: allI on x breaks the eigenvariable condition: x is free in the open assumption P(x)`.
:::

::: solution exr:fnd-soundness-rules
1. Sağlam. $\mathfrak{A} \models \forall x \, \varphi [s]$ ve $a \in A$ ise $\mathfrak{A} \models \varphi [s(x \mid a)]$ olur. $y$ terimi ve $\varphi$'nin serbest değişkenlerinde $s(x \mid a)$ ile uyuşan $s(y \mid a)$ atamasıyla @thm:fol-substitution gereğince $\mathfrak{A} \models \varphi[y/x] [s(y \mid a)]$ elde ederiz.
2. Sağlam. ${\exists}\mathrm{E}$ durumunun ispatı $a$ tanığı ve $s(y \mid a)$ atamasıyla işler. $y$, $\exists x \, \varphi$ içinde serbest olmadığından @thm:fol-substitution, $\varphi [s(x \mid a)]$'yı $\varphi[y/x] [s(y \mid a)]$'ya çevirir.
3. Sağlam değil: @ex:fnd-exists-faulty.
:::

::: solution exr:fnd-deduction-free
1. $\{P(x)\}^{\forall} = \{\forall x \, P(x)\}$ ve bu kendini türetir. Boş kümenin $\varnothing^{\forall}$ kapanışı kendisidir ve $P(x) \to \forall x \, P(x)$, $P = \{0\}$ ve $s(x) = 0$ ile $\{0, 1\}$ içinde sağlanmaz, yani türetimi yoktur.
2. Bir cümlenin kapanışı cümlenin kendisidir, yani $(\Gamma \cup \{\sigma\})^{\forall} = \Gamma^{\forall} \cup \{\sigma\}$ olur ve @thm:fnd-deduction uygulanır.
3. $\gamma$'yı bütün atamalar altında sağlayan bir yapı onun kapanışını da sağlar. Yani $\Gamma^{\forall}$'nin bir modelidir ve @thm:fnd-soundness her atama altında $\varphi$ verir.
:::

::: solution exr:fnd-renaming
1. $y$, $\varphi$ içinde geçmediği için yerine konabilir olan $y$ terimiyle ${\forall}\mathrm{E}$ kuralı $\varphi[y/x]$ verir ve $y$ üzerinde ${\forall}\mathrm{I}$ kuralı $\forall y \, \varphi[y/x]$ verir. $y$, $\forall x \, \varphi$ içinde serbest değildir. Geri dönüş: $x$ terimiyle ${\forall}\mathrm{E}$ kuralı $\varphi[y/x][x/y] = \varphi$ verir ve $x$ üzerinde ${\forall}\mathrm{I}$. $\exists$ için $x$ üzerinde $[\varphi]$ ile ${\exists}\mathrm{E}$ ve $x$ terimiyle ${\exists}\mathrm{I}$. Geri dönüşte $y$ üzerinde $[\varphi[y/x]]$ ile ${\exists}\mathrm{E}$ ve $y$ terimiyle ${\exists}\mathrm{I}$.
2. $\vdash \varphi \to \psi$ ve $\forall x \, \varphi$ varsayımından ${\forall}\mathrm{E}$, ${\to}\mathrm{E}$ ve ${\forall}\mathrm{I}$ kuralları $\forall x \, \psi$ verir. $\exists$ için ${\exists}\mathrm{E}$ ve ${\exists}\mathrm{I}$ kullanın. $\varphi \to \psi$ türetiminin açık varsayımı yoktur, bu yüzden hiçbir koşul bozulmaz.
3. $\varphi$ üzerinde tümevarımla: bağlaç durumları önermesel yerine koymayı, niceleyici durumları madde 1 ve 2'yi kullanır.
:::

::: solution exr:fnd-drinker-intuitionistic
$w_0$ dünyasında tek eleman $a$'dır, bu yüzden $w_0$ içici formülünü ancak $D(a) \to \forall y \, D(y)$'yi zorlarsa zorlar. $D(a)$'yı zorlar ama $\forall y \, D(y)$'yi zorlamaz, çünkü $b$, $w_1$'in evrenindedir ve orada $D(b)$ bir olgu değildir. Yani $w_0$ formülü zorlamaz ve Kripke modelleri için sağlamlık teoremine göre sezgici bir türetimi yoktur. Çifte değilleme $w_0$'da zorlanır: $w_1$, $D(b) \to \forall y \, D(y)$'yi zorlar, çünkü $w_1$'in üstündeki hiçbir dünya $D(b)$'yi zorlamaz. Yani $w_0$'ın üstündeki her dünyanın üstünde içici formülünü zorlayan bir dünya vardır ve hiçbir dünya onun değillemesini zorlamaz.
:::

::: solution exr:fnd-hilbert
1. H1'den H3'e kadar Bölüm 3'teki gibi. Q1, ${\forall}\mathrm{E}$ ve ${\to}\mathrm{I}$ ile. Q2: $\forall x \, (\psi \to \varphi)$ ve $\psi$ varsayımlarını yapın. ${\forall}\mathrm{E}$ ve ${\to}\mathrm{E}$ kuralları $\varphi$ verir ve $x$ iki varsayımda da serbest olmadığı için ${\forall}\mathrm{I}$ uygulanabilir. E1, ${=}\mathrm{I}$ ile, E2, $\varphi$ ve $z$ işaretiyle ${=}\mathrm{E}$ ile.
2. Hilbert türetimi üzerinde tümevarımla. Modus ponens için ${\to}\mathrm{E}$, genelleme için ${\forall}\mathrm{I}$ kullanılır. Genellemeyi engelleyecek açık varsayım yoktur.
3. Genelleme, $P(x)$'ten $\forall x \, P(x)$ verir. Doğal çıkarımda ise $\{0, 1\}$ içinde $P = \{0\}$ ve $s(x) = 0$ ile @cor:fnd-countermodel uygulanır.
4. Türetim üzerinde tümevarımla, @thm:pnd-deduction teoremindeki gibi. $\varphi$'den $\forall x \, \varphi$'ye genelleme adımında tümevarım hipotezi $\sigma \to \varphi$ verir, genelleme $\forall x \, (\sigma \to \varphi)$ verir ve $x$, $\sigma$ içinde serbest olmadığı için uygulanan Q2, $\sigma \to \forall x \, \varphi$ verir.
:::

::: solution exr:fnd-gentzen
1. Çeşidin $\varphi$'den $\forall x \, \varphi[x/a]$'ya geçen adımı, $a$ üzerinde $\forall a \, \varphi$ veren ${\forall}\mathrm{I}$ olur ve ardından @prop:fnd-renaming önermesindeki yeniden adlandırma gelir. $a$ üzerindeki koşul aynıdır. Çeşidin ${\exists}\mathrm{E}$ adımı, $\exists x \, \varphi[x/a]$'nın $\exists a \, \varphi$'ye yeniden adlandırılması ve bizim $a$ üzerindeki ${\exists}\mathrm{E}$ olur.
2. Her bağlı bulunuşu başka hiçbir yerde geçmeyen $x, y, \dots$ listesinden bir değişkene, her serbest değişkeni $a, b, \dots$ listesinden bir değişkene yeniden adlandırın. Sonra bir niceleyici kuralının gerektirdiği yerlere yeniden adlandırma adımlarını ekleyin. Bizim kurallarımızın koşulları çeşidinkileri verir, çünkü yeniden adlandırma “açık bir varsayımda serbest” durumunu korur.
3. Yer değiştirme türetiminde formüller $\exists x \, \forall y \, \varphi$, $\forall y \, \varphi$, $\varphi$, $\exists x \, \varphi$ ve $\forall y \, \exists x \, \varphi$'dir ve her biri varsayımın ya da sonucun bir alt formülüdür. İçici türetimi $\forall y \, D(y) \vee \neg \forall y \, D(y)$ ve $\neg \exists y \, \neg D(y)$ içerir. Bunlar $\exists x \, (D(x) \to \forall y \, D(y))$'nin alt formüllerinin örnekleri değildir.
:::

::: solution exr:fnd-vandalen
$\varphi$ üzerinde tümevarım, bütün $t$ ve $u$ için birlikte. Atomik durum kuralın kendisidir. $\varphi = \neg \chi$ için $t = u$ ve $\neg \chi[t/x]$ verilmişken $\chi[u/x]$'yı varsayın. $u = t$ ile tümevarım hipoteziyle $\chi[t/x]$'yı elde edin ($u = t$, @prop:fnd-equality-derived önermesindeki gibi ${=}\mathrm{E}_{\mathrm{at}}$ kullanan simetriyle gelir) ve $\bot$ çıkar. Öbür bağlaçlar benzerdir. $y$ ne $t$ ne de $u$ içinde geçtiğinde (yeniden adlandırma buna izin verir) $\varphi = \forall y \, \chi$ için $y$ terimiyle ${\forall}\mathrm{E}$ kuralı $\chi[t/x]$ verir ve tümevarım hipotezi $\chi[u/x]$ verir. $y$, $t = u$ içinde ve $\forall y \, \chi[t/x]$ içinde serbest olmadığından $y$ üzerinde ${\forall}\mathrm{I}$ uygulanabilir. $\exists$ durumu, $y$ üzerinde ${\exists}\mathrm{E}$ ve ${\exists}\mathrm{I}$ kullanır.
:::
