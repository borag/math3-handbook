---
title: Modül kategorilerinin denklikleri
source: content/A6-modules/14-morita-equivalence/02-mrt-equivalences.md
source_hash: "c6393040"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:mrt-matrix, $M \mapsto M^n$ ve $N \mapsto E_{11}N$ biçiminde, doğal izomorfizma farkıyla birbirinin tersi olan iki geçiş verir.

## Morita denkliği

$R\text{-Mod}$, sol $R$-modüllerinin kategorisini göstersin. Bir $F \colon R\text{-Mod} \to S\text{-Mod}$ funktörü, bütün $f, g \colon M \to M'$ için $F(f + g) = F(f) + F(g)$ ise toplamsaldır.

::: definition def:mrt-equivalence (Morita denkliği)
Toplamsal $F \colon R\text{-Mod} \to S\text{-Mod}$ ve $G \colon S\text{-Mod} \to R\text{-Mod}$ funktörleri ile $\eta \colon 1 \to GF$ ve $\varepsilon \colon FG \to 1$ doğal izomorfizmaları varsa $R$ ve $S$ halkaları **Morita denk** (Morita equivalent) halkalardır. O zaman $F$ ve $G$ birer denkliktir. Değişmeli bir $k$ halkası üzerindeki cebirler için, $F$ ve $G$ her dönüşüm kümesi üzerinde $k$-doğrusal seçilebiliyorsa halkalar $k$ üzerinde Morita denktir. Bunu $R \sim S$ ile yazarız.
:::

::: lean def:mrt-equivalence
:::

İzomorf halkalar Morita denktir. @thm:mrt-matrix gereğince $R$ ile $M_n(R)$ de Morita denktir. Doğal izomorfizmaların bileşkesi de doğal izomorfizma olduğu için bu bağıntı yansıyan, simetrik ve geçişkendir.

Bir $F$, $G$, $\eta$, $\varepsilon$ denkliği seçin. $f \colon M \to M'$ için $\eta$'nın doğallığı $GF(f) = \eta_{M'} f \eta_M^{-1}$ olduğunu söyler. Bu yüzden $F(f) = 0$ ise $f = 0$ olur ve $F$ her dönüşüm kümesi üzerinde birebirdir. $h \colon FM \to FM'$ için $f = \eta_{M'}^{-1}G(h)\eta_M$ alın. O zaman $GF(f) = G(h)$ olur. $G$ de aynı nedenle, bu kez $\varepsilon$ ile, dönüşümler üzerinde birebirdir. Dolayısıyla $F(f) = h$ olur. Böylece $F$ tam sadıktır: toplamsal olan $\operatorname{Hom}_R(M, M') \to \operatorname{Hom}_S(FM, FM')$ birebir örten eşlemelerini verir. Her $S$-modülü $N$, $\varepsilon_N$ ile $F(GN)$'ye izomorftur.

## Bir denklik neyi korur

Her $F$ denkliği, özelliği taşıyan modülleri özelliği taşıyan modüllere götürüyorsa, modüllerin bir özelliği Morita değişmezidir.

::: theorem thm:mrt-keeps (Denklikler modül teorisini korur) {lean="none: this library has stated only part 1, on injective and surjective maps"}
$F \colon R\text{-Mod} \to S\text{-Mod}$, yukarıdaki gibi $G$, $\eta$, $\varepsilon$ ile bir denklik olsun ve $f \colon M \to M'$ $R$-doğrusal olsun.

1. $f$, ancak ve ancak $F(f)$ birebir ise birebirdir; $f$, ancak ve ancak $F(f)$ örten ise örtendir.
2. $F$, $M$'nin alt modüllerinden $FM$'nin alt modüllerine, içermeleri koruyan bir birebir örten eşleme verir.
3. $M$, ancak ve ancak $FM$ basit, yarı basit, Noether ya da Artin modülü ise aynı özelliği taşır. Ayrıca $M$ ile $FM$'nin uzunluğu aynıdır.
4. $M$, ancak ve ancak $FM$ sonlu üreteçli, projektif ya da injektif ise aynı özelliği taşır.
5. $F(M_1 \oplus M_2) \cong FM_1 \oplus FM_2$ olur ve $M$, ancak ve ancak $FM$ ayrışmaz ise ayrışmazdır.
:::

::: proof
Her maddede “$M$ özelliği taşıyorsa $FM$ de taşır” yönünü her denklik için ispatlamak yeter. Bu yön $G$'ye uygulandığında, $M \cong GFM$ ile birlikte karşıt yönü verir.

1. Bir $f$ dönüşümü, ancak ve ancak bütün $a \colon U \to M$ dönüşümleri için $fa = 0$ eşitliğinden $a = 0$ çıkıyorsa birebirdir. Bu denkliğin karşıt yönü için $U = \ker f$ alın. $F$ tam olduğu ve $\varepsilon_V$ izomorfizma olduğu için her $b \colon V \to FM$, bir $a \colon GV \to M$ ile $F(a)\varepsilon_V^{-1}$ biçimindedir. O zaman $F(f)b = 0$ ise $F(fa) = 0$ olur, dolayısıyla $fa = 0$, $a = 0$ ve $b = 0$ çıkar. Böylece $F(f)$ birebirdir. Örtenlik için aynı yolla, $a \colon M' \to U$ dönüşümleri için $af = 0 \Rightarrow a = 0$ koşulunu ve $U = \operatorname{coker} f$ seçimini kullanın.

2. $L \subseteq M$ alt modülünü $F(\iota_L)$'nin görüntüsüne gönderin; burada $\iota_L$ içerme dönüşümüdür ve $F(\iota_L)$, madde 1 gereğince birebirdir. $L \subseteq L'$ ise $\iota_L$, $\iota_{L'}$ üzerinden çarpanlara ayrılır, dolayısıyla görüntüler de aynı biçimde birbirini içerir. Tersine, $F(\iota_L)$'nin görüntüsü $F(\iota_{L'})$'nin görüntüsünde olsun. O zaman $F(\iota_L) = F(\iota_{L'})h$ olur ve $F$ tam olduğu için $h = F(c)$ yazılır. $F$ sadık olduğu için $\iota_L = \iota_{L'}c$ olur ve $L \subseteq L'$ çıkar. Böylece eşleme içermeleri korur ve yansıtır, ayrıca birebirdir. Şimdi $\iota_U \colon U \to FM$, bir alt modülün içerme dönüşümü olsun. $a = \eta_M^{-1}G(\iota_U) \colon GU \to M$ dönüşümü, $G$ için madde 1 gereğince birebirdir. Görüntüsü $L$ olsun. $\varepsilon$'un doğallığı $FG(\iota_U) = \varepsilon_{FM}^{-1}\iota_U\varepsilon_U$ verir. Bu yüzden $\theta = (\varepsilon_{FM}F(\eta_M))^{-1}$ ile $F(a) = \theta\iota_U\varepsilon_U$ olur ve $F(\iota_L)$'nin görüntüsü $\theta(U)$'dur. $F$ tam sadık olduğu için $\theta$ otomorfizması, $M$'nin bir $c$ otomorfizması için $F(c)$'dir. O zaman $c^{-1}(L)$ bir alt modüldür ve $F(\iota_{c^{-1}(L)})$'nin görüntüsü $\theta^{-1}\theta(U) = U$ olur.

3. Basitlik, Noether olma, Artin olma ve uzunluk alt modüller kafesinin özellikleridir, dolayısıyla madde 2 bunları verir. Bir modül, her alt modülü bir direkt toplam terimi ise yarı basittir (@thm:ssm-equivalent). $L$, $L'$ alt modülleri, ancak ve ancak kafeste $0$ ve $M$ bunların en büyük alt sınırı ve en küçük üst sınırı ise $L \cap L' = 0$ ve $L + L' = M$ koşullarını sağlar. Bu yüzden madde 2 bunu da korur.

4. $M$, ancak ve ancak birleşimi $M$ olan her yönlendirilmiş alt modül ailesi $M$'yi içeriyorsa sonlu üreteçlidir. Karşıt yön için sonlu üreteçli alt modüller ailesini kullanın. Yönlendirilmiş bir ailede birleşim en küçük üst sınırdır, dolayısıyla bu bir kafes özelliğidir ve madde 2 bunu verir. $M$'den çıkan her dönüşüm her örten dönüşüm üzerinden kaldırılabiliyorsa $M$ projektiftir. $g \colon N \to N'$ örten bir $S$-doğrusal dönüşüm ve $h \colon FM \to N'$ olsun. $G$ için madde 1 gereğince $G(g)$ örtendir, dolayısıyla $G(h)\eta_M$, bir $u \colon M \to GN$ dönüşümüne kaldırılır. O zaman $\varepsilon$'un doğallığı gereğince $l = \varepsilon_N F(u)F(\eta_M)^{-1}\varepsilon_{FM}^{-1}$ için $gl = h$ olur. İnjektiflik bunun dual ifadesidir.

5. $M = M_1 \oplus M_2$ eşitliği, ancak ve ancak $\pi_i\iota_i = 1$, $\pi_2\iota_1 = 0$, $\pi_1\iota_2 = 0$ ve $\iota_1\pi_1 + \iota_2\pi_2 = 1$ olacak biçimde $\iota_i \colon M_i \to M$ ve $\pi_i \colon M \to M_i$ dönüşümleri varsa geçerlidir. Toplamsal bir funktör bu denklemleri korur. Sıfırdan farklı bir modül, ancak ve ancak idempotent endomorfizmaları yalnızca $0$ ve $1$ ise ayrışmazdır; $F$ de bir $\operatorname{End}_R(M) \to \operatorname{End}_S(FM)$ halka izomorfizması verir. Ayrıca ancak ve ancak $\operatorname{End}_R(M) = 0$ ise $M = 0$ olur; dolayısıyla ancak ve ancak $FM \neq 0$ ise $M \neq 0$ olur.
:::

## Korunmayan bir özellik

::: proposition prop:mrt-free-not-kept (Serbestlik bir Morita değişmezi değildir) {lean="none: the proof needs the image of the field as a module over the matrix ring and a dimension argument that it is not free, a long argument that is not in Lean yet"}
$k$ bir cisim olsun ve $F(M) = M^2$, @thm:mrt-matrix içindeki $k\text{-Mod}$'dan $M_2(k)\text{-Mod}$'a denklik olsun. O zaman $F(k)$ serbest değildir ve rankı $1$ olan serbest modül $M_2(k)$, $F(k^2)$'dir.
:::

::: proof
$F(k)$, $k$ üzerinde boyutu $2$ olan sütun modülü $k^2$'dir. Serbest bir $M_2(k)$-modülünün $k$ üzerindeki boyutu bir $r$ için $4r$'dir, dolayısıyla $k^2$ serbest değildir. Bu, @prop:proj-columns ile aynıdır. $M_2(k) \cong (k^2)^2$ izomorfizması @ex:mrt-lattices içindedir.
:::

Rank da korunmaz (@fig:mrt-not-free): $k^2$'nin rankı $2$'dir ve görüntüsünün rankı $1$'dir.

::: figure fig:mrt-not-free {fig=a6-mrt-not-free width=0.85}
$k$ üzerindeki vektör uzaylarından $M_2(k)$ üzerindeki modüllere giden $M \mapsto M^2$ denkliği, boyutlar üzerinde. $k$'nin serbest modülleri her $r$ boyutunda olabilir. $M_2(k)$'nin serbest modüllerinin boyutları $4r$'dir. $k^r$'nin görüntüsünün boyutu $2r$'dir, dolayısıyla yalnızca çift $r$ için serbesttir.
:::

::: check chk:mrt-equivalences
1. Bir Morita denkliği her dönüşüm kümesi üzerinde neden birebirdir?
2. Şu özelliklerden hangileri Morita değişmezidir: basit olma, serbest olma, sonlu üreteçli olma, $k$ üzerinde boyutunun $2$ olması?
3. $M_3(k)$ üzerindeki hangi modül $k^3$'e karşılık gelir?
:::
