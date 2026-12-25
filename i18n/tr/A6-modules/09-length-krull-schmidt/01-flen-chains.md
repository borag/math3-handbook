---
title: Modüller için zincir koşulları
source: content/A6-modules/09-length-krull-schmidt/01-flen-chains.md
source_hash: "8fbfb544"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $R$ bir halkadır, her zaman değişmeli olması gerekmez ve modül bir sol $R$-modüldür. A4, değişmeli bir halkanın idealleri için zincir koşullarını inceledi. Burada aynı koşulları herhangi bir halka üzerindeki bir modülün alt modülleri için kullanıyoruz.

## İki zincir koşulu

Her artan alt modül zinciri $N_1 \subseteq N_2 \subseteq \cdots$ duruyorsa $M$ modülü Noether modülüdür. @thm:noeth-equivalent gereğince bu, şuna denktir: alt modüllerin boş olmayan her kümesinin bir maksimal elemanı vardır ve her alt modül sonlu üreteçlidir. Bu teoremin ispatı $R$'nin değişmeli olduğunu kullanmaz, bu yüzden herhangi bir halka üzerindeki sol modüller için geçerlidir.

::: definition def:flen-artinian-module (Artin modülü)
Alt modüllerin her azalan zinciri
$$ N_1 \supseteq N_2 \supseteq N_3 \supseteq \cdots $$
duruyorsa, yani her $m \geq n$ için $N_m = N_n$ olacak şekilde bir $n$ varsa, $M$ modülüne **Artin modülü** (Artinian module) denir.
:::

::: lean def:flen-artinian-module
:::

Artan zincirlerde olduğu gibi, $M$ ancak ve ancak alt modüllerin boş olmayan her $S$ kümesinin bir minimal elemanı varsa Artin modülüdür. $S$'nin minimal elemanı yoksa $N_1 \in S$ seçin, sonra $N_2 \subsetneq N_1$ olacak şekilde $N_2 \in S$ seçin ve böyle sürdürün. Bu, durmayan bir zincir verir. Boş olmayan her $S$'nin bir minimal elemanı varsa, bir zincirdeki $N_i$ alt modüllerinin kümesinin bir minimal elemanı $N_n$ vardır ve zincir $N_n$'de durur.

## Dört örnek

1. Sonlu bir modül hem Noether hem Artin modülüdür, çünkü bir alt modül zinciri en çok $|M|$ kez büyüyebilir ya da küçülebilir.
2. Bir $k$ cismi üzerinde sonlu boyutlu bir $V$ vektör uzayı hem Noether hem Artin modülüdür, çünkü alt uzayların kesin bir zinciri her adımda boyutu değiştirir.
3. $\mathbb{Z}$-modülü $\mathbb{Z}$ Noether modülüdür, çünkü her $n\mathbb{Z}$ alt grubu tek bir elemanla üretilir. Artin modülü değildir: şu zincir
$$ \mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset 8\mathbb{Z} \supset \cdots $$
durmaz.
4. @def:injf-prufer-group içindeki Prüfer grubu $\mathbb{Z}(p^\infty)$ bunu tersine çevirir.

::: proposition prop:flen-prufer (Prüfer grubu) {lean="none: the proof needs the chain of subgroups of the Prüfer group, which is not in Lean yet"}
$p$ bir asal olsun. $\mathbb{Z}$-modülü $\mathbb{Z}(p^\infty)$ Artin modülüdür ve Noether modülü değildir.
:::

::: proof
@prop:injf-prufer gereğince $\mathbb{Z}(p^\infty)$ dışındaki alt modüller $H_k \cong \mathbb{Z}/p^k$ gruplarıdır ve $H_0 \subset H_1 \subset H_2 \subset \cdots$ olur. Bu zincir durmaz, bu yüzden $\mathbb{Z}(p^\infty)$ Noether modülü değildir. $N_1 \supseteq N_2 \supseteq \cdots$ azalan bir zincir olsun. Bütün $N_i$ alt modülleri $\mathbb{Z}(p^\infty)$ modülüne eşitse zincir durur. Değilse bir $N_i$ bir $H_k$ grubudur. O zaman sonraki her $N_j$, $k + 1$ tane $H_0, \dots, H_k$ grubundan biridir, bu yüzden zincir en çok $k$ kez daha inebilir.
:::

@fig:flen-chains iki zinciri gösteriyor. $\mathbb{Z}$ içinde sonsuza kadar inebiliriz, $\mathbb{Z}(2^\infty)$ içinde ise sonsuza kadar çıkabiliriz. Her $H_k$ devirlidir ama $\mathbb{Z}(p^\infty)$ sonlu üreteçli değildir (@exr:flen-prufer-fg).

::: figure fig:flen-chains {fig=a6-flen-chains width=0.9}
Solda: $\mathbb{Z}$ içindeki, durmayan azalan zincir $\mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset \cdots$. Sağda: $\mathbb{Z}(2^\infty)$ içindeki artan zincir $H_0 \subset H_1 \subset H_2 \subset \cdots$. Burada $H_k$, $1/2^k$'nin $1$ modülündeki katlarıdır ve $\mathbb{Q}/\mathbb{Z}$'yi temsil eden $k$-inci çember üzerinde $2^k$ nokta olarak çizilmiştir. $H_k$ içinde yeni olan noktalar vurgu renginde gösterilmiştir.
:::

## Alt modüller, bölüm modülleri ve genişlemeler

İki zincir koşulu da alt modüllere ve bölüm modüllerine geçer, bir genişlemenin iki ucundan da geri gelir. İspat, alt modüller hakkındaki bir lemmaya dayanır.

::: lemma lem:flen-modular ($N$ üzerinde uyuşan iki alt modül)
$N$, $A$ ve $B$, $M$'nin alt modülleri ve $A \subseteq B$ olsun. $A \cap N = B \cap N$ ve $A + N = B + N$ ise $A = B$ olur.
:::

::: proof
$b \in B$ olsun. $b \in B + N = A + N$ olduğundan $a \in A$ ve $n \in N$ için $b = a + n$ yazılır. $A \subseteq B$ olduğundan $n = b - a$ elemanı $B$ içindedir, yani $n \in B \cap N = A \cap N$. Böylece $b = a + n \in A$ olur.
:::

::: lean lem:flen-modular
:::

::: proposition prop:flen-extension (Alt modüller, bölüm modülleri ve genişlemeler)
$N$, $M$'nin bir alt modülü olsun. O zaman $M$ ancak ve ancak $N$ ve $M/N$ Artin modülleri ise Artin modülüdür. Aynısı Noether modülleri için de geçerlidir.
:::

::: proof
$N$ içindeki bir zincir $M$ içinde de bir zincirdir. $M/N$ içindeki bir zincir, @thm:modh-isomorphism-theorems içindeki karşılık gereğince, $N$'yi içeren alt modüllerin $M$ içindeki bir zincirinin görüntüsüdür. Bu yüzden $M$ Artin modülüyse $N$ ve $M/N$ de Artin modülüdür.

Şimdi $N$ ve $M/N$ Artin modülü olsun ve $L_1 \supseteq L_2 \supseteq \cdots$, $M$ içinde bir zincir olsun. $N$ içindeki $L_i \cap N$ zinciri ve $M/N$ içindeki $(L_i + N)/N$ zinciri durur, bu yüzden her $m \geq n$ için $L_m \cap N = L_n \cap N$ ve $L_m + N = L_n + N$ olacak şekilde bir $n$ vardır. @lem:flen-modular, $A = L_m$ ve $B = L_n$ ile uygulanınca $L_m = L_n$ verir. Noether modülleri için artan zincirleri ve $A = L_n$, $B = L_m$ alın.
:::

::: lean prop:flen-extension
:::

$(M \oplus M')/M \cong M'$ olduğundan, iki Artin modülünün direkt toplamı Artin modülüdür. Tümevarımla, Artin modülü olan bir $M$ için $M^n$ de Artin modülüdür.

::: corollary cor:flen-finitely-generated (Sonlu üreteçli modüller)
$R$, kendi üzerinde bir sol modül olarak Artin modülü olsun. O zaman her sonlu üreteçli sol $R$-modül Artin modülüdür. Aynısı Noether modülleri için de geçerlidir.
:::

::: proof
$M$, $m_1, \dots, m_n$ ile üretiliyorsa $(r_1, \dots, r_n) \mapsto \sum r_i m_i$ dönüşümü $R^n$'yi $M$ üzerine gönderir. Böylece $M$, $R^n$'nin bir bölüm modülüdür ve $R^n$, @prop:flen-extension gereğince Artin modülüdür.
:::

::: lean cor:flen-finitely-generated
:::

Sonlu üreteçlilik gereklidir. Bir $k$ cismi Artin halkasıdır ama sonlu dizilerin $k$-modülü $k^{(\mathbb{N})}$ Artin modülü değildir. İlk $k$ yerinde $0$ olan dizilerin $W_k$ alt uzayları sonsuza kadar azalır.

::: check chk:flen-chains
1. $\mathbb{Z}$-modülü $\mathbb{Z} \oplus \mathbb{Z}/4$ Noether modülü müdür? Artin modülü müdür?
2. $\mathbb{Z}(3^\infty) \oplus \mathbb{Z}$ içinde durmayan bir azalan zincir ve bir artan zincir bulun.
3. $V$, $k$ üzerinde sonsuz boyutlu bir vektör uzayı olsun. Durmayan, alt uzayların bir artan zincirini ve bir azalan zincirini verin.
:::
