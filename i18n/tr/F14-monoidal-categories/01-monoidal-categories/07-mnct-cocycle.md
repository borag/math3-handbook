---
title: Aşikâr olmayan birleştiriciler
source: content/F14-monoidal-categories/01-monoidal-categories/07-mnct-cocycle.md
source_hash: "7d8f0811"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün örneklerimizde birleştirici yalnızca parantezlerin yerini değiştirir. Vektör uzayları için beşgen $-\alpha$ ile sağlanmadı. Bir derecelendirme varsa skaler, derecelere bağlı olabilir. $G$, etkisiz elemanı $1$ olan bir grup ve $\omega \colon G^3 \to K^\times$, $K$'nin sıfırdan farklı elemanlarına giden bir dönüşüm olsun. $G$-dereceli uzaylar üzerinde, şunu tanımlarız:
$$ \alpha^\omega \colon (U \otimes V) \otimes W \to U \otimes (V \otimes W) , \qquad (u \otimes v) \otimes w \mapsto \omega(a, b, c) \, u \otimes (v \otimes w) $$ {#eq:mnct-alpha-omega}
burada $u \in U_a$, $v \in V_b$ ve $w \in W_c$'dir. Bu, hangi $\omega$'lar için bir monoidal kategoridir?

## $\omega$ için denklem

::: definition def:mnct-cocycle (Koçevrim, kosınır)
$G$ bir grup ve $K$ bir cisim olsun. Bir $\omega \colon G^3 \to K^\times$ dönüşümüne, aşağıdaki eşitlik sağlanıyorsa, $G$ için $K^\times$ değerli bir **grubun 3-koçevrimi** (3-cocycle of a group) denir:
$$ \omega(b, c, d) \, \omega(a, bc, d) \, \omega(a, b, c) = \omega(a, b, cd) \, \omega(ab, c, d) $$ {#eq:mnct-cocycle}
burada eşitlik bütün $a, b, c, d \in G$ için istenir. Bütün $a, b \in G$ için $\omega(a, 1, b) = 1$ ise $\omega$ normalleştirilmiştir. Bir $\beta \colon G^2 \to K^\times$ dönüşümünün kosınırı şu dönüşümdür:
$$ \partial \beta (a, b, c) = \frac{\beta(b, c) \, \beta(a, bc)}{\beta(ab, c) \, \beta(a, b)} . $$ {#eq:mnct-coboundary}
:::

Koçevrimlerin çarpımları ve tersleri koçevrimdir. Normalleştirilmiş bir koçevrimde, üç argümandan biri $1$ olur olmaz değer $1$'dir. Bunu görmek için @eq:mnct-cocycle içinde önce $b = 1$ koyun, bu $\omega(1, c, d) = 1$ verir; sonra $c = 1$ koyun, bu da $\omega(a, b, 1) = 1$ verir.

::: theorem thm:mnct-vec-omega (Bir koçevrimle dereceli uzaylar)
$\omega \colon G^3 \to K^\times$ bir dönüşüm olsun. O zaman $\alpha^\omega$, $G$-dereceli uzayların bir doğal izomorfizmasıdır.

1. Beşgen, $\alpha^\omega$ için ancak ve ancak $\omega$ bir 3-koçevrim ise sağlanır.
2. Üçgen, $\alpha^\omega$ ve alışılmış birim dönüşümleri $\lambda$ ve $\rho$ için ancak ve ancak bütün $a, b \in G$ için $\omega(a, 1, b) = 1$ ise sağlanır.

Böylece her normalleştirilmiş 3-koçevrim $\omega$ için dereceli uzaylar $\alpha^\omega$, $\lambda$ ve $\rho$ ile bir doğrusal monoidal kategori oluşturur. Bu kategoriye $\mathsf{Vect}_K(G, \omega)$ deriz.
:::

::: proof
$(U \otimes V) \otimes W$ uzayı, $(U_a \otimes V_b) \otimes W_c$ uzaylarının direkt toplamıdır ve bunların her birinin üzerinde $\alpha^\omega$, $\alpha$ ile sıfırdan farklı bir skalerin çarpımıdır. Demek ki bir izomorfizmadır ve dereceleri korur. Dereceli uzayların morfizmaları da dereceleri korur, bu yüzden bu skalerlerle değişmelidirler ve $\alpha^\omega$ doğaldır.

1. $u$, $v$, $w$ ve $x$'in dereceleri $a$, $b$, $c$ ve $d$ olsun. Her iki yol da $((u \otimes v) \otimes w) \otimes x$ elemanını $u \otimes (v \otimes (w \otimes x))$ elemanının bir katına gönderir. Uzun yolda üç ayrıt sırasıyla şu skalerleri verir: $\omega(a, b, c)$, sonra $v \otimes w$'nin derecesi $bc$ olduğundan $\omega(a, bc, d)$, sonra $\omega(b, c, d)$. Kısa yolda skalerler, $u \otimes v$'nin derecesi $ab$ olduğundan $\omega(ab, c, d)$, sonra $\omega(a, b, cd)$'dir. @eq:mnct-cocycle sağlanıyorsa iki yol bu vektörler üzerinde aynı sonucu verir ve bu vektörler uzayı gerer. Tersine, $K_a$, $K_b$, $K_c$ ve $K_d$ uzaylarını $1$ vektörleriyle alın. Yollar aynı sonucu veriyorsa skalerler eşittir.
2. $u$'nun derecesi $a$, $v$'nin derecesi $b$ olsun. $z \in K$ elemanının derecesi $1$'dir. O zaman $(1 \otimes \lambda) \circ \alpha^\omega$, $(u \otimes z) \otimes v$ elemanını $\omega(a, 1, b) \, u \otimes z v$ elemanına, $\rho \otimes 1$ ise $zu \otimes v$ elemanına gönderir. Bunlar bütün $u$, $z$ ve $v$ için ancak ve ancak $\omega(a, 1, b) = 1$ ise aynıdır.

$\alpha^\omega$, $\lambda$ ve $\rho$ dönüşümleri izomorfizmadır ve $\otimes$, vektör uzaylarında olduğu gibi morfizmalar üzerinde çift doğrusaldır.
:::

Normalleştirilmiş koçevrimlerle yetinirsek hiçbir şey kaybetmeyiz, çünkü her koçevrim, onu bir kosınırla çarptıktan sonra normalleştirilmiş olur (@exr:mnct-normalize).

## Koçevrim ne zaman önemlidir?

Çarpım dönüşümlerinin akıllıca bir seçimi $\omega$'yı ortadan kaldırabilir mi? Uzaylar ve dönüşümler üzerinde birim olan bir monoidal funktör arıyoruz.

::: proposition prop:mnct-coboundary (Kosınırlar kaldırılabilir)
$\omega$ ve $\omega'$, $G$'nin $K^\times$ değerli normalleştirilmiş 3-koçevrimleri olsun. Dereceli uzayların birim funktörü, ancak ve ancak $\omega'/\omega$ bir kosınır ise bir $\mathsf{Vect}_K(G, \omega) \to \mathsf{Vect}_K(G, \omega')$ güçlü monoidal funktörüne genişler.
:::

::: proof
$\varphi_{V, W} \colon V \otimes W \to V \otimes W$ bir doğal izomorfizma olsun. Boyutu $1$ olan $K_a \otimes K_b$ üzerinde bu, bir $\beta(a, b) \in K^\times$ skaleridir. $v \in V_a$ ve $w \in W_b$ için $K_a \to V$, $1 \mapsto v$ ve $K_b \to W$, $1 \mapsto w$ morfizmaları vardır. $\varphi$'nin bunlar için doğallığı $\varphi(v \otimes w) = \beta(a, b) \, v \otimes w$ verir. Tersine, her $\beta \colon G^2 \to K^\times$ dönüşümü bu formülle bir doğal izomorfizma verir. $\varphi_0 \colon K \to K$ dönüşümü bir $c \neq 0$ skaleridir.

Dereceleri $a$, $b$ ve $c'$ olan vektörler üzerinde @eq:mnct-lax-assoc denklemi şunu söyler:
$$ \omega(a, b, c') \, \beta(ab, c') \, \beta(a, b) = \beta(a, bc') \, \beta(b, c') \, \omega'(a, b, c') . $$ {#eq:mnct-omega-beta}
Burada soldaki $F(\alpha)$, $\alpha^\omega$'dır ve sağdaki $\alpha^{\omega'}$ hedefe aittir. Demek ki denklem ancak ve ancak $\omega'/\omega = \partial(\beta^{-1})$ ise sağlanır. Böyle bir funktör varsa $\omega'/\omega$ bir kosınırdır.

Tersine, $\omega'/\omega$ bir kosınır olsun ve onu $\partial(\beta^{-1})$ olarak yazalım. Geriye @eq:mnct-lax-unit ile verilen birim denklemleri kalır; bunlar bütün $a$ için $\beta(1, a) c = 1 = \beta(a, 1) c$ olduğunu söyler. @eq:mnct-omega-beta içinde $b = 1$ koyun. Her iki koçevrim de normalleştirilmiştir, bu yüzden $\beta(a, c') \beta(a, 1) = \beta(a, c') \beta(1, c')$ olur. Demek ki bütün $a$ ve $c'$ için $\beta(a, 1) = \beta(1, c')$'dür. Bütün bu değerler aynı $b_0$ sayısıdır ve $c = b_0^{-1}$ birim denklemlerini çözer.
:::

3-koçevrimlerin kosınırlara bölümü, $H^3(G, K^\times)$ grup kohomolojisidir. Bu olguyu kullanmıyoruz ama adların nedeni budur.

## İki elemanlı grubun işareti

$\mathbb{Z}/2 = \{0, 1\}$ yazarız ve işlem toplamadır. Etkisiz eleman şimdi $0$'dır.

::: proposition prop:mnct-z2 (Kaldırılamayan bir işaret)
$\omega \colon (\mathbb{Z}/2)^3 \to K^\times$, $\omega(1, 1, 1) = -1$ olan ve diğer yedi üçlüde $1$ değerini alan dönüşüm olsun. Bu, normalleştirilmiş bir 3-koçevrimdir. $K$'nin karakteristiği $2$ değilse $\omega$ bir kosınır değildir.
:::

::: proof
$\omega(a, b, c) = (-1)^{abc}$ olur. @eq:mnct-cocycle için üsleri $2$ modülüne göre karşılaştırırız. $2$ modülüne göre $b + c$ ile, tam sayıların bir toplamıyla olduğu gibi hesap yapabiliriz. Sol tarafın üssü şudur:
$$ bcd + a(b + c)d + abc = bcd + abd + acd + abc , $$
sağ tarafın üssü ise $ab(c + d) + (a + b)cd = abc + abd + acd + bcd$'dir. Bunlar eşittir. $(a, 0, c)$'deki değer $1$'dir, bu yüzden $\omega$ normalleştirilmiştir.

$\beta \colon (\mathbb{Z}/2)^2 \to K^\times$ herhangi bir dönüşüm olsun. @eq:mnct-coboundary gereğince şunlar sağlanır:
$$ \partial \beta(1, 1, 1) = \frac{\beta(1, 1) \, \beta(1, 0)}{\beta(0, 1) \, \beta(1, 1)} = \frac{\beta(1, 0)}{\beta(0, 1)} , \qquad \partial \beta(1, 0, 1) = \frac{\beta(0, 1) \, \beta(1, 1)}{\beta(1, 1) \, \beta(1, 0)} = \frac{\beta(0, 1)}{\beta(1, 0)} . $$
Demek ki her kosınır için $\partial \beta(1, 1, 1) \cdot \partial \beta(1, 0, 1) = 1$ olur. Ama $\omega(1, 1, 1) \, \omega(1, 0, 1) = -1$'dir ve $K$'de $-1 \neq 1$'dir.
:::

@fig:mnct-pentagon-z2 bunun neden işe yaradığını ve $-\alpha$'nın neden yaramadığını gösterir. Uzun yolda ortadaki ayrıtın çarpanı $\omega(1, 1 + 1, 1) = \omega(1, 0, 1) = 1$'dir, bu yüzden yalnızca iki işaret kalır ve bunlar birbirini götürür.

::: figure fig:mnct-pentagon-z2 {fig=f14-mnct-pentagon-z2 width=0.95}
$\mathbb{Z}/2$'de derecesi $1$ olan dört vektör için, @prop:mnct-z2 içindeki koçevrimle beşgen. Her köşe çarpanların derecelerini gösterir ve her ayrıtın üzerinde kendi $\omega$ değeri vardır. Değerlerin çarpımı her iki yolda da $1$'dir.
:::

::: example ex:mnct-sixteen (On altı denklem)
$\mathbb{Z}/2$ için @eq:mnct-cocycle koşulu $2^4 = 16$ denklemlik bir listedir. @prop:mnct-z2 içindeki $\omega$ için bunların on biri işaretsiz olarak $1 = 1$ der, beşi ise bir işaret içerir. $(a, b, c, d) = (0, 1, 1, 1)$, $(1, 0, 1, 1)$, $(1, 1, 0, 1)$ ve $(1, 1, 1, 0)$ için her iki tarafta birer $-1$ çarpanı vardır. Örneğin $(1, 1, 0, 1)$ için denklem şöyledir:
$$ \omega(1, 0, 1) \, \omega(1, 1, 1) \, \omega(1, 1, 0) = \omega(1, 1, 1) \, \omega(0, 0, 1) , \qquad 1 \cdot (-1) \cdot 1 = (-1) \cdot 1 . $$
$(1, 1, 1, 1)$ için denklem şekildeki denklemdir ve $(-1) \cdot 1 \cdot (-1) = 1 \cdot 1$ biçimindedir.

$2^8 = 256$ tane $(\mathbb{Z}/2)^3 \to \{1, -1\}$ fonksiyonu vardır. Bir program hepsini dener. Tam olarak $8$ tanesi koçevrimdir ve bunların $2$ tanesi normalleştirilmiştir: $1$ sabiti ve $\omega$.
:::

## Beşgen için bir program

$n$ elemanlı sonlu bir grup için bir bilgisayar, @eq:mnct-cocycle ile verilen $n^4$ denklemi kontrol edebilir. $\omega$'nın değerleri, mertebesi $m$ olan bir $\zeta$ birim kökünün kuvvetleri olsun. $\omega(a, b, c) = \zeta^{w(a, b, c)}$ değerinin $w(a, b, c)$ üssünü $m$ modülüne göre saklarız, böylece çarpımlar toplamlara dönüşür. `cocycle` paketi, grubun `g` çarpım tablosuyla her dörtlü için şunu hesaplar:

```go file=examples/F14/cocycle/cocycle.go region=pentagon
ab, bc, cd := g[a][b], g[b][c], g[c][d]
long = w(a, b, c) + w(a, bc, d) + w(b, c, d)
short = w(ab, c, d) + w(a, b, cd)
```

ve `long` ile `short` değerlerini $m$ modülüne göre karşılaştırır. $\mathbb{Z}/n$ için toplamadaki elde, işareti genelleştiren koçevrimler verir (@exr:mnct-z3).

$\mathsf{Vect}_K(G, \omega)$ kategorilerinin nesneleri, morfizmaları ve çarpımları dereceli uzaylarınkiyle aynıdır, yalnızca birleştiricileri farklıdır. Bölüm 2, bir monoidal kategoriyi bir iskelet üzerinde katı yapmanın her zaman mümkün olmadığını göstermek için bu işareti kullanır. Bölüm 5'te, bunlardan hangilerinde $V \otimes W$'nin çarpanlarını değiş tokuş etmenin doğal bir yolunun bulunduğu sorusu geri döner.

::: check chk:mnct-cocycle
1. @eq:mnct-cocycle denklemini $\mathbb{Z}/2$ ve $(a, b, c, d) = (0, 1, 1, 1)$ için, @prop:mnct-z2 içindeki $\omega$ ile yazın.
2. $K$'nin karakteristiği $2$ ise $\omega$ neden bir kosınırdır?
3. $G^3$ üzerindeki $\omega = -1$ sabit dönüşümü bir koçevrim midir? @sec:mnct-opening ile karşılaştırın.
:::
