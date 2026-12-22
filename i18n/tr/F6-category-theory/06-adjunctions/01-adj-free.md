---
title: Serbest ve unutkan
source: content/F6-category-theory/06-adjunctions/01-adj-free.md
source_hash: "b9dfa4c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Serbest nesne, bir üreteç kümesinin verebileceği en genel nesnedir. Bu kısımda serbest grubun evrensel özelliğini hom-kümeleri arasında bir birebir örten fonksiyon olarak yazıyoruz ve bu fonksiyonun doğal olduğunu kontrol ediyoruz. Serbest Abel grubu, serbest modül ve polinom halkası aynı örüntüyü izler.

## Serbest grup

$S$ bir küme olsun. Serbest grup $F(S)$, $s \in S$ için $s$ ve $s^{-1}$ harflerindeki indirgenmiş kelimelerin grubudur (A3, Bölüm 11). Her harf uzunluğu bir olan bir kelimedir, bu yüzden şu fonksiyon vardır:
$$ \eta_S \colon S \to U(F(S)), \qquad s \mapsto s , $$
burada $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktördür. @ex:fnt-free gereğince $F$, $\mathsf{Set} \to \mathsf{Grp}$ yönünde bir funktördür: bir $u \colon S' \to S$ fonksiyonu, her $s'$ harfini $u(s')$ ile değiştirip indirgeyen $F(u)$ homomorfizmasını verir.

A3, serbest grubun evrensel özelliğini ispatladı (@thm:pres-universal): bir $G$ grubu ve bir $f \colon S \to G$ fonksiyonu için, her $s \in S$ için $\bar f(s) = f(s)$ olacak şekilde tek bir $\bar f \colon F(S) \to G$ homomorfizması vardır. Şimdi bunu iki hom-kümesi hakkında bir ifade olarak okuyoruz. $\mathsf{Grp}(F(S), G)$ kümesi $F(S) \to G$ homomorfizmalarını, $\mathsf{Set}(S, U(G))$ kümesi ise $S$'den $G$'nin alttaki kümesine giden bütün fonksiyonları içerir.

::: proposition prop:adj-free-group (Hom-kümeleri arasında birebir örten fonksiyon olarak serbest grup)
Her $S$ kümesi ve her $G$ grubu için
$$ \varphi_{S, G} \colon \mathsf{Grp}(F(S), G) \to \mathsf{Set}(S, U(G)), \qquad h \mapsto U(h) \circ \eta_S , $$
fonksiyonu birebir örtendir. Bu fonksiyon $S$'de ve $G$'de doğaldır: $u \colon S' \to S$ fonksiyonları ve $k \colon G \to G'$ homomorfizmaları için,
$$ \varphi_{S', G'}(k \circ h \circ F(u)) = U(k) \circ \varphi_{S, G}(h) \circ u . $$
:::

::: proof
$U(h) \circ \eta_S$ fonksiyonu $s$'yi $h(s)$'ye gönderir, yani $h$'nin harflere kısıtlamasıdır. @thm:pres-universal gereğince her $f \colon S \to U(G)$ fonksiyonu tek bir $\bar f$ homomorfizmasının kısıtlamasıdır. Dolayısıyla $\varphi_{S, G}$ örtendir, çünkü $f = \varphi_{S, G}(\bar f)$. Aynı zamanda birebirdir, çünkü aynı kısıtlamaya sahip iki homomorfizma eşittir.

Doğallık için $s' \in S'$ alalım. $F(u)$ homomorfizması $s'$ harfini $u(s')$ harfine gönderir. Böylece
$$ (k \circ h \circ F(u))(s') = k(h(u(s'))) = \big(U(k) \circ \varphi_{S, G}(h) \circ u\big)(s') , $$
olur ve $S' \to U(G')$ yönündeki iki fonksiyon aynıdır.
:::

::: lean prop:adj-free-group
:::

@fig:adj-free içindeki resim, $S = \{a, b\}$ ve $G = S_3$ için bu birebir örten fonksiyonu gösterir. $\varphi(a) = (1\,2)$ ve $\varphi(b) = (1\,2\,3)$ olsun ve $\bar\varphi$, bu değerlerin tanımladığı homomorfizma olsun. Permütasyonları A3'teki gibi sağdan sola bileşkeleriz. Böylece $\bar\varphi(ab) = (1\,2)(1\,2\,3) = (2\,3)$ olur, çünkü $1 \mapsto 2 \mapsto 1$, $2 \mapsto 3 \mapsto 3$ ve $3 \mapsto 1 \mapsto 2$. Aynı şekilde $\bar\varphi(ba) = (1\,3)$ ve $\bar\varphi(b^2) = (1\,3\,2)$ bulunur. $S_3$'ün her elemanı bir değerdir, bu yüzden $\bar\varphi$ örtendir.

Bu birebir örten fonksiyon homomorfizmaları sayar. $\{a, b\} \to S_3$ yönündeki bir fonksiyon, $S_3$'ün elemanlarından oluşan bir ikilidir. Bu yüzden $F(\{a, b\}) \to S_3$ yönünde $6^2 = 36$ homomorfizma vardır. Genel olarak, $n$ harfli serbest gruptan sonlu bir $G$ grubuna giden homomorfizmaların sayısı $|G|^n$ kadardır.

## Doğallık neden önemlidir

İki hom-kümesi arasındaki bir birebir örten fonksiyon tek başına az şey söyler: aynı büyüklükteki iki küme arasında her zaman birebir örten fonksiyonlar vardır. $\varphi$ fonksiyonu yararlıdır, çünkü seçimlere bağlı değildir. @prop:adj-free-group içindeki eşitlik, $\varphi$'yi almadan önce ya da sonra üreteç kümesini veya hedef grubu değiştirebileceğimizi ve aynı sonucu elde edeceğimizi söyler.

$G$'de doğallığın bir kullanımı şöyledir. $h \colon F(S) \to G$ bir homomorfizma ve $k \colon G \to G'$ da bir homomorfizma olsun. O zaman $k \circ h$, harflerdeki değerleri $k(h(s))$ olan homomorfizmadır. $S$'de doğallık, üreteçler için aynı şeyi söyler. Bir alt kümenin $u \colon S' \to S$ içerme fonksiyonu için $h \circ F(u)$, $h$'nin $S'$ ile üretilen alt gruba kısıtlamasıdır ve harflerdeki değerleri $h$'nin değerleridir.

Doğallık birebir örten fonksiyonu da belirler. Yoneda lemması (@cor:yon-covariant) gereğince, $\mathsf{Grp}(F(S), -) \cong \mathsf{Set}(S, U(-))$ doğal birebir örten fonksiyonu $1_{F(S)}$'in görüntüsüyle belirlenir. Bu görüntü $\eta_S$'dir, yani her harfi kendisine gönderen fonksiyondur. @sec:adj-definition bunu eşlenikliğin birimi yapar.

## Üç serbest nesne daha

Bir nesnenin herhangi bir türden tabanı olduğunda aynı ispat işler. Her durumda bir $U$ unutkan funktörünün ters yönde giden bir serbest funktörü vardır. Bir $S$ kümesinden $U(Y)$'ye giden bir fonksiyon, $F(S)$'ten $Y$'ye giden bir morfizmaya tek bir biçimde genişler.

::: example ex:adj-free-three (Serbest Abel grupları, serbest modüller ve polinom halkaları)
1. *Serbest Abel grupları.* Bir $S$ kümesi için $\mathbb{Z}^{(S)}$, sonlu bir kümenin dışında sıfır olan $S \to \mathbb{Z}$ fonksiyonlarının grubu olsun ve tabanı $e_s$ olsun (@ex:fnt-free). Sonlu $S$ için bu, $|S|$ elemanlı bir tabanı olan [[free-abelian-group|serbest Abel grubudur]] (A3, @def:fab-free-abelian). Bir $A$ Abel grubu için $h \colon \mathbb{Z}^{(S)} \to A$ homomorfizması $h(e_s)$ değerleriyle belirlenir ve her değer seçimi ortaya çıkar. Böylece $h \mapsto (s \mapsto h(e_s))$, $\mathsf{Ab}(\mathbb{Z}^{(S)}, A) \cong \mathsf{Set}(S, U(A))$ yönünde bir birebir örten fonksiyondur.
2. *Serbest modüller.* $R$ bir halka olsun. $R^{(S)}$ modülü, tabanı $(e_s)_{s \in S}$ olan bir [[free-module|serbest modüldür]]. A4, @thm:modh-free-universal gereğince $R^{(S)} \to N$ yönündeki bir $R$-doğrusal dönüşüm, $N$'nin elemanlarından oluşan bir $(n_s)$ ailesiyle aynıdır. Dolayısıyla $\mathsf{Mod}_R(R^{(S)}, N) \cong \mathsf{Set}(S, U(N))$ olur. Madde 1, $R = \mathbb{Z}$ durumudur.
3. *Polinom halkaları.* $A$ değişmeli bir halka olsun. A4, @prop:pring-universal ve $R = \mathbb{Z}$ ile, bir $\mathbb{Z}[x] \to A$ halka homomorfizması $x$'in görüntüsüyle belirlenir ve her görüntü ortaya çıkar, çünkü $\mathbb{Z} \to A$ homomorfizması tektir. Böylece $\mathsf{CRing}(\mathbb{Z}[x], A) \cong \mathsf{Set}(\{x\}, U(A))$ olur. $n$ üzerinden tümevarımla aynısı $n$ değişkenli [[polynomial-ring|polinom halkası]] için de geçerlidir: $\mathsf{CRing}(\mathbb{Z}[x_1, \dots, x_n], A) \cong \mathsf{Set}(\{x_1, \dots, x_n\}, U(A))$. Herhangi bir $S$ kümesi için $\mathbb{Z}[S]$, $s \in S$ olmak üzere $x_s$ değişkenlerindeki polinomların halkası olsun. Her polinom sonlu sayıda değişken içerir, bu yüzden sonlu durum $\mathsf{CRing}(\mathbb{Z}[S], A) \cong \mathsf{Set}(S, U(A))$ sonucunu verir.

Her durumda birebir örten fonksiyon, üreteçlere kısıtlamadır ve doğallık @prop:adj-free-group içindeki gibi kontrol edilir.
:::

Bir durum daha serbest monoiddir. Bir $S$ kümesi için $S^\ast$, $S$'nin harflerindeki $s_1 s_2 \cdots s_n$ sonlu kelimelerinin kümesi olsun. Boş kelime birim, art arda yazma ise çarpım olsun. Bir $h \colon S^\ast \to M$ monoid homomorfizması $s_1 \cdots s_n$'yi $h(s_1) \cdots h(s_n)$'ye göndermek zorundadır ve herhangi $h(s)$ değerleri bu formülle bir homomorfizma verir. Dolayısıyla $\mathsf{Mon}(S^\ast, M) \cong \mathsf{Set}(S, U(M))$ olur. Burada indirgeme gerekmez, çünkü sadeleşecek ters yoktur.

## Serbest biçimi olmayan nesneler

Her unutkan funktörün bir serbest funktörü olmaz. Bir $S$ kümesi tarafından üretilen bir cisim, bir $S \to K(S)$ fonksiyonuna sahip bir $K(S)$ cismi olurdu ve bir $L$ cismine giden her $S \to L$ fonksiyonu tek bir $K(S) \to L$ cisim homomorfizmasına genişlerdi. $S = \varnothing$ alalım. O zaman $K(\varnothing)$'den her cisme tek bir homomorfizma vardır. Bir cisim homomorfizması birebirdir ve karakteristiği korur. Bu yüzden $K(\varnothing)$, karakteristikleri $2$ ve $0$ olan hem $\mathbb{F}_2$'ye hem de $\mathbb{Q}$'ya gider. Bu mümkün değildir, dolayısıyla cisimlerden kümelere giden unutkan funktörün serbest funktörü yoktur. @sec:adj-preserves bu türden genel bir test verir.

::: check chk:adj-free
1. $3$ harfli serbest gruptan $\mathbb{Z}/2$'ye kaç homomorfizma vardır? Serbest Abel grubu $\mathbb{Z}^3$'ten $\mathbb{Z}/2$'ye kaç homomorfizma vardır?
2. @fig:adj-free içindeki gibi $\varphi(a) = (1\,2)$ ve $\varphi(b) = (1\,2\,3)$ olsun. $\bar\varphi(a b a^{-1})$ değerini hesaplayın.
3. $u \colon \{c\} \to \{a, b\}$, $c$'yi $b$'ye göndersin. $F(u) \colon F(\{c\}) \to F(\{a, b\})$ homomorfizmasını açıklayın ve @fig:adj-free içindeki $\bar\varphi$ için $\varphi(\bar\varphi \circ F(u))$ değerini hesaplamak üzere @prop:adj-free-group önermesini kullanın.
:::
