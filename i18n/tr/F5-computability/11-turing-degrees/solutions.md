---
title: Çözümler
source: content/F5-computability/11-turing-degrees/solutions.md
source_hash: "2e5e0d88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tdeg-m-degrees
1. Evet. İki küme de karar verilebilir ve hiçbiri $\emptyset$ ya da $\mathbb{N}$ değildir, bu yüzden @prop:tdeg-m-order önermesinin 3. maddesi iki yönde de bir indirgeme verir.
2. Hayır. $x \mapsto 2x + 1$ ile $\overline{K} \le_m K \oplus \overline{K}$ olur, bu yüzden @prop:cenum-union gereğince $\overline{K}$ h.s. olurdu.
3. İndirgeme için $B$'nin bir $b$ elemanı ve $B$'de olmayan bir $c$ sayısı gerekir. $B = \emptyset$ için $b$ yoktur, $B = \mathbb{N}$ için de $c$ yoktur.
:::

::: answer chk:tdeg-creative
1. Hiçbiri. Üretken bir küme h.s. değildir, iki küme ise h.s.'dir.
2. $p(e) \in \mathrm{Thm}_T$ durumunda: o zaman $d \in B$ olur, bu yüzden $T$, $\alpha(\bar{d})$'nin yanında $\neg \alpha(\bar{d})$'yi de ispatlar.
3. Her $W_{g^k(e)}$, $Y$'nin içindedir, bu yüzden $p(g^k(e))$, $W_{g^k(e)}$'nin dışındadır ve bu küme her $j < k$ için $p(g^j(e))$'yi içerir.
:::

::: answer chk:tdeg-myhill
1. $h(2n) = 2n + 1$ ve $h(2n + 1) = 2n$.
2. $x_0, x_1, \dots$ zincirinin tekrar etmediğinin ispatı bunu kullanır. Bu olmadan zincir, $h$'nin görüntü kümesi içinde bir döngüde dönebilir ve adım hiç bitmez.
3. Hayır, çünkü hesaplanabilir bir izomorfizma, $\{ 0 \}$ kümesini $\{ 0, 1 \}$ kümesinin üzerine gönderen bir birebir örten fonksiyondur ve tek elemanlı bir kümeden iki elemanlı bir kümeye birebir örten fonksiyon yoktur.
:::

::: answer chk:tdeg-simple
1. Hayır: tümleyeni sonludur.
2. Çubuk $2e = 4$'tedir ve $e = 2$ yalnızca $4$'ün üstünde bir sayı verebilir. $4$'ün üstündeki en küçük çift sayı $6$'dır.
3. Evet. $S \cup F$ h.s.'dir, tümleyeni $\overline{S} \setminus F$ sonsuzdur ve her sonsuz $W_e$, $S$ ile kesiştiği için $S \cup F$ ile de kesişir.
:::

::: answer chk:tdeg-degrees
1. Evet: $K$ için bir kâhinli program aynı soruyu $\overline{K}$'ya sorar ve cevabı tersine çevirir, ters yönde de aynıdır. Hayır: $K$ ve $\overline{K}$, @sec:tdeg-m-degrees kısmında gösterildiği gibi m-karşılaştırılamazdır.
2. $1 - y$ değeri yalnızca $y \le 1$ için bir bittir. Adım 2'nin kuralı her $y$ için $y$'den farklı bir bit verir.
3. İspat bunu göstermez. Her bit $\emptyset'$ kümesinin bir cevabıyla belirlenir ve h.s. bir inşa $\emptyset'$ kümesine soramaz. @sec:tdeg-friedberg-muchnik bu sorunu çözer.
:::

::: answer chk:tdeg-friedberg-muchnik
1. @alg:tdeg-friedberg-muchnik algoritmasının 3. adımı, daha düşük gereksinimlerin çalışmalarına bakmaz. $R_0$, $R_1$'in $4$ kısıtının altına $1$ koydu, bu yüzden $R_1$'in çalışması değişebilirdi ve kural $R_1$'i her durumda sıfırlar.
2. $R_i$'nin kendi kümesini okuyan bir $R_j$ gereksiniminin $r_j$ kısıtının altındaki bir tanık, kümeye girdiğinde $R_j$'nin çalışmasını değiştirebilir. Taze bir tanık her kısıtın üstündedir ve başka hiçbir gereksinim onu tutmaz.
3. $R_0$. Daha yüksek öncelikli bir gereksinim yoktur, bu yüzden hiçbir şey onu sıfırlamaz.
:::

::: answer chk:tdeg-structure
1. Evet, $\mathbf{0} < \mathbf{a}$ ile @thm:tdeg-sacks gereğince.
2. Hayır. $\mathbf{a} = \mathbf{0}'$ ise $\mathbf{b} \le \mathbf{0}'$ olan h.s. derece ikisinin de altındadır ve $\mathbf{b} > \mathbf{0}$ olur.
3. Evet, $\mathbf{b} = \mathbf{0}'$ ile bölme teoremi gereğince. İki parça da $\mathbf{0}'$'ın kesin olarak altındadır: bir parça $\mathbf{0}'$ olsaydı öbürü onun altında olurdu ve karşılaştırılabilir olurlardı.
:::

## Alıştırmalar

::: solution exr:tdeg-antisymmetric
Hayır. $f(0) = 1$, $f(1) = 0$ ve $x \ge 2$ için $f(x) = x$ olsun. O zaman $f$ birebirdir ve $\{ 0 \}$ kümesini $\{ 1 \}$ kümesine, $\{ 1 \}$ kümesini de $\{ 0 \}$ kümesine indirger. Kümeler farklıdır. Yani $\le_m$ yalnızca bir ön sıralamadır ve m-dereceleri sınıflardır.
:::

::: solution exr:tdeg-k-join
$x \mapsto 2x$, $K$'yı $K \oplus K$'ya indirger. @prop:tdeg-m-order önermesinin 2. maddesinda $f = g$ özdeşlik fonksiyonu alınırsa $h(2x) = h(2x + 1) = x$ elde edilir, bu da $K \oplus K$'nın $K$'ya bir indirgemesidir. Sonra $x \mapsto 2x + 1$, $\overline{K}$'yı $K \oplus \overline{K}$'ya indirger, bu yüzden bu küme @prop:cenum-union ve @prop:cenum-k-ce gereğince h.s. değildir. Ayrıca $x \mapsto 2x$, $\overline{K}$'yı $K \oplus \overline{K}$'nın tümleyenine indirger, bu yüzden tümleyen de h.s. değildir.
:::

::: solution exr:tdeg-finite-simple
İki durumda da hayır. $S$ karar verilebilirse $\overline{S}$ h.s.'dir (@thm:cenum-complement). $\overline{S}$ ayrıca sonsuzsa, $\overline{S}$ içinde sonsuz bir h.s. küme olur. Sonlu bir küme karar verilebilirdir.
:::

::: solution exr:tdeg-zero-degree
Karar verilebilir bir küme için kâhinli bir program kâhinini yok sayabilir, bu yüzden karar verilebilir bir küme her kümeye $\le_T$ ilişkisindedir. Üç küme de karar verilebilirdir, bu yüzden her biri $\equiv_T \emptyset$ olur ve $\mathbf{0}$ içinde yer alır. Onların m-dereceleri, @prop:tdeg-m-order önermesinin 3. maddesi gereğince $\{ \emptyset \}$, $\{ \mathbb{N} \}$ ve üçüncü bir derecedir.
:::

::: solution exr:tdeg-m-not-one
$f(0) = 0$ ve $x \ne 0$ için $f(x) = 2$ fonksiyonu $\{ 0 \}$ kümesini $\{ 0, 1 \}$ kümesine indirger. $g(0) = g(1) = 0$ ve $x \ge 2$ için $g(x) = 1$ fonksiyonu $\{ 0, 1 \}$ kümesini $\{ 0 \}$ kümesine indirger. $\{ 0, 1 \}$ kümesinin $\{ 0 \}$ kümesine bir bir-bir indirgemesi, $0$ ve $1$'i $\{ 0 \}$'ın iki farklı elemanına gönderirdi.
:::

::: solution exr:tdeg-diagonal-creative
$D = \{ e : \varphi_e(e) = 0 \}$ olsun. Bu küme h.s.'dir: $P_e$ programını $e$ üzerinde çalıştırın ve $0$ çıktısını bekleyin. s-m-n teoremi gereğince, her girdide $P_e$ programını $e$ üzerinde çalıştırıp sonra $0$ çıktısı veren $P_{g(e)}$ için tam hesaplanabilir bir $g$ vardır. O zaman $\varphi_{g(e)}(g(e)) = 0 \iff e \in K$ olur, yani $K \le_m D$. @prop:tdeg-k-creative önermesinin 2. maddesi $D$'yi yaratıcı yapar.
:::

::: solution exr:tdeg-productive
@prop:tdeg-k-creative önermesinin 1. maddesi gereğince $\overline{K}$ üretkendir. s-m-n teoremi ile, her girdide $P_e$ programını $e$ üzerinde çalıştıran $P_{g(e)}$ için $g$ alın. O zaman $e \in K$ ise $W_{g(e)} = \mathbb{N}$, değilse $W_{g(e)} = \emptyset$ olur, bu yüzden $g$, $\overline{K}$'yı $E$'ye indirger. $P_{h(e)}$, $x$ girdisinde $P_e$ programını $e$ üzerinde $x$ adım çalıştıran, çalışma durmuşsa döngüye giren, durmamışsa duran bir program olacak biçimde $h$ alın. $e \notin K$ ise $\varphi_{h(e)}$ tamdır. $P_e$, $e$ üzerinde $t$ adımda duruyorsa, $x \ge t$ için $\varphi_{h(e)}(x)$ tanımsızdır. Yani $h$, $\overline{K}$'yı $\mathrm{Tot}$'a indirger. @prop:tdeg-k-creative önermesinin 2. maddesi ispatı tamamlar.
:::

::: solution exr:tdeg-join-lub
$A \le_T A \oplus B$: $x \in A$ olup olmadığına karar vermek için $2x$ hakkında sorun. Aynı biçimde $2x + 1$ ile $B \le_T A \oplus B$ olur. $A, B \le_T C$ olsun. $C$ kâhini ile $z \in A \oplus B$ olup olmadığına karar vermek için $z = 2x$ ya da $z = 2x + 1$ yazın ve $A$ ya da $B$ için kâhinli programı $x$ üzerinde çalıştırın. Böylece $A \oplus B \le_T C$ olur. Bu aynı zamanda $\deg(A) \vee \deg(B)$ değerinin, $A$ ve $B$'nin kendi derecelerinden seçimine bağlı olmadığını gösterir.
:::

::: solution exr:tdeg-simple-intersection
$S_1 \cap S_2$ h.s.'dir: iki kümeyi de listeleyin ve her sayıyı iki listede de göründüğünde alın. Tümleyeni $\overline{S_1}$'yi içerir, bu yüzden sonsuzdur. $W_e$ sonsuz olsun. $W_e \cap S_1$ sonlu bir $F$ kümesi olsaydı, $W_e \setminus F$, $\overline{S_1}$ içinde sonsuz bir h.s. küme olurdu. Demek ki $W_e \cap S_1$ sonsuz bir h.s. kümedir ve $S_2$ ile kesişir. Dolayısıyla $W_e$, $S_1 \cap S_2$ ile kesişir.
:::

::: solution exr:tdeg-above-uncountable
$\mathbf{a} = \deg(A)$ olsun. Her $X \subseteq \mathbb{N}$ için $A \le_T A \oplus X$ olur, bu yüzden $\deg(A \oplus X) \ge \mathbf{a}$. Ayrıca $X \le_T A \oplus X$. Yani @prop:tdeg-uncountable gereğince her $\mathbf{d}$ derecesi yalnızca sayılabilir çoklukta $X$ için $\deg(A \oplus X)$ olur. $\mathbf{a}$'nın üstünde yalnızca sayılabilir çoklukta derece olsaydı, bütün $X$'lerin kümesi sayılabilir kümelerin sayılabilir bir birleşimi olurdu. Bu, @thm:cantor-power-set ve @prop:card-countable-union ile çelişir.
:::

::: solution exr:tdeg-injury-bound
$R_i$ her tanıkla en çok bir kez harekete geçer. Yeni bir tanığı ancak bir sıfırlamadan sonra alır ve bu yalnızca $j < i$ olan bir $R_j$ harekete geçtiğinde olur. Tümevarımla her $i$ için $R_i$'nin en çok $2^i$ kez harekete geçtiğini gösteririz. $i \ge 0$ olsun ve bunun her $j < i$ için geçerli olduğunu varsayalım. O zaman $R_i$'nin en çok $1 + \sum_{j < i} 2^j = 2^i$ tanığı vardır, bu yüzden en çok $2^i$ kez harekete geçer. $i = 0$ için toplam boştur ve $R_0$ en çok bir kez harekete geçer. @sec:tdeg-friedberg-muchnik kısmındaki çalışmada $R_0, \dots, R_3$ sırasıyla $1$, $2$, $3$ ve $2$ kez harekete geçer.
:::

::: solution exr:tdeg-independent
$R_n$ gereksinimlerini kullanın: $\chi_{A_i} \ne \varphi^{A_j}_e$, burada $n$, $i \ne j$ olan $(i, j, e)$ üçlüsünü eşleme fonksiyonuyla (@alg:rgm-pair) kodlar. Her $k$ için bir $\sigma_k$ dizgisi tutun; hepsi boş başlar ve her adımda yalnızca sonlu çoklukta dizgi boş değildir. $n$. adımda $x = |\sigma_i|$ olsun ve $\emptyset'$ kümesine, $\sigma_j$'yi genişleten bir $\tau'$ için $\varphi^{\tau'}_e(x)$ değerinin tanımlı olup olmadığını sorun. Sonra $\sigma_i$ kendi dizgisi, $\sigma_j$ öbür dizgi olmak üzere @alg:tdeg-kleene-post algoritmasındaki gibi davranın. Her $i$, sonsuz çoklukta gereksinimin kendi indisidir, bu yüzden $\sigma_i$ durmadan uzar. @thm:tdeg-kleene-post teoreminin ispatı, $R_n$'nin sağlandığını ve her $A_i \le_T \emptyset'$ olduğunu gösterir.
:::

::: solution exr:tdeg-relative
$A_0$ ve $B_0$'ı @alg:tdeg-kleene-post algoritmasındaki gibi kurun, ama rakipler $\varphi^{C \oplus \tau}_e$ olsun. Böyle bir çalışmada $2z$ hakkındaki bir soru $C$'nin cevabını, $2z + 1$ hakkındaki bir soru $\tau(z)$'yi alır. Adım 1'deki soru artık $\exists \tau' \, \exists t \, D$ biçimindedir ve $D$, $C$'ye göre karar verilebilirdir. Yani bu soruların kümesi $C$'ye göre h.s.'dir ve $C'$, @thm:ahier-jump teoreminin 3. maddesi gereğince onu cevaplar. $A = C \oplus A_0$ ve $B = C \oplus B_0$ olsun. O zaman $C \le_T A \le_T C'$ ve $C \le_T B \le_T C'$ olur. $A \le_T B$ olsaydı, bir $e$ için $\chi_{A_0} = \varphi^{C \oplus B_0}_e$ olurdu, bu da $e$ için olan gereksinimle çelişir. $B \le_T A$ durumu aynıdır.
:::

::: solution exr:tdeg-effective-inseparable
s-m-n teoremi ile, $x$ girdisinde $W_a$ ve $W_b$'yi sırayla listeleyip $x$'i bekleyen $P_{q(a, b)}$ için tam hesaplanabilir bir $q$ vardır. $x$ önce $W_a$'da görünürse $1$, önce $W_b$'de görünürse $0$ çıktısı verir. $d = q(a, b)$ olsun. $d$ önce $W_a$'da görünürse $\varphi_d(d) = 1$ olur, bu yüzden $d \in B \subseteq W_b$ olur ve bu $W_a \cap W_b = \emptyset$ ile çelişir. $d$ önce $W_b$'de görünürse $\varphi_d(d) = 0$ olur, bu yüzden $d \in A \subseteq W_a$ olur, yine çelişki. Demek ki $d \notin W_a \cup W_b$. Karar verilebilir bir $D$ kümesi için $A \subseteq D$ ve $B \cap D = \emptyset$ olsaydı, $W_a = D$ ve $W_b = \overline{D}$ alın (@thm:cenum-complement). O zaman $q(a, b) \notin D \cup \overline{D} = \mathbb{N}$ olurdu, bu yanlıştır.
:::

::: solution exr:tdeg-post1944
$S$ hiperbasit olsun. $\overline{S}$ içinde sonsuz bir h.s. $W_e$ kümesi olduğunu varsayalım. $D_n$, $W_e$ listesindeki $n$. sayıyı içersin. Bu tek elemanlı kümeler ayrıktır, $n$'den hesaplanabilirdir ve hepsi $\overline{S}$ ile kesişir, bu imkânsızdır. Yani $S$ basittir. Post, $K$'nın hiperbasit bir kümeye doğruluk tablosuyla indirgenemeyeceğini gösterdi, bu yüzden hiperbasit bir küme tt-tam değildir. Turing indirgemeleri açık bırakıldı.
:::

::: solution exr:tdeg-friedberg1957
Friedberg de her gereksinime her seferinde bir tanık verir ve gereksinimleri indislerine göre sıralar. Geçerli kâhinle bir çalışma $0$ çıktısı verdiğinde tanık kümeye girer. Daha düşük öncelikli gereksinimler sonra, çalışmanın sorduğu sayıların üstünde yeni tanıklar alır, böylece çalışma korunur. Bu, [@soare1987] kaynağının modern biçimini izleyen @alg:tdeg-friedberg-muchnik algoritmasıdır.
:::

::: solution exr:tdeg-compute
1. $74$ eylem vardır ve sonuncusu $100$. aşamada $R_{99}$ tarafından, $107$ tanığı ve $108$ kullanımıyla yapılır. Hiçbir gereksinim zarar görmez. $R_i$'nin her eylemi, $R_i$'nin bir tanığı olduğu ilk aşama olan $i + 1$. aşamada gelir ve Go testi bunu kontrol eder. Yani eylemler öncelik sırasıyla gelir ve hiçbir gereksinim daha düşük biri harekete geçtikten sonra harekete geçmez.
2. $78$ eylem vardır. `Wait`, ancak kâhini $y \ge x$ olan bir eleman alınca $0$ çıktısı verir, bu yüzden $R_0$ ve $R_1$ geç harekete geçer. @sec:tdeg-friedberg-muchnik kısmındaki gibi $R_1$ bir kez, $R_2$ iki kez ve $R_3$ bir kez zarar görür.
:::

::: solution exr:tdeg-lean
```lean
open Computability in
example (f g : ℕ →. ℕ) (hf : Partrec f) (hg : Partrec g) : f ≡ᵀ g :=
  ⟨partrec_iff_forall_turingReducible.mp hf g, partrec_iff_forall_turingReducible.mp hg f⟩
```

`partrec_iff_forall_turingReducible` şunu söyler: $f$ ancak ve ancak her $g$ için $f \le_T g$ ise kısmi özyinelemelidir. `TuringEquivalent`, $f \le_T g$ ve $g \le_T f$ ilişkisidir, bu yüzden iki indirgemeden oluşan çift bunu ispatlar. Yani bütün kısmi özyinelemeli fonksiyonlar tek bir `TuringDegree` içinde yer alır ve bu, en küçük derece olan $\mathbf{0}$'dır.
:::
