---
title: "Gömme teoremi"
source: content/F6-category-theory/09-abelian-categories/07-abc-embedding.md
source_hash: "5f7e70aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Freyd-Mitchell gömme teoremini ifade eder: her küçük Abel kategorisi, iki yandan tam bir funktörle, bir modüller kategorisinin tam alt kategorisidir. Bununla @sec:abc-chase kısmındaki takipler, beş lemmasını ve yılan lemmasını her Abel kategorisinde ispatlar. Ardından bir bağlantı kısmı, bu lemmaların ve tensör ile Hom'un tamlığının modüller için geri geldiği A6'yı gösterir.

## Teorem

@sec:abc-chase kısmının ispatları modüllerin elemanlarını kullanır. Bir $\mathcal{A}$ Abel kategorisinin elemanları yoktur, ama modüllere, hiçbir bilgi kaybettirmeyen iki yandan tam bir funktörü olabilir. Teorem, $\mathcal{A}$'nın nesneleri bir küme oluşturduğunda böyle bir funktörün var olduğunu söyler.

::: theorem thm:abc-freyd-mitchell (Freyd-Mitchell gömme teoremi)
$\mathcal{A}$ küçük bir Abel kategorisi olsun. O zaman bir $R$ halkası ve [[fully-faithful-functor|tam sadık]], iki yandan tam bir $F \colon \mathcal{A} \to \mathsf{Mod}_R$ funktörü vardır.
:::

::: lean thm:abc-freyd-mitchell
:::

Teoremi ispatsız ifade ediyoruz. Bu **Freyd-Mitchell gömme teoremi** (Freyd-Mitchell embedding theorem), bu bölümdekilerden daha çok araç gerektirir. Bir ispat $\mathcal{A}$'yı, sonsuz toplamları olan ve sıfırdan farklı morfizmaları ayırt eden injektif bir $E$ nesnesi bulunan bir $\mathcal{D}$ Abel kategorisinin $\mathcal{D}^{\mathrm{op}}$ karşıtına gömer. O zaman $F$, $\mathcal{D}^{\mathrm{op}}$ üzerinde bir $\operatorname{Hom}(G, -)$ hom-funktörüdür; burada $G$, $E$'nin kopyalarının $\mathcal{D}$'deki bir çarpımıdır ve $R$, $G$'nin endomorfizmalar halkasından gelir. Üç örnek teoremin ne iddia ettiğini gösterir.

1. *Sonlu değişmeli gruplar.* Sonlu değişmeli grupların $\mathsf{Ab} = \mathsf{Mod}_{\mathbb{Z}}$ içine içermesi tam sadık ve iki yandan tamdır, çünkü sonlu grupların çekirdekleri ve koçekirdekleri sonludur.
2. *Sonlu üreteçli modüller.* Bir $R$ Noether halkası için, sonlu üreteçli bir modülün bir alt modülü sonlu üreteçlidir. Demek ki sonlu üreteçli modüller $\mathsf{Mod}_R$'nin, Abel kategorisi olan bir tam alt kategorisini oluşturur ve içerme iki yandan tamdır.
3. *Temsiller.* Bir $G$ grubu için $\mathsf{B}G \to \mathsf{Ab}$ funktörleri $\mathbb{Z}[G]$ grup halkası üzerindeki modüllerdir ve $[\mathsf{B}G, \mathsf{Ab}]$, $\mathsf{Mod}_{\mathbb{Z}[G]}$'ye denktir. Bir denklik tam sadık ve iki yandan tamdır. Burada kategori küçük değildir, ama sonuç yine de geçerlidir.

## Teorem ne kazandırır

Abel kategorileri arasındaki [[faithful-functor|sadık]], iki yandan tam bir $F \colon \mathcal{A} \to \mathcal{B}$ funktörü sıfır nesnelerini yansıtır. $F(X) = 0$ ise $F(1_X) = 0 = F(0)$ olur, dolayısıyla $1_X = 0$'dır ve $X$ bir sıfır nesnesidir. Tamlığı da yansıtır. $F(A) \to F(B) \to F(C)$ tam olsun. O zaman $F(g f) = F(g) F(f) = 0$ olur, dolayısıyla sadıklık gereğince $g f = 0$'dır. $B$'deki tamlığın bozulmasını $\operatorname{im} f \to \ker g$ dönüşümünün $H$ koçekirdeği ölçer. İki yandan tam bir funktör çekirdekleri, koçekirdekleri ve görüntüleri korur, dolayısıyla $F(H)$, $F(A) \to F(B) \to F(C)$ dizisi için aynı nesnedir. Bu nesne $0$'dır, dolayısıyla $H = 0$ olur ve $A \to B \to C$ tamdır. Aynı biçimde $F$ monomorfizmaları ve epimorfizmaları yansıtır.

Şimdi $\mathcal{A}$ herhangi bir Abel kategorisi olsun ve $\mathcal{A}$'da sonlu sayıda nesnesi ve morfizması olan bir diyagram alalım. @exr:abc-mitchell, diyagramın, Abel kategorisi olan ve $\mathcal{A}$'nın çekirdeklerini, koçekirdeklerini ve biçarpımlarını taşıyan küçük bir $\mathcal{A}_0$ tam alt kategorisinin içinde bulunduğunu gösterir. @thm:abc-freyd-mitchell teoremini $\mathcal{A}_0$'a uygulayın. Diyagram, aynı satırları tam ve aynı kareleri değişmeli olan bir modül diyagramına gider. Beş lemması için takip, $F(a_3)$'ün bir izomorfizma olduğunu gösterir, dolayısıyla $a_3$ mono ve epidir ve bir izomorfizmadır. Yılan lemması için modüllerin $\delta$ bağlantı dönüşümü bir $F(\ker c) \to F(\operatorname{coker} a)$ morfizmasıdır. $F$ tam (full) olduğundan bu, $\mathcal{A}_0$'ın bir $\delta$ morfizması için $F(\delta)$'dır ve $F$ tamlığı yansıttığından altı terimli dizi $\mathcal{A}$'da tamdır. Demek ki:

1. @thm:abc-five ve @thm:abc-snake her Abel kategorisinde geçerlidir.
2. @lem:abc-three-by-three her Abel kategorisinde geçerlidir.
3. Sonlu bir diyagram hakkında, tamlık, değişmeli kareler, monomorfizmalar ve epimorfizmalar diliyle ifade edilen ve teoremin modüller için ispatladığı her önerme her Abel kategorisinde geçerlidir.

Teorem, sonsuz toplamlar ya da çarpımlar hakkındaki önermeleri aktarmaz. Bir demetler kategorisi bir Abel kategorisidir, ama demetlerin sonsuz çarpımlarının tam olması gerekmez; modüllerin çarpımları ise tamdır. Grothendieck'in AB3'ten AB5'e kadar olan aksiyomları (@exr:abc-grothendieck) Abel kategorilerini böyle özelliklere göre sınıflandırır.

## Modüller, tensörler ve homolojik cebir {#sec:abc-link-a6 link=A6}

Bu kısım bölümü A6'ya bağlar ve kitabın geri kalanı ona dayanmaz. A6, modüller için [[five-lemma|beş lemmasını]] (@thm:exsq-five) ve kısa beş lemmasını (@prop:exsq-short-five), bağlantı homomorfizmasıyla birlikte [[snake-lemma|yılan lemmasını]] (@thm:exsq-snake) ispatlar. Bunlar @thm:abc-five ve @thm:abc-snake teoremlerinin modül durumlarıdır. A6 ayrıca modüllerin tensör çarpımının sağdan tam olduğunu (@sec:tnsm-right-exact kısmındaki @thm:tnsm-right-exact) ve Hom'un soldan tam olduğunu (@sec:hadj-left-exact kısmındaki @thm:hadj-left-exact) ispatlar. @prop:abc-adjoint-exact ikisini de modüllerin tensör-Hom eşlenikliğinden verir.

Bir $P$ modülü, $\operatorname{Hom}(P, -)$ iki yandan tam olduğunda projektiftir (@def:proj-projective); bir $I$ modülü, $\operatorname{Hom}(-, I)$ iki yandan tam olduğunda injektiftir (@def:injf-injective). Bu tanımlar her Abel kategorisinde anlamlıdır. A10 (Homolojik Cebir), soldan tam ya da sağdan tam bir funktörün türetilmiş funktörlerini projektif ve injektif çözülümlerden kurar. $\operatorname{Hom}$ ve $\otimes$'in türetilmiş funktörleri, bu funktörlerin iki yandan tam olmaktan ne kadar uzak olduğunu ölçer.

::: check chk:abc-embedding
1. Sadık, iki yandan tam bir funktör neden sıfırdan farklı bir nesneyi sıfırdan farklı bir nesneye gönderir?
2. $A \mapsto A \oplus A$ ile verilen $\mathsf{Ab} \to \mathsf{Ab}$ funktörü sadık ve iki yandan tamdır. Tam (full) mıdır?
3. Yılan lemmasının $\mathcal{A}$'daki ispatında $F$'nin tam (full) olması nerede kullanılır?
:::
