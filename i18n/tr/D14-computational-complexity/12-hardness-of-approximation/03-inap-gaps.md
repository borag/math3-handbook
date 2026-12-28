---
title: Bir aralık bir alt sınırdır
source: content/D14-computational-complexity/12-hardness-of-approximation/03-inap-gaps.md
source_hash: "463dc48d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İlk aralık

Yinelenebilen $m \geq 1$ tümceden oluşan bir liste, **MAX-3SAT** probleminin bir örneğidir. Her tümcenin, farklı değişkenler üzerinde bir, iki ya da üç literali vardır. Bir çözüm bir atamadır ve değeri, sağlanan tümcelerin sayısıdır.

::: theorem thm:inap-max-three-sat (MAX-3SAT'ın şeması yoktur) {lean="none: rests on the PCP theorem, which is not in Mathlib"}
$\varepsilon_0$, en çok @cor:pcpg-max-three-sat içindeki $\varepsilon$ sabiti kadar olan pozitif bir rasyonel sayı olsun. $\mathrm{P} \neq \mathrm{NP}$ ise MAX-3SAT için hiçbir yaklaşım algoritmasının sabit bir $\rho > 1 - \varepsilon_0$ oranı yoktur. Bu, her tümcesinde tam olarak üç literal olan örnekler için de geçerlidir. Demek ki MAX-3SAT'ın polinom zamanlı yaklaşım şeması yoktur.
:::

::: proof
$A$ böyle bir algoritma, $B \in \mathrm{NP}$ ve $x \mapsto \varphi_x$, teoremde anılan sonucun $B$ için verdiği fonksiyon olsun. $m$, $\varphi_x$'in tümcelerinin sayısı olsun. $A$'yı $\varphi_x$ üzerinde çalıştırın ve atama $(1 - \varepsilon_0) m$'den fazla tümceyi sağlıyorsa “evet” cevabını verin. $x \in B$ için en iyi değer $m$'dir, dolayısıyla $A$ en az $\rho m > (1 - \varepsilon_0) m$ tümceyi sağlar. $x \notin B$ için hiçbir atama $(1 - \varepsilon_0) m$'den fazla tümceyi sağlamaz. Demek ki $B \in \mathrm{P}$ olur. Bir şema, sabit $\varepsilon_0/2$ hatası için $1 - \varepsilon_0/2$ oranını verir.
:::

Sabit çok küçüktür: $\varepsilon_0 < 10^{-7}$. Rastgele bir atama, üç literalli tümcelerin ortalama $\frac78$ oranını sağlar (@exr:inap-random-assignment). Kısım 12.7, bu geniş boşluğu kapatan bir teoremi ifade eder.

::: example ex:inap-eight-clauses (Sekizde yedi)
Üç $x, y, z$ değişkenini ve bunlar üzerinde üç literalli, $x \vee y \vee z$'den $\bar x \vee \bar y \vee \bar z$'ye kadar sekiz tümcenin hepsini alın. Her atama tam olarak bir tümceyi ihlal eder: üç literalinin de yanlış olduğu tümceyi. Demek ki en iyi değer, her atama için, $8$'de $7$'dir.
:::

## Bir aralığı koruyan indirgemeler

::: definition def:inap-gap-reduction (Aralığı koruyan indirgeme) {lean="none: this library has no optimization problems with a time bound"}
$P$ bir NP optimizasyon problemi olsun ve $c(x)$ ile $s(x)$, $x$ örneğinden polinom zamanda hesaplanan sayılar olsun. $\mathrm{Gap}_{c, s}(P)$ aralık probleminin evet ve hayır örnekleri şunlardır.

- $P$ bir en büyükleme problemi ve $s \leq c$ ise: $\mathrm{opt}(x) \geq c(x)$ ise evet, $\mathrm{opt}(x) < s(x)$ ise hayır.
- $P$ bir en küçükleme problemi ve $s \geq c$ ise: $\mathrm{opt}(x) \leq c(x)$ ise evet, $\mathrm{opt}(x) > s(x)$ ise hayır.

Bir aralık probleminden başka birine **aralığı koruyan indirgeme** (gap-preserving reduction), evet örneklerini evet örneklerine ve hayır örneklerini hayır örneklerine gönderen, polinom zamanda hesaplanan bir $f$ fonksiyonudur.
:::

Bir aralık problemi bir vaat problemidir ve $\mathrm{NP}$-zorun onun için ne demek olduğunu @def:pcpg-csp söyler. “İki grubu ayırt etmek $\mathrm{NP}$-zordur” aynı şeyi söyler. “$P$'ye $\rho$ oranında yaklaşmak $\mathrm{NP}$-zordur” demek, bir en büyükleme problemi için $s \leq \rho c$, bir en küçükleme problemi için $s \geq \rho c$ olmak üzere, bir $\mathrm{Gap}_{c, s}(P)$'nin $\mathrm{NP}$-zor olması demektir. Bir en büyükleme problemi için $F$ çarpanı $1/F$ oranıdır.

Aralığı koruyan bir indirgeme, iki grubun arasındaki örnekler için hiçbir söz vermez. $s/c$ oranını değiştirebilir ve @fig:inap-gap içindeki gibi bir en büyükleme problemini bir en küçükleme problemine çevirebilir. Birinci aralık problemi $\mathrm{NP}$-zorsa ikincisi de öyledir.

::: figure fig:inap-gap {fig=d14-inap-gap width=1}
Bir dilden MAX-3SAT için bir aralığa, oradan bağımsız kümeye ve köşe örtüsüne. İki grup arasındaki boş kısım korunur. Köşe örtüsü için küçük değerler evet örneklerindedir.
:::

::: lemma lem:inap-gap (Bir aralık bir oranı dışlar) {lean="none: this library has no optimization problems with a time bound"}
$\mathrm{Gap}_{c, s}(P)$ $\mathrm{NP}$-zor olsun ve $\mathrm{P} \neq \mathrm{NP}$ olsun. O zaman $P$'nin, $P$ bir en büyükleme problemi ise bütün $x$'ler için $s(x) \leq \rho(x) c(x)$, bir en küçükleme problemi ise bütün $x$'ler için $s(x) \geq \rho(x) c(x)$ koşulunu sağlayan bir $\rho(x)$ oranıyla hiçbir yaklaşım algoritması yoktur.
:::

::: proof
$P$ bir en büyükleme problemi ve $A$ böyle bir algoritma olsun. Bir evet örneğinde değeri en az $\rho(x) c(x) \geq s(x)$ olan bir çözüm bulur. Bir hayır örneğinde her değer $s(x)$'ten küçüktür. Demek ki değeri $s(x)$ ile karşılaştırır ve aralık problemine polinom zamanda karar veririz. En küçükleme için eşitsizlikleri ters çevirin.
:::

Bütün hataları bir seferde karşılaştırmak için daha güçlü bir indirgeme biçimi gerekir. Bu indirgeme her çözümü de geri taşır.

::: definition def:inap-apx-hard (L-indirgeme, APX-zor) {lean="none: this library has no optimization problems with a time bound"}
$P$ ve $Q$ NP optimizasyon problemleri olsun. $P$'den $Q$'ya bir *L-indirgeme*, polinom zamanda hesaplanan iki $f$, $g$ fonksiyonu ve iki $\alpha, \beta > 0$ sabitinden oluşur. $P$'nin her $x$ örneği için $f(x)$ değeri $Q$'nun bir örneğidir. $f(x)$'in her uygun $y$ çözümü için şu iki koşul geçerlidir.

1. $\mathrm{opt}_Q(f(x)) \leq \alpha \cdot \mathrm{opt}_P(x)$,
2. $g(x, y)$, $x$'in uygun bir çözümüdür ve $\bigl| c_P(x, g(x, y)) - \mathrm{opt}_P(x) \bigr| \leq \beta \cdot \bigl| c_Q(f(x), y) - \mathrm{opt}_Q(f(x)) \bigr|$ olur.

MAX-3SAT'tan $Q$'ya bir L-indirgeme varsa $Q$'ya **APX-zor** (APX-hard) denir.
:::

Başka kitaplar APX-zoru başka türden indirgemelerle tanımlar. Bu kitapta her zaman bu kastedilir [@papadimitriouyannakakis1991]. L-indirgemeler bileştirilebilir: sabitler çarpılır (@exr:inap-compose).

::: lemma lem:inap-l-reduction (L-indirgemeler oranları geri taşır) {lean="none: this library has no optimization problems with a time bound"}
$(f, g, \alpha, \beta)$, $P$'den $Q$'ya bir L-indirgeme olsun. $Q$'nun, bir en küçükleme problemi ise $1 + \varepsilon$, bir en büyükleme problemi ise $1 - \varepsilon$ oranlı bir yaklaşım algoritması olsun. O zaman $\alpha\beta\varepsilon < 1$ ise $P$'nin de $1 + \alpha\beta\varepsilon$ ya da $1 - \alpha\beta\varepsilon$ oranlı bir yaklaşım algoritması vardır. Demek ki $\mathrm{P} \neq \mathrm{NP}$ ise APX-zor bir problemin, hatası $\varepsilon < \varepsilon_0/(\alpha\beta)$ olan hiçbir algoritması ve hiçbir şeması yoktur.
:::

::: proof
$y$, algoritmanın $f(x)$ için bulduğu çözüm olsun. En iyi değere uzaklığı en çok $\varepsilon\, \mathrm{opt}_Q(f(x)) \leq \alpha\varepsilon\, \mathrm{opt}_P(x)$'tir. Demek ki $g(x, y)$'nin $x$'in en iyi değerine uzaklığı en çok $\alpha\beta\varepsilon\, \mathrm{opt}_P(x)$'tir. $P =$ MAX-3SAT ve $\alpha\beta\varepsilon < \varepsilon_0$ için bu, @thm:inap-max-three-sat ile çelişir.
:::

## Şeması olmayan dört problem

::: theorem thm:inap-apx-hard (Dört APX-zor problem) {lean="none: this library has no optimization problems with a time bound"}
Şu problemler APX-zordur.

1. Her değişkenin en çok $193$ tümcede bulunduğu formüller için MAX-3SAT.
2. Her derecenin en çok $194$ olduğu çizgelerde en büyük [[independent-set|bağımsız küme]].
3. Her derecenin en çok $194$ olduğu çizgelerde en küçük [[vertex-cover|köşe örtüsü]].
4. İlmeği ve paralel ayrıtı olmayan çizgelerde MAX-CUT.
:::

::: proof
*Plan.* Dört L-indirgeme kuruyoruz. Önce her değişkenin yerine birçok kopya koyar ve kopyaları bir genişleticiyle birbirine bağlarız. Sonra literallerin çizgesini kullanırız. Bir köşe örtüsü, bir bağımsız kümenin tümleyenidir. Son olarak “$|S|$ eksi $S$'nin içindeki ayrıtların sayısı”nı bir kesimin büyüklüğü olarak yazarız. Adım 2-4, önceki bir adımın probleminden başlar. L-indirgemeler bileştirilebilir (@exr:inap-compose), dolayısıyla dört problemin her birine MAX-3SAT'tan bir L-indirgeme elde edilir.

*Adım 1, az geçiş.* $\varphi$'nin $m$ tümcesi olsun. Bir atama ve onun karşıtı birlikte her tümceyi en az bir kez sağlar, dolayısıyla $\mathrm{opt}(\varphi) \geq m/2$ olur. $x$ değişkeni $k \geq 1$ tümcede bulunsun. Onun yerine, bu tümcelerin her biri için bir tane olmak üzere $k$ kopya koyun. Kopyalar üzerinde @cor:bppr-expander-every-size içindeki $32$-düzenli $H_k$ genişleticisini alın. $H_k$'nin ilmek olmayan her $x_i x_j$ ayrıtı için şu iki tümceyi üçer kez yazın:
$$
\bar x_i \vee x_j, \qquad x_i \vee \bar x_j .
$$
$x_i = x_j$ ise ikisi de sağlanır, $x_i \neq x_j$ ise tam olarak biri ihlal edilir. Yeni $\varphi'$ formülünün, şimdi kopyalarla yazılan $m$ eski tümcesi ve $E'$ yeni tümcesi vardır. Bir kopya bir eski tümcede ve en çok $3 \cdot 2 \cdot 32 = 192$ yeni tümcededir. $H_k$ çizgesinin en çok $16k$ ayrıtı vardır ve $k$ sayılarının toplamı en çok $3m$'dir, dolayısıyla $E' \leq 6 \cdot 16 \cdot 3m = 288m$ olur.

$y$, $\varphi'$'nün bir ataması olsun. $x$'in bütün kopyalarına, çoğunun sahip olduğu değeri, eşit sayıdaysalar iki değerden birini verin. $S \neq \emptyset$, değişen kopyaların kümesi olsun; o hâlde $|S| \leq k/2$ olur. $\lambda(H_k) \leq 24 + 5\sqrt2$ ile @cor:bppr-edge-expansion gereğince en az
$$
\frac{32 - 24 - 5\sqrt2}{2}\, |S| > 0.46\, |S|
$$
ayrıt $S$'den çıkar. Bunların her birinin ihlal edilen üç tümcesi vardı, dolayısıyla $|S|$'den fazla yeni tümce sağlanır hâle gelir ve hiçbir yeni tümce ihlal edilir hâle gelmez. En çok $|S|$ eski tümce ihlal edilir hâle gelir. Demek ki değer azalmaz. Sonunda bütün kopyalar aynıdır ve ortak değerler $\varphi$'nin bir $g(y)$ atamasıdır; onun için
$$
c(g(y)) + E' \geq c'(y) .
$$
olur. En iyi bir $y$ için bu, $\mathrm{opt}(\varphi') \leq \mathrm{opt}(\varphi) + E'$ verir. $\varphi$'nin bir ataması kopyalanabildiğinden eşitlik geçerlidir. Demek ki $\mathrm{opt}(\varphi) - c(g(y)) \leq \mathrm{opt}(\varphi') - c'(y)$ ve $\beta = 1$ olur. Ayrıca $\mathrm{opt}(\varphi') \leq 289m \leq 578\, \mathrm{opt}(\varphi)$'dir, dolayısıyla $\alpha = 578$ olur.

*Adım 2, bağımsız küme.* $\varphi$, 1. maddedeki gibi $m$ tümceli bir formül olsun. $G_\varphi$ çizgesinin, bir tümce ve onun bir literalinden oluşan her ikili için bir köşesi vardır. İki köşe, aynı tümcedeyseler ya da literalleri bir $x$ değişkeni için $x$ ve $\bar x$ ise birleştirilir. Bir köşenin tümcesinde en çok $2$ komşusu ve en çok $192$ başka komşusu vardır.

$S$ bağımsız bir küme olsun. Karşıt literalleri yoktur, dolayısıyla bir atama bütün literallerini doğru yapar. Her tümcede en çok bir köşesi vardır, dolayısıyla bu atama en az $|S|$ tümceyi sağlar. Tersine, değeri $k$ olan bir atamadan, sağlanan her tümcede bir doğru literal seçin. Bu, $k$ köşeli bir bağımsız kümedir. Demek ki en iyi değerler eşittir ve $\alpha = \beta = 1$ olur.

*Adım 3, köşe örtüsü.* Köşe kümesi $V$ olan aynı $G_\varphi$ çizgesini kullanın. @prop:npc-cover-independent gereğince bir $C$ kümesi ancak ve ancak $V \setminus C$ bağımsız ise bir köşe örtüsüdür. $a$, en büyük bir bağımsız kümenin büyüklüğü olsun. O zaman en küçük köşe örtüsünün $|V| - a$ köşesi vardır ve
$$
|C| - (|V| - a) = a - |V \setminus C| ,
$$
olur, dolayısıyla adım 2 gereğince $\beta = 1$'dir. $|V| \leq 3m \leq 6\, \mathrm{opt}(\varphi)$ ve $a = \mathrm{opt}(\varphi)$'dir. Demek ki $|V| - a \leq 5\, \mathrm{opt}(\varphi)$ ve $\alpha = 5$ olur.

*Adım 4, MAX-CUT.* $G = (V, E)$, 2. maddedeki gibi bir çizge olsun. $m \geq 1$ olduğundan adım 2'nin çizgelerinde $V \neq \emptyset$'dir. $a$, en büyük bir bağımsız kümenin büyüklüğü ve $d = 194$ olsun. $u$'nun derecesi için $d_u$ yazın. $G$'den, iki yeni $s$, $s'$ köşesiyle bir $H$ çizgesi kurun.

- $d_u < 2$ ise $2 - d_u$ tane $us$ ayrıtı ekleyin. $d_u > 2$ ise $d_u - 2$ tane $us'$ ayrıtı ekleyin. $D$, bütün bu $us'$ ayrıtlarının sayısı olsun.
- $D$ tane $ss'$ ayrıtı ekleyin.

$s$ ile $s'$'nün farklı taraflarda olduğu bir kesim alın ve $S \subseteq V$, $s$'nin karşı tarafındaki eski köşelerin kümesi olsun. $e(S)$, $G$'nin $S$ içindeki ayrıtlarının sayısı olsun. $G$'nin kesimdeki ayrıtlarının sayısı $\sum_{u \in S} d_u - 2e(S)$'dir. $us$ ayrıtları $u \in S$ için, $us'$ ayrıtları $u \notin S$ için kesilir. Demek ki kesimin ayrıt sayısı şudur:
$$
D + \sum_{u \in S} (2 - d_u) + D + \sum_{u \in S} d_u - 2e(S) = 2D + 2\bigl(|S| - e(S)\bigr)
$$ {#eq:inap-cut-independent}
$s$ ile $s'$ aynı taraftaysa $s'$'yü öbür tarafa taşıyın. Bu, en çok $D$ ayrıt kaybettirir ve $D$ ayrıt kazandırır, dolayısıyla her zaman farklı taraflarda olduklarını varsayabiliriz. $S$ içindeki her ayrıtın bir ucunu çıkarın. En az $|S| - e(S)$ köşeli bir bağımsız küme kalır. Demek ki $H$'nin en büyük kesiminin $2D + 2a$ ayrıtı vardır ve bundan $r$ ayrıt eksik olan bir kesim, en az $a - r/2$ köşeli bir bağımsız küme verir.

$H$ çizgesinin paralel ayrıtları vardır. $H$'nin her $uv$ ayrıtının yerine, iki yeni köşeyle bir $u, p, q, v$ yolu koyun. Bu, paralel ayrıtı olmayan bir $H'$ çizgesi verir. $u$ ve $v$ farklı taraflardaysa üç ayrıttan en çok $3$'ü kesilir ve bu olanaklıdır. Aynı taraftaysalar en çok $2$'si kesilir ve bu da olanaklıdır. Demek ki $H'$'nün en büyük kesimi $H$'ninkinden $2|E_H|$ kadar büyüktür. $H'$'nün, en iyi değerden $r$ eksik olan bir kesimi, $H$'nin en iyi değerden en çok $r$ eksik olan bir kesimini verir. Birlikte $\beta = \frac12$ olur.

Geriye en iyi değerleri karşılaştırmak kalır. $G$'nin en çok $d|V|/2$ ayrıtı, $s$ ya da $s'$'ye giden en çok $d|V|$ ayrıt vardır ve $D \leq d|V|$'dir. Demek ki $\mathrm{opt}(H') \leq 3|E_H| \leq \frac{15d}{2} |V|$ olur. Köşeleri birer birer bir kümeye koyun ve her seferinde komşularını çıkarın. Bu, en az $|V|/(d + 1)$ köşeli bir bağımsız küme verir. Demek ki $\mathrm{opt}(H') \leq \frac{15d(d + 1)}{2}\, a$ olur. $\alpha = \frac{15d(d+1)}{2}$ sabiti büyüktür, ama bir sabittir.

*Kesin değerler.* $\varphi$'nin $m$ tümcesi olsun ve adım 1, 2 ve 4'ü birbiri ardına uygulayın. O zaman $H'$'nün en büyük kesiminin $2D + 2(\mathrm{opt}(\varphi) + E') + 2|E_H|$ ayrıtı vardır. Demek ki $\varphi$ ancak ve ancak $H'$'nün $2D + 2(m + E') + 2|E_H|$ ayrıtlı bir kesimi varsa sağlanabilirdir. Buna göre MAX-CUT'ın karar biçimi $\mathrm{NP}$-tamdır.
:::

@ex:inap-eight-clauses için $G_\varphi$ çizgesinin $24$ köşesi vardır ve her birinin $2 + 4 = 6$ komşusu vardır. En büyük bağımsız kümelerinin $7$, en küçük köşe örtülerinin $17$ köşesi vardır.

::: pitfall pit:inap-complement (Tümleyen büyük bir en iyi değer ister)
Bir köşe örtüsü bir bağımsız kümenin tümleyenidir, ama bu genel olarak oranları taşımaz. $n$ köşeli tam çizgede en küçük köşe örtüsünün $n - 1$ köşesi vardır ve $n$ köşenin hepsi, neredeyse o kadar küçük olan bir örtüdür. Onun tümleyeni boş bağımsız kümedir ve bu hiçbir işe yaramaz. L-indirgeme işler, çünkü en büyük bağımsız küme bütün köşelerin sabit bir oranıdır. Adım 3'te bu, $\mathrm{opt}(\varphi) \geq m/2$ ve $|V| \leq 3m$'den çıkar: köşelerin en az altıda biri bağımsızdır.
:::

::: check chk:inap-gaps
1. Bir çizge ailesinde evet örneklerinin en çok $\frac23 n$ köşeli bir köşe örtüsü vardır, hayır örneklerinde ise her köşe örtüsünün $\frac34 n$'den fazla köşesi vardır. Aralık problemi $\mathrm{NP}$-zorsa @lem:inap-gap hangi oranları dışlar?
2. Adım 1'de ispat, her tümce çiftinin üç kez yazılmasını nerede kullanır?
3. @eq:inap-cut-independent ifadesini, $S = \{u\}$ ve $S = \{u, v\}$ ile bir üçgen için hesaplayın.
:::
