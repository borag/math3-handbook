---
title: Tip uzayı
source: content/F8-model-theory/07-types-saturation/03-mtyp-space.md
source_hash: "85071681"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_n(A)$ kümesi bir topoloji taşır ve bu topolojide kompaktlık teoremi, bir uzayın kompaktlığına dönüşür. Topolojiden gereken az sayıda bilgiyi veririz.

## Topolojiden sözcükler

Yolumuzdaki daha önceki hiçbir cilt topolojiyi tanımlamaz. Bir $X$ kümesi üzerinde bir *topoloji*, $X$'in *açık* kümeler denen alt kümelerinden oluşan, $\emptyset$ ile $X$'i içeren ve her büyüklükteki birleşimler ile sonlu kesişimler altında kapalı olan bir ailedir. Bir küme, tümleyeni açıksa *kapalı*, ikisi birden geçerliyse *hem açık hem kapalıdır*. $X$'in alt kümelerinden oluşan bir $\mathcal{B}$ ailesi, $X$'i içeriyorsa ve sonlu kesişimler altında kapalıysa bir *tabandır*. O zaman $\mathcal{B}$'nin üyelerinin birleşimi olan kümeler bir topoloji oluşturur; buna $\mathcal{B}$'nin *ürettiği* topoloji denir.

$X$'in açık kümelerle her örtüsünün sonlu bir alt örtüsü varsa $X$ uzayı *kompakttır*. $\mathcal{B}$ bir tabansa, $\mathcal{B}$'nin üyeleriyle örtüleri test etmek yeter. Gerçekten de açık kümelerle bir örtü, içlerindeki temel kümelerle bir örtü verir ve ikincinin sonlu bir alt örtüsü birincinin sonlu bir alt örtüsünü verir. Kompakt bir uzayın kapalı bir $C$ alt kümesi kompakttır: $C$'nin bir açık örtüsüne $X \setminus C$'yi ekleyin. Farklı herhangi iki nokta ayrık açık kümelerin içindeyse uzay *Hausdorff*'tur. Farklı herhangi iki $p, q$ noktası için, $p$'yi içeren ve $q$'yu içermeyen hem açık hem kapalı bir küme varsa uzay *tümüyle bağlantısızdır*. $\{p\}$ açıksa $p$ noktası *yalıtılmıştır*.

## Tipler üzerindeki topoloji

::: definition def:mtyp-space (Tip uzayı)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$ ve $n \geq 1$ olsun. $x = (x_1, \dots, x_n)$ değişkenlerindeki bir $\varphi(x)$ $\mathcal{L}(A)$-formülü için şöyle olsun:
$$ [\varphi] = \{p \in S_n(A) : \varphi \in p\} . $$
$S_n(A)$ **tip uzayı** (space of types), $[\varphi]$ kümelerinin ürettiği topolojiyle birlikte $S_n(A)$ kümesidir.
:::

$[\varphi]$ kümeleri, sıradaki teoremin 1. maddesi gereğince bir taban oluşturur. Bir $T$ teorisi için $S_n(T)$ uzayının tabanı, $\varphi$ bir $\mathcal{L}$-formülü olmak üzere $\{p \in S_n(T) : \varphi \in p\}$ kümeleridir ve onlar için de $[\varphi]$ yazarız. Tam bir $T$ için bu, her $\mathfrak{M}$ modeli için $S_n^{\mathfrak{M}}(\emptyset)$ uzayıdır.

::: theorem thm:mtyp-space (Tip uzayı kompakttır)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$ ve $n \geq 1$ olsun.

1. $[\varphi \wedge \psi] = [\varphi] \cap [\psi]$, $[\varphi \vee \psi] = [\varphi] \cup [\psi]$, $[\neg \varphi] = S_n(A) \setminus [\varphi]$ ve $[x_1 = x_1] = S_n(A)$. Ayrıca $[\varphi] = [\psi]$, ancak ve ancak $\mathfrak{M}_A \models \forall x \, (\varphi \leftrightarrow \psi)$ ise geçerlidir.
2. $S_n(A)$ kompakt, Hausdorff ve tümüyle bağlantısızdır.
3. $S_n(A)$'nın hem açık hem kapalı alt kümeleri tam olarak $[\varphi]$ kümeleridir.
4. $S_n(A)$'nın kapalı alt kümeleri tam olarak boş küme ve $\Sigma$, $A$ üzerinde $x$ değişkenlerinde bir kısmi tip olmak üzere $[\Sigma] = \{p \in S_n(A) : \Sigma \subseteq p\}$ kümeleridir.
:::

::: proof
1. Bir $p$ tam tipi $\varphi$'yi ya da $\neg \varphi$'yi içerir. İkisini birden içermez, çünkü bunların ortak bir çözümü yoktur. Bu, $\neg$ kuralını verir ve aynı nedenle $[x_1 = x_1]$ bütün uzaydır. @def:mtyp-type tanımından sonra gösterildiği gibi $p$, $\varphi \wedge \psi$'yi ancak ve ancak ikisini de içeriyorsa içerir. $\varphi \vee \psi$, $\neg(\neg \varphi \wedge \neg \psi)$'ye denk olduğundan $\vee$ kuralı çıkar. $\mathfrak{M}_A \models \forall x \, (\varphi \leftrightarrow \psi)$ ise bir tam tip, $\varphi$'yi ancak ve ancak $\psi$'yi içeriyorsa içerir. Değilse en az bir $b \in M^n$ formüllerden birini sağlar, öbürünü sağlamaz ve $\operatorname{tp}(b/A)$, $[\varphi], [\psi]$ kümelerinden birinin içindedir, öbürünün içinde değildir.

2. *Hausdorff ve tümüyle bağlantısız.* $p \neq q$ olsun. En az bir $\varphi$, $p$ içindedir ve $q$ içinde değildir, dolayısıyla $\neg \varphi \in q$ olur. Madde 1 gereğince $[\varphi]$ hem açık hem kapalıdır, $p$'yi içerir ve $q$'yu içermez; $[\neg \varphi]$ de ondan ayrık olan ve $q$'yu içeren bir açık kümedir.

*Kompakt.* Temel kümelerle bir $S_n(A) = \bigcup_{i \in I} [\varphi_i]$ örtüsünü test etmek yeter. Hiçbir sonlu alt ailenin örtmediğini varsayalım. $\Sigma = \{\neg \varphi_i : i \in I\}$ olsun. Sonlu sayıda $i_1, \dots, i_k$ indisi için $[\varphi_{i_1}] \cup \dots \cup [\varphi_{i_k}]$ dışında bir $p$ tipi vardır. Bu tip $\neg \varphi_{i_1}, \dots, \neg \varphi_{i_k}$'yi içerir ve $p$ bir kısmi tip olduğundan bunların $\mathfrak{M}$ içinde ortak bir çözümü vardır. Demek ki $\Sigma$ bir kısmi tiptir. @prop:mtyp-realize önermesinden sonra gösterildiği gibi bir $q$ tam tipinin içindedir. O zaman $q$ hiçbir $[\varphi_i]$'nin içinde değildir; bu bir çelişkidir.

3. Madde 1 gereğince her $[\varphi]$ hem açık hem kapalıdır. $C$ hem açık hem kapalı olsun. Açıktır, dolayısıyla temel kümelerin bir birleşimidir. Kompakt bir uzayda kapalıdır, dolayısıyla kompakttır ve bu temel kümelerden sonlu sayıda $[\varphi_1], \dots, [\varphi_k]$ kümesi onu örter. O zaman $C = [\varphi_1 \vee \dots \vee \varphi_k]$ olur. $k = 0$ ise $C = \emptyset = [x_1 \neq x_1]$ olur.

4. Bir $\Sigma$ kısmi tipi için $[\Sigma] = \bigcap_{\sigma \in \Sigma} [\sigma]$ olur; bu, kapalı kümelerin bir kesişimidir, dolayısıyla kapalı bir kümedir. Tersine, $C$ kapalı olsun ve boş olmasın. Tümleyeni açıktır, yani bir $\bigcup_{i \in I} [\varphi_i]$ birleşimidir. Madde 1 gereğince $\Sigma = \{\neg \varphi_i : i \in I\}$ olmak üzere $C = \bigcap_{i \in I} [\neg \varphi_i] = [\Sigma]$ olur. $\Sigma$'nın sonlu bir parçası bir $p \in C$ tipinin içindedir, dolayısıyla ortak bir çözümü vardır ve $\Sigma$ bir kısmi tiptir.
:::

## Yalıtılmış tipler

Bir $p \in S_n(A)$ tipi, ancak ve ancak bir $\varphi$ formülü için $\{p\} = [\varphi]$ ise yalıtılmıştır. Gerçekten de $\{p\}$ açıksa temel kümelerin bir birleşimidir ve bunlardan biri $p$'yi içerir; o zaman bu küme $\{p\}$'ye eşittir. $\varphi$'nin $p$'yi *yalıttığını* söyleriz. O zaman $\varphi \in p$ olur ve her $\psi \in p$ için $\mathfrak{M}_A \models \forall x \, (\varphi \to \psi)$ olur; aksi hâlde $\varphi \wedge \neg \psi$'nin, tipi $[\varphi]$ içinde olan ve $p$'den farklı olan bir çözümü bulunurdu. $A$ üzerinde, en az bir $a \in A$ için $x = a$'yı içeren bir tipi bu formül yalıtır. Bir sonraki bölüm yalıtılmış tipleri ve yalnızca onları gerçekleyen modelleri inceler.

::: example ex:mtyp-space-examples (İki tip uzayı)
*Cebirsel kapalı bir cisim.* $K$ cebirsel kapalı bir cisim olsun. @ex:mtyp-acf-types gereğince $S_1(K)$ uzayı, $a \in K$ için $\operatorname{tp}(a/K)$ tiplerinden ve $p_{\mathrm{gen}}$ jenerik tipinden oluşur. @prop:mtyp-prime-ideals ispatı gereğince $K$ üzerinde $x$ değişkenindeki her formül, $f \in K[x]$ olan $f(x) = 0$ formüllerinin bir Boole bileşimine denktir. Böyle bir formül sonlu bir kümeyi ya da bütün $K$'yi tanımlar, dolayısıyla her $\varphi$ formülü $K$'nin sonlu ya da sonlu tümleyenli bir $D$ alt kümesini tanımlar. $D$ sonluysa $[\varphi]$, $D$'nin noktalarının tiplerinden oluşan sonlu kümedir. $D$ sonlu tümleyenliyse $[\varphi]$, $p_{\mathrm{gen}}$'den ve $D$'nin noktalarının tiplerinden oluşur, çünkü $p_{\mathrm{gen}}$, $a \notin D$ olan sonlu sayıda $x = a$ denklemini içermez, dolayısıyla $\varphi$'yi içerir. Demek ki gerçeklenen her tip, $x = a$ ile, yalıtılmıştır. $p_{\mathrm{gen}}$ tipi yalıtılmış değildir ve açık komşulukları, onu ve sonlu sayıda nokta dışında bütün noktaları içeren kümelerdir. Topologlar böyle bir uzaya $K$ ayrık uzayının tek nokta kompaktlaştırması derler.

*Rasyonel doğru.* $\mathfrak{M} = (\mathbb{Q}, <)$ olsun. @ex:mtyp-dlo-types örneğindeki $0^+$ tipi Kısım 7.1'deki $\Sigma_0$ kümesini içerir ve @prop:mtyp-cuts gereğince onu içeren tek tiptir. Demek ki $\{0^+\} = [\Sigma_0]$ kapalıdır. Açık değildir. $\varphi \in 0^+$ olsun ve $c$, $\varphi$'nin parametrelerinin sonlu sıralısı olsun. $c$'nin her pozitif üyesinin altında bir rasyonel $\varepsilon > 0$ alın ve $d$, bir elemanter genişlemede $0^+$'yı gerçeklesin. O zaman $d$ ile $\varepsilon/2$, sonlu $c \cup \{0\}$ kümesinin aynı kesimindedir, dolayısıyla @prop:mtyp-cuts gereğince onun üzerindeki tipleri aynıdır. Dolayısıyla $\varphi(\varepsilon/2)$ doğrudur ve $[\varphi]$, $\varepsilon/2$'nin gerçeklenen tipini içerir. Demek ki $0^+$ yalıtılmış değildir; Alıştırma 7 daha fazlasını sorar.
:::

@fig:mtyp-space birinci uzayı çizer.

::: figure fig:mtyp-space {fig=f8-mtyp-space width=0.85}
Cebirsel kapalı bir $K$ cismi için $S_1(K)$ uzayı. $K$'nin her elemanı yalıtılmış bir nokta verir ve jenerik tip yalıtılmış olmayan tek noktadır. Jenerik tipin çevresindeki bir temel açık küme, sonlu sayıda nokta dışında bütün noktaları içerir. Resim $K$'nin yalnızca birkaç noktasını gösterir.
:::

## Bir Boole cebirinin Stone uzayı

$B_n(A)$, $x$ değişkenlerindeki $\mathcal{L}(A)$-formüllerinin $\mathfrak{M}_A \models \forall x \, (\varphi \leftrightarrow \psi)$ bağıntısı modülünde kümesi olsun. $\wedge$, $\vee$ ve $\neg$ ile bu bir Boole cebiridir: $\operatorname{Th}(\mathfrak{M}_A)$'nın $n$ değişkenli *Lindenbaum cebiri*. Bir $p$ tam tipi, üyelerinin sınıflarının kümesini verir. Bu küme $B_n(A)$'nın bir ultrafiltresidir, çünkü $p$, $\wedge$ altında ve sonuç çıkarma altında kapalıdır ve $\varphi$ ile $\neg \varphi$'den tam olarak birini içerir. Tersine, bir ultrafiltredeki sınıfların üyeleri bir tam tip oluşturur. Demek ki $S_n(A)$, $B_n(A)$'nın ultrafiltrelerinin kümesidir ve @thm:mtyp-space teoreminin 1. maddesi gereğince $\varphi \mapsto [\varphi]$ dönüşümü, Stone temsilinin (@thm:bool-stone) $s$ dönüşümüdür.

$B_n(A)$'nın her $F$ öz filtresi bir ultrafiltrenin içindedir: sınıflarının üyeleri bir kısmi tip oluşturur ve onu içeren bir tam tip ultrafiltreyi verir. Burada kompaktlık, bir küme üzerindeki filtreler için seçim aksiyomunun oynadığı rolü oynar (@thm:club-ultrafilter-exists). @thm:mtyp-space teoreminin 3. maddesi gereğince $s$'nin görüntüsü, hem açık hem kapalı bütün kümelerin kümesidir; dolayısıyla $B_n(A)$, ultrafiltreler uzayının hem açık hem kapalı alt kümelerinin cebirine izomorftur.

::: check chk:mtyp-space

1. $[\varphi] \subseteq [\psi]$'nin ancak ve ancak $\mathfrak{M}_A \models \forall x \, (\varphi \to \psi)$ ise geçerli olduğunu gösterin.
2. $K$ cebirsel kapalı olsun. $\{p_{\mathrm{gen}}\}$, $S_1(K)$'nin kapalı bir alt kümesi midir? $[\Sigma] = \{p_{\mathrm{gen}}\}$ olan bir $\Sigma$ kısmi tipi verin.
3. $A$ sonlu ve $\mathfrak{M}$ sonsuz bir küme olsun. $S_1(A)$'nın her noktasının yalıtılmış olduğunu gösterin.
:::
