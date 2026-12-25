---
title: Modüllerin bileşim serileri
source: content/A6-modules/09-length-krull-schmidt/03-flen-jordan-holder.md
source_hash: "fba4b725"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Basit modüller ve bileşim serileri

$S \neq 0$ olan ve tek alt modülleri $0$ ile $S$ olan bir $S$ modülüne *basit* denir. Basit $\mathbb{Z}$-modüller, $p$ asal olmak üzere $\mathbb{Z}/p$ gruplarıdır. Bir $k$ cismi üzerinde basit modüller $k$ doğrularıdır. Bölüm 10 basit modülleri inceler. Burada tek bir bilgiye ihtiyacımız var: @thm:modh-isomorphism-theorems içindeki karşılık gereğince, $M/N$ ancak ve ancak $N \neq M$ ise ve $N$ ile $M$ arasında ikisinden de farklı hiçbir alt modül yoksa basittir. O zaman $N$, $M$'nin bir *maksimal alt modülü*dür.

::: definition def:flen-composition-series (Bir modülün bileşim serisi)
Bir $M$ modülünün [[composition-series|bileşim serisi]], her $M_{i-1}/M_i$ çarpanı basit olan şu alt modül zinciridir:
$$ M = M_0 \supset M_1 \supset \dots \supset M_n = 0 $$
$n$ sayısı serinin uzunluğudur, çarpanlara ise [[composition-factor|bileşim çarpanları]] denir. İki bileşim serisi aynı uzunluktaysa ve çarpanları arasında her çarpanı izomorf bir çarpanla eşleyen birebir ve örten bir fonksiyon varsa bu serilere [[equivalent-series|denk]] seriler denir.
:::

::: lean def:flen-composition-series
:::

Bu, @def:jh-composition-series tanımının alt grupların yerine alt modüllerle yazılmış hâlidir. $\mathbb{Z}$-modüller için iki tanım örtüşür, çünkü bir değişmeli grubun her alt grubu normaldir. Bir bileşim serisi uzatılamaz, çünkü $M_i$ ile $M_{i-1}$ arasına hiçbir alt modül sığmaz. Sıfır modülün uzunluğu $0$ olan $0$ serisi vardır.

::: example ex:flen-z60 ($\mathbb{Z}/60$ için iki bileşim serisi)
$\mathbb{Z}/60$ içinde $d$ ile üretilen alt grubu $(d)$ ile yazalım. İki bileşim serisi şunlardır:
$$ \mathbb{Z}/60 \supset (2) \supset (4) \supset (12) \supset 0 , \qquad \mathbb{Z}/60 \supset (5) \supset (15) \supset (30) \supset 0 . $$
Birincinin çarpanları bu sırayla $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/5$'tir. İkincinin çarpanları $\mathbb{Z}/5$, $\mathbb{Z}/3$, $\mathbb{Z}/2$, $\mathbb{Z}/2$'dir. Demek ki iki seri denktir (@fig:flen-jordan-holder).
:::

::: figure fig:flen-jordan-holder {fig=a6-flen-jordan-holder width=0.9}
$\mathbb{Z}/60$ için iki bileşim serisi ve her alt grubun mertebesi. Her adımın üzerinde çarpanı $\mathbb{Z}/p$ yazılıdır. Ortadaki çizgiler soldaki serinin her çarpanını sağdaki serinin izomorf bir çarpanıyla eşler.
:::

## Jordan-Hölder teoremi

A3, sonlu gruplar için Jordan-Hölder teoremini Zassenhaus lemmasından (@lem:jh-zassenhaus) ispatladı. Modüller için aynı ispat, alt grupların çarpımları yerine alt modüllerin toplamlarıyla çalışır. Modüller sonsuz olabileceği için ispatı eksiksiz veriyoruz.

::: lemma lem:flen-zassenhaus (Modüller için Zassenhaus lemması) {lean="none: Mathlib has no Zassenhaus butterfly lemma for modules"}
$A' \subseteq A$ ve $B' \subseteq B$, $M$'nin alt modülleri olsun. O zaman
$$ \frac{A' + (A \cap B)}{A' + (A \cap B')} \cong \frac{A \cap B}{(A' \cap B) + (A \cap B')} \cong \frac{B' + (A \cap B)}{B' + (A' \cap B)} . $$
:::

::: proof
$A \cap B$'yi sol tarafa $x \mapsto x + A' + (A \cap B')$ ile gönderelim. $A' + (A \cap B)$'nin her elemanı, $a \in A'$ ve $x \in A \cap B$ için $a + x$ biçimindedir ve $a$, $0$'a gider. Demek ki dönüşüm örtendir. Çekirdeği, bir $a \in A'$ ve $y \in A \cap B'$ için $x = a + y$ olan $x \in A \cap B$ elemanlarının kümesidir. O zaman $a = x - y \in B$ olur, yani $a \in A' \cap B$. Tersine, $(A' \cap B) + (A \cap B')$ hem $A \cap B$ içinde hem $A' + (A \cap B')$ içinde yer alır. Demek ki çekirdek $(A' \cap B) + (A \cap B')$ olur ve birinci izomorfizma teoremi ilk $\cong$ bağıntısını verir. İkinci $\cong$, ilkinde $A$ ile $B$'nin yerlerini değiştirerek elde edilir.
:::

::: theorem thm:flen-jordan-holder (Modüller için Jordan-Hölder)
$M$'nin uzunluğu $n$ olan bir bileşim serisi olsun.

1. $M$'nin her bileşim serisi buna denktir.
2. $M$'nin alt modüllerinden oluşan her kesin $L_0 \supset L_1 \supset \dots \supset L_r$ zincirinde $r \leq n$ olur ve zincire terimler ekleyerek bir bileşim serisi elde edebiliriz.
:::

::: proof
$M = M_0 \supset \dots \supset M_n = 0$ bir bileşim serisi olsun. 2. madde için önce, eksikse zincirin başına $M$'yi ve sonuna $0$'ı ekleyin. Bu $r$'yi küçültmez. Bu yüzden $M = L_0 \supset \dots \supset L_r = 0$ kesin bir zincir olsun. $0 \leq i \leq n$ ve $0 \leq j \leq r$ için şunları tanımlayalım:
$$ M_{i,j} = M_{i+1} + (M_i \cap L_j) , \qquad L_{j,i} = L_{j+1} + (L_j \cap M_i) , $$
birincide $i < n$, ikincide $j < r$ alınır. O zaman $M_{i,0} = M_i$, $M_{i,r} = M_{i+1}$, $L_{j,0} = L_j$, $L_{j,n} = L_{j+1}$ olur ve terimler hem $j$ hem $i$ ile azalır. $A = M_i$, $A' = M_{i+1}$, $B = L_j$ ve $B' = L_{j+1}$ için @lem:flen-zassenhaus gereğince
$$ M_{i,j}/M_{i,j+1} \cong L_{j,i}/L_{j,i+1} \qquad (0 \leq i < n,\ 0 \leq j < r) . $$ {#eq:flen-match}
Demek ki $M_i$'lerin bir inceltmesi olan $M_{i,j}$ zinciri ile $L_j$'lerin bir inceltmesi olan $L_{j,i}$ zinciri, izomorfizma farkıyla aynı $nr$ çarpana sahiptir.

$M_i/M_{i+1}$ basit olduğu için, $M_i = M_{i,0} \supseteq \dots \supseteq M_{i,r} = M_{i+1}$ zincirinde çarpanı sıfırdan farklı olan tek bir adım vardır ve bu çarpan $M_i/M_{i+1}$ olur. Yani birinci inceltmenin sıfırdan farklı tam $n$ tane çarpanı vardır: bileşim çarpanları. @eq:flen-match gereğince ikinci inceltmenin de sıfırdan farklı tam $n$ tane çarpanı vardır ve bunlar izomorfizma farkıyla aynıdır. Her $L_j \supset L_{j+1}$ adımı bunlardan en az birini verir, dolayısıyla $r \leq n$ olur. $L_{j,i}$ zincirinden tekrarlanan terimleri silin. Bütün $L_j$'lerden geçen, $n$ adımlı ve çarpanları $M_i/M_{i+1}$'lere izomorf, yani basit olan bir zincir elde ederiz. Bu, 2. maddedir. $L_j$'ler zaten bir bileşim serisi oluşturuyorsa hiçbir şey eklenmez, yani $r = n$ olur ve çarpanlar eşleşir. Bu, 1. maddedir.
:::

::: lean thm:flen-jordan-holder
:::

## Uzunluk

::: definition def:flen-length (Bir modülün uzunluğu)
Bir $M$ modülünün bir bileşim serisi varsa bu modüle **sonlu uzunluklu** (finite length) denir. O zaman $M$ için **modülün uzunluğu** (length of a module) $\ell(M)$ ile yazılır ve bir bileşim serisinin uzunluğudur. $M$'nin bileşim serisi yoksa $\ell(M) = \infty$ alınır.
:::

::: lean def:flen-length
:::

@thm:flen-jordan-holder gereğince uzunluk iyi tanımlıdır, bileşim çarpanları ve katlılıkları da öyle. Örneğin $\ell(\mathbb{Z}/60) = 4$. Bir modül ancak ve ancak uzunluğu $1$ ise basittir.

::: theorem thm:flen-finite-length (Sonlu uzunluk ve iki zincir koşulu)
Bir modül ancak ve ancak Noether modülü ve Artin modülü ise sonlu uzunluklu olur.
:::

::: proof
$\ell(M) = n$ ise @thm:flen-jordan-holder teoreminin 2. maddesi gereğince her kesin zincirin en çok $n$ adımı vardır. Demek ki her zincir, iki yönde de durur.

Şimdi $M$ Noether ve Artin modülü olsun ve $M \neq 0$ olsun. $M$ dışındaki alt modüllerin kümesi $0$'ı içerir, dolayısıyla bir $M_1$ maksimal elemanı vardır ve $M/M_1$ basittir. $M_1 \neq 0$ ise @prop:flen-extension gereğince $M_1$ bir Noether modülüdür ve aynı biçimde bir $M_2$ maksimal alt modülü vardır. Çarpanları basit olan $M \supset M_1 \supset M_2 \supset \cdots$ zincirini elde ederiz. $M$ Artin modülü olduğu için zincir durur ve ancak $M_n = 0$'da durabilir. Bu bir bileşim serisidir.
:::

::: lean thm:flen-finite-length
:::

Böylece Artin olmayan $\mathbb{Z}$ sonsuz uzunluklu olur ve bu, @prop:jh-z-no-series sonucunu bir kez daha verir. Noether olmayan $\mathbb{Z}(p^\infty)$ grubunun da uzunluğu sonsuzdur.

::: check chk:flen-jordan-holder
1. $\mathbb{Z}/12$'nin bütün bileşim serilerini yazın. Kaç tane var?
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ için bir bileşim serisi ve çarpanlarını bulun.
3. $k$ sonsuz olmak üzere, $k$ üzerinde $V = k^2$ olsun. $V$'nin kaç bileşim serisi vardır?
:::
