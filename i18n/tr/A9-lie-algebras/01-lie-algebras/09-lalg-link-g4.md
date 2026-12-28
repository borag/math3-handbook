---
title: "Bağlantı: Lie grupları"
source: content/A9-lie-algebras/01-lie-algebras/09-lalg-link-g4.md
source_hash: "31e231ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.8, klasik cebirleri matris gruplarının teğet vektörleri olarak, eğriler ve matris üsteliyle buldu. G4 aynı şeyi her Lie grubu için, pürüzsüz manifoldların araçlarıyla yapar. G4'ten gelen bir okur bu cildi, G4'ün Lie gruplarının ardındaki cebir olarak okuyabilir.

## Bir Lie grubunun Lie cebiri {#sec:lalg-link-g4-groups link=G4}

G4 bir [[lie-group|Lie grubunu]], çarpımı ve tersi pürüzsüz dönüşümler olan bir grup işlemiyle birlikte bir pürüzsüz manifold olarak tanımlar (@def:lgp-lie-group). [[left-invariant-vector-field|Sol değişmez vektör alanı]], her sol ötelemenin kendisine götürdüğü bir vektör alanıdır (@def:lgp-left-invariant). Böyle iki alanın [[lie-bracket-vector-fields|parantezi]] yine sol değişmezdir. Demek ki birim elemandaki $T_eG$ teğet uzayı bir parantez alır ve @thm:lgp-lie-algebra bunun aksiyomları sağladığını ispatlar. Bu parantezle $T_eG$, $G$ [[lie-algebra-of-group|Lie grubunun Lie cebiridir]].

G4 aksiyomları gerçek vektör uzayları için, $[x, x] = 0$'ın yerinde çarpık simetriyle ifade eder (@def:lgp-lie-algebra). Kısım 1.2 gereğince $\mathbb{R}$ üzerinde iki kural denktir. Demek ki G4 anlamında bir Lie cebiri, @def:lalg-lie-algebra anlamında bir gerçek Lie cebiridir.

G4'ün [[matrix-lie-group|matris Lie grupları]] için @prop:lgp-commutator, sol değişmez alanların parantezinin birim elemanda $AB - BA$ komütatörü olduğunu gösterir. Demek ki Kısım 1.8'in cebirleri, G4 anlamında, gruplarının Lie cebirleridir. @prop:lgp-so3-cross, @prop:lalg-so3-cross ile aynıdır; @prop:lgp-det-exp de @prop:lalg-det-exp ile aynıdır. $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin afin grubunun Lie cebiri, @prop:lalg-dim-two önermesinin $[v_1, v_2] = v_2$ olan cebiridir.

## Homomorfizmalar ve alt gruplar {#sec:lalg-link-g4-subgroups link=G4}

Lie gruplarının pürüzsüz bir homomorfizmasının birim elemanda bir türevi vardır ve @thm:lgp-homomorphism bu türevin Lie cebirlerinin bir homomorfizması olduğunu gösterir. Öteki yönde @prop:lgp-subalgebra, $G$'nin Lie cebirinin her Lie alt cebirinden, $G$'nin Lie cebiri o alt cebir olan bağlantılı bir alt grubunu kurar. G4 ispatın bir taslağını verir, G12 Lie Grupları, Bölüm 4 ise ispatın tamamını verir. Demek ki Kısım 1.4'ün alt cebirleri bağlantılı alt gruplarla eşleşir.

Eşleşme kusursuz değildir, çünkü farklı grupların Lie cebiri aynı olabilir. G4, birim kuaterniyonlar olan $SU(2)$'den $SO(3)$ üzerine, çekirdeği $\{\pm 1\}$ olan bir homomorfizma kurar (@thm:lgp-su2-so3). Türevi Lie cebirlerinin bir izomorfizmasıdır ve @exr:lalg-su2 onu matrislerle bulur. İki grubun merkezleri ve temel grupları farklıdır, ama Lie cebirleri farklı değildir.

## Lie'nin üçüncü teoremi {#sec:lalg-link-g4-third link=G4}

Lie'nin üçüncü teoremi her Lie cebirinin bir gruptan geldiğini söyler. Bunu ispatsız ifade ediyoruz.

Sonlu boyutlu her $L$ gerçek Lie cebiri, temel grubu aşikâr olan bağlantılı bir $G$ Lie grubunun Lie cebiridir. Böyle bir $G$ izomorfizma farkıyla biriciktir [@hall2015, Kısım 5.10].

Bir ispat, $L$'yi bir $\mathfrak{gl}_n(\mathbb{R})$ içine gömmek için Ado teoremini kullanır. Sonra @prop:lgp-subalgebra, $GL_n(\mathbb{R})$'nin Lie cebiri $L$ olan bağlantılı bir alt grubunu verir ve onun evrensel örtüsü alınır. $SU(2)$ ve $SO(3)$ gruplarının Lie cebiri ortaktır, $\mathfrak{so}_3$'tür ve bunlardan temel grubu aşikâr olanı $SU(2)$, yani $S^3$ küresidir.
