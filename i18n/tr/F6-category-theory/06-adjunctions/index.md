---
title: Eşleniklikler
source: content/F6-category-theory/06-adjunctions/index.md
source_hash: "9b93baca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltlerin her birinde serbest bir nesne vardı. Bir küme üzerindeki serbest grup, serbest Abel grubu, verilen bir tabanı olan serbest modül ve polinom halkası, her biri bir evrensel özellikle birlikte gelir. Serbest nesneden çıkan bir homomorfizma, üreteçler kümesinden çıkan bir fonksiyonla aynı şeydir. @fig:adj-free bunu, iki harfli bir kümeden $S_3$ simetrik grubuna giden bir fonksiyon için çizer.

::: figure fig:adj-free {fig=f6-adj-free width=0.85}
İki elemanlı bir kümeden $S_3$'e giden bir fonksiyon ve onun serbest gruptan tanımladığı homomorfizma. Sol: $S = \{a, b\}$ kümesi, üreteçlerin içerilmesi $\eta_S \colon S \to U F(S)$, bir $\varphi \colon S \to U(S_3)$ fonksiyonu ve $\bar\varphi \colon F(S) \to S_3$ homomorfizması; $U(\bar\varphi)$ alttaki fonksiyonu kesikli çizgiyle gösterilir ve $U(\bar\varphi) \circ \eta_S = \varphi$. Sağ: $F(S)$ içindeki $e$, $a$, $b$, $ab$, $ba$ ve $b^2$ kelimeleri ile bunların $\varphi(a) = (1\,2)$ ve $\varphi(b) = (1\,2\,3)$ için $S_3$ içindeki görüntüleri. Program, uzunluğu en çok $4$ olan her indirgenmiş kelimeyi hesaplar. $uv$ kelimesinin uzunluğu en çok $4$ olan bütün $u$ ve $v$ için $\bar\varphi(uv) = \bar\varphi(u) \bar\varphi(v)$ olduğunu, $\bar\varphi$'nin $a$ ve $b$ üzerinde $\varphi$ ile uyuştuğunu ve $\bar\varphi$'nin $S_3$ üzerine örten olduğunu kontrol eder.
:::

Bu bölüm evrensel özelliği, iki kategorinin her birinde birer tane olmak üzere iki hom-kümesi arasındaki bire bir örten bir fonksiyon olarak okur:
$$ \mathsf{Grp}(F(S), G) \cong \mathsf{Set}(S, U(G)) . $$
Burada $F$ serbest funktör, $U$ ise unutkan funktördür. Bu bire bir örten fonksiyon $S$'de ve $G$'de doğaldır ve böyle doğal bir bire bir örten fonksiyon bir eşlenikliktir. Serbest funktör, unutkan funktörün sol eşleniğidir.

Eşleniklikler her yerdedir. Bir grubun değişmelileştirmesi, ayrık ve aşikâr topolojiler, çarpım ve koçarpım, uzaylar arasındaki sürekli dönüşümler için üstel yasa, Stone-Čech kompaktlaştırması ve bir alt kümenin kapanışı, hepsi eşleniktir. Bir eşleniklik, iki üçgen özdeşliğini sağlayan iki doğal dönüşümden, yani bir birimden ve bir kobirimden oluşur ve bunlar ikinci bir tanım verir. Bir sağ eşlenik limitleri korur; bu yüzden grupların unutkan funktörü, bir sol eşleniği olduğu için limitleri korur. Kısmi sıralı kümeler arasında bir eşleniklik, bir Galois bağlantısıdır. Birimin ve kobirimin izomorfizma olduğu nesneler üzerinde her eşleniklik bir denkliktir.

Bir Go paketi olan `galois`, sonlu kısmi sıralı kümeler arasındaki monoton fonksiyonların eşleniklerini ve kapanış operatörlerini hesaplar. Ayrıca tablolarla verilen sonlu kategoriler arasındaki bir eşleniklikte üçgen özdeşliklerini kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- serbest grupların, serbest modüllerin, polinom halkalarının ve değişmelileştirmelerin evrensel özelliklerini hom-kümelerinin doğal bire bir örten fonksiyonları olarak yazmak;
- bir eşlenikliği hom-kümeleriyle, üçgen özdeşliklerini sağlayan bir birim ve bir kobirimle ve evrensel oklarla tanımlamak ve bu üç tanım arasında geçiş yapmak;
- kümeler, gruplar, halkalar, uzaylar ve kısmi sıralı kümeler arasındaki standart eşleniklikleri tanımak ve basit durumlarda bir funktörün sol ya da sağ eşleniği olup olmadığına karar vermek;
- bir yansıtıcı alt kategoriyi anlatmak ve değişmeli gruplara, Hausdorff uzaylarına ve kompakt Hausdorff uzaylarına yansımayı hesaplamak;
- eşleniklerin tek olduğunu, eşlenikliklerin bileşkesinin alınabildiğini ve sağ eşleniklerin limitleri koruduğunu ispatlamak ve bunu bir funktörün eşleniği olmadığını göstermek için kullanmak;
- sonlu kısmi sıralı kümeler arasındaki Galois bağlantılarını, kapanış operatörlerini ve kapalı elemanlarını bir programla hesaplamak;
- kategorilerin bir denkliğini eşlenik denkliğe çevirmek ve bir eşlenikliği bir denkliğe kısıtlamak.

## Ön koşullar

Bölüm 2'den [[functor|funktörler]], [[forgetful-functor|unutkan funktörler]], [[natural-transformation|doğal dönüşümler]] ve [[natural-isomorphism|doğal izomorfizmalar]] gerekir. Bölüm 3'ten [[equivalence-of-categories|kategorilerin denklikleri]] ve [[fully-faithful-functor|tam sadık funktörler]] gerekir. Bölüm 4'ten [[representable-functor|temsil edilebilir funktörler]], [[universal-element|evrensel elemanlar]] ve [[yoneda-lemma|Yoneda lemması]] gerekir. Bölüm 5'ten [[categorical-limit|limitler]], [[categorical-colimit|kolimitler]] ve [[preserves-limits|limitlerin korunması]] gerekir. A3'ten [[free-group|serbest grup]] (A3, Bölüm 11) ve [[abelianization|değişmelileştirme]] (A3, Bölüm 3) gerekir. A4'ten [[polynomial-ring|polinom halkaları]] (A4, Bölüm 5) ve [[free-module|serbest modüller]] (A4, Bölüm 8) gerekir. G1'den [[discrete-topology|ayrık]] ve [[indiscrete-topology|aşikâr]] topolojiler, [[kuratowski-closure-operator|Kuratowski kapanışı]] (G1, Bölüm 1), [[stone-cech-compactification|Stone-Čech kompaktlaştırması]] (G1, Bölüm 9) ve [[compact-open-topology|kompakt-açık topoloji]] (G1, Bölüm 12) gerekir.
