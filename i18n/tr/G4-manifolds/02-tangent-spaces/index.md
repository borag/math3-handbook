---
title: Pürüzsüz dönüşümler ve teğet uzaylar
source: content/G4-manifolds/02-tangent-spaces/index.md
source_hash: "f7bd98c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içindeki $S^2$ küresinin her noktasında, @fig:tgt-opening içindeki gibi, bir teğet düzlem çizebiliriz. Bu düzlem, noktadan geçen eğrilerin hız vektörlerinin düzlemidir ve N2 onu noktaya ortogonal düzlem olarak bulmuştu. $\mathbb{R}P^2$ üzerinde böyle bir düzlem çizemeyiz. Düzlemin içinde yaşayacağı bir uzay $\mathbb{R}P^2$'nin çevresinde yoktur, yalnızca manifold ve onun haritaları vardır. Yine de $\mathbb{R}P^2$ her noktasının yakınında düzlemin bir parçasına benzer, bu yüzden orada $2$ boyutlu bir teğet düzlemi olmalıdır.

::: figure fig:tgt-opening {fig=g4-tgt-opening width=1.0}
(a) $S^2$ küresi ve üç noktadaki teğet düzlemleri. Her düzlem kendi noktasına ortogonaldir. (b) Karşıt sınır noktaları yapıştırılmış bir disk olarak projektif düzlem. $\mathbb{R}P^2$, $\mathbb{R}^3$ içinde durmadığı için noktalarında aynı biçimde bir düzlem çizilemez.
:::

Bu bölüm, manifoldlar arasındaki pürüzsüz dönüşümleri ve bir manifoldun her noktasındaki teğet uzayı, çevresinde bir uzay olmadan tanımlar. Fikir, bir teğet vektörden yalnızca yaptığı işi tutmaktır: fonksiyonları türevler. $p$ noktasındaki bir teğet vektör, pürüzsüz fonksiyonlar üzerinde tanımlı ve $p$ noktasında çarpım kuralına uyan doğrusal bir dönüşümdür. Bu dönüşümler $n$ boyutlu bir $T_pM$ vektör uzayı oluşturur ve $F$ pürüzsüz dönüşümünün teğet uzaylar arasında doğrusal bir $dF_p$ diferansiyeli vardır. $\mathbb{R}^3$ içindeki bir küre için eski teğet düzlemi geri elde ederiz. Teğet uzaylar bir araya gelerek $2n$ boyutlu bir manifold olan $TM$ teğet demetini oluşturur. Ardından N2'deki ters fonksiyon teoremi manifoldlar üzerinde de işler ve Bölüm 1'in kullandığı boyut değişmezliğini ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- manifoldlar arasındaki bir dönüşümün haritalarda pürüzsüz olup olmadığını test etmek ve $S^2$, $\mathbb{R}P^2$ ve $SO(3)$ üzerinde pürüzsüz dönüşüm ve difeomorfizma örnekleri vermek;
- teğet vektörleri bir noktada türetme olarak tanımlamak ve bir $n$-manifoldun teğet uzayının $n$ boyutlu olduğunu ispatlamak;
- zincir kuralı ve koordinat değiştirme kuralıyla, bir pürüzsüz dönüşümün diferansiyelini haritalarda hesaplamak;
- bir eğrinin hız vektörünü hesaplamak ve onu N2'deki bir seviye kümesinin teğet uzayıyla ilişkilendirmek;
- teğet demeti ve kotanjant demeti haritalarıyla birlikte kurmak;
- ters fonksiyon teoremini manifoldlar üzerinde kullanmak ve $S^2 \to \mathbb{R}P^2$ dönüşümünün bir yerel difeomorfizma olduğunu göstermek;
- bir programla diferansiyelleri hesaplamak ve çarpım kuralını test etmek.

## Ön koşullar

Bölüm 1'den pürüzsüz manifoldları, onların haritalarını ve geçiş dönüşümlerini (@def:smf-smooth-manifold, @def:smf-transition) ve $S^2$, $\mathbb{R}P^2$ ve $SO(3)$ test uzaylarını (@thm:smf-sphere, @thm:smf-projective, @thm:smf-so3) bilmeniz gerekir. N2'den [[total-derivative|tam türev]] (@def:total-derivative), [[jacobian-matrix|Jacobi matrisi]] (@def:jacobian-matrix), [[chain-rule|zincir kuralı]] (@thm:chain-rule-rn), [[directional-derivative|yönlü türev]] (@def:directional-derivative), bir seviye kümesinin [[tangent-space-level-set|teğet uzayı]] (@def:tangent-space-level-set) ve ters fonksiyon teoremi (@thm:inverse-function) gerekir. A2'den [[dual-space|dual uzay]] (@def:dual-space) ve [[dual-basis|dual taban]] (@def:dual-basis) gerekir.
