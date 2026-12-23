---
title: "Regüler fonksiyonlar"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/02-mrat-regular.md
source_hash: "ab69f502"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuazi projektif varyeteler

Afin doğru, projektif doğru ve orijini çıkarılmış düzlem aynı teoriye ait olmalıdır. Üçü de projektif varyetelerin açık alt kümeleridir.

::: definition def:mrat-quasi-projective (Kuazi projektif varyete)
Bir $Z \subseteq \mathbb{P}^n$ projektif varyetesinin bir $X$ açık alt kümesine, $\mathbb{P}^n$'nin bir alt kümesi olarak taşıdığı Zariski topolojisiyle birlikte, **kuazi projektif varyete** (quasi-projective variety) denir.
:::

::: lean def:mrat-quasi-projective
:::

Projektif varyeteler kuazi projektiftir. $\mathbb{A}^n$'yi $\mathbb{P}^n$'nin $U_0$ standart afin parçası olarak görürüz. O zaman bir $X \subseteq \mathbb{A}^n$ varyetesi, projektif kapanışının $\overline{X} \cap U_0$ açık alt kümesidir, dolayısıyla kuazi projektiftir. Kuazi projektif bir varyetenin açık bir alt kümesi kuazi projektiftir, kapalı bir alt kümesi de öyledir. Bölüm 1'deki gibi varyeteler indirgenebilir olabilir. Bir ifade indirgenemez bir varyete gerektirdiğinde bunu söyleriz.

Aynı dereceden iki formun $G/H$ oranının, $H(a) \ne 0$ olan her $p = [a]$ noktasında bir değeri vardır, çünkü koordinatlardaki bir $\lambda$ çarpanı sadeleşir. Her noktanın yakınında izin verdiğimiz fonksiyonlar bunlardır.

::: definition def:mrat-regular (Regüler fonksiyon)
$X \subseteq \mathbb{P}^n$ kuazi projektif bir varyete olsun. Bir $f : X \to k$ fonksiyonuna, her $p \in X$ için şu koşul sağlanıyorsa **regüler fonksiyon** (regular function) denir. $p$'nin öyle bir $U \subseteq X$ açık komşuluğu ve aynı dereceden öyle iki $G$ ve $H$ formu vardır ki $H$'nin $U$ içinde sıfırı yoktur ve $U$ üzerinde $f = G/H$ olur. Bir $U \subseteq X$ açık kümesi üzerindeki regüler fonksiyonlar $\mathcal{O}_X(U)$ kümesini oluşturur.
:::

::: lean def:mrat-regular
:::

Regüler fonksiyonların toplamları ve çarpımları regülerdir, dolayısıyla $\mathcal{O}_X(U)$ bir $k$-cebiridir. Regüler bir $f$ fonksiyonunun sıfırı yoksa $1/f = H/G$ regülerdir. Tanım yereldir: bir fonksiyon, $U$'nun bir açık örtüsünün her kümesi üzerinde regüler olduğu anda $U$ üzerinde regülerdir.

$\mathbb{A}^n = U_0$'ın bir alt kümesi üzerinde formların yerine polinomları kullanabiliriz. Orada $G/H$'nin değeri, $G(1, x_1, \dots, x_n)/H(1, x_1, \dots, x_n)$ oranının değeridir. Tersine, homojenleştirip $x_0$'ın bir kuvvetiyle çarptığımızda polinomların bir $g/h$ oranı, aynı dereceden formların bir oranı olur. Aynısı öteki $U_i$ parçalarında da geçerlidir.

::: lemma lem:mrat-continuous (Regüler fonksiyonların sıfırları ve eşitliği) {lean="none: Mathlib has no regular functions on quasi-projective varieties, so their zero sets and their equality on dense sets have no statement there"}
$X$ kuazi projektif bir varyete ve $f, g \in \mathcal{O}_X(X)$ olsun. $f$'nin sıfır kümesi $X$ içinde kapalıdır. $X$'in yoğun bir alt kümesi üzerinde $f = g$ ise $f = g$ olur.
:::

::: proof
$X$'in bir alt kümesi, bir açık örtünün her kümesiyle kesişimi orada kapalıysa kapalıdır. $f = G/H$ olan bir $U$ kümesi üzerinde sıfır kümesi $V(G) \cap U$'dur ve bu, $U$ içinde kapalıdır. İkinci iddia için birincisini $f - g$'ye uygulayın. Bunun sıfır kümesi kapalı ve yoğundur.
:::

## Afin varyeteler üzerindeki fonksiyonlar

Artık bir $X$ afin varyetesi için iki tür fonksiyonumuz var: Bölüm 1'in, $k[X]$'i oluşturan polinom fonksiyonları ve regüler fonksiyonlar. Regüler fonksiyon tanımı birçok farklı orana izin verir. Sonraki teorem, bunların toplamda yeni bir şey getirmediğini söyler.

::: theorem thm:mrat-affine-regular (Bir afin varyete üzerindeki regüler fonksiyonlar) {lean="none: Mathlib has no regular functions on a principal open set of an affine variety as sets of points, so their description by b/a^m is not there"}
$X \subseteq \mathbb{A}^n$ bir afin varyete ve $a \in k[X]$ olsun. $D(a)$ esas açık kümesi üzerindeki bir fonksiyon, ancak ve ancak $b \in k[X]$ ve $m \ge 0$ olmak üzere $b/a^m$ biçimindeyse regülerdir. Demek ki $\mathcal{O}_X(D(a)) = k[X]_a$ ve özel olarak $\mathcal{O}_X(X) = k[X]$ olur.
:::

::: proof
Bir $b/a^m$ fonksiyonu, paydasının $D(a)$ içinde sıfırı olmayan bir polinom oranıdır, dolayısıyla regülerdir. Tersine, $f$, $D(a)$ üzerinde regüler olsun.

*Her noktanın yakınında bir payda.* $p \in D(a)$ olsun. $p$'nin öyle bir $U \subseteq D(a)$ komşuluğu ve öyle $g, h \in k[X]$ vardır ki $h$'nin $U$ içinde sıfırı yoktur ve $U$ üzerinde $f = g/h$ olur. Esas açık kümeler topolojinin bir tabanıdır, dolayısıyla $p \in D(e) \subseteq U$ olan bir $e \in k[X]$ vardır. $g_p = eg$ ve $h_p = eh$ koyun. O zaman $h_p(p) \ne 0$ olur ve şunu iddia ediyoruz:
$$ f\,h_p = g_p \quad \text{şu kümenin her noktasında: } D(a) . $$ {#eq:mrat-one-denominator}
$D(e)$ içinde $f = g/h$ olduğundan bu geçerlidir. $D(e)$'nin dışında $e = 0$'dır, dolayısıyla iki taraf da $0$'dır.

*Sonlu sayıda nokta yeter.* Bütün $p \in D(a)$ noktaları için alınan $h_p$ fonksiyonlarının $D(a)$ içinde ortak sıfırı yoktur. Demek ki $a$, $h_p$'lerin $X$ içindeki her ortak sıfırında sıfır olur. Nullstellensatz gereğince (@thm:avar-dictionary) $a$'nın bir kuvveti, $h_p$'lerin ürettiği idealin içindedir:
$$ a^m = c_1h_{p_1} + \dots + c_rh_{p_r} , \qquad c_i \in k[X] . $$
Bu toplam sonludur ve $D(h_{p_1}), \dots, D(h_{p_r})$ kümeleri $D(a)$'yı zaten örter.

*Yapıştırma.* $f$ ile çarparız ve @eq:mrat-one-denominator eşitliğini kullanırız. $D(a)$ üzerinde şunu elde ederiz:
$$ a^mf = c_1h_{p_1}f + \dots + c_rh_{p_r}f = c_1g_{p_1} + \dots + c_rg_{p_r} . $$
Sağ taraf $k[X]$'in bir $b$ elemanıdır, dolayısıyla $f = b/a^m$ olur. $a = 1$ için bu, son ifadedir. $k[X]_a$'nın farklı elemanları $D(a)$ üzerinde farklı fonksiyonlardır (@prop:avar-principal).
:::

İspat, $X$'in indirgenemez olmasını kullanmaz. Bunun nedeni $e$ ile çarpan adımdır: bu adım, $X$'in, $g/h$ hakkında hiçbir şey bilmediğimiz kısımlarında @eq:mrat-one-denominator eşitliğinin iki tarafını da sıfır yapar.

## Bütün küme için formülü olmayan bir fonksiyon

Esas olmayan bir açık küme üzerinde tek bir oran yetmeyebilir.

::: example ex:mrat-two-formulas (İki oran, tek bir fonksiyon)
$X = V(xw - yz) \subseteq \mathbb{A}^4$ olsun. $X$'in noktaları, satırları $(x, y)$ ve $(z, w)$ olan ve determinantı $0$ olan matrislerdir. $U = D(y) \cup D(w)$ açık kümesi üzerinde şunu koyun:
$$ f = \frac{x}{y} \ \text{ eğer } y \ne 0 , \qquad f = \frac{z}{w} \ \text{ eğer } w \ne 0 . $$
İkisi de $0$ değilse, $xw = yz$ olduğundan iki değer çakışır (@fig:mrat-local). Demek ki $f$, $U$ üzerinde regülerdir. Değeri, matrisin birinci sütununu ikincinin $\lambda$ katı yapan $\lambda$ sayısıdır.

$g, h \in k[X]$ olmak üzere tek başına hiçbir $g/h$ oranı $f$'yi $U$'nun tamamında vermez. Böyle bir oranın bulunduğunu ve $h$'nin $U$ içinde sıfırı olmadığını varsayın. $\lambda \in k$ için $E_\lambda \subseteq X$, birinci sütunu ikincinin $\lambda$ katı olan matrislerin düzlemi olsun. Bunun koordinatları $y$ ve $w$'dir ve $U$'nun tümleyeniyle yalnızca $0$ sıfır matrisinde kesişir. $E_\lambda$ üzerinde $h$ polinomunun en çok bir sıfırı vardır. İki değişkenli, sabit olmayan bir polinomun sonsuz sayıda sıfırı vardır, dolayısıyla $h$, $E_\lambda$ üzerinde $h(0)$ sabitidir ve $h(0) \ne 0$'dır. Bu her $\lambda$ için geçerlidir ve $U$'nun her noktası bir $E_\lambda$'nın içindedir. Bu nedenle $U$ üzerinde $f = g/h(0)$ bir polinom fonksiyonudur. $0$ noktası çıkarılmış $E_\lambda$ üzerinde değeri $\lambda$'dır, dolayısıyla $0$'da da değeri $\lambda$'dır. Ama $0$ bütün $E_\lambda$ düzlemlerinin içindedir, bu bir çelişkidir.
:::

::: figure fig:mrat-local {fig=g7-mrat-local width=0.8}
@ex:mrat-two-formulas içindeki $f$ fonksiyonu. $D(y)$ üzerinde $x/y$'dir, $D(w)$ üzerinde $z/w$'dir ve iki kümenin örtüştüğü yerde oranlar çakışır. İki kümenin de dışında, yani $y = w = 0$ olan yerde, fonksiyonun değeri yoktur.
:::

## Bir noktanın yerel halkası

Bazen yalnızca bir noktanın yakınındaki davranış önemlidir. Her biri $p$'nin bir açık komşuluğu üzerinde verilen iki regüler fonksiyon, $p$'nin bir komşuluğu üzerinde çakışıyorsa *$p$'nin yakınında eşittir*. $p$'nin yakınındaki fonksiyonların sınıfları bir $\mathcal{O}_{X,p}$ halkası oluşturur. $p$'deki değeri $0$ olan sınıflar bir $\mathfrak{m}_p$ ideali oluşturur. $\mathfrak{m}_p$'nin dışındaki her sınıf tersinirdir, çünkü $f \ne 0$ olan yerde $1/f$ regülerdir. Demek ki $\mathcal{O}_{X,p}$, maksimal ideali $\mathfrak{m}_p$ olan bir [[local-ring|yerel halkadır]] ve $p$'deki değeri almak $\mathcal{O}_{X,p}/\mathfrak{m}_p \cong k$ verir. Buna $X$'in $p$'deki *yerel halkası* deriz. $X$'in yerine $p$'nin bir açık komşuluğunu koyduğumuzda değişmez.

::: proposition prop:mrat-local-ring (Bir afin varyetenin yerel halkası) {lean="none: Mathlib has no local ring of a variety at a point as germs of regular functions, so its identification with the localization is not there"}
$X$ bir afin varyete, $p \in X$ ve $M \subseteq k[X]$, $p$'de sıfır olan fonksiyonların maksimal ideali olsun. O zaman $\mathcal{O}_{X,p}$, A7, @def:lclz-at-prime tanımındaki $k[X]_M$ yerelleştirmesidir.
:::

::: proof
$h(p) \ne 0$ olan bir $g/h$ kesri $\mathcal{O}_{X,p}$ içinde bir sınıf verir ve @def:mrat-regular gereğince her sınıf bu yolla ortaya çıkar. $g/h$'nin $0$ sınıfını verdiğini varsayın. O zaman $g$, $e(p) \ne 0$ olan bir $D(e)$ üzerinde sıfırdır. Demek ki $k[X]$ içinde $eg = 0$ ve $k[X]_M$ içinde $g/h = 0$ olur.
:::

::: check chk:mrat-regular
1. $\operatorname{char} k \ne 2$ iken $\mathbb{A}^2$ içindeki $C$ çemberi üzerinde, $f = (1 - x)/y$ için $(1, 0)$'da tanımlı olan bir oran bulun. $f(1, 0)$ nedir?
2. $\mathbb{A}^1 \setminus \{ 0, 1 \}$ üzerinde hangi fonksiyonlar regülerdir?
3. $X = V(xy) \subseteq \mathbb{A}^2$ ve $p = (1, 0)$ olsun. $\mathcal{O}_{X,p}$ içinde $y$'nin $0$ olduğunu gösterin.
:::
