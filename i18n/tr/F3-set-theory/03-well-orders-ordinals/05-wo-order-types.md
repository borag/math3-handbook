---
title: Ordinaller sıra tipi olarak
source: content/F3-set-theory/03-well-orders-ordinals/05-wo-order-types.md
source_hash: "4dfdad41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ordinaller bir doğru oluşturur ve her ordinal bir iyi sıralamadır. Bu kısım, doğrunun her iyi sıralamaya yer verdiğini gösterir: her iyi sıralı küme, tek bir ordinalin biçimindedir. İspat, bu kitapta değiştirme aksiyomunun gerçek bir iş gördüğü ilk yerdir.

## Her iyi sıralamanın bir ordinali vardır

::: theorem thm:wo-ordinal-type (Her iyi sıralama bir ordinale izomorftur)
Her iyi sıralı $(W, <)$ kümesi tek bir ordinale izomorftur. İzomorfizma tektir ve her $a \in W$ elemanını, $W_a$'ya izomorf olan ordinale götürür.
:::

::: proof
Teklik: $W \cong \alpha$ ve $W \cong \beta$ ise $\alpha \cong \beta$ olur, bu yüzden @prop:wo-ordinal-elements gereğince $\alpha = \beta$ olur. İzomorfizmanın tek olması @prop:wo-iso-unique ile gelir.

Varlık. $D$, $W_a$'nın bir ordinale izomorf olduğu $a \in W$ elemanlarının kümesi olsun. $a \in D$ için bu ordinal tektir. Ona $F(a)$ diyelim. “$\gamma$ bir ordinaldir ve $W_a \cong \gamma$” formülü $F$'yi $D$ üzerinde tanımlar. Bu yüzden değiştirme (@def:zfc-replacement) gereğince
$$ \alpha = \{F(a) : a \in D\} $$
görüntüsü bir kümedir. $D = W$ olduğunu, $\alpha$'nın bir ordinal olduğunu ve $F$'nin $W$'yi $\alpha$ üzerine götüren bir izomorfizma olduğunu göstereceğiz.

*$F$ artandır ve $D$ bir başlangıç dilimidir.* $a \in D$ olsun ve $g : W_a \to F(a)$ bir izomorfizma olsun. $b < a$ alalım. O zaman $g$, $W_a$'nın bir dilimi olan $W_b$'yi, $F(a)$'nın $g(b)$'nin altındaki dilimine götürür. @prop:wo-ordinal-elements gereğince bu dilim $g(b)$ ordinalidir. Yani $b \in D$ ve $F(b) = g(b) \in F(a)$ olur.

*$\alpha$ bir ordinaldir.* Elemanları ordinaldir. $\alpha$ geçişkendir: $\delta \in F(a)$ ise yukarıdaki $g$ ile bir $b < a$ için $\delta = g(b)$ olur ve $g(b) = F(b) \in \alpha$ olur. @prop:wo-sup gereğince $\alpha$ bir ordinaldir.

*$D = W$.* Şimdi $F$, $D$'yi $\alpha$ üzerine götüren artan bir dönüşümdür, yani bir izomorfizmadır. $D \ne W$ ise @prop:wo-segments-are-wa gereğince bir $c \in W$ için $D = W_c$ olur. O zaman $W_c \cong \alpha$ olur, dolayısıyla $c \in D = W_c$ olur ve bu yanlıştır. Demek ki $D = W$ ve $W \cong \alpha$.
:::

::: lean thm:wo-ordinal-type
:::

İspat, @thm:wo-comparison ispatını izler. Yalnızca $B$ yerine bütün ordinallerin sınıfı vardır. Bu sınıf bir küme değildir, bu yüzden eşleştirme bir çarpımdan ayırma ile kesilip alınamaz. İşi değiştirme yapar: her $a$ için bir tane olan $F(a)$ değerlerini bir kümede toplar.

Değiştirmeden burada vazgeçilemez. Bölüm 10, öbür aksiyomların bir modelini kurar. Bu modelde @ex:wo-first-examples içindeki $\{0, 1\} \times \omega$ iyi sıralaması vardır ve ona izomorf hiçbir ordinal yoktur. Bu model, kümülatif hiyerarşinin $V_{\omega + \omega}$ aşamasıdır.

## Sıra tipi

::: definition def:wo-order-type (Sıra tipi)
Bir $W$ iyi sıralı kümesine izomorf olan tek ordinale $W$'nin **sıra tipi** (order type) denir. Bunu $\operatorname{type}(W)$ diye yazarız.
:::

::: lean def:wo-order-type
:::

Teorem aynı anda iki sonuç verir. Birincisi, iki iyi sıralama ancak ve ancak sıra tipleri aynıysa izomorftur. Yani sıra tipi, iyi sıralamalar için, sonlu kümelerde eleman sayısının yaptığını yapar. İkincisi, $W$'nin kendi tipi üzerine izomorfizması $a$'yı $\operatorname{type}(W_a)$'ya götürür. Bu yüzden $a, b \in W$ için şu geçerlidir:
$$ a < b \iff \operatorname{type}(W_a) < \operatorname{type}(W_b) . $$ {#eq:wo-typein}
$\operatorname{type}(W_a)$ ordinali, $a$'nın $W$ içindeki yeridir ve 0'dan başlayarak sayılır. Sonlu bir iyi sıralama için bu, $a$'nın @alg:wo-check listesindeki konumudur.

::: example ex:wo-order-types (Sıra tipleri)
1. @ex:wo-isomorphisms gereğince $n$ elemanlı bir doğrusal sıralamanın tipi $n$'dir.
2. $\operatorname{type}(\mathbb{N}) = \omega$ ve $\operatorname{type}(\mathbb{N} \cup \{\infty\}) = \omega + 1 = \omega \cup \{\omega\}$.
3. Sözlük sıralamasıyla $\{0, 1\} \times \mathbb{N}$ kümesinin tipi şu ordinaldir:
$$ \omega \cdot 2 = \{0, 1, 2, \dots, \omega, \omega + 1, \omega + 2, \dots\} , $$
Burada $\omega + n$, $\omega$'dan sonraki $n$-inci ordinaldir ve $\omega + 0 = \omega$. $(0, n)$ noktası $n$'ye, $(1, n)$ noktası $\omega + n$'ye gider.
4. Sözlük sıralamasıyla $\mathbb{N} \times \mathbb{N}$ kümesinin tipine $\omega^2$ denir. $(m, n)$ noktası $\omega \cdot m + n$ ordinaline gider; bu ordinalin altında $m$ tane $\omega$ kopyası ve ardından $n$ nokta vardır.
:::

$\omega + 1$, $\omega \cdot 2$ ve $\omega^2$ adları ordinallerin bir aritmetiğini akla getirir. Bölüm 5 bu aritmetiği herhangi iki ordinalin toplamı, çarpımı ve kuvvetiyle birlikte tanımlar ve yukarıdaki adlar orada doğru eşitlikler olur. Bu bölümde bunlar yalnızca @fig:wo-opening içindeki sıralamaların tipleri için birer addır.

::: pitfall
Sıra tipi yalnızca kümeye değil, sıralamaya da bağlıdır. Olağan sıralamasıyla $\mathbb{N}$ kümesinin tipi $\omega$'dır. 0'ı sona alan $1 < 2 < 3 < \dots < 0$ sıralamasıyla tipi $\omega + 1$'dir. Önce çift sayıları, sonra tek sayıları koyan sıralamayla tipi $\omega \cdot 2$'dir. Üç kümenin de eleman sayısı aynıdır.
:::

## Yine karşılaştırma

Sıra tipleriyle @thm:wo-comparison şöyle okunur: $A$ ve $B$ iyi sıralamaları için ya $\operatorname{type}(A) < \operatorname{type}(B)$ olur, ya tipler eşit olur, ya da $\operatorname{type}(A) > \operatorname{type}(B)$ olur. İlk durum $A \cong B_b$ durumudur ve o zaman $b$, yeri $\operatorname{type}(A)$ olan $B$ elemanıdır. Ordinaller bir doğru üzerindeki yerlerdir ve her iyi sıralama, bu doğru boyunca baştan başlayan bir yerler dizisidir.

Lean kütüphanesi bu görüşü baştan benimser. Ordinali, izomorfizma farkıyla bir iyi sıralama olarak tanımlar ve karşılaştırma teoremini “ordinaller doğrusal sıralıdır” biçiminde ispatlar. @sec:wo-lean ifadeleri gösterir.

::: check chk:wo-order-types
1. $\mathbb{Q}$'nun olağan sıralamasıyla şu kümelerin her birinin sıra tipini verin: $\{0, 1, 2, 3\}$, $\{1 - 2^{-n} : n \in \mathbb{N}\} \cup \{1\}$, $\{-n : n \in \mathbb{N}\}$.
2. $\{0, 1\} \times \mathbb{N}$ içinde $(1, 3)$'ün altındaki dilimin sıra tipi nedir?
3. @thm:wo-ordinal-type ispatı neden yalnızca ayırmaya değil, değiştirmeye de ihtiyaç duyar?
:::
