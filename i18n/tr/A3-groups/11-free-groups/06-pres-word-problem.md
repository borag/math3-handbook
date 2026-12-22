---
title: Kelime problemi
source: content/A3-groups/11-free-groups/06-pres-word-problem.md
source_hash: "6c4de72e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sunum, bir grubu sonlu sayıda sembolle anlatır. Peki grupta hesap yapabilir miyiz? İlk soru, verilen bir kelimenin $e$'ye eşit olup olmadığıdır. Dehn bu soruyu 1911'de, topolojide ortaya çıkan gruplar için, ilişkili iki soruyla birlikte sordu [@dehn1911].

::: definition def:pres-word-problem
$G = \langle S \mid R \rangle$ olsun ve $S$ ile $R$ sonlu olsun. Sunum için *kelime problemi*, $S$ üzerindeki bir $w$ kelimesini alıp $G$ içinde $w = e$ olup olmadığına, yani $w \in \langle\langle R \rangle\rangle$ olup olmadığına karar veren bir algoritma ister.
:::

$u$ ve $v$ kelimeleri $G$ içinde ancak ve ancak $u v^{-1} = e$ olduğunda eşittir. Bu yüzden kelime problemi için bir algoritma eşitliğe de karar verir.

## Çözülebildiği gruplar

*Serbest gruplar.* $F(S)$ içinde bir kelime, @thm:pres-reduced-unique gereğince, ancak ve ancak indirgenmiş biçimi boş kelime olduğunda $e$'ye eşittir. @alg:pres-reduce içindeki yığın algoritması buna $w$'nin uzunluğuyla orantılı bir sürede karar verir.

*Serbest Abel grupları.* $\langle a, b \mid a b a^{-1} b^{-1} \rangle$ grubu, @prop:pres-z2 gereğince $\mathbb{Z}^2$ ile izomorftur ve $a \mapsto (1, 0)$, $b \mapsto (0, 1)$ olur. Bir kelime, ancak ve ancak içindeki $a$ üslerinin toplamı 0 ve $b$ üslerinin toplamı 0 olduğunda $e$'ye eşittir. Örneğin $a b^2 a^{-1} b^{-2} = e$ ama $a b a b^{-1} \neq e$.

*Sonlu gruplar.* $G$'nin sonlu olduğunu bildiğinizi varsayın. Todd-Coxeter yöntemini $\{e\}$ alt grubu üzerinde çalıştırın. Yöntem, @alg:pres-todd-coxeter sonrasındaki açıklama gereğince durur ve tablosunda $G$'nin her elemanı için bir satır bulunur. 1. satır birimdir ve bir $w$ kelimesi, ancak ve ancak $w$'nin 1. satırdan başlayan yürüyüşü 1. satıra döndüğünde $e$'ye eşittir. `toddcoxeter` paketindeki `Trace` fonksiyonu böyle bir yürüyüşü izler. $\langle a, b \mid a^2, b^3, (ab)^3 \rangle \cong A_4$ için $(ab^{-1})^3$ kelimesi 1. satıra döner, $(ab)^2$ dönmez.

Sonlu durumun bir eksiği var: yöntem durana kadar hiçbir cevap vermez ve durup durmayacağını önceden söylemek her zaman mümkün değildir.

## Çözülemediği gruplar

::: theorem thm:pres-novikov-boone (Novikov-Boone teoremi)
Kelime problemi çözülemeyen sonlu bir $\langle S \mid R \rangle$ sunumu vardır: $S$ üzerindeki her $w$ kelimesi için $w = e$ olup olmadığına karar veren hiçbir algoritma yoktur.
:::

Novikov bunu 1955'te ispatladı, Boone da bağımsız olarak ispatladı [@boone1959]. İki yapı da Turing makineleri için durma problemini bağıntılara kodlar ve bunları burada vermiyoruz. Adian 1955'te, Rabin 1958'de ilişkili bir sonucu ispatladı: sonlu bir sunumun aşikâr grubu verip vermediğine karar veren hiçbir algoritma yoktur.

Bu sonuç Todd-Coxeter yöntemini sınırlar. Aşikâr grubun her sonlu sunumu için $\{e\}$ üzerindeki sayım durur. Sayımın tanımladığı satır sayısının, sunumun uzunluğunun hesaplanabilir bir fonksiyonuyla sınırlı olduğunu varsayın. O zaman aşikârlığa karar verebilirdiniz: yöntemi bu sınıra kadar çalıştırır ve tek satır kalıp kalmadığına bakardınız. Demek ki böyle bir sınır yoktur ve @sec:pres-presentations kısmındaki 12 satırlı aşikâr grup hafif bir örnektir.

## Örgüler

Üç ipli bir örgü, üstteki üç noktayı alttaki üç noktaya, geriye dönmeden aşağı inen üç iple bağlar. @fig:pres-braids iki örgü çizer. İpleri kesmeden ve birini ötekinin içinden geçirmeden oynatabilirsiniz ve biri ötekine dönüşüyorsa iki örgü aynıdır. İki örgü, birincisini ikincinin üstüne koyarak bileşkelenir.

$\sigma_1$, 1. yerdeki ipin 2. yerdeki ipin üstünden geçtiği örgü, $\sigma_2$ ise aynısının 2. ve 3. yerler için olanı olsun. @fig:pres-braids, $\sigma_1 \sigma_2 \sigma_1$ ile $\sigma_2 \sigma_1 \sigma_2$ örgülerinin aynı olduğunu gösterir: ikisinde de aynı ip çiftleri, aynı ip üstte olacak biçimde çaprazlanır. Artin 1925'te ihtiyaç duyduğunuz tek bağıntının bu olduğunu gösterdi [@artin1925]. Üç ipli örgü grubu şudur:
$$ B_3 = \langle \sigma_1, \sigma_2 \mid \sigma_1 \sigma_2 \sigma_1 = \sigma_2 \sigma_1 \sigma_2 \rangle . $$ {#eq:pres-braid-group}

::: figure fig:pres-braids {fig=a3-pres-braids width=0.9}
Örgü bağıntısı. (a) Yukarıdan aşağı okunan $\sigma_1 \sigma_2 \sigma_1$ örgüsü. (b) $\sigma_2 \sigma_1 \sigma_2$ örgüsü. İkisinde de 1. ip 2. ve 3. ipin üstünden, 2. ip 3. ipin üstünden geçer. Her ip tek renkte kalır.
:::

Von Dyck teoreminden gelen iki homomorfizma, $B_3$'ün neler içerdiğini gösterir.

1. *$S_3$'e örten.* $\sigma_1 \mapsto (1\ 2)$, $\sigma_2 \mapsto (2\ 3)$ dönüşümü bağıntıyı korur, çünkü iki taraf da $(1\ 3)$'e gider. Her ipin nerede bittiğini kaydeder. $\sigma_1^2 = \sigma_2^2 = e$ bağıntılarını eklerseniz $\langle a, b \mid a^2, b^2, (ab)^3 \rangle \cong S_3$ elde edersiniz (@exr:pres-two-reflections).
2. *$\mathbb{Z}$'ye örten.* $\sigma_1, \sigma_2 \mapsto 1$ dönüşümü bağıntıyı korur, çünkü iki tarafta da üç harf vardır. Çaprazlamaları işaretiyle sayar. Böylece $\sigma_1^m \mapsto m$ olur ve $\sigma_1$, $B_3$ içinde sonsuz mertebelidir.

Örgü grupları için kelime problemi çözülebilir ve bunun için hızlı algoritmalar bilinir. Yani $B_3$, içinde hesap yapabildiğiniz sonsuz bir gruptur, oysa Todd-Coxeter yöntemi onun için hiç durmaz.

::: check chk:pres-word-problem
1. $a b a^{-1} b^{-1} a b^{-1} a^{-1} b = e$ olup olmadığına $F_2$ içinde ve $\mathbb{Z}^2$ içinde karar verin.
2. $B_3$ içinde $\sigma_1 \sigma_2 \neq \sigma_2 \sigma_1$ olduğunu gösterin.
3. $(\sigma_1 \sigma_2)^3$ ile $(\sigma_1 \sigma_2 \sigma_1)^2$ elemanlarının $S_3$ içinde ve $\mathbb{Z}$ içinde aynı görüntüye sahip olduğunu gösterin.
:::
