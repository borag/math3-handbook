---
title: İkinci ve üçüncü izomorfizma teoremleri
source: content/A3-groups/03-homomorphisms-quotients/06-hom-correspondence.md
source_hash: "d549d2da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci izomorfizma teoreminin üç tamamlayıcısı vardır. Bunlar üç soruyu yanıtlar. Normal bir alt gruba böldüğümüzde bir alt gruba ne olur? Bir bölüm grubunun bölümü nedir? Bir bölüm grubunun alt grupları nelerdir?

## İkinci izomorfizma teoremi

::: theorem thm:hom-second-isomorphism (İkinci izomorfizma teoremi)
$H$, $G$'nin bir alt grubu ve $N$, $G$'nin normal bir alt grubu olsun. O zaman $HN = \{hn : h \in H, n \in N\}$, $G$'nin bir alt grubudur, $N$, $HN$ içinde normaldir, $H \cap N$, $H$ içinde normaldir ve
$$ HN/N \cong H/(H \cap N) . $$
:::

::: lean thm:hom-second-isomorphism
:::

İspat @exr:hom-second-proof alıştırmasındadır. Plan, birinci izomorfizma teoremini $H \to HN/N$, $h \mapsto hN$ dönüşümüne uygulamaktır. Bu dönüşüm örtendir ve çekirdeği $H \cap N$'dir. @fig:hom-diamond içindeki resim dört alt grubu bir elmas biçiminde çizer. Teorem, iki kalın kenarın izomorf bölümler verdiğini söyler. Sonlu gruplar için $|HN| = |H|\,|N|/|H \cap N|$ elde edilir. Bu, @prop:cos-product-formula önermesinin $N$'nin normal olduğu durumudur.

::: figure fig:hom-diamond {fig=a3-hom-diamond width=0.95}
İkinci izomorfizma teoreminin elması. Solda: $HN$, $H$, $N$ ve $H \cap N$ alt grupları ve kalın kenarlarda iki izomorf bölüm. Sağda: $S_4$ durumu. Burada $H = S_3$, 4'ü sabit bırakan permütasyonlardır ve $N = V$'dir. İki bölümün de mertebesi 6'dır.
:::

::: example ex:hom-s4-mod-v ($S_4$'ün $V$'ye bölümü)
$S_4$ içinde $N = V$ olsun. @ex:hom-normal-examples örneğine göre $V$ normaldir. $H = S_3$ de 4'ü sabit bırakan altı permütasyon olsun. $V$'nin $e$ dışındaki bir elemanı her noktayı oynatır, dolayısıyla $H \cap V = \{e\}$ olur. O zaman $|HV| = 6 \cdot 4 / 1 = 24$ olur, yani $HV = S_4$'tür. Teorem şunu verir:
$$ S_4/V = HV/V \cong H/\{e\} \cong S_3 . $$
Demek ki $V$'nin her yan kümesi, 4'ü sabit bırakan tek bir permütasyon içerir. `quotient` paketinin testleri bunu $S_4$ tablosu üzerinde kontrol eder.
:::

## Üçüncü izomorfizma teoremi

::: theorem thm:hom-third-isomorphism (Üçüncü izomorfizma teoremi)
$K$ ve $N$, $G$'nin $K \subseteq N$ olan normal alt grupları olsun. O zaman $N/K$, $G/K$'nin normal bir alt grubudur ve
$$ (G/K)/(N/K) \cong G/N . $$
:::

::: proof
$\pi_N : G \to G/N$ bölüm dönüşümünün çekirdeği $N$'dir ve $N$, $K$'yi içerir. @prop:hom-universal gereğince $\psi(aK) = aN$ olan bir $\psi : G/K \to G/N$ homomorfizması vardır. Her $aN$ bir değer olduğundan $\psi$ örtendir. Çekirdeği, $a \in N$ olan $aK$ yan kümelerinin kümesidir ve bu küme $N/K$'dir. Böylece @prop:hom-kernel-normal gereğince $N/K$, $G/K$ içinde normaldir ve birinci izomorfizma teoremi $(G/K)/(N/K) \cong G/N$ sonucunu verir.
:::

::: lean thm:hom-third-isomorphism
:::

Örneğin $G = \mathbb{Z}$, $N = 4\mathbb{Z}$ ve $K = 12\mathbb{Z}$ alalım. Teorem, $\mathbb{Z}/12$'nin 4'ün katlarına göre bölümünün $\mathbb{Z}/4$ olduğunu söyler. Bunu @ex:hom-quotients örneğinde elle bulmuştuk. Önce $K$'ye, sonra $N$'nin görüntüsüne bölmek, doğrudan $N$'ye bölmekle aynıdır.

## Bir bölüm grubunun alt grupları

::: theorem thm:hom-correspondence (Karşılık teoremi)
$N$, $G$'nin normal bir alt grubu olsun ve bölüm dönüşümü $\pi : G \to G/N$ olsun. $H \mapsto H/N = \pi(H)$ dönüşümü, $G$'nin $N$'yi içeren $H$ alt gruplarından $G/N$'nin alt gruplarına birebir örten bir fonksiyondur. Tersi, $G/N$'nin bir $\bar H$ alt grubunu $\pi^{-1}(\bar H)$'ye götürür. Bu karşılık kapsama ilişkisini korur, indeksi korur, yani $[G : H] = [G/N : H/N]$ olur, ve $H$, ancak ve ancak $H/N$, $G/N$ içinde normalse $G$ içinde normaldir.
:::

::: lean thm:hom-correspondence
:::

İspat @exr:hom-correspondence-proof alıştırmasındadır. Durumu @fig:hom-correspondence içindeki resim gösterir. $\mathbb{Z}/24$ içinde $N = \langle 4 \rangle$'in üstünde üç alt grup vardır: $\langle 4 \rangle$, $\langle 2 \rangle$ ve $\langle 1 \rangle$. $\mathbb{Z}/4$ bölüm grubunun da bir zincir oluşturan tam olarak üç alt grubu vardır. $\mathbb{Z}/24$ kafesinin geri kalanı bölüm grubunda görünmez.

::: figure fig:hom-correspondence {fig=a3-hom-correspondence width=0.95}
$G = \mathbb{Z}/24$ ve $N = \langle 4 \rangle$ için karşılık teoremi. Solda: $\mathbb{Z}/24$'ün sekiz alt grubu; $N$'yi içeren üçü dolu çizilmiştir. Sağda: $(\mathbb{Z}/24)/N \cong \mathbb{Z}/4$'ün üç alt grubu ve mertebeleri. Soldaki dolu zincir sağdaki zincirle eşleşir.
:::

Karşılık teoremi, bir bölüm grubu hakkındaki soruları $G$ hakkındaki sorulara çevirir. Örneğin $S_4$'ün $V$'yi içeren alt grupları, $S_4/V \cong S_3$ grubunun alt gruplarıyla eşleşir. Bunlardan altı tane vardır. $S_3$'ün üç normal alt grubu $\{e\}$, $A_3$ ve $S_3$, $S_4$'ün $V$, $A_4$ ve $S_4$ normal alt gruplarıyla eşleşir.

::: check chk:hom-correspondence
1. $\mathbb{Z}$'nin hangi alt grupları $12\mathbb{Z}$'yi içerir? Bunları $\mathbb{Z}/12$'nin alt gruplarıyla eşleştirin.
2. İkinci izomorfizma teoremini, toplamsal yazılan $\mathbb{Z}$ içinde $H = \langle 6 \rangle$ ve $N = \langle 4 \rangle$ için uygulayın.
3. $N \trianglelefteq G$ ve $[G : N] = 5$ olsun. $G$'nin kaç alt grubu $N$'yi içerir?
:::
