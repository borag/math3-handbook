---
title: Çözümler
source: content/F5-computability/09-incompleteness-theorems/solutions.md
source_hash: "808570e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ginc-sigma-one
1. Hayır, sınırlı bir $\forall$ ile başlıyor. Ama $y \leq 5$ olduğundan, sınırlı $\forall x < \bar{5} \, \exists y < \bar{6} \, (x + y = \bar{5})$ formülüne denktir.
2. Evet. $\bar{2}$ tanığıyla doğru bir $\Sigma_1$ cümlesidir ve $S(\bar{2})$, $\bar{3}$ sayı terimidir.
3. Hayır. $\mathfrak{N}$ içinde yanlıştır ve $\mathfrak{N} \models \mathsf{Q}$. Q1 onu çürütür bile.
:::

::: answer chk:ginc-definable
1. $5$: biri $\ell(0)$ etiketi için, biri de $4$ yazmacın her biri için.
2. Halt komutunun bir sonraki konfigürasyonu yoktur. Onun için bir tikel evetleme terimi yazarsak, durmuş bir çalışma herhangi bir konfigürasyonla devam edebilir ve $\mathrm{Fin}$ yanlış bir çıktı okuyabilir.
3. Hayır. @thm:ginc-ce-sigma-one gereğince bir $\Sigma_1$ küme h.s.'dir, $\overline{K}$ ise h.s. değildir (@prop:cenum-k-ce).
:::

::: answer chk:ginc-representability
1. Q5'i iki kez ve Q4'ü kullanarak: $a + S(S(0)) = S(a + S(0)) = S(S(a + 0)) = S(S(a))$. $\bar{2} + a$ için Q5'in özyinelemesi $a$ üzerinde yürümelidir ve bu tümevarım ister.
2. $\theta(\bar{n}, u, \bar{j})$ formülünün $u$'yu $\bar{0}, \dots, \bar{j}$ sayılarından biri olmaya zorlamasını sağlar. O zaman $\mathsf{Q}$, standart olmayan bir $u$ ile uğraşmak yerine sonlu sayıda durumu kontrol eder.
3. $n = 3$ ile 2. madde $x \preceq \bar{3}$ ya da $\bar{3} \preceq x$ verir. İlk durumda 1. madde gereğince $x$, $\bar{0}, \dots, \bar{3}$ sayılarından biridir. $x = \bar{3}$ için $\bar{0} + x = \bar{3}$; $k \leq 2$ olmak üzere $x = \bar{k}$ için @prop:pa-numerals gereğince $\overline{2 - k} + \bar{k} = \bar{2}$.
:::

::: answer chk:ginc-halting
1. $\omega$-tutarlılık; @thm:inc-first teoreminin 2. maddesi $T \vdash \neg G_T$ durumunu dışlamak için buna ihtiyaç duyar. Ayrıca karar verilebilir aksiyomlar yerine h.s. aksiyomlara izin verir.
2. $T$ tutarlı olduğunda hayır. Beraberlik kuralı yalnızca algoritmayı her $T$ için tanımlı yapar.
3. Evet. $P_{22}$ programı hiç durmaz, bu yüzden $22 \notin K$.
:::

::: answer chk:ginc-undecidable
1. Hayır. @prop:ginc-q-essentially gereğince karar verilemezdir ama tek elemanlı bir yapının teorisi gibi karar verilebilir tutarlı genişlemeleri vardır.
2. Yoktur: $\mathsf{Q}$ özünde karar verilemezdir (@prop:ginc-q-essentially).
3. $\mathbb{Z}$ içinde $\mathbb{N}$'yi seçen formül kareleri kullanır ve $\mathfrak{N}$'nin çarpımı, $\mathbb{Z}$'nin tanımlanabilir bir işleminin kısıtlaması olmalıdır.
:::

::: answer chk:ginc-second
1. Yazıldığı hâliyle hiçbiri. Bu cümle $\neg \Box \bot$ cümlesidir ve $\mathsf{PA}$, $\Box \bot$ cümlesinin bir $\Sigma_1$ cümlesine denk olduğunu ispatlar (@sec:ginc-second). Yani $\mathrm{Con}_T$, $\mathsf{PA}$ içinde bir $\Pi_1$ cümlesine denktir.
2. Evet. $T \vdash \Box H \to H$ olduğundan @thm:ginc-lob gereğince $T \vdash H$.
3. D1 ve D2 ikişer kez. D3 bir kez kullanılır.
:::

::: answer chk:ginc-tennenbaum
1. Her $n, w \in \mathbb{N}$ için $\bar{n} < N$ ve $\bar{w} < N$ olması için; böylece her standart tanık $N$'nin altında sayılır.
2. $\bar{0}^{\mathfrak{M}}$ ve $\bar{1}^{\mathfrak{M}}$ sabit sayılardır ve Q4 ile Q5 gereğince $\overline{n + 1}^{\mathfrak{M}} = \bar{n}^{\mathfrak{M}} +^{\mathfrak{M}} \bar{1}^{\mathfrak{M}}$.
3. Evet: $S^{\mathfrak{M}}(x) = x +^{\mathfrak{M}} \bar{1}^{\mathfrak{M}}$.
:::

## Alıştırmalar

::: solution exr:ginc-is-sigma-one
1. $\Sigma_1$.
2. $\Sigma_1$ değildir, çünkü sınırlı $\forall$ başta gelir. Sınırlı $\forall z < y \, \exists u < S(y) \, (u + z = y)$ formülüne, dolayısıyla bir $\Sigma_1$ formülüne denktir.
3. $\Sigma_1$ değildir; $\forall u \, \neg (u \cdot u = x)$ $\Pi_1$ formülüne denktir. $u \geq 1$ için $u \leq u \cdot u$ olduğundan, sınırlı $\forall u < S(x) \, \neg (u \cdot u = x)$ formülüne de denktir.
4. $\mathfrak{N}$ içinde her $x$ için doğrudur, bu yüzden yazıldığı hâliyle $\Sigma_1$ olmasa da $x = x$ formülüne denktir.
:::

::: solution exr:ginc-composite
$\gamma(x)$, $\exists y < x \, \exists z < x \, (\bar{1} < y \wedge \bar{1} < z \wedge x = y \cdot z)$ olsun; $y, z > 1$ olan bir $x = yz$ çarpanlamasında $y, z < x$ olur. Formül sınırlıdır, dolayısıyla $\Sigma_1$'dir. Her iki cümle de sınırlıdır ve @prop:pa-delta-zero-absolute ile karara bağlanır: $\gamma(\overline{91})$ doğrudur, çünkü $91 = 7 \cdot 13$; $\gamma(\overline{13})$ yanlıştır, çünkü $13$ asaldır.
:::

::: solution exr:ginc-two-plus-two
$\bar{2} + \bar{2} = \bar{2} + S(\bar{1}) = S(\bar{2} + \bar{1})$ (Q5), $= S(S(\bar{2} + 0))$ (Q5), $= S(S(\bar{2}))$ (Q4). Son terim $\bar{4}$ sayı terimidir.
:::

::: solution exr:ginc-search
$\pi(x, y) = T(x + y) + y$ olduğundan $0$'dan $5$'e kadar olan kodlar $x + y \leq 2$ olan ikililerdir ve $6$, çarpımı $0$ olan $(3, 0)$'dır. $7$ kodu $(2, 1)$'dir ve bu çalışır. Böylece `Search`, `TestSearch` testinin kontrol ettiği gibi $(2, 1)$'i $z = 7$ için bulur. Diğer çözüm $(1, 2)$'nin kodu $8$'dir.
:::

::: solution exr:ginc-factorial
$\mathrm{Fact}(x, y)$ şu formül olsun:
$$ \exists c \, \exists d \, \bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \, \exists u < S(c) \, \exists v < S(c) \, (B(c, d, i, u) \wedge B(c, d, S(i), v) \wedge v = u \cdot S(i)) \wedge B(c, d, x, y) \bigr) . $$
Bu formül, $c$ ve $d$'nin $1$ ile başlayan, her adımda $i + 1$ ile çarpan ve $x$ yerinde $y$ ile biten bir diziyi kodladığını söyler; böyle bir dizi $0!, 1!, \dots, x!$ dizisidir. @thm:inc-beta gereğince dizinin bir kodu vardır. $\beta(c, d, i) \leq c$ olduğundan $S(c)$ sınırları doğrudur.
:::

::: solution exr:ginc-q-theorems-ce
$\mathsf{Q}$'nun sekiz aksiyomu vardır, bu yüzden teoremleri @thm:cenum-theories gereğince h.s.'dir. $\mathfrak{N} \models \mathsf{Q}$ olduğundan @thm:ginc-undecidable teoreminin 1. maddesi gereğince karar verilebilir değildir. Çürütülen cümleler, teoremlerin $\sigma \mapsto \neg \sigma$ altındaki ters görüntüsünü oluşturur, bu yüzden h.s.'dir. Karar verilebilir değildir, çünkü ancak ve ancak $\mathsf{Q}$, $\neg \sigma$ cümlesini çürütüyorsa $\mathsf{Q} \vdash \sigma$ olur.
:::

::: solution exr:ginc-pi-one
$S(a) = a$ ve $S(b) = b$ olsun. $y \in \mathbb{N}$ için $a + y = a$ ve $b + y = b$ olsun; her $x$ için $x + a = b$ ve $x + b = a$ olsun. $x \cdot 0 = 0$, $y \neq 0$ için $a \cdot y = b$ ve $b \cdot y = a$, $0 \cdot a = 0 \cdot b = 0$, ve $n \geq 1$ için $n \cdot a = a$, $n \cdot b = b$ olsun. $<$ bağıntısını Q8 ile tanımlayın. $\mathbb{N}$ üzerinde işlemler olağan işlemlerdir.

$a$ ve $b$, $S$ altında sabit olduğundan Q1, Q2 ve Q3 sağlanır. $y = a$ ile Q5 için iki taraf da $b$'dir, çünkü $S(b) = b$; $y = b$ ile ikisi de $a$'dır. $y = a$ ile Q7 için: $x = n \geq 1$ ise $n \cdot a + n = a + n = a$; $x = a$ ise $a \cdot a + a = b + a = b = a \cdot a$; $x = b$ ise $b \cdot a + b = a + b = a = b \cdot a$. $y = b$ ve $y \in \mathbb{N}$ durumları benzerdir. Demek ki bu bir $\mathsf{Q}$ modelidir ve içinde $\bar{0} + a = b \neq a$.
:::

::: solution exr:ginc-presburger-fails
@prop:ginc-graph noktasında bozulur. Çarpma olmadan bir $\beta$ fonksiyonu yoktur, bu yüzden toplamaya ait hiçbir formül bir çalışmanın tamamından söz edemez. O zaman @thm:ginc-ce-sigma-one ve @prop:ginc-rosser için bir başlangıç noktası kalmaz. Gerçekte $(\mathbb{N}, +)$ içinde tanımlanabilen her küme sonunda periyodiktir (@prop:dfn-presburger-periodic). Yani $K$, $A$ ve $B$ kümeleri ve kareler orada tanımlanamaz.
:::

::: solution exr:ginc-self-inconsistent
$T$ tutarsız olsaydı $\mathsf{PA} \vdash \mathrm{Con}_{\mathsf{PA}}$ olurdu; $\mathfrak{N} \models \mathsf{PA}$ olduğundan bu @thm:inc-second ile çelişir. $\mathsf{PA}$'dan her türetim $T$'den bir türetimdir ve $\mathsf{PA}$ bunu kodlar hakkında ispatlar, dolayısıyla $\mathsf{PA} \vdash \neg \mathrm{Con}_{\mathsf{PA}} \to \neg \mathrm{Con}_T$. Buradan $T \vdash \neg \mathrm{Con}_T$. Son olarak $\mathrm{Con}_{\mathsf{PA}}$ doğrudur, bu yüzden $\mathfrak{N} \not\models T$.
:::

::: solution exr:ginc-lob-cases
$\bar{0} = \bar{0}$ için evet, çünkü $T$ bunu ispatlar. $\bot$ için $\Box \bot \to \bot$ ifadesi $\mathrm{Con}_T$'dir ve @thm:ginc-lob $T \vdash \bot$ sonucunu verirdi. $\mathrm{Con}_T$ için teorem $T \vdash \mathrm{Con}_T$ sonucunu verirdi ve bu @thm:inc-second ile çelişir. Yani yalnızca ilki.
:::

::: solution exr:ginc-graph-sigma-one
$f$ bir $P$ programıyla hesaplanıyorsa $\mathrm{Graph}_P$ onun grafiğini tanımlar (@prop:ginc-graph). Tersine, bir $\Sigma_1$ grafik @thm:ginc-ce-sigma-one gereğince h.s.'dir. O zaman $f$ hesaplanabilirdir: $x$ girdisinde grafiği listeleyin ve $(x, y)$ listelenen ilk $y$'yi çıktı olarak verin. Tam bir hesaplanabilir $f$ için grafik karar verilebilirdir: $f(x)$'i hesaplayın ve $y$ ile karşılaştırın. Karar verilebilir bir grafik h.s.'dir, dolayısıyla $f$ hesaplanabilirdir.
:::

::: solution exr:ginc-represented-computable
$\psi$, $f$'yi temsil etsin. $n$ girdisinde, $\psi(\bar{n}, \bar{m})$ cümlesi ortaya çıkana kadar $\mathsf{Q}$'nun teoremlerini listeleyin (@thm:cenum-theories) ve $m$'yi çıktı olarak verin. $m = f(n)$ için ortaya çıkar. Bir $m \neq f(n)$ için ortaya çıksaydı $\mathsf{Q} \vdash \bar{m} = \overline{f(n)}$ olurdu, oysa @prop:pa-numerals gereğince $\mathsf{Q} \vdash \bar{m} \neq \overline{f(n)}$. $\mathfrak{N} \models \mathsf{Q}$ olduğundan bu imkânsızdır.
:::

::: solution exr:ginc-productive
Küme @thm:cenum-theories gereğince h.s.'dir, bu yüzden bir $i$ indisi vardır. $T$, her $e \in K$ için $\kappa(\bar{e})$'yi ispatlar ve yalnızca doğru cümleleri ispatlar, dolayısıyla $W_i \subseteq \overline{K}$. $i \in W_i$ olsaydı $\varphi_i(i)$ tanımlı olurdu, yani $i \in K$ olurdu ve bu bir çelişkidir. Yani $i \notin W_i$ ve dolayısıyla $i \notin K$. Böylece $\neg \kappa(\bar{i})$ doğrudur ve $T$ onu ispatlamaz.
:::

::: solution exr:ginc-lob-from-second
$T' = T + \neg \varphi$ olsun. $T \nvdash \varphi$ olduğundan tutarlıdır ve karar verilebilir aksiyomları vardır. Varsayımdan, $T' \vdash \neg \varphi$ olduğu için $T' \vdash \neg \Box \varphi$. Biçimselleştirilmiş çıkarım teoremiyle $T' \vdash \mathrm{Con}_{T'}$. Bu, $T'$ için @thm:inc-second ile çelişir.
:::

::: solution exr:ginc-godel1931
$\mathrm{Prf}_T$ formülünü @prop:ginc-derivability içindeki gibi alın ve $\theta(x, y, w)$, @thm:ginc-representability ispatının çıktı $\bar{1}$ ile onun için kurduğu sınırlı formül olsun. O zaman $\Box G$, $\psi$'nin ilk bileşeni olan $\sigma = \exists x \, \exists w \, \theta(x, \overline{\ulcorner G \urcorner}, w)$ $\Sigma_1$ cümlesini gerektirir. $\sigma$ doğruysa bir $x$, $G$'nin bir türetimini kodlar. Şimdi $T \vdash \neg G$ olsun. O zaman $T \vdash \Box G$, dolayısıyla $T \vdash \sigma$ ve varsayım gereğince $\sigma$ doğrudur. Yani $T \vdash G$ ve $T$ tutarsızdır, bu yüzden yanlış olan $\bar{0} = \bar{1}$ $\Sigma_1$ cümlesini ispatlar.

Bu ispatın kullandığı cümleler için varsayım daha zayıftır. $T$, $\omega$-tutarlı olsun ve $\theta$ sınırlı olmak üzere yanlış bir $\exists x \, \exists w \, \theta(x, w)$ cümlesini ispatlasın. $x \sqsubseteq v$ için $\exists u \, (x + u = v)$ yazın ve $\varphi(v) = \exists x \, \exists w \, (x \sqsubseteq v \wedge w \preceq v \wedge \theta(x, w))$ olsun. O zaman $v = x + w$ ile $T \vdash \exists v \, \varphi(v)$. @lem:ginc-order içindeki gibi $\mathsf{Q}$, $x \sqsubseteq \bar{n}$ ve $w \preceq \bar{n}$ olduğunda $x$ ve $w$'nin $j, k \leq n$ olmak üzere $\bar{j}, \bar{k}$ sayı terimleri olduğunu ispatlar. Her $\theta(\bar{j}, \bar{k})$ yanlış ve sınırlıdır, bu yüzden her $n$ için $\mathsf{Q} \vdash \neg \varphi(\bar{n})$ ve $T$, $\omega$-tutarlı değildir.

@exr:ginc-self-inconsistent gereğince tutarlı olan $T = \mathsf{PA} + \neg \mathrm{Con}_{\mathsf{PA}}$ için, $\theta(w)$, $w$'nin $\mathsf{PA}$'dan $\bot$ cümlesinin bir türetimini kodladığını söylesin. O zaman $T \vdash \exists w \, \theta(w)$. $\mathsf{PA}$ tutarlı olduğundan her $\theta(\bar{n})$ yanlıştır ve $T \vdash \neg \theta(\bar{n})$.
:::

::: solution exr:ginc-tennenbaum1959
$q_0, q_1, \dots$, $\mathbb{Q}$'yu tekrarsız ve hesaplanabilir biçimde listelesin ve $\zeta(z)$, $z \geq 0$ için $2z$, $z < 0$ için $-2z - 1$ olsun. $2n$ sayısı standart $n$'yi, $2 \pi(i, \zeta(z)) + 1$ sayısı ise $q_i$ noktasındaki $\mathbb{Z}$ kopyasının $z$ elemanını temsil eder. Çift sayıları $n$'ye göre sıralayın ve tek sayıların altına koyun. $q_i < q_{i'}$ ya da $i = i'$ ve $z < z'$ olduğunda $(i, z)$ ikilisini $(i', z')$ ikilisinin altına koyun. Her karşılaştırma iki sayıyı çözer ve rasyonel sayıları karşılaştırır, bu yüzden sıralama hesaplanabilirdir. Sıra tipi, $\mathbb{N}$'yi izleyen $\mathbb{Q}$ tane $\mathbb{Z}$ kopyasıdır.
:::

::: solution exr:ginc-compute
1. Formüllerde $76$, $115$ ve $78$ tane $B$ atomu vardır ve üçü de $\Sigma_1$'dir.
2. $(2, 1)$ üzerinde çalışmalar $t = 11$, $21$ ve $8$ adım sürer. $d$ sayıları $81$, $222$ ve $55$ basamaklıdır, $c$ sayıları ise $4891$, $29\,518$ ve $2505$ basamaklıdır.
3. `TestFormula` testinin doğruladığı gibi, bütün kontroller geçer.
:::

::: solution exr:ginc-lean-beta
```lean
example : Nat.beta (Nat.unbeta [2, 7, 1]) 1 = 7 := by
  have := Nat.beta_unbeta_coe [2, 7, 1] ⟨1, by decide⟩
  simpa using this
```

`Nat.unbeta`, @alg:ginc-witness algoritmasının 2. adımını yürütür: bir listenin kodunu bulur. Mathlib $(c, d)$ ikilisini tek bir sayıya paketler.
:::
