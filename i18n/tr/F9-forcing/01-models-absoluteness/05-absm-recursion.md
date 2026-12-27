---
title: Özyineleme mutlaktır
source: content/F9-forcing/01-models-absoluteness/05-absm-recursion.md
source_hash: "e50cfa0b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$'in rankı, $x$'in elemanlarının ranklarından tanımlanır. $M$ geçişken ve $x \in M$ olsun. $\operatorname{rank}(x)$ hesabı $x$'in elemanlarına, onların elemanlarına ve böyle devam ederek aşağı iner ve $M$'nin içinde kalır. $M$ bütün hesabı bir küme olarak da yazabiliyorsa, $M$ doğru değeri bulur. $x = \{\{1\}, 2\}$ için bu küme, şu fonksiyondur:
$$ \{(0, 0), \ (1, 1), \ (\{1\}, 2), \ (2, 2)\} $$
Bu fonksiyon $\operatorname{TC}(x)$ üzerindedir ve $\operatorname{rank}(x) = \max(2, 2) + 1 = 3$ olur.

## Bir sınıf üzerinde özyineleme

F3, özyinelemeyi ordinaller üzerinde (@thm:tfr-recursion) ve iyi temelli bir bağıntısı olan bir küme üzerinde (@thm:tfr-recursion-wf) ispatlar. Bize bir sınıf üzerinde gerekiyor. $A$ bir sınıf, $R$ de ikililerden oluşan bir sınıf olsun. $x \in A$ için $\operatorname{pred}_R(x) = \{y \in A : y \mathrel{R} x\}$ olsun. Her $\operatorname{pred}_R(x)$ bir küme ise, $R$ bağıntısına $A$ üzerinde *küme benzeri* deriz. Boş olmayan her $X \subseteq A$ kümesinin bir $R$-minimal elemanı varsa, $R$ bağıntısına $A$ üzerinde *iyi temelli* deriz. Örneğin temel aksiyomu gereğince $\in$, $\mathbf{V}$ üzerinde küme benzeri ve iyi temellidir.

::: theorem thm:absm-recursion (Özyineleme mutlaktır)
$R$, bir $A$ sınıfı üzerinde iyi temelli ve küme benzeri bir bağıntı olsun. $G$ de bütün küme ikilileri üzerinde iki değişkenli bir sınıf fonksiyonu olsun.

1. Kuvvet kümesi aksiyomu olmadan ZF şunu ispatlar: yalnız bir $F$ sınıf fonksiyonu vardır ki tanım kümesi $A$'dır ve şunu sağlar:
$$ F(x) = G(x, F \restriction \operatorname{pred}_R(x)) \quad \text{her eleman için: } x \in A . $$ {#eq:absm-recursion}
2. $M$, kuvvet kümesi aksiyomu olmadan ZF aksiyomlarının içinde doğru olduğu geçişken bir sınıf olsun. $A$, $R$ ve $G$'nin, parametreleri $M$'de olan formüllerle verildiğini ve $M$ için mutlak olduğunu, ayrıca her $x \in A \cap M$ için $\operatorname{pred}_R(x) \in M$ olduğunu varsayalım. O zaman $F$, $M$ için mutlaktır: her $x \in A \cap M$ için $F(x) \in M$ ve $F^M(x) = F(x)$ olur.
:::

Madde 2'deki $F^M$ fonksiyonu, $M$'nin madde 1'i kendisi için okuduğunda elde ettiği fonksiyondur. $G$'nin mutlak olması, @def:absm-absolute gereğince, $x, s \in M$ için $G(x, s) \in M$ olması anlamına da gelir. Parametreler $M$'de olmalıdır, çünkü $M$ bu formülleri yerine koyma aksiyomunun kendi durumlarında kullanır. İlk okumada madde 1'in ispatını atlayın ve madde 2'yi okuyun.

::: proof
*Madde 1.* Bir $d \subseteq A$ kümesine, her $y \in d$ için $\operatorname{pred}_R(y) \subseteq d$ ise *kapalı* deriz. *Yaklaşım*, tanım kümesi $d$ kapalı bir küme olan ve her $y \in d$ için $s(y) = G(y, s \restriction \operatorname{pred}_R(y))$ eşitliğini sağlayan bir $s$ fonksiyonudur.

*İki yaklaşım $s$ ve $s'$, her ikisinin de tanımlı olduğu yerde aynı değeri alır.* Almıyorsa $X$, $s(y) \ne s'(y)$ olan $y \in \operatorname{dom} s \cap \operatorname{dom} s'$ elemanlarının kümesi olsun ve $y$, $X$'in bir $R$-minimal elemanı olsun. O zaman $\operatorname{pred}_R(y)$ her iki tanım kümesinin de alt kümesidir ve $s$ ile $s'$ onun üzerinde aynı değerleri alır. Böylece $s(y) = G(y, s \restriction \operatorname{pred}_R(y)) = G(y, s' \restriction \operatorname{pred}_R(y)) = s'(y)$ olur. Bu, $y$'nin seçimiyle çelişir.

*Her $x \in A$ kapalı bir kümenin içindedir.* $d_0 = \{x\}$ ve $d_{n+1} = \bigcup \{\operatorname{pred}_R(y) : y \in d_n\}$ olsun. Bu kümeler yerine koyma, birleşim ve $\omega$ üzerinde özyineleme gereğince vardır ve $\operatorname{cl}(x) = \bigcup_{n} d_n$ kapalıdır. Bu, $x$'i içeren en küçük kapalı kümedir.

*Her $x \in A$ bir yaklaşımın tanım kümesindedir.* Bunun $x$ için yanlış olduğunu varsayalım. $X$, hiçbir yaklaşımın tanım kümesinde olmayan $y \in \operatorname{cl}(x)$ elemanlarının kümesi olsun. Bu küme $x$'i içerir, bu yüzden bir $R$-minimal elemanı $y$ vardır. Her $z \in \operatorname{pred}_R(y)$, $\operatorname{cl}(x)$'in içindedir ve $X$'in içinde değildir. Bu yüzden tanım kümesinde $z$ bulunan bir yaklaşım vardır. Onun $\operatorname{cl}(z)$'ye kısıtlaması $s_z$ de bir yaklaşımdır ve tanım kümesi $\operatorname{cl}(z)$ olan biricik yaklaşımdır. Yerine koyma ve birleşim gereğince $s = \bigcup \{s_z : z \in \operatorname{pred}_R(y)\}$ bir kümedir. $s_z$ fonksiyonları, ikisinin tanımlı olduğu yerde aynı değeri alır. Bu yüzden $s$ bir yaklaşımdır ve $\operatorname{pred}_R(y) \subseteq \operatorname{dom} s$ olur. $y$ hiçbir yaklaşımın tanım kümesinde olmadığı için $y \notin \operatorname{dom} s$ olur. Bu yüzden $s \cup \{(y, G(y, s \restriction \operatorname{pred}_R(y)))\}$ bir fonksiyondur. Bu, tanım kümesinde $y$ bulunan bir yaklaşımdır ve bu bir çelişkidir.

Böylece $F(x) = v$'yi şu formülle tanımlayabiliriz:
$$ \exists s\ (s \text{ bir yaklaşımdır} \wedge x \in \operatorname{dom} s \wedge s(x) = v) . $$ {#eq:absm-recursion-formula}
Bu $F$, $A$ üzerinde bir sınıf fonksiyonudur ve her yaklaşımla, o yaklaşımın tanım kümesi üzerinde aynı değerleri alır. Bu yüzden @eq:absm-recursion eşitliğini sağlar. $F'$ de onu sağlıyorsa, $F'$ fonksiyonunun $\operatorname{cl}(x)$'e kısıtlaması bir yaklaşımdır, bu yüzden $F'(x) = F(x)$ olur.

*Madde 2.* Önce madde 1'in $M$'nin içinde uygulanabileceğini kontrol edelim. $x \in A \cap M$ olsun. $A$ ve $R$ mutlak olduğu için, $x$'in $M$ anlamındaki öncüllerinin kümesi $\{y \in M : y \in A \wedge y \mathrel{R} x\}$ kümesidir. Bu, $\operatorname{pred}_R(x)$'tir, çünkü $\operatorname{pred}_R(x) \in M$ ve $M$ geçişkendir. Böylece $M$, $R$'nin küme benzeri olduğunu söyler. $M$, $R$'nin iyi temelli olduğunu da söyler: $X \subseteq A$ olan boş olmayan bir $X \in M$ kümesinin $\mathbf{V}$'de bir $R$-minimal elemanı $y$ vardır ve $y \in X \subseteq M$ elemanı $M$'de $R$-minimaldir. Böylece madde 1 $M$'de doğrudur ve $A \cap M$ üzerinde, değerleri $M$'de olan bir $F^M$ sınıf fonksiyonu verir.

Sonra, “$s$ bir yaklaşımdır” $M$ için mutlaktır. $s \in M$, tanım kümesi $d$ olan bir fonksiyon olsun. “$d \subseteq A$” ve “$d$ kapalıdır” $M$'de aynı anlama gelir, çünkü $\operatorname{pred}_R(y)$ aynı anlama gelir. $y \in d$ için $s \restriction \operatorname{pred}_R(y)$ kümesi, $M$'deki ayırma gereğince $M$'dedir ve aynı anlama gelir. $G$ mutlak olduğu için $s(y) = G(y, s \restriction \operatorname{pred}_R(y))$ eşitliği $M$'de ancak ve ancak doğru ise doğrudur.

Şimdi $x \in A \cap M$ ve $v = F^M(x)$ olsun. $M$'deki @eq:absm-recursion-formula formülüne göre, $M$'de bir yaklaşım olan ve $s(x) = v$ eşitliğini sağlayan bir $s \in M$ vardır. O zaman $s$ bir yaklaşımdır ve bu yüzden $F(x) = s(x) = v$ olur. Böylece $F(x) = F^M(x) \in M$ olur.
:::

::: remark rem:absm-finite-list (Sonlu sayıda aksiyom yeter)
$A$, $R$ ve $G$ için verilmiş formüllerde, madde 1'in ispatı ayırma ve yerine koymanın sonlu sayıda durumunu kullanır. Bu yüzden madde 2, belli bir sonlu $\Lambda$ listesindeki aksiyomların içinde doğru olduğu her geçişken $M$ sınıfı için geçerlidir. Liste $A$, $R$ ve $G$'ye bağlıdır. Kısım 1.7'de buna ihtiyaç vardır, çünkü orada $M$ yalnızca sonlu bir aksiyom listesini sağlar.
:::

## Bundan çıkanlar

::: proposition prop:absm-recursive-notions (Özyinelemeyle tanımlanan kavramlar)
$M$, kuvvet kümesi aksiyomu olmadan ZF aksiyomlarının içinde doğru olduğu geçişken bir sınıf olsun. O zaman $\omega \in M$ ve $V_\omega \in M$ olur ve şu fonksiyonlar $M$ için mutlaktır.

1. $x \mapsto \operatorname{TC}(x)$ ve $x \mapsto \operatorname{rank}(x)$.
2. Ordinallerin $\alpha + \beta$ toplamı, $\alpha \cdot \beta$ çarpımı ve $\alpha^\beta$ kuvveti; kuvvet için $\alpha \ge 1$ alınır.
3. Ackermann'ın $\omega$ üzerindeki, bir kodu onun kalıtsal sonlu kümesine gönderen $d$ fonksiyonu ve $n \in \omega$ için $n \mapsto V_n$.
4. Formüllerin kodlarının kümesi ve bir $A \in M$ kümesi, bir $\varphi$ kodu ve değerleri $A$'da olan bir $a$ ataması arasındaki $(A, \in) \models \varphi[a]$ bağıntısı.
:::

::: proof
Her fonksiyon için $A$, $R$ ve $G$'yi veriyoruz. Her durumda $A$ ve $R$ mutlaktır, $M$'nin bir noktasının öncülleri $M$'de bir küme oluşturur ve $G$, @prop:absm-basic-notions gereğince mutlak olan fonksiyonlardan kurulur.

*Madde 1.* $A = \mathbf{V}$ olsun ve $R$, $\in$ olsun; böylece $\operatorname{pred}_R(x) = x$ olur. Kapanış için $G(x, s) = x \cup \bigcup \operatorname{ran} s$ alın, çünkü $\operatorname{TC}(x) = x \cup \bigcup_{y \in x} \operatorname{TC}(y)$ olur. Rank için $G(x, s) = \bigcup \{\beta \cup \{\beta\} : \beta \in \operatorname{ran} s\}$ alın, çünkü bir ordinaller kümesinin supremumu onun birleşimidir (@prop:cum-rank-properties).

*Madde 2.* $\in$ ile birlikte $A = \mathbf{Ord}$ olsun ve $\alpha \in M$'yi sabit tutalım. Özyinelemeler şunlardır:
$$ \alpha + \beta = \alpha \cup \{\alpha + \gamma : \gamma < \beta\}, \qquad \alpha \cdot \beta = \bigcup_{\gamma < \beta} (\alpha \cdot \gamma + \alpha) , $$
ve $\alpha^\beta = 1 \cup \bigcup_{\gamma < \beta} (\alpha^\gamma \cdot \alpha)$. Toplam, ilk özyineleme gereğince mutlaktır. O zaman toplam, çarpımın $G$ fonksiyonunda, çarpım da kuvvetinkinde kullanılabilir.

*Madde 3.* $\omega$ kümesi, @prop:absm-axiom-tests önermesinin 7 numaralı maddesi gereğince $M$'dedir. $A = \omega$ olsun ve $n$ ikili sayısının $m$ numaralı biti 1 ise $m \mathrel{R} n$ olsun. Bu bağıntı mutlaktır, çünkü madde 2 gereğince $2^m$ kuvvetleri mutlaktır. @thm:zfc-ackermann gereğince $d$ fonksiyonu $d(n) = \{d(m) : m \mathrel{R} n\}$ ile verilir, bu yüzden $G(n, s) = \operatorname{ran} s$ olur. $M$'deki yerine koyma gereğince, $d$'nin görüntü kümesi $V_\omega$, $M$'dedir. O zaman $V_n = \{x \in V_\omega : \operatorname{rank}(x) < n\}$ olur.

*Madde 4.* $x_i \in x_j$, $x_i = x_j$, $\neg \varphi$, $\varphi \wedge \psi$ ve $\exists x_i\, \varphi$ formüllerini $(0, i, j)$, $(1, i, j)$, $(2, \varphi)$, $(3, \varphi, \psi)$ ve $(4, i, \varphi)$ sıralı listeleriyle kodlarız. Burada $i, j \in \omega$ olur ve bir sıralı listenin parçaları onun geçişken kapanışındadır. Öteki işaretler kısaltmadır. Bütün kodlar $V_\omega$'dadır. “$x$ bir koddur”, $V_\omega$ üzerinde $y \in \operatorname{TC}(x)$ bağıntısıyla bir özyinelemedir: $x$ bu sıralı listelerden biriyse ve parçaları kodlardan, $i$ ile $j$ yerinde ise sayılardan oluşuyorsa, $x$ bir koddur.

Doğruluk için $A \in M$'yi sabit tutalım. Atama, $\omega$'nın sonlu bir alt kümesinden $A$'ya giden bir $a$ fonksiyonudur. Bütün atamaların kümesi, $n$ elemanlı atamaların kümelerinin birleşimi olarak $M$'dedir. Bu kümeler, $n$ üzerinde her seferinde bir ikili ekleyen bir özyinelemeden gelir. $\operatorname{Sat}(\varphi)$, $\varphi$'nin bütün serbest değişkenlerinde tanımlı olan ve $(A, \in) \models \varphi[a]$ koşulunu sağlayan $a$ atamalarının kümesi olsun. Örneğin $a \in \operatorname{Sat}(\exists x_i\, \varphi)$ olması için $a$'nın $\exists x_i\, \varphi$ formülünün serbest değişkenlerinde tanımlı olması ve en az bir $b \in A$ için $a[i \mapsto b] \in \operatorname{Sat}(\varphi)$ olması yeter. Burada $a[i \mapsto b]$, $i$'deki değeri $b$ olarak değiştirilmiş $a$ atamasıdır. Öteki kodların maddeleri de aynı türdendir. Böylece $\operatorname{Sat}$, kodlar üzerinde bir özyinelemedir; $G$ fonksiyonundaki bütün niceleyiciler $A$ ile, $\omega$ ile ya da atamaların kümesiyle sınırlıdır ve bu kümeler $M$'dedir.
:::

Madde 4, geçişken bir modelin bir kümedeki doğruluk hakkında yanılamayacağını söyler. $A \in M$ ise ve $M$, $(A, \in)$'in ZFC'nin bir modeli olduğunu söylüyorsa, o gerçekten ZFC'nin bir modelidir.

$\alpha \mapsto V_\alpha$ fonksiyonu listede yoktur. $\alpha > \omega$ için $V_\alpha$ kümesi kuvvet kümelerinden hesaplanır. Kuvvet kümesi aksiyomu $M$'de doğruysa, rank mutlak olduğu için bu fonksiyon $M$'de $V_\alpha^M = V_\alpha \cap M$ verir.

## İyi temelli bağıntılar

::: proposition prop:absm-well-founded (İyi temellilik mutlaktır)
$M$, kuvvet kümesi aksiyomu olmadan ZF aksiyomlarının içinde doğru olduğu geçişken bir sınıf olsun. $A \in M$ olsun ve $R \in M$, $A$ üzerinde bir bağıntı olsun. $R$, ancak ve ancak “$R$, $A$ üzerinde iyi temellidir” önermesi $M$'de doğru ise $A$ üzerinde iyi temellidir.
:::

::: proof
$R$, $A$ üzerinde iyi temelli olsun. Önerme $\Pi_1$'dir, bu yüzden @cor:absm-sigma-one gereğince $M$'ye iner.

Şimdi önerme $M$'de doğru olsun. @thm:absm-recursion teoreminin 1 numaralı maddesini $M$'de, $A$ kümesi, $R$ bağıntısı ve $G(x, s) = \bigcup \{\beta \cup \{\beta\} : \beta \in \operatorname{ran} s\}$ fonksiyonu için kullanırız. Bu, $A$'dan $M$'nin ordinallerine giden öyle bir $\rho \in M$ fonksiyonu verir ki $y \mathrel{R} x$ olduğu her durumda $\rho(y) < \rho(x)$ olur. Yerine koyma gereğince bu fonksiyon $M$'de bir kümedir. “Fonksiyon”, “ordinal” ve “$<$” mutlaktır, bu yüzden $\rho$, $\mathbf{V}$'de de aynı özelliklere sahiptir. $X \subseteq A$, $M$'de olan ya da olmayan, boş olmayan bir küme olsun. $x \in X$ olan $\rho(x)$ ordinallerinin en küçüğü vardır, bu $\rho(m)$ olsun. O zaman hiçbir $y \in X$ için $y \mathrel{R} m$ olmaz, bu yüzden $m$, $X$'te $R$-minimaldir.
:::

$\rho$ fonksiyonu, $A$'nın bütün alt kümeleri hakkındaki, $M$'de bulunmayanlar hakkında da olan bir önermenin tanığıdır. Böylece “$R$ iyi temellidir” ZF'de $\Delta_1$'dir: “$A$'dan bir ordinale giden ve $R$ boyunca artan bir fonksiyon vardır” önermesine denktir.

::: example ex:absm-false-well-founded (Fazla küçük bir model)
$\omega$ üzerinde $R = \{(2n + 2, 2n) : n \in \omega\}$ olsun. Çift sayıların kümesinin $R$-minimal elemanı yoktur, bu yüzden $R$ iyi temelli değildir.

$M$, $\omega$'yı ve $R$'yi içeren en küçük geçişken küme olsun. $\omega$'nın $M$'deki biricik sonsuz alt kümesi $\omega$'nın kendisidir ve $1$ onun içinde $R$-minimaldir. Boş olmayan sonlu bir kümede en büyük eleman $R$-minimaldir. Bu yüzden “$R$, $\omega$ üzerinde iyi temellidir” $M$'de doğrudur. $M$ modelinde çift sayıların kümesi yoktur. $M$'de ayırma geçerli değildir, $\rho$'yu verecek olan özyineleme de geçerli değildir.
:::

::: check chk:absm-recursion
1. Rankın özyinelemesi için, tanım kümesinde $x = \{1, \{\{1\}\}\}$ bulunan yaklaşımlardan tanım kümesi en küçük olanı yazın.
2. $M$, kuvvet kümesi aksiyomu olmadan ZF'nin geçişken bir modeli olsun ve $\alpha, \beta \in M$ ordinaller olsun. Neden $\alpha + \beta \in M$ olur? $\omega + \omega \in M$ midir?
3. @ex:absm-false-well-founded örneğinde, @prop:absm-well-founded önermesinin ispatında ne olur? Hangi adım $M$'de atılamaz?
:::
